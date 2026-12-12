# FlashChroma · 极速焕彩

[2026 华为 Hackathon 第 16 题](PROBLEM.md) · 与 Rui Huang、Ni Shen 合作完成

FlashChroma 用于批量图像调色。为一组照片应用相同的调色方案时，每个像素都要依次经过四张三维颜色查找表（LUT）。同一种输入颜色无论出现在哪张照片、哪个位置，都会得到相同的输出。

FlashChroma 先用稀疏网格近似这四张 LUT，再为每种 RGB8 颜色预计算结果。处理照片时，每个像素只需查一次表。预分配输出缓冲区后，独立加载与 AVX2 打包让单线程吞吐量达到原 gather 内核的 **1.55 倍**，输出逐字节一致。[查看测试条件与结果](#单线程性能)

## 快速体验

在 Linux x86-64 上安装 [Pixi](https://pixi.prefix.dev/latest/installation/) 0.81 或更高版本。Windows 用户可在 WSL2 中执行以下命令。

```bash
git clone https://github.com/WyEhNf/flash-chroma.git
cd flash-chroma
pixi install --locked
pixi run --locked gui
```

浏览器会打开本地工作台，默认地址为 `http://127.0.0.1:8765`。点击**一键运行示例**，即可用内置照片和「自然暖调」预设生成结果，无需另备 LUT。

<p align="center">
  <a href="report/data/gui-v1/workbench.png"><img src="report/data/gui-v1/workbench.png" width="560" alt="FlashChroma 调色工作台，拖动分割线对比原图与调色结果"></a>
</p>

拖动分割线查看调色前后的变化。切换到**误差热图**，可以看到稀疏模型与原始四张 LUT 的输出在哪些区域差异最大。下载结果包可获得图片、模型和误差报告。[工作台使用说明](docs/stages/2026-10-18-local-gui.md)

## 从四级调色到一次查表

Python 工具把四张 `256³` 的 LUT 分别拟合成稀疏网格，每条轴保留 17 到 33 个节点。C++17 运行库提供以下两种常用执行方式。

| 执行方式 | 每个像素的计算 | 适用场景 |
| --- | --- | --- |
| `Sparse`（默认） | 逐级做四面体插值，每级输出舍入到 RGB8 | 内存有限，或经常更换调色方案 |
| `DirectRGB24` | 用输入颜色索引预计算表，取回 3 个字节 | 调色方案固定，可用额外内存换取更高吞吐量 |

`DirectRGB24` 对全部 `256³` 种输入颜色执行一次拟合后的四级变换，表中有效数据占 **48 MiB**。这张表精确复现稀疏模型的逐级舍入结果。稀疏拟合相对原始 LUT 的误差仍然存在，项目用 RGB 空间中的欧氏距离衡量它。

### AVX2 如何处理不连续的读取

相邻像素的颜色可能相差很大，对应的表项也可能相距很远。[RGB24 内核](src/flash_chroma_direct.inc) 将分散读取和连续写回分开处理。

1. **独立查表。** 原内核用 `VPGATHERDD` 一次读取 8 个表项。新内核发出 8 次独立的 32 位标量加载，让 CPU 可以重叠处理这些读取。
2. **压紧 RGB 字节。** 每次加载得到 3 个颜色字节和 1 个多余字节。`VPSHUFB` 在两个 128 位通道内分别跳过多余字节，8 个像素共保留 24 字节。
3. **连续写回。** 主循环用 `VPERMD`、混合和通道置换指令把 64 个像素拼成 192 字节，再分 6 次连续写入，每次 32 字节。

## 单线程性能

在 AMD Ryzen 9 8945HX 上，用同一份四级模型、同一张 RGB24 表和同一组 100 张照片对比两个 AVX2 内核。测试环境为 Windows 11、MinGW GCC 15.2、C++17、`-O3`，关闭 OpenMP。

| 计时范围 | 原 gather 内核 | 分块写回内核 | 配对吞吐量比 |
| --- | ---: | ---: | ---: |
| 预分配输出缓冲区 | 217.9 ms | 139.3 ms | **1.55×** |
| 包含输出分配和清零 | 259.6 ms | 184.6 ms | **1.39×** |

耗时为每 100 张图的中位数。每个样本连续处理同一组照片 3 遍后取平均，吞吐量倍数取 7 轮配对比值的中位数。两组计时均排除模型拟合和建表时间。

首次短批次测试的波动超过预设的 5% 上限。表中采用通过稳定性检查的长批次复测结果，全部输出逐字节一致。[测试方法与首次记录](docs/stages/2026-10-30-rgb24-kernel.md) · [原始数据](report/data/p16-rgb24-optimization-20261030/evidence/rgb24-regression-photos-100-20261030-long/summary.json)

## 使用自己的 LUT

按执行顺序准备四个原始 `.lut256` 文件。每个文件包含 `256³` 个 RGB8 三元组，共 50,331,648 字节，输入索引中 B 变化最快。以下示例按顺序拟合四个 `33³` 模型。

```bash
pixi run --locked lutlab fit \
  --inputs stage1.lut256 stage2.lut256 stage3.lut256 stage4.lut256 \
  --m 33 --grid uniform --method sample --mode seq
```

将下方的 `MODEL_DIR` 设为输出中 `stage1.slut` 所在的目录，即可把四个 `.slut` 模型应用到仓库中的示例照片，生成 `output.png`。

```bash
MODEL_DIR=/path/to/model-batch
pixi run --locked lutlab apply \
  --models "$MODEL_DIR"/stage{1,2,3,4}.slut \
  --input assets/photos/kodak/rgb8-1024x768/kodim03.png \
  --output output.png
```

同一组模型可以重复处理多张照片。更换原始 LUT 后需重新拟合。上面的命令演示通用映射流程，基准中的 `DirectRGB24` 由[单头文件运行库](docs/single-header-runtime.md)提供。

## 验证与接入

```bash
pixi run --locked test         # 默认 CPU 实现与 Python 测试
pixi run --locked test-scalar  # 关闭 AVX2 和 OpenMP 的标量回退
pixi run --locked test-header  # 单头文件运行库与 RGB24 边界测试
```

- **部署** · [C++17 单头文件](include/flash_chroma.hpp) · [C99 单头文件](include/flash_chroma_c.h) · [嵌入式示例](embedded/README.md)
- **开发** · [构建、Docker 与 CI](TOOLCHAIN.md) · [Windows 照片工作台](gui/README.md) · [赛事框架](docs/framework-quickstart.md)
- **数据** · [照片与使用范围](assets/photos/README.md) · [LUT 来源与许可](assets/LUT/README.md) · [压力测试](datasets/problem16-hack-v1/README.md)
- **研究** · [技术文档](docs/README.md) · [阶段记录](docs/stages/) · [实验报告与数据](report/README.md)

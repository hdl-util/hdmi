# hdmi

[English](./README.md) | [Français](./README_fr.md) | [简体中文](./README_zh-CN.md) | [参与翻译](https://github.com/hdl-util/hdmi/issues/11)

本项目用 SystemVerilog 在 FPGA 上实现 HDMI 1.4b 音视频输出。

## 为什么需要 HDMI 输出？

不少开源实现通过 HDMI 接口输出的其实是 DVI 视频。电视和显示器通常兼容 DVI，所以能显示画面；但要在同一根线上传输音频，或使用其他 HDMI 专有功能，信号源就需要发送 HDMI 信号。本项目提供了这样的发送端，无需另外购买 HDMI IP 核。

下面的演示在一台 1080p 的 Dell UltraSharp 显示器上，以 720×480 逐行扫描输出兼容 VGA 的文本模式：

![显示器上的文本模式演示](./demo.gif)

## 如何使用

1. 将 [`src/`](./src/) 中的源文件加入 FPGA 工程。如果使用 [hdlmake](https://hdlmake.readthedocs.io/en/master/)，也可以把本仓库作为远程模块引入。
2. 参考 [`top/top.sv`](./top/top.sv) 中的实例，按板卡和显示模式设置 [`hdmi` 模块的参数](./src/hdmi.sv)。完整演示工程见 [hdl-util/hdmi-demo](https://github.com/hdl-util/hdmi-demo)。
3. 用 `VIDEO_ID_CODE` 选择视频格式，按实际刷新率设置 `VIDEO_REFRESH_RATE`。根据分辨率和刷新率，在[像素时钟表](./README.md#pixel-clock)中查出对应频率。用 PLL 生成像素时钟 `clk_pixel`，以及频率为其 5 倍的 `clk_pixel_x5`。
4. 如需输出 L-PCM 音频，将 `AUDIO_RATE` 设为以 Hz 为单位的采样率，`AUDIO_BIT_WIDTH` 设为每个样本的位数，向 `audio_sample_word` 输入左右声道样本。可用采样率见[音频参数表](./README.md#l-pcm-audio-bitrate--sampling-frequency)。自制波形第一次试听时请先降低幅度，满幅信号可能很响。

如要让显示设备识别信号源类型，可按[源设备类型编码表](./README.md#source-device-information-code)设置 `SOURCE_DEVICE_INFORMATION`。只需要 DVI 视频时，可启用 `DVI_OUTPUT`；这会关闭音频等 HDMI 专有功能。

## 板卡支持与故障排查

支持的 FPGA 和已测试的开发板见英文版的[平台支持](./README.md#platform-support)；视频格式、音频声道数及其他功能的实现进度见[功能清单](./README.md#to-do-list-upon-request)。

如果低分辨率下显示正常、提高分辨率后却出现闪点或丢失画面，请先检查 FPGA 的 I/O 速率、板上差分信号的接法和 HDMI 线缆。本模块不会根据显示器的 EDID 自动选择视频格式，也不处理热插拔。有关这些限制、LVDS 与 TMDS 的连接，以及 I²C 电平的注意事项，请参阅[故障排查](./README.md#things-to-be-aware-of--troubleshooting)。仍有问题时，欢迎在仓库提交 issue。

## 许可与参考资料

源代码采用 [MIT](./LICENSE-MIT) 或 [Apache 2.0](./LICENSE-APACHE) 许可证，可任选其一。HDMI 成品的授权和合规要求与源代码许可是两回事；准备销售产品时，请参阅英文版的 [HDMI Adopter 说明](./README.md#hdmi-adoption)。

英文版还列出了[其他实现](./README.md#alternative-implementations)、[参考标准](./README.md#reference-documents)和[致谢](./README.md#special-thanks)。

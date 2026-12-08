# Inkflow 发布中心（Metalio E-INK4 Plus / ESP32-S31）

> **把屏幕还给文字，把折腾交给伴侣。**
>
> 本仓库为 **Inkflow 墨水屏固件** 与 **Inkflow 伴侣 App** 的官方二进制发布、校验清单与使用文档 / Wiki 中心（不含源代码）。

- **官方网站**：https://inkflow.zhangbing.tech/
- **在线网页刷机（Chrome / Edge 免装环境）**：https://inkflow.zhangbing.tech/flash
- **伴侣 App 介绍与高速直链**：https://inkflow.zhangbing.tech/companion
- **使用 Wiki 百科**：https://github.com/AceInAndroid/Inkflow-e4p-release/wiki
- **在线图文说明书**：https://inkflow.zhangbing.tech/manual/
- **开源来源与第三方许可**：[docs/OPEN_SOURCE.md](docs/OPEN_SOURCE.md) · https://inkflow.zhangbing.tech/notices

---

## 当前正式版本一览

| 产品 | 当前版本 | 适用平台 / 硬件 | 发布页直达 |
| --- | --- | --- | --- |
| **Inkflow OS 固件** | **`v3.0.1`** | Metalio E-INK4 Plus（ESP32-S31 · 16 MB Flash · 4.7 英寸 684×1216） | [firmware-v3.0.1](https://github.com/AceInAndroid/Inkflow-e4p-release/releases/tag/firmware-v3.0.1) |
| **Inkflow 伴侣 App（Android）** | **`v1.0.0`** | Android 10 及以上（arm64 / armeabi-v7a） | [companion-v1.0.0](https://github.com/AceInAndroid/Inkflow-e4p-release/releases/tag/companion-v1.0.0) |
| **Inkflow 伴侣 App（iOS）** | 即将开放 | iPhone / iPad（TestFlight / App Store 筹备中） | [查看进度](https://inkflow.zhangbing.tech/companion) |
| **中英文离线词典合集** | **`v1.0.0`** | 中文（轻/普/全）+ 英汉（轻/普/全）+ 常用英英（共 7 本 `MGDICT v1`） | [dictionaries-v1.0.0](https://github.com/AceInAndroid/Inkflow-e4p-release/releases/tag/dictionaries-v1.0.0) |

---

## 核心特性速览

### Inkflow OS 墨水屏固件（v3.0.1）
- **纯粹阅读无打扰**：无广告、无信息流、无天气杂讯，固定 `阅读 / 书架 / 应用 / 我` 四底栏，新增 **Lua 5.4 小程序中心与云端商店** 及 **原生 MCP AI 访问接口**，抬手即续读。
- **排版与主题**：8 款内置排版预设（标准默认 / 纸书精排 / 杂志现代 / 紧排高效 / 舒展护眼 / 手账笔记 / 古典竖排 / 极简纯文）+ 8 槽自定义主题 + 16 项精细参数 + `INKT1` 二维码/短码分享。
- **多风格书架与多格式**：原生解析 `EPUB`（含 WebP 与漫画精刷）、`TXT`、`MOBI`、`AZW3 (KF8)`；支持 3/4 列网格、4 款书架样式（默认 / 极简 / 拟物书架 / 纸页）、列表、卷边便签本及首页扇页迷你书库。
- **摘抄、金句重温与知识中枢**：Tab 2「笔记」四签中枢（书摘 / 生词 / 词典 / 手账）、全屏纸感「金句重温卡片」（盲看感悟、跳回原文）、离线中英词典、生词闪卡与 Markdown / Anki 导出。
- **AI 阅读助手与听书**：已读防剧透、`6 大内置阅读技能 (/Skill)`、流式查书与 `[1..N]` 原文引用定位、AI 听书蓝牙耳机配对与原句续播。
- **纯白 6 分组设置与深度自定义**：全机 6 键 × 3 手势（18 种自定义）、九宫格正文点按、冷暖双色前光预设、7 类独立待机/关机锁屏样式、USB 虚拟 U 盘与实时 PSRAM 清理。

### Inkflow 伴侣 App（Android v1.0.0）
- **支持免登录本地体验**，同局域网、热点（`inkflow-XXXX` / `inkflow1234`）或 USB-C 传输全程 **0 云流量**；绑定 6 位码后解锁 BLE 一键唤醒与云端队列。
- **339+ 精选壁纸库 & 16 灰阶专业制作台**：684×1216 裁剪、透明书封抠图魔术棒、朱文方章/竖签贴纸、阅读背景白雾柔化。
- **创意工坊四件套**：8 套书摘金句锁屏海报、4 套墨水屏工牌生成器、备忘清单与多图拼贴。
- **传书、书摘、词典与 OTA 快推**：100 MB 流式传书、书摘 0 流量双向同步、`.mgdict` 离线词典校验导入、手机代下官方固件校验后 0 流量推入墨水屏（严禁静默重启）。

---

## 开源来源、借鉴与致谢

> **独立声明**：Inkflow E4P 是面向 **Metalio E-INK4 Plus（ESP32-S31）** 独立维护的阅读固件与配套生态，**并非 MindReset、Metalio / CloudZao 或其他上游项目的官方发布**。所有上游代码、板级驱动与第三方组件均保留原版权声明及各自独立开源许可。完整逐项清单与许可说明见 [docs/OPEN_SOURCE.md](docs/OPEN_SOURCE.md) 与 [官网开源许可页](https://inkflow.zhangbing.tech/notices)。

### 1. 我们从什么开源项目与固件而来（演进脉络）

| 演进层级 | 上游开源项目 / 固件 | 许可证 | 继承与使用的核心基础 |
| --- | --- | --- | --- |
| **基础固件源头** | [MindReset/read_pico_firmware](https://github.com/MindReset/read_pico_firmware) 及板级组件（`read_pico`、`read_pico_pmu`、`e0470_epaper_waveform` 等） | Apache-2.0 | 最初的阅读器工程骨架、墨水屏显示刷新管线基础、E0470A01 4.7" 波形表与裁剪器及核心板级抽象 |
| **独立阅读系统演进** | [kiikoread（wegooo-cell/read-pico-reader）](https://github.com/wegooo-cell/read-pico-reader) | 分范围许可（rc93 及以前 Apache-2.0；此后明确标注的新增原创适用 `LicenseRef-Kiikoread-Personal-Study-1.0`） | 在 MindReset 固件之上深度演进的阅读系统，奠定了阅读排版、书架、锁屏样式、阅读手账、离线词典引擎、无线传书与分范围许可边界的基础 |
| **E4P 平台移植上游** | [chopper1026/mogo-e4p](https://github.com/chopper1026/mogo-e4p)（经 `AceInAndroid/mogo-e4p` 提交 `a28010a1c4` 导入） | 沿用上游分范围许可 | Inkflow E4P 的直接源码导入快照，完成了 Metalio E-INK4 Plus（ESP32-S31）平台适配与阅读标注、Markdown 导出、在线听书等基础；Inkflow 在此之上继续独立演进纯白 UI 体系、排版主题与 `INKT1` 分享码、Lua 5.4 小程序中心与商店、原生 MCP AI 助手、云同步后端、Flutter 伴侣 App 与自托管网页刷机 |
| **原厂硬件驱动参考** | [CloudZao/Metalio-E-INK4-Plus](https://github.com/CloudZao/Metalio-E-INK4-Plus)（`2f55cb1234` / `874538eb54` / `2c1e5ef`） | MIT | 目标硬件原厂参考仓库：共享 I2C 总线锁与 STOP 重试、TCA9555、TPS65185、SC7A20H、FT6336U 触摸及 V04 升级协议、CX25601N 充电、PCF8563 RTC、BH1098G 蓝牙音频串口控制，以及 S31 浅睡 MPLL 校准与 PSRAM 时钟交接 |

### 2. 我们借鉴与移植适配了哪些开源项目

- **[CrossMux（0x1abin/crossmux）](https://github.com/0x1abin/crossmux)**（MIT，`1512e8e049`）：移植 `BleKeyboardHost` 的 BLE 蓝牙翻页器 HID 报告解析、原始按键边沿、自动重复与绑定持久化逻辑（胶水层按 ESP-IDF NimBLE 重写）；采纳其 `0001`/`0002`/`0003`（Leopoldo Pla）补丁修复 `JPEGDEC` 灰度渐进式解码；参考其普通文字翻页刷新思路。
- **FreeInk SDK**（MIT，`96de1be6ce`）：移植 `e0470_epaper_waveform.c` 的普通文字翻页波形表组装逻辑（仅用于普通文字翻页，保留原厂 LUT 与扫描时序）。
- **[MokuMMk/MokuReader](https://github.com/MokuMMk/MokuReader/commit/1d7951ec303c320a154282f4e6a579f687d0dc4f)**（Apache-2.0）：借鉴并适配关机滑条、电源控制与锁屏 PIN 密码键盘的**液态玻璃（Liquid Glass）**渲染效果（高斯模糊、边缘折射与亮边高光），并在本地增加了 4bpp 灰阶快照恢复与 PSRAM 内存边界保护。
- **FSRS（Free Spaced Repetition Scheduler）**：官方「墨团背单词」小程序（`com.inkflow.momovocab`）的 FSRS-Lite 遗忘曲线记忆间隔调度借鉴了开源 FSRS 算法思想，以纯 Lua 5.4 独立实现。

### 3. 我们直接使用的核心开源组件、字体、图标与词库

- **固件核心与编解码**：[ESP-IDF](https://github.com/espressif/esp-idf) v6.1（Apache-2.0）、[epdiy](https://github.com/vroland/epdiy) v2.0.0（LGPL-3.0-or-later）、[libmobi](https://github.com/bfabiszewski/libmobi) 0.12 PalmDOC 子集（LGPL-3.0-or-later）、[Lua 5.4.7](https://www.lua.org/) 沙盒核心（MIT）、[libwebp 1.6.0](https://chromium.googlesource.com/webm/libwebp) 解码子集（BSD + Patent Grant）、[JPEGDEC 1.8.4](https://github.com/bitbank2/JPEGDEC)（Apache-2.0）、[minimp3](https://github.com/lieff/minimp3)（CC0-1.0）、[stb_truetype v1.26](https://github.com/nothings/stb)（Public Domain / MIT）、[pypinyin 0.55.0](https://github.com/mozillazg/python-pinyin)（MIT）、[lunar-javascript 1.7.7](https://github.com/6tail/lunar-javascript)（MIT）、[hyph-utf8 / tex-hyphen](https://github.com/hyphenation/tex-hyphen)、[78/uart-uhci](https://github.com/78/uart-uhci)（Apache-2.0）、[espressif/esp_tinyusb](https://github.com/espressif/esp-usb) & TinyUSB、[espressif/iot_eth](https://github.com/espressif/esp-iot-solution) 及 Espressif 托管组件（`cjson`/`esp_jpeg`/`libpng`/`zlib`/`qrcode`）。
- **字体、图标与素材**：[Noto Sans SC](https://fonts.google.com/noto/specimen/Noto+Sans+SC)（SIL OFL-1.1）、[霞鹜新晰黑屏显版](https://github.com/lxgw/LxgwNeoXiHei)（IPA Font License 1.0，可选按需自 CTAN 下载）、[Chakra Petch](https://github.com/m4rc1e/Chakra-Petch) & [Libre Bodoni](https://github.com/googlefonts/Libre-Bodoni)（SIL OFL-1.1）、[Lucide Icons](https://lucide.dev/icons/)（ISC，含 Feather MIT）、[AnimateIcons](https://github.com/Avijit07x/animateicons)（MIT，含 Lucide/Feather/Hugeicons），以及本地离线由 MiniMax H3 Image 生成后处理的 6 幅 16 灰阶阅读手账插画（固件不含模型权重或推理代码）。
- **外置离线词典与云端词库**：[ECDICT](https://github.com/skywind3000/ECDICT)（MIT）、[中/英文维基词典（Kaikki / Wiktextract）](https://kaikki.org/)（CC BY-SA 4.0）、[码谱汉语拼音辞典](https://github.com/mapull/chinese-dictionary)（MIT）、[Unicode Unihan](https://www.unicode.org/reports/tr38/)（Unicode License v3）与构建期宿主机工具 [OpenCC](https://github.com/BYVoid/OpenCC)（Apache-2.0）。
- **官网、云同步后端与伴侣 App**：官网自托管 [esptool-js 0.7.1](https://github.com/espressif/esptool-js)（Apache-2.0）与 [pako 2.1.0](https://github.com/nodeca/pako)（MIT）；云同步与商店后端基于 Go（`pgx/v5`、`modernc.org/sqlite`、`golang.org/x/crypto`）；伴侣 App 基于 [Flutter](https://github.com/flutter/flutter) 及 `flutter_riverpod`、`go_router`、`dio`、`flutter_blue_plus`、`bonsoir`、`archive`、`image` 等开源包。

> 详细版本、提交哈希、改动边界、LGPL 权利说明与完整许可链接请参阅 **[docs/OPEN_SOURCE.md](docs/OPEN_SOURCE.md)** 或 **[https://inkflow.zhangbing.tech/notices](https://inkflow.zhangbing.tech/notices)**。

---

## 快速校验下载文件（SHA-256）

下载完成后建议核对校验值（Windows PowerShell 使用 `Get-FileHash <文件名> -Algorithm SHA256`，macOS / Linux 使用 `shasum -a 256 <文件名>`）：

- `inkflow-companion-1.0.0.apk`：`e82407b92356e32e46523ec6e03cba3bee1f7c4babfb9a1b04e0c155cf01dafe`
- `inkflow-e4p-update-3.0.1.bin`：`5afa86e51f9488147a71fe4a9edc755241b97e09d1f091a541645841a4ce3daa`
- `inkflow-e4p-3.0.1-full.bin`：`d607ab0a6585283787146f25b40091f2793bdab3189a2dc89105daad4f207be6`
- `inkflow-e4p-3.0.1-usb.zip`：`d7ba6cf9fa25deac47399baab0b2b6dd6a137c77215fe7c623d86f96d6937044`

---

## 文档与 Wiki 导航

- [快速上手与网页刷机](docs/FLASHING.md)
- [伴侣 App 使用与五通道指南](docs/COMPANION.md)
- [排版主题与 INKT1 分享码](docs/TYPO_THEMES.md)
- [书摘金句、阅读手账与 AI 助手](docs/NOTES_AND_AI.md)
- [离线词典与多通道传书](docs/DICT_AND_TRANSFER.md)
- [常见问题 FAQ](docs/FAQ.md)
- [开源来源、借鉴说明与第三方许可](docs/OPEN_SOURCE.md)
- [完整 Wiki 知识库](https://github.com/AceInAndroid/Inkflow-e4p-release/wiki)
- [官网第三方组件许可全文](https://inkflow.zhangbing.tech/notices)

> 本固件面向 Metalio E-INK4 Plus（ESP32-S31）硬件独立开发，并非 MindReset 或 Metalio 官方发布。

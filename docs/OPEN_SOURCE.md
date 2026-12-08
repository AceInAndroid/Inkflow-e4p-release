# 开源来源、借鉴说明与第三方许可

> **独立维护声明**：**Inkflow E4P** 是面向 **Metalio E-INK4 Plus（ESP32-S31）** 独立维护的墨水屏阅读固件与配套生态（官网、云同步服务与跨平台伴侣 App），**并非 MindReset、Metalio / CloudZao 或其他上游维护者的官方发布**。
>
> 本文档与官网开源许可页（https://inkflow.zhangbing.tech/notices）保持同步，完整说明本项目从哪些开源项目与固件演进而来、借鉴/移植了哪些项目，以及直接使用了哪些开源组件、字体、图标与词库。

---

## 一、我们从什么开源项目与固件而来（演进脉络）

Inkflow E4P 继承并演进自以下开源墨水屏阅读项目与硬件原厂参考仓库，全部上游版权声明、独立许可与分范围授权边界均予完整保留：

| 演进层级 | 上游开源项目 / 固件 | 许可证 | 继承与使用的核心基础 |
| --- | --- | --- | --- |
| **1. 基础阅读固件源头** | [MindReset/read_pico_firmware](https://github.com/MindReset/read_pico_firmware) 及板级组件（`read_pico`、`read_pico_pmu`、`cst836u`、`fca9555`、`sc7a20h`、`e0470_epaper_waveform`） | Apache-2.0 | 最初的阅读器工程骨架、墨水屏显示刷新管线基础、E0470A01 4.7" 面板波形表与裁剪器，以及核心板级硬件抽象组件 |
| **2. 独立阅读系统演进** | [kiikoread（wegooo-cell/read-pico-reader）](https://github.com/wegooo-cell/read-pico-reader) | 分范围许可（截至 `v0.3.3-rc93` 为 Apache-2.0；此后明确标注的新增原创内容适用 `LicenseRef-Kiikoread-Personal-Study-1.0`） | 在 MindReset 固件之上深度演进的独立阅读系统，奠定了阅读排版、书架、锁屏样式、阅读手账、离线词典引擎、无线传书以及分范围许可政策（`LICENSE`）的基础 |
| **3. E4P 平台移植上游** | [chopper1026/mogo-e4p](https://github.com/chopper1026/mogo-e4p)（经 [AceInAndroid/mogo-e4p](https://github.com/AceInAndroid/mogo-e4p) 提交 `a28010a1c41ae642342d3e0d4fb3cea62d23c65f` 导入） | 沿用上游分范围许可 | Inkflow E4P 的直接源码导入快照，完成了 Metalio E-INK4 Plus（ESP32-S31）平台移植与阅读标注、Markdown 导出、在线听书等基础；Inkflow 在此之上继续独立演进纯白 UI 体系、排版主题与 `INKT1` 分享码、Lua 5.4 小程序中心与商店、原生 MCP AI 助手、云同步后端、Flutter 伴侣 App 与自托管网页刷机 |
| **4. 硬件原厂板级参考** | [CloudZao/Metalio-E-INK4-Plus](https://github.com/CloudZao/Metalio-E-INK4-Plus)（固定提交 `2f55cb1234baae4968982feb23e7a9001dac16f0`、`874538eb54f7f7eb593cd40cd1ba6dc8497226e7`、`2c1e5ef`） | MIT（Copyright (c) 2025 Shenzhen Xinzhi Future Technology Co., Ltd.） | 目标硬件 E-INK4 Plus（ESP32-S31）原厂参考实现：共享 I2C 总线锁与 STOP 分段重试、TCA9555、TPS65185 上电与 VCOM、SC7A20H 传感器与拾起中断、FT6336U 触摸与 V04 升级镜像/协议（本地增加身份校验、防降级保留新版与共享总线锁）、CX25601N 充电策略、PCF8563 RTC、BH1098G 蓝牙音频串口控制，以及 S31 浅睡 MPLL 唤醒校准与 PSRAM 时钟交接兼容 |

### 许可范围说明

- 本项目**不将整个固件或所有历史版本统称为单一许可**。
- 上游既有 Apache-2.0 代码、各第三方开源组件（MIT / BSD / ISC / OFL / Apache-2.0 / LGPL-3.0-or-later / CC0 等）以及历史已发布版本，均继续适用各自原有许可，不被任何新增条款削弱或撤销。
- 明确标注 `LicenseRef-Kiikoread-Personal-Study-1.0` 的新增原创部分，允许个人学习、研究、测试及官方未修改版本的个人非商业阅读；商用须取得相应权利人事先书面授权。
- LGPL-3.0-or-later 组件（`epdiy`、`libmobi` PalmDOC 子集）的修改、调试与重新链接权利均予保留。

---

## 二、我们借鉴与移植适配了哪些开源项目

| 项目 | 固定提交 / 版本 | 许可证 | 借鉴或移植适配的具体模块与边界 |
| --- | --- | --- | --- |
| **[CrossMux（0x1abin/crossmux）](https://github.com/0x1abin/crossmux)** | `1512e8e049f2b1a4efc7c004a5b1a93cbc5e3f9f` | MIT（含 Dave Allie / FreeInk / EEGO A4 / CrossPoint Reader 版权声明） | ① **BLE 蓝牙翻页器**：`components/ble_page_turner/` 的 HID 输入报告解析、原始按键边沿、自动重复与绑定持久化逻辑移植自 CrossMux 的 `BleKeyboardHost`，BLE 胶水层按 ESP-IDF NimBLE 回调模型重写；<br>② **渐进式 JPEG 灰度修复**：`components/jpegdec/src/jpeg.inl` 采纳 CrossMux 的 `scripts/jpegdec_patches/0001`、`0002` 与 `0003`（Leopoldo Pla）三项灰度渐进式解码补丁；<br>③ **普通文字翻页刷新**：参考其文字翻页表思路 |
| **FreeInk SDK** | `96de1be6ce08eb732909e6e8149af8f892b9a2c5` | MIT（Copyright (c) 2026 FreeInk） | `components/e0470_epaper_waveform/e0470_epaper_waveform.c` 中普通文字翻页波形表的组装逻辑移植自 FreeInk `libs/display/EpdiyLcd/src/e0470/e0470_epaper_waveform.c`；仅用于普通文字翻页，原厂 LUT、扫描时序与其他界面保持不变 |
| **[MokuMMk/MokuReader](https://github.com/MokuMMk/MokuReader/commit/1d7951ec303c320a154282f4e6a579f687d0dc4f)** | `1d7951ec303c320a154282f4e6a579f687d0dc4f` | Apache-2.0 | 关机滑条、电源控制圆钮与锁屏 PIN 密码键盘的**液态玻璃（Liquid Glass）**效果（高斯模糊、边缘折射与亮边高光）借鉴并适配自 MokuReader，本地针对 4bpp 墨水屏与 PSRAM 内存预算增加了缓存上限、局部快照恢复与退出释放机制 |
| **FSRS（Free Spaced Repetition Scheduler）** | 开源算法思想 | 开源间隔重复算法思想 | 官方背单词小程序「墨团背单词」（`com.inkflow.momovocab`）的 FSRS-Lite 遗忘曲线记忆调度借鉴了开源 FSRS 模型，以纯 Lua 5.4 独立编写，不捆绑外部二进制库 |

---

## 三、直接使用的开源组件、字体、图标与数据

### 3.1 墨水屏固件核心依赖（ESP32-S31 / C & C++）

| 组件 / 项目 | 版本 / 提交 | 许可证 | 用途说明 |
| --- | --- | --- | --- |
| [ESP-IDF](https://github.com/espressif/esp-idf) | v6.1 (`esp32s31`) | Apache-2.0 | Espressif 官方 SDK、FreeRTOS、Wi-Fi 6、NimBLE 蓝牙协议栈与外设驱动 |
| [epdiy](https://github.com/vroland/epdiy)（本地裁剪 fork） | v2.0.0 | LGPL-3.0-or-later | 墨水屏平行接口渲染与高层刷新引擎；波形由 `e0470_epaper_waveform` 独立提供 |
| [libmobi](https://github.com/bfabiszewski/libmobi)（PalmDOC 子集） | 0.12 (`906274205c`) | LGPL-3.0-or-later | 裁剪移植 `compression.c` / `buffer.c` 的只读有界 PalmDOC 解码器，用于传统 MOBI 解析（HUFF/CDIC 按公开规范独立编写） |
| [Lua](https://www.lua.org/)（未修改沙盒核心） | 5.4.7 | MIT | 剥离 `io`/`os`/`debug`/`loadlib` 后的安全标准库子集，驱动 InkApp 沙盒小程序中心 |
| [libwebp](https://chromium.googlesource.com/webm/libwebp)（解码子集） | 1.6.0 | BSD-style + Patent Grant | 未修改的可移植 C 解码子集（VP8 / VP8L / Alpha），解码 EPUB 静态 WebP 封面与插图 |
| [JPEGDEC](https://github.com/bitbank2/JPEGDEC)（本地裁剪 fork） | 1.8.4 | Apache-2.0 | 电子书渐进式（SOF2）JPEG 封面与插图解码（含上述 CrossMux 灰度补丁） |
| [minimp3](https://github.com/lieff/minimp3) | `48e3a085f0` | CC0-1.0 | 听书 MP3 解码（本地适配 PSRAM scratch 缓冲区） |
| [stb_truetype](https://github.com/nothings/stb) | v1.26 | Public Domain / MIT | TrueType / OpenType 字体解析与字形光栅化 |
| [pypinyin](https://github.com/mozillazg/python-pinyin)（字典数据） | 0.55.0 | MIT | 构建期生成离线书名拼音/首字母搜索表与系统拼音输入法反向索引 |
| [lunar-javascript](https://github.com/6tail/lunar-javascript) | 1.7.7 | MIT | 构建期生成固件只读离线农历与老黄历数据表 |
| [hyph-utf8 / tex-hyphen](https://github.com/hyphenation/tex-hyphen) | `dce23b4eb2` | 上游保留版权再分发许可 | 美式英语断词模式（`hyph-en-us.tex`），构建期编译为英文排版断词只读表 |
| [78/uart-uhci](https://github.com/78/uart-uhci) | 0.2.2 | Apache-2.0 | ESP32 UART UHCI DMA 控制器组件 |
| [espressif/esp_tinyusb](https://github.com/espressif/esp-usb) & TinyUSB | 2.3.0 / 0.21.0~5 | Apache-2.0 / MIT | USB 虚拟 U 盘（MSC）与 USB 设备协议栈 |
| [espressif/iot_eth](https://github.com/espressif/esp-iot-solution) | 0.1.0 | Apache-2.0 | Espressif 以太网接口驱动适配 |
| Espressif 托管组件（`cjson` 1.7.19 / `esp_jpeg` 1.3.1 / `libpng` 1.6.58 / `zlib` 1.3.2 / `qrcode` 0.2.0 / `cmake_utilities` 1.4.0） | 锁定版本 | MIT / Apache-2.0 / libpng / zlib | JSON 解析、基线 JPEG 与 PNG 图像解码、ZIP/DEFLATE 压缩及二维码生成 |

### 3.2 字体、图标与视觉素材

| 素材 / 项目 | 许可证 | 用途说明 |
| --- | --- | --- |
| [Noto Sans SC](https://fonts.google.com/noto/specimen/Noto+Sans+SC)（Medium 子集与常用汉字位图） | SIL OFL-1.1 | 固件内置系统界面字体与压缩常用汉字补充位图 |
| [霞鹜新晰黑屏显版（LXGW Neo XiHei Screen）](https://github.com/lxgw/LxgwNeoXiHei) | IPA Font License 1.0 | 推荐系统字体，**不内置完整 TTF**，由用户按需从国内 CTAN `lxgw-fonts` 镜像直接下载；固件仅内嵌三句离线预览样图 |
| [Chakra Petch](https://github.com/m4rc1e/Chakra-Petch) Bold | SIL OFL-1.1 | 锁屏时钟数字位图掩码 |
| [Libre Bodoni](https://github.com/googlefonts/Libre-Bodoni) 2.005 | SIL OFL-1.1 | 锁屏衬线数字子集与日历数字位图 |
| [Lucide Icons](https://lucide.dev/icons/)（含衍生自 [Feather Icons](https://github.com/feathericons/feather) 的图标） | ISC（Feather 部分为 MIT） | 固件 UI 矢量图标与本地 Wi-Fi 传书页面 SVG 符号子集（0.468.0） |
| [AnimateIcons](https://github.com/Avijit07x/animateicons)（含底层 Lucide / Feather / [Hugeicons](https://github.com/hugeicons/hugeicons)） | MIT / ISC | 翻页与圆形返回图标路径 |
| MiniMax H3 Image（离线生成阅读手账插画） | MiniMax H3 Community License Agreement | 6 幅 210×162 16 灰阶极简钢笔细线阅读手账插画为本地离线生成后处理，固件不含模型权重或推理代码；历史版本曾使用的 [PixelFX](https://github.com/patch-gg/pixelfx)（MIT）与 [Kenney 1-Bit Pack](https://kenney.nl/assets/1-bit-pack)（CC0-1.0）已不再内置，原许可保留供历史版本追溯 |

### 3.3 可选离线词典与云端词库（外置分发，不内置固件）

| 数据源 / 工具 | 许可证 | 用途说明 |
| --- | --- | --- |
| [ECDICT（skywind3000/ECDICT）](https://github.com/skywind3000/ECDICT) | MIT | 转换生成离线简明英汉/英英 `.mgdict` 词典包与「墨团背单词」云端 `MVD1` 词书数据基础 |
| [中文 / 英文维基词典（Kaikki / Wiktextract 提取）](https://kaikki.org/) | CC BY-SA 4.0 | 转换生成现代汉语与英英离线 `.mgdict` 词典包，分发包随附完整许可与词头署名历史 |
| [码谱汉语拼音辞典（mapull/chinese-dictionary）](https://github.com/mapull/chinese-dictionary) | MIT（上游声明） | 合并补充中文词语、成语与单字释义（上游注明部分收集语料原始来源无法确认） |
| [Unicode Unihan](https://www.unicode.org/reports/tr38/) | Unicode License v3 | 补充汉字读音、笔画与部首结构资料 |
| [OpenCC](https://github.com/BYVoid/OpenCC) | Apache-2.0 | 仅构建期宿主机使用，将词典释义转简体并生成查询别名；固件运行时无依赖 |

### 3.4 官网、网页刷机、云同步后端与伴侣 App

| 所属端 | 使用的开源组件 / 框架 | 许可证 | 用途说明 |
| --- | --- | --- | --- |
| **官网网页刷机**（`inkflow.zhangbing.tech/flash`） | [esptool-js](https://github.com/espressif/esptool-js) `0.7.1` | Apache-2.0 | 浏览器端 ESP32-S31 Web Serial 自托管在线刷机（零外部 CDN） |
| **官网网页刷机** | [pako](https://github.com/nodeca/pako) `2.1.0` | MIT | `esptool-js` 使用的 zlib 压缩库 |
| **官网构建 / 历史参考** | [esbuild](https://github.com/evanw/esbuild) · [ESP Web Tools](https://github.com/esphome/esp-web-tools) | MIT / Apache-2.0 | `esbuild` 仅构建期打包；ESP Web Tools 为历史刷机清单格式参考 |
| **云同步与商店后端**（Go） | Go 标准库、`github.com/jackc/pgx/v5`、`modernc.org/sqlite`、`golang.org/x/crypto` | BSD-3-Clause / MIT | 账号认证、6 位码配对、云端同步队列、InkApp 商店审核签发与 OTA 服务 |
| **Inkflow 伴侣 App**（Android / iOS） | [Flutter](https://github.com/flutter/flutter)、`flutter_riverpod`、`go_router`、`dio`、`flutter_blue_plus`、`bonsoir`、`archive`、`image`、`flutter_secure_storage`、`shared_preferences`、`crypto`、`image_picker`、`file_picker`、`path_provider`、`connectivity_plus`、`share_plus` | BSD-3-Clause / MIT / Apache-2.0 | 跨平台伴侣 App：BLE 唤醒、局域网 mDNS / 热点 / USB-C 传书、16 灰阶壁纸工坊、离线词典导入与手机代下固件推送 |

---

## 四、完整许可全文查看

各组件随仓保留的完整许可文本（Apache-2.0、LGPL-3.0、GPL-3.0、MIT、ISC、OFL-1.1、BSD、CC0-1.0 及分范围许可声明等）均自托管于官网开源许可页：

👉 **https://inkflow.zhangbing.tech/notices**

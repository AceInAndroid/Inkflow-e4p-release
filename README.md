# Inkflow 发布中心（Metalio E-INK4 Plus / ESP32-S31）

> **把屏幕还给文字，把折腾交给伴侣。**
>
> 本仓库为 **Inkflow 墨水屏固件** 与 **Inkflow 伴侣 App** 的官方二进制发布、校验清单与使用文档 / Wiki 中心（不含源代码）。

- **官方网站**：https://inkflow.zhangbing.tech/
- **在线网页刷机（Chrome / Edge 免装环境）**：https://inkflow.zhangbing.tech/flash
- **伴侣 App 介绍与高速直链**：https://inkflow.zhangbing.tech/companion
- **使用 Wiki 百科**：https://github.com/AceInAndroid/Inkflow-e4p-release/wiki
- **在线图文说明书**：https://inkflow.zhangbing.tech/manual/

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
- [完整 Wiki 知识库](https://github.com/AceInAndroid/Inkflow-e4p-release/wiki)
- [第三方组件许可声明](https://inkflow.zhangbing.tech/notices)

> 本固件面向 Metalio E-INK4 Plus（ESP32-S31）硬件独立开发，并非 MindReset 官方发布。

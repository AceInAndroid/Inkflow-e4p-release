# 离线词典与多通道传书

## 官方中英文离线词典直链下载（`dictionaries-v1.0.0`）

所有词典均为只读高速 `MGDICT v1` 格式，**无需解压**，下载后即可直接通过 **Inkflow 伴侣 App → 离线词典管理** 零云流量导入墨水屏，或拷贝至 TF 卡 `/sdcard/dictionaries/` 目录（最多支持 8 本并行管理与排序）。

### 中文离线词典（`zh`）

| 档位 | 文件名 | 词条数 | 体积 | 直链下载 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| **轻量版** | `chinese-lite.mgdict` | 115,963 | 14.9 MB | [下载](https://github.com/AceInAndroid/Inkflow-e4p-release/releases/download/dictionaries-v1.0.0/chinese-lite.mgdict) | 常用单字 + 高频现代词/成语，秒传秒查 |
| **普通版（推荐）** | `chinese-compact.mgdict` | 484,835 | 56.0 MB | [下载](https://github.com/AceInAndroid/Inkflow-e4p-release/releases/download/dictionaries-v1.0.0/chinese-compact.mgdict) | 现代汉语常用字词成语 + 精选例句，日常阅读首选 |
| **全量版** | `chinese.mgdict` | 669,689 | 67.3 MB | [下载](https://github.com/AceInAndroid/Inkflow-e4p-release/releases/download/dictionaries-v1.0.0/chinese.mgdict) | 中文维基 + 码谱 + Unihan 全量，适合古籍与生僻字考据 |

### 英文离线词典（英汉 `en_zh` + 英英 `en_en`）

| 档位 | 文件名 | 词条数 | 体积 | 直链下载 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| **英汉 · 轻量版** | `ecdict-zh-lite.mgdict` | 50,951 | 5.5 MB | [下载](https://github.com/AceInAndroid/Inkflow-e4p-release/releases/download/dictionaries-v1.0.0/ecdict-zh-lite.mgdict) | 牛津 3000 + 全考纲 + 高频前 2 万词 |
| **英汉 · 普通版（推荐）** | `ecdict-zh.mgdict` | 90,979 | 8.9 MB | [下载](https://github.com/AceInAndroid/Inkflow-e4p-release/releases/download/dictionaries-v1.0.0/ecdict-zh.mgdict) | 考纲/柯林斯 + 词频前 6 万与词形变形，英文阅读首选 |
| **英汉 · 全量版** | `ecdict-zh-full.mgdict` | 763,375 | 68.2 MB | [下载](https://github.com/AceInAndroid/Inkflow-e4p-release/releases/download/dictionaries-v1.0.0/ecdict-zh-full.mgdict) | ECDICT 全量词头与词形别名，适合专业/学术原著 |
| **英英 · 常用版** | `english-en.mgdict` | 77,841 | 10.6 MB | [下载](https://github.com/AceInAndroid/Inkflow-e4p-release/releases/download/dictionaries-v1.0.0/english-en.mgdict) | 纯英文原版释义，支持查词卡片「英汉 / 英英」一键切换 |

> 完整发布说明、SHA-256 校验值与开源词库许可溯源包请见：[dictionaries-v1.0.0 Release](https://github.com/AceInAndroid/Inkflow-e4p-release/releases/tag/dictionaries-v1.0.0)。

---

## 词典安装方式

1. **伴侣 App 零流量直推（推荐）**：手机下载 `.mgdict` → 打开伴侣 App「设备 → 离线词典管理 → 选择本地 `.mgdict` 离线词典」→ 自动校验 `MGDICT v1` 文件头与 CRC32 后 0 云流量写入 `/sdcard/dictionaries/`，无需重启即刻生效。
2. **TF 卡 / 虚拟 U 盘手动拷贝**：直接将 `.mgdict` 文件放入 TF 卡 `/sdcard/dictionaries/`，在墨水屏「笔记 → 词典库」即可排序、启停或删除。

---

## 四种零依赖传书方式

1. **伴侣 App 极速直传（推荐）**：支持批量上传 `EPUB / TXT / MOBI / AZW3`，局域网/热点单本最高 100 MB 且 0 云流量。
2. **设备内置纯白 Wi-Fi / 热点工作台**：在墨水屏打开「文件与传书」，同 Wi-Fi 或连接热点 `inkflow-XXXX`（口令 `inkflow1234`），浏览器打开屏幕提示地址即可传书、管理目录与配置 AI/TTS。
3. **USB 虚拟 U 盘**：进入「设置 → 存储与虚拟 U 盘」开启后直连电脑读写 TF 卡（刷机前请先安全弹出并关闭虚拟 U 盘）。
4. **TF 卡直拷**：直接将书籍放入 TF 卡一级目录即可自动识别为书架文件夹分类。

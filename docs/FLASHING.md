# 快速上手与刷机指南

## 方式一：官网在线网页刷机（推荐）

1. 使用电脑端 **Google Chrome** 或 **Microsoft Edge（89+）** 打开：https://inkflow.zhangbing.tech/flash
2. 使用支持**数据传输**的 USB 线将 Metalio E-INK4 Plus（ESP32-S31）直连电脑（请先确认墨水屏已关闭「USB 虚拟 U 盘」）。
3. 选择正式版 `v3.0.1`（或切换「本地固件包刷机」拖入从 Release 下载的 `.bin`），点击开始刷机并选择 Espressif USB 串口。
4. 浏览器自动核验芯片为 `ESP32-S31`（ID `0x20`）与 SHA-256，仅写入 `0x2000–0x510000`，**默认保留机内书库（`0xA10000`）与尾部 NVS（`0xFF8000`，含出厂面板 VCOM 标定）**，完成后硬件校验 MD5 并自动重启。

## 方式二：离线命令行刷机（esptool）

> **重要警告**：严禁执行 `erase-flash` 全片擦除，否则会清除尾部 NVS 中的出厂面板 VCOM 标定数据。

- 单文件合并包（从 `0x2000` 写入，止步 `0x510000` 之前）：
  ```sh
  esptool --chip esp32s31 -b 921600 write-flash 0x2000 inkflow-e4p-3.0.1-full.bin
  ```
- 仅更新主应用（从已有双 5 MiB 布局升级）：
  ```sh
  esptool --chip esp32s31 -b 921600 write-flash 0x10000 inkflow-e4p-update-3.0.1.bin
  ```
- 四件套分别烧录（解压 `inkflow-e4p-3.0.1-usb.zip` 后）：
  ```sh
  esptool --chip esp32s31 -b 921600 write-flash 0x2000 bootloader.bin 0x8000 partitions.bin 0xD000 ota_data_initial.bin 0x10000 firmware.bin
  ```

## 方式三：联网 OTA / 伴侣 App 推送升级

- **墨水屏直连 OTA**：连接 2.4 GHz Wi-Fi 后，进入「设置 → 系统升级」检查并安装 `v3.0.1`。
- **伴侣 App 0 流量快推**：在伴侣 App「系统升级中心」由手机下载并校验 SHA-256 后经局域网/热点推入墨水屏非活动 OTA 分区，再于墨水屏手动确认重启。

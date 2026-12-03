# Inkflow 伴侣 App 使用与五通道指南

## 下载与安装

- **Android（v1.0.0）**：
  - 官网高速直链：https://inkflow.zhangbing.tech/companion
  - GitHub Release 备用下载：https://github.com/AceInAndroid/Inkflow-e4p-release/releases/tag/companion-v1.0.0
- **iOS**：TestFlight 公测与 App Store 筹备中，即将开放。

## 免登录本地体验 vs 账号绑定

- **免登录本地体验**：打开 App 选择本地体验即可使用 339+ 在线精选壁纸库、全套创意工坊、16 灰阶透明书封制作台、局域网/热点/USB-C 推图传书、离线词典导入与书摘双向同步。
- **6 位码绑定**：登录账号并在墨水屏「设置 → 伴侣与云同步」输入 6 位码绑定后，额外解锁蓝牙 `0xFF10` 签名唤醒与跨网云端 R2 队列（50 MB 临时配额）。

## 五通道智能调度

1. **BLE 唤醒（0xFF10）**：手机发送 HMAC-SHA256 签名唤醒帧自动拉起墨水屏局域网/热点。
2. **局域网 mDNS（0 流量）**：同一 2.4 GHz Wi-Fi 下自动发现 `_inkflow-sync._tcp`，支持百兆电子书流式直传。
3. **热点 SoftAP（0 流量）**：无路由器时连接墨水屏热点 `inkflow-XXXX`（口令 `inkflow1234`），走 `192.168.4.1` 直传。
4. **USB-C OTG（纯离线）**：通过读卡器直接写入 TF 卡 `.readpico/sync/inbox.json` 并附完整 SHA-256。
5. **云端 R2 队列**：设备不在身边时压缩入队，设备下次联网自动拉取生效，支持左滑撤回。

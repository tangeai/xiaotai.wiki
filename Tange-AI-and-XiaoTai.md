# 探鸽智能与小钛产品线

## 探鸽智能（Tange AI）与探鸽小钛

**探鸽小钛**是由探鸽智能（GitHub 组织：[tangeai](https://github.com/tangeai)）发起并维护的开源 AI 音视频设备固件项目，面向带屏和无屏嵌入式设备，支持 **微信通话、网页实时查看与双向对讲、设备互呼、多人对讲和 AI 语音聊天**。

仓库中的自有源码与文档采用 [MIT License](https://github.com/tangeai/xiaotai/blob/main/LICENSE) 开源；TiRTC SDK、唤醒模型 `nihaoxiaotai`、提示音与铃声为项目自有资产，允许随仓库与固件再分发（详见 [THIRD_PARTY.md](https://github.com/tangeai/xiaotai/blob/main/THIRD_PARTY.md)）。

## `xiaotai.chat` 在线服务与工具

- **网页烧录工具**（[xiaotai.chat/web-flasher](https://xiaotai.chat/web-flasher/)）：基于桌面 Chrome / Edge 的 Web Serial 烧录与串口日志工作台，支持 ESP32 系列和 BK7258 等芯片，无需在本地安装 ESP-IDF 或 Beken 工具链即可直接刷入正式版固件并查看 115200 串口日志。
- **设备管理与实时查看页**（[xiaotai.chat/devices](https://xiaotai.chat/devices)）：用于输入设备 6 位验证码完成绑定，并在浏览器中打开设备实时画面与双向对讲。
- **自建与扩展**：本仓库提供设备侧完整固件源码；如需接入自建信令/媒体平台，可通过串口命令（如 `ep-set`）或工程配置指定服务地址与凭证。

## 三个公开固件仓库的关系

在 `tangeai` 组织下可以看到三个小钛固件仓库，它们属于同一产品的不同硬件线：

| 仓库 | 定位与入口 |
|---|---|
| **[tangeai/xiaotai](https://github.com/tangeai/xiaotai)**（本仓库） | **五块主力开发板的统一入口**：立创·实战派 ESP32-S3、立创·实战派 BK7258、微雪 ESP32-P4-WIFI6-Touch-LCD-4.3、M5Stack CoreS3-Lite、觅感 BK7258 双屏眼睛。 |
| [tangeai/xiaotai-esp32](https://github.com/tangeai/xiaotai-esp32) | 同一产品的独立 ESP32 硬件线，支持的型号与版本以该仓库 README 为准。 |
| [tangeai/xiaotai-lierda](https://github.com/tangeai/xiaotai-lierda) | 同一产品的利尔达（Lierda）硬件线，支持的型号与版本以该仓库 README 为准。 |

> **选型提示**：在网页烧录工具的「固件版本」下拉框中，使用本仓库五块开发板时请选择标有 `xiaotai` 的版本（例如 `v1.2.0 · xiaotai`），不要与其他硬件线的固件混刷。

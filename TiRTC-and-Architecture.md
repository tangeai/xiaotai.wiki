# TiRTC 与核心架构概念

## 什么是 TiRTC

**TiRTC** 是探鸽智能面向嵌入式物联网设备提供的实时音视频软件开发工具包，在小钛固件中负责设备与网页端（H5）、AI 服务、其他小钛设备以及微信通话之间的低延迟实时音视频传输。

- **协议与接入**：固件通过 **WHIP**（WebRTC-HTTP Ingestion Protocol）建立 TiRTC 媒体会话，配合 MQTT 信令通道完成设备在线状态、呼叫与房间控制。
- **统一 SDK 版本**：当前 v1.2.0 发布的五块开发板（ESP32-S3、ESP32-P4、BK7258）均使用 **TiRTC SDK 2.6.3**。
- **官方参考文档**：
  - [TiRTC 文档](https://docs.tange.ai/products/tirtc/)
  - [Thing Connect API 参考（tirtc-server-example）](https://github.com/tangeai/tirtc-server-example/blob/main/thing-connect/api-reference.md)

## 为什么不同开发板的音视频能力不同

小钛将**跨芯片可复用的产品状态与会话规则**放在 `product/`，将 **ESP-IDF / Beken 平台适配**放在 `platforms/`，而将 **引脚、屏幕、摄像头、音频芯片与硬件编解码能力**留在各板工程中：

- **ESP32-S3 系列**（立创·实战派 ESP32-S3、M5Stack CoreS3-Lite）：具备双麦/编解码与 AEC 回声消除，微信通话与设备互呼采用双向纯语音（A-law / 8 kHz），板载摄像头用于网页（H5）实时画面查看（MJPEG）。
- **ESP32-P4 系列**（微雪 4.3 寸触摸屏）：算力与内存资源更充裕（32 MB Flash / 32 MB PSRAM），支持微信音视频通话（H.264 上行 + MJPEG 下行）以及更高分辨率的网页实时查看。
- **BK7258 系列**（立创·实战派 BK7258、觅感双屏眼睛）：采用 Beken AVDK 独立 SDK 工程，支持 H.264 摄像头采集、微信语音通话、网页查看与 AI 对讲；其中觅感板采用双屏眼睛与实体按键交互。

## 媒体所有权与会话优先级

在嵌入式设备上，麦克风、扬声器和 TiRTC 连接属于独占资源。小钛在产品运行时层强制约束**同一时间只有一个媒体所有者**：

- H5 网页查看、AI 对讲、设备互呼、微信通话和多人对讲均通过统一的会话状态机仲裁，不能绕过运行时直接抢占硬件。
- 一对一通话（设备呼叫 / 微信通话）共用待接听槽；来电响铃提示不直接抢占媒体，直到用户明确接听后才执行平滑切换。

更多代码分层、逻辑流编号（如 H5 流 10/11/14/15、AI 流 1、微信通话流 0/1）与二次开发入口，请直接阅读主仓库的 [ARCHITECTURE.md](https://github.com/tangeai/xiaotai/blob/main/ARCHITECTURE.md)。

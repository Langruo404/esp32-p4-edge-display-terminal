# 硬件平台（Hardware Platform）

## 平台概述

本项目面向一块以 ESP32-P4 为主控的 7 英寸触控终端开发板。它同时具备显示、触摸、本地存储、有线网络、无线协处理器和摄像头扩展条件，适合用于边缘显示终端（Edge Display Terminal）和嵌入式人机界面（Embedded HMI）探索。

当前应用已完成显示、触摸、TF 卡和 RJ45 Ethernet 的板级验证。Wi-Fi 与摄像头仍需继续集成。

## 核心器件与接口

| 模块 | 硬件 / 接口 | 当前状态 |
|---|---|---|
| 主控 | ESP32-P4 | 已完成应用环境和板级适配 |
| 显示 | 7 英寸、1024×600 | 已验证 |
| 显示总线 | MIPI-DSI | 已验证 |
| 面板控制器 | JD9165 | 已验证 |
| 触摸控制器 | GT911，I2C | 已验证 |
| 本地存储 | TF / microSD，SDMMC 4-bit | 已验证读写 |
| 有线网络 | ESP32-P4 内部 EMAC + RMII + IP101 PHY | 已验证 DHCP |
| 无线网络 | ESP32-C6 协处理器路线 | 部分实现 / 实验中 |
| 摄像头 | 板载摄像头接口 | 原厂 demo 验证，当前应用未实现 |

## ESP32-P4 的项目角色

ESP32-P4 在本项目中负责：

- MIPI-DSI 显示输出
- LVGL 图形界面运行
- GT911 触摸数据处理
- TF 卡文件系统访问
- Ethernet 网络栈与事件处理
- UI 状态和终端业务逻辑

这类任务体现了 ESP32-P4 在高分辨率嵌入式显示、较大内存带宽和多外设协同场景中的定位。

需要明确的是，ESP32-P4 本身不直接承担当前项目的 Wi-Fi 主链路。无线方向依赖 ESP32-C6 与 Hosted 架构，现阶段仍在实验。

## 显示链路

显示数据路径可抽象为：

```text
LVGL rendering
  -> RGB565 frame buffer
  -> ESP32-P4 display driver
  -> MIPI-DSI / DPI video timing
  -> JD9165 panel controller
  -> 1024×600 LCD
```

板级适配需要同时处理：

- MIPI-DSI PHY 供电
- 面板复位与初始化命令
- 像素格式
- 水平和垂直时序
- 帧缓冲数量
- 刷新同步
- 背光 PWM

当前显示链路已在实机完成横屏显示验证。

## 触摸链路

触摸数据路径为：

```text
GT911 capacitive touch
  -> I2C
  -> ESP LCD touch driver
  -> LVGL input device
  -> UI event callbacks
```

验证重点包括触摸控制器初始化、坐标范围、横屏映射、点击事件以及息屏后的触摸唤醒行为。

## TF / SDMMC 链路

TF 卡使用 SDMMC 4-bit 模式，而不是低速 SPI 模式。当前应用已经验证：

- 存储供电初始化
- SDMMC host 和 slot 配置
- FAT 文件系统挂载
- 文件写入与读取
- 卸载和资源释放

当前实现主要用于 bring-up，不代表已经完成长期挂载、并发访问和掉电保护设计。

## RJ45 Ethernet 链路

有线网络结构为：

```text
ESP32-P4 internal EMAC
  -> RMII
  -> IP101 PHY
  -> RJ45
  -> DHCP network
```

当前已验证 PHY 初始化、链路事件、网络接口绑定和 DHCP 获取网络配置。HTTP 等上层协议尚未实现。

## 无线与摄像头边界

### Wi-Fi / ESP32-C6

无线方向计划通过 ESP32-C6、ESP-Hosted 和 Wi-Fi Remote 提供 Wi-Fi 能力。相关依赖和通信链路仍在实验中，因此不能描述为已完成 Wi-Fi 接入。

### 摄像头

硬件厂商 demo 已证明摄像头硬件链路具备可行性，但当前应用没有摄像头驱动、采集任务、预览页面或图像处理流程。

## English Summary

This project uses ESP32-P4 as the main controller for a 7-inch 1024×600 MIPI-DSI display terminal. The JD9165 display, GT911 touch controller, SDMMC storage, and IP101 RMII Ethernet path have been validated. ESP32-C6 Wi-Fi remains experimental, and the camera path has not been integrated into the current application.


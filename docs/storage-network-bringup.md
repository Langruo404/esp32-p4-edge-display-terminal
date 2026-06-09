# TF 存储与 Ethernet Bring-up

## 验证策略

存储与网络采用分层验证方式：

```text
hardware initialization
  -> driver ready
  -> basic read/write or link event
  -> filesystem or network interface
  -> application protocol
```

当前项目已完成 TF 文件读写和 Ethernet DHCP。HTTP、本地服务及 Agent 通信尚未实现。

## TF / SDMMC

### 硬件与驱动路径

TF 卡通过 ESP32-P4 的 SDMMC host 连接，使用 4-bit 总线和 FAT 文件系统。

```text
ESP32-P4 SDMMC host
  -> board-level storage power
  -> SDMMC 4-bit bus
  -> TF / microSD card
  -> FAT filesystem
  -> standard file I/O
```

### 已实现流程

当前一次性 probe 包含：

1. 创建存储供电控制。
2. 配置 SDMMC host 与 slot。
3. 挂载 FAT 文件系统。
4. 创建通用测试文件。
5. 写入合成测试内容。
6. 重新打开并读取。
7. 输出成功或失败状态。
8. 卸载文件系统并释放资源。

验证证明 SDMMC、卡片、文件系统和基本文件 I/O 链路可用。

### 当前边界

当前实现属于 bring-up probe，不等于完整存储服务。尚未覆盖：

- 长期挂载
- 多任务并发访问
- 文件写入互斥
- 意外拔卡处理
- 掉电保护
- 日志轮转
- 数据格式和版本迁移

如果后续需要保存终端配置或网络日志，应先抽象统一 storage service，而不是由多个任务直接访问挂载点。

## RJ45 Ethernet

### 硬件链路

Ethernet 使用：

- ESP32-P4 内部 EMAC
- RMII 接口
- IP101 PHY
- RJ45 物理接口

```text
application
  -> esp_netif
  -> ESP Ethernet driver
  -> internal EMAC
  -> RMII
  -> IP101 PHY
  -> RJ45 network
```

### 已实现流程

当前网络 probe 包含：

1. 初始化 `esp_netif`。
2. 创建默认事件循环。
3. 创建 EMAC 与 IP101 PHY 实例。
4. 安装 Ethernet driver。
5. 创建并绑定 Ethernet network interface。
6. 注册 link 和 IP 事件。
7. 启动 Ethernet。
8. 等待 DHCP 分配网络配置。
9. 对超时或失败执行 non-fatal 处理。

采用独立 FreeRTOS task 运行网络 probe，避免网络等待阻塞 LVGL UI。

### 已验证结果

- PHY 可以启动
- RJ45 link 事件可收到
- DHCP 能够获取 IP、netmask 和 gateway
- 网络失败不会直接终止 UI 主流程

公开文档不包含真实 MAC、IP、网关或串口日志。

## 当前网络能力边界

Ethernet DHCP 成功证明以下层次已经可用：

```text
physical link
  -> Ethernet driver
  -> network interface
  -> DHCP / IP configuration
```

它**不能自动证明**以下能力已经实现：

- DNS
- TCP 业务连接
- HTTP / HTTPS
- WebSocket
- MQTT
- inbound server
- 本地 Agent 服务
- MCP

这些能力必须分别实现和验证。

## Wi-Fi / ESP32-C6

Wi-Fi 计划通过 ESP32-C6 协处理器和 Hosted 架构接入。当前状态是：

- 已分析硬件通信路线
- 已识别 ESP-Hosted / Wi-Fi Remote 依赖方向
- 依赖和构建链路仍需稳定
- 尚未形成当前应用的可靠 Wi-Fi 主链路

因此 Wi-Fi 应标记为“部分实现 / 实验中”，不能与已验证的 RJ45 Ethernet 等同描述。

## 后续建议

1. 先基于 Ethernet 验证 DNS。
2. 增加简单出站 HTTP GET。
3. 再验证 HTTPS 与证书管理。
4. 抽象 network status，向 LVGL 安全传递状态更新。
5. 定义本地服务协议和重连策略。
6. 最后复用应用层协议到 Wi-Fi 链路。

## English Summary

The storage bring-up validates a 4-bit SDMMC TF card path with FAT mounting, file write, read-back, and unmount. The Ethernet bring-up validates the ESP32-P4 internal EMAC, RMII, IP101 PHY, link events, and DHCP configuration. HTTP, local services, Agent communication, and MCP are not implemented.


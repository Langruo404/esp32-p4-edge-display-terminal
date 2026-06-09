# Roadmap

## Roadmap 原则

Roadmap 用于说明后续方向，不用于扩大当前完成度。

当前可靠基线是：

- ESP-IDF 与 ESP32-P4 板级环境
- 7 英寸 MIPI-DSI 显示
- JD9165 面板
- GT911 触摸
- LVGL 9 中文状态页
- 中文字体子集
- TF / SDMMC 读写
- RJ45 Ethernet DHCP

以下阶段均尚未全部完成。

## Phase 1：整理公开工程基线

目标：

- 建立干净的公开源码子集
- 泛化板级命名和 UI 文案
- 添加许可证与第三方声明
- 建立可重复的字体和图片资源生成流程
- 添加最小构建、烧录和验证说明

当前 docs-first 仓库是这一阶段的第一步。

## Phase 2：摄像头链路

**当前状态：未实现。**

硬件厂商 demo 曾验证摄像头可工作，但当前应用尚未包含摄像头链路。

计划任务：

- 摄像头 sensor 初始化
- MIPI-CSI / ISP 数据链路
- frame buffer 生命周期管理
- LVGL 预览页面
- 分辨率和像素格式转换
- 与显示刷新、PSRAM 和 PPA 资源协调
- 单帧采集接口

验收标准应是当前应用内可重复预览和采集，而不是仅引用厂商 demo。

## Phase 3：Wi-Fi / ESP32-C6

**当前状态：部分实现 / 实验中。**

计划路线：

```text
ESP32-P4
  -> hosted transport
  -> ESP32-C6
  -> Wi-Fi network
```

计划任务：

- 固定 ESP-Hosted 与 Wi-Fi Remote 版本
- 稳定依赖获取和构建
- 验证协处理器通信
- Wi-Fi scan
- 安全读取网络配置
- 连接、DHCP 和断线重连
- 与 Ethernet 共用统一 network interface abstraction

在上述验收完成前，不把 Wi-Fi 描述为主链路已打通。

## Phase 4：HTTP / HTTPS

**当前状态：未实现。**

计划按以下顺序验证：

1. DNS lookup
2. 简单出站 HTTP GET
3. 超时和失败处理
4. HTTPS certificate bundle
5. 结构化响应解析
6. 网络状态更新到 UI

初期只做出站请求，不开放未经认证的 inbound server。

## Phase 5：本地服务控制显示

**当前状态：未实现。**

目标是让 PC、家庭服务器或边缘网关通过受控接口更新终端显示内容。

可能的数据模型：

```json
{
  "view": "status",
  "title": "设备状态",
  "message": "网络连接正常",
  "level": "info"
}
```

该示例是合成协议草案，不代表当前已有服务实现。

需要设计：

- 允许显示的 UI 类型
- 消息 schema 与版本
- 输入长度和字符限制
- 鉴权与重放保护
- 断线和离线状态
- UI 线程安全更新
- 错误消息降级

## Phase 6：Agent 控制显示

**当前状态：未实现。**

Agent 不应直接操作 LVGL 对象。更合理的结构是：

```text
AI Agent
  -> local gateway / policy layer
  -> validated display command
  -> device communication protocol
  -> UI state adapter
  -> LVGL
```

中间层负责权限、数据校验、内容裁剪和设备状态管理。这样可以避免模型输出直接进入底层 UI 或设备控制接口。

可能场景包括：

- 任务状态展示
- 设备告警摘要
- 本地服务运行状态
- 结构化通知
- 受控的操作确认页面

这些均属于后续探索方向。

## Phase 7：MCP 接入

**当前状态：未实现。**

MCP 是否应直接运行在终端上，需要根据内存、网络、安全和系统职责评估。候选架构包括：

### 方案 A：MCP 位于本地网关

```text
MCP client / Agent
  -> MCP server on local gateway
  -> device-specific protocol
  -> ESP32-P4 terminal
```

优点是凭据、工具权限和复杂协议集中在资源更充足的网关侧。

### 方案 B：终端提供受限工具接口

终端只暴露少量经过验证的能力，例如：

- 查询设备状态
- 更新状态页
- 设置亮度
- 请求显示固定类型通知

即使采用该方案，也需要鉴权、速率限制、参数校验和故障隔离。

目前没有 MCP client、MCP server 或已完成的 MCP 工具调用链路。

## Phase 8：工程化与稳定性

长期方向包括：

- 统一 storage / network / UI service
- 配置管理
- watchdog 与故障恢复
- OTA 与回滚
- 安全启动和固件签名
- 自动化构建
- 硬件在环测试
- 长时间运行与内存监控
- 工业或车载场景下的启动时间、可靠性和异常策略分析

这些能力决定项目能否从技术原型进一步演进为可维护系统。

## English Summary

The roadmap covers source sanitization, camera integration, ESP32-C6 Wi-Fi, HTTP/HTTPS, local display services, Agent-controlled content, MCP evaluation, and production-oriented reliability work. Camera, HTTP, local services, Agent control, and MCP are not implemented today; Wi-Fi remains experimental.


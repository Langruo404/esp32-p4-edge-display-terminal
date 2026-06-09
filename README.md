# ESP32-P4 Edge Display Terminal

> 基于 ESP32-P4、ESP-IDF 与 LVGL 的 7 英寸触控显示终端 bring-up 记录。
> A docs-first bring-up case study for a 7-inch ESP32-P4 touch display terminal.

## 项目定位（Overview）

这是一个围绕 ESP32-P4 7 英寸触控开发板展开的嵌入式显示终端原型。项目重点不是包装成完整产品，而是记录一条可验证的硬件与 UI bring-up 路径：从板级资料阅读、显示与触摸链路验证，到 LVGL 中文 UI、TF 存储和 Ethernet 网络连通性测试。

当前公开仓库采用 docs-first 形式，只整理技术路线、验证结果、工程边界和后续计划，不迁移原始源码、原厂备份、私有 UI 素材或设备数据。

这个项目主要用于说明：

* 如何基于 ESP-IDF 组织 ESP32-P4 显示终端项目；
* 如何完成 MIPI-DSI 屏幕、GT911 触摸与背光等板级 bring-up；
* 如何在 LVGL 中实现中文状态页、触摸交互和基础状态切换；
* 如何验证 TF / SDMMC 存储与 RJ45 Ethernet DHCP 网络链路；
* 后续如何向本地服务或 Agent 控制显示内容的方向扩展。

## 当前完成度（Current Status）

| 能力 | 状态 | 说明 |
|---|---|---|
| ESP-IDF 项目环境 | 已实现 | 已建立面向 ESP32-P4 的 ESP-IDF 应用结构与构建配置 |
| ESP32-P4 板级适配 | 已实现 | 已整理显示、触摸、背光、存储和 Ethernet 所需的板级参数 |
| 7 英寸显示 | 已实现并验证 | 1024×600、MIPI-DSI、RGB565 显示链路 |
| JD9165 面板 | 已实现并验证 | 完成面板初始化、显示时序与背光控制 |
| GT911 触摸输入 | 已实现并验证 | 通过 I2C 接入 LVGL 输入设备 |
| LVGL 9 中文 UI | 已实现并验证 | 状态页、触摸交互、动画、空闲息屏与触摸唤醒 |
| 中文字体子集 | 已实现 | 按界面所需字符生成嵌入式字体资源 |
| RGB565 图片资源流程 | 已实现 | 验证图片转换与 LVGL 静态资源接入流程 |
| TF / SDMMC | 已实现并验证 | 完成 4-bit SDMMC 挂载、写入、读取与卸载 |
| RJ45 Ethernet | 已实现并验证 | IP101 PHY、RMII、DHCP 获取网络配置 |
| Wi-Fi / ESP32-C6 | 部分实现 / 实验中 | 已完成技术路线分析，当前未形成稳定主链路 |

## 未实现边界（Not Implemented）

以下能力**不属于当前已完成功能**：

- 当前应用中的摄像头链路：硬件厂商 demo 曾验证摄像头可用，但尚未集成到当前应用。
- HTTP / 本地服务：当前只完成 Ethernet DHCP bring-up，尚未实现 HTTP 请求或本地服务协议。
- Agent 控制显示：属于后续系统方向，尚无已完成的设备控制接口。
- MCP 接入：尚未实现 MCP client、server 或工具调用链路。
- 完整产品能力：尚未覆盖量产测试、OTA、安全启动、长期稳定性、故障恢复和整机认证。

## 硬件平台（Hardware Platform）

核心硬件链路包括：

- ESP32-P4 主控
- 7 英寸 1024×600 显示面板
- MIPI-DSI 显示接口
- JD9165 面板控制器
- GT911 电容触摸控制器
- TF / microSD 卡槽，使用 SDMMC 4-bit
- RJ45 Ethernet，使用内部 EMAC、RMII 与 IP101 PHY
- ESP32-C6 无线协处理器路线，目前处于实验阶段
- 摄像头硬件路线，目前未集成到当前应用

详细说明见 [硬件平台](docs/hardware-platform.md)。

## 系统架构（System Architecture）

```text
+---------------- Application Layer ----------------+
| LVGL status page / touch interaction / UI state   |
| Future: local service or Agent display commands   |
+---------------- Service Layer --------------------+
| UI state management | storage probe | network probe|
+---------------- Driver & BSP Layer ---------------+
| LVGL port | display | touch | backlight | SDMMC   |
| Ethernet EMAC / RMII / PHY                         |
+---------------- Hardware -------------------------+
| ESP32-P4 | JD9165 | GT911 | TF card | IP101       |
+---------------------------------------------------+
```

当前系统以单板 bring-up 和功能验证为主。架构图中的 Agent 控制属于后续接口方向，不代表已经完成。

## 显示与触摸 Bring-up

显示链路使用 ESP32-P4 MIPI-DSI 外设驱动 1024×600 面板。板级适配重点包括：

- MIPI-DSI PHY 供电与总线初始化
- JD9165 初始化命令与 DPI 视频时序
- RGB565 像素格式与多帧缓冲
- 背光 PWM 控制
- GT911 I2C 总线与坐标范围
- LVGL display / input device 对接
- 横屏方向、触摸坐标和刷新稳定性验证

详见 [显示与触摸 Bring-up](docs/display-touch-bringup.md)。

## LVGL 中文 UI 与字体子集

当前应用已验证：

- LVGL 9 状态页
- 通用设备状态文案
- 触摸进入和退出 UI 状态
- 淡入、淡出与位移动画
- 操作反馈提示
- 空闲计时息屏
- 触摸唤醒与误触抑制
- 中文字体子集（Chinese Font Subsetting）
- RGB565 图片静态资源接入

公开仓库不包含私有 UI、原始图片、字体文件或生成的大体积 C 数组。详见 [LVGL 中文 UI](docs/lvgl-chinese-ui.md)。

## TF 存储与 Ethernet Bring-up

存储侧已经完成 SDMMC 4-bit 模式下的 TF 卡挂载、文件写入、读取校验和卸载。

网络侧已经完成 IP101 PHY 与内部 EMAC 的 RMII 初始化、链路事件处理和 DHCP 获取网络配置。当前验证边界停留在网络接口和 IP 层，不把 HTTP、云服务或 Agent 通信描述为已实现。

详见 [存储与网络 Bring-up](docs/storage-network-bringup.md)。

## 公开版本说明（Public Release Notes）

本仓库不公开：

- 原厂固件与 flash 备份
- 私有项目 Git 历史
- 设备唯一信息与真实运行日志
- 私有 UI 文案和用户语境
- 图片、插画、字体及其生成数组
- `build/`、`managed_components/` 和 vendor demo
- Wi-Fi 凭据、token、API key 或其他 secret

选择 docs-first 是为了在保留工程证据和技术边界的同时，避免混入设备数据、第三方大文件和授权不明确的素材。详见 [公开版本说明](docs/public-release-notes.md)。

## Roadmap

后续计划按以下顺序推进：

1. 摄像头链路：在当前应用中完成采集、预览和资源生命周期管理。
2. Wi-Fi / ESP32-C6：稳定 ESP-Hosted / Wi-Fi Remote 依赖和通信链路。
3. HTTP：先完成受控的出站 HTTP / HTTPS 请求。
4. 本地服务协议：定义设备状态与显示指令的数据模型。
5. Agent 控制显示：由本地服务向终端发送结构化显示内容。
6. MCP：在系统架构稳定后评估 MCP 的角色与安全边界。

所有 Roadmap 项均不代表当前已经完成。详见 [Roadmap](docs/roadmap.md)。

## What I Learned

- 板级适配应从硬件资料、厂商示例和实机日志交叉验证，而不是只依赖单一来源。
- 显示和触摸 bring-up 需要同时考虑供电、时序、缓冲、旋转、坐标映射和 UI 线程模型。
- 嵌入式中文 UI 的关键不只是“能显示中文”，还包括字符集合、字体体积、资源生成与可维护性。
- 网络链路应分层验证：先 link，再 DHCP/IP，最后才是 DNS、HTTP 和业务协议。
- 作品集应明确区分已实现、实验中和 Roadmap，避免把系统方向描述成已交付能力。

## 文档索引

- [硬件平台](docs/hardware-platform.md)
- [显示与触摸 Bring-up](docs/display-touch-bringup.md)
- [LVGL 中文 UI](docs/lvgl-chinese-ui.md)
- [存储与网络 Bring-up](docs/storage-network-bringup.md)
- [公开版本说明](docs/public-release-notes.md)
- [Roadmap](docs/roadmap.md)


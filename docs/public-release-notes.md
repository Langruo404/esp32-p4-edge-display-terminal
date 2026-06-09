# 公开版本说明（Public Release Notes）

## 为什么采用 Docs-first

当前仓库是求职 / 实习作品集版本，目标是让面试官能够快速判断：

- 项目解决了什么问题
- 已经完成哪些硬件和软件验证
- 使用了哪些嵌入式技术
- 工程边界是否清楚
- 后续系统方向是否合理

因此本阶段选择 docs-first，而不是直接公开整个私有开发仓库。

## 公开内容

当前公开仓库包含：

- 项目定位与完成度
- 硬件平台说明
- 显示和触摸 bring-up 方法
- LVGL 中文 UI 与字体子集思路
- TF / SDMMC 读写验证
- RJ45 Ethernet DHCP bring-up
- 未实现功能和 Roadmap
- 公开边界与工程复盘

这些内容来自对私有实现的抽象总结，不复制真实运行数据和大段源码。

## 明确不公开的内容

### 原厂固件与设备备份

不公开：

- factory firmware
- flash dump
- 原厂备份校验信息
- 分区中的设备数据

原因：备份可能包含厂商内容、设备配置或其他不适合再分发的数据。

### 原始 Git 历史

公开仓库使用独立、干净的 Git 历史，不复制私有仓库提交记录。

原因：

- 历史中可能出现已删除的私人文案
- 大文件即使在当前分支删除，仍可能保留在历史对象中
- 早期实验记录不一定适合作为公开工程叙事

### 私有 UI 和素材

不公开：

- 私有 UI 文案
- 真实用户语境
- 原始图片和插画
- 调试预览图
- 授权状态不明确的视觉素材
- 图片转换后的大体积 C 数组

公开示例只使用“系统在线”“存储已就绪”等通用合成状态。

### 字体文件与生成结果

不公开：

- 原始字体文件
- 私有字符集合
- 生成后的字体 C 文件

未来如公开源码，将选择许可证清晰的字体，并同时记录来源、许可证和可复现的生成步骤。

### 第三方与生成目录

不公开：

- `vendor-demos/`
- `managed_components/`
- `build/`
- 编译生成的 BIN、ELF、MAP
- 调试日志

第三方依赖应通过组件清单或包管理器重新获取，而不是复制完整 vendor 目录。

### 设备与环境信息

不公开：

- 设备 MAC 或序列号
- 真实 IP、网关和网络拓扑日志
- 本地绝对路径
- 串口设备记录
- Wi-Fi 凭据
- API key、token、secret

## 能力声明规则

公开文档统一使用以下状态：

- **已实现**：当前应用中存在实现，并完成过对应硬件或功能验证。
- **部分实现 / 实验中**：已有分析或实验代码，但尚未形成稳定主链路。
- **未实现 / Roadmap**：属于后续方向，不作为当前成果。

当前能力分类：

| 分类 | 能力 |
|---|---|
| 已实现 | ESP-IDF、ESP32-P4 板级适配、显示、触摸、LVGL 中文 UI、字体子集、TF / SDMMC、Ethernet DHCP |
| 部分实现 / 实验中 | Wi-Fi / ESP32-C6 |
| 未实现 / Roadmap | 当前应用摄像头、HTTP、本地服务、Agent 控制显示、MCP |

## 后续源码公开条件

当满足以下条件后，可以考虑迁移部分关键源码：

1. UI 文案和标识全部泛化。
2. 图片素材替换为自制或授权明确的资源。
3. 字体许可证与生成流程明确。
4. 板级代码不包含设备唯一信息。
5. 第三方依赖改为声明式获取。
6. 添加最小构建说明和版本约束。
7. 对公开分支进行独立凭据扫描。

## English Summary

This repository uses a docs-first release strategy. It intentionally excludes factory firmware, flash backups, private Git history, personal UI content, artwork, fonts, generated arrays, vendor trees, build outputs, real logs, and device identifiers. Only abstracted engineering evidence, validation scope, and roadmap information are published.


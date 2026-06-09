# LVGL 中文 UI 与字体子集

## UI 目标

当前 UI 的目标是验证一个嵌入式状态终端所需的基础交互，而不是实现完整应用生态。

页面使用通用设备状态，例如：

- “系统在线”
- “网络连接正常”
- “存储设备已就绪”
- “功能正在开发中”

这些合成文案用于说明状态展示能力，不对应真实用户、家庭或私人使用语境。

## LVGL 9 页面结构

当前状态页包含以下层次：

```text
active screen
  -> background layer
  -> idle visual layer
  -> menu / status layer
  -> title
  -> primary status
  -> secondary status
  -> action entries
  -> temporary feedback message
```

UI 对象通过统一状态管理进行显示、隐藏和动画切换，避免每个按钮自行维护互相冲突的页面状态。

## 交互状态

状态模型可抽象为：

| 状态 | 行为 |
|---|---|
| Booting | 完成显示、触摸和 LVGL 初始化 |
| Idle | 显示简化待机页面 |
| Menu | 展示状态信息和功能入口 |
| Screen Off | 关闭背光，保留系统运行 |

用户触摸待机页面后进入状态页。无操作一段时间后，状态页返回待机状态；更长时间无操作后关闭背光。

## 触摸与误触控制

息屏后的第一次触摸用于唤醒屏幕。为避免同一次触摸同时触发按钮，UI 会短暂抑制紧随唤醒事件产生的点击。

该设计体现了嵌入式 UI 中“触摸输入（Touch Input）不只是按钮回调”的问题：还需要处理电源状态、事件传播、手势时序和误触。

## 动画

当前使用轻量的 LVGL 动画：

- opacity 淡入淡出
- vertical translation 位移
- 延迟进入
- 动画完成后隐藏对象

动画主要服务于状态切换反馈，没有引入复杂页面框架。这样可以控制对象数量、内存占用和维护成本。

## 中文字体子集（Chinese Font Subsetting）

完整中文字体通常不适合直接放入资源受限的嵌入式固件。当前方案根据 UI 所需字符生成字体子集，只保留实际使用的字形。

流程可抽象为：

```text
licensed source font
  -> collect UI character set
  -> LVGL font converter
  -> generated glyph bitmap and metadata
  -> compile into firmware
```

字体子集的工程价值包括：

- 降低 flash 占用
- 减少无用字形
- 固定 UI 字符覆盖范围
- 让字体资源与界面文案版本对应

需要注意：公开版本不包含原字体文件，也不包含私有项目中生成的字体 C 文件。未来迁移源码时，应选用授权明确的字体，并在仓库中记录许可证和生成命令。

## RGB565 图片资源流程

项目已验证将图片转换为适合 LVGL 和显示面板的 RGB565 静态资源。流程可抽象为：

```text
source artwork
  -> crop / resize / color adjustment
  -> RGB565 conversion
  -> LVGL image descriptor
  -> firmware resource
```

公开仓库不包含原始图片、插画和生成的大体积数组，因为这些内容可能涉及授权、隐私和仓库体积问题。

后续公开源码时，更合理的方式是：

- 使用自制或许可证清晰的占位素材
- 保留可重复执行的资源转换脚本
- 不提交调试预览和中间文件
- 视体积决定提交生成结果还是在构建时生成

## 已实现与未实现

### 已实现

- LVGL 9 基础状态页
- 中文文本显示
- 中文字体子集
- 触摸状态切换
- 动画与临时反馈
- 空闲返回
- 背光息屏与触摸唤醒
- RGB565 图片资源接入流程

### 未实现

- 远程动态下发 UI schema
- 本地服务控制页面内容
- Agent 控制显示
- MCP 接入
- 完整多应用窗口系统

## English Summary

The LVGL 9 UI validates Chinese text rendering, font subsetting, touch-driven state transitions, lightweight animations, idle screen timeout, backlight power-off, and touch wake-up. Image assets can be converted to RGB565 resources, but private artwork, source fonts, and generated arrays are intentionally excluded from this public repository.


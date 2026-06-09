# 显示与触摸 Bring-up

## 目标与验证范围

显示与触摸板级适配（Board Bring-up）的目标是建立一条稳定、可重复验证的交互链路：

```text
ESP32-P4 boot
  -> panel initialization
  -> 1024×600 image output
  -> GT911 touch input
  -> LVGL event response
```

当前已经完成实机显示、横屏方向、触摸输入和 LVGL 交互验证。

## Bring-up 方法

项目采用分阶段验证方式，避免在问题来源尚未明确时同时修改多个底层模块。

### 1. 固定硬件基线

首先从硬件资料和厂商示例中确认：

- 主控型号与支持的外设
- 面板控制器型号
- 显示分辨率与物理方向
- MIPI-DSI lane 和视频时序
- LCD reset 与背光控制
- GT911 使用的 I2C 总线

这些信息形成板级配置基线。后续 UI 开发尽量不直接改动面板初始化命令和视频时序。

### 2. 初始化显示供电与背光

显示 bring-up 不只是创建 panel handle，还需要处理：

- MIPI-DSI PHY 的供电
- 面板复位
- 背光 PWM 初始化
- 启动阶段先关闭背光，避免显示未准备完成时出现异常画面
- 完成 LVGL 初始化后再打开背光

背光被设计为独立板级能力，可用于亮度控制、空闲息屏和触摸唤醒。

### 3. 初始化 MIPI-DSI 与 JD9165

显示配置采用：

- 1024×600 逻辑分辨率
- RGB565 像素格式
- MIPI-DSI 显示总线
- JD9165 面板驱动
- DPI 视频模式
- 多帧缓冲与刷新同步

验证过程中重点关注：

- 面板是否稳定点亮
- 是否存在方向错误
- 图像颜色是否正常
- 是否出现持续闪烁或撕裂
- LVGL 获取的水平和垂直分辨率是否正确

### 4. 初始化 GT911 触摸

GT911 通过 I2C 接入，坐标范围与屏幕分辨率保持一致。触摸验证分为两层：

1. 驱动层能够读取触点。
2. LVGL 能够收到点击、按下和释放事件。

如果显示正常但触摸位置错误，排查重点是 `swap_xy`、`mirror_x`、`mirror_y` 和 UI 旋转配置，而不是立即修改面板时序。

### 5. 接入 LVGL

显示和触摸句柄被交给 LVGL port：

```text
display handle -> LVGL display
touch handle   -> LVGL input device
```

刷新同步回调用于协调显示传输和 LVGL 渲染。UI 更新通过 LVGL 线程锁保护，避免多个任务直接并发操作对象树。

## 已验证状态

- 7 英寸 1024×600 横屏显示正常
- MIPI-DSI 与 JD9165 初始化正常
- RGB565 输出正常
- GT911 触摸可用
- 触摸坐标与横屏 UI 一致
- LVGL 点击事件可触发状态切换
- 背光可由软件开关
- 空闲息屏后可通过触摸唤醒

## 工程经验

### 不把所有问题归因于 UI

黑屏可能来自供电、复位、背光、时序或 framebuffer；触摸无响应可能来自 I2C、坐标转换或事件对象配置。应分层检查，而不是只修改页面代码。

### 保持底层配置稳定

显示链路稳定后，面板命令、MIPI 时序和 LVGL port 应视为受控模块。新增页面和网络功能不应顺手调整底层显示参数。

### 记录验证边界

“屏幕点亮”不等于完成显示系统。当前验证覆盖基本显示、触摸和交互，但尚未进行长时间压力测试、温度测试、EMC 验证或量产一致性测试。

## 抽象后的实现模块

私有实现按以下职责拆分：

```text
components/board_<board>/
  board_<board>.c       # display, touch, backlight initialization
  include/board_<board>.h

main/
  lvgl_port_v9.c        # LVGL display/input integration
  app_main.c            # application initialization and UI startup
```

公开仓库不复制上述源码，只保留设计与验证说明。

## English Summary

The display and touch bring-up validates a 1024×600 MIPI-DSI panel driven by JD9165 and a GT911 touch controller connected over I2C. The implementation covers panel power, reset, timing, RGB565 frame buffers, LVGL integration, touch mapping, backlight control, screen timeout, and touch wake-up.


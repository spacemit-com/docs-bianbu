---
sidebar_position: 3
---

# Bianbu V4.0 更新说明

基于Ubuntu 26.04源码构建

Bianbu 4.0源：

```
Types: deb
URIs: https://archive.spacemit.com/bianbu4/
Suites: resolute resolute-security resolute-updates resolute-backports resolute-porting resolute-customization
Components: main universe restricted multiverse
Signed-By: /usr/share/keyrings/bianbu-archive-keyring.gpg
```

- 使用此源即可安装到后续的 V4.0.x（如 V4.0.1）发布的包。
- 如需下载源码，请将`Types: deb`改成`Types: deb deb-src`。

## V4.0.10 更新说明

发布日期：2026-12-30

**板级支持包（BSP）版本**：[V1.1.1](https://www.spacemit.com/community/document/info?lang=zh&nodepath=software/SDK/buildroot/k3_buildroot/release_notes/bl-v1.1.y.md)

### LXQt 桌面

- 软件源新增 NetBird 客户端（`netbird`）和图形界面（`netbird-ui-gtk3`），可用于远程访问内网设备。
- 修复了使用远程桌面客户端时音量面板无响应的问题。
- 改进了 x86 应用在 RISC-V 平台上的兼容性和运行性能。

### Bianbu 基础组件

- K3 的 UEFI 固件现支持通过 ACPI（高级配置与电源接口）启动系统。
- Linux 内核从 6.18.3 升级到 6.18.58，OpenSBI 升级到 1.9。
- 修复了通过 DisplayPort 连接的显示器有时无法点亮的问题。
- 将 USB 设为第二启动介质时，插入 USB 设备不再导致烧录速度异常。

### 镜像与在线升级

- [下载 K3 的 LXQt 和 Minimal 镜像](https://archive.spacemit.com/image/k3/version/bianbu/v4.0.10/)
- 截至 2026-12-30，V4.0.10 尚未开放在线升级。使用 U-Boot 启动的设备可在线升级至 V4.0.9。

## V4.0.9 更新说明

发布日期：2026-12-08

对应的**BSP**版本：[V1.0.11](https://spacemit.com/community/document/info?lang=zh&nodepath=software/SDK/buildroot/k3_buildroot/release_notes/bl-v1.0.y.md)

### LXQt桌面

- 修复锁屏解锁后系统无法正常休眠的问题
- 修复锁屏界面偶发不显示的问题，锁屏服务未就绪时不再直接放行
- 修复多屏重新配置后鼠标位置错乱、窗口标题与窗口生命周期异常的问题
- 修复音量调节操作超时后音量面板失去响应的问题
- 优化 x86 应用在 RISC-V 平台上的运行兼容性与性能

### Bianbu 基础组件

- 修复登录界面反复激活造成的卡顿，堵住升级流程中可能进入 root shell 的不安全输入
- 新增 OpenCV 4.10 计算机视觉库
- 优化 RISC-V 上的字符串处理与 Base64 编解码性能

### AI推理
- ONNX 4 线程：较 v4.0.8 变快 20.36%
- ONNX 8 线程：较同版本 4 线程变快 24.65%

## V4.0.8 更新说明

发布日期：2026-10-22

对应的**BSP**版本：[V1.0.10](https://spacemit.com/community/document/info?lang=zh&nodepath=software/SDK/buildroot/k3_buildroot/release_notes/bl-v1.0.y.md)

### LXQt桌面

- 新增桌面日程功能，并可通过任务栏时钟查看和管理日程
- 优化插拔外接显示器时，显示设置自动刷新显示器列表
- 修复任务栏时间每秒重复刷新导致的界面卡顿问题
- 修复部分界面控件释放显卡资源不当可能造成显示异常的问题

### Bianbu 基础组件

- 新增 SpacemiT K3 启动早期 PowerVR GPU 预热功能
- 新增 8852bs 无线网卡固件自动加载支持

### AI
- 增加llama新后端调用方式，保留旧后端调用方法，主流 LLM 模型在后端升级后，prefill 吞吐（PP128）平均提升约 13%，decode 吞吐（TG128）平均提升约 6%
- file2md 提高文件转markdown的速度与质量

## V4.0.7 更新说明

发布日期：2026-9-16

对应的**BSP**版本：[V1.0.8](https://spacemit.com/community/document/info?lang=zh&nodepath=software/SDK/buildroot/k3_buildroot/release_notes/bl-v1.0.y.md)

### LXQt桌面

- 修复gnome-system-monitor瞬时虚高毛刺显示问题

### Bianbu 基础组件
- 修复UEFI固件OTA启动异常问题
- 修复UEFI固件执行`update-grub`后无法正常启动问题
- 修复adbd在总线重置后异常掉线问题

## V4.0.6 更新说明

发布日期：2026-8-26

对应的**BSP**版本：[V1.0.7](https://spacemit.com/community/document/info?lang=zh&nodepath=software/SDK/buildroot/k3_buildroot/release_notes/bl-v1.0.y.md)

### LXQt桌面主要更新

- 修复snapshot快速点击快门导致窗口最大化的问题
- 修复亮度控制不可用时，背光插件卡住问题
- 修复lxqt-seeseion重置失败、删除按钮不合理以及滑动行为异常的问题
- 修复网络applet移除标题栏后窗口无法拖动
- 更新以太网和Wi-Fi设置的中文翻译

### 基础组件主要更新

- 修复wlroot休眠后黑屏问题
- 修复了以太网连接列表中偶尔会异常多出多余有线网络连接的问题

## V4.0.4 更新说明

发布日期：2026-7-23

对应的**BSP**版本：[V1.0.5](https://spacemit.com/community/document/info?lang=zh&nodepath=software/SDK/buildroot/k3_buildroot/release_notes/bl-v1.0.y.md)

### LXQt桌面主要更新

- 新增会话设置
- 修复多屏场景下状态栏弹窗显示位置错乱的问题

### 基础组件主要更新

- 修复系统唤醒后mpv播放视频卡住问题
- 修复部分模块休眠唤醒老化问题
- 修复lxqt休眠唤醒老化后黑屏问题
- 修复系统监视器选择CPU颜色后意外退出问题
- 修复Type-c兼容性导致K3 Pico板无法启动问题
- 修复K3 Pico OTA过程中黑屏问题

## V4.0.1 更新说明

发布日期：2026-5-29

对应的**BSP**版本：[V1.0.2](https://spacemit.com/community/document/info?lang=zh&nodepath=software/SDK/buildroot/k3_buildroot/release_notes/bl-v1.0.y.md)

### LXQt桌面主要更新

- 新增外观设置
- 新增桌面工作空间切换
- 引导页面支持兼容小分辨率屏幕

### 基础组件主要更新

**应用**

- 软件源升级适配为Ubuntu 26.04正式源

**Boot**

- 修复reboot fastboot无法烧录的问题

**显示**

- wlroot修复休眠唤醒后桌面背景概率性丢失问题

## V4.0.0 更新说明

发布日期：2026-4-30

**注意：Bianbu V4.0版本镜像仅支持K3。**

对应的**BSP**版本：[V1.0.0](https://spacemit.com/community/document/info?lang=zh&nodepath=software/SDK/buildroot/k3_buildroot/release_notes/bl-v1.0.y.md)

### LXQt桌面

- 自研应用 bianbu-control-center（配置中心）：新增语言和区域、桌面设置、通知设置、软件更新和关于模块。
- 状态栏通知默认为勿扰模式。
- 默认安装 snapshot（相机）、VLC media player（VLC 媒体播放器）、Zed 和 gnome system monitor（系统监视器），不再默认安装 cheese（茄子）。

### Bianbu v4.0基础组件与应用

**应用**

- Chromium 143
- Libreoffice
- VSCodium
- mpv
- fcitx5
- snapshot（相机）
- VLC media player（VLC 媒体播放器）
- Zed
- gnome system monitor（系统监视器）

**应用框架**

- QT 5.15.8
- QT 6.10.2
- GTK 3.24.51
- GTK 4.21.6

**多媒体框架**

- FFmpeg 8.0 (with Hardware Accelerated)
- GStreamer 1.28.0 (with Hardware Accelerated)
- PipeWire 1.6.0

**AI推理框架**

- spacemit-onnxruntime
- llama.cpp-tools-spacemit

**运行时**

- Python 3.14.3
- OpenJDK
- Node.js

**库**

- OpenCV 4.14.0
- OpenSSL 3.5.3
- MPP，进迭时空多媒体处理平台，提供 C API 和 sample
- Mesa 3D 24.01

**工具链**

- gcc15
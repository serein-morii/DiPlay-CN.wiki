# DiPlay CN

为兼容的比亚迪安卓车机提供有线 / 无线 CarPlay。基于官方 [DiPlay](https://github.com/shihabal3amri/DiPlay) `v0.2.14`，包名 `com.shihab.diplay.cn`，可与官方版并存安装。

**测试车辆：2025 款比亚迪汉 DM-i，车机 DiLink 5.0。** 其他车型、其他车机系统不保证所有功能可用；请自行测试，或拉取源代码按本车修改（[[车型适配指南]]）。

## 下载

- GitHub：[releases/latest](https://github.com/serein-morii/DiPlay-CN/releases/latest)
- Gitee（国内默认通道）：[releases/latest](https://gitee.com/oneeyear/DiPlay-CN/releases/latest)
- 应用内：关于 → 检查更新（四通道：Gitee / GitHub / gh-proxy.com / ghproxy.net）
- 下载页：[serein-morii.github.io/DiPlay-CN](https://serein-morii.github.io/DiPlay-CN/)

当前版本 **0.2.14-cn.6**（versionCode 91）。自 0.2.10-cn.4 起签名固定，新版本直接覆盖安装、设置保留。

## CN 相对官方加了什么

- **自定义仪表转向卡**：大小/透明度/位置（1% 步进）滑条，昼夜玻璃、行程信息条；断线不清卡、到达终点自动清卡。
- **小屏导航三模式**（关/开/自动）：自动优先 ADB 读方向盘「小屏/全屏导航」，读不到再用使用情况访问；360 盖住地图不误重连。
- **应用内更新** + 四通道下载。
- **蓝牙与通话**：可选延时暂停车机蓝牙（来电只走 CarPlay）、已选 iPhone 重连自动连接。
- **ADB 工具**：开机自启修复、仪表模式读取等。
- 简体中文回退、固定签名覆盖升级。

逐版改动：仓库 [CN_OPTIMIZATIONS.md](https://github.com/serein-morii/DiPlay-CN/blob/main/docs/CN_OPTIMIZATIONS.md)。

## 目录

入门与使用：

- [[安装与升级]] · [[连接方式]] · [[无线连接优化]]
- [[设置项详解]] · [[仪表盘导航与小屏模式]] · [[蓝牙与通话]]

进阶：

- [[ADB-相关功能|ADB 相关功能]] · [[诊断报告]] · [[车型适配指南]]
- [[CN-与官方-DiPlay-的差异]] · [[从源码构建]]

出问题先看 [[常见问题]]。

## 安全与法律

独立社区项目，非 Apple 认证产品（未参与 MFi），与 Apple Inc.、比亚迪无任何隶属或授权关系。软件按「现状」免费提供，使用风险自负；完整免责声明见各版本发布说明。仪表是独立 CAN 控制器，涉及仪表写入的功能均默认关闭；出现「简易模式」见 [[常见问题]]。

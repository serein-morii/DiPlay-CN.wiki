# CN 与官方 DiPlay 的差异

基线：官方 `v0.2.14`（官方主干其后合入 #422 应用外观等，CN 下次同步带上）。逐版明细：[CN_OPTIMIZATIONS.md](https://github.com/serein-morii/DiPlay-CN/blob/main/docs/CN_OPTIMIZATIONS.md)。

## CN 专属功能

| 功能 | 位置 | 默认 |
|---|---|---|
| 自定义仪表转向卡：1% 位置滑条、大小/透明度、昼夜玻璃、行程条、断线保留·终点清卡 | 高级 → 仪表地图 | 开（选了自定义卡内容） |
| 小屏导航 关/开/自动（ADB 优先，Usage Access 备用） | 高级 → 仪表地图 | 关 |
| 仪表地图「更小」125% 档 | 高级 → 仪表地图 | — |
| 应用内更新 + 四通道（Gitee/GitHub/两镜像） | 关于 | Gitee 通道 |
| CarPlay 期间延时暂停车机蓝牙（5/10/15/30 s，通话走中控喇叭） | 高级 → 高级媒体 | 关 |
| 开机自启 ADB 修复 | 自动连接 | 按需 |
| 已选 iPhone 蓝牙重连自动连接（15 s 防抖） | 自动连接 | 关 |
| 点 DiPlay 图标回到 CarPlay（可关）；下滑菜单顶部「打开完整设置」 | 车辆 / CarPlay 菜单 | 开 |
| 应用名称/图标预置（DiPlayCN 等无空格名） | 设置 → 应用名称 | DiPlay CN |
| 简体中文回退、固定签名、Gitee 发布逐字节校验、360 不误重连、终点清卡 | 底层 | — |

## CN 从官方未合 PR 采纳（0.2.14-cn.4）

| 来源 | 内容 | 备注 |
|---|---|---|
| 官方 PR [#404](https://github.com/shihabal3amri/DiPlay/pull/404) | 旋转方形画布报真实物理宽度 | 平滑画面档图标不再放大 |
| 官方 PR [#401](https://github.com/shihabal3amri/DiPlay/pull/401) | 音乐欠载后按半阈值重新预缓冲 | 修 underrun 循环 |
| 官方 PR [#432](https://github.com/shihabal3amri/DiPlay/pull/432) 频段部分 | Wi-Fi Direct 自动 · 5 GHz / 2.4 GHz | 同 PR 的「CarPlay 音频走车机蓝牙」**未采纳**（与 CN 暂停蓝牙冲突） |

## 官方 0.2.14 已含（CN 同步携带）

设置分类与搜索、界面大小、自动连接方式、定时昼夜、USB/蓝牙/热点恢复、兼容视频输出、平滑视频（实验）、方向盘 Siri、麦克风回退、回声消除与清晰人声（实验）、DiLink 3 仪表尺寸识别等。

## CN 已提交给官方的 PR

`serein-morii/DiPlay` 分支：`feat/cluster-small-window-navi`（小屏独立布局+ADB 自动）、`feat/iphone-bluetooth-wake-connect`（替代官方 #12）、`feat/1pct-cluster-sliders`、`feat/boot-start-adb-repair`；以及开放中的官方 [#307 暂停蓝牙](https://github.com/shihabal3amri/DiPlay/pull/307)（已按最新主干重提、无冲突）。

## 故意不合进 CN 的

- 官方 #432 的「CarPlay 音频走车机蓝牙」：与 CN 暂停蓝牙互斥场景混乱；
- 其他品牌适配、Android 7 支持（官方 #407/#22）：超出 CN 测试范围。

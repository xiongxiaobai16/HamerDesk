# 第三方组件与参考资料声明

HamerDesk（`com.chuizios.launcher`）与 HamerLink（`com.chuizios.streamsink`）是独立开发的项目。
本文件记两类事：**编进 APK 的开源依赖**，以及**界面/交互上参考过、但没有搬代码与素材的产品**。

维护方式：加库就加一行；参考了谁，就在第二部分写清「参考到什么程度」。这份文件同时也打在 APK 的
`assets/THIRD_PARTY_NOTICES.md` 里，仓库根同名文件为唯一源头。

---

## 一、编进 APK 的开源依赖

| 组件 | 用途 | 许可证 | 来源 |
| --- | --- | --- | --- |
| AndroidX Core / Activity / Lifecycle | 基础框架 | Apache-2.0 | https://developer.android.com/jetpack/androidx |
| Jetpack Compose（ui / foundation / material3，BOM 2024.10.01） | 全部界面 | Apache-2.0 | https://developer.android.com/jetpack/compose |
| Shizuku API / Provider 13.1.5（dev.rikka.shizuku） | 免 Root 提权通道（`cmd` / shell 级操作） | Apache-2.0 | https://github.com/RikkaApps/Shizuku-API |
| Vosk Android 0.3.75（com.alphacephei） | 离线语音识别 | Apache-2.0 | https://github.com/alphacep/vosk-api |
| Kotlin 标准库 / Android 系统 API | 语言与平台 | Apache-2.0 / Android SDK 条款 | https://kotlinlang.org · https://developer.android.com |

Apache-2.0 全文：https://www.apache.org/licenses/LICENSE-2.0

> 以上均以 Maven 依赖引入、未做二次修改，也不单独分发。

---

## 二、参考过其公开做法的产品（未复制代码与素材）

这些产品在界面上是公开可见的，HamerDesk 在**形态与流程**上做过参考；实现全部自己写，
没有复制、改写或再分发它们的源代码、图标、字体、壁纸、音效与文案。它们与 HamerDesk
**均无隶属、赞助或授权关系**，本项目也不代表它们的立场。

### Smartisan OS / TNT

- 参考：大屏下的分栏桌面、一步式多窗口（左槽列 + 右大区）、大爆炸式取词、桌面图标栅格与
  快捷开关的整体形态。
- 未使用：锤子科技的图标、字体（含自家手机字体）、壁纸、音效与任何代码；界面文案已全部
  改为中性名（「多窗口」「取词」等）。

### Samsung DeX

- 参考：手机接上显示器即变桌面的范式、任务栏 + 状态栏的双栏结构、窗口最小化/最大化的手感。
- 未使用：三星的任何素材与代码。

### Super Launcher、NeoDesktop、AndroMeld

- 参考：启动器布局与分页、负一屏（左滑一屏）承载搜索与小部件、Dock 与手势的取舍、
  小屏设备上把复杂功能折叠起来的做法。
- 未使用：它们的代码、图标与文案。

### OpalDesk（MIT）

- 仓库：https://github.com/lengsukq/OpalDesk
- 参考：用独立 VirtualDisplay 承载单个应用、再自绘窗口容器这条整体方向；设置页里
  「单应用界面缩放」卡片的排布（图标 + 名称 + 百分比 + 滑块 + 预设）；输入法切换时把
  第三方 IME（含其 `io.github.lengsukq.opaldesk/.ime.OpalDeskImeService`）一起 disable 的思路。
- 未使用：其源代码（逐行比对：连续 6 行代码块重合 0 处）、资源与文案。本项目投屏走自研
  VirtualDisplay + 自有编码 + HamerLink 接收端，与其 OpalCast 那套不同。
- 若将来真要引用其代码，MIT 要求保留版权行 `Copyright (c) lengsukq` 并附许可证全文。

### scrcpy（Apache-2.0，Genymobile）

- 参考：低延迟镜像 + 输入注入的公开做法（ADB 链路、按需关键帧、触摸序列的合并），
  用于设计我们自己的引擎与注入通道。
- 未使用：其代码（本项目注入走进程内 `InputManager.injectInputEvent` + 自研 AIDL）。

### 其它同类产品的现状了解

ExtBridge（OpalDesk 的上游探索）、Android-Dex（Windows/macOS 端，闭源且禁止衍生）等，
只作为同类产品现状了解，未使用其任何代码与素材。

---

## 三、授权与使用

HamerDesk 免费提供使用，但**源码目前不公开**：公开仓库只放安装包、文档与说明，源码在私有仓库
维护。「HamerDesk」这个名字和项目图标不随安装包一并授权，请不要用同一个名字和图标发布改动
版本，以免用户分不清哪个是原版。

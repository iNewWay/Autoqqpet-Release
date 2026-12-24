# Autoqqpet

**QQ 宠物自动托管 Android 模块 · 2.0 全新液态玻璃界面**

[![最新版本](https://img.shields.io/github/v/release/iNewWay/Autoqqpet-Release?label=最新版本&color=0EA5A4)](https://github.com/iNewWay/Autoqqpet-Release/releases/latest)
[![全部版本](https://img.shields.io/badge/下载-Releases-2F81F7)](https://github.com/iNewWay/Autoqqpet-Release/releases)

本仓库是 Autoqqpet 的**发行仓库**，只提供安装包、Zygisk 模块包与发行说明，**不包含源码**。源码仓库保持私有。

本项目由 `iNewWay` 基于原作者 [Juwan-Hwang/Autoqqpet](https://github.com/Juwan-Hwang/Autoqqpet) 维护改进，上游许可与免责声明继续适用。

---

## 下载

| 渠道 | 链接 |
| --- | --- |
| 最新正式版 | [Latest Release](https://github.com/iNewWay/Autoqqpet-Release/releases/latest) |
| 全部版本与发行说明 | [Releases](https://github.com/iNewWay/Autoqqpet-Release/releases) |

每个版本通常包含两个附件：

| 文件 | 用途 |
| --- | --- |
| `autoqqpet-v<版本>-<短哈希>.apk` | 主程序安装包。无论走哪条注入路线，都需要先安装它 |
| `autoqqpet-zygisk-<版本>.zip` | Zygisk 路线模块包。仅走 Zygisk 路线时刷入 |

安装前请先阅读对应版本的 Release 说明，尤其是「模块更新特别说明」。

### 当前版本：2.0.0

- 全新的 2.0 **液态玻璃视觉方案**：首页、设置、排班、诊断、弹窗与分享长图整体换新。
- 开关、按钮、输入框、选择器、选项框、弹窗和底部面板全部重做，高不透明度磨砂玻璃更清晰易读。
- 首页下拉补读、页面切换、轻提示等动效统一重做。
- 今日战绩分享长图同步采用液态玻璃风格。

查看 [v2.0.0 完整发行说明](https://github.com/iNewWay/Autoqqpet-Release/releases/tag/v2.0.0)。

---

## 安装前准备

- 手机已 **Root**，并已准备好以下任一注入环境：
  - **Zygisk**：Magisk / KernelSU / SukiSU 等；
  - **LSPosed**（或 Vector）。
- 已安装并登录手机 QQ。
- 建议将 **QQ** 与 **Autoqqpet** 的电池策略设为「无限制」，并在最近任务中锁定，避免后台被系统清理。
- Autoqqpet 的包名为 `com.juwanh.autoqqpet`。如果之前装过原版或其他签名不同的包，需要先卸载旧包再安装。

> 两条注入路线**任选其一，不要同时启用**。

### 方式一：Zygisk 路线

1. 安装对应版本的 APK。
2. 在 Magisk / KernelSU / SukiSU 等 Root 管理器中刷入 `autoqqpet-zygisk-<版本>.zip`（首次安装时）。
3. 按管理器提示重启手机。
4. 打开 Autoqqpet，确认模块工作正常。

### 方式二：LSPosed 路线

1. 安装对应版本的 APK。
2. 在 LSPosed（或 Vector）中启用 **Autoqqpet**，作用域勾选 **QQ**。
3. 彻底停止 QQ 后重新打开，或直接重启手机。
4. 打开 Autoqqpet，确认模块工作正常。

---

## 升级与模块说明

- 新版本可直接覆盖安装 APK，设置和账号档案都会保留。
- 安装或升级完成后，需要**彻底重启 QQ 进程**，模块才会加载新代码。
- 卸载 Autoqqpet 会清除本地模块设置与当日进度；切换原版或其他分支前请注意。
- **Zygisk 模块要不要每版重刷，以对应 Release 的「模块更新特别说明」为准。**
  - 截至 2.0.0，Zygisk 模块的加载代码自 **v1.4.1** 起没有变化；已经刷过 v1.4.1 或更新版本模块的用户，升级时只需覆盖安装 APK 并重启 QQ 进程，不需要每版重刷。
  - 全新安装或首次使用 Zygisk 路线，刷入当前版本的 `autoqqpet-zygisk-<版本>.zip` 即可。

---

## 主要功能

- **智能排班**：学习、打工、冒险自动衔接，支持疲劳阈值、停课线、例外规则与冒险金币到顶处理。
- **课程与职业**：隐藏职业点亮、目标属性达标、职业树自动解锁、课程学分入账。
- **日常收益与社交**：自动领福袋与分享翻倍、好友互动、自动 PK、历史广告补领。
- **账号与看守**：账号看守、QQ 功能限制提醒与异常告警，支持多账号档案与配置备份恢复。
- **收支账本**：按官方金币明细逐笔记账，提供今日收入 / 支出 / 净收入、历史对比与时间线回顾。
- **全新界面**：2.0 液态玻璃视觉、首页舞台动态、统一倒计时与今日战绩分享长图。

---

## 与原版的关系

- 包名仍为 `com.juwanh.autoqqpet`，与原版（包括 LSPosed 商店中的条目）**互斥**，不能同时安装；从原版切换过来必须先卸载。
- 本仓库的 APK 为本分支自行构建的自签名包，**不是原作者官方包**，也不以“官方版”名义分发。
- 源码许可沿用上游 [PolyForm Noncommercial License 1.0.0](https://github.com/Juwan-Hwang/Autoqqpet)，仅限非商业用途。
- 所有版本使用同一签名，后续可直接覆盖升级，保留设置与账号档案。

---

## 免责声明

本模块通过手机 QQ 自身的宠物接口实现非官方自动化。平台可能限制功能或封号，通常无法申诉。

请只在自己的账号与设备上使用，因使用产生的账号处罚、数据丢失等后果由使用者自行承担。

本项目与腾讯没有任何关联。「QQ」「QQ 宠物」及相关标识归腾讯所有。

---

## 反馈

请通过本仓库 [Issues](https://github.com/iNewWay/Autoqqpet-Release/issues) 反馈，并尽量附上：

- 版本号（如 `v2.0.0`）与 APK 文件名里的短哈希；
- 设备型号、系统版本；
- 注入路线（Zygisk / LSPosed）及对应框架版本；
- 复现步骤与相关日志 / 截图。

---

关键词：Autoqqpet / QQ宠物 / 自动托管 / Zygisk / LSPosed / Xposed / Android 自动化 / 自动喂养 / 排班
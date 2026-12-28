# Autoqqpet

**QQ 宠物自动托管 Android 模块 · 2.0 全新液态玻璃界面**

[![最新版本](https://img.shields.io/github/v/release/iNewWay/Autoqqpet-Release?label=最新版本&color=0EA5A4)](https://github.com/iNewWay/Autoqqpet-Release/releases/latest)
[![全部版本](https://img.shields.io/badge/下载-Releases-2F81F7)](https://github.com/iNewWay/Autoqqpet-Release/releases)

本仓库是 Autoqqpet 的**发行仓库**，只提供安装包、Zygisk 模块包与发行说明，**不包含源码**。源码仓库保持私有。

本项目由 `iNewWay` 基于原作者 [Juwan-Hwang/Autoqqpet](https://github.com/Juwan-Hwang/Autoqqpet) 维护改进，上游许可与免责声明继续适用。

本项目借鉴了 [As-Care/Autoqqpet](https://github.com/As-Care/Autoqqpet) 的 Zygisk 零 Hook 方案。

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

### 当前版本：2.0.4

- 今日宠物战报全新改版为「拍立得手账」：拍立得宠物相片、当前委托便签、小票式收获区、状态与成长双栏卡片、今日足迹和关键词贴纸。
- 排班自动档新增「自动 · 学分最划算」「自动 · 工分最划算」「自动 · 金币最划算」，并列时比较另一项收益、优先未结课 / 图鉴未点亮，学习「均衡」两项同步改名。
- 新增「成长纪念册（学习）」「成长纪念册（职业）」专项档位：自动从低等学府低年级起补齐可拿结课证书图鉴，或按委托时长从低到高逐档点亮职业委托图鉴。
- 委托与课程时长改为名称后小徽标，NEW / 已结课标记依次排后；委托行内联展示时薪，工分去掉多余小数；排班向导每步右上角常驻关闭按钮。
- 「跑完一轮后」默认「停下来等明天」并排最上；「转去做专项」首次不预勾、选过后再打开才回显、切到其它两项会清空上次选择。
- 账号限制提醒更准确：不再反复出现「先报恢复、马上又报限制」的循环；账户看守能及时捕获 QQ 安全中心功能限制消息并告警。

查看 [v2.0.4 完整发行说明](https://github.com/iNewWay/Autoqqpet-Release/releases/tag/v2.0.4)。

---

## 安装前准备

- 手机已 **Root**，并已准备好以下任一注入环境：
  - **Zygisk**：Magisk / KernelSU / SukiSU 等；
  - **LSPosed**（或 Vector）。
- 已安装并登录手机 QQ。
- 建议将 **QQ** 与 **Autoqqpet** 的电池策略设为「无限制」，并在最近任务中锁定，避免后台被系统清理。
- Autoqqpet 的包名为 `com.inewway.autoqqpet`，与原作者官方包 `com.juwanh.autoqqpet` 不同，可以同时安装。旧包名的设置不会自动带过来；从旧包切换时，请先在旧版中保存可导出的配置，装好本版后再恢复或重新配置。

> 两条注入路线**任选其一，不要同时启用**。

### 方式一：Zygisk 路线

1. 安装对应版本的 APK。
2. 在 Magisk / KernelSU / SukiSU 等 Root 管理器中刷入 `autoqqpet-zygisk-<版本>.zip`（从 2.0.0 改包名重发版起刷过的模块可继续沿用，无需每版重刷；全新安装或旧包名模块请刷入随本版提供的 2.0.4 模块）。
3. 按管理器提示重启手机。
4. 打开 Autoqqpet，确认模块工作正常。

### 方式二：LSPosed 路线

1. 安装对应版本的 APK。
2. 在 LSPosed（或 Vector）中启用 **Autoqqpet**，作用域勾选 **QQ**。
3. 彻底停止 QQ 后重新打开，或直接重启手机。
4. 打开 Autoqqpet，确认模块工作正常。

---

## 升级与模块说明

- 同一包名的新版本可直接覆盖安装 APK，设置和账号档案都会保留。
- 本版包名改为 `com.inewway.autoqqpet`，与旧包 `com.juwanh.autoqqpet` 不能直接覆盖升级；旧包设置不会自动带过来，请先备份可导出的配置，安装本版后再恢复或重新配置。
- 安装或升级完成后，需要**彻底重启 QQ 进程**，模块才会加载新代码。
- 卸载 Autoqqpet 会清除本地模块设置与当日进度；切换原版或其他分支前请注意。
- **2.0.4 不用重刷模块**：模块加载代码自 2.0.0（改包名重发版）起未变，从 2.0.0 起刷过的模块可直接沿用到 2.0.4；升级 APK 后重启 QQ 进程即可。全新安装或从旧包名模块升级，请刷入随本版提供的 `autoqqpet-zygisk-2.0.4.zip` 并重启手机。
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

- 包名已改为 `com.inewway.autoqqpet`，与原作者官方包 `com.juwanh.autoqqpet`（包括 LSPosed 商店中的条目）不同，可以同时安装；建议同一时间只启用一套注入。
- 本仓库的 APK 为本分支自行构建的自签名包，**不是原作者官方包**，也不以“官方版”名义分发。
- 源码许可沿用上游 [PolyForm Noncommercial License 1.0.0](https://github.com/Juwan-Hwang/Autoqqpet)，仅限非商业用途。
- 自 2.0.0 改包名起，所有版本使用同一签名，后续可直接覆盖升级，保留设置与账号档案。

---

## 免责声明

本模块通过手机 QQ 自身的宠物接口实现非官方自动化。平台可能限制功能或封号，通常无法申诉。

请只在自己的账号与设备上使用，因使用产生的账号处罚、数据丢失等后果由使用者自行承担。

本项目与腾讯没有任何关联。「QQ」「QQ 宠物」及相关标识归腾讯所有。

---

## 反馈

请通过本仓库 [Issues](https://github.com/iNewWay/Autoqqpet-Release/issues) 反馈，并尽量附上：

- 版本号（如 `v2.0.2`）与 APK 文件名里的短哈希；
- 设备型号、系统版本；
- 注入路线（Zygisk / LSPosed）及对应框架版本；
- 复现步骤与相关日志 / 截图。

---

关键词：Autoqqpet / QQ宠物 / 自动托管 / Zygisk / LSPosed / Xposed / Android 自动化 / 自动喂养 / 排班
# hy-memhub-win

[English](README.md) | 简体中文

> **非官方构建声明**
>
> 本仓库是第三方（社区）为 [Tencent-Hunyuan/Hy-Memory](https://github.com/Tencent-Hunyuan/Hy-Memory) 项目适配并构建的 **Windows 桌面端安装包分发仓库**。
> 本仓库与腾讯、混元团队及 Hy-Memory 官方**没有隶属、合作或背书关系**，此处的安装包**不是官方发布**，也不代表官方立场。
> 如果你要下载官方版本或查看官方源码，请前往 [Tencent-Hunyuan/Hy-Memory](https://github.com/Tencent-Hunyuan/Hy-Memory)。

本仓库**只发布预编译的 Windows 安装包与说明文档，不包含源码**。官方项目以 Apache License 2.0 开源，源码、架构与完整文档请见官方仓库。

> **关于界面**：本 Windows 社区版并非简单移植官方原版界面，而是**基于官方原版进行了大幅 UI 重做（社区常说的「魔改」）**：重写了桌面端窗口与侧边栏、引入深色/浅色双主题体系，重新设计了概览、应用接入、记忆库、模型用量、运行状态等页面，并新增了独立的 Windows 桌面托盘弹窗。数据层、本地 Core 与宿主接入能力沿用官方项目。

---

## 界面预览

> 以下截图取自本 Windows 社区构建。界面在官方原版基础上做了大幅重做（魔改），包含深色/浅色两套主题、重新设计的各功能页面与独立托盘弹窗。
> 截图中的记忆与对话文本均为**演示用示例内容**，不代表任何真实用户数据。

### 深色 / 浅色主题适配

| 深色主题 · 概览 | 浅色主题 · 概览 |
| --- | --- |
| ![概览 · 深色主题](docs/screenshots/overview-dark.png) | ![概览 · 浅色主题](docs/screenshots/overview-light.png) |

### 桌面托盘组件

桌面托盘弹窗与主程序共用同一套设计体系与主题：顶部三指标与主窗口概览同源（原始对话 / 当前模式 / 最近更新），下方为实时导入流与最近任务。

| 托盘弹窗 · 深色 | 托盘弹窗 · 浅色 |
| --- | --- |
| ![桌面托盘弹窗 · 深色](docs/screenshots/tray-popover-dark.png) | ![桌面托盘弹窗 · 浅色](docs/screenshots/tray-popover-light.png) |

### 应用接入管理

统一管理本机 AI 应用：读取对话、使用记忆权限、使用记忆的应用与数据流向，支持按应用查看详情与单独撤回授权。使用记忆状态统一为：未接入 / 待授权 / 连接异常 / 已断开 / 已连接 / 不支持。

![应用接入管理](docs/screenshots/applications-dark.png)

### 记忆库管理

分层记忆视图（L0–L7）与记忆库列表 / 详情双栏布局，支持检索、筛选、来源与情绪标签、纠正与删除。

![记忆库管理](docs/screenshots/memory-library-dark.png)

### 模型用量

按模型统计调用次数、输入/输出 Token 与用量趋势图，支持按时间范围切换；趋势图按 10 分钟（今天）/ 小时（本周）/ 天（全部）聚合，图例仅显示模型名称。

![模型用量](docs/screenshots/model-usage-dark.png)

### 设置

设置页采用独立的分组导航布局，7 个子页统一标题规范；页面说明收进标题旁的 info 图标，悬浮或键盘聚焦即可查看。

![设置 · 记忆模式](docs/screenshots/settings-memory-dark.png)

> **圆角内容面板**：窗口外框（标题栏 / 侧栏 / 底栏）统一为同一框架色，主内容区作为 `--bg` 圆角面板贴边铺满（左上角 14px 圆角），深浅主题同步生效。
>
> **统一标题与页面规范**：全站页面标题统一为 20px/600（顶部留白 24px），设置子页标题统一为 18px/600；标题区左右对齐一致，描述性文案不再常驻页面，改为标题旁的 ⓘ 图标（悬浮 / 聚焦显示），页面操作区统一靠右对齐。
>
> **交互与主题**：页内文字操作（如「查看召回记录」）悬浮时使用圆角浅色底提示，不使用外链式下划线；深色主题已完成全站排查，弹窗、控件与各类状态配色保持一致。

---

## 下载

请到本仓库的 [Releases](../../releases) 页面下载最新版本，不要把安装包提交或存放在本仓库的 git 历史中。

| 项目 | 值 |
| --- | --- |
| 发布版本 | `v1.0.8-win.6` |
| 安装包 | `MemHub-1.0.8-win-x64-unofficial.exe` |
| 平台 | Windows 10 / 11 x64 |
| 安装包大小 | 约 269.8 MB（282,945,722 字节） |
| 构建日期 | 2027-01-01 |

每个 Release 同时提供 `SHA256SUMS.txt`，下载后请先核对校验值再安装。

## 系统要求

- Windows 10（1809 及以上）或 Windows 11，x64 架构
- 建议预留 2 GB 以上磁盘空间（含本地 Core 运行时与内置 embedding 模型）
- 无需单独安装 Python、Node.js 或包管理器

## 安装

1. 从 Release 页面下载 `MemHub-1.0.8-win-x64-unofficial.exe` 和 `SHA256SUMS.txt`。
2. 在 PowerShell 中核对 SHA256（应与 `SHA256SUMS.txt` 中的值一致）：

   ```powershell
   Get-FileHash .\MemHub-1.0.8-win-x64-unofficial.exe -Algorithm SHA256
   ```

   当前版本校验值：

   ```text
   d696f5291713bdd263aaf5a313e44152a61b91d65d5777751dfbb8b497b1f2b1  MemHub-1.0.8-win-x64-unofficial.exe
   ```

3. 双击运行安装向导。安装程序允许自定义安装目录，并默认创建桌面快捷方式。
4. 首次启动会引导完成初始化与模型配置，并在本机准备本地 Core 运行时。

### 关于 Windows SmartScreen 提示

本安装包**未进行 Authenticode 代码签名**，Windows 可能弹出「Windows 已保护你的电脑 / 未知发布者」。这是未签名程序的正常表现，**不代表安装包一定安全**——请务必先完成上面的 SHA256 校验，并确认文件来自本仓库的 Releases 页面后再选择「更多信息 → 仍要运行」。

## 这个构建包含什么

- 基于官方开源项目完成的 Windows 桌面端社区适配：
  - Electron 桌面主程序与自绘窗口界面
  - Windows 托盘图标、托盘弹窗与退出行为
  - 应用接入管理、使用记忆权限、诊断等桌面端界面
  - 本地 Core（冻结的 Python 运行时 + 内置 embedding 模型）与 host-bridge / CLI 的打包
  - 面向中文场景的界面与文案调整
- 安装包内随附许可文件：`resources/LICENSE`、`resources/NOTICE`、`resources/THIRD_PARTY_NOTICES.md`、`resources/SBOM.spdx.json`

---

## 已知限制

- **仅提供 Windows x64**，不包含 macOS / Linux 构建。
- **未签名**：SmartScreen 可能告警；若企业环境有签名策略，请先与管理员确认。
- **无自动更新**：新版本需手动下载安装包覆盖安装；应用内「检查更新」等能力未针对本分发渠道配置。
- **非官方**：界面与功能基于社区适配分支，可能与官方后续版本存在差异；官方不为此构建提供支持。
- **宿主接入**：WorkBuddy、Codex、Claude Code 等第三方宿主的接入依赖宿主自身版本、配置文件与权限，宿主升级后可能需要重新接入或修复。
- 本仓库不保证任何数据迁移/回滚能力；升级或卸载前请自行备份本机数据。

## 隐私与数据

- 应用为本地优先设计，数据默认保存在当前用户目录（如 `%USERPROFILE%\.one-memory`）及系统应用数据目录；卸载或重装前请自行备份。
- 本仓库仅分发安装包，不收集、不上传任何用户数据。应用运行过程中的联网行为（如调用你在应用内配置的模型服务、下载/校验模型资源）由你的配置决定。
- 提交 Issue 时请勿附带 API Key、真实对话内容、个人路径等敏感信息，日志请先脱敏。

## 许可与声明

- 本项目遵循 **Apache License 2.0**，见本仓库 [`LICENSE`](./LICENSE)。
- 原始著作权与归属声明见 [`NOTICE`](./NOTICE)：
  `One Memory · Copyright 2026 Tencent`
- 第三方组件归因与许可证信息见 [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md) 与 [`SBOM.spdx.json`](./SBOM.spdx.json)，并随安装包一同分发。
- **修改说明**：依据 Apache License 2.0 第 4(b) 条，本仓库发布的是对原项目的修改版本（Windows 桌面端适配、界面与打包调整）；原版权、许可与归属声明均予保留，未作改动。
- 本仓库与官方项目之间不存在任何商标授权或官方背书；"MemHub"、"Hy Memory"、"腾讯"、"混元"等名称与标识归其各自权利人所有，此处仅用于指明所基于的项目来源。

## 反馈

- 对于**本 Windows 社区构建**的问题、建议与兼容性反馈，请在本仓库提交 Issue，并附上：版本号（见「设置 → 关于」）、Windows 版本、复现步骤、预期/实际结果、脱敏后的日志。
- 对于官方项目本身的通用问题，请提交至 [Tencent-Hunyuan/Hy-Memory](https://github.com/Tencent-Hunyuan/Hy-Memory) 的官方渠道；请不要就本社区构建向官方仓库报障。
- 提交前请阅读 [`SECURITY.md`](https://github.com/Tencent-Hunyuan/Hy-Memory/blob/main/SECURITY.md)（安全漏洞请勿在公开 Issue 中披露细节）与 [`CODE_OF_CONDUCT.md`](https://github.com/Tencent-Hunyuan/Hy-Memory/blob/main/CODE_OF_CONDUCT.md)。

## 构建信息

| 项目 | 值 |
| --- | --- |
| 发布标签 | `v1.0.8-win.6` |
| 桌面端版本 | `1.0.8-win.6`（构建注入的发布标签，应用内侧栏与「设置 → 关于 → Windows 桌面端版本」显示；内置 Core 版本为 `1.0.8`） |
| 适配分支提交 | `478f703`（社区 Windows 适配分支，未包含在官方仓库中） |
| 构建环境 | Windows 11 x64 · Electron 44 · NSIS（`assisted` 安装向导） |
| 构建日期 | 2027-01-01 |

> 应用内「设置 → 关于」中的 Commit 为社区适配分支的提交号，GitHub 官方仓库中无法检索到对应提交，属正常现象。

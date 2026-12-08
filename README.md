<div align="center">

# DesignEcho

**懂设计的 AI 协作桌面端 — 把自然语言需求与实拍素材变成可编辑的 Adobe Photoshop 交付物**

*AI Design Assistant for Adobe Photoshop — turning briefs and assets into editable, layered PSD deliverables.*

[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?logo=windows&logoColor=white)](#平台支持)
[![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20%2F%20Intel%20(Planned)-555555?logo=apple&logoColor=white)](#平台支持)
[![Photoshop](https://img.shields.io/badge/Photoshop-2024%20(25.0%2B)-31A8FF?logo=adobephotoshop&logoColor=white)](#系统要求)
[![Latest Release](https://img.shields.io/badge/Download-v1.0.4-2ea44f)](https://github.com/CHEN126110/DesignEcho-Releases/releases/latest)
[![Privacy](https://img.shields.io/badge/Privacy-Local%20First-6e5494)](#隐私与安全)

[产品简介](#产品简介) · [平台支持](#平台支持) · [核心能力](#核心能力) · [下载与安装](#下载与安装) · [快速上手](#快速上手) · [版本历史](#版本历史) · [隐私与安全](#隐私与安全) · [常见问题](#常见问题) · [反馈与声明](#反馈与声明)

</div>

---

## 产品简介

大多数 AI 绘图工具只能生成一张无法改字、无法调图层的扁平图片，很难直接进入实际设计交付流程。

**DesignEcho** 是一款直接与本机 **Adobe Photoshop** 深度协同的桌面设计软件。它能理解你的设计需求、浏览项目实拍素材、参考你指定的视觉风格与网页版式，直接在 Photoshop 中创建真实可编辑的图层结构（文字层、图层组、形状、蒙版、图层样式与多画布），并在关键排版后查看真实画布完成视觉自检，最终输出**设计师随时可接手精修的 `.psd` / `.psb` 源文件与成品图**。

> 请从右侧 [**Releases**](https://github.com/CHEN126110/DesignEcho-Releases/releases) 页面下载最新正式版或历史版本。

---

## 平台支持

| 平台 | 架构 | 当前状态 | 说明 |
| --- | --- | --- | --- |
| **Windows 10 / 11** | 64 位（`x64`） | **已支持（[`v1.0.4`](https://github.com/CHEN126110/DesignEcho-Releases/releases/tag/v1.0.4)）** | 支持标准版、独立版与绿色便携版 Photoshop 插件部署及应用内自动更新 |
| **macOS 13+** | Apple Silicon（`arm64`，M1–M4） | **适配规划中** | 计划提供独立 `.dmg` 安装包、Apple 公证与应用内自动更新 |
| **macOS 13+** | Intel（`x64`） | **适配规划中** | 计划提供独立 `.dmg` 安装包与应用内自动更新 |

> 如你正在等待 macOS 版本，欢迎在 [**Issues**](https://github.com/CHEN126110/DesignEcho-Releases/issues) 中留言你的 macOS 与 Photoshop 版本组合。

---

## 核心能力

- **Adobe Photoshop 原生可编辑分层交付**
  - 内置官方 Photoshop 插件（安装时自动部署），直接创建与编辑真实图层、文字、蒙版与样式，输出设计师随时可手动微调的 `.psd` / `.psb` 源文件。
- **边做边看的视觉自检**
  - 支持项目实拍素材总览选图与单图精读，理解主体构图与色彩层次；关键排版后自动查看当前 Photoshop 真实画面，辅助发现并修正压字、低对比度与裁切问题。
- **参考画布与公开参考网页拆解**
  - 在工作台并排管理画布、参考图、便签与公开参考网页链接，仅携带你明确引用的素材进入对话，避免风格串味。
- **多模型自由切换 + 本地离线抠图**
  - 自由配置主流云端视觉模型（使用你自己的 API 密钥，兼容自定义服务商）或本地 Ollama，不被单一模型绑定；支持按需下载本地离线抠图模型，全程在本机运行。
- **本地素材库与工作法复用**
  - 支持只读连接本地 Eagle 素材库进行视觉检索（独立内置参考库正在规划中）；可将常用设计规范整理为可复用工作法，按项目需要随时启用。

---

## 系统要求

| 项目 | 最低要求 |
| --- | --- |
| **操作系统** | Windows 10 / 11（64 位） · macOS 13+（适配规划中） |
| **Adobe Photoshop** | Adobe Photoshop 2024（`25.0`）或更新版本（兼容 2024 / 2025 / 2026，支持 Creative Cloud 标准版、独立安装版与绿色/便携版） |
| **Adobe Creative Cloud** | 可选；若使用独立版或绿色/便携版 Photoshop，可由安装向导自动检测或在应用「设置 → 常规 → Photoshop 插件」中手动一键部署 |
| **模型访问** | 自行准备任一受支持的云端视觉模型 API 密钥，或配置本地 Ollama |
| **可选配套** | Eagle（本地素材库） |

---

## 下载与安装

### 1. 下载安装文件

前往 [**Releases 页面**](https://github.com/CHEN126110/DesignEcho-Releases/releases/latest) 下载：

- **Windows 安装包**：`DesignEcho-Setup-<版本>-Windows-x64.exe`（已内置 Photoshop 插件）

### 2. 校验文件完整性（推荐）

每个版本页面均提供官方 **SHA-256** 校验码。运行安装包前可在 PowerShell 中核对：

```powershell
Get-FileHash .\DesignEcho-Setup-1.0.4-Windows-x64.exe -Algorithm SHA256
```

### 3. 安装步骤（Windows）

1. **安装前建议先关闭正在运行的 Adobe Photoshop**；
2. 双击运行安装程序，按向导选择安装目录完成安装：
   - 早期版本暂未配置商业代码签名证书，首次运行可能出现 Windows SmartScreen 提示；核对 SHA-256 一致后，点击 **「更多信息」→「仍要运行」** 即可继续；
   - 安装向导会自动检测本机 Photoshop 2024+（含独立版与绿色便携版）并部署 DesignEcho 插件；若暂未检测到，也可先完成主程序安装，后续在应用「设置 → 常规 → Photoshop 插件」中一键部署；
3. 启动 Photoshop，在顶部菜单 **「增效工具 / 插件 → DesignEcho」** 打开面板，即可与桌面端自动连接。

---

## 快速上手

1. **配置模型密钥**：首次打开 DesignEcho 后，点击右上角 **设置 → API 密钥**，填写你的视觉模型 API 密钥并测试连通；
2. **打开项目文件夹**：在首页选择一个包含素材图片或 PSD 的本地项目目录；
3. **开始协作设计**：在左侧参考栏放入参考图、便签或粘贴公开参考网页链接并引用到对话，用自然语言描述你的设计目标即可在 Photoshop 中实时分层制作；
4. **随时手动接手**：所有图层都在你本机 Photoshop 中实时生成，你可以随时手动微调字号、位置或色彩，再继续下一轮协作。

---

## 版本历史

所有正式版本均长期保留在 [**Releases**](https://github.com/CHEN126110/DesignEcho-Releases/releases) 中，已发布客户端支持应用内自动检查更新，后台下载完成后由你决定重启时机，绝不打断正在进行的设计工作。

| 版本 | 发布日期 | 支持平台 | 版本摘要 |
| --- | --- | --- | --- |
| [`v1.0.4`](https://github.com/CHEN126110/DesignEcho-Releases/releases/tag/v1.0.4) | `2026-12-08` | Windows 64 位 | 内测更新（内置 Photoshop 插件升级至 `v2.0.1`）：全链路响应、冷启动与多图层画布执行提速；修复批量删层误拦截与渐变方向偏差返工；修正通用设计评审误套用手机小屏字号标准；重构底部输入工具条对齐；全面加固软件或 Photoshop 运行中的覆盖升级与卸载防堵塞体验 |
| [`v1.0.3`](https://github.com/CHEN126110/DesignEcho-Releases/releases/tag/v1.0.3) | `2026-12-08` | Windows 64 位 | 正式启用官方高速自动更新加速通道并新增双源自动容灾兜底，大幅提升国内网络环境下客户端检查与后台下载新版本的连接速度与稳定性 |
| [`v1.0.2`](https://github.com/CHEN126110/DesignEcho-Releases/releases/tag/v1.0.2) | `2026-12-08` | Windows 64 位 | 将 Smile AI Studio 聚合网关恢复至「设置 → API 密钥」顶层主模型区并纳入已配置概览条；支持 `v1.0.0` 及 `v1.0.1` 用户客户端内一键平滑升级 |
| [`v1.0.1`](https://github.com/CHEN126110/DesignEcho-Releases/releases/tag/v1.0.1) | `2026-12-08` | Windows 64 位 | 修复部分环境误报未找到 Photoshop 与首次配 Key 默认模型不匹配问题；新增独立/绿色便携版 Photoshop 插件多源检测与应用内自助部署；优化首页即刻创作与设置页层级 |
| [`v1.0.0`](https://github.com/CHEN126110/DesignEcho-Releases/releases/tag/v1.0.0) | `2026-12-08` | Windows 64 位 | 首个正式版：Photoshop 原生分层协作、视觉自检、参考画布与网页拆解、多模型密钥自由接入与本地离线抠图 |

---

## 隐私与安全

- **本地优先，无遥测**：你的设计原稿、项目素材与对话记录保留在本机，无行为遥测或广告追踪；
- **密钥加密直连**：模型 API 密钥通过操作系统安全机制加密存储在本机，请求直接发往你选择的模型服务商，不经过第三方中转服务器；
- **仅限本机通信**：桌面端与本机 Photoshop 插件之间仅限本地通信，不向局域网暴露接口；
- **平滑升级与无损卸载**：升级自动保留已有设置与密钥；通过系统应用设置正常卸载时，会自动注销 Photoshop 插件并清理应用自身数据，绝不删除你项目目录中的 PSD 或图片作品。

---

## 常见问题

**Q：安装后在 Photoshop 菜单中找不到 DesignEcho 面板，或使用绿色/便携版 Photoshop？**
- 请先确认安装完成后**完全重启一次 Photoshop**，再打开顶部菜单「增效工具 / 插件 → DesignEcho」，并确认 Photoshop 版本为 2024（`25.0`）或更高；
- 若使用独立版或绿色/便携版 Photoshop，可打开 DesignEcho 前往 **「设置 → 常规 → Photoshop 插件」** 一键重新检测，或直接选择你的 `Photoshop.exe` / 绿色版目录完成部署。

**Q：安装时提示需要 Adobe 系统权限（如错误码 `-175`）怎么办？**
- 这是 Adobe Creative Cloud 插件安装组件请求系统授权；请在弹窗中允许授权，或待权限就绪后重新运行同一安装程序。

**Q：Windows 弹出 SmartScreen 安全提示是否正常？**
- 早期版本暂未配置商业代码签名证书，首次运行可能触发提示。建议先核对对应 Release 页面的 SHA-256 校验码确认文件完整，再点击「更多信息 → 仍要运行」。

**Q：什么时候支持 macOS？**
- macOS（Apple Silicon 与 Intel）适配已在规划中，发布进度将第一时间在本页面更新。

**Q：本仓库为什么不包含源代码？**
- 本仓库用于提供 DesignEcho 官方安装包、版本说明与客户端自动更新文件，软件目前以闭源方式分发。

---

## 反馈与声明

### 问题反馈与建议

欢迎在 [**GitHub Issues**](https://github.com/CHEN126110/DesignEcho-Releases/issues) 提交使用问题、改进建议或 macOS 需求。提交问题时建议附上 DesignEcho 版本号、操作系统与 Photoshop 版本及复现步骤。

> **安全提醒**：请勿在公开 Issue 或截图中泄露任何 **API 密钥、账号密码或含机密商业信息的设计原图**。

### 许可与商标声明

- 本仓库提供的桌面安装程序与内置插件均为 DesignEcho 官方二进制发行版本，仅供合法下载与使用；未经授权请勿反编译、篡改或二次打包分发。
- **Adobe**、**Adobe Photoshop** 与 **Adobe Creative Cloud** 是 Adobe Inc. 在美国和/或其他国家或地区的注册商标或商标。DesignEcho 为独立第三方软件，与 Adobe Inc. 无任何隶属、赞助或官方背书关系。

---

<div align="center">
  <sub>DesignEcho · Built for Designers Working in Adobe Photoshop</sub>
</div>

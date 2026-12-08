<div align="center">

# DesignEcho

**懂设计的 AI 协作桌面端 — 把自然语言需求与实拍素材变成可编辑的 Adobe Photoshop 交付物**

*Official Desktop Releases & Update Feed for DesignEcho — AI Design Assistant for Adobe Photoshop.*

[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?logo=windows&logoColor=white)](#平台支持)
[![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20%2F%20Intel%20(Planned)-555555?logo=apple&logoColor=white)](#平台支持)
[![Photoshop](https://img.shields.io/badge/Photoshop-2024%20(25.0%2B)-31A8FF?logo=adobephotoshop&logoColor=white)](#系统要求)
[![Latest Release](https://img.shields.io/badge/Latest-v1.0.0-2ea44f)](https://github.com/CHEN126110/DesignEcho-Releases/releases)
[![Privacy](https://img.shields.io/badge/Privacy-Local%20First-6e5494)](#安全隐私与网络边界)

[产品简介](#产品简介) · [平台支持](#平台支持) · [核心能力](#核心能力) · [下载与校验](#下载校验与安装) · [快速上手](#快速上手) · [版本历史](#版本历史与更新策略) · [隐私与安全](#安全隐私与网络边界) · [常见问题](#常见问题) · [反馈与声明](#反馈支持与法律声明)

</div>

---

## 产品简介

大多数 AI 绘图工具只能生成一张无法直接改字或调整图层的扁平图片，很难真正进入商业设计交付流程。

**DesignEcho** 是一款直接与本机 **Adobe Photoshop** 深度协同的 AI 设计桌面应用。它能够理解你的设计需求、浏览项目实拍素材、参考你指定的视觉风格与网页版式，直接在 Photoshop 中创建真实的图层结构（文字层、图层组、形状、蒙版、图层样式与多画布），并在关键步骤后自动查看真实画布完成视觉自检，最终交付**设计师随时可接手精修的 `.psd` / `.psb` 源文件与成品图**。

> 本仓库为 **DesignEcho 官方安装包、版本说明与自动更新分发主页**。全部历史版本均长期留档在右侧 [**Releases**](https://github.com/CHEN126110/DesignEcho-Releases/releases) 页面。

---

## 平台支持

| 平台 | 架构 | 当前状态 | 安装与更新方式 |
| --- | --- | --- | --- |
| **Windows 10 / 11** | 64 位（`x64`） | **已支持（`v1.0.0` 首发）** | 安装向导（`.exe`）自动部署 Photoshop 插件，支持客户端内自动更新 |
| **macOS 13+** | Apple Silicon（`arm64`，M1–M4） | **适配规划中** | 计划提供独立 `.dmg` 安装包、Apple 公证、应用内插件安装与自动更新 |
| **macOS 13+** | Intel（`x64`） | **适配规划中** | 计划提供独立 `.dmg` 安装包与自动更新 |
| **浏览器助手扩展（可选）** | Chrome / Edge（跨平台） | **已支持（`v1.4.12`）** | 浏览器本地扩展，用于辅助读取你浏览器中已打开的登录态参考网页 |

> 如你正在等待 macOS 版本或希望优先支持特定的 macOS + Photoshop 组合，欢迎在 [**Issues**](https://github.com/CHEN126110/DesignEcho-Releases/issues) 中留言反馈。

---

## 核心能力

- **Adobe Photoshop 原生可编辑分层交付**
  - 内置官方 Photoshop 插件（安装时自动部署），所有画布操作均按真实图层落地并自动核对结果，输出结构清晰、设计师随时可手动微调的 `.psd` / `.psb` 源文件。
- **边做边看的视觉自检闭环**
  - 支持项目实拍素材总览选图与单图精读，准确理解画面主体、构图与色彩层次。
  - 每次关键排版后自动查看当前 Photoshop 真实画面，核验文字可读性、对比度与留白比例，在成稿前发现并修正压字、撞色与裁切问题。
- **参考画布与参考网页结构拆解**
  - 在工作台并排管理画布、参考图、便签与网页参考链接；坚持 **「只有你明确引用的素材才进入对话」**，避免无关参考造成风格串味。
  - 支持公开设计网页首屏及多屏结构拆解；配合可选的 **DesignEcho 浏览器助手**，可在不绕过登录的前提下读取你在 Chrome / Edge 中已打开的参考页面。
- **自有模型密钥自由切换 + 本地离线抠图**
  - 自由配置主流云端视觉大模型密钥（兼容自定义服务商与本地 Ollama），不被单一平台绑定。
  - 支持按需下载本地离线视觉模型（主体识别与精细抠图），全程在你的电脑本地完成推理。
- **本地素材库与个人工作法**
  - 支持只读连接本地 Eagle 素材库进行视觉检索；可将常用设计规范整理成可复用工作法，随项目需求按需启用。

---

## 工作原理

```text
自然语言设计需求 + 项目实拍素材 + 明确引用的参考图 / 网页链接
                             │
                             ▼
                  DesignEcho 桌面设计工作台
             （需求理解 · 选图读图 · 排版审校）
                             │
                仅限本机安全通信（不暴露局域网）
                             │
                             ▼
               Adobe Photoshop（官方内置插件）
         （真实分层制作：文字、形状、蒙版、样式与导出）
                             │
                             ▼
        可编辑分层 PSD / PSB 源文件 + 成品图（自动看图核验）
```

---

## 系统要求

| 项目 | 最低要求 |
| --- | --- |
| **操作系统** | Windows 10 / 11（64 位） · macOS 13+（适配规划中） |
| **Adobe Photoshop** | Adobe Photoshop 2024（`25.0`）或更新版本（兼容 2024 / 2025 / 2026） |
| **Adobe Creative Cloud** | 需保留 Creative Cloud 桌面组件，用于自动安装与升级 Photoshop 插件 |
| **模型访问** | 自行准备任一受支持的云端视觉模型 API 密钥，或配置本地 Ollama |
| **可选配套** | Chrome / Edge（加载浏览器助手扩展）、Eagle（本地参考素材库） |

---

## 下载、校验与安装

### 1. 获取官方安装文件

前往右侧 [**GitHub Releases**](https://github.com/CHEN126110/DesignEcho-Releases/releases) 下载对应版本的官方资产：

- **Windows 主安装包**：`DesignEcho-Setup-<版本>-Windows-x64.exe`（已内置 Photoshop 插件）
- **浏览器助手（可选）**：`DesignEcho-Browser-Extension-<版本>.zip`（Chrome / Edge 扩展包）

### 2. 校验文件完整性（推荐）

每次发布的 Release 说明均附带官方 **SHA-256** 校验码。运行安装程序前，建议在 Windows PowerShell 中核对下载文件的哈希值与 Release 页面完全一致：

```powershell
Get-FileHash .\DesignEcho-Setup-1.0.0-Windows-x64.exe -Algorithm SHA256
```

或使用命令提示符：

```cmd
certutil -hashfile DesignEcho-Setup-1.0.0-Windows-x64.exe SHA256
```

### 3. 安装步骤（Windows）

1. **安装前建议先关闭正在运行的 Adobe Photoshop**。
2. 双击运行安装向导，选择安装目录完成安装：
   - 早期版本暂未配置商业代码签名证书，首次运行可能弹出 Windows SmartScreen 提示；核对 SHA-256 无误后，点击 **「更多信息」→「仍要运行」** 即可继续。
   - 安装向导会自动检测本机 Photoshop 2024+ 环境，并调用 Adobe Creative Cloud 官方组件安装或升级 DesignEcho 插件。
3. 安装完成后启动 Photoshop，在顶部菜单 **「增效工具 / 插件 → DesignEcho」** 打开面板，即可与桌面端自动连接。

### 4. （可选）安装 Chrome / Edge 浏览器助手

如需在参考栏拆解需要登录态的电商或设计网站：

1. 将 `DesignEcho-Browser-Extension-<版本>.zip` 解压到一个固定目录（日常使用期间请勿删除该目录）；
2. 在 Chrome 地址栏打开 `chrome://extensions`（Edge 打开 `edge://extensions`），开启右上角 **开发者模式**；
3. 点击 **加载已解压的扩展程序**，选择解压后的扩展目录；
4. 点击浏览器工具栏扩展图标，确认显示 **已连接** 状态即可使用。

---

## 快速上手

1. **配置模型密钥**：首次启动 DesignEcho 后，点击右上角 **设置 → API 密钥**，填写你使用的视觉模型 API 密钥并测试连通。
2. **打开项目目录**：在首页选择一个包含产品实拍图、素材或已有 PSD 的本地项目文件夹。
3. **引用参考并发起设计**：
   - 在左侧参考栏拖入参考图、便签或粘贴参考网页链接，点击 `↗ 引用到对话`；
   - 用自然语言描述你的设计目标（画幅尺寸、受众、视觉方向与关键文案），DesignEcho 会在 Photoshop 中分层制作并自动完成视觉自检。
4. **随时接手微调**：所有图层实时生成在你本机 Photoshop 中，你可以随时手动修改字号、位置或色调，再继续下一轮协作。

---

## 版本历史与更新策略

### 官方更新与留档政策

- **规范版本号与稳定通道**：采用清晰的版本号递增规范（`主版本.次版本.修订号`），客户端仅接收正式稳定版更新，不推送未经验证的测试构建，也不允许静默降级。
- **不打断创作的自动更新**：客户端会在后台检查并差量下载新版本，绝不在设计任务进行期间强制重启；你可随时选择立即重启升级，或在正常退出应用时自动完成安装。
- **不可变版本历史**：所有已公开发布的版本在 [**Releases**](https://github.com/CHEN126110/DesignEcho-Releases/releases) 中永久保留且不覆盖历史资产。自 `v1.0.1` 起，每次新版本发布均以用户视角公开记录 **解决的真实问题（原问题 → 本版修复 → 如何确认生效）**、**新增与改进**、**已知注意事项** 与 **SHA-256 校验码**。

### 版本历史

| 版本 | 发布日期 | 适用平台 | 内置 PS 插件 | 状态 | 版本摘要 |
| --- | --- | --- | --- | --- | --- |
| [`v1.0.0`](https://github.com/CHEN126110/DesignEcho-Releases/releases/tag/v1.0.0) | `2026-12-08` | Windows 64 位 | `v2.0.0` | **已发布（Latest）** | DesignEcho Windows 首个纯净初始化正式版：支持原生 Photoshop 分层交付、视觉自检闭环、参考画布与网页拆解、自有模型密钥安全托管、本地离线抠图与无损卸载 |

> 后续每当发布 `v1.0.1`、`v1.1.0` 或 macOS 首个正式版本时，本表将按时间倒序追加并直接链接至对应的 GitHub Release 页面。

---

## 安全、隐私与网络边界

- **纯净初始化发行**：官方安装包不包含任何预设账号、密码、API 密钥、历史聊天记录或预置模型文件，每次发版均通过全包合规扫描。
- **本地系统加密存储**：用户配置的模型密钥通过操作系统级安全机制加密保存，独立存放于正式版用户目录，与系统其他数据隔离。
- **直连模型商、零遥测**：请求直接发往你自行配置的模型服务商，**不经过第三方中转服务器，不收集设计原稿，无行为遥测或广告追踪**。
- **仅限本机通信**：桌面应用、Photoshop 插件与浏览器助手之间全部严格限定于你的电脑本地通信，绝不向局域网或公网开放控制接口。
- **平滑升级与无损卸载**：升级自动保留已有密钥与设置；通过系统应用设置正常卸载时，会自动注销 Photoshop 插件并清理应用自身数据与缓存，绝不触碰你项目目录中的 PSD 或图片作品。

---

## 常见问题

**Q：安装后在 Photoshop 菜单中找不到 DesignEcho 面板？**
- 请确认安装前已退出 Photoshop，安装完成后**完全重启一次 Photoshop**，再打开顶部菜单「增效工具 / 插件 → DesignEcho」；同时确认本机 Photoshop 版本为 2024（`25.0`）或更高。

**Q：安装时提示需要 Adobe 系统权限（如错误码 `-175`）怎么办？**
- 这是 Adobe Creative Cloud 插件安装组件请求系统授权；请在系统弹窗中允许授权，或待权限就绪后重新运行同一安装程序。

**Q：Windows 弹出 SmartScreen 安全提示是否正常？**
- 早期版本暂未配置商业代码签名证书，因此首次运行未签名的安装包可能触发 SmartScreen 提示。建议先对照对应 Release 页面公布的 SHA-256 校验码确认文件未被篡改，再点击「更多信息 → 仍要运行」。

**Q：什么时候支持 macOS（M1 / M2 / M3 / M4 或 Intel）？**
- macOS 支持已进入官方适配规划，目标覆盖 Apple Silicon（`arm64`）与 Intel（`x64`）双架构并提供原生签名公证与自动更新。进度与公测通知将第一时间在本仓库更新。

**Q：为什么本仓库只包含发布说明而没有源代码？**
- `DesignEcho-Releases` 是 DesignEcho 官方安装包、版本历史与自动更新清单的专用公开分发仓库；产品源代码目前保持私有维护。

---

## 反馈支持与法律声明

### 问题反馈与功能建议

欢迎通过本仓库的 [**GitHub Issues**](https://github.com/CHEN126110/DesignEcho-Releases/issues) 提交使用问题、改进建议或 macOS 适配需求。提交问题报告时建议附上：

1. DesignEcho 版本号与操作系统版本（如 `Windows 11 24H2`）；
2. Adobe Photoshop 具体版本号（如 `Photoshop 2025 26.x`）；
3. 清晰的复现步骤、现象说明及必要的界面截图。

> **安全提醒**：请勿在公开 Issue 或截图中暴露任何 **API 密钥、账号密码、私人 Token 或含机密商业信息的设计原图**。

### 许可与商标声明

- 本仓库提供的桌面端安装程序、插件与配套扩展均为 DesignEcho 官方二进制发行版本，仅供合法下载与使用；未经官方授权，请勿进行反编译、篡改或二次打包分发。
- **Adobe**、**Adobe Photoshop** 与 **Adobe Creative Cloud** 是 Adobe Inc. 在美国和/或其他国家或地区的注册商标或商标。DesignEcho 为独立第三方桌面应用，与 Adobe Inc. 无任何隶属、赞助或官方背书关系。

---

<div align="center">
  <sub>DesignEcho · Official Desktop Releases · Built for Designers Working in Adobe Photoshop</sub>
</div>

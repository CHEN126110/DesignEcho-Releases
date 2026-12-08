<div align="center">

# DesignEcho

**会设计的 AI Agent — 把自然语言需求与实拍素材变成可编辑的 Adobe Photoshop 交付物**

*AI Design Agent for Adobe Photoshop — turning natural-language briefs and project assets into fully editable, layered PSD deliverables.*

[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?logo=windows&logoColor=white)](https://github.com/CHEN126110/DesignEcho-Releases/releases)
[![Photoshop](https://img.shields.io/badge/Photoshop-2024%20(25.0%2B)-31A8FF?logo=adobephotoshop&logoColor=white)](https://github.com/CHEN126110/DesignEcho-Releases/releases)
[![Release](https://img.shields.io/badge/Release-v1.0.0-2ea44f)](https://github.com/CHEN126110/DesignEcho-Releases/releases)
[![Privacy](https://img.shields.io/badge/Data-Local%20First%20%26%20BYOK-6e5494)](#-隐私与安全设计)

[下载安装](#-下载与安装) · [核心能力](#-核心能力) · [工作原理](#-工作原理) · [快速上手](#-快速上手) · [版本历史](#-版本历史) · [常见问题](#-常见问题)

</div>

---

## ✨ DesignEcho 是什么

大多数 AI 绘图工具只能生成一张扁平的静态图片，设计师很难直接改字、换图或做细节微调。

**DesignEcho** 是一款直接与本机 **Adobe Photoshop** 深度协同的桌面设计 Agent：它能浏览你的项目实拍图、理解参考图与网页版式、在 Photoshop 里创建真实的图层结构（文字层、形状、蒙版、图层样式与多画布），并把每一步的真实画布截图读回给多模态大模型进行视觉自检与终审，最终交付**设计师随时可接手精修的 `.psd` / `.psb` 源文件与成品图**。

---

## 🚀 核心能力

- **Photoshop 原生可编辑交付（UXP 插件直连）**
  - 内置官方 Photoshop UXP 插件（安装向导自动部署），通过本机回环通道（`127.0.0.1`）安全驱动 Photoshop。
  - 所有画布写入均走事务边界与写后读回校验，输出真实可编辑文字层、组结构、裁切蒙版、阴影/描边/渐变与精准导出。
- **多模态「手眼协同」视觉闭环**
  - 支持项目素材联系表总览选图与单图精读，自动理解画面构图、留白与色彩关系。
  - 每次关键布局与排版后将真实 Photoshop 画布读回给同一个多模态模型，配合本地像素可读性与负空间检测，在终审前自动发现并修正盖字、撞色与裁切问题。
- **无限参考画布与参考网页拆解**
  - 在工作台并排管理项目 PSD 画框、参考图、便签与参考链接；**只有明确引用的素材才进入对话**，避免不同风格参考互相干扰。
  - 粘贴公开设计网页链接自动抓取首屏预览与摘要，支持多屏视觉结构拆解；配合可选的 **DesignEcho 浏览器助手**扩展，可在不绕过登录的前提下读取你 Chrome/Edge 中已打开的参考页面。
- **BYOK 多模型自由切换 + 本地视觉能力**
  - 支持自由配置主流云端多模态模型 API Key（及 OpenAI 兼容自定义服务商 / 本地 Ollama）。
  - 支持按需在设置中下载本地 ONNX 视觉模型（如主体检测与精抠），全程在本机离线推理。
- **本地资产与知识联动**
  - 支持只读连接本地 Eagle 素材库，辅助风格检索与视觉参考学习；项目级设计笔记与工作流沉淀在本地项目目录内。

---

## 🧩 工作原理

```text
自然语言需求 + 项目实拍素材 + 显式引用的参考图 / 网页链接
                          │
                          ▼
            DesignEcho 桌面端 Agent 工作台
      （多模态规划 · 选图读图 · 像素可读性核验 · 终审）
                          │
           本机回环 127.0.0.1 WebSocket（不暴露局域网）
                          │
                          ▼
           Adobe Photoshop（DesignEcho UXP 插件）
      （事务化创建/编辑图层、文字、蒙版、样式与多画布导出）
                          │
                          ▼
       可编辑分层 PSD / PSB 源文件 + 成品图（读回自检闭环）
```

---

## 💻 系统要求

| 项目 | 要求 |
| --- | --- |
| **操作系统** | Windows 10 / 11（64 位） |
| **Adobe Photoshop** | Photoshop 2024（`25.0`）或更新版本（兼容 2024 / 2025 / 2026） |
| **Adobe Creative Cloud** | 需保留 Creative Cloud 桌面组件（UPIA），用于自动安装/升级 UXP 插件 |
| **模型访问（BYOK）** | 需自行准备任一受支持的云端多模态模型 API Key，或配置本地 Ollama |
| **可选配套** | Chrome / Edge（用于加载浏览器助手扩展）、Eagle（本地素材库） |

---

## 📦 下载与安装

1. 前往本仓库右侧的 [**Releases 页面**](https://github.com/CHEN126110/DesignEcho-Releases/releases) 下载最新版本的 Windows 安装包：
   - `DesignEcho-Setup-<版本>-Windows-x64.exe`（已内置 Photoshop UXP 插件）
   - （可选）`DesignEcho-Browser-Extension-<版本>.zip`（Chrome / Edge 浏览器助手扩展）
2. **安装前建议先关闭正在运行的 Photoshop**。
3. 双击运行安装向导，选择安装目录完成安装：
   - 如 Windows 弹出 **SmartScreen「Windows 已保护你的电脑」**（早期版本暂未配置商业代码签名证书），点击 **「更多信息」→「仍要运行」** 即可。
   - 安装向导会自动检查本机 Photoshop 2024+ 环境，并调用 Adobe 官方 UPIA 组件部署 DesignEcho UXP 插件。
4. 安装完成后启动 Photoshop，在顶部菜单 **「增效工具 / 插件 → DesignEcho」** 打开面板，即可与桌面端自动握手连接。

### （可选）安装 Chrome / Edge 浏览器助手

如果你需要在参考栏拆解淘宝、天猫、小红书等需要登录态的参考网页：
1. 将 `DesignEcho-Browser-Extension-<版本>.zip` 解压到一个固定目录（请勿删除该目录）；
2. 在 Chrome 打开 `chrome://extensions`（Edge 打开 `edge://extensions`），开启右上角 **开发者模式**；
3. 点击 **加载已解压的扩展程序**，选择解压后的目录；
4. 点击浏览器工具栏扩展图标，确认显示 **已连接（端口 8769）** 即可使用。

---

## 🎯 快速上手

1. **配置模型密钥（首次启动）**：打开 DesignEcho → 点击右上角 **设置 → API 密钥**，填写你使用的多模态模型服务商 API Key 并测试连通。
2. **打开或新建项目**：在首页选择一个包含素材图片或 PSD 的本地项目文件夹。
3. **开始协作设计**：
   - 在左侧参考栏拖入参考图、便签或粘贴参考网页链接，点击 `↗ 引用到对话`；
   - 用自然语言描述你的设计目标（画幅、受众、风格、必须保留的文字或原稿结构），DesignEcho 会自动选图、在 Photoshop 中分层制作并做视觉自检。
4. **随时接手微调**：所有图层都在你本机 Photoshop 里实时生成，你可以随时手动调整字号、位置或色彩，再让 Agent 继续下一轮修改。

---

## 🔒 隐私与安全设计

- **纯净初始化发行包**：官方安装包不包含任何预设账号、密码、API Key、聊天记录、个人路径或模型权重，打包流程自动执行全包凭据与违禁文件扫描。
- **独立用户配置目录**：正式版数据严格隔离在 `%APPDATA%\DesignEcho-User`，密钥通过系统加密存储保存在本机，直接发往你配置的模型服务商，不经第三方中转服务器。
- **本机回环监听**：桌面端与 Photoshop 插件、WebView 面板、MCP 与浏览器助手之间全部绑定 `127.0.0.1` 回环地址，不向局域网暴露控制端口。
- **完整可卸载**：通过 Windows 应用设置卸载时，会自动注销 Photoshop 插件并清理正式版自身配置与缓存，不会删除你项目目录里的任何 PSD 或图片作品。

---

## 📜 版本历史

所有已发布版本均长期保留在 [**GitHub Releases**](https://github.com/CHEN126110/DesignEcho-Releases/releases)（已发布版本号不可覆盖，每次修复与改进均递增版本）。  
每个版本的 Release Notes 都按统一标准记录：**解决的真实用户问题（原问题 → 本版修复 → 验证方式）**、**新增与改进**、**已知边界**及安装包 **SHA-256 校验码**。

| 版本 | 日期 | 内置 PS 插件 | 状态 | 核心修复与改进摘要 |
| --- | --- | --- | --- | --- |
| `v1.0.0` | `2026-12-08` | `UXP v2.0.0` | 首个正式候选（新机验证中，待上架 Releases） | 首个纯净初始化 Windows x64 安装包；含参考栏显式链接输入框与登录态浏览器扩展接管、实拍图联系表与双审美隔离升级、全端口 `127.0.0.1` 绑定、卸载死锁修复与空白新机首启引导 |

> 后续每当发布 `v1.0.1`、`v1.1.0` 等新版本时，本表会按时间倒序追加记录，并直接链接到对应版本的 GitHub Release 详情页，方便回溯任意历史版本。

---

## ❓ 常见问题

**Q：打开 Photoshop 后找不到 DesignEcho 面板？**
- 请确认安装前已关闭 Photoshop，安装后**完全重启一次 Photoshop**，再到菜单「增效工具 / 插件 → DesignEcho」查看；并确认 Photoshop 版本为 2024（`25.0`）或更高。

**Q：安装时提示需要 Adobe 权限（错误码 `-175`）怎么办？**
- 这是 Adobe Creative Cloud 插件安装组件（UPIA）请求系统授权；请在弹窗出现时允许授权，或在系统权限就绪后重新运行同一安装程序。

**Q：本仓库为什么没有包含源代码？**
- 本仓库（`DesignEcho-Releases`）是 DesignEcho 官方桌面安装包、版本说明与自动更新清单（`latest.yml`）的专用公开分发仓库；项目源代码目前保持私有维护。

---

<div align="center">
  <sub>DesignEcho · Built for Designers Working in Adobe Photoshop</sub>
</div>

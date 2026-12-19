<div align="center">

<img src="assets/mdre-icon.png" alt="MDre Logo" width="88" height="88" />

# MDre 2.1

**轻量、直接、本地优先的跨平台 Markdown 写作、阅读与知识库工具**

桌面端基于 **Rust + Tauri v2** 全面重写：安装包仅 **4.69 MB**（较旧版缩小 **94.9%**），启动后主进程工作集 **30.4 MB**，私有内存仅 **6.3 MB**。

[![Release](https://img.shields.io/badge/Release-v2.1.1-1F6F5F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.1.1)
[![Windows Rust](https://img.shields.io/badge/Windows-Rust%20%2F%20Tauri%204.69%20MB-1F6F5F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.1.1)
[![Android](https://img.shields.io/badge/Android-6.23%20MB-2E7D6F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.1.1)
[![HarmonyOS](https://img.shields.io/badge/HarmonyOS%20API%2026-4.78%20MB-2E7D6F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.1.1)
[![Local-First](https://img.shields.io/badge/Privacy-100%25%20Local--First-334155?style=flat-square)](#隐私与本地优先)

[产品官网 (jensen-yao.github.io/MDre)](https://jensen-yao.github.io/MDre/) · [立即下载 v2.1.1](https://github.com/Jensen-Yao/MDre/releases/tag/v2.1.1) · [English README](readme.en.md)

<br />

<img src="assets/screenshot-reading.png" alt="MDre 2.1.1 阅读界面：YAML 卡片、Callout、公式与 Mermaid 图表" width="100%" />

</div>

---

## 为什么选择 MDre？

MDre 面向 **Windows、Android、HarmonyOS 与 iOS**，参考市面上常见 Markdown 阅读器与写作工具（如 Typora、Obsidian）的核心体验取舍，打造一款**打开即读、随处落笔、克制轻量、100% 本地优先**的日常文档工作台。

无须云账号、无须插件配置、拒绝遥测上报——双击文件立刻进入安静的阅读与写作状态。

---

## 2.1.1 更新内容（2026-12-20）

一次专注「写得顺手」的补丁更新，四端同步：

- **三态排版统一**：阅读、实时编辑、源码模式共用同一套字体、字号、行高、栏宽与内边距，切换模式时文字不再跳动；修复全新环境首次启动正文只有 8px 的问题。
- **切换模式保持位置**：在长文很靠后的位置切换阅读 / 编辑 / 源码，位置不丢。视图排版完成（代码块、公式、图表拿到真实尺寸）前持续对齐，用户一滚动或输入立即放手。分栏预览新增「左右互换」，预览可以放在源码左侧。
- **打字机模式真正定住当前行**：正在写的那一行停在窗口约 42% 的高度，输入、移动、翻页时保持不动，并带整行底色；实时编辑与源码模式都可用（`F9`）。
- **搜索与替换补全**：三种视图一致——`Ctrl+F` 直接查找文档里选中的文字，`Shift+Enter` / `F3` 前后跳转，替换行独立展开（`Enter` 换一处、`Ctrl+Enter` 全部替换），支持正则与捕获组替换（`$1`、`$<name>`）；修复了 `Shift+Enter` 方向相反与首次 `Enter` 无响应的问题。
- **字体扩展与「未安装」标记**：中文 20 款、英文 20 款、代码 16 款字体，并可在「自定义字体…」里填设备上已有的任意字体名；设备没有的字体会标「（未安装）」，不会选了没反应。
- **18 家模型目录按官方文档重建 + 深度思考默认开启**：清理已下线的模型 ID（如 `deepseek-chat`、`gpt-4o`、`o3-mini`），每家厂商换成当前推荐型号；深度思考默认开启并带开关，聊天请求最长等待 5 分钟；老配置里已停用的模型 ID 与搬家后的接口域名在加载时自动迁移。
- **推理等级**：模型表单新增「推理等级」——有官方文档依据的 49 个型号给下拉列表，其余厂商可自行填写等级与参数名。
- **本地 Agent**：可把提示词交给本机已安装的 Claude Code、Codex CLI、OpenCode、Antigravity 与 GitHub Copilot CLI。

<img src="assets/screenshot-typewriter.png" alt="MDre 2.1.1 打字机模式：正在写的那一行停在固定高度并带整行底色" width="100%" />

---

## 2.1 核心升级亮点（自 2.1.0 起）

### 1. Rust + Tauri v2 极致轻量桌面端

我们将 Windows 桌面端从旧架构全面重写为 **Rust + Tauri v2** 原生内核，并完成了全栈首屏包体精简、流式工作区检索与本地内存治理（下表为 2.1.1 实测）：

| 对比指标 | 2.0.4 旧版 | **2.1.1 Rust / Tauri v2** | 优化幅度 |
| --- | ---: | ---: | ---: |
| Windows 安装包（Setup） | 91.79 MB | **4.69 MB** | **-94.9%** |
| Windows 便携单文件（Portable） | — | **7.27 MB** | 免安装即开即用 |
| Windows 启动内存（工作集 / 私有，启动 10 秒后的主进程） | ~165 MB | **30.4 MB / 6.3 MB** | **-81% 以上** |
| 首屏核心 JS 体积 | 1,972 kB | **1,276 kB** | **-35.3%** |
| HarmonyOS API 26 签名包 | 5.97 MB | **4.79 MB** | **-19.8%** |
| Android Standard / Pro APK | 6.44 MB | **6.23 MB / 6.23 MB** | 更小更快 |

### 2. 三态无缝编辑与统一搜索（绝不跳回顶部）

- **双击任意段落原位编辑**：阅读长文档时，双击任意段落或点击右下角「原地编辑」，立刻在当前视口位置进入所见即所得（Live Preview）编辑并定位光标，不再跳回文档顶部。
- **源码分栏实时预览（`Ctrl+Shift+V`）**：桌面宽屏支持源码编辑与实时渲染双栏、按比例联动滚动，并可一键「左右互换」；支持智能成对括号包裹、粘贴网址自动转 Markdown 链接与列表回车自动续行。
- **三态统一检索引擎**：阅读态、实时编辑态、源码态共享同一套正则与高亮引擎（区分大小写 / 全词匹配 / 正则表达式 / 跨粗体斜体短语 / 代码块精准高亮），**搜索过程中自由切换三种模式或 `Ctrl+S` 保存，始终停留在当前命中项**；替换在三种视图下一致，支持捕获组。

<img src="assets/screenshot-split.png" alt="MDre 2.1.1 源码分栏实时预览" width="100%" />

### 3. 对齐专业写作工具的日常细节

- **命令面板与快速跳转（`Ctrl+Shift+P`）**：一屏检索全部命令、大纲标题与工作区文件。
- **YAML Front-Matter 卡片 & Callout 提示框**：自动将头部 YAML 元数据渲染为精致卡片，原生支持 `[!NOTE]` / `[!TIP]` / `[!IMPORTANT]` / `[!WARNING]` / `[!CAUTION]`。
- **阅读体验细节**：顶部阅读进度条、浮动回到顶部、点击底部统计展开详细字数与预计阅读时长、任务清单阅读态直接勾选、图片与 Mermaid 图表点击灯箱滚轮缩放、专注模式（`F8`）段落柔焦、打字机模式（`F9`）。
- **一键复制富文本 & 多格式导出**：支持「复制富文本」直接粘贴至公众号、Word、飞书与 Notion；导出中心支持 PDF、Word (`.docx`)、独立 HTML、OPML、纯文本等格式（Windows 自动接入本机 Pandoc）。
- **性能与内存管理面板**：设置页实时查看文档内存、撤销历史、知识库堆占用与本地存储，支持一键整理内存与清理缓存（保留磁盘索引数据）。

### 4. 本地知识库 & 18 家内置大模型 API（桌面端 & Pro 版）

- **100% 本地知识库（IndexedDB 按需延迟加载）**：支持索引整个工作区文件夹、收录当前文档或批量导入 Markdown/文本；内置离线中英文 **BM25 全文检索**，也可配置 Embedding 向量模型启用 **BM25 + 语义向量混合检索（RRF 融合）**，向量经 4 位量化压缩节省内存。
- **带溯源引用的 RAG 问答与知识地图（MOC）**：AI 回答自动附带 `[1]`、`[2]` 章节来源芯片，点击直达对应原文档行位；支持一键生成知识地图 MOC 笔记、问答归档为 Markdown 与完整 JSON 备份导入导出。
- **18 家内置大模型厂商 + 多配置方案**：覆盖 DeepSeek、通义千问、Kimi、智谱 GLM、豆包 / 火山方舟、MiniMax、硅基流动、腾讯混元、百度千帆、OpenAI、Anthropic Claude（原生 Messages 协议）、Google Gemini、xAI Grok、Groq、OpenRouter、Ollama 本地模型、LM Studio 与自定义 OpenAI / Anthropic 兼容接口；支持 API 连通性一键测试、深度思考链折叠展示与逐模型的推理等级。

<img src="assets/screenshot-kb-rag.png" alt="MDre 2.1.1 本地知识库与带引用 RAG 问答" width="100%" />

---

## 跨平台展示

| 桌面端（Rust / Tauri v2） | 移动端（Android / HarmonyOS / iOS） |
| :---: | :---: |
| <img src="assets/screenshot-reading.png" alt="桌面端阅读" width="640" /> | <img src="assets/screenshot-mobile.png" alt="移动端适配" width="215" /> |

---

## 下载安装（v2.1.1）

前往 [GitHub Releases v2.1.1](https://github.com/Jensen-Yao/MDre/releases/tag/v2.1.1) 获取各平台正式安装包：

| 平台 | 文件 | 体积 | 说明 |
| --- | --- | ---: | --- |
| **Windows 安装版** | `MDre-Windows-2.1.1-Setup.exe` | **4.69 MB** | Rust + Tauri v2 原生安装器，含全套文件关联、本地知识库与 AI |
| **Windows 便携版** | `MDre-Windows-2.1.1-Portable.exe` | **7.27 MB** | 免安装单文件可执行程序，随身携带即点即用 |
| **Android 标准版** | `MDre-Android-2.1.1-standard.apk` | **6.23 MB** | 专注纯净本地阅读、编辑与导出，零隐私弹窗、不采集设备码 |
| **Android Pro 版** | `MDre-Android-2.1.1-pro.apk` | **6.23 MB** | 包含 18 厂商 AI、本地知识库与离线授权绑定 |
| **HarmonyOS 正式版** | `MDre-HarmonyOS-2.1.1.zip` | **4.78 MB** | 内含 API 26 签名 `.app` 包，支持手机 / 平板 / 2in1 设备与多文件选择 |
| **iOS (Expo)** | 源码同步至 `2.1.1` | — | 支持通过 EAS Build 构建 TestFlight 版本 |

> **支持格式**：`.md`、`.markdown`、`.mdown`、`.mkd`、`.txt`、`.html`、`.htm`、`.json`、`.xml`（JSON/XML 自动进入可折叠、可排序的结构化树形视图）。

---

## 隐私与本地优先

MDre 始终坚持**本地优先**原则：

- 基础阅读、编辑、搜索、导出与离线知识库检索 **100% 在本地完成**，无账号体系、无云同步、无遥测与广告。
- HTML 渲染严格执行白名单安全过滤，禁止 `script`、`iframe`、`object`、`embed`、`base` 等危险标签。
- 仅在用户主动配置 API Key（或本地 Ollama 地址）并手动点击 AI / 翻译 / 向量化按钮时，才会向所选服务商发送当前请求内容。

相关政策文档：
- [MDre 标准版隐私政策](<MDre agreement.md>)
- [MDre Pro 版隐私政策](<MDre Pro agreement.md>)

---

<div align="center">

**MDre** · Crafted by **Jensen Yao**

[产品官网](https://jensen-yao.github.io/MDre/) · [版本下载](https://github.com/Jensen-Yao/MDre/releases) · [问题反馈](https://github.com/Jensen-Yao/MDre/issues)

</div>

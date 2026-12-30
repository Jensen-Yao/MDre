<div align="center">

<img src="assets/mdre-icon.png" alt="MDre Logo" width="88" height="88" />

# MDre 2.3

**轻量、直接、本地优先的跨平台 Markdown 写作、阅读与知识库工具**

桌面端基于 **Rust + Tauri v2** 全面重写：安装包仅 **4.94 MB**（较旧版缩小 **94.6%**），启动后主进程工作集 **29.2 MB**，私有内存仅 **6.4 MB**。

[![Release](https://img.shields.io/badge/Release-v2.3.0-1F6F5F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.3.0)
[![Windows Rust](https://img.shields.io/badge/Windows-Rust%20%2F%20Tauri%204.94%20MB-1F6F5F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.3.0)
[![Android](https://img.shields.io/badge/Android-6.55%20MB-2E7D6F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.3.0)
[![HarmonyOS](https://img.shields.io/badge/HarmonyOS%20API%2026-5.03%20MB-2E7D6F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.3.0)
[![Local-First](https://img.shields.io/badge/Privacy-100%25%20Local--First-334155?style=flat-square)](#隐私与本地优先)

[产品官网 (jensen-yao.github.io/MDre)](https://jensen-yao.github.io/MDre/) · [立即下载 v2.3.0](https://github.com/Jensen-Yao/MDre/releases/tag/v2.3.0) · [English README](readme.en.md)

<br />

<img src="assets/screenshot-reading.png" alt="MDre 2.3.0 阅读界面：YAML 卡片、Callout、公式与 Mermaid 图表" width="100%" />

</div>

---

## 为什么选择 MDre？

MDre 面向 **Windows、Android、HarmonyOS 与 iOS**，参考市面上常见 Markdown 阅读器与写作工具（如 Typora、Obsidian）的核心体验取舍，打造一款**打开即读、随处落笔、克制轻量、100% 本地优先**的日常文档工作台。

无须云账号、无须插件配置、拒绝遥测上报——双击文件立刻进入安静的阅读与写作状态。

---

## 2.3.0 更新内容（2026-12-29）

一次关于「同时看几份文档」的版本，四端同步：

- **多标签页**：每打开一个文档就多一个标签——打开文件、最近文件、拖入、工作区，都开新标签，当前文档永远留着，不再弹「放弃修改？」。标签栏始终显示在工具栏下方；每个标签记住自己的阅读位置、视图模式、搜索词和未保存的修改；同一个文件已经在别的标签里时直接切过去。
- **关闭与切换**：点标签上的 ×、`Ctrl+W`、鼠标中键关闭；标签上右键有「关闭 / 关闭其他 / 关闭右侧 / 关闭全部」；标签栏右端的按钮一键关闭全部；会丢失修改时只问一次，并说明有几个。`Ctrl+Tab` / `Ctrl+Shift+Tab` 前后切换，`Ctrl+1`–`Ctrl+8` 到第几个，`Ctrl+9` 到最后一个（阅读模式下）。
- **一次打开多个文件**：「打开文件」对话框可以多选；一次拖入多个文件到窗口，每个各开一个标签。（桌面端）
- **侧栏显示当前文件所在的文件夹**：设置 → 通用里的新开关（默认关）。打开后，没有手动打开文件夹时，左侧显示当前文档所在的目录树，并随当前标签切换；这棵树只读。手动「打开文件夹」仍然优先。
- **桌面端不再需要激活码**：Windows 版的模型与知识库功能不再显示「离线授权」，也不需要设备码。Android Pro 的离线授权不变。
- **修复**：源码编辑器不再把 `Ctrl+Tab` 当成缩进；专注模式（`F8`）把标签栏也收起；切换标签后状态栏显示当前文档的名字。

<img src="assets/screenshot-tabs.png" alt="MDre 2.3.0 三个标签页：每个文档一个标签，侧栏显示当前文件所在的文件夹" width="100%" />

---

## 核心亮点（自 2.1 起，下表为 2.3.0 实测）

### 1. Rust + Tauri v2 极致轻量桌面端

我们将 Windows 桌面端从旧架构全面重写为 **Rust + Tauri v2** 原生内核，并完成了全栈首屏包体精简、流式工作区检索与本地内存治理（下表为 2.3.0 实测）：

| 对比指标 | 2.0.4 旧版 | **2.3.0 Rust / Tauri v2** | 优化幅度 |
| --- | ---: | ---: | ---: |
| Windows 安装包（Setup） | 91.79 MB | **4.94 MB** | **-94.6%** |
| Windows 便携单文件（Portable） | — | **7.63 MB** | 免安装即开即用 |
| Windows 启动内存（工作集 / 私有，启动 10 秒后的主进程） | ~165 MB | **29.2 MB / 6.4 MB** | **-81% 以上** |
| 首屏核心 JS 体积 | 1,972 kB | **1,345 kB** | **-31.8%** |
| HarmonyOS API 26 签名包 | 5.97 MB | **5.04 MB** | **-15.5%** |
| Android Standard / Pro APK | 6.44 MB | **6.55 MB / 6.55 MB** | 基本持平（多了协议层与界面） |

### 2. 三态无缝编辑与统一搜索（绝不跳回顶部）

- **双击任意段落原位编辑**：阅读长文档时，双击任意段落或点击右下角「原地编辑」，立刻在当前视口位置进入所见即所得（Live Preview）编辑并定位光标，不再跳回文档顶部。
- **源码分栏实时预览（`Ctrl+Shift+V`）**：桌面宽屏支持源码编辑与实时渲染双栏、按比例联动滚动，并可一键「左右互换」；支持智能成对括号包裹、粘贴网址自动转 Markdown 链接与列表回车自动续行。
- **三态统一检索引擎**：阅读态、实时编辑态、源码态共享同一套正则与高亮引擎（区分大小写 / 全词匹配 / 正则表达式 / 跨粗体斜体短语 / 代码块精准高亮），**搜索过程中自由切换三种模式或 `Ctrl+S` 保存，始终停留在当前命中项**；替换在三种视图下一致，支持捕获组。

<img src="assets/screenshot-split.png" alt="MDre 2.3.0 源码分栏实时预览" width="100%" />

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

<img src="assets/screenshot-kb-rag.png" alt="MDre 2.3.0 本地知识库与带引用 RAG 问答" width="100%" />

---

## 跨平台展示

| 桌面端（Rust / Tauri v2） | 移动端（Android / HarmonyOS / iOS） |
| :---: | :---: |
| <img src="assets/screenshot-reading.png" alt="桌面端阅读" width="640" /> | <img src="assets/screenshot-mobile.png" alt="移动端适配" width="215" /> |

---

## 下载安装（v2.3.0）

前往 [GitHub Releases v2.3.0](https://github.com/Jensen-Yao/MDre/releases/tag/v2.3.0) 获取各平台正式安装包：

| 平台 | 文件 | 体积 | 说明 |
| --- | --- | ---: | --- |
| **Windows 安装版** | `MDre-Windows-2.3.0-Setup.exe` | **4.94 MB** | Rust + Tauri v2 原生安装器，含全套文件关联、本地知识库与 AI |
| **Windows 便携版** | `MDre-Windows-2.3.0-Portable.exe` | **7.63 MB** | 免安装单文件可执行程序，随身携带即点即用 |
| **Android 标准版** | `MDre-Android-2.3.0-standard.apk` | **6.55 MB** | 专注纯净本地阅读、编辑与导出，零隐私弹窗、不采集设备码 |
| **Android Pro 版** | `MDre-Android-2.3.0-pro.apk` | **6.55 MB** | 包含 18 厂商 AI、本地知识库与离线授权绑定 |
| **HarmonyOS 正式版** | `MDre-HarmonyOS-2.3.0.zip` | **5.03 MB** | 内含 API 26 签名 `.app` 包，支持手机 / 平板 / 2in1 设备与多文件选择 |
| **iOS (Expo)** | 源码同步至 `2.3.0` | — | 支持通过 EAS Build 构建 TestFlight 版本 |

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

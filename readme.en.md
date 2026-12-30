<div align="center">

<img src="assets/mdre-icon.png" alt="MDre Logo" width="88" height="88" />

# MDre 2.3

**A lightweight, direct, local-first Markdown reader, tri-mode editor, and knowledge workbench.**

Rewritten on Windows with **Rust + Tauri v2**: **4.94 MB** installer (**-94.6%** vs legacy build), **29.2 MB** working set ten seconds after launch, and **6.4 MB** private memory.

[![Release](https://img.shields.io/badge/Release-v2.3.0-1F6F5F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.3.0)
[![Windows Rust](https://img.shields.io/badge/Windows-Rust%20%2F%20Tauri%204.94%20MB-1F6F5F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.3.0)
[![Android](https://img.shields.io/badge/Android-6.55%20MB-2E7D6F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.3.0)
[![HarmonyOS](https://img.shields.io/badge/HarmonyOS%20API%2026-5.03%20MB-2E7D6F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.3.0)
[![Local-First](https://img.shields.io/badge/Privacy-100%25%20Local--First-334155?style=flat-square)](#privacy--local-first)

[Product Homepage](https://jensen-yao.github.io/MDre/) · [Download v2.3.0](https://github.com/Jensen-Yao/MDre/releases/tag/v2.3.0) · [简体中文](readme.md)

<br />

<img src="assets/screenshot-reading.png" alt="MDre 2.3.0 Reading View with YAML card, Callouts, KaTeX, and Mermaid" width="100%" />

</div>

---

## Why MDre?

Built for **Windows, Android, HarmonyOS, and iOS**, MDre distills the daily ergonomics of modern Markdown readers and editors into a calm, instant-launch local workstation—no cloud account, no plugin overhead, and zero telemetry.

---

## What's New in 2.3.0 (2026-12-29)

A release about having several documents at hand, on every platform:

- **A tab for each document.** A file opened, a recent file, a drop, a file of the workspace: each takes a tab of its own, and the document in front stays as it is - nothing asks about discarding it any more. The tab bar sits under the toolbar, always; each tab keeps its own place, view, search and unsaved changes; a file already open in another tab comes forward instead of opening twice.
- **Closing and switching.** The × on a tab, `Ctrl+W` or the middle button closes it; a right-click offers close, close others, close to the right and close all; the button at the end of the bar closes everything at once. Where changes would be lost, one question says how many. `Ctrl+Tab` and `Ctrl+Shift+Tab` step through the tabs, `Ctrl+1` to `Ctrl+8` go to a tab and `Ctrl+9` to the last (in the reading view).
- **Several files at once.** The open dialog takes more than one file, and several files dropped on the window open in a tab each. On the desktop.
- **The sidebar shows the folder of the file in front.** One setting (Settings, General; off by default). On, with no folder opened by hand, the sidebar shows the directory of the document in front and follows the tab in front; that tree is read-only. A folder opened by hand still comes first.
- **No activation code on the desktop.** The Windows build no longer shows the offline license and asks for no device code to use models and the knowledge base. The offline license of MDre Pro on Android stays as it was.
- **Fixed**: the source editor no longer takes `Ctrl+Tab` for an indent; focus mode (`F8`) takes the tab bar with it; after switching tabs the status bar names the document in front.

<img src="assets/screenshot-tabs.png" alt="MDre 2.3.0 with three tabs: a tab for each document, and the sidebar showing the folder of the file in front" width="100%" />

---

## Highlights since 2.1 (figures measured on 2.3.0)

### 1. Rust + Tauri v2 Native Desktop Architecture

The Windows desktop app has been rewritten from the ground up with **Rust + Tauri v2**, paired with bundle deduplication, streaming workspace search, and active memory management (figures measured on 2.3.0):

| Benchmark | 2.0.4 Legacy | **2.3.0 Rust / Tauri v2** | Delta |
| --- | ---: | ---: | ---: |
| Windows Installer (NSIS) | 91.79 MB | **4.94 MB** | **-94.6%** |
| Windows Single-File Portable | — | **7.63 MB** | Zero-install portable binary |
| Windows Launch RAM (Working Set / Private, main process ten seconds after launch) | ~165 MB | **29.2 MB / 6.4 MB** | **-81%+** |
| Startup Core JS Bundle | 1,972 kB | **1,345 kB** | **-31.8%** |
| HarmonyOS API 26 Signed `.app` | 5.97 MB | **5.04 MB** | **-15.5%** |
| Android Standard / Pro APK | 6.44 MB | **6.55 MB / 6.55 MB** | About the same (adds the protocol layer and the new interface) |

### 2. Seamless Tri-Mode Editing & Unified Search

- **Edit right where you read**: Double-click any paragraph in Reading Mode (or tap the floating *Edit Here* button) to enter Live Preview at your exact scroll position and caret—never jumping back to the top.
- **Source Split Live Preview (`Ctrl+Shift+V`)**: Side-by-side raw Markdown and live rendered preview on wide screens with proportional scroll sync and a swap-sides button, plus smart bracket pairing, paste-URL-to-link, and automatic list continuation.
- **Unified Tri-Mode Search**: One consistent search engine across Reading, Live Edit, and Source (case sensitivity, whole-word, regex, cross-formatting phrases, and code-block highlights). Switch modes or press `Ctrl+S` mid-search without losing your active match; replace works the same in every view, capture groups included.

<img src="assets/screenshot-split.png" alt="MDre 2.3.0 Source Split Live Preview" width="100%" />

### 3. Thoughtful Everyday Writing & Reading Polish

- **Command Palette (`Ctrl+Shift+P`)**: Jump across commands, document headings, and workspace files from one keyboard overlay.
- **YAML Front-Matter Cards & Callouts**: Clean structured cards for front-matter metadata and styled `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, and `[!CAUTION]` callouts.
- **Reading & Review Essentials**: Reading progress bar, back-to-top button, detailed word-count & reading-time popover, clickable task checkboxes in Reading Mode, click-to-zoom lightbox for images & Mermaid diagrams, Focus Mode (`F8`), and Typewriter Mode (`F9`).
- **Copy Rich Text & Multi-Format Export**: Copy inline-styled HTML straight into Word, Notion, WeChat, or email; export to PDF, Word (`.docx`), standalone HTML, OPML, and more (with automatic local Pandoc integration on Windows).
- **Performance & Memory Panel**: Inspect live document size, undo history, lazy-loaded KB heap, and local storage in Settings, and trim caches in one click without losing disk data.

### 4. Local Knowledge Base & 18 Built-in AI Vendors (Desktop & Pro)

- **100% Local Knowledge Base (Lazy IndexedDB)**: Index entire workspace folders, single notes, or batch-imported files. Supports instant offline bilingual **BM25** search and optional **BM25 + Semantic Vector Hybrid RRF** with 4-decimal quantized embeddings.
- **Grounded RAG Q&A & Map of Content (MOC)**: Answers include clickable `[1]`, `[2]` source citations jumping straight to the matching note and line. Generate structured MOC summaries and export/import full JSON backups.
- **18 Built-in AI Vendors + Multi-Profile Management**: Preconfigured for DeepSeek, Qwen, Kimi, Zhipu GLM, Doubao / Volcano Ark, MiniMax, SiliconFlow, Tencent Hunyuan, Baidu Qianfan, OpenAI, Anthropic Claude (native Messages API), Google Gemini, xAI Grok, Groq, OpenRouter, Ollama, LM Studio, and custom OpenAI / Anthropic compatible endpoints, with one-click connection tests, foldable reasoning chains, and a reasoning level per model.

<img src="assets/screenshot-kb-rag.png" alt="MDre 2.3.0 Local Knowledge Base and RAG Q&A" width="100%" />

---

## Downloads (v2.3.0)

Get the latest signed packages from [GitHub Releases v2.3.0](https://github.com/Jensen-Yao/MDre/releases/tag/v2.3.0):

| Platform | Asset | Size | Notes |
| --- | --- | ---: | --- |
| **Windows Setup** | `MDre-Windows-2.3.0-Setup.exe` | **4.94 MB** | Rust + Tauri v2 NSIS installer with file associations, KB & AI |
| **Windows Portable** | `MDre-Windows-2.3.0-Portable.exe` | **7.63 MB** | Single-file portable binary, ready on double-click |
| **Android Standard** | `MDre-Android-2.3.0-standard.apk` | **6.55 MB** | Clean local reader/editor, no startup privacy gate or device ID |
| **Android Pro** | `MDre-Android-2.3.0-pro.apk` | **6.55 MB** | Includes 18-vendor AI, local Knowledge Base & offline license |
| **HarmonyOS** | `MDre-HarmonyOS-2.3.0.zip` | **5.03 MB** | Contains signed API 26 `.app` for phones, tablets, and 2-in-1 devices |
| **iOS (Expo)** | Synced to `2.3.0` | — | Ready for EAS Build / TestFlight distribution |

> **Supported formats**: `.md`, `.markdown`, `.mdown`, `.mkd`, `.txt`, `.html`, `.htm`, `.json`, `.xml` (JSON and XML open in an interactive collapsible, sortable structured reader).

---

## Privacy & Local-First

- Reading, editing, searching, exporting, and offline knowledge indexing happen **100% on your device**. No accounts, no cloud sync, no telemetry.
- HTML rendering enforces strict sanitization blocking `script`, `iframe`, `object`, `embed`, and `base` tags.
- Network requests occur only when you explicitly configure an AI/translation provider (or local Ollama endpoint) and trigger an action.

Privacy Policies:
- [Standard Privacy Policy](<MDre agreement.md>)
- [Pro Privacy Policy](<MDre Pro agreement.md>)

---

<div align="center">

**MDre** · Crafted by **Jensen Yao**

[Homepage](https://jensen-yao.github.io/MDre/) · [Releases](https://github.com/Jensen-Yao/MDre/releases) · [Issues](https://github.com/Jensen-Yao/MDre/issues)

</div>

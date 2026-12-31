<div align="center">

<img src="assets/mdre-icon.png" alt="MDre Logo" width="88" height="88" />

# MDre 2.3.1

**A lightweight, direct, local-first Markdown reader, tri-mode editor, and knowledge workbench.**

Rewritten on Windows with **Rust + Tauri v2**: **4.94 MB** installer (**-94.6%** vs legacy build), **31.3 MB** working set ten seconds after launch, and **6.4 MB** private memory.

[![Release](https://img.shields.io/badge/Release-v2.3.1-1F6F5F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.3.1)
[![Windows Rust](https://img.shields.io/badge/Windows-Rust%20%2F%20Tauri%204.94%20MB-1F6F5F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.3.1)
[![Android](https://img.shields.io/badge/Android-6.55%20MB-2E7D6F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.3.1)
[![HarmonyOS](https://img.shields.io/badge/HarmonyOS%20API%2026-5.03%20MB-2E7D6F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.3.1)
[![Local-First](https://img.shields.io/badge/Privacy-100%25%20Local--First-334155?style=flat-square)](#privacy--local-first)

[Product Homepage](https://jensen-yao.github.io/MDre/) · [Download v2.3.1](https://github.com/Jensen-Yao/MDre/releases/tag/v2.3.1) · [简体中文](readme.md)

<br />

<img src="assets/screenshot-reading.png" alt="MDre 2.3.1 Reading View with YAML card, Callouts, KaTeX, and Mermaid" width="100%" />

</div>

---

## Why MDre?

Built for **Windows, Android, HarmonyOS, and iOS**, MDre distills the daily ergonomics of modern Markdown readers and editors into a calm, instant-launch local workstation—no cloud account, no plugin overhead, and zero telemetry.

---

## What's New in 2.3.1 (2026-12-31)

A dedicated smoothness and responsiveness release profiled on 30 KB / 150 KB+ production documents across all platforms:

- **In-place tri-mode search**: Reading and HTML search update marks in place without rebuilding the page HTML; Live Edit search no longer dispatches empty transactions or hijacks scroll while typing, debounces broad keystrokes (90 ms on large files, instant on Enter / F3 / clear), and restricts CSS highlight ranges to mounted `.cm-editor` blocks. **150 KB Live Edit search long tasks dropped `6,742 ms → 56 ms` (-99.2%), Reading search `847 ms → 61 ms` (-92.8%).**
- **Faster Live Preview**: Lazy-initialized normalization refs, skipped redundant mount-time full-document serialization (`doc.eq` check on pristine files), reused active-block decorations when staying in the same block, scoped toolbar/math observers, and cached repeated static Crepe table SVG icon sanitizations (unseen strings and all HTML/configured calls still run full `DOMPurify.sanitize`). **150 KB Live Edit typing dropped `1,314 ms → 218 ms` (-83.4%), Source → Live Edit `5,631 ms → 1,886 ms` (-66.5%).**
- **Zero-rerender scroll & drawer resize**: Reading progress updates via ref, Scroll Spy caches heading nodes and uses binary search, sidebar/Copilot resize writes CSS variables on `rAF` (**drag resize `3,342 ms+ → ~849 ms`**), offscreen blocks use `@media screen` `content-visibility: auto` (all visible for print/export), `MarkdownIt` is reused as a singleton, and shell file/tree reads run off the main thread.

<details>
<summary><b>Earlier in 2.3.0 (multi-tabs, follow current folder, no desktop activation code)</b></summary>

- **A tab for each document**: Opens, recent files, drops, and workspace items each open in a new tab with per-tab scroll position, view mode, search state, and unsaved changes.
- **Closing and switching**: ×, `Ctrl+W`, middle-click, right-click menu (close / others / right / all), one-click close-all, `Ctrl+Tab` / `Ctrl+Shift+Tab`, and `Ctrl+1`–`Ctrl+9` in reading mode.
- **Several files at once**: Multi-select open dialog and multi-file drag-and-drop on desktop.
- **Sidebar folder following**: Optional read-only directory tree following the active tab (Settings → General, off by default).
- **No activation code on desktop**: Windows models and KB require no device code or offline license; Android Pro stays unchanged.

</details>

<img src="assets/screenshot-tabs.png" alt="MDre 2.3.1 with three tabs: a tab for each document, and the sidebar showing the folder of the file in front" width="100%" />

---

## Highlights (figures measured on 2.3.1)

### 1. Rust + Tauri v2 Native Desktop Architecture

The Windows desktop app has been rewritten from the ground up with **Rust + Tauri v2**, paired with bundle deduplication, streaming workspace search, and active memory management (figures measured on 2.3.1):

| Benchmark | 2.0.4 Legacy | **2.3.1 Rust / Tauri v2** | Delta |
| --- | ---: | ---: | ---: |
| Windows Installer (NSIS) | 91.79 MB | **4.94 MB** | **-94.6%** |
| Windows Single-File Portable | — | **7.64 MB** | Zero-install portable binary |
| Windows Launch RAM (Working Set / Private, main process ten seconds after launch) | ~165 MB | **31.3 MB / 6.4 MB** | **-81%+** |
| Startup Core JS Bundle | 1,972 kB | **1,351 kB** | **-31.5%** |
| HarmonyOS API 26 Signed `.app` | 5.97 MB | **5.05 MB** | **-15.4%** |
| Android Standard / Pro APK | 6.44 MB | **6.55 MB / 6.56 MB** | About the same (protocol layer & perf fixes) |

### 2. Seamless Tri-Mode Editing & Unified Search

- **Edit right where you read**: Double-click any paragraph in Reading Mode (or tap the floating *Edit Here* button) to enter Live Preview at your exact scroll position and caret—never jumping back to the top.
- **Source Split Live Preview (`Ctrl+Shift+V`)**: Side-by-side raw Markdown and live rendered preview on wide screens with proportional scroll sync and a swap-sides button, plus smart bracket pairing, paste-URL-to-link, and automatic list continuation.
- **Unified Tri-Mode Search**: One consistent search engine across Reading, Live Edit, and Source (case sensitivity, whole-word, regex, cross-formatting phrases, and code-block highlights). Switch modes or press `Ctrl+S` mid-search without losing your active match; replace works the same in every view, capture groups included.

<img src="assets/screenshot-split.png" alt="MDre 2.3.1 Source Split Live Preview" width="100%" />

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

<img src="assets/screenshot-kb-rag.png" alt="MDre 2.3.1 Local Knowledge Base and RAG Q&A" width="100%" />

---

## Downloads (v2.3.1)

Get the latest signed packages from [GitHub Releases v2.3.1](https://github.com/Jensen-Yao/MDre/releases/tag/v2.3.1):

| Platform | Asset | Size | Notes |
| --- | --- | ---: | --- |
| **Windows Setup** | `MDre-Windows-2.3.1-Setup.exe` | **4.94 MB** | Rust + Tauri v2 NSIS installer with file associations, KB & AI |
| **Windows Portable** | `MDre-Windows-2.3.1-Portable.exe` | **7.64 MB** | Single-file portable binary, ready on double-click |
| **Android Standard** | `MDre-Android-2.3.1-standard.apk` | **6.55 MB** | Clean local reader/editor, no startup privacy gate or device ID |
| **Android Pro** | `MDre-Android-2.3.1-pro.apk` | **6.56 MB** | Includes 18-vendor AI, local Knowledge Base & offline license |
| **HarmonyOS** | `MDre-HarmonyOS-2.3.1.zip` | **5.03 MB** | Contains signed API 26 `.app` (5.05 MB) for phones, tablets, and 2-in-1 devices |
| **iOS (Expo)** | Synced to `2.3.1` | — | Embedded bundle synced to `2.3.1 / buildNumber 214`, ready for EAS Build |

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

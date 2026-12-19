<div align="center">

<img src="assets/mdre-icon.png" alt="MDre Logo" width="88" height="88" />

# MDre 2.1

**A lightweight, direct, local-first Markdown reader, tri-mode editor, and knowledge workbench.**

Rewritten on Windows with **Rust + Tauri v2**: **4.69 MB** installer (**-94.9%** vs legacy build), **30.4 MB** working set ten seconds after launch, and **6.3 MB** private memory.

[![Release](https://img.shields.io/badge/Release-v2.1.1-1F6F5F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.1.1)
[![Windows Rust](https://img.shields.io/badge/Windows-Rust%20%2F%20Tauri%204.69%20MB-1F6F5F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.1.1)
[![Android](https://img.shields.io/badge/Android-6.23%20MB-2E7D6F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.1.1)
[![HarmonyOS](https://img.shields.io/badge/HarmonyOS%20API%2026-4.78%20MB-2E7D6F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.1.1)
[![Local-First](https://img.shields.io/badge/Privacy-100%25%20Local--First-334155?style=flat-square)](#privacy--local-first)

[Product Homepage](https://jensen-yao.github.io/MDre/) · [Download v2.1.1](https://github.com/Jensen-Yao/MDre/releases/tag/v2.1.1) · [简体中文](readme.md)

<br />

<img src="assets/screenshot-reading.png" alt="MDre 2.1.1 Reading View with YAML card, Callouts, KaTeX, and Mermaid" width="100%" />

</div>

---

## Why MDre?

Built for **Windows, Android, HarmonyOS, and iOS**, MDre distills the daily ergonomics of modern Markdown readers and editors into a calm, instant-launch local workstation—no cloud account, no plugin overhead, and zero telemetry.

---

## What's New in 2.1.1 (2026-12-20)

A patch release about writing comfort, on every platform:

- **One type system for the three document modes.** Reading, live editing and source mode share the same font, size, line height, column width and padding, so the text no longer jumps when you switch modes. A fresh profile no longer starts at an 8px body size.
- **Switching modes keeps your place.** Scroll far down a long document and switch between reading, editing and source: the position holds. It is kept while the view finishes laying out (code blocks, formulas and diagrams get their real size a moment later) and let go as soon as you scroll or type. Split view gets a 左右互换 button, so the preview can sit on the left of the source.
- **Typewriter mode holds the line.** The line being written rests at about 42% of the window and stays there while you type, move and page, marked across the whole surface. It works in live editing and in source mode (`F9`).
- **Search and replace completed.** The same in all three views: `Ctrl+F` looks for what is selected in the document, `Shift+Enter` and `F3` step back and forth, the replace controls have a row of their own (`Enter` replaces one, `Ctrl+Enter` all), and a search can be a regular expression with capture groups in the replacement (`$1`, `$<name>`). Before, `Shift+Enter` went forward and the first `Enter` after typing did nothing.
- **More fonts, honestly marked.** 20 Chinese, 20 English and 16 code faces, plus 自定义字体… for any family the device has. A choice the device lacks is marked （未安装） instead of silently doing nothing.
- **Model catalogue rebuilt from the vendors' documentation, deep thinking on by default.** Retired IDs (`deepseek-chat`, `gpt-4o`, `o3-mini`, …) are gone and every vendor points at its current models. Deep thinking is on by default with a switch, chat requests wait up to five minutes, and saved profiles are moved off retired IDs and moved API hosts when they are loaded.
- **A reasoning level per model.** The model form has a 推理等级 control: a list for the 49 models whose levels are documented, and a field to type a level (and its parameter name) for every other vendor.
- **Local agents**: a prompt can be handed to a locally installed Claude Code, Codex CLI, OpenCode, Antigravity, or GitHub Copilot CLI.

<img src="assets/screenshot-typewriter.png" alt="MDre 2.1.1 Typewriter mode: the line being written rests at a fixed height and is marked across the surface" width="100%" />

---

## Highlights of 2.1 (since 2.1.0)

### 1. Rust + Tauri v2 Native Desktop Architecture

The Windows desktop app has been rewritten from the ground up with **Rust + Tauri v2**, paired with bundle deduplication, streaming workspace search, and active memory management (figures measured on 2.1.1):

| Benchmark | 2.0.4 Legacy | **2.1.1 Rust / Tauri v2** | Delta |
| --- | ---: | ---: | ---: |
| Windows Installer (NSIS) | 91.79 MB | **4.69 MB** | **-94.9%** |
| Windows Single-File Portable | — | **7.27 MB** | Zero-install portable binary |
| Windows Launch RAM (Working Set / Private, main process ten seconds after launch) | ~165 MB | **30.4 MB / 6.3 MB** | **-81%+** |
| Startup Core JS Bundle | 1,972 kB | **1,276 kB** | **-35.3%** |
| HarmonyOS API 26 Signed `.app` | 5.97 MB | **4.79 MB** | **-19.8%** |
| Android Standard / Pro APK | 6.44 MB | **6.23 MB / 6.23 MB** | Slimmer & faster |

### 2. Seamless Tri-Mode Editing & Unified Search

- **Edit right where you read**: Double-click any paragraph in Reading Mode (or tap the floating *Edit Here* button) to enter Live Preview at your exact scroll position and caret—never jumping back to the top.
- **Source Split Live Preview (`Ctrl+Shift+V`)**: Side-by-side raw Markdown and live rendered preview on wide screens with proportional scroll sync and a swap-sides button, plus smart bracket pairing, paste-URL-to-link, and automatic list continuation.
- **Unified Tri-Mode Search**: One consistent search engine across Reading, Live Edit, and Source (case sensitivity, whole-word, regex, cross-formatting phrases, and code-block highlights). Switch modes or press `Ctrl+S` mid-search without losing your active match; replace works the same in every view, capture groups included.

<img src="assets/screenshot-split.png" alt="MDre 2.1.1 Source Split Live Preview" width="100%" />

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

<img src="assets/screenshot-kb-rag.png" alt="MDre 2.1.1 Local Knowledge Base and RAG Q&A" width="100%" />

---

## Downloads (v2.1.1)

Get the latest signed packages from [GitHub Releases v2.1.1](https://github.com/Jensen-Yao/MDre/releases/tag/v2.1.1):

| Platform | Asset | Size | Notes |
| --- | --- | ---: | --- |
| **Windows Setup** | `MDre-Windows-2.1.1-Setup.exe` | **4.69 MB** | Rust + Tauri v2 NSIS installer with file associations, KB & AI |
| **Windows Portable** | `MDre-Windows-2.1.1-Portable.exe` | **7.27 MB** | Single-file portable binary, ready on double-click |
| **Android Standard** | `MDre-Android-2.1.1-standard.apk` | **6.23 MB** | Clean local reader/editor, no startup privacy gate or device ID |
| **Android Pro** | `MDre-Android-2.1.1-pro.apk` | **6.23 MB** | Includes 18-vendor AI, local Knowledge Base & offline license |
| **HarmonyOS** | `MDre-HarmonyOS-2.1.1.zip` | **4.78 MB** | Contains signed API 26 `.app` for phones, tablets, and 2-in-1 devices |
| **iOS (Expo)** | Synced to `2.1.1` | — | Ready for EAS Build / TestFlight distribution |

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

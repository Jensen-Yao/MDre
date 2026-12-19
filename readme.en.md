<div align="center">

<img src="assets/mdre-icon.png" alt="MDre Logo" width="88" height="88" />

# MDre 2.1

**A lightweight, direct, local-first Markdown reader, tri-mode editor, and knowledge workbench.**

Rewritten on Windows with **Rust + Tauri v2**: **4.66 MB** installer (**-94.9%** vs legacy build), **28.7 MB** launch working set, and **6.1 MB** private memory.

[![Release](https://img.shields.io/badge/Release-v2.1.0-1F6F5F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.1.0)
[![Windows Rust](https://img.shields.io/badge/Windows-Rust%20%2F%20Tauri%204.66%20MB-1F6F5F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.1.0)
[![Android](https://img.shields.io/badge/Android-6.20%20MB-2E7D6F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.1.0)
[![HarmonyOS](https://img.shields.io/badge/HarmonyOS%20API%2026-4.76%20MB-2E7D6F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.1.0)
[![Local-First](https://img.shields.io/badge/Privacy-100%25%20Local--First-334155?style=flat-square)](#privacy--local-first)

[Product Homepage](https://jensen-yao.github.io/MDre/) · [Download v2.1.0](https://github.com/Jensen-Yao/MDre/releases/tag/v2.1.0) · [简体中文](readme.md)

<br />

<img src="assets/screenshot-reading.png" alt="MDre 2.1.0 Reading View with YAML card, Callouts, KaTeX, and Mermaid" width="100%" />

</div>

---

## Why MDre?

Built for **Windows, Android, HarmonyOS, and iOS**, MDre distills the daily ergonomics of modern Markdown readers and editors into a calm, instant-launch local workstation—no cloud account, no plugin overhead, and zero telemetry.

---

## What's New in 2.1.0

### 1. Rust + Tauri v2 Native Desktop Architecture

The Windows desktop app has been rewritten from the ground up with **Rust + Tauri v2**, paired with bundle deduplication, streaming workspace search, and active memory management:

| Benchmark | 2.0.4 Legacy | **2.1.0 Rust / Tauri v2** | Delta |
| --- | ---: | ---: | ---: |
| Windows Installer (NSIS) | 91.79 MB | **4.66 MB** | **-94.9%** |
| Windows Single-File Portable | — | **7.23 MB** | Zero-install portable binary |
| Windows Launch RAM (Working Set / Private) | ~165 MB | **28.7 MB / 6.1 MB** | **-82%+** |
| Startup Core JS Bundle | 1,972 kB | **1,216 kB** | **-38.3%** |
| HarmonyOS API 26 Signed `.app` | 5.97 MB | **4.76 MB** | **-20.3%** |
| Android Standard / Pro APK | 6.44 MB | **6.20 MB / 6.21 MB** | Slimmer & faster |

### 2. Seamless Tri-Mode Editing & Unified Search

- **Edit right where you read**: Double-click any paragraph in Reading Mode (or tap the floating *Edit Here* button) to enter Live Preview at your exact scroll position and caret—never jumping back to the top.
- **Source Split Live Preview (`Ctrl+Shift+V`)**: Side-by-side raw Markdown and live rendered preview on wide screens with proportional scroll sync, smart bracket pairing, paste-URL-to-link, and automatic list continuation.
- **Unified Tri-Mode Search**: One consistent search engine across Reading, Live Edit, and Source (case sensitivity, whole-word, regex, cross-formatting phrases, and code-block highlights). Switch modes or press `Ctrl+S` mid-search without losing your active match.

<img src="assets/screenshot-split.png" alt="MDre 2.1.0 Source Split Live Preview" width="100%" />

### 3. Thoughtful Everyday Writing & Reading Polish

- **Command Palette (`Ctrl+Shift+P`)**: Jump across commands, document headings, and workspace files from one keyboard overlay.
- **YAML Front-Matter Cards & Callouts**: Clean structured cards for front-matter metadata and styled `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, and `[!CAUTION]` callouts.
- **Reading & Review Essentials**: Reading progress bar, back-to-top button, detailed word-count & reading-time popover, clickable task checkboxes in Reading Mode, click-to-zoom lightbox for images & Mermaid diagrams, Focus Mode (`F8`), and Typewriter Mode (`F9`).
- **Copy Rich Text & Multi-Format Export**: Copy inline-styled HTML straight into Word, Notion, WeChat, or email; export to PDF, Word (`.docx`), standalone HTML, OPML, and more (with automatic local Pandoc integration on Windows).
- **Performance & Memory Panel**: Inspect live document size, undo history, lazy-loaded KB heap, and local storage in Settings, and trim caches in one click without losing disk data.

### 4. Local Knowledge Base & 18 Built-in AI Providers (Desktop & Pro)

- **100% Local Knowledge Base (Lazy IndexedDB)**: Index entire workspace folders, single notes, or batch-imported files. Supports instant offline bilingual **BM25** search and optional **BM25 + Semantic Vector Hybrid RRF** with 4-decimal quantized embeddings.
- **Grounded RAG Q&A & Map of Content (MOC)**: Answers include clickable `[1]`, `[2]` source citations jumping straight to the matching note and line. Generate structured MOC summaries and export/import full JSON backups.
- **18 Built-in AI Vendors + Multi-Profile Management**: Preconfigured for DeepSeek, Qwen, Kimi, Zhipu GLM, Doubao, MiniMax, SiliconFlow, Baichuan, OpenAI, Anthropic Claude (native Messages API), Google Gemini, xAI Grok, Groq, Mistral, OpenRouter, Ollama, LM Studio, and custom OpenAI-compatible endpoints.

<img src="assets/screenshot-kb-rag.png" alt="MDre 2.1.0 Local Knowledge Base and RAG Q&A" width="100%" />

---

## Downloads (v2.1.0)

Get the latest signed packages from [GitHub Releases v2.1.0](https://github.com/Jensen-Yao/MDre/releases/tag/v2.1.0):

| Platform | Asset | Size | Notes |
| --- | --- | ---: | --- |
| **Windows Setup** | `MDre-Windows-2.1.0-Setup.exe` | **4.66 MB** | Rust + Tauri v2 NSIS installer with file associations, KB & AI |
| **Windows Portable** | `MDre-Windows-2.1.0-Portable.exe` | **7.23 MB** | Single-file portable binary, ready on double-click |
| **Android Standard** | `MDre-Android-2.1.0-standard.apk` | **6.20 MB** | Clean local reader/editor, no startup privacy gate or device ID |
| **Android Pro** | `MDre-Android-2.1.0-pro.apk` | **6.21 MB** | Includes 18-vendor AI, local Knowledge Base & offline license |
| **HarmonyOS** | `MDre-HarmonyOS-2.1.0.zip` | **4.76 MB** | Contains signed API 26 `.app` for phones, tablets, and 2-in-1 devices |
| **iOS (Expo)** | Synced to `2.1.0` | — | Ready for EAS Build / TestFlight distribution |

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

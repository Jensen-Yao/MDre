<div align="center">

<img src="assets/mdre-icon.png" alt="MDre Logo" width="88" height="88" />

# MDre 2.2

**A lightweight, direct, local-first Markdown reader, tri-mode editor, and knowledge workbench.**

Rewritten on Windows with **Rust + Tauri v2**: **4.93 MB** installer (**-94.6%** vs legacy build), **31.0 MB** working set ten seconds after launch, and **6.3 MB** private memory.

[![Release](https://img.shields.io/badge/Release-v2.2.0-1F6F5F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.2.0)
[![Windows Rust](https://img.shields.io/badge/Windows-Rust%20%2F%20Tauri%204.93%20MB-1F6F5F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.2.0)
[![Android](https://img.shields.io/badge/Android-6.55%20MB-2E7D6F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.2.0)
[![HarmonyOS](https://img.shields.io/badge/HarmonyOS%20API%2026-5.03%20MB-2E7D6F?style=flat-square)](https://github.com/Jensen-Yao/MDre/releases/tag/v2.2.0)
[![Local-First](https://img.shields.io/badge/Privacy-100%25%20Local--First-334155?style=flat-square)](#privacy--local-first)

[Product Homepage](https://jensen-yao.github.io/MDre/) · [Download v2.2.0](https://github.com/Jensen-Yao/MDre/releases/tag/v2.2.0) · [简体中文](readme.md)

<br />

<img src="assets/screenshot-reading.png" alt="MDre 2.2.0 Reading View with YAML card, Callouts, KaTeX, and Mermaid" width="100%" />

</div>

---

## Why MDre?

Built for **Windows, Android, HarmonyOS, and iOS**, MDre distills the daily ergonomics of modern Markdown readers and editors into a calm, instant-launch local workstation—no cloud account, no plugin overhead, and zero telemetry.

---

## What's New in 2.2.0 (2026-12-21)

A feature release, on every platform: model services speak six protocols instead of two formats, and the interface follows one scale.

- **Six protocols**: OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, Google Gemini, Azure OpenAI, and native Ollama. Choose the protocol next to the vendor (or follow the vendor), or pick a protocol and type an endpoint to reach any compatible gateway. Requests are built in one place, on every platform at once; the thinking switch and the reasoning level are written the way each service reads them.
- **Fetch the model list, more ways to authenticate**: every connection can fetch the service's model list (Azure excepted, where deployments are typed), merged with the built-in catalogue, with retiring models dated. A key can travel as a Bearer token, a custom header, a query parameter, or not at all. Profiles saved by 2.1.1 and earlier are mapped to the new protocol when they are loaded.
- **Connections as cards**: saved model profiles were a drop-down and are now cards, each with its vendor, model and last test; click a card to switch, 添加连接 to start another.
- **Conversations that continue, thinking you can read**: the Copilot brings the last few turns along, so the second question follows from the first; the thinking a service returns sits folded above the reply; 401 / 403 / 404 / 429 / 5xx, a timeout, a missing network and a missing setting each get a sentence.
- **Settings in pages**: categories on the left, content on the right, seven pages (general, appearance, fonts and typography, AI and models, translation, performance, about and privacy); the fonts page has a live preview.
- **Interface and themes**: spacing, radii, shadows and type sizes come from one set of values; the toolbar has three parts with the mode switch in the middle; the ten presets were measured for contrast pair by pair (body text at 4.5:1 or more), panels and pop-ups take their colours from the theme, and a theme can follow the system's light and dark; results float a short notice when the status bar is out of sight; every control shows the same keyboard focus ring; an empty document, a Copilot without a model and an empty knowledge-base search each say what to do next.
- **Fixed**: a document was marked unsaved after one look at the editing view (untouched text now stays as written, and an edit no longer rewrites lists, rules or emphasis, nor pads tables); tables in the editing view had no borders and filled the column; Esc in the search box left its marks; the outline marked the wrong heading after a jump to the end of a document; phone-toolbar buttons were pushed off screen; the notice covered the floating buttons; a dropped file did nothing; PNG export was always on white; Anthropic with deep thinking returned 400.

<img src="assets/screenshot-connections.png" alt="MDre 2.2.0 Models page: saved connections stand as cards, the protocol is chosen next to the vendor" width="100%" />

---

## Highlights since 2.1 (figures measured on 2.2.0)

### 1. Rust + Tauri v2 Native Desktop Architecture

The Windows desktop app has been rewritten from the ground up with **Rust + Tauri v2**, paired with bundle deduplication, streaming workspace search, and active memory management (figures measured on 2.2.0):

| Benchmark | 2.0.4 Legacy | **2.2.0 Rust / Tauri v2** | Delta |
| --- | ---: | ---: | ---: |
| Windows Installer (NSIS) | 91.79 MB | **4.93 MB** | **-94.6%** |
| Windows Single-File Portable | — | **7.62 MB** | Zero-install portable binary |
| Windows Launch RAM (Working Set / Private, main process ten seconds after launch) | ~165 MB | **31.0 MB / 6.3 MB** | **-81%+** |
| Startup Core JS Bundle | 1,972 kB | **1,334 kB** | **-32.4%** |
| HarmonyOS API 26 Signed `.app` | 5.97 MB | **5.04 MB** | **-15.6%** |
| Android Standard / Pro APK | 6.44 MB | **6.55 MB / 6.55 MB** | About the same (adds the protocol layer and the new interface) |

### 2. Seamless Tri-Mode Editing & Unified Search

- **Edit right where you read**: Double-click any paragraph in Reading Mode (or tap the floating *Edit Here* button) to enter Live Preview at your exact scroll position and caret—never jumping back to the top.
- **Source Split Live Preview (`Ctrl+Shift+V`)**: Side-by-side raw Markdown and live rendered preview on wide screens with proportional scroll sync and a swap-sides button, plus smart bracket pairing, paste-URL-to-link, and automatic list continuation.
- **Unified Tri-Mode Search**: One consistent search engine across Reading, Live Edit, and Source (case sensitivity, whole-word, regex, cross-formatting phrases, and code-block highlights). Switch modes or press `Ctrl+S` mid-search without losing your active match; replace works the same in every view, capture groups included.

<img src="assets/screenshot-split.png" alt="MDre 2.2.0 Source Split Live Preview" width="100%" />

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

<img src="assets/screenshot-kb-rag.png" alt="MDre 2.2.0 Local Knowledge Base and RAG Q&A" width="100%" />

---

## Downloads (v2.2.0)

Get the latest signed packages from [GitHub Releases v2.2.0](https://github.com/Jensen-Yao/MDre/releases/tag/v2.2.0):

| Platform | Asset | Size | Notes |
| --- | --- | ---: | --- |
| **Windows Setup** | `MDre-Windows-2.2.0-Setup.exe` | **4.93 MB** | Rust + Tauri v2 NSIS installer with file associations, KB & AI |
| **Windows Portable** | `MDre-Windows-2.2.0-Portable.exe` | **7.62 MB** | Single-file portable binary, ready on double-click |
| **Android Standard** | `MDre-Android-2.2.0-standard.apk` | **6.55 MB** | Clean local reader/editor, no startup privacy gate or device ID |
| **Android Pro** | `MDre-Android-2.2.0-pro.apk` | **6.55 MB** | Includes 18-vendor AI, local Knowledge Base & offline license |
| **HarmonyOS** | `MDre-HarmonyOS-2.2.0.zip` | **5.03 MB** | Contains signed API 26 `.app` for phones, tablets, and 2-in-1 devices |
| **iOS (Expo)** | Synced to `2.2.0` | — | Ready for EAS Build / TestFlight distribution |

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

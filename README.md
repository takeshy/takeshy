<h1 align="center">Hi, I'm takeshy 👋</h1>

<p align="center"><b>English</b> · <a href="https://github.com/takeshy/takeshy/blob/main/README_ja.md">日本語</a></p>

<p align="center">
  Software engineer in Yokohama, Japan — building <b>local-first AI tooling</b><br>
  for Obsidian, the terminal, and the desktop.<br>
  My Obsidian plugins have been downloaded <b>97,000+</b> times.
</p>

<p align="center">
  <a href="https://zenn.dev/takeshy"><img alt="Zenn" src="https://img.shields.io/badge/Zenn-3EA8FF?style=for-the-badge&logo=zenn&logoColor=white"></a>
  <a href="https://note.com/takeshy"><img alt="note" src="https://img.shields.io/badge/note-41C9B4?style=for-the-badge&logoColor=white"></a>
  <a href="https://x.com/takeshy"><img alt="X" src="https://img.shields.io/badge/@takeshy-000000?style=for-the-badge&logo=x&logoColor=white"></a>
</p>

---

### 🧭 What I'm into

- 🧠 **AI that stays on your machine** — LLM chat, RAG, and workflow automation that run against your own vault, your own files, your own keys.
- 🔌 **Obsidian plugins** — a family of "Hub" plugins bringing chat, MCP servers, semantic search, dashboards, and WYSIWYG editing into the vault.
- 🛠️ **Small, dependency-free Go tools** — MCP servers, log monitors, file watchers, a PDF splitter. Single binary, no runtime.
- ⌨️ **Japanese input & editor tooling** — lightweight SKK for the browser, desktop, Omarchy, and Neovim, because the keyboard is where the work happens.

---

### 🔌 Obsidian plugins

Choose an AI engine for your vault. Each one also works with Discussion Hub and Dashboard Hub. Together, my Obsidian plugins have been downloaded more than 97,000 times.

<table>
<tr>
<td width="33%" valign="top">

#### ✨ [Gemini Helper](https://github.com/takeshy/obsidian-gemini-helper)

![](https://img.shields.io/github/stars/takeshy/obsidian-gemini-helper?style=flat-square&label=%E2%98%85&color=E3B341) ![](https://img.shields.io/badge/downloads-32k%2B-7C3AED?style=flat-square)

Google Gemini, desktop **and** mobile. AI chat, workflow automation, RAG, and an LLM Wiki (OKF).

</td>
<td width="33%" valign="top">

#### 🔀 [LLM Hub](https://github.com/takeshy/obsidian-llm-hub)

![](https://img.shields.io/github/stars/takeshy/obsidian-llm-hub?style=flat-square&label=%E2%98%85&color=E3B341) ![](https://img.shields.io/badge/downloads-13k%2B-7C3AED?style=flat-square)

Bring your own backend: Gemini, OpenAI, OpenRouter, Grok, Ollama, or a CLI — all behind one UI.

</td>
<td width="33%" valign="top">

#### 🔒 [Local LLM Hub](https://github.com/takeshy/obsidian-local-llm-hub)

![](https://img.shields.io/github/stars/takeshy/obsidian-local-llm-hub?style=flat-square&label=%E2%98%85&color=E3B341) ![](https://img.shields.io/badge/downloads-35k%2B-7C3AED?style=flat-square)

Fully private, no cloud required. Vault tools, MCP servers, RAG, encryption, and edit history.

</td>
</tr>
</table>

🗣️ **[Discussion Hub](https://github.com/takeshy/obsidian-discussion-hub)** — AI plugins register their models at runtime, so models from *different providers* can argue in the same structured discussion. Assign roles, run turns, let them conclude, then have a separate set of voters pick a winner.

🔗 **[LLM Connect Hub](https://github.com/takeshy/obsidian-llm-connect-hub)** — Connect Discord and Kakeratta to LLM Hub in Obsidian on desktop. Choose a model, search index and skills for each Discord channel, or let Kakeratta personas answer questions using notes from vault folders you select.

✍️ **[Wysimark Editor](https://github.com/takeshy/obsidian-wysimark)** — Edit notes visually while keeping them in plain Markdown. Build tables, insert images from your vault and preview callouts and Mermaid diagrams as you write.

📱 **[Obsidian Mobile Test](https://github.com/takeshy/obsidian-mobile-test)** — Test a plugin on your phone while you develop it. A script builds the plugin and pushes it to a separate repository, where GitHub Actions publishes a release you can install through BRAT under a separate plugin ID.

#### 📓 More plugins

<table>
<tr>
<td width="50%" valign="top">

#### 📊 [Dashboard Hub](https://github.com/takeshy/obsidian-dashboard-hub)

![Dashboard Hub with a Kanban board, calendar and activity Timeline](https://raw.githubusercontent.com/takeshy/obsidian-dashboard-hub/main/docs/images/dashboard-overview.png)

Arrange Kanban boards, calendars and reading memos on **one dashboard**. Move a task to *Done* or save a quote from a PDF and Dashboard Hub can log it in your daily Markdown Timeline.

Connect an AI plugin to ask questions about a passage or use `@ai` in a Timeline thread.

</td>
<td width="50%" valign="top">

#### 🔄 [kiokuflow – Drive Sync for Obsidian](https://github.com/takeshy/obsidian-kiokuflow)

![Drive Sync preview with options to open each note or compare changes before pulling](https://raw.githubusercontent.com/takeshy/obsidian-kiokuflow/main/docs/images/gemihub_connection/pull_to_local.png)

Sync notes, PDFs and images **both ways** between your Obsidian vault and your kiokuflow workspace on Google Drive.

Preview changes before you push or pull. If you edited a note in both places, compare the versions line by line and choose which one to keep.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🧾 [Accounting](https://github.com/takeshy/obsidian-accounting)

![Accounting showing recent transactions and monthly trends in income, expenses and net worth](https://raw.githubusercontent.com/takeshy/obsidian-accounting/main/docs/accounting.png)

Keep **double-entry books** in plain-text Beancount files in your vault, on desktop **and** mobile. Record a transaction and see how it changes your income, expenses and net worth.

Import bank statements from CSV. Connect [LLM Hub](https://github.com/takeshy/obsidian-llm-hub) on desktop or [Gemini Helper](https://github.com/takeshy/obsidian-gemini-helper) on desktop and mobile, and a model drafts entries from text or receipts for your review. With Gemini Helper, AI entry works on your phone too.

</td>
<td width="50%" valign="top">

#### 🎼 [Audio Score](https://github.com/takeshy/obsidian-audio-score)

![Audio Score showing sheet music with playback and export controls](https://raw.githubusercontent.com/takeshy/obsidian-audio-score/main/docs/images/obsidian-score.png)

Turn a recording into **playable sheet music** on desktop. Basic Pitch transcribes the audio offline, so it stays on your device.

On desktop or mobile, open a saved score or MIDI file, play from any measure and export a printable PDF.

</td>
</tr>
</table>

---

### 🧩 Spotlight: kakeratta

<p align="center">
  <a href="https://github.com/takeshy/kakeratta"><img src="https://raw.githubusercontent.com/takeshy/kakeratta/main/frontend/public/logo.svg" alt="kakeratta" width="304" height="80"></a>
</p>

<p align="center">
  <b>You cannot search for what you forgot exists.</b><br>
  A personal AI timeline that brings it back to you.
</p>

<table>
<tr>
<td width="60%" valign="top">

**Ka-ke-ratta** — the name for tossing in a *kakera*, a fragment.
Toss in fragments of your day as text, photos, URLs or speech. **Personas**, one for each person or interest you care about, remember what matters to them and speak up when it matters.

- 🧠 **A separate memory for each persona** — no interest gets diluted by the others; people are reached by name and keyword matching, not an LLM's guess.
- 🤫 **Silence is the default** — a persona replies only when it has something worth saying. A quiet timeline means the app is working.
- 🔍 **Memory you can trace and review** — facts link back to your posts; records come back asking *keep, postpone or forget?*
- 🌱 **Personas that grow with you** — when a new topic builds up, a persona suggests spinning it off into its own.
- 🔌 **Plays well with others** — Alexa voice posts, Google Calendar / Gmail via a self-hosted bridge, external agents and tools over MCP, Bluesky sharing, push reminders, offline posting.

Built with Go and React on Google Cloud (Firestore, Pub/Sub, Cloud Tasks).

<p>
  <a href="https://kakeratta.net/lp/?lang=en"><img alt="Try it" src="https://img.shields.io/badge/▶_Try_it-kakeratta.net-FF7A59?style=for-the-badge"></a>
  <a href="https://youtu.be/7BB3MnY8uBI"><img alt="Demo" src="https://img.shields.io/badge/Demo-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white"></a>
  <a href="https://devpost.com/software/kakeratta"><img alt="Devpost" src="https://img.shields.io/badge/Devpost-003E54?style=for-the-badge&logo=devpost&logoColor=white"></a>
</p>

→ [Repository](https://github.com/takeshy/kakeratta) · [Manual](https://kakeratta.net/manual/?lang=en) · [Design notes](https://github.com/takeshy/kakeratta/blob/main/docs/design/technical.md) · [Lessons from what the AI got wrong](https://github.com/takeshy/kakeratta/blob/main/docs/design/ai-lessons.md)

</td>
<td width="40%" valign="top" align="center">

<a href="https://youtu.be/7BB3MnY8uBI"><img src="https://raw.githubusercontent.com/takeshy/kakeratta/main/docs/captures/en/timeline.png" alt="Fragments and persona replies on the kakeratta timeline" width="300"></a>

</td>
</tr>
</table>

---

### 🏪 Spotlight: gemihub

<p align="center">
  <a href="https://github.com/takeshy/gemihub"><img src="https://raw.githubusercontent.com/takeshy/gemihub/main/public/assets/gemihub-mark.svg" alt="gemihub" width="80" height="80"></a>
</p>

<p align="center">
  <b>Ask AI to build and run your shop's system the same way you would ask a person.</b><br>
  Your storefront, bookings, payments, and customer records in one place.
</p>

<table>
<tr>
<td width="60%" valign="top">

**gemihub** helps independent shops and salons build a booking and shop management system through conversation. Describe your shop by text or voice, circle part of a screen to say *change this*, then preview and approve before publishing.

- 🖍️ **Point, ask, and preview** — AI drafts pages, images, and settings; desktop and mobile screenshots are reviewed before a design proposal reaches you.
- 📅 **Bookings that fit your shop** — availability accounts for staff, service durations, add-ons, and Google Calendar busy times, with PayPal prepayment and automatic policy-based refunds.
- ♻️ **Cancel, and recover more** — eligible cancelled appointments go back on sale at a discount. If someone books and pays, the original customer's refund increases.
- ☎️ **An AI receptionist while you work** — Twilio and Gemini Live answer questions, take cash bookings, and record inquiries. Customer records bring visits, messages, notes, and photos together.
- 📂 **Keep your shop's data portable** — export business records as JSON or CSV; images, specs, and change history stay in your Google Drive. Japanese and English interfaces are included.

Built with TypeScript, Node.js, and React on Google Cloud (Vertex AI, Firestore, Cloud Storage).

<p>
  <a href="https://gemihub.net/?lang=en"><img alt="Website" src="https://img.shields.io/badge/Website-gemihub.net-244D40?style=for-the-badge"></a>
  <a href="https://github.com/takeshy/gemihub"><img alt="Source code" src="https://img.shields.io/badge/Source_code-GitHub-181717?style=for-the-badge&logo=github&logoColor=white"></a>
</p>

→ [Repository](https://github.com/takeshy/gemihub) · [Manual](https://gemihub.net/manual?lang=en) · [Project story](https://github.com/takeshy/gemihub/blob/main/docs/about_this.md) · [System reference](https://github.com/takeshy/gemihub/blob/main/docs/system/index.md)

</td>
<td width="40%" valign="top" align="center">

<a href="https://github.com/takeshy/gemihub#screenshots"><img src="https://raw.githubusercontent.com/takeshy/gemihub/main/public/manual/en/22-pen.jpg" alt="A shop owner circles a storefront heading and asks AI to make it larger" width="300"></a>

<a href="https://github.com/takeshy/gemihub#screenshots"><img src="https://raw.githubusercontent.com/takeshy/gemihub/main/public/manual/en/07-reservation.jpg" alt="Customer booking screen with services, staff preferences, and available appointment times" width="300"></a>

</td>
</tr>
</table>

---

### 🌟 What I'm building right now

#### 🌐 [kiokuflow](https://github.com/takeshy/kiokuflow) — An AI workspace for your Google Drive

Choose **Gemini, OpenAI, OpenRouter, or OpenCode Go** to chat about your files. With Gemini or OpenAI, you can also talk through a document by voice.

<a href="https://kiokuflow.net"><img src="https://raw.githubusercontent.com/takeshy/kiokuflow/main/public/images/chat_rag_en.png" alt="kiokuflow with Google Drive files on the left, a Markdown project note in the center and AI chat on the right" width="100%"></a>

Highlight a passage in a PDF, EPUB, or Markdown note. Ask a question about it or save a memo that links back to the exact passage.

Your memos, dashboards, chat history, and workflows stay in **your own Google Drive**. Edit cached notes offline and sync when you reconnect. You can also host the web app yourself.

→ **[Try kiokuflow](https://kiokuflow.net)** · [Source code](https://github.com/takeshy/kiokuflow) · [Sync with Obsidian](https://github.com/takeshy/obsidian-kiokuflow)

<table>
<tr>
<td width="50%" valign="top">

#### 🖥️ [kiokuflow-desktop](https://github.com/takeshy/kiokuflow-desktop)

![Desktop app](https://img.shields.io/badge/Desktop_app-2563EB?style=flat-square)

Read PDFs, EPUBs and Markdown side by side. Highlight a passage and write a **memo that links back to the source**, all in a folder on your computer.

Ask about the selection using a local model, a cloud API or a coding CLI. Add [Google Drive Sync](https://github.com/takeshy/kiokuflow-gdrive) to share your workspace with the web app.

</td>
<td width="50%" valign="top">

#### 🎙️ [speech-popup](https://github.com/takeshy/speech-popup)

![Voice anywhere](https://img.shields.io/badge/🎤_voice_anywhere-2E8B57?style=flat-square)

A resident **voice dictation popup** for Windows, Linux, and macOS. Press a hotkey, speak, edit the transcript, then press Enter to paste it into the app you were using.

Use browser speech recognition or bring your own OpenAI-compatible, whisper.cpp, Microsoft MAI Transcribe, Gemini, or Vertex AI service. The popup supports English and Japanese, voice commands, retryable recordings, and keyboard-first editing.

</td>
</tr>
</table>

---

### 🔌 MCP servers

Small, single-binary servers that give AI agents safe access to real tools and data — the same ones my own apps run on.

<table>
<tr>
<td width="50%" valign="top">

#### 🛡️ [mcp-gatekeeper](https://github.com/takeshy/mcp-gatekeeper)

A security-focused MCP gateway that lets AI assistants **run shell commands under fine-grained policy** — argument validation, env filtering, bubblewrap/WASM sandboxing. Bridge mode exposes any stdio MCP server over HTTP with auth, rate limiting and OAuth 2.0 (PKCE).

</td>
<td width="50%" valign="top">

#### 🗺️ [geo-mcp](https://github.com/takeshy/geo-mcp)

**Place search and reverse geocoding** from self-hosted OpenStreetMap and GeoNames data — no external API calls at runtime. Powers kakeratta's location features in production on a shared 4 GiB VM.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 📚 [ragujuary](https://github.com/takeshy/ragujuary)

CLI + MCP server for **RAG on Google Gemini** — managed Gemini File Search stores, or local multimodal embeddings (text, images, PDF, audio, video) with incremental indexing and Ollama / LM Studio support.

</td>
<td width="50%" valign="top">

#### 📅 [mcp-gcal](https://github.com/takeshy/mcp-gcal)

A standalone MCP server for **Google Calendar and Gmail** — stdio for a single user, or HTTP with per-user Google OAuth.

</td>
</tr>
</table>

---

### ⌨️ SKK, wherever I type

I also build a family of lightweight **SKK Japanese input tools** around the same familiar key bindings and conversion workflow — no system-wide IME required.

<table>
<tr>
<td width="33%" valign="top">

#### 🌐 [chrome-skk-lite](https://github.com/takeshy/chrome-skk-lite)

SKK directly inside Chrome input fields, plus a clipboard input window for places extensions cannot reach.

</td>
<td width="33%" valign="top">

#### 💬 [skk-popup](https://github.com/takeshy/skk-popup)

A cross-platform popup for Linux, Windows, and macOS, including Omarchy. Call it with a hotkey, compose with SKK, then paste the result into any app.

</td>
<td width="33%" valign="top">

#### 🌙 [skk-lite.nvim](https://github.com/takeshy/skk-lite.nvim)

Pure Lua SKK for Neovim insert and command-line modes, with no Node.js or Denops runtime required while typing.

</td>
</tr>
</table>

---

<details>
<summary>🧩 Beyond the pinned repos</summary>

<br>

**Obsidian / knowledge tools** — [obsidian-work-log](https://github.com/takeshy/obsidian-work-log), [obsidian-gitlog-summary](https://github.com/takeshy/obsidian-gitlog-summary), [obsidian-gdrive-vault](https://github.com/takeshy/obsidian-gdrive-vault)

**kiokuflow ecosystem** — [kiokuflow-gdrive](https://github.com/takeshy/kiokuflow-gdrive) (Desktop Drive sync), [hub-ronginus](https://github.com/takeshy/hub-ronginus) (AI debate arena), [hub-accounting](https://github.com/takeshy/hub-accounting) (Beancount-compatible bookkeeping), [hub-audio-score](https://github.com/takeshy/hub-audio-score) (audio → sheet music), [llm-hub-skills](https://github.com/takeshy/llm-hub-skills)

**Go & infra** — [logmon-go](https://github.com/takeshy/logmon-go), [minipdfsplit](https://github.com/takeshy/minipdfsplit) (stdlib-only PDF page splitter — xref streams, object streams, RC4/AES-encrypted PDFs), [go-touch](https://github.com/takeshy/go-touch), [touch_and_go](https://github.com/takeshy/touch_and_go)

**Editor & web** — [nvim-gemini-helper](https://github.com/takeshy/nvim-gemini-helper) (Gemini + RAG in Neovim), [http-file.nvim](https://github.com/takeshy/http-file.nvim), [wysimark-lite](https://github.com/takeshy/wysimark-lite), [mdwys](https://github.com/takeshy/mdwys), [socket.io-reqev](https://github.com/takeshy/socket.io-reqev), [svg_canvas_chart](https://github.com/takeshy/svg_canvas_chart)

</details>

---

### 🧰 Tech I reach for

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=flat-square&logo=ruby&logoColor=white)
![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white)
![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white)
![Neovim](https://img.shields.io/badge/Neovim-57A143?style=flat-square&logo=neovim&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

### 📊 By the numbers

<p align="center">
  <img alt="Public repos" src="https://img.shields.io/badge/public_repos-80%2B-3178C6?style=for-the-badge&logo=github&logoColor=white">
  <img alt="Followers" src="https://img.shields.io/github/followers/takeshy?style=for-the-badge&logo=github&logoColor=white&label=followers&color=181717">
  <img alt="Obsidian downloads" src="https://img.shields.io/badge/obsidian_downloads-97k%2B-7C3AED?style=for-the-badge&logo=obsidian&logoColor=white">
  <img alt="Stars" src="https://img.shields.io/badge/⭐_stars_earned-350%2B-E3B341?style=for-the-badge">
  <img alt="Since 2009" src="https://img.shields.io/badge/on_github_since-2009-57A143?style=for-the-badge">
</p>

---

<p align="center">
  ✍️ I write about AI tooling and development on <a href="https://zenn.dev/takeshy"><b>Zenn</b></a> and <a href="https://note.com/takeshy"><b>note</b></a> — issues and PRs are always welcome on any of my repos.
</p>

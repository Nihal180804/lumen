<div align="center">

<img src="build-resources/icon.png" width="96" alt="Lumen logo" />

# Lumen ✨

**A cozy, offline-first reading desk for your laptop.**
Drop in a PDF and read it in a warm lofi study space — with music, ambient
sounds, notes, a planner, a focus timer, and a **private AI that answers
questions about the book you're reading** — grounded in the source with
**hybrid retrieval** and clickable page citations. Everything runs on your machine.

<br/>

[![License: MIT](https://img.shields.io/badge/License-MIT-e08560.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Windows%20%7C%20Linux-desktop-93a67f)](../../releases)
[![Built with Electron](https://img.shields.io/badge/Electron-31-2c2f3c?logo=electron)](https://www.electronjs.org/)
[![React](https://img.shields.io/badge/React-18-3c6284?logo=react)](https://react.dev/)
[![Local AI](https://img.shields.io/badge/AI-100%25%20local-b8593a)](MODELS.md)

### [⬇️ Download the latest release](../../releases/latest) · [🛠 Install guide](INSTALL.md) · [🤖 Model setup](MODELS.md)

<img src="docs/screenshots/demo.gif" width="880" alt="Lumen — open a PDF in the cozy reader, ask the chat a question, and click the citation to jump to the source page" />

<sub><i>Open a book, ask about it, and click the citation — the reader jumps to the exact source page. All local.</i></sub>

</div>

---

## ✨ Why Lumen

A calm place to actually *read*, not another tab in your browser. It's a single
desktop app — no accounts, no cloud, no telemetry. Your PDFs, notes, and
conversations never leave your computer.

| | Feature | |
|---|---|---|
| 📖 | **Read any PDF** — smooth vertical scrolling, resizable, zoom, page memory | <img src="docs/screenshots/reader.jpg" width="240" alt="Reader"/> |
| 💬 | **Chat with your book** — **hybrid retrieval (BM25 + dense embeddings, fused with RRF)** → rerank → grounded answers with **clickable citations that jump to the source page**, fully local | <img src="docs/screenshots/chat.jpg" width="240" alt="Chat with citations"/> |
| 🎨 | **5 themes × light/dark** — Paper, Glassmorphism, Midnight, Sakura, Forest | |
| 🖼️ | **Ambient wallpapers** you can switch between (or add your own) | |
| 🎵 | **Lofi player** + generated **rain / wind / waves** ambience | |
| 📝 | **Notes** (handwritten fonts, export to PDF) · ✅ **Planner** · ⏳ **Focus timer** | |
| 🔒 | **Private by default** — offline, no accounts, nothing phones home | |

**Reader + chat side by side** — ask about the open book, get a grounded answer with a citation that jumps to the source page:

<img src="docs/screenshots/chat.jpg" width="880" alt="Lumen reader with the chat panel open, showing a grounded answer and a page citation" />

### ✨ A tour of the desk

Notes, planner, focus timer, ambient sounds, and **5 themes × swappable wallpapers** — the whole space is yours to arrange:

<img src="docs/screenshots/features.gif" width="880" alt="Feature tour — notes, planner, focus timer, ambient rain/wind/waves, switching to the Sakura theme and the Elf Kingdom wallpaper" />

---

## ⬇️ Get Lumen

### Download (easiest)

Grab an installer from the [**Releases**](../../releases/latest) page. There are
**three editions** — pick one:

| Edition | Includes | Best for |
|---|---|---|
| **Full** — `Lumen-x.y.z-full-win-x64.exe` | All 8 lofi tracks + all 7 wallpapers | Just want everything |
| **Lite** — `Lumen-x.y.z-lite-win-x64.exe` | 2 tracks + 3 wallpapers (smaller download) | Smaller / slower connections |
| **Focus** — `Lumen-Focus-x.y.z-win-x64.exe` | No music or wallpapers — clean dual-tone themes, the lightest build | Distraction-free, use-focused reading |

Full and Lite are the **same cozy app** — only the bundled media differs.
**Focus** is a separate, minimal edition: no music, no wallpapers, four clean
two-tone themes (Graphite / Cream / Slate / Black), a pared-down posh settings
panel, and a smaller install. It also lets the AI draw on **your own notes**,
not just the PDF. It installs alongside the others, so you can keep both.

Full/Lite users can add the rest of the media anytime via the downloadable packs
on the same release:

- **`Lumen-music-pack.zip`** → the other 6 tracks
- **`Lumen-wallpaper-pack.zip`** → the other 4 wallpapers

Each zip has a short `HOW-TO-ADD.txt` — it's just Settings → *Sounds* → **Add
music**, or Settings → *Appearance* → **+** for wallpapers.

Install, launch, done. To chat with your books you'll also want a local model —
the **[install guide](INSTALL.md)** walks a non-technical friend through the
whole thing in ~5 minutes.

> Building from source? `npm run dist:full`, `npm run dist:lite`,
> `npm run dist:focus`, or `npm run dist:all` (see [package.json](package.json)).

> ℹ️ The installer isn't code-signed, so Windows SmartScreen shows a
> "More info → Run anyway" prompt on first launch. That's expected for an
> open-source personal app.

### Run from source

You'll need **[Node.js 18+](https://nodejs.org)**.

```bash
git clone https://github.com/Nihal180804/lumen.git
cd lumen

npm install
cd backend && npm install && cd ..

npm run electron:dev     # launches the whole thing (UI + reading assistant)
```

Build your own installer with `npm run dist` → output lands in `dist-electron/`.

---

## 🏛 Architecture

Lumen is a **React UI** wrapped in an **Electron shell** that supervises a small
**local RAG server** (Node + Express). The AI itself runs in **Ollama** (or any
OpenAI-compatible API you point it at). Nothing here talks to Lumen's servers —
there are none.

> ### ⚙️ Want just the engine?
> [**`core/`**](core/) is a headless, performance-focused RAG console — the same
> retrieval pipeline with **no Electron and none of the cozy UI**, exposing full
> telemetry per query: retrieval latency breakdown (rewrite → embed → hybrid
> search → rerank), time-to-first-token, tok/s, and the retrieved passages with
> their similarity scores. `cd backend && npm install && npm run rag`, then open
> **http://localhost:5001/core**. See [core/README.md](core/README.md).

```mermaid
flowchart TD
    subgraph Desktop["🖥️  Electron app (one window)"]
        UI["React UI<br/><i>reader · chat · notes · music · themes</i>"]
        Main["Electron main process<br/><i>electron/main.js</i>"]
        RAG["RAG server<br/><i>Node + Express · backend/rag</i>"]
    end

    Ollama["Ollama<br/><i>local models · CUDA/Metal/CPU</i>"]
    API["Any OpenAI-compatible API<br/><i>optional</i>"]
    Disk[("User data dir<br/><i>PDFs · embeddings · config</i>")]

    UI -- "HTTP (dynamic port)" --> RAG
    Main -- spawns + supervises --> RAG
    Main -- auto-starts if installed --> Ollama
    RAG -- embeddings + chat --> Ollama
    RAG -. "or (API mode)" .-> API
    RAG -- reads/writes --> Disk

    classDef box fill:#f3ead6,stroke:#b8593a,color:#3b332a;
    class UI,Main,RAG,Ollama,API,Disk box;
```

**How the pieces fit**

- **Electron shell** (`electron/main.js`) picks a free port, spawns the RAG
  server on it, auto-starts Ollama if it's installed, and injects the server URL
  into the renderer via `electron/preload.js`. It kills all children on exit —
  one window to open, one to close.
- **React UI** (`src/`) is a hand-built paper/lofi design system. Panels are
  draggable & resizable; the chat is a slide-out drawer you can dock left or
  right. All wallpapers/music are bundled and loaded relative to the app so they
  work under Electron's `file://`.
- **RAG server** (`backend/rag/`) does the retrieval-augmented generation:
  extracts PDF text **page-by-page**, chunks it, embeds each chunk, and stores a
  flat-file index holding both dense vectors and a BM25 keyword index. On a
  question it rewrites follow-ups into a standalone query, runs **hybrid
  retrieval — dense cosine similarity fused with BM25 via reciprocal-rank fusion
  (RRF)** — then **reranks** the candidate pool (GPU-gated) and streams a grounded
  answer back with **citations that carry the source page** — so clicking a
  citation jumps the reader to exactly where the answer came from. Deep-dive:
  [`backend/rag/README.md`](backend/rag/README.md).
- **Models** run in **Ollama** locally (GPU-accelerated automatically — see
  [MODELS.md](MODELS.md)), or you can switch to a hosted API in the chat's ⚙
  settings.

### Data flow: asking a question

```mermaid
sequenceDiagram
    participant You
    participant UI as React UI
    participant RAG as RAG server
    participant LLM as Ollama / API
    You->>UI: drop a PDF
    UI->>RAG: upload → extract, chunk, embed
    RAG-->>UI: indexed ✓ (book saved)
    You->>UI: ask a question
    UI->>RAG: question + book id
    RAG->>LLM: rewrite follow-up into a standalone query
    RAG->>LLM: embed query
    RAG->>RAG: hybrid search — dense cosine + BM25, fused with RRF
    RAG->>LLM: rerank candidate pool → top-k (GPU-gated)
    RAG->>LLM: prompt with retrieved passages
    LLM-->>RAG: streamed answer
    RAG-->>UI: tokens + citations (with page #)
    UI-->>You: answer — click a citation to jump to its page
```

---

## 🧩 Tech stack

| Layer | Tech |
|---|---|
| UI | React 18 (CRA), custom CSS design system, `react-pdf` |
| Shell | Electron 31, electron-builder (NSIS / AppImage / deb) |
| Assistant | Node + Express, `pdf-parse`, hybrid retrieval (dense cosine + BM25, RRF) + LLM rerank, flat-file store, SSE streaming |
| Models | Ollama (local) or any OpenAI-compatible endpoint |

## 📁 Project structure

```
lumen/
├── electron/            # Electron main + preload (app shell, process supervision)
├── src/                 # React UI (components, hooks, styles, audio)
├── backend/rag/         # Local RAG server: chunker, vector store, providers, API
├── public/              # Bundled assets (wallpapers, lofi music, icons)
├── build-resources/     # App icon
├── docs/screenshots/    # README images
├── MODELS.md            # GPU, model install, shipping notes
├── INSTALL.md           # Friendly end-user setup guide
└── DESKTOP.md           # Desktop packaging details
```

## 🔒 Privacy & your data

Everything is stored locally in your OS user-data folder:

- **Windows:** `%APPDATA%\Lumen\rag-data\`
- **Linux:** `~/.config/Lumen/rag-data/`

Delete that folder to wipe everything. In API mode your key is stored locally and
never shown back to the UI.

## 🗺 Roadmap

- [ ] First-run onboarding that detects Ollama and offers to pull models
- [ ] Code-signed installers (remove the SmartScreen warning)
- [ ] macOS build + notarization
- [ ] Auto-update (`electron-updater`)

## 🤝 Contributing

Issues and PRs welcome — this is a personal project shared freely. Fork it, remix
it, make it yours.

## 📄 License

[MIT](LICENSE).

> **Asset note:** the bundled lofi tracks and wallpaper art are placeholders for
> the vibe — if you distribute your own build, swap in assets you have the rights
> to, or verify their licenses.

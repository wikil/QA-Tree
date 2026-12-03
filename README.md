<div align="center">

# QA-Tree

**Fork any LLM answer into a knowledge tree — with zero cross-branch context pollution.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
![Local-First](https://img.shields.io/badge/Local--First-IndexedDB-c45522)
![No Backend](https://img.shields.io/badge/Backend-None-2e2a26)
![Stack](https://img.shields.io/badge/Vite%20%2B%20React%2018%20%2B%20React%20Flow-5c5346)

*English · [简体中文](./README.zh-CN.md)*

<br />

<img src="./docs/assets/demo.gif" alt="QA-Tree interactive demo: one-click branching from suggested questions, live SSE streaming, sibling branch isolation, and subtree folding" width="100%" />

<sub><em>Click a suggested follow-up to fork → ask a sibling question from the same parent → switch between isolated paths → fold/unfold subtrees.</em></sub>

</div>

---

## Why QA-Tree?

When learning a complex topic in a linear chat, every tangent piles into the same context window. Ask three side-questions and the model starts mixing them together — or you lose track of where you were.

In **QA-Tree**, **nodes are AI answers and edges are your prompts**. Every time you branch off a node, the request sent to the LLM walks **only** that branch's `root → current node` path. Sibling branches never see each other.

```mermaid
flowchart TD
    Root(["● Start"]) -->|"Q1: How does self-attention work?"| A1["A1 · Self-Attention Intuition"]
    A1 -->|"Q1.1: Why divide by √d_k?"| A11["A1.1 · Scaling by √d_k"]
    A1 -->|"Q1.2: How does multi-head extend this?"| A12["A1.2 · Multi-Head Subspaces"]
    A1 -->|"Q1.3: How does KV-cache speed up decode?"| A13["A1.3 · KV-Cache Decoding"]
    A11 -->|"Q1.1.1: How does FlashAttention tile this?"| A111["A1.1.1 · FlashAttention Tiling"]

    style A1 stroke:#c45522,stroke-width:2px
    style A11 stroke:#c45522,stroke-width:2px
    style A111 stroke:#c45522,stroke-width:2px
```

> **Path-based context isolation:** Asking under **A1.1.1** sends only `Q1 → A1 → Q1.1 → A1.1 → Q1.1.1` to the model. **A1.2** and **A1.3** stay completely out of its context.

---

## Interface at a Glance

<table>
  <tr>
    <td width="50%">
      <a href="./docs/assets/hero-light.png">
        <img src="./docs/assets/hero-light.png" alt="QA-Tree Light Theme (Parchment & Ink)" />
      </a>
      <p align="center"><sub><b>Parchment & Ink (Light)</b> — Path highlight, concept chips, KaTeX math, tables & code</sub></p>
    </td>
    <td width="50%">
      <a href="./docs/assets/hero-dark.png">
        <img src="./docs/assets/hero-dark.png" alt="QA-Tree Dark Theme (Graphite & Copper)" />
      </a>
      <p align="center"><sub><b>Graphite & Copper (Dark)</b> — Built-in Mermaid diagrams, formulas & resizable reader</sub></p>
    </td>
  </tr>
</table>

---

## Key Features

- **Strict Path-Based Context Isolation** — Every prompt only carries its `root → current node` ancestry. Explore multiple rabbit holes in parallel without polluting context.
- **Structured Cards & One-Click Branching** — Answers are parsed into a concise headline, card summary, clickable **concept chips** (prefill the ask box), and **suggested follow-up chips** right beneath leaf cards to fork in one click.
- **Dual-Pane Canvas + Path Reader** — A top-down `dagre` tree canvas (`@xyflow/react`) paired with a resizable thread reader showing the active path in full Markdown (**GFM tables, syntax highlighting, KaTeX math, and Mermaid diagrams**).
- **Live SSE Streaming & Concurrent Branches** — Direct browser `fetch` SSE streaming with persistence-first writes; stream multiple branches in the same session concurrently, abort mid-stream, or retry anytime.
- **Non-Destructive Tree Controls** — Edit any earlier prompt inline to fork a sibling branch (**Edit-Fork**), regenerate as a fork, fold/unfold subtrees without touching stored data, drag to **pin** node positions, or reset layout in one click.
- **Bilingual & Local-First** — Instant **English / 中文** UI toggle, Light/Dark/System themes, PWA support, and **zero backend** — everything lives in your browser's IndexedDB.

---

## Quick Start

### 1. Run locally

```bash
pnpm install
pnpm dev          # http://localhost:5173
```

Other scripts:

```bash
pnpm build        # Type-check & production build
pnpm preview      # Preview production build locally
pnpm proxy        # Optional local CORS proxy (127.0.0.1:8787 only)
```

### 2. Configure an OpenAI-compatible provider

Open `/settings`, pick a built-in preset (**OpenAI**, **DeepSeek**, **Moonshot**, or **Local Ollama**), paste your API key, click **Test**, and set it as default.

<p align="center">
  <a href="./docs/assets/settings.png">
    <img src="./docs/assets/settings.png" alt="QA-Tree Provider Settings page with built-in presets and masked API keys" width="88%" />
  </a>
</p>

> **CORS tip:** Direct-connect failures are usually caused by browser CORS restrictions. Fix it on the provider first (e.g. `OLLAMA_ORIGINS=* ollama serve`), or run `pnpm proxy` and enable the local proxy toggle on `/settings`.

---

## Tech Stack

- **UI & State:** Vite · React 18 · TypeScript · Tailwind CSS · shadcn/ui (Radix) · Zustand · `react-resizable-panels`
- **Graph Canvas:** `@xyflow/react` v12 · `dagre`
- **Rich Markdown:** `react-markdown` · `remark-gfm` · `remark-math` · `rehype-highlight` · `rehype-katex` · `mermaid`
- **Storage & Transport:** Dexie (IndexedDB) · Native `fetch` SSE · `vite-plugin-pwa`

No backend, no LLM SDK bloat, no telemetry.

---

## Data & Privacy

Sessions, nodes, edges, fold state, pinned positions, and provider configs are stored strictly in your browser's **IndexedDB**.

- **API keys are stored in plaintext in IndexedDB** (passphrase encryption is on the roadmap) — use QA-Tree on devices you trust.
- The optional CORS proxy binds `127.0.0.1` only; do not run it on a shared multi-user machine.

---

## Docs & References

- Frozen design spec: [`.claude/plans/abstract-doodling-flamingo.md`](./.claude/plans/abstract-doodling-flamingo.md)
- Architectural invariants & agent rules: [`CLAUDE.md`](./CLAUDE.md) · [`AGENTS.md`](./AGENTS.md)
- Optional local CORS proxy: [`proxy/README.md`](./proxy/README.md)

## License

[MIT](./LICENSE) © 2026 Joshua Sun. PRs welcome — please open an issue first to align on direction.

<div align="center">

# QA-Tree

**用 LLM 深度学习一个主题时，沿任一回答的概念分叉延伸——兄弟分支上下文完全隔离。**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
![Local-First](https://img.shields.io/badge/本地优先-IndexedDB-c45522)
![No Backend](https://img.shields.io/badge/纯前端-无后端-2e2a26)
![Stack](https://img.shields.io/badge/Vite%20%2B%20React%2018%20%2B%20React%20Flow-5c5346)

*[English](./README.md) · 简体中文*

<br />

<img src="./docs/assets/demo.gif" alt="QA-Tree 交互演示：点击推荐追问一键分叉、SSE 实时流式生成、同父分叉兄弟节点、路径高亮隔离与子树折叠" width="100%" />

<sub><em>点击卡片下方推荐问题一键分叉 → 回到父节点开启兄弟分支 → 切换分支查看独立高亮路径 → 子树折叠与展开。</em></sub>

</div>

---

## 为什么需要 QA-Tree？

在传统的线性聊天窗口里深度学习一个主题时，只要你顺着某个术语追问两三句，整个上下文就被支线话题填满了——模型开始混淆不同子问题，你也越来越难回头梳理知识脉络。

在 **QA-Tree** 里，**节点是 AI 的回答，边是你的提问**。每次发往 LLM 的上下文都**严格只走 `root → 当前节点` 这一条路径**，兄弟分支彼此完全看不见——这就是「递归式学习法」的灵魂。

```mermaid
flowchart TD
    Root(["● 开始"]) -->|"Q1: 自注意力机制怎么工作？"| A1["A1 · 自注意力机制直觉"]
    A1 -->|"Q1.1: 为什么除以 √d_k？"| A11["A1.1 · 为何除以 √d_k"]
    A1 -->|"Q1.2: 多头注意力解决了什么？"| A12["A1.2 · 多头并行子空间"]
    A1 -->|"Q1.3: KV-Cache 如何加速推理？"| A13["A1.3 · KV-Cache 推理加速"]
    A11 -->|"Q1.1.1: FlashAttention 如何避免 O(N²) 显存？"| A111["A1.1.1 · FlashAttention 分块"]

    style A1 stroke:#c45522,stroke-width:2px
    style A11 stroke:#c45522,stroke-width:2px
    style A111 stroke:#c45522,stroke-width:2px
```

> **严格路径隔离：** 在 **A1.1.1** 下继续追问时，模型只会收到 `Q1 → A1 → Q1.1 → A1.1 → Q1.1.1` 这条路径；**A1.2** 和 **A1.3** 里的讨论绝不会污染当前上下文。

---

## 界面一览

<p align="center">
  <a href="./docs/assets/hero-zh.png">
    <img src="./docs/assets/hero-zh.png" alt="QA-Tree 中文界面全景：树状问答画布、核心概念标签、推荐延伸方向、KaTeX 公式与 Mermaid 流程图" width="100%" />
  </a>
  <sub><b>原生中文界面</b> — 左侧多会话管理，中间树状知识画布，右侧完整路径阅读流（支持 KaTeX 公式、代码高亮与 Mermaid 图表）</sub>
</p>

<table>
  <tr>
    <td width="50%">
      <a href="./docs/assets/hero-light.png">
        <img src="./docs/assets/hero-light.png" alt="QA-Tree 浅色羊皮纸主题" />
      </a>
      <p align="center"><sub><b>浅色主题（羊皮纸 / 墨色）</b> — 路径红铜高亮、对比表格与代码块</sub></p>
    </td>
    <td width="50%">
      <a href="./docs/assets/hero-dark.png">
        <img src="./docs/assets/hero-dark.png" alt="QA-Tree 深色石墨红铜主题" />
      </a>
      <p align="center"><sub><b>深色主题（石墨 / 红铜）</b> — 深夜阅览室配色，可自由拖拽调宽分栏</sub></p>
    </td>
  </tr>
</table>

---

## 核心特性

- **路径级上下文隔离** — 发送请求时只沿 `root → 当前节点` 拼接历史对话，多条探索支线互不污染。
- **结构化回答卡片 + 一键延伸分叉** — 自动提炼卡片标题、摘要、**关键概念标签**（点击预填追问）以及叶子节点下方的**延伸方向芯片**，点一下直接分叉开新枝。
- **树状画布 × 路径阅读器双栏联动** — 中间是 `dagre` 自动排版的 React Flow 树状画布，右侧同步展示当前路径的完整对话流，原生渲染 **GFM 表格、代码高亮、KaTeX 数学公式与 Mermaid 流程图**。
- **实时 SSE 流式 & 同会话多分支并发** — 浏览器直连流式输出，先落盘再流式；同一会话下可同时对多个分支并发提问，支持随时中止与重试。
- **无损树编辑与自由布局** — 支持在右侧行内编辑任意历史提问派生新分支（**Edit-Fork**）、重新生成分叉、子树折叠/展开（纯渲染层，不删数据）、自由拖拽固定节点位置（Pin）与一键重置布局。
- **中英双语 & 纯前端本地优先** — 一键切换中/英界面、浅色/深色/跟随系统主题、PWA 支持；无后端、无遥测，数据全部保存在浏览器 IndexedDB。

---

## 快速上手

### 1. 本地启动

```bash
pnpm install
pnpm dev          # http://localhost:5173
```

其他常用命令：

```bash
pnpm build        # 类型检查并构建生产包
pnpm preview      # 本地预览构建产物
pnpm proxy        # 可选本地 CORS 兜底代理（仅监听 127.0.0.1:8787）
```

### 2. 配置 OpenAI 兼容模型服务

打开 `/settings`，点击内置预设（**OpenAI 官方 / DeepSeek / Moonshot / Ollama 本地**）一键填入 `baseUrl` 和推荐模型，粘贴 API Key，点击 **测试** 验证流式连通性并设为默认即可开始使用。

<p align="center">
  <a href="./docs/assets/settings.png">
    <img src="./docs/assets/settings.png" alt="QA-Tree 模型服务配置页，内置 OpenAI、DeepSeek、Moonshot、Ollama 预设" width="88%" />
  </a>
</p>

> **CORS 提示：** 浏览器直连失败大多是跨域（CORS）限制。建议优先在服务侧放开（例如 `OLLAMA_ORIGINS=* ollama serve`）；若无法配置，运行 `pnpm proxy` 并在设置页开启本地代理即可兜底。

---

## 技术栈

- **前端与状态：** Vite · React 18 · TypeScript · Tailwind CSS · shadcn/ui (Radix) · Zustand · `react-resizable-panels`
- **树状画布：** `@xyflow/react` v12 · `dagre`
- **富文本渲染：** `react-markdown` · `remark-gfm` · `remark-math` · `rehype-highlight` · `rehype-katex` · `mermaid`
- **存储与通信：** Dexie (IndexedDB) · 原生 `fetch` SSE · `vite-plugin-pwa`

无后端、无重型 SDK、无遥测。

---

## 数据与隐私

所有会话、节点、提问边、折叠状态、固定坐标与 Provider 配置均只保存在你浏览器的 **IndexedDB** 中。

- **API Key 目前以明文存储在本地 IndexedDB**（主密码加密在后续 Roadmap 中），请在自己信任的设备上使用。
- 可选本地 proxy 仅绑定 `127.0.0.1`，请勿在多用户共享机器上开启。

---

## 延伸阅读

- 设计冻结文档：[`.claude/plans/abstract-doodling-flamingo.md`](./.claude/plans/abstract-doodling-flamingo.md)
- 架构红线与开发约定：[`CLAUDE.md`](./CLAUDE.md) · [`AGENTS.md`](./AGENTS.md)
- 可选本地 proxy 说明：[`proxy/README.md`](./proxy/README.md)

## 协议

[MIT](./LICENSE) © 2026 Joshua Sun。欢迎 PR——提交前请先开 issue 对齐方向。

<div align="center">
  <a href="https://getharpia.dev">
    <img src="https://raw.githubusercontent.com/Harpia-Studio/.github/main/assets/harpia-banner.png" alt="Harpia Studio" width="100%" />
  </a>

  <br />
  <br />

  **The Rust-powered Agent Development Environment (ADE).**
  <br />
  Orchestrate, review, and execute multiple programming agents in parallel.

  <br />

  [![License: MIT](https://img.shields.io/badge/License-MIT-D9531E?style=flat-square&labelColor=0F1115)](https://github.com/Harpia-Studio/harpia/blob/main/LICENSE)
  [![Core: Rust + Tauri v2](https://img.shields.io/badge/Core-Rust%20%2B%20Tauri%20v2-D9531E?style=flat-square&labelColor=0F1115)](https://tauri.app)
  [![Frontend: React 19 + TS](https://img.shields.io/badge/UI-React%2019%20%2B%20Tailwind%20v4-38BDF8?style=flat-square&labelColor=0F1115)](https://react.dev)
  [![Platforms](https://img.shields.io/badge/Platforms-macOS%20%7C%20Windows%20%7C%20Linux-E2E8F0?style=flat-square&labelColor=0F1115)](https://github.com/Harpia-Studio/harpia)
  [![Website](https://img.shields.io/badge/Web-getharpia.dev-D9531E?style=flat-square&labelColor=0F1115)](https://getharpia.dev)

  <p>
    <a href="https://github.com/Harpia-Studio/harpia"><strong>Main Repository</strong></a> ·
    <a href="https://getharpia.dev"><strong>Website</strong></a> ·
    <a href="https://github.com/Harpia-Studio/.github/blob/main/CONTRIBUTING.md"><strong>Contributing</strong></a> ·
    <a href="https://github.com/Harpia-Studio/.github/blob/main/CODE_OF_CONDUCT.md"><strong>Code of Conduct</strong></a>
  </p>
</div>

---

## Why Harpia Studio?

Software engineering is shifting from editing one file at a time to **supervising multiple autonomous coding agents working in parallel**. Traditional editors were built around a single human cursor; Electron-based wrappers struggle under the memory and I/O load of concurrent agent sessions, terminals, and diff streams.

**Harpia Studio** is an open-source, cross-platform **Agent Development Environment (ADE)** built from the ground up in **Rust** and **Tauri v2** for a fast, ultralight native experience across macOS, Windows, and Linux.

Named after the **Harpy Eagle** (*Harpia harpyja*) — the largest, fiercest apex raptor of the Americas — Harpia is engineered for speed, precision, and a minimal footprint.

---

## Core Capabilities

| Capability | Description |
| :--- | :--- |
| **Parallel Git Worktrees** | Isolates each task and agent (`Claude Code`, `OpenAI Codex`, `Grok`, and more) in its own branch, working directory, and terminal — zero cross-task conflicts on the same repository. |
| **Native Diff & Merge Review** | Clean, line-by-line diff inspector to review, comment on, and approve AI-generated changes before merging. |
| **Fast Native PTY Terminals** | Lightweight, multi-tab native terminals powered by Rust (`portable-pty`) and `xterm.js` with real-time streaming per agent. |
| **Fluid IDE Experience** | Integrated agent chat with history, minimalist dark design system, universal command palette (`Cmd+K` / `Ctrl+K`), modular panels, and resizable tabs. |
| **Hybrid & Remote Architecture** | Work seamlessly on local repositories or connect to remote headless servers over SSH (`harpia serve`). |

---

## Architecture at a Glance

```text
┌──────────────────────────────────────────────────────────────────────┐
│                        Harpia Desktop (Tauri v2)                     │
│  React 19 · TypeScript · Vite · Tailwind CSS v4 · shadcn/ui · Zustand│
└──────────────────────────────────┬───────────────────────────────────┘
                                   │ Tauri IPC / WebSocket (Remote)
┌──────────────────────────────────▼───────────────────────────────────┐
│                         Rust Core (harpia-core)                      │
│   Tokio Async · git2-rs / Worktrees · portable-pty · Agent Runtime   │
├──────────────────────────────────────────────────────────────────────┤
│                       CLI & Headless (harpia-cli)                    │
│              harpia run · harpia serve · harpia worktree             │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Projects

- [**Harpia-Studio/harpia**](https://github.com/Harpia-Studio/harpia) — Main desktop application, Rust core, CLI, and React frontend.
- [**Harpia-Studio/website**](https://github.com/Harpia-Studio/website) — Landing page and documentation for [getharpia.dev](https://getharpia.dev).

---

## Contributing

Harpia Studio is in early active development and licensed under the **MIT License**. We welcome Rust engineers, frontend craftspeople, DevOps specialists, and early adopters.

- Read our [**Contributing Guide**](https://github.com/Harpia-Studio/.github/blob/main/CONTRIBUTING.md) to learn about our workflow and coding standards.
- Review our [**Code of Conduct**](https://github.com/Harpia-Studio/.github/blob/main/CODE_OF_CONDUCT.md).
- Open an issue or discussion in [**Harpia-Studio/harpia**](https://github.com/Harpia-Studio/harpia/issues) to share ideas, report bugs, or pick up a task.

<div align="center">
  <br />
  <sub>Built with Rust & Tauri · <a href="https://getharpia.dev">getharpia.dev</a> · A product of Joao Pster (JOAO PEDRO VIANA FREITAS LTDA)</sub>
</div>

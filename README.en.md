<div align="center">

<img src="public/logo.png" alt="RepX Logo" width="80" height="80">

# RepX

**Lightweight AI-Native HTTP Repeater & Traffic Audit Workbench**

[![CI](https://github.com/xsec777/RepX/actions/workflows/ci.yml/badge.svg)](https://github.com/xsec777/RepX/actions/workflows/ci.yml)
[![Tauri 2](https://img.shields.io/badge/Tauri-2.x-24C8DB?style=flat-square&logo=tauri&logoColor=white)](https://tauri.app/)
[![React 18](https://img.shields.io/badge/React-18.3-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Rust](https://img.shields.io/badge/Rust-1.77%2B-000000?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)](./LICENSE)

**[中文](./README.md) · [English](./README.en.md)**

</div>

Built with **Rust + Tauri 2 + React 18 + Monaco**, RepX provides isolated `.repx` SQLite project databases, multi-tab HTTP replay, live-refreshing traffic history, HaE rule highlighting (36 active / 38 defined), cURL import/export, codec helpers, screenshot export, dark/light themes, a local REST API (`127.0.0.1:18080`, fallback `18080..=18099`), and a standalone `--mcp` stdio server.

<img src="assets/architecture.svg" alt="RepX v1.0.1 System Architecture" width="100%">

## Quick Start

```bash
git clone https://github.com/xsec777/RepX.git
cd RepX
npm install
npm run build         # tsc --noEmit && vite build
npm run tauri dev     # Launch desktop dev window
```

> Currently tested on Windows. The REST API shares the active GUI project; the `--mcp` stdio mode currently runs against an isolated temporary SQLite database. See [`AI_INTEGRATION.md`](./AI_INTEGRATION.md), [`SECURITY.md`](./SECURITY.md), [`NOTICE`](./NOTICE), and [`README.md`](./README.md) for full details.

## License

[MIT License](./LICENSE) — see [`NOTICE`](./NOTICE) for upstream acknowledgements (`FallenPack`, `HaE`).

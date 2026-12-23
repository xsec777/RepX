<div align="center">

<img src="public/logo.png" alt="RepX Logo" width="88" height="88">

# RepX

**轻量级 AI-Native HTTP 重放与流量审计工作台（Rust + Tauri 2 + React 18 + Monaco）**

[![CI](https://github.com/xsec777/RepX/actions/workflows/ci.yml/badge.svg)](https://github.com/xsec777/RepX/actions/workflows/ci.yml)
[![Tauri 2](https://img.shields.io/badge/Tauri-2.x-24C8DB?style=flat-square&logo=tauri&logoColor=white)](https://tauri.app/)
[![React 18](https://img.shields.io/badge/React-18.3-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Rust](https://img.shields.io/badge/Rust-1.77%2B-000000?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows%20Tested-0078D6?style=flat-square)](./启动RepX.bat)
[![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)](./LICENSE)

**[中文](./README.md) · [English](./README.en.md)**

</div>

---

## 项目简介

RepX 是一款专为安全测试工程师与 AI Agent 协同设计的桌面端 HTTP 重放与流量审计工作台，内置单文件 SQLite 项目数据库（`.repx`）、多标签 Repeater、左右双栏历史流量审计、HaE 规则高亮、cURL 导入/导出、双主题与本地 REST / MCP stdio 集成接口。

## 系统架构

```mermaid
flowchart LR
    UI["React 18 + Monaco<br/>Repeater · History · HaE"] <-->|Tauri IPC| Core["Rust 核心 (Tauri 2)<br/>reqwest 0.12 · CookieJar · SQLite (.repx)"]
    Core -->|"repx://history-updated"| UI
    REST["本地 REST API<br/>127.0.0.1:18080 (回退 18080–18099)<br/>共享桌面端当前活跃项目"] <--> Core
    MCP["--mcp stdio Server<br/>JSON-RPC 2.0 (独立临时 SQLite)"] --> Core
    AI["AI Agent / 脚本"] <--> REST
    AI <--> MCP
```

## 核心特性（与代码实现逐项对齐）

- **项目隔离与工作台持久化**：启动时自动创建临时 `.repx` 项目；点击顶栏项目徽章可调出项目向导（新建磁盘项目 / 打开已有 `.repx` / 临时项目），每个项目独占 SQLite 数据库与 `reqwest::cookie::Jar`（历史视图支持一键**清空 Cookies**）。
- **多标签 Repeater**：支持新建 / 关闭 / 双击重命名标签页并持久化于 `tabs` 表；默认忽略自签名/过期 TLS 证书，默认关闭 30x 自动跳转（可在设置中切换），支持 HTTP / SOCKS5 上游代理。
- **流量历史视图（History）**：支持关键字/状态码筛选、自动监听 `repx://history-updated` 实时刷新；下方采用**左右双栏**（`grid-cols-2`）对比 Request / Response 原文，使用 Monaco `fp-http` 语法高亮，支持双击或 `Ctrl+R` 发送至 Repeater。
- **HaE 规则高亮（MarkInfo）**：内置源自 Burp HaE 3.3.4 的规则集（`src/lib/haeRules.json` 共定义 **38 条**，默认加载启用 **36 条**，注：`sRegex` 与 `format` 字段当前仅解析未执行）。
- **cURL 导入与复制**：支持粘贴 cURL 命令解析回填请求编辑器，以及将当前请求复制为 cURL。
- **右键编解码工具**：选中报文片段支持 URL / Base64 / HTML 实体 / Hex / Unicode 编解码与大小写转换。
- **报文截图与导出**：基于 `modern-screenshot` 导出带元数据头（方法/URL/状态/耗时/大小/时间）的 2x PNG 图片，支持一键复制或保存。
- **主题与字体**：支持暗色/亮色双主题一键切换，可自定义编辑器字体与字号。
- **AI 集成双通道**：
  - **本地 REST API**：默认监听 `127.0.0.1:18080`（端口占用时顺序尝试 `18080..=18099`），**共享桌面端当前活跃项目**；
  - **原生 MCP stdio（`--mcp`）**：提供 4 个标准工具，当前实现使用**独立的临时 SQLite 数据库**，与运行中的桌面端不共享活跃项目（详见 [`AI_INTEGRATION.md`](./AI_INTEGRATION.md)）。

## 快捷键速查

| 快捷键 | 作用域 | 功能 |
| --- | --- | --- |
| `Ctrl+Enter` | 全局 / URL 栏 `Enter` | 发送当前请求 |
| `Ctrl+T` | 全局 | 新建 Repeater 标签页 |
| `Ctrl+W` | Repeater | 关闭当前标签页 |
| `Ctrl+R` | History（不含 Shift） | 将选中报文发送到 Repeater |
| `Ctrl+Shift+C` | Repeater | 复制响应报文卡片为图片 |
| `Ctrl+Shift+S` | Repeater | 导出响应报文卡片为 PNG |

## 快速开始

### 环境依赖
- **Node.js** 18+（建议 20/22 LTS）
- **Rust** 1.77+（含 MSVC 或 MinGW-w64 工具链）
- **WebView2 Runtime**（Windows 10/11 通常已内置）

> [!NOTE]
> 代码包含部分 macOS/Linux 分支，但当前仅在 **Windows** 环境完成实测。

### 开发与构建

```bash
git clone https://github.com/xsec777/RepX.git
cd RepX
npm install

# 前端类型检查与构建
npm run typecheck
npm run build

# 启动桌面端开发模式
npm run tauri dev

# 构建二进制（输出位于 src-tauri/target/.../release/，动态链接时请保留同目录 WebView2Loader.dll）
npx tauri build --no-bundle
```

Windows 下亦可使用交互式脚本 [`启动RepX.bat`](./启动RepX.bat) 或快速启动脚本 [`RepX-一键启动.bat`](./RepX-一键启动.bat)。

## 集成与治理文档

- AI / REST / MCP 完整接口规范：[`AI_INTEGRATION.md`](./AI_INTEGRATION.md)
- 安全声明与本地 REST 威胁模型：[`SECURITY.md`](./SECURITY.md)
- 贡献指南与变更日志：[`CONTRIBUTING.md`](./CONTRIBUTING.md) · [`CHANGELOG.md`](./CHANGELOG.md)
- 上游致谢与规则来源：[`NOTICE`](./NOTICE)

## 免责声明与许可

本工具仅供**安全学习、接口调试与获得明确书面授权的渗透测试**使用，严禁用于未授权目标。项目采用 [MIT License](./LICENSE)。

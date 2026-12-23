# Contributing Guide

Contributions fixing bugs, improving docs, adding tests, or hardening security are welcome.

## Development Workflow

```bash
npm install
npm run typecheck    # tsc --noEmit
npm run build        # tsc --noEmit && vite build
cargo check --manifest-path src-tauri/Cargo.toml
```

## Guidelines

1. Keep TypeScript strict and test both **dark** and **light** themes when updating styles.
2. Keep Rust edits compatible with `rust-version = "1.77"` (edition 2021).
3. Update `README.md` / `AI_INTEGRATION.md` whenever REST API, MCP tools, or shortcuts change.
4. Keep `.bat` files CRLF (`*.bat text eol=crlf`); source and Markdown files use LF.

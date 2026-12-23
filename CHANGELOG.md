# Changelog

All notable changes to RepX will be documented in this file.

## [1.0.1] - 2026-12-21

### Fixed
- **License detection**: Restored canonical SPDX MIT template in `LICENSE` (fixing GitHub `NOASSERTION`) and moved upstream credits to [`NOTICE`](./NOTICE).
- **Project wizard file picker**: Added missing `"dialog:allow-open"` permission in `src-tauri/capabilities/default.json` and removed unused `"dialog:allow-message"`.
- **Theme utility tokens**: Defined missing `ink.950`, `fg.main`, and `accent.DEFAULT` Tailwind/CSS tokens (both dark & light themes) and replaced invalid `w-18` with `w-[72px]`.
- **History view**: Fixed Monaco language `"http"` → `"fp-http"`, wired `"repx://history-updated"` live-refresh listener, exposed **清空 Cookies** button, and restricted `Ctrl+R` to exclude Shift.
- **Shortcuts**: Scoped `Ctrl+Shift+C` and `Ctrl+Shift+S` strictly to the Repeater view.
- **UTF-8 safety**: Replaced raw byte slicing in `src-tauri/src/server.rs` and `src-tauri/src/db.rs` with Rust 1.77+-compatible char-boundary helpers; clamped MCP `repx_get_packet_body` `limit` to `50000`.
- **Launchers**: Fixed `启动RepX.bat` invalid input fall-through, unified gnu/msvc release lookup, guarded `WebView2Loader.dll` copy, and added MCP console caveat.

### Changed
- Aligned HaE rule counts (`38` defined / `36` enabled by default) across UI and docs.
- Rewrote `README.md`, `AI_INTEGRATION.md`, and added `README.en.md`, `NOTICE`, `SECURITY.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `.gitattributes`, `.editorconfig`, and `.github/` CI & templates.
- Removed unused `src/components/HistorySidebar.tsx` and enriched `package.json`, `Cargo.toml`, `tauri.conf.json`, and `index.html` metadata.

## [1.0.0] - 2026-11-06
- Initial public release of RepX desktop HTTP repeater and traffic audit workbench.

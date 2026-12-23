# Security Policy

## Authorized Use Only

RepX is intended solely for HTTP debugging, API inspection, security education, and **explicitly authorized security testing**. Do not send traffic to targets without written permission.

## Local REST API Threat Model (Important)

- The local REST API binds to `127.0.0.1:18080` (falling back to `18080..=18099`).
- **Known current limitation**: Authentication token verification is not yet enforced and permissive CORS is currently enabled on `server.rs`. While only reachable on loopback, a malicious webpage visited in the same browser could potentially send requests to localhost unless restricted.
- **Mitigations**:
  - Do not expose or reverse-proxy port `18080` to external interfaces.
  - Close RepX when browsing untrusted sites or avoid using sensitive credentials on unisolated machines.
- Planned hardening (tracked for future release): per-session bearer token authentication, restrictive CORS origin policy, and explicit CSP policy in `tauri.conf.json`.

## Reporting Vulnerabilities

Please do not disclose real target data or active secrets in public issues. Submit a minimal reproducible description or contact the repository maintainer privately for high-severity issues.

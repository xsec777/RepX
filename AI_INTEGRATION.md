# RepX AI 集成指南（REST API & MCP stdio）

RepX 提供两种面向 AI Agent 与自动化脚本的接入通道：

| 通道 | 地址 / 启动方式 | 数据库共享语义 | 实时刷新桌面 UI |
| --- | --- | --- | --- |
| **本地 REST API** | `http://127.0.0.1:18080`（被占用时自动尝试 `18080..=18099`） | **共享桌面端当前活跃 `.repx` 项目** | 是（广播 `repx://history-updated`，History 视图已监听） |
| **原生 MCP stdio** | `RepX.exe --mcp`（JSON-RPC 2.0，协议 `2024-11-05`） | **独立临时 SQLite 数据库**（`%TEMP%\repx_temp_*.repx`），不与已打开的 GUI 共享 | 否 |

> [!WARNING]
> **本地安全说明**：当前版本本地 REST API 绑定回环地址 `127.0.0.1`，但尚未启用鉴权 Token 且启用了宽松 CORS。请勿将端口暴露或转发至非可信网络，详见 [`SECURITY.md`](./SECURITY.md)。

---

## 一、本地 REST API（推荐用于人机协同）

### 端点一览

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `POST` | `/api/packet/send` | 发送原始 HTTP 报文并全量落库，返回截断摘要 |
| `GET` | `/api/history` | 查询流量历史元数据列表（按 `id ASC` 升序） |
| `GET` | `/api/packet/:id` | 获取指定 ID 的完整原始请求与响应元数据 |
| `GET` | `/api/packet/:id/body` | 按字节偏移切片/关键词搜索响应体（`limit` 上限 `50000`） |
| `GET` | `/api/project/status` | 查询当前桌面端活跃项目信息 |

### 1. 发送报文：`POST /api/packet/send`

```json
{
  "raw_http": "GET /api/health HTTP/1.1\nHost: example.com\nAccept: application/json\n\n",
  "timeout_ms": 30000
}
```

响应体超过 `2000` 字节时，`body_preview` 会按 UTF-8 字符边界安全截断，完整内容仍全量存入 SQLite。

### 2. 查询历史：`GET /api/history`

可选查询参数：`limit`（默认 `200`）、`offset`、`host`、`status`、`search`。

返回示例：
```json
{
  "total": 2,
  "items": [ ... ]
}
```
> 注：`total` 字段表示**本次返回切片的条数**（受 `limit` 截断影响），并非全库总行数。

### 3. 切片读取响应体：`GET /api/packet/:id/body`

可选查询参数：`offset`（UTF-8 **字节偏移量**，默认 `0`，自动对齐字符边界）、`limit`（最大 `50000` 字节，默认 `2000`）、`search`（关键字）。

### Python 调用示例

```python
import requests

BASE = "http://127.0.0.1:18080"

status = requests.get(f"{BASE}/api/project/status", timeout=5).json()
print("Active project:", status["project"])

resp = requests.post(
    f"{BASE}/api/packet/send",
    json={"raw_http": "GET / HTTP/1.1\nHost: example.com\n\n"},
    timeout=30,
).json()
print("Saved packet ID:", resp["id"], "HTTP:", resp["status"])

hist = requests.get(f"{BASE}/api/history", params={"limit": 5}, timeout=5).json()
print("Returned items:", hist["total"], "Keys:", list(hist.keys()))
```

---

## 二、原生 MCP stdio Server（`--mcp`）

### 标准客户端配置（`mcpServers`）

> [!NOTE]
> Release 构建的 Windows 桌面二进制默认使用 `windows_subsystem = "windows"`，适合直接由 MCP 宿主进程通过 stdio 管道拉起；若需查看控制台交互请使用开发构建或调试管道。

```json
{
  "mcpServers": {
    "repx": {
      "command": "path/to/RepX.exe",
      "args": ["--mcp"]
    }
  }
}
```

### 提供工具列表

| 工具名 | 参数 | 返回说明 |
| --- | --- | --- |
| `repx_send_packet` | `raw_http`（必填）, `timeout_ms` | 发送原始 HTTP 报文并存入当前 MCP 会话临时库，返回 UTF-8 安全截断摘要 |
| `repx_get_history` | `limit`（默认 `200`）, `offset`, `host`, `status`, `search` | 返回 `{"total": N, "history": [...]}`（注意键名为 `history`，而 REST API 为 `items`） |
| `repx_get_packet` | `id`（必填） | 返回完整原始请求与响应元数据 |
| `repx_get_packet_body` | `id`（必填）, `offset`（字节偏移，默认 `0`）, `limit`（上限 `50000`）, `search` | 按 UTF-8 字符边界切片或关键词检索响应体 |

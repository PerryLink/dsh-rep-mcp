# Configuration & Tool Reference (`dsh-rep-mcp`)

## Server Transport & Invocation

`dsh-rep-mcp` runs as a standalone, read-only MCP server over newline-delimited JSON-RPC on `stdio`. It requires no DeepSeek Harness runtime and accepts no network connections.

```json
{
  "mcpServers": {
    "dsh-rep": {
      "command": "npx",
      "args": ["-y", "dsh-rep-mcp"]
    }
  }
}
```

## MCP Tools

| Tool | Inputs | Outputs |
|---|---|---|
| `rep_verify` | `{ path, objectsDir? }` | Recomputes manifest seal and file SHA-256 hash, checks snapshot object hashes when `objectsDir` is provided (otherwise reports `not_checked`), verifies anchor quotes, and returns `{ ok, issues }`. |
| `rep_inspect` | `{ path }` | Returns record ID, evidence/claim counts, manifest summary, and every claim verdict (`verified`, `insufficient`, `disproven`, `contradicted`). |
| `rep_list` | `{ dir? }` (default `.`) | Scans for `*.rep.json` files (capped at 200 entries) and returns their IDs and summary counts. |

## Runtime Guarantees

- Strictly read-only: zero write path, zero network access, zero telemetry.
- Uses the same `verifyRecordFile` core logic as the `dsh-rep-verify` CLI from `dsh-research-core`.

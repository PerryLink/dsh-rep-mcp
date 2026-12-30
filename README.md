# dsh-rep-mcp

English | [简体中文](README-zh.md) · [Español](README-es.md) · [Português](README-pt.md) · [हिन्दी](README-hi.md)

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE) [![Node](https://img.shields.io/badge/node-%5E24.22.3%20%7C%7C%20%3E%3D26.13.1-339933?style=flat-square&labelColor=2B3245)](package.json)

<!-- automd:compat -->
DeepSeek Harness `>=0.4.0-rc.1 <0.5.0-0` (adapted for `0.4.1-alpha.1` PTC default mode) · Node `^24.22.3 || >=26.13.1` · Standalone stdio MCP server · Read-only
<!-- /automd:compat -->

<!-- automd:npm-downloads -->
> npm 累计下载量：**702**（2026-11-10 至 2026-12-21，[官方 API 核验](https://api.npmjs.org/downloads/point/2026-11-10:2026-12-21/dsh-rep-mcp)；npm 官方口径，含 CI/镜像/爬虫）
<!-- /automd:npm-downloads -->


### Try This First

> Call `rep_list` on `.research-rep/records`, inspect a record with `rep_inspect`, and verify its manifest seal with `rep_verify`.

## Overview

`dsh-rep-mcp` is a standalone, read-only Model Context Protocol (MCP) server for REP v1 research evidence records. It exposes `rep_verify`, `rep_inspect`, and `rep_list` over newline-delimited JSON-RPC on `stdio`, letting any MCP-compatible client or the DeepSeek Harness MCP panel audit sealed records without requiring a DSH runtime.

## Quick Start

Run directly via `npx` or register in your MCP client configuration:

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

Once connected, call `rep_list` on a `.research-rep/records` directory, `rep_inspect` on a `.rep.json` file, and `rep_verify` to recompute its manifest seal and hashes.

## Core Capabilities

- **Cryptographic seal & hash verification (`rep_verify`)**: Recomputes the manifest seal and file SHA-256 hash using the same `verifyRecordFile` engine as `dsh-rep-verify`, checks snapshot objects when `objectsDir` is supplied, and verifies anchor quotes.
- **Claim & evidence inspection (`rep_inspect`)**: Returns record ID, evidence/claim counts, manifest summary, and every claim's verdict (`verified`, `insufficient`, `disproven`, `contradicted`).
- **Directory discovery (`rep_list`)**: Scans a target directory (default `.`) for `*.rep.json` records (capped at 200 entries) with IDs and summary counts.

## How It Works

![dsh-rep-mcp workflow diagram](docs/assets/dsh-rep-mcp-flow-v5-light.svg)

A newline-delimited JSON-RPC request arrives over `stdio`; `tools/call` dispatches to `verifyRecordFile` from `dsh-research-core`, returning `{ ok, issues[] }` for `rep_verify` or structured metadata for `rep_inspect` and `rep_list`. Snapshot bytes are marked `not_checked` unless `objectsDir` is passed.

## Commands, Tools & UI

- `dsh-rep-mcp` (CLI binary) — Starts the stdio MCP server (`./lib/bin.js`).
- `rep_verify` — Verifies manifest seal, file hash, anchor quotes, and optional `objectsDir` snapshots.
- `rep_inspect` — Summarizes record metadata and lists all claim verdicts.
- `rep_list` — Lists up to 200 `*.rep.json` files in a directory.

## Configuration

`dsh-rep-mcp` requires no config file and takes tool arguments per call (`path`, `objectsDir`, `dir`). See [docs/configuration.md](docs/configuration.md) for full tool schemas and MCP client setup.

## Security Boundaries, Permissions & Known Limitations

- **Strictly read-only**: Zero write path, zero network access, and zero telemetry.
- **Snapshot verification scope**: Snapshot payload hashes are only verified when `objectsDir` is explicitly provided; otherwise they are reported as `not_checked`.
- **Listing cap**: `rep_list` caps results at 200 `*.rep.json` files per call.

## Compatibility

- **Node.js**: `^24.22.3 || >=26.13.1` (ESM only).
- **MCP clients**: Any client supporting newline-delimited JSON-RPC over `stdio`, including DeepSeek Harness (`>=0.4.0-rc.1 <0.5.0-0`, adapted for `0.4.1-alpha.1` PTC default mode) via `dsh-mcp-panel`.
- **Runtime dependency**: `dsh-research-core`.

## Extensions & Advanced Usage

- Use inside CI pipelines or external IDEs to independently verify `.rep.json` artifacts produced by `dsh-research-pack` or `dsh-research-report`.
- Pair with `dsh-mcp-panel` inside DeepSeek Harness to expose REP verification alongside other local MCP servers.

## FAQ

- **Does `dsh-rep-mcp` require DeepSeek Harness to be installed?** No. It is a standalone Node.js stdio MCP server that depends only on `dsh-research-core`.
- **Why does `rep_verify` report `not_checked` for a snapshot?** Because `objectsDir` was omitted; pass the path to the REP `objects/` directory to verify raw snapshot bytes.

## Ecosystem & Interoperability

Part of the PerryLink DeepSeek Harness plugin family. Browse the full catalog in [docs/family.md](docs/family.md).

## Development & License

```sh
pnpm run check
```

Licensed under [Apache-2.0](LICENSE). Security policy in [SECURITY.md](SECURITY.md).

<!-- automd:footer -->
© PerryLink contributors · Apache-2.0
<!-- /automd:footer -->

### 从 DSH Desktop 市场安装

所有 PerryLink 插件均可在 DSH Desktop 内置市场中浏览：**市场 → 来源 → 添加来源 → 粘贴** `https://perrylink-dsh-catalog.perrylink.workers.dev/catalog-source.json` **→ 选中**。安装仍需通过市场的 npm 身份校验与你的确认。

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-rep-mcp-hero-zh-dark.webp">
  <img src="docs/assets/dsh-rep-mcp-hero-zh-light.webp" width="100%" alt="dsh-rep-mcp 配图：一份已密封的 REP v1 记录经 stdio MCP 校验——manifest 密封复算为 ok，文件哈希 6163d00e…，未给 objectsDir 时 424 字节快照如实标为 not_checked；右侧列出三条 claim 的判定 verified / insufficient / disproven">
</picture>

# dsh-rep-mcp

**任何 MCP 客户端都能核验一份已密封的 REP 记录 —— 不用开 harness。**

*`rep_verify` 复算 manifest 密封与文件哈希，`rep_inspect` 列出每条 claim 的判定，`rep_list` 扫描目录：三个只读工具，走 stdio 上的换行分隔 JSON-RPC。不联网、无写入路径、不依赖 DSH 运行时。*

[English](README.md) · [Español](README-es.md) · [Português](README-pt.md) · [हिन्दी](README-hi.md)

最近一次核验：DeepSeek Harness `dsh-v0.3.0-rc.1`（2026-12-12）。

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Node](https://img.shields.io/badge/node-%5E22.19%20%7C%7C%20%3E%3D24.9-brightgreen.svg)]()

</div>

---

## 工具

| 工具 | 输入 | 输出 |
|---|---|---|
| `rep_verify` | `path`，可选 `objectsDir` | 密封比对、文件哈希、快照校验、锚点引文校验、问题列表 |
| `rep_inspect` | `path` | 记录 id、各项计数、manifest 摘要、每条 claim 的 verdict |
| `rep_list` | `dir`（默认 `.`） | `*.rep.json` 列表（上限 200）及 id/计数 |

三个工具全部只读：不联网、不写盘。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-rep-mcp-flow-v5-dark.svg">
  <img src="docs/assets/dsh-rep-mcp-flow-v5-light.svg" width="100%" alt="dsh-rep-mcp 结构图：换行分隔的 JSON-RPC 请求经 stdio 到达，tools/call 分派给与 dsh-rep-verify CLI 相同的 verifyRecordFile，复算 manifest 密封、文件与对象哈希、锚点引文，返回 ok 与 issues[]；rep_inspect 与 rep_list 同样只读">
</picture>

*结构：传输 → 校验 → 报告；`ok` 与 `issues[]` 是结果，未提供 `objectsDir` 时快照字节标为 `not_checked`。图内只有工具名与字段名，五语共用同一张结构图。*

## 运行

```sh
# 源码
node lib/bin.js

# npm（发布后）
npx -y dsh-rep-mcp
```

传输为 MCP over stdio：一行一条 JSON-RPC 消息。

## 在 DSH 里使用

DSH 的 MCP 面板接受任意 stdio server：

```json
{
  "mcpServers": {
    "rep": {
      "command": "npx",
      "args": ["-y", "dsh-rep-mcp"]
    }
  }
}
```

然后让 agent 对刚生成的报告调用 `rep_verify`。同一个 server 也能用在任何其它 MCP 客户端里。

## 示例

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"rep_verify","arguments":{"path":"report.rep.json","objectsDir":".research-rep/objects"}}}
```

不带 `objectsDir` 时仍校验 manifest 密封与锚点引文；快照字节会标为未检查。

## 它不做什么

- **不写入、不密封、不修复。** 只校验并报告。
- **不联网。** 不访问 Crossref/Zotero，无遥测。
- **不做语义判断。** claim 支持性由 `dsh-claim-check` 负责；这里只报告记录里写了什么。
- **不是 DSH 插件行。** 它是标准 MCP server，通过 MCP 面板接入。

## 开发

![dsh-rep-mcp 自检：干净构建后，vitest 校验仓库内的已密封 fixture 与 stdio 循环，包检查确认三个只读工具](docs/assets/dsh-rep-mcp-demo.gif)

*示意渲染（Illustrative mockup）：由真实命令输出渲染的示意帧，不是真实截图。*

*动图是仓库自身的门禁：`pnpm install --ignore-scripts && pnpm run build` 之后运行 `pnpm test --reporter=verbose` 与 `pnpm run verify:package`（2026-11-21 复跑）。密封测试把 `test/fixtures/valid-sealed.rep.json` 送进 MCP server 对外暴露的同一个 handler。*

```sh
pnpm install
pnpm run check:lockfile
pnpm run typecheck
pnpm test
pnpm run build
pnpm run verify:package
```

锁文件按 `pnpm install --lockfile-only` 的原样提交（两段：pnpm 自身的管理文档 + 项目文档），本地 `pnpm install` 不会改写它；`pnpm run check:lockfile` 在它与 `package.json` 不一致或丢失该形式时失败。

测试直接驱动 handler，也覆盖换行分隔的 stdio 循环；fixture 是 `dsh-research-core` 的已密封记录。

## 许可

Apache-2.0，见 [LICENSE](LICENSE)。

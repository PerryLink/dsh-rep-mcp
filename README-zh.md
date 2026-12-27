# dsh-rep-mcp

[English](README-en.md) | 简体中文

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE) [![Node](https://img.shields.io/badge/node-%5E22.19%20%7C%7C%20%3E%3D24.9-brightgreen.svg)](package.json)

<!-- automd:compat -->
已验证于 DeepSeek Harness `dsh-v0.4.0-rc.1` · Node `>=24.9.0 <25 || >=26.13.1` · 独立 stdio MCP 服务 · 严格只读
<!-- /automd:compat -->

<!-- automd:npm-downloads -->
> npm 累计下载量：**702**（2026-11-10 至 2026-12-21，[官方 API 核验](https://api.npmjs.org/downloads/point/2026-11-10:2026-12-21/dsh-rep-mcp)；npm 官方口径，含 CI/镜像/爬虫）
<!-- /automd:npm-downloads -->

## 简介

`dsh-rep-mcp` 是面向 REP v1 科研证据记录的独立只读 MCP（Model Context Protocol）服务端。它通过换行分隔的 JSON-RPC `stdio` 暴露 `rep_verify`、`rep_inspect` 与 `rep_list` 三个工具，支持任意兼容 MCP 的客户端或 DeepSeek Harness MCP 面板独立核验已封存记录，无需依赖 DSH 运行时。

## 快速上手

可通过 `npx` 直接运行或在 MCP 客户端配置中注册：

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

连接后，可调用 `rep_list` 扫描 `.research-rep/records` 目录、调用 `rep_inspect` 查看断言结论，并调用 `rep_verify` 重新计算清单封印与文件哈希。

## 核心能力

- **封印与哈希校验（`rep_verify`）**：复用 `dsh-research-core` 与 `dsh-rep-verify` CLI 相同的 `verifyRecordFile` 引擎，重新计算清单封印与文件 SHA-256 哈希，提供 `objectsDir` 时核验快照对象字节，并校验引用锚点原文。
- **断言与证据检查（`rep_inspect`）**：返回记录 ID、证据与断言数量、清单摘要及每条断言的结论（`verified`、`insufficient`、`disproven`、`contradicted`）。
- **目录扫描（`rep_list`）**：扫描目标目录（默认 `.`）中的 `*.rep.json` 文件（上限 200 条）并返回 ID 与统计计数。

## 工作原理

![dsh-rep-mcp 工作流程图](docs/assets/dsh-rep-mcp-flow-v5-light.svg)

客户端通过 `stdio` 发送换行分隔的 JSON-RPC 请求，`tools/call` 分发至 `dsh-research-core` 的 `verifyRecordFile` 及只读检查函数，返回 `{ ok, issues[] }` 或结构化记录摘要；未传入 `objectsDir` 时，快照字节状态标记为 `not_checked`。

## 命令、工具与界面

- `dsh-rep-mcp`（CLI 可执行命令）— 启动 stdio MCP 服务端（`./lib/bin.js`）。
- `rep_verify` — 校验清单封印、文件哈希、锚点引文及可选 `objectsDir` 快照。
- `rep_inspect` — 输出记录元数据摘要及全部断言结论。
- `rep_list` — 列出目录下最多 200 个 `*.rep.json` 封存记录。

## 配置

无需额外配置文件，所有参数（`path`、`objectsDir`、`dir`）按次传入。完整工具参数与客户端接入示例见 [docs/configuration.md](docs/configuration.md)。

## 安全边界、权限与已知限制

- **严格只读**：零写入路径、零网络访问、零遥测上报。
- **快照校验范围**：仅在显式提供 `objectsDir` 时核验原始快照字节，否则报告 `not_checked`。
- **列表上限**：`rep_list` 单次扫描上限为 200 个 `*.rep.json` 文件。

## 兼容性

- **Node.js**：`>=24.9.0 <25 || >=26.13.1`（仅 ESM）。
- **MCP 客户端**：支持所有换行分隔 JSON-RPC stdio 客户端，亦可通过 `dsh-mcp-panel` 接入 DeepSeek Harness（`>=0.4.0-rc.1 <0.5.0-0`）。
- **运行时依赖**：`dsh-research-core`。

## 扩展与进阶

- 可在 CI 流水线或外部 IDE 中独立核验由 `dsh-research-pack`、`dsh-research-report` 产出的 `.rep.json` 证据包。
- 在 DeepSeek Harness 内可搭配 `dsh-mcp-panel` 统一管理本地 MCP 核验服务。

## FAQ

- **运行 `dsh-rep-mcp` 需要先安装 DeepSeek Harness 吗？** 不需要，它是独立 Node.js stdio MCP 服务端，仅依赖 `dsh-research-core`。
- **为什么 `rep_verify` 对快照显示 `not_checked`？** 因为调用时未传入 `objectsDir`；传入 REP 仓库的 `objects/` 目录路径即可执行完整字节校验。

## 生态与互操作

属于 PerryLink DeepSeek Harness 插件家族。完整插件目录见 [docs/family.md](docs/family.md)。

## 开发与许可证

```sh
pnpm run check
```

基于 [Apache-2.0](LICENSE) 许可发布，安全策略见 [SECURITY.md](SECURITY.md)。

<!-- automd:footer -->
© PerryLink contributors · Apache-2.0
<!-- /automd:footer -->

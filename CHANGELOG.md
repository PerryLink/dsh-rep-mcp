# Changelog

## [Unreleased]

## [0.1.12] - 2026-12-24

- Compatibility: align with DeepSeek Harness 0.4.0-alpha.1 (`dsh-v0.4.0-alpha.1`); refresh devDependencies/toolchain pins, append-only peer/engines clauses, and the five-language README verification stamps.

## [0.1.11] - 2026-12-23

- Maintenance release: sync the latest repository state, metadata and documentation.

## [0.1.10] - 2026-12-22

- Migrate dependencies from scoped `@perrylink/dsh-research-core` / `@perrylink/dsh-claim-check` to bare `dsh-research-core` / `dsh-claim-verify`; update pinned dependency versions and lockfile.

## [0.1.9] - 2026-12-21

- Maintenance release: sync the latest repository state, metadata and documentation.

## [0.1.8] - 2026-12-18

- Compatibility: verify against DeepSeek Harness 0.3.0-rc.4 and refresh the README verification stamps; devDependencies/toolchain pins are aligned to 0.3.0-rc.4 (engines.dsh/peers only append >=0.3.0-0 <0.4.0-0 where the previous range did not already admit it).

- Compatibility: accept DeepSeek Harness 0.3.x in `engines.dsh` (`<0.3.0` widened to `<0.4.0-0`); 0.2.x support unchanged.

### Fixed

- Docs: refresh the stale npm install note in all five READMEs (npm `latest` is `0.1.0` as of 2026-12-14, behind the local `0.1.7`; the GitHub Release `v0.1.7` is published) and add the "current version" line (`0.1.7`). No code/API change.

## [0.1.7] - 2026-12-13

### Fixed

- Docs: removed a duplicated compatibility section and a reference to a non-existent `docs/compatibility.md` (five-language parity).

## [0.1.6] - 2026-12-13

### Changed

- Docs structure: added the canonical PerryLink family table where missing, made relative image URLs absolute (raw.githubusercontent.com), and added a compatibility section where absent. No code/API change.

## [0.1.5] - 2026-12-13

### Changed

- Image assets are now labelled as **Illustrative mockup** (frames rendered from real command output, not screenshots): README captions/alt text were corrected, and `capture.json`/`screenshots.json` record the illustrative flag. No code/API change.

## [0.1.4] - 2026-12-13

### Changed

- README language filenames switched from `README.<lang>.md` to `README-<lang>.md` so the npm package page selects `README.md` (npm takes the alphabetically last `README*` file). Five-language switch links, `package.json#files`, and packaging checks were updated accordingly. No code/API change.

## [0.1.3] - 2026-12-12

- Compatibility: verify against DeepSeek Harness 0.3.0-rc.1 and refresh the five-language README verification stamps; declared ranges are aligned to 0.3.0-rc.1 (engines.dsh/peers only gain >=0.3.0-0 <0.4.0-0 where the previous range did not already admit it).

## [0.1.2] - 2026-12-12

- Compatibility: verify against DeepSeek Harness 0.3.0-alpha.1 and refresh the five-language README verification stamps; declared ranges are aligned to 0.3.0-alpha.1 (engines.dsh/peers only gain >=0.3.0-0 <0.4.0-0 where the previous range did not already admit it).

## [0.1.1] - 2026-12-05

- Compatibility: declare DeepSeek Harness 0.2.3-alpha.4 support (>=0.2.3-0 <0.3.0-0 in engines.dsh and every @deepseek-ai/dsh-* peer range) and refresh README verification stamps.

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-11-10

### Added

- stdio MCP server (`dsh-rep-mcp`) with three read-only tools:
  `rep_verify` (manifest seal, snapshots, anchors), `rep_inspect` (counts and
  claim verdicts) and `rep_list` (directory scan, cap 200).
- Newline-delimited JSON-RPC transport with initialize/ping/tools-list/call.
- Tests for the handlers, the stdio loop and the package contract.

# dsh-rep-mcp

[English](README-en.md) | [简体中文](README-zh.md) | Português

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE) [![Node](https://img.shields.io/badge/node-%5E22.19%20%7C%7C%20%3E%3D24.9-brightgreen.svg)](package.json)

<!-- automd:compat -->
Verified on DeepSeek Harness `dsh-v0.4.0-rc.1` · Node `>=24.9.0 <25 || >=26.13.1` · Standalone stdio MCP server · Read-only
<!-- /automd:compat -->

<!-- automd:npm-downloads -->
> Downloads acumulados no npm: **702** (2026-11-10 a 2026-12-21, [API oficial](https://api.npmjs.org/downloads/point/2026-11-10:2026-12-21/dsh-rep-mcp); contagem bruta do npm incl. CI/espelhos/bots)
<!-- /automd:npm-downloads -->

## Visão geral

`dsh-rep-mcp` é um servidor Model Context Protocol (MCP) independente e somente leitura para registros de evidência de pesquisa REP v1. Ele expõe `rep_verify`, `rep_inspect` e `rep_list` sobre JSON-RPC delimitado por nova linha em `stdio`, permitindo que qualquer cliente compatível com MCP ou o painel MCP do DeepSeek Harness audite registros selados sem exigir um runtime DSH.

## Início rápido

Execute diretamente via `npx` ou registre na configuração do seu cliente MCP:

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

Uma vez conectado, chame `rep_list` em um diretório `.research-rep/records`, `rep_inspect` em um arquivo `.rep.json` e `rep_verify` para recalcular seu selo de manifesto e hashes.

## Recursos principais

- **Verificação criptográfica de selo e hash (`rep_verify`)**: Recalcula o selo do manifesto e o hash SHA-256 do arquivo usando o mesmo motor `verifyRecordFile` do `dsh-rep-verify`, verifica objetos de snapshot quando `objectsDir` é fornecido e valida citações de âncora.
- **Inspeção de afirmações e evidências (`rep_inspect`)**: Retorna o ID do registro, contagens de evidências/afirmações, resumo do manifesto e o veredito de cada afirmação (`verified`, `insufficient`, `disproven`, `contradicted`).
- **Descoberta de diretórios (`rep_list`)**: Verifica um diretório-alvo (padrão `.`) em busca de registros `*.rep.json` (limitado a 200 entradas) com IDs e contagens resumidas.

## Como funciona

![dsh-rep-mcp workflow diagram](docs/assets/dsh-rep-mcp-flow-v5-light.svg)

Uma requisição JSON-RPC delimitada por nova linha chega via `stdio`; `tools/call` despacha para `verifyRecordFile` de `dsh-research-core`, retornando `{ ok, issues[] }` para `rep_verify` ou metadados estruturados para `rep_inspect` e `rep_list`. Bytes de snapshot são marcados como `not_checked` a menos que `objectsDir` seja passado.

## Comandos, ferramentas e interface

- `dsh-rep-mcp` (binário CLI) — Inicia o servidor MCP stdio (`./lib/bin.js`).
- `rep_verify` — Verifica selo do manifesto, hash do arquivo, citações de âncora e snapshots opcionais de `objectsDir`.
- `rep_inspect` — Resume metadados do registro e lista todos os vereditos de afirmações.
- `rep_list` — Lista até 200 arquivos `*.rep.json` em um diretório.

## Configuração

`dsh-rep-mcp` não requer arquivo de configuração e recebe argumentos de ferramenta por chamada (`path`, `objectsDir`, `dir`). Consulte [docs/configuration.md](docs/configuration.md) para os esquemas completos das ferramentas e configuração de clientes MCP.

## Limites de segurança, permissões e limitações conhecidas

- **Estritamente somente leitura**: Zero caminhos de escrita, zero acesso à rede e zero telemetria.
- **Escopo de verificação de snapshots**: Os hashes de payload de snapshots só são verificados quando `objectsDir` é fornecido explicitamente; caso contrário são relatados como `not_checked`.
- **Limite de listagem**: `rep_list` limita os resultados a 200 arquivos `*.rep.json` por chamada.

## Compatibilidade

- **Node.js**: `>=24.9.0 <25 || >=26.13.1` (somente ESM).
- **Clientes MCP**: Qualquer cliente compatível com JSON-RPC delimitado por nova linha sobre `stdio`, incluindo DeepSeek Harness (`>=0.4.0-rc.1 <0.5.0-0`) via `dsh-mcp-panel`.
- **Dependência de execução**: `dsh-research-core`.

## Extensões e uso avançado

- Use em pipelines de CI ou IDEs externas para verificar independentemente artefatos `.rep.json` produzidos por `dsh-research-pack` ou `dsh-research-report`.
- Combine com `dsh-mcp-panel` dentro do DeepSeek Harness para expor a verificação REP ao lado de outros servidores MCP locais.

## Perguntas frequentes

- **O `dsh-rep-mcp` exige que o DeepSeek Harness esteja instalado?** Não. É um servidor MCP stdio independente em Node.js que depende apenas de `dsh-research-core`.
- **Por que `rep_verify` relata `not_checked` para um snapshot?** Porque `objectsDir` foi omitido; passe o caminho para o diretório `objects/` do REP para verificar os bytes brutos do snapshot.

## Ecossistema e interoperabilidade

Parte da família de plugins PerryLink para DeepSeek Harness. Navegue pelo catálogo completo em [docs/family.md](docs/family.md).

## Desenvolvimento e licença

```sh
pnpm run check
```

Licenciado sob [Apache-2.0](LICENSE). Política de segurança em [SECURITY.md](SECURITY.md).

<!-- automd:footer -->
© PerryLink contributors · Apache-2.0
<!-- /automd:footer -->

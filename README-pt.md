<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-rep-mcp-hero-en-dark.webp">
  <img src="docs/assets/dsh-rep-mcp-hero-en-light.webp" width="100%" alt="dsh-rep-mcp: um registro REP v1 selado verificado via MCP sobre stdio — o selo do manifesto é recalculado como ok, o hash do arquivo é 6163d00e…, um snapshot de 424 bytes é informado como not_checked sem objectsDir, e à direita aparecem os três veredictos verified / insufficient / disproven">
</picture>

# dsh-rep-mcp

**Verifique um registro REP selado a partir de qualquer cliente MCP — sem o harness.**

*`rep_verify` recalcula o selo do manifesto e o arquivo, `rep_inspect` lista o veredicto de cada claim e `rep_list` varre um diretório: três ferramentas somente leitura sobre JSON-RPC delimitado por linhas em stdio. Sem rede, sem caminho de escrita e sem runtime do DSH.*

Última verificação: DeepSeek Harness `dsh-v0.3.0-rc.1` (2026-12-12).

[English](README.md) · [简体中文](README-zh.md) · [Español](README-es.md) · [Português](README-pt.md) · [हिन्दी](README-hi.md)

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Node](https://img.shields.io/badge/node-%5E22.19%20%7C%7C%20%3E%3D24.9-brightgreen.svg)]()

</div>

---

## Ferramentas

| Ferramenta | Entrada | Saída |
|---|---|---|
| `rep_verify` | `path`, `objectsDir` opcional | selo do manifesto, hash do arquivo, verificações de snapshots, verificações de citações de âncora, problemas |
| `rep_inspect` | `path` | id do registro, contagens, resumo do manifesto, veredicto de cada claim |
| `rep_list` | `dir` (padrão `.`) | arquivos `*.rep.json` (limite 200) com id/contagens |

As três são somente leitura. Não há acesso à rede nem caminho de escrita.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-rep-mcp-flow-v5-dark.svg">
  <img src="docs/assets/dsh-rep-mcp-flow-v5-light.svg" width="100%" alt="dsh-rep-mcp estrutura: uma requisição JSON-RPC delimitada por linhas chega por stdio, tools/call a despacha para o mesmo verifyRecordFile que a CLI dsh-rep-verify usa, que recalcula o selo do manifesto, os hashes de arquivo e objeto e as citações de âncora, e devolve ok e issues[]; rep_inspect e rep_list também são somente leitura">
</picture>

*Estrutura: transporte → verificação → relatório; `ok` e `issues[]` são o resultado, e os bytes dos snapshots ficam em `not_checked` a menos que `objectsDir` seja fornecido. Os rótulos do diagrama são os nomes reais das ferramentas e dos campos, então a mesma imagem serve aos cinco idiomas.*

## Execução

```sh
# a partir de um checkout
node lib/bin.js

# ou do npm (após a publicação)
npx -y dsh-rep-mcp
```

O transporte é MCP sobre stdio: uma mensagem JSON-RPC por linha.

## Uso a partir do DSH

O painel MCP do DSH aceita qualquer servidor stdio. Adicione:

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

Depois peça ao agente para executar `rep_verify` no relatório que ele acabou de produzir. O mesmo servidor funciona em qualquer outro cliente MCP (editor, aplicativo de desktop, wrapper de CI).

## Exemplo

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"rep_verify","arguments":{"path":"report.rep.json","objectsDir":".research-rep/objects"}}}
```

`rep_verify` sem `objectsDir` ainda verifica o selo do manifesto e as citações de âncora; os bytes dos snapshots são informados como não verificados.

## O que ele não faz

- **Não escreve, não sela e não conserta.** Verifica e informa.
- **Sem rede.** Sem Crossref, sem Zotero, sem telemetria.
- **Sem verificação semântica.** O suporte de claims é tarefa do `dsh-claim-check`; este servidor informa o que o registro diz.
- **Sem linha de plugin do DSH.** É um servidor MCP padrão; o DSH o consome pelo painel MCP.

## Desenvolvimento

![dsh-rep-mcp autoverificação: build limpo e, em seguida, vitest verificando o selo da fixture selada incluída no repositório e o loop stdio, e a verificação do pacote confirmando as três ferramentas somente leitura](docs/assets/dsh-rep-mcp-demo.gif)

*Mockup ilustrativo: quadros renderizados a partir da saída real do comando; não é uma captura de tela.*

*Animado: os próprios portões do repositório após `pnpm install --ignore-scripts && pnpm run build`: `pnpm test --reporter=verbose` e `pnpm run verify:package` (reexecutado em 2026-11-21). O teste do selo passa `test/fixtures/valid-sealed.rep.json` pelo mesmo handler que o servidor MCP expõe.*

```sh
pnpm install
pnpm run check:lockfile
pnpm run typecheck
pnpm test
pnpm run build
pnpm run verify:package
```

O lockfile é commitado exatamente como `pnpm install --lockfile-only` o escreve (dois documentos: o documento do próprio gerenciador de pacotes do pnpm e depois o documento do projeto), então uma instalação local não o reescreve. `pnpm run check:lockfile` falha quando o lockfile se desvia do `package.json` ou perde essa forma.

Os testes conduzem o handler diretamente e também exercitam o loop stdio delimitado por linhas; a fixture é um registro REP selado do `dsh-research-core`.

## Licença

Apache-2.0. Veja [LICENSE](LICENSE).

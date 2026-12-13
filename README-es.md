<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-rep-mcp-hero-en-dark.webp">
  <img src="docs/assets/dsh-rep-mcp-hero-en-light.webp" width="100%" alt="dsh-rep-mcp: un registro REP v1 sellado comprobado por MCP sobre stdio — el sello del manifiesto se recalcula como ok, el hash del archivo es 6163d00e…, una instantánea de 424 bytes se informa como not_checked sin objectsDir, y a la derecha aparecen los tres veredictos verified / insufficient / disproven">
</picture>

# dsh-rep-mcp

**Verifica un registro REP sellado desde cualquier cliente MCP — sin el harness.**

*`rep_verify` recalcula el sello del manifiesto y el archivo, `rep_inspect` enumera el veredicto de cada claim y `rep_list` explora un directorio: tres herramientas de solo lectura sobre JSON-RPC delimitado por líneas en stdio. Sin red, sin ruta de escritura y sin runtime de DSH.*

Última verificación: DeepSeek Harness `dsh-v0.3.0-rc.1` (2026-12-12).

[English](README.md) · [简体中文](README-zh.md) · [Español](README-es.md) · [Português](README-pt.md) · [हिन्दी](README-hi.md)

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Node](https://img.shields.io/badge/node-%5E22.19%20%7C%7C%20%3E%3D24.9-brightgreen.svg)]()

</div>

---

## Herramientas

| Herramienta | Entrada | Salida |
|---|---|---|
| `rep_verify` | `path`, `objectsDir` opcional | sello del manifiesto, hash del archivo, comprobaciones de instantáneas, comprobaciones de citas de anclaje, problemas |
| `rep_inspect` | `path` | id del registro, recuentos, resumen del manifiesto, veredicto de cada claim |
| `rep_list` | `dir` (por defecto `.`) | archivos `*.rep.json` (límite 200) con id/recuentos |

Las tres son de solo lectura. No hay acceso a la red ni ruta de escritura.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-rep-mcp-flow-v5-dark.svg">
  <img src="docs/assets/dsh-rep-mcp-flow-v5-light.svg" width="100%" alt="dsh-rep-mcp estructura: una petición JSON-RPC delimitada por líneas llega por stdio, tools/call la despacha al mismo verifyRecordFile que usa la CLI dsh-rep-verify, que recalcula el sello del manifiesto, los hashes de archivo y objeto y las citas de anclaje, y devuelve ok e issues[]; rep_inspect y rep_list también son de solo lectura">
</picture>

*Estructura: transporte → verificación → informe; `ok` e `issues[]` son el resultado, y los bytes de las instantáneas quedan en `not_checked` salvo que se proporcione `objectsDir`. Las etiquetas del diagrama son los nombres reales de las herramientas y de los campos, así que la misma imagen sirve para los cinco idiomas.*

## Ejecución

```sh
# desde un checkout
node lib/bin.js

# o desde npm (tras publicarse)
npx -y dsh-rep-mcp
```

El transporte es MCP sobre stdio: un mensaje JSON-RPC por línea.

## Uso desde DSH

El panel MCP de DSH acepta cualquier servidor stdio. Añade:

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

Después pide al agente que ejecute `rep_verify` sobre el informe que acaba de producir. El mismo servidor funciona en cualquier otro cliente MCP (editor, aplicación de escritorio, envoltorio de CI).

## Ejemplo

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"rep_verify","arguments":{"path":"report.rep.json","objectsDir":".research-rep/objects"}}}
```

`rep_verify` sin `objectsDir` sigue comprobando el sello del manifiesto y las citas de anclaje; los bytes de las instantáneas se informan como no comprobados.

## Lo que no hace

- **No escribe, no sella y no repara.** Verifica e informa.
- **Sin red.** Sin Crossref, sin Zotero, sin telemetría.
- **Sin comprobación semántica.** El soporte de claims es cosa de `dsh-claim-check`; este servidor informa de lo que dice el registro.
- **Sin fila de plugin de DSH.** Es un servidor MCP estándar; DSH lo consume a través del panel MCP.

## Desarrollo

![dsh-rep-mcp autocomprobación: compilación limpia y después vitest verificando el sello de la fixture sellada incluida en el repositorio y el bucle stdio, y la comprobación del paquete confirmando las tres herramientas de solo lectura](docs/assets/dsh-rep-mcp-demo.gif)

*Mockup ilustrativo: fotogramas renderizados a partir de la salida real del comando; no es una captura de pantalla.*

*Animado: las propias puertas del repositorio tras `pnpm install --ignore-scripts && pnpm run build`: `pnpm test --reporter=verbose` y `pnpm run verify:package` (reejecutado el 2026-11-21). La prueba del sello pasa `test/fixtures/valid-sealed.rep.json` por el mismo handler que expone el servidor MCP.*

```sh
pnpm install
pnpm run check:lockfile
pnpm run typecheck
pnpm test
pnpm run build
pnpm run verify:package
```

El lockfile se confirma exactamente como lo escribe `pnpm install --lockfile-only` (dos documentos: el documento del propio gestor de paquetes de pnpm y después el documento del proyecto), de modo que una instalación local no lo reescribe. `pnpm run check:lockfile` falla cuando el lockfile se desvía de `package.json` o pierde esa forma.

Las pruebas conducen el handler directamente y también ejercitan el bucle stdio delimitado por líneas; la fixture es un registro REP sellado de `dsh-research-core`.

## Licencia

Apache-2.0. Véase [LICENSE](LICENSE).

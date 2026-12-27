# dsh-rep-mcp

[English](README-en.md) | [简体中文](README-zh.md) | Español

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE) [![Node](https://img.shields.io/badge/node-%5E22.19%20%7C%7C%20%3E%3D24.9-brightgreen.svg)](package.json)

<!-- automd:compat -->
Verified on DeepSeek Harness `dsh-v0.4.0-rc.1` · Node `>=24.9.0 <25 || >=26.13.1` · Standalone stdio MCP server · Read-only
<!-- /automd:compat -->

<!-- automd:npm-downloads -->
> Descargas acumuladas en npm: **702** (2026-11-10 a 2026-12-21, [API oficial](https://api.npmjs.org/downloads/point/2026-11-10:2026-12-21/dsh-rep-mcp); conteo bruto de npm incl. CI/espejos/bots)
<!-- /automd:npm-downloads -->

## Descripción general

`dsh-rep-mcp` es un servidor Model Context Protocol (MCP) independiente y de solo lectura para registros de evidencia de investigación REP v1. Expone `rep_verify`, `rep_inspect` y `rep_list` mediante JSON-RPC delimitado por saltos de línea en `stdio`, permitiendo a cualquier cliente compatible con MCP o al panel MCP de DeepSeek Harness auditar registros sellados sin requerir un entorno de ejecución DSH.

## Inicio rápido

Ejecútalo directamente mediante `npx` o regístralo en la configuración de tu cliente MCP:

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

Una vez conectado, llama a `rep_list` en un directorio `.research-rep/records`, a `rep_inspect` en un archivo `.rep.json` y a `rep_verify` para recalcular su sello de manifiesto y sus hashes.

## Capacidades principales

- **Verificación criptográfica de sello y hash (`rep_verify`)**: Recalcula el sello del manifiesto y el hash SHA-256 del archivo usando el mismo motor `verifyRecordFile` que `dsh-rep-verify`, comprueba los objetos de instantánea cuando se proporciona `objectsDir` y verifica las citas de anclaje.
- **Inspección de afirmaciones y evidencias (`rep_inspect`)**: Devuelve el ID del registro, los recuentos de evidencias/afirmaciones, el resumen del manifiesto y el veredicto de cada afirmación (`verified`, `insufficient`, `disproven`, `contradicted`).
- **Descubrimiento de directorios (`rep_list`)**: Escanea un directorio objetivo (por defecto `.`) en busca de registros `*.rep.json` (con límite de 200 entradas) con IDs y recuentos resumidos.

## Cómo funciona

![dsh-rep-mcp workflow diagram](docs/assets/dsh-rep-mcp-flow-v5-light.svg)

Una solicitud JSON-RPC delimitada por saltos de línea llega por `stdio`; `tools/call` despacha a `verifyRecordFile` de `dsh-research-core`, devolviendo `{ ok, issues[] }` para `rep_verify` o metadatos estructurados para `rep_inspect` y `rep_list`. Los bytes de instantánea se marcan como `not_checked` salvo que se pase `objectsDir`.

## Comandos, herramientas e interfaz

- `dsh-rep-mcp` (binario CLI) — Inicia el servidor MCP sobre stdio (`./lib/bin.js`).
- `rep_verify` — Verifica el sello del manifiesto, el hash del archivo, las citas de anclaje y las instantáneas opcionales de `objectsDir`.
- `rep_inspect` — Resume los metadatos del registro y lista todos los veredictos de afirmaciones.
- `rep_list` — Lista hasta 200 archivos `*.rep.json` en un directorio.

## Configuración

`dsh-rep-mcp` no requiere archivo de configuración y acepta argumentos de herramienta en cada llamada (`path`, `objectsDir`, `dir`). Consulta [docs/configuration.md](docs/configuration.md) para los esquemas completos de herramientas y la configuración del cliente MCP.

## Límites de seguridad, permisos y limitaciones conocidas

- **Estrictamente de solo lectura**: Cero rutas de escritura, cero acceso a red y cero telemetría.
- **Alcance de verificación de instantáneas**: Los hashes de carga útil de instantáneas solo se verifican cuando `objectsDir` se proporciona explícitamente; de lo contrario se informan como `not_checked`.
- **Límite de listado**: `rep_list` limita los resultados a 200 archivos `*.rep.json` por llamada.

## Compatibilidad

- **Node.js**: `>=24.9.0 <25 || >=26.13.1` (solo ESM).
- **Clientes MCP**: Cualquier cliente que admita JSON-RPC delimitado por saltos de línea sobre `stdio`, incluido DeepSeek Harness (`>=0.4.0-rc.1 <0.5.0-0`) mediante `dsh-mcp-panel`.
- **Dependencia de ejecución**: `dsh-research-core`.

## Extensiones y uso avanzado

- Úsalo en pipelines de CI o IDEs externos para verificar de forma independiente los artefactos `.rep.json` producidos por `dsh-research-pack` o `dsh-research-report`.
- Combínalo con `dsh-mcp-panel` dentro de DeepSeek Harness para exponer la verificación REP junto con otros servidores MCP locales.

## Preguntas frecuentes

- **¿Requiere `dsh-rep-mcp` tener instalado DeepSeek Harness?** No. Es un servidor MCP independiente en Node.js sobre stdio que solo depende de `dsh-research-core`.
- **¿Por qué `rep_verify` informa `not_checked` para una instantánea?** Porque se omitió `objectsDir`; pasa la ruta al directorio `objects/` de REP para verificar los bytes sin procesar de la instantánea.

## Ecosistema e interoperabilidad

Parte de la familia de complementos PerryLink para DeepSeek Harness. Explora el catálogo completo en [docs/family.md](docs/family.md).

## Desarrollo y licencia

```sh
pnpm run check
```

Licenciado bajo [Apache-2.0](LICENSE). Política de seguridad en [SECURITY.md](SECURITY.md).

<!-- automd:footer -->
© PerryLink contributors · Apache-2.0
<!-- /automd:footer -->

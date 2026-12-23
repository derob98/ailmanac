# Configuración de MCP y andamiajes de servidor

> Source: https://derob98.github.io/ailmanac/es/docs/templates/mcp-config · AILmanac (CC BY 4.0) · last verified 2026-12-08

.mcp.json más plantillas mínimas de servidor stdio y remoto.

<LevelBadge level="intermediate" />

<VerifyNote lastVerified="2026-12-08" source="https://modelcontextprotocol.io">
Las claves de configuración de MCP y las API de los SDK evolucionan — confírmalas con la documentación oficial de MCP y la [documentación de MCP de Claude Code](https://code.claude.com/docs/en/mcp). Qué servidores de referencia siguen mantenidos también cambia; el conjunto archivado de abajo se comprobó con el registro de npm y con [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers).
</VerifyNote>

Plantillas listas para copiar y conectar Claude a herramientas mediante [MCP](/docs/claude-code/mcp). Recórtalas a lo que necesites.

## `.mcp.json` — declarar servidores (compartido por el proyecto)

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/dir"]
    },
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"]
    },
    "private-api": {
      "type": "http",
      "url": "https://api.internal.example.com/mcp",
      "headers": { "Authorization": "Bearer ${INTERNAL_MCP_TOKEN}" }
    }
  }
}
```

Una entrada remota necesita un `"type"` explícito. Claude Code lee una entrada con `url` pero sin `type` como un servidor stdio, la omite y te indica que añadas `"type": "http"` (o `"sse"` / `"ws"`).

:::warning[Mantén los secretos fuera del archivo]
Haz referencia a variables de entorno (`${INTERNAL_MCP_TOKEN}`) — no escribas los tokens a mano en un archivo que se sube al repositorio.
:::

:::warning[La mayoría de los antiguos servidores de referencia están archivados]
Los paquetes `@modelcontextprotocol/server-*` que la gente sigue copiando para **GitHub, PostgreSQL, Slack y Puppeteer** llevan ahora un aviso de obsolescencia de npm que dice *«Archived and unmaintained; no security guarantees»* y viven en [modelcontextprotocol/servers-archived](https://github.com/modelcontextprotocol/servers-archived). Solo unos pocos siguen siendo servidores de referencia mantenidos — entre los de TypeScript, `server-filesystem`, `server-memory`, `server-everything` y `server-sequential-thinking`.

Prefiere el servidor del propio proveedor cuando exista: GitHub ofrece [`api.githubcopilot.com/mcp/`](https://github.com/github/github-mcp-server), y el control del navegador se ha trasladado a [`@playwright/mcp`](/docs/api/playwright-mcp-deep-guide). Para PostgreSQL y Slack no hay un reemplazo oficial — elige un servidor de la comunidad que esté mantenido y [revísalo primero](/docs/security/reviewing-third-party-code).
:::

## Servidor stdio mínimo (TypeScript)

Un servidor diminuto que expone una sola herramienta. Adapta el manejador a tus datos.

```ts
import { McpServer } from "@modelcontextprotocol/server";
import { serveStdio } from "@modelcontextprotocol/server/stdio";
import { z } from "zod";

// serveStdio calls this whenever it needs an instance, so return a fresh server each time.
function createServer() {
  const server = new McpServer({ name: "echo", version: "1.0.0" });

  server.registerTool(
    "echo",
    {
      description: "Echo back the provided text",
      inputSchema: z.object({ text: z.string().describe("Text to echo back") }),
    },
    async ({ text }) => ({ content: [{ type: "text", text: `You said: ${text}` }] }),
  );

  return server;
}

serveStdio(createServer);
```

:::note[Cambio de nombre del paquete del SDK (SDK TS de MCP v2)]
`@modelcontextprotocol/sdk` se dividió en `@modelcontextprotocol/server` y `@modelcontextprotocol/client` en la v2. El paquete v1 aún recibe correcciones de errores; los proyectos nuevos deberían usar la v2. En la v2, sirve por stdio con `serveStdio(createServer)`: negocia la revisión del protocolo con cada cliente, mientras que la conexión antigua `server.connect(new StdioServerTransport())` solo atiende a clientes de la era 2025.
:::

## Servidor stdio mínimo (Python)

```python
from mcp.server import MCPServer

mcp = MCPServer("echo")

@mcp.tool()
def echo(text: str) -> str:
    """Echo the text back."""
    return f"You said: {text}"

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

## Antes de publicar un servidor

- **Mínimo privilegio** — solo los datos o acciones que necesita ([Securización de agentes](/docs/security/securing-agents)).
- **Valida las entradas**; devuelve los errores como resultados, no provoques caídas.
- **Revisa los servidores de terceros** antes de conectarlos ([Revisión de código de terceros](/docs/security/reviewing-third-party-code)).

## Siguiente

- [Servidores MCP en Claude Code](/docs/claude-code/mcp)
- [Construye y conecta tu primer servidor MCP](/docs/walkthroughs/first-mcp-server)
- [Recetas de hooks y settings.json](/docs/templates/hooks-settings)

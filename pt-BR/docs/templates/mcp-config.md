# Configuração de MCP e Esqueletos de Servidor

> Source: https://derob98.github.io/ailmanac/pt-BR/docs/templates/mcp-config · AILmanac (CC BY 4.0) · last verified 2026-12-08

.mcp.json mais starters mínimos de servidor stdio e remoto.

<LevelBadge level="intermediate" />

<VerifyNote lastVerified="2026-12-08" source="https://modelcontextprotocol.io">
As chaves de configuração do MCP e as APIs dos SDKs evoluem — confirme na documentação oficial do MCP e na [documentação de MCP do Claude Code](https://code.claude.com/docs/en/mcp). Quais servidores de referência ainda são mantidos também muda; o conjunto arquivado abaixo foi conferido no registro do npm e em [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers).
</VerifyNote>

Starters prontos para copiar e colar para conectar o Claude a ferramentas via [MCP](/docs/claude-code/mcp). Ajuste para o que você precisa.

## `.mcp.json` — declarar servidores (compartilhado no projeto)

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

Uma entrada remota precisa de um `"type"` explícito. O Claude Code lê uma entrada com `url` mas sem `type` como um servidor stdio, ignora-a e avisa para você adicionar `"type": "http"` (ou `"sse"` / `"ws"`).

:::warning[Mantenha segredos fora do arquivo]
Referencie variáveis de ambiente (`${INTERNAL_MCP_TOKEN}`) — não deixe tokens fixos em um arquivo versionado.
:::

:::warning[A maioria dos antigos servidores de referência está arquivada]
Os pacotes `@modelcontextprotocol/server-*` que muita gente ainda copia para **GitHub, PostgreSQL, Slack e Puppeteer** agora trazem um aviso de descontinuação do npm com o texto *“Archived and unmaintained; no security guarantees”* e ficam em [modelcontextprotocol/servers-archived](https://github.com/modelcontextprotocol/servers-archived). Só um punhado continua como servidor de referência mantido — entre os de TypeScript, `server-filesystem`, `server-memory`, `server-everything` e `server-sequential-thinking`.

Prefira o servidor do próprio fornecedor quando existir: o GitHub oferece [`api.githubcopilot.com/mcp/`](https://github.com/github/github-mcp-server), e o controle do navegador passou para o [`@playwright/mcp`](/docs/api/playwright-mcp-deep-guide). Para PostgreSQL e Slack não há substituto oficial — escolha um servidor da comunidade que seja mantido e [revise-o primeiro](/docs/security/reviewing-third-party-code).
:::

## Servidor stdio mínimo (TypeScript)

Um servidor minúsculo que expõe uma única ferramenta. Adapte o handler aos seus dados.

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

:::note[Renomeação do pacote do SDK (SDK TS do MCP v2)]
O `@modelcontextprotocol/sdk` foi dividido em `@modelcontextprotocol/server` e `@modelcontextprotocol/client` na v2. O pacote v1 ainda recebe correções de bugs; projetos novos devem usar a v2. Na v2, sirva via stdio com `serveStdio(createServer)`: ele negocia a revisão do protocolo para cada cliente, enquanto a ligação antiga `server.connect(new StdioServerTransport())` atende apenas clientes da era 2025.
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

## Antes de publicar um servidor

- **Privilégio mínimo** — apenas os dados/ações de que ele precisa ([Protegendo Agentes](/docs/security/securing-agents)).
- **Valide as entradas**; retorne erros como resultados, não trave.
- **Revise servidores de terceiros** antes de conectá-los ([Revisando Código de Terceiros](/docs/security/reviewing-third-party-code)).

## A seguir

- [Servidores MCP no Claude Code](/docs/claude-code/mcp)
- [Construa e Conecte Seu Primeiro Servidor MCP](/docs/walkthroughs/first-mcp-server)
- [Receitas de Hooks e settings.json](/docs/templates/hooks-settings)

# Conecta Claude a herramientas y agentes locales con MCP

> Source: https://derob98.github.io/ailmanac/es/docs/models/claude-mcp-local-tools · AILmanac (CC BY 4.0) · last verified 2026-12-08

El Model Context Protocol permite a Claude orquestar herramientas, datos y agentes que se ejecutan de forma privada en tu propia máquina — la sinergia Claude-como-cerebro, capacidades-locales. Añade o construye un servidor MCP local.

<LevelBadge level="intermediate" />

Quieres que Claude sea el **cerebro** y que tu máquina aporte las **manos** — leer tus archivos, consultar tu base de datos, ejecutar tu script, incluso llamar a un modelo local o a un agente local, todo sin que tus datos salgan del portátil. Esa sinergia ya tiene un estándar: el **Model Context Protocol (MCP)**. En una sola frase: MCP es un estándar abierto que permite a un cliente de IA llamar a herramientas y datos externos a través de pequeños programas llamados **servidores MCP** — y esos servidores pueden ejecutarse de forma privada, localmente, en tu propia máquina. Esta página muestra qué es MCP, cómo encaja la arquitectura local, cómo **añadir** un servidor local a Claude y cómo **construir** uno propio, minúsculo.

<Callout type="objectives" items={[
  "Explicar MCP en una frase — un estándar abierto para que un cliente de IA pueda llamar a herramientas y datos externos a través de servidores MCP",
  "Ver la arquitectura local: un cliente MCP (Claude Code / Claude Desktop) hablando con un servidor MCP local por stdio",
  "Entender por qué ESTA es la sinergia Claude-como-cerebro + capacidades-locales que quieres",
  "Añadir un servidor MCP local a Claude con un solo comando",
  "Construir un servidor MCP minúsculo que exponga una herramienta",
  "Conocer el límite de confianza — los servidores MCP actúan con TUS privilegios, así que instala solo lo que confíes",
]} />

## Qué es MCP (en una sola frase)

**MCP es un estándar abierto para conectar aplicaciones de IA con sistemas externos.** Un cliente de IA (como Claude) habla un protocolo; cualquier **servidor MCP** que lo hable puede conectarse y ofrecer al cliente nuevas capacidades. La analogía oficial es un **puerto USB-C para la IA**: en lugar de una integración a medida por herramienta, construyes hacia un único conector y funciona en todas partes.

Anthropic introdujo y liberó MCP como código abierto, y desde el primer día venía con **soporte para servidores MCP locales** para que Claude pudiera conectarse a sistemas internos y conjuntos de datos que se ejecutan en tu propia máquina.

<VerifyNote lastVerified="2026-12-08" source="https://modelcontextprotocol.io/">
Las cifras de adopción, la fecha de revisión de la especificación, la gobernanza (la administración de MCP) y la lista exacta de clientes que soportan MCP cambian con frecuencia. Trata cualquier cifra concreta como perecedera y confírmala en <a href="https://modelcontextprotocol.io/">modelcontextprotocol.io</a> y en el anuncio de Anthropic. Los hechos duraderos — MCP es un estándar abierto, cliente ↔ servidor, los servidores pueden ejecutarse localmente, ampliamente adoptado entre clientes — son estables.
</VerifyNote>

Un servidor MCP puede exponer tres tipos de cosas al cliente:

- **Herramientas (Tools)** — acciones que el modelo puede invocar (leer un archivo, ejecutar una consulta, llamar a una API). Tiene la misma forma que el [uso de herramientas](/docs/api/tool-use) nativo del modelo: una capacidad con nombre y entradas tipadas.
- **Recursos (Resources)** — datos que el cliente puede leer (archivos, registros, documentos).
- **Prompts** — plantillas de prompt reutilizables y parametrizadas que el servidor ofrece.

Para esta página lo destacado son las **herramientas**: un servidor MCP local es la forma de entregarle a Claude una nueva capacidad privada.

## Por qué esta es la sinergia que quieres

Lo que la gente quiere decir con "Claude como cerebro, mi ordenador como cuerpo" es exactamente la división cliente/servidor de MCP:

- **Claude es el orquestador.** Lee tu objetivo, decide qué herramienta llamar, la llama, lee el resultado y decide el siguiente paso.
- **Los servidores MCP locales son las capacidades.** Cada uno es un pequeño programa que *tú* ejecutas en *tu* máquina: un servidor de sistema de archivos, un servidor de base de datos, un envoltorio alrededor de un script local, incluso un servidor que llama a un [modelo local](/docs/models/local-ai-agents) o delega el trabajo a un agente local.

Como el servidor se ejecuta localmente y Claude le habla a través de la entrada/salida estándar de tu propia máquina, **tus datos y acciones permanecen en tu hardware** — el modelo orquesta, pero las lecturas de archivos, el SQL y la ejecución de scripts ocurren localmente. Esa es la versión que preserva la privacidad del trabajo agéntico: el cerebro en la nube (o también local), las manos estrictamente en tu equipo.

Y como MCP es **un único estándar abierto adoptado por muchos clientes**, un servidor que construyas no queda atado a una sola aplicación. El mismo servidor local que conectas a [Claude Code](/docs/claude-code/what-is-claude-code) puede ser usado por otros clientes que hablen MCP — constrúyelo una vez, reutilízalo en todas partes.

## La arquitectura local

La imagen útil más pequeña tiene dos partes y un canal:

- **Cliente MCP (host).** La aplicación de IA — por ejemplo [Claude Code](/docs/claude-code/what-is-claude-code) o Claude Desktop. Contiene el modelo y decide qué herramientas llamar.
- **Servidor MCP.** Un proceso separado que anuncia herramientas/recursos/prompts y los ejecuta cuando se le pide.
- **Transporte.** Para servidores locales, el cliente lanza el servidor como un subproceso y se comunican por **stdio** (entrada/salida estándar) usando mensajes JSON-RPC. Sin red, sin puerto — solo una tubería local entre dos procesos de tu máquina. (También existen servidores remotos, sobre HTTP; esta página trata el caso local, por stdio.)

```
┌─────────────────────────┐         stdio (JSON-RPC)        ┌──────────────────────────┐
│  MCP CLIENT / HOST       │ ──── launches as subprocess ──▶ │  LOCAL MCP SERVER         │
│  Claude Code / Desktop   │ ◀── tools/resources/prompts ─── │  filesystem · db · script │
│  (the model = the brain) │                                 │  · local model / agent    │
└─────────────────────────┘                                  └──────────────────────────┘
                                                              runs on YOUR machine, YOUR data
```

El modelo nunca toca tu disco directamente — le pide al servidor local, y el servidor (ejecutándose con tus permisos) hace el trabajo y devuelve un resultado.

## Añade un servidor MCP local a Claude

La vía más rápida es el comando `claude mcp add` de Claude Code, que registra un servidor que el cliente lanzará por stdio. La forma general es un nombre, seguido del comando que arranca el servidor.

<Steps items={[
  {title: "Elige un servidor en el que confíes", body: "Empieza con un servidor de referencia oficial (por ejemplo, el servidor de sistema de archivos) para que el comportamiento sea conocido. El grupo directivo (steering group) de MCP mantiene un pequeño conjunto de servidores MCP de referencia que puedes ejecutar localmente — filesystem, git, memory, fetch, time y algunos más."},
  {title: "Regístralo con el cliente", body: "Usa `claude mcp add <name> -- <command...>`. La parte después de `--` es exactamente el comando que Claude Code ejecutará para lanzar el servidor como un subproceso local; le habla por stdio."},
  {title: "Confirma que se cargó", body: "Ejecuta `claude mcp list` para ver los servidores registrados, luego inicia una sesión y pregúntale a Claude qué herramientas tiene ahora. Las herramientas del servidor deberían aparecer como capacidades invocables."},
  {title: "Úsalo en una tarea", body: "Dale a Claude un objetivo que necesite la nueva capacidad (\"lee los archivos bajo ./notes y resúmelos\"). Claude llama a las herramientas del servidor; el trabajo ocurre localmente."},
]} />

Un `claude mcp add` mínimo para un servidor local de sistema de archivos (todo lo que va después de `--` es el comando de lanzamiento):

<PromptCard title="Añadir un servidor MCP local de sistema de archivos a Claude Code">{`claude mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /path/to/allowed/dir`}</PromptCard>

Si prefieres editar la configuración directamente, un servidor stdio se declara con el comando que lo lanza. La forma es así:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/dir"]
    }
  }
}
```

<VerifyNote lastVerified="2026-12-08" source="https://modelcontextprotocol.io/">
Los subcomandos exactos de `claude mcp`, los ámbitos de configuración, la ubicación del archivo de configuración y los nombres precisos de los paquetes de los servidores de referencia evolucionan. Confirma la sintaxis actual en la <a href="/docs/claude-code/mcp">guía de MCP de Claude Code</a> y en el repositorio de servidores de referencia antes de depender de un flag o nombre de paquete concreto.
</VerifyNote>

## Construye un servidor MCP minúsculo

Un servidor es simplemente un programa que usa un SDK de MCP, declara una herramienta y la sirve por stdio. Aquí está la idea completa en TypeScript con el SDK v2 (`@modelcontextprotocol/server`) — una herramienta que suma dos números (cambia el cuerpo por "ejecuta mi script", "consulta mi BD", "llama a mi modelo local"):

```bash
npm install @modelcontextprotocol/server zod
```

```ts
import { McpServer } from "@modelcontextprotocol/server";
import { serveStdio } from "@modelcontextprotocol/server/stdio";
import { z } from "zod";

// serveStdio may build more than one instance, so return a fresh server each call.
function createServer() {
  const server = new McpServer({ name: "my-local-tools", version: "0.1.0" });

  // Declare ONE tool. Inputs are typed; the body runs locally with your privileges.
  server.registerTool(
    "add",
    {
      description: "Add two numbers",
      inputSchema: z.object({ a: z.number(), b: z.number() }),
    },
    async ({ a, b }) => ({
      content: [{ type: "text", text: String(a + b) }],
    }),
  );

  return server;
}

// Talk to the client over stdio — this is what makes it a LOCAL server.
serveStdio(createServer);
```

`serveStdio` negocia la revisión del protocolo con cada cliente, de modo que el servidor responde tanto a los clientes actuales (2026-07-28) como a los más antiguos. El patrón v1 `server.connect(new StdioServerTransport())` sigue compilando, pero un servidor conectado así solo atiende a clientes de la época de 2025. Compila primero a JavaScript (`npx tsc`) y luego apunta Claude al archivo generado.

Regístralo con Claude exactamente igual que cualquier otro servidor stdio — apunta el comando de lanzamiento a tu archivo:

<PromptCard title="Añadir tu propio servidor local a Claude Code">{`claude mcp add my-local-tools -- node /abs/path/to/server.js`}</PromptCard>

Ese es el bucle completo: Claude (cerebro) ve una nueva herramienta, la llama cuando es relevante, y tu código (manos) se ejecuta localmente y devuelve el resultado. Como habla el mismo protocolo abierto, este servidor también funciona en otros clientes MCP sin cambios.

<Callout type="warning" items={["Los servidores MCP se ejecutan con tus privilegios y pueden tomar acciones reales — instala solo servidores en los que confíes y vigila la inyección de prompts a través de los resultados de las herramientas."]} />

## Comprueba lo aprendido

<Quiz title="Comprueba lo aprendido" questions={[{q: "En una frase, ¿qué es MCP?", options: ["Un nuevo modelo de Claude", "Un estándar abierto que permite a un cliente de IA llamar a herramientas y datos externos a través de servidores MCP", "Una base de datos solo en la nube para prompts"], answer: 1, explain: "MCP es un estándar abierto para que una aplicación de IA (el cliente) pueda conectarse a sistemas externos a través de servidores MCP que exponen herramientas, recursos y prompts."}, {q: "Para un servidor MCP LOCAL, ¿cómo le habla normalmente el cliente?", options: ["A través de un endpoint HTTPS público", "Lanzándolo como un subproceso e intercambiando JSON-RPC por stdio", "Subiendo tus archivos a Anthropic"], answer: 1, explain: "Un servidor local es lanzado por el cliente como un subproceso; se comunican por stdio (entrada/salida estándar) — sin red, los datos permanecen en tu máquina."}, {q: "¿Por qué construir un servidor MCP compensa en varias herramientas?", options: ["Porque cada cliente necesita su propio protocolo personalizado", "Porque MCP es un único estándar abierto adoptado por muchos clientes, así que un servidor que construyes funciona en todos", "Porque los servidores solo se ejecutan dentro de Claude Desktop"], answer: 1, explain: "MCP está ampliamente adoptado entre clientes. Construye un servidor una vez hacia el estándar abierto y múltiples clientes que hablen MCP podrán usarlo."}, {q: "¿Cuál es la razón principal para revisar un servidor antes de instalarlo?", options: ["Podría ser lento", "Los servidores MCP se ejecutan con tus privilegios y pueden tomar acciones reales, además los resultados de las herramientas pueden transportar inyección de prompts", "Los servidores cuestan dinero por llamada"], answer: 1, explain: "Un servidor MCP local se ejecuta con tus permisos y puede actuar en tu máquina; los servidores no confiables — o el contenido malicioso devuelto como resultado de una herramienta — son un riesgo real."}]} />

<Flashcards cards={[{front: "¿MCP, en una sola frase?", back: "Un estándar abierto para que un cliente de IA (Claude) pueda llamar a herramientas y datos externos a través de servidores MCP."}, {front: "¿Qué se ejecuta y dónde en la configuración local?", back: "El modelo/cerebro es el cliente MCP; la capacidad es un servidor MCP local — un pequeño programa en TU máquina que el cliente lanza y con el que habla por stdio."}, {front: "¿Qué puede exponer un servidor?", back: "Herramientas (acciones invocables), recursos (datos legibles) y prompts (plantillas reutilizables). Las herramientas son lo destacado para darle a Claude una nueva capacidad local."}, {front: "¿Por qué esta es la sinergia 'Claude-como-cerebro + manos-locales'?", back: "Claude orquesta; el servidor local hace las lecturas de archivos / SQL / script / llamadas a modelos locales en tu hardware, así que tus datos y acciones permanecen en tu máquina."}, {front: "¿Añadir un servidor local a Claude Code?", back: "claude mcp add <name> -- <comando para lanzar el servidor> — el comando después de -- se ejecuta como un subproceso local y se le habla por stdio."}, {front: "¿Construir uno — las tres piezas?", back: "Usa un SDK de MCP, registerTool(...) con un esquema de entrada tipado, y luego conecta un StdioServerTransport. El cuerpo de la herramienta es tu código local."}, {front: "¿Construir una vez, reutilizar dónde?", back: "En cualquier cliente que hable MCP — MCP está ampliamente adoptado, así que un servidor no queda atado a una sola aplicación."}, {front: "¿La regla de confianza?", back: "Los servidores se ejecutan con tus privilegios y pueden tomar acciones reales; instala solo los que confíes y ten cuidado con la inyección de prompts que llega a través de los resultados de las herramientas."}]} />

<Callout type="takeaways" items={["MCP es un estándar abierto para que un cliente de IA pueda llamar a herramientas y datos externos a través de servidores MCP — Anthropic lo introdujo con soporte para servidores locales desde el principio.", "La arquitectura local es simple: un cliente MCP (Claude Code / Desktop) lanza un servidor MCP local como subproceso y le habla por stdio — tus datos permanecen en tu máquina.", "Esta es la sinergia Claude-como-cerebro + capacidades-locales: Claude orquesta; los servidores locales (sistema de archivos, BD, un script, incluso un modelo o agente local) aportan las manos.", "Añade un servidor con un solo comando (claude mcp add ... -- <comando de lanzamiento>); construye uno con un SDK de MCP registrando una herramienta y conectando un transporte stdio.", "MCP está ampliamente adoptado, así que un servidor local que construyas funciona en muchos clientes — constrúyelo una vez, reutilízalo en todas partes.", "Los servidores actúan con tus privilegios: instala solo lo que confíes y trata los resultados de las herramientas como un posible vector de inyección de prompts."]} />

## Siguiente

- Usa MCP desde la terminal en el día a día → [Claude Code: MCP](/docs/claude-code/mcp)
- Qué es el orquestador → [Qué es Claude Code](/docs/claude-code/what-is-claude-code)
- La forma de llamada a herramientas que siguen las herramientas MCP → [Uso de herramientas](/docs/api/tool-use)
- Ejecuta el modelo o agente local que un servidor puede envolver → [Agentes de IA locales](/docs/models/local-ai-agents)

## Fuentes y lecturas adicionales

- [Model Context Protocol — sitio oficial](https://modelcontextprotocol.io/)
- [Arquitectura y conceptos de MCP](https://modelcontextprotocol.io/docs/learn/architecture)
- [Construye un servidor MCP (guía oficial)](https://modelcontextprotocol.io/docs/develop/build-server)
- [Presentación del Model Context Protocol — Anthropic](https://www.anthropic.com/news/model-context-protocol)
- [Servidores MCP de referencia (filesystem, git, fetch, …)](https://github.com/modelcontextprotocol/servers)
- [Model Context Protocol — Wikipedia (visión general y adopción)](https://en.wikipedia.org/wiki/Model_Context_Protocol)

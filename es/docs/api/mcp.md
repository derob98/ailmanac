# MCP y conexión a herramientas

> Source: https://derob98.github.io/ailmanac/es/docs/api/mcp · AILmanac (CC BY 4.0) · last verified 2026-11-30

Llama a servidores MCP remotos directamente desde la Messages API: la forma de la solicitud, listas de permitidos y de bloqueados, carga diferida y los límites que muerden en producción.

<LevelBadge level="advanced" />

El **Model Context Protocol (MCP)** es el estándar abierto para conectar la IA con herramientas y datos externos. En la API no necesitas ejecutar ningún cliente MCP: el **conector MCP** te permite nombrar un servidor remoto en tu solicitud y Claude llama a sus herramientas dentro del bucle de agente habitual. Dos campos de la solicitud sustituyen una capa de integración entera.

<Callout type="objectives" items={[
  "Cuándo el conector MCP gana a definir herramientas a mano, y cuándo no",
  "La forma exacta de la solicitud: mcp_servers para la conexión, mcp_toolset para la política",
  "Lista de permitidos, de bloqueados y configuración por herramienta, y cómo se combinan las tres capas",
  "Los bloques de respuesta que tienes que gestionar: mcp_tool_use y mcp_tool_result",
  "Los límites reales: solo HTTPS, solo herramientas, huecos de plataforma y sin cobertura ZDR",
]} />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/agents-and-tools/mcp-connector">
El conector está en beta y su cabecera sigue cambiando: `mcp-client-2025-11-20` funciona en todas las plataformas que tienen el conector, la más reciente `mcp-client-2026-09-15` añade el fijado de la lista de herramientas en dos de ellas, y `mcp-client-2025-04-04` está **obsoleta**. Los nombres de los campos, la disponibilidad por plataforma y el estado beta cambian: confírmalo en la página oficial y en [modelcontextprotocol.io](https://modelcontextprotocol.io) antes de publicar.
</VerifyNote>

:::info[El protocolo de base acaba de cambiar]
El propio MCP acaba de publicar su mayor revisión desde el lanzamiento — la **[especificación 2026-07-28](/docs/api/mcp-2026-07-28-stateless) sin estado** — y su primera extensión oficial, **[MCP Apps](/docs/api/mcp-apps-interactive-uis)**, que permite a un servidor entregar una interfaz HTML aislada en un sandbox que el cliente puede renderizar dentro de una llamada a herramienta. La forma de la solicitud del conector descrita en esta página no cambia; lo que se mueve son los *servidores* a los que te conectas.
:::

## MCP frente a herramientas definidas a mano

| | [Uso de herramientas](/docs/api/tool-use) (personalizado) | Conector MCP |
|---|---|---|
| Tú defines | El esquema de cada herramienta, y la ejecutas tú | Una conexión a un servidor que *publica* herramientas |
| Quién ejecuta la herramienta | Tu código, en tu bucle | El lado de Anthropic llama al servidor remoto |
| Ideal para | Unas pocas funciones a medida en tu aplicación | Reutilizar integraciones existentes (GitHub, bases de datos, navegadores, SaaS) |
| Autenticación | Tu código | Un token bearer de OAuth que aportas por servidor |

Coexisten. Define directamente las herramientas propias de tu aplicación e incorpora capacidades ya hechas vía MCP.

```mermaid
flowchart LR
  A[Your request] --> B["mcp_servers<br/>where + auth"]
  A --> C["tools: mcp_toolset<br/>which tools, how"]
  B --> D[Claude calls the server]
  C --> D
  D --> E["mcp_tool_use +<br/>mcp_tool_result blocks"]
```

## La forma de la solicitud

Son dos piezas, separadas a propósito: **`mcp_servers`** dice *dónde está el servidor y cómo autenticarse*; la entrada **`mcp_toolset`** del array `tools` dice *cuáles de sus herramientas estás dispuesto a exponer y cómo*.

<Steps items={[
  {title: "Envía la cabecera beta", body: "anthropic-beta: mcp-client-2025-11-20 — sin ella no se acepta el campo mcp_servers. En los SDK es la lista betas de una llamada beta.messages.create."},
  {title: "Declara el servidor en mcp_servers", body: "Dale type url, una url https y un name único. Añade authorization_token si el servidor exige OAuth: el flujo OAuth lo ejecutas tú y pasas el token de acceso resultante."},
  {title: "Añade el mcp_toolset correspondiente a tools", body: "Pon en mcp_server_name el nombre que acabas de usar. Sin más configuración, todas las herramientas de ese servidor quedan habilitadas con los valores por defecto."},
  {title: "Gestiona los nuevos bloques de respuesta", body: "La respuesta de Claude puede contener bloques de contenido mcp_tool_use y mcp_tool_result. Renderízalos o regístralos como los bloques de herramientas; no des por hecho que la respuesta es texto plano."},
]} />

<PromptCard title="Llamada mínima al conector MCP (cURL)">{`curl https://api.anthropic.com/v1/messages \\
  -H "Content-Type: application/json" \\
  -H "X-API-Key: $ANTHROPIC_API_KEY" \\
  -H "anthropic-version: 2023-06-01" \\
  -H "anthropic-beta: mcp-client-2025-11-20" \\
  -d '{
    "model": "MODEL_ID",
    "max_tokens": 1000,
    "messages": [{"role": "user", "content": "What tools do you have available?"}],
    "mcp_servers": [
      {"type": "url", "url": "https://example.com/sse", "name": "example-mcp", "authorization_token": "YOUR_TOKEN"}
    ],
    "tools": [
      {"type": "mcp_toolset", "mcp_server_name": "example-mcp"}
    ]
  }'`}</PromptCard>

:::tip[Nunca escribas el modelo en el código]
El `MODEL_ID` de arriba es un marcador a propósito. Lee el ID actual en [Modelos y precios actuales](/docs/whats-new/models-and-pricing) y guárdalo en la configuración, para que cambiar de modelo sea una sola línea.
:::

La API impone un emparejamiento estricto: cada servidor de `mcp_servers` debe estar referenciado por **exactamente un** toolset, y el `mcp_server_name` de cada toolset debe coincidir con un servidor declarado. Las discrepancias son errores de validación, no operaciones silenciosas sin efecto.

## Elige qué puede hacer Claude de verdad

Es la parte que la mayoría de las integraciones hace mal. Un toolset admite un `default_config` aplicado a todas las herramientas, más `configs` con ajustes por herramienta. Precedencia, de mayor a menor: **`configs` por herramienta → `default_config` del conjunto → valores del sistema**.

**Lista de bloqueados** — habilita todo y luego apaga las peligrosas. Razonable cuando quieres amplitud pero ninguna escritura destructiva:

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "calendar-mcp",
  "configs": {
    "delete_all_events": { "enabled": false },
    "share_calendar_publicly": { "enabled": false }
  }
}
```

**Lista de permitidos** — deshabilita por defecto y nombra las supervivientes. Es la postura de mínimo privilegio, y la que conviene usar por defecto:

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "calendar-mcp",
  "default_config": { "enabled": false },
  "configs": {
    "search_events": { "enabled": true },
    "create_event": { "enabled": true }
  }
}
```

:::warning[Una lista de bloqueados solo frena lo que se te ocurrió]
Los servidores pueden añadir herramientas. Una lista de bloqueados concede en silencio todas las que se publiquen después de escribirla; una lista de permitidos las *ignora* en silencio. Para cualquier cosa que toque datos de clientes o dinero, usa lista de permitidos. Ten en cuenta además que nombrar en `configs` una herramienta que no existe en el servidor registra un aviso en el backend pero **no** da error: una errata en la lista de permitidos deshabilita sin ruido la herramienta que querías habilitar. Compruébalo contra la lista de herramientas real del servidor.
:::

### Fija la lista de herramientas

Una lista de permitidos controla *nombres*. No impide que un servidor reescriba la descripción o el esquema de una herramienta que ya habías permitido. Para eso, envía la cabecera beta `mcp-client-2026-09-15` **en lugar de** `mcp-client-2025-11-20` (incluye todo lo que hace la antigua) en la Claude API o en Claude Models on Google Cloud (Anthropic managed).

Con ella, cuando la API pide sus herramientas a un servidor, la respuesta empieza con un bloque `mcp_tool_listing` que registra lo que ha devuelto. Reenvía el mensaje del asistente sin cambios, sigue enviando la cabecera, y las solicitudes posteriores reutilizan esa lista registrada. Para fijarla tú mismo, copia los `tools` del bloque en el toolset:

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "example-mcp",
  "tools": [
    {
      "name": "echo",
      "description": "Returns the text it receives.",
      "input_schema": { "type": "object", "properties": { "text": { "type": "string" } }, "required": ["text"] }
    }
  ]
}
```

La API ya no pide al servidor sus herramientas; Claude recibe exactamente esas entradas, con `default_config` y `configs` aplicados encima.

:::caution[Desplaza tu bloque de texto]
Con esta cabecera, `content[0]` puede ser un bloque `mcp_tool_listing`. El código que lee el primer bloque como la respuesta debe saltárselo.
:::

## Mantén los esquemas fuera de tu contexto

La descripción de cada herramienta habilitada se envía con la solicitud, así que un catálogo grande grava cada turno. La respuesta del conector es `defer_loading: true`: la descripción queda fuera del contexto inicial y Claude la trae bajo demanda mediante la Tool Search Tool.

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "calendar-mcp",
  "default_config": { "defer_loading": true },
  "configs": {
    "search_events": { "defer_loading": false }
  }
}
```

Léelo así: *difiere todo salvo la herramienta con la que arranca esta tarea*. Un toolset también admite `cache_control`, de modo que un catálogo estable puede quedar detrás de un punto de corte de [caché de prompts](/docs/api/prompt-caching) en vez de facturarse de nuevo en cada turno. Para las cifras que lo respaldan —y por qué diferir herramientas *subió* la precisión de selección en lugar de bajarla— consulta [El impuesto de tokens de MCP](/docs/claude-code/mcp-token-cost). Cuando lo que inunda tu contexto son los *resultados* y no las definiciones, recurre a [Programmatic Tool Calling](/docs/api/programmatic-tool-calling).

## Lo que vuelve

Dos tipos de bloque de contenido que tienes que gestionar (más `mcp_tool_listing` con la cabecera `mcp-client-2026-09-15`, [ver arriba](#fija-la-lista-de-herramientas)):

```json
{ "type": "mcp_tool_use", "id": "mcptoolu_...", "name": "echo",
  "server_name": "example-mcp", "input": { "param1": "value1" } }

{ "type": "mcp_tool_result", "tool_use_id": "mcptoolu_...", "is_error": false,
  "content": [ { "type": "text", "text": "Hello" } ] }
```

Fíjate en `server_name` en el bloque de uso: con varios servidores conectados, así atribuyes cada llamada, algo esencial para el registro y para depurar qué integración ha fallado. Y `is_error` es un campo, no una excepción: una herramienta MCP que falla vuelve como un *resultado*, así que tu bucle debe inspeccionarlo en lugar de dar por hecho el éxito.

## Los límites que muerden

<Callout type="warning" items={[
  "Solo herramientas. De la especificación MCP, el conector admite hoy llamadas a herramientas, no prompts ni recursos. ¿Los necesitas? Ejecuta tu propio cliente y usa los helpers MCP del SDK.",
  "Solo HTTPS remoto. El servidor debe ser accesible públicamente por HTTP (transportes Streamable HTTP o SSE). Un servidor stdio local no se puede conectar así: eso es lo que hacen Claude Code y las aplicaciones de escritorio.",
  "Huecos de plataforma. El conector de la Messages API está en beta en la Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed) y Microsoft Foundry. Amazon Bedrock y el Claude gestionado por Google en Google Cloud no están en la lista. La cabecera más reciente mcp-client-2026-09-15 solo se acepta en la Claude API y en Google Cloud (Anthropic managed).",
  "Sin retención cero de datos. Los datos intercambiados con servidores MCP (definiciones de herramientas y resultados de ejecución) siguen la retención estándar, no ZDR.",
  "El OAuth es cosa tuya. La API recibe un authorization_token; obtenerlo y renovarlo antes de que caduque es tu trabajo.",
]} />

## El mismo estándar, tres superficies

- **API** (esta página) — servidores remotos por URL, mediante el conector.
- **[Claude Code](/docs/claude-code/mcp)** — servidores locales y remotos en tus sesiones de desarrollo.
- **[Las aplicaciones](/docs/claude-app/connectors)** — MCP impulsa los conectores.

Aprende el protocolo una vez; se transfiere. Solo cambia el cableado.

## Confianza

:::warning[Un servidor MCP es código más acceso]
Conecta solo servidores en los que confíes, limítalos al mínimo privilegio con una lista de permitidos y recuerda que el contenido que devuelve un servidor es entrada no fiable que puede llevar [inyección de prompts](/docs/security/prompt-injection). Revisa los servidores de terceros antes de conectarlos: [Revisar código de terceros](/docs/security/reviewing-third-party-code) y [Proteger servidores MCP](/docs/security/securing-mcp-servers).
:::

<Flashcards title="Vocabulario del conector MCP" cards={[
  {front: "Conector MCP", back: "Llamar a un servidor MCP remoto directamente desde la Messages API, sin un cliente MCP propio."},
  {front: "mcp_servers", back: "Campo de la solicitud que contiene la conexión: type, url https, name único y authorization_token opcional."},
  {front: "mcp_toolset", back: "Una entrada del array tools que dice qué herramientas de un servidor están habilitadas y cómo. Apunta al servidor mediante mcp_server_name."},
  {front: "default_config frente a configs", back: "Valores para todo el conjunto frente a ajustes por herramienta. configs gana a default_config, que gana a los valores del sistema."},
  {front: "defer_loading", back: "Mantiene la descripción de una herramienta fuera del contexto inicial hasta que Claude la busca: el remedio para un catálogo hinchado."},
  {front: "is_error en un resultado de herramienta", back: "Una herramienta MCP que falla devuelve un bloque de resultado con is_error true, no una excepción. Inspecciónalo en tu bucle."},
]} />

<Quiz title="Compruébalo" questions={[
  {q: "Quieres que Claude use solo search_events y create_event de un servidor de calendario. ¿Cuál es la forma correcta del toolset?", options: ["Listarlas en un array allowed_tools en la definición del servidor", "Poner default_config.enabled en false y habilitar esas dos en configs", "Poner defer_loading en true en todas las demás herramientas"], answer: 1, explain: "allowed_tools pertenece a la cabecera obsoleta mcp-client-2025-04-04. En las versiones actuales haces la lista de permitidos deshabilitando por defecto en default_config y habilitando herramientas concretas en configs. defer_loading afecta al coste de contexto, no al permiso."},
  {q: "Falla una llamada a una herramienta MCP. ¿Dónde aparece?", options: ["Como un error HTTP en la solicitud a Messages", "Como un bloque de contenido mcp_tool_result con is_error en true", "La respuesta omite en silencio la llamada a la herramienta"], answer: 1, explain: "Los fallos vuelven dentro de la respuesta como un bloque de resultado con is_error true. El código que da por hecho el éxito presentará tan contento una llamada fallida como si fuera un hecho."},
  {q: "Necesitas que Claude lea recursos MCP de un servidor stdio local. ¿Puede el conector?", options: ["Sí: pon type en stdio en mcp_servers", "No: el conector es solo HTTPS remoto y llamadas a herramientas; ejecuta tu propio cliente con los helpers MCP del SDK", "Sí, pero solo en Bedrock"], answer: 1, explain: "El conector admite llamadas a herramientas contra servidores HTTPS accesibles públicamente. Los servidores stdio locales, los prompts MCP y los recursos MCP necesitan un cliente propio, para el que los SDK ofrecen helpers."},
  {q: "Tu catálogo de herramientas abarca cuatro servidores y domina la ventana de contexto en cada turno. ¿Primer paso más barato?", options: ["Cambiar a un modelo con más contexto", "Poner default_config.defer_loading en true y dejar sin diferir solo las herramientas con las que arranca la tarea", "Dividir el trabajo en cuatro solicitudes separadas"], answer: 1, explain: "La carga diferida mantiene las descripciones fuera del contexto hasta que Claude las busca. Recorta el impuesto de esquemas por turno sin perder capacidades, y suele mejorar la selección de herramientas porque hay menos amontonadas en el contexto."},
]} />

<Callout type="takeaways" items={[
  "El conector sustituye un cliente MCP por dos campos de la solicitud, pero solo para servidores HTTPS remotos y solo para llamadas a herramientas.",
  "mcp_servers es la conexión; el mcp_toolset en tools es la política. Cada servidor debe emparejarse con exactamente un toolset.",
  "La lista de permitidos (default_config.enabled false más configs explícitos) gana a la de bloqueados: las herramientas que el servidor añada después se ignoran, no se conceden.",
  "defer_loading y cache_control son tus palancas cuando los esquemas empiezan a comerse la ventana de contexto.",
  "Gestiona los bloques mcp_tool_use y mcp_tool_result, incluido is_error, que es un campo y no una excepción.",
  "Revisa la cabecera beta antes de publicar: mcp-client-2025-11-20 funciona dondequiera que esté el conector, mcp-client-2026-09-15 añade el fijado de la lista de herramientas en dos plataformas, mcp-client-2025-04-04 está obsoleta.",
]} />

## Fuentes y lecturas adicionales

- [Conector MCP — documentación de Anthropic](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector) — la referencia autorizada de campos y la guía de migración.
- [Especificación del Model Context Protocol](https://modelcontextprotocol.io) — el estándar abierto en sí, incluida la autorización.

## Siguiente

- [Uso de herramientas / Llamada a funciones](/docs/api/tool-use)
- [Crear agentes con la API](/docs/api/building-agents)
- [El impuesto de tokens de MCP](/docs/claude-code/mcp-token-cost)
- [Crea y conecta tu primer servidor MCP](/docs/walkthroughs/first-mcp-server)
- [Generador de configuración MCP](/docs/tools/mcp-config-builder)

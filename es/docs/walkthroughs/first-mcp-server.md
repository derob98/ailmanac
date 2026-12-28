# Construye y conecta tu primer servidor MCP

> Source: https://derob98.github.io/ailmanac/es/docs/walkthroughs/first-mcp-server · AILmanac (CC BY 4.0) · last verified 2026-12-07

Conecta Claude a tus datos mediante una construcción guiada de MCP.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Escribir un servidor MCP funcional con una herramienta en unas diez líneas de Python",
  "Declararlo en Claude Code con un .mcp.json a nivel de proyecto",
  "Verificar que la herramienta se llama de verdad, y depurarlo cuando no",
  "Cambiar la herramienta de juguete por una capacidad real sin ampliar tu superficie de ataque"
]} />

<VerifyNote lastVerified="2026-12-07" source="https://py.sdk.modelcontextprotocol.io/v2/migration/#fastmcp-renamed-to-mcpserver">
Las APIs del SDK de MCP y su configuración evolucionan — confírmalo con la documentación oficial de MCP y la documentación de MCP de Claude Code.
</VerifyNote>

Expongamos una herramienta personalizada a Claude construyendo un pequeño servidor [MCP](/docs/claude-code/mcp) y conectándolo. Lo mantendremos mínimo para que el *cableado* quede claro — y luego sustituyes la lógica por la tuya real.

## Qué vamos a construir

Un servidor stdio con una herramienta, `word_count`, que Claude puede llamar. El mismo patrón escala a «consulta mi BD», «abre un ticket», etc.

```mermaid
flowchart LR
  CC[Claude Code] -- call word_count --> S[Your MCP server]
  S -- result --> CC
```

## Paso 1 — El servidor

`server.py` (Python; hay una versión en TypeScript en [andamiajes de MCP](/docs/templates/mcp-config)):

```python
from mcp.server import MCPServer

mcp = MCPServer("text-tools")

@mcp.tool()
def word_count(text: str) -> int:
    """Count the words in a piece of text."""
    return len(text.split())

if __name__ == "__main__":
    mcp.run()  # stdio transport
```

Este es el SDK de Python actual (2.x), en el que la clase de servidor de alto nivel es `MCPServer`. Los tutoriales antiguos importan `FastMCP` desde `mcp.server.fastmcp`: esa clase cambió de nombre en el SDK 2.0 y, con un `pip install mcp` limpio, la importación antigua falla con `ModuleNotFoundError: No module named 'mcp.server.fastmcp'`. Cambia la importación como arriba o fija `mcp<2` para seguir ejecutando código v1 ([guía de migración](https://py.sdk.modelcontextprotocol.io/v2/migration/#fastmcp-renamed-to-mcpserver)).

El docstring no es decoración: es la descripción de la herramienta que el modelo lee para decidir si la llama. Docstring vago, herramienta sin usar.

## Paso 2 — Decláralo

Añade a `.mcp.json` en la raíz de tu repositorio:

```json
{ "mcpServers": {
  "text-tools": { "command": "python", "args": ["server.py"] }
} }
```

## Paso 3 — Conecta y prueba

<Steps items={[
  {
    title: "Inicia Claude Code en el repositorio",
    body: "El servidor se declara en la raíz del proyecto, así que el directorio de trabajo importa: arranca desde donde está .mcp.json."
  },
  {
    title: "Pide la herramienta por su nombre",
    body: "Nombrar el servidor en tu primera petición elimina la ambigüedad entre que el modelo *decidiera* no llamarlo y que *no pudiera verlo*."
  },
  {
    title: "Confirma que la llamada ocurrió de verdad",
    body: "Quieres ver la invocación de la herramienta, no solo una respuesta verosímil. Un modelo puede contar cuatro palabras por sí mismo: eso no prueba nada sobre tu cableado."
  },
  {
    title: "Si la herramienta no se ve, divide el problema",
    body: "Ejecuta primero el servidor por sí solo: debe arrancar limpiamente y seguir en marcha. Si funciona, el fallo está en .mcp.json, normalmente una ruta relativa errónea o el intérprete equivocado en el PATH."
  }
]} />

<PromptCard title="Prompt de verificación">
{`Use the text-tools server to count the words in: "the quick brown fox".`}
</PromptCard>

Claude debería llamar a `word_count` e informar `4`.

## Paso 4 — Hazlo real

Reemplaza `word_count` por tu capacidad real — una consulta a una BD, una llamada a una API interna, una operación de archivos. Añade validación de entradas y devuelve los errores como resultados.

Devolver los errores *como resultados* en lugar de lanzar excepciones es lo que permite al modelo recuperarse: un mensaje como `"no such project: foo"` provoca un reintento con el argumento corregido, mientras que un servidor caído simplemente desaparece de la sesión.

## Lista de verificación de seguridad

:::warning[Un servidor es código + acceso]
- **Mínimo privilegio** — solo los datos/acciones que necesita ([Asegurar agentes](/docs/security/securing-agents)).
- **Valida las entradas** que envía el modelo.
- Los datos no confiables que devuelve pueden acarrear [inyección de prompts](/docs/security/prompt-injection).
- **Revisa** cualquier servidor de terceros antes de conectarlo.
:::

<Quiz questions={[
  {
    q: "Claude responde «4» pero nunca ves una llamada a la herramienta. ¿Qué has demostrado?",
    options: [
      "El servidor funciona: la respuesta es correcta",
      "Nada sobre el cableado; el modelo puede contar cuatro palabras sin ayuda",
      "Que el transporte stdio está mal configurado",
      "Que el docstring es demasiado largo"
    ],
    answer: 1,
    explain: "Una respuesta correcta no es prueba de una llamada a la herramienta. Verifica siempre la propia invocación: por eso la herramienta de juguete debe ser algo que puedas ver ocurrir y no algo que el modelo pudiera adivinar."
  },
  {
    q: "Tu herramienta está declarada pero Claude no la ve. ¿Qué compruebas primero?",
    options: [
      "Reescribir el docstring de la herramienta",
      "Cambiar el transporte de stdio a HTTP",
      "Ejecutar el servidor por separado: debe arrancar limpiamente y seguir en marcha",
      "Mover .mcp.json a tu directorio personal"
    ],
    answer: 2,
    explain: "Divide el problema: si el servidor funciona solo, el fallo está en .mcp.json (a menudo una ruta relativa o el intérprete equivocado). Si no, tienes un bug del servidor, no del cableado."
  },
  {
    q: "¿Por qué devolver los errores como resultados de la herramienta en vez de lanzar una excepción?",
    options: [
      "La especificación MCP no permite excepciones",
      "Un error devuelto permite al modelo leerlo y reintentar con argumentos corregidos",
      "Hace el servidor más rápido",
      "Evita tener que validar las entradas"
    ],
    answer: 1,
    explain: "Un resultado que el modelo puede leer se convierte en un paso recuperable. Una caída elimina el servidor de la sesión: el modelo pierde toda la capacidad y normalmente no puede decirte por qué."
  }
]} />

<Callout type="takeaways" items={[
  "Una herramienta, transporte stdio y un .mcp.json de proyecto: ese es todo el servidor mínimo viable",
  "El docstring es la única señal que tiene el modelo sobre cuándo llamar a tu herramienta; escríbelo como un contrato de API",
  "Verifica la invocación, no la respuesta, o entregarás un cableado que nunca llegó a ejecutarse",
  "Los errores devueltos como resultados son recuperables; las excepciones eliminan la capacidad en silencio"
]} />

## Siguiente

- [Servidores MCP en Claude Code](/docs/claude-code/mcp)
- [Configuración de MCP y andamiajes de servidor](/docs/templates/mcp-config)
- [Uso de herramientas / Function Calling](/docs/api/tool-use)

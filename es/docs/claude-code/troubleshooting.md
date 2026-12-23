# Solución de problemas de Claude Code

> Source: https://derob98.github.io/ailmanac/es/docs/claude-code/troubleshooting · AILmanac (CC BY 4.0) · last verified 2026-12-21

Del síntoma a la solución: bloqueos, memoria alta, búsqueda rota, thrashing de la compactación y terminales ilegibles.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={["Llevar cualquier problema de Claude Code a su solución en un paso, usando una tabla de síntomas", "Ejecutar los dos comandos de diagnóstico que resuelven la mayoría de los problemas de configuración antes de depurar a mano", "Aislar si la causa real es un plugin, un servidor MCP o un hook", "Arreglar los cuatro fallos clásicos en ejecución: memoria alta, bloqueos, thrashing de la compactación y búsqueda que no encuentra nada", "Reunir las pruebas correctas antes de reportar un error"]} />

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
Los comandos, flags y variables de entorno de esta página están verificados con la documentación oficial de solución de problemas de Claude Code. Los diagnósticos cambian entre versiones: confirma allí antes de fiarte de un flag exacto.
</VerifyNote>

## La idea principal

Casi todos los problemas de Claude Code son de uno de dos tipos, y sus soluciones son completamente distintas:

- **Tu configuración está mal** — un plugin, un servidor MCP, un hook, un archivo de ajustes, un binario que falta. La solución es de *configuración*.
- **La sesión está bajo presión** — la ventana de contexto está llena, un archivo enorme disparó la memoria, el terminal no puede renderizar. La solución es de *higiene*.

Adivinar cuál de los dos tienes es donde la gente pierde una tarde. La tabla de abajo te ahorra la adivinanza.

:::tip[¿Otro tipo de "raro"?]
Esta página trata del **programa** que falla: no arranca, se cuelga, la búsqueda no encuentra nada. Si quien falla es el **modelo** —inventó un dato, olvidó una instrucción, rechazó algo razonable—, es otra página: [¿Por qué hizo eso Claude?](/docs/contribute/troubleshooting)
:::

## Empieza aquí: síntoma → adónde ir

Encuentra tu síntoma. No leas el resto de la página.

| Síntoma | Adónde ir |
|---|---|
| `command not found`, fallo de instalación, `EACCES`, errores de PATH o TLS | [Oficial: instalación e inicio de sesión](https://code.claude.com/docs/en/troubleshoot-install) |
| Bucles de login, errores de OAuth, `403 Forbidden`, "organization disabled" | [Oficial: inicio de sesión y autenticación](https://code.claude.com/docs/en/troubleshoot-install#login-and-authentication) |
| Ajustes que no se aplican, hooks que no se disparan, servidores MCP que no cargan | [Aísla tu configuración](#aísla-tu-configuración) más abajo |
| `API Error: 5xx`, `529 Overloaded`, `429`, errores de validación | [Errores y límites de uso](/docs/api/errors-and-rate-limits) |
| `model not found` / "you may not have access to it" | [Modelos actuales y precios](/docs/whats-new/models-and-pricing) |
| VS Code o JetBrains no detecta Claude | [Integraciones con IDE](/docs/claude-code/ide-integrations) |
| CPU o memoria altas | [Memoria y CPU](#memoria-y-cpu) más abajo |
| Cuelgues, congelamientos, sin respuesta | [Cuelgues y congelamientos](#cuelgues-y-congelamientos) más abajo |
| `Autocompact is thrashing` | [Thrashing de la compactación](#thrashing-de-la-compactación) más abajo |
| La búsqueda, `@file`, los agentes o las skills no encuentran archivos | [La búsqueda no encuentra nada](#la-búsqueda-no-encuentra-nada) más abajo |
| Cuadros, manchas o glifos incorrectos en un terminal de IDE | [Texto ilegible en el terminal](#texto-ilegible-en-el-terminal) más abajo |

## Los dos comandos que debes ejecutar primero

Antes de depurar a mano, ejecuta la revisión integrada. Diagnostica tu instalación, ajustes, extensiones y uso del contexto, y propone correcciones que puede aplicar tras tu confirmación.

<Steps items={[{title: "Ejecuta la revisión desde dentro de una sesión", body: "/doctor (su alias es /checkup) inspecciona tu instalación, ajustes, extensiones y uso del contexto, y luego ofrece aplicar las correcciones posibles. Solo esto resuelve la mayoría de las quejas de configuración."}, {title: "Si Claude Code ni siquiera arranca, ejecútalo desde tu shell", body: "claude doctor hace la misma revisión desde fuera de una sesión, de modo que una configuración rota no pueda bloquear la herramienta que la diagnostica."}, {title: "Si el problema huele a herramienta o conector, revisa MCP por separado", body: "/mcp muestra el estado en vivo de cada servidor MCP configurado: la forma más rápida de ver si un servidor falló al cargar en lugar de portarse mal."}]} />

<PromptCard title="Diagnosticar una configuración rota">{`# inside a session
/doctor

# if the session won't start at all
claude doctor

# check MCP server status
/mcp`}</PromptCard>

## Aísla tu configuración

Si los ajustes no se aplican, los hooks no se disparan o algo simplemente está *raro*, la pregunta nunca es "qué está roto", sino **cuál de tus personalizaciones está rota**. Respóndela quitándolas todas a la vez.

`--safe-mode` inicia Claude Code con todas las personalizaciones desactivadas: sin plugins, sin servidores MCP, sin hooks.

<PromptCard title="Probar con una configuración limpia">{`claude --safe-mode`}</PromptCard>

Esto te da un resultado binario claro:

```mermaid
flowchart TD
  A[Problem appears in normal mode] --> B{Still there in --safe-mode?}
  B -->|Yes| C[Not your config.<br/>It's Claude Code, the model, or your environment]
  B -->|No| D[One of your customizations causes it.<br/>Re-enable them one at a time]
  D --> E[Plugin? MCP server? Hook?]
```

Una vez que sabes que es una personalización, haz bisección: vuelve a activarlas en grupos hasta que reaparezca el problema. Los sospechosos, en orden aproximado de frecuencia, son los [servidores MCP](/docs/claude-code/mcp), los [hooks](/docs/claude-code/hooks), los [plugins](/docs/claude-code/plugins-marketplaces) y los [ajustes](/docs/claude-code/settings).

<Callout type="tip" items={["--safe-mode también es el primer paso correcto ante una lentitud misteriosa, no solo ante roturas evidentes. Un servidor MCP parlanchín es una causa muy común de ambas."]} />

## Memoria y CPU

Claude Code funciona en la mayoría de los entornos, pero puede consumir recursos reales en bases de código grandes. Sigue estos pasos en orden: están ordenados del más barato al más caro.

<Steps items={[{title: "Compacta con regularidad", body: "Ejecuta /compact para reducir el contexto. Una ventana de contexto inflada es la causa más común de una sesión pesada. Consulta /docs/claude-code/context-management."}, {title: "Reinicia entre tareas grandes", body: "Cierra y reinicia Claude Code cuando cambies a un trabajo no relacionado, en vez de dejar que un solo proceso acumule el estado de toda una tarde."}, {title: "Oculta los directorios de compilación grandes", body: "Añade la salida de compilación, las cachés y las dependencias vendorizadas a .gitignore para que nunca entren en una búsqueda o lectura."}, {title: "Descarta tus personalizaciones", body: "Reinicia con claude --safe-mode. Si el uso baja, un plugin, servidor MCP o hook es la fuente: haz bisección desde ahí."}, {title: "Si la memoria sigue alta, captura evidencia", body: "Ejecuta /heapdump para escribir una instantánea del heap de JavaScript y un desglose de memoria en ~/Desktop (o en tu directorio personal en Linux sin carpeta Desktop). Está oculto en el menú de comandos, así que escribe el nombre completo."}]} />

Si el heap de una sesión supera los 2,5 GB, Claude Code muestra una advertencia crítica de uso de memoria. La solución es reiniciar y ejecutar `claude --continue`, que reanuda la conversación en un proceso nuevo; fuera del renderizado en pantalla completa, `/compact` también libera memoria. La advertencia desaparece cuando el uso vuelve a bajar de 2,5 GB.

El desglose de `/heapdump` informa del tamaño del conjunto residente, el heap de JS, los búferes de arrays y la memoria nativa sin contabilizar. Ese reparto es la parte útil: te dice si el crecimiento está en objetos de JavaScript o más abajo, en código nativo. Para inspeccionar qué mantiene la memoria ocupada, abre el archivo `.heapsnapshot` en Chrome DevTools, en **Memory → Load**.

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
`/heapdump` escribe `<session-id>.heapsnapshot` y `<session-id>-diagnostics.json` en `~/Desktop`, con el directorio personal como alternativa en sistemas Linux sin carpeta Desktop. Al reportar un problema de memoria, adjunta **solo** el archivo `-diagnostics.json`: el `.heapsnapshot` contiene cada cadena del proceso, incluida toda tu conversación y tus credenciales, así que nunca lo publiques en un issue público.
</VerifyNote>

## Cuelgues y congelamientos

Si Claude Code deja de responder:

<Steps items={[{title: "Cancela la operación en curso", body: "Pulsa Ctrl+C. Esto aborta lo que se esté ejecutando sin matar la sesión."}, {title: "Si sigue sin responder, cierra el terminal", body: "Cierra el terminal y reinicia. Parece destructivo, pero no lo es."}, {title: "Retoma donde lo dejaste", body: "Ejecuta claude --resume en el MISMO directorio. Reiniciar no pierde tu conversación: la transcripción sobrevive al proceso."}]} />

<Callout type="tip" items={["El miedo a perder una conversación larga es la razón por la que la gente espera a que pase un cuelgue en lugar de cerrar. No lo hagas: claude --resume en el mismo directorio recupera la sesión."]} />

## Thrashing de la compactación

Este error parece alarmante y en realidad es una *protección*:

```
Autocompact is thrashing: the context refilled to the limit...
```

Significa que la compactación automática **tuvo éxito** y luego un archivo o la salida de una herramienta volvió a llenar de inmediato toda la ventana de contexto, varias veces seguidas. Claude Code deja de reintentar en vez de quemar llamadas a la API en un bucle que no avanza.

La causa es casi siempre una sola cosa sobredimensionada que se lee entera. Elige la solución que se ajuste a tu situación:

| Situación | Solución |
|---|---|
| Un único archivo enorme es el problema | Pide a Claude que lea un rango de líneas o una sola función en lugar del archivo completo |
| El contexto tiene una salida grande que ya no necesitas | `/compact` con un foco que la descarte |
| La lectura grande es realmente necesaria | Muévela a un [subagente](/docs/claude-code/subagents) para que gaste una ventana de contexto aparte |
| `/autocompact` muestra `auto (400k tokens)` en un modelo de contexto 1M | Ejecuta `/autocompact 1M` para ampliar la ventana de autocompactación y luego reenvía tu prompt |
| La conversación anterior ya no importa | `/clear` |

<PromptCard title="Compactar con un foco que descarta lo sobrante">{`/compact keep only the plan and the diff`}</PromptCard>

La opción del subagente es la que la gente olvida, y a menudo es la mejor: un subagente lee el archivo gigante en *su* contexto y devuelve al tuyo solo la conclusión. Consulta [Gestión del contexto](/docs/claude-code/context-management) y [Subagentes](/docs/claude-code/subagents).

## La búsqueda no encuentra nada

Si la herramienta de búsqueda, las menciones `@file`, los agentes personalizados o las skills personalizadas no encuentran archivos que sabes que existen, probablemente el binario `ripgrep` incluido no puede ejecutarse en tu sistema. La solución es instalar el `ripgrep` de tu plataforma y decirle a Claude Code que lo use.

<Steps items={[{title: "Instala ripgrep para tu plataforma", body: "macOS: brew install ripgrep — Ubuntu/Debian: sudo apt install ripgrep — Alpine: apk add ripgrep — Arch: pacman -S ripgrep — Windows: winget install BurntSushi.ripgrep.MSVC"}, {title: "Dile a Claude Code que deje de usar el binario incluido", body: "Define USE_BUILTIN_RIPGREP=0 en tu entorno. Sin este paso, instalar ripgrep no cambia nada."}, {title: "Verifica", body: "Repite la búsqueda o la mención @file que fallaba. Ejecuta /doctor si sigue saliendo vacía."}]} />

<PromptCard title="Arreglar la búsqueda en macOS">{`brew install ripgrep
export USE_BUILTIN_RIPGREP=0`}</PromptCard>

### La excepción de WSL

En WSL, los resultados de búsqueda incompletos normalmente **no** se deben a un binario roto. Leer a través de la frontera entre los sistemas de archivos de Windows y Linux conlleva una penalización de rendimiento del disco, así que la búsqueda devuelve menos coincidencias de las esperadas. La búsqueda sigue funcionando: simplemente rinde menos.

<Callout type="warning" items={["En WSL, claude doctor informa de que la búsqueda está OK incluso cuando los resultados son incompletos. Una revisión en verde no descarta esto, y eso es justo lo que lo hace difícil de diagnosticar."]} />

Tres salidas, la mejor primero: mover el proyecto al sistema de archivos de Linux (`/home/`) en lugar de `/mnt/c/`; ejecutar Claude Code de forma nativa en Windows en vez de a través de WSL; o acotar tus búsquedas para que se examinen menos archivos: "Busca la lógica de validación de JWT en el paquete auth-service" funciona mejor que "encuentra el código de autenticación".

## Texto ilegible en el terminal

Los caracteres que se muestran como cuadros, manchas o glifos incorrectos en el terminal integrado de VS Code, Cursor o Devin Desktop son un problema del **renderizador de GPU**, no de fuentes ni de codificación.

<PromptCard title="Arreglar glifos ilegibles en un terminal de IDE">{`/terminal-setup`}</PromptCard>

Esto establece `terminal.integrated.gpuAcceleration` en `"off"`. Puedes configurarlo a mano en los ajustes de tu editor y recargar la ventana: mismo resultado.

## Las tablas grandes se cortan

Una tabla de Markdown de más de 200 filas muestra sus primeras 200 seguidas de una línea `… N more rows not shown`. Es **solo un límite de visualización**: la tabla completa sigue en la conversación y `/copy` copia todas las filas. Para una tabla demasiado grande para leerla en un terminal, pide a Claude que la escriba en un archivo.

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
El límite de visualización de 200 filas llegó en Claude Code v2.1.208. Antes, se renderizaba cada fila, por lo que reanudar una sesión con una tabla muy grande podía quedarse colgado mientras se volvía a renderizar.
</VerifyNote>

## Cómo presentar un buen reporte de error

Si nada de aquí encaja, repórtalo, pero lleva pruebas. Un reporte que dice "va lento" no llega a ningún sitio; uno con un desglose de `/heapdump` y un resultado de `--safe-mode` se arregla.

<Steps items={[{title: "Ejecuta /doctor y /mcp", body: "Anota lo que dice la revisión y qué servidores MCP están realmente cargados. La mitad de los errores reportados se responden aquí."}, {title: "Registra si --safe-mode cambia algo", body: "Este único dato le dice a quien mantiene el proyecto si debe mirar Claude Code o tus personalizaciones. Es la línea más valiosa de tu reporte."}, {title: "Adjunta artefactos en problemas de recursos", body: "En problemas de memoria, adjunta solo el archivo -diagnostics.json que escribe /heapdump. Mantén privado el .heapsnapshot: contiene toda tu conversación y cualquier credencial en memoria."}, {title: "Envíalo", body: "Usa /feedback dentro de Claude Code para reportar directamente a Anthropic, o revisa primero github.com/anthropics/claude-code por si es un problema conocido."}]} />

<Callout type="takeaways" items={["Ejecuta primero /doctor (alias /checkup), como claude doctor desde tu shell si la sesión no arranca. Diagnostica instalación, ajustes, extensiones y uso del contexto, y puede aplicar correcciones.", "claude --safe-mode desactiva todas las personalizaciones a la vez. Si el problema sobrevive o no es el dato más informativo que puedes reunir.", "Memoria alta: /compact, reiniciar entre tareas, directorios de compilación en .gitignore, luego --safe-mode y luego /heapdump como evidencia.", "Un cuelgue no es una conversación perdida: Ctrl+C, luego reinicia el terminal y después claude --resume en el mismo directorio.", "El thrashing de la autocompactación significa que una sola lectura sobredimensionada vuelve a llenar la ventana. Lee por partes, usa /compact con un foco o delega la lectura a un subagente.", "Si la búsqueda no encuentra nada, normalmente el ripgrep incluido no puede ejecutarse: instala el ripgrep de tu plataforma Y define USE_BUILTIN_RIPGREP=0. En WSL es, en cambio, una penalización de la frontera entre sistemas de archivos, y claude doctor sigue informando de que la búsqueda está OK."]} />

<Quiz title="Compruébalo tú mismo" questions={[{q: "Los hooks no se disparan y los ajustes parecen ignorarse. ¿Qué es lo más informativo que puedes probar?", options: ["Reinstalar Claude Code", "Ejecutar claude --safe-mode y ver si el problema sobrevive", "Borrar tu CLAUDE.md"], answer: 1, explain: "--safe-mode desactiva todas las personalizaciones a la vez. Si el problema desaparece, lo causa uno de tus plugins, servidores MCP o hooks y puedes hacer bisección. Si sobrevive, tu configuración no es la causa, lo cual es igual de útil saber."}, {q: "Claude Code se cuelga a mitad de una tarea y Ctrl+C no sirve. Cierras el terminal. ¿Qué pasa con tu conversación?", options: ["Se pierde: por eso conviene esperar a que pasen los cuelgues", "Sobrevive: ejecuta claude --resume en el mismo directorio", "Solo se guarda si ejecutaste /compact antes"], answer: 1, explain: "Reiniciar no pierde tu conversación. Ejecuta claude --resume en el MISMO directorio para retomar la sesión. El miedo a perder la transcripción es justo la razón por la que la gente espera innecesariamente a que pasen los cuelgues."}, {q: "Ves 'Autocompact is thrashing: the context refilled to the limit...'. ¿Qué ocurrió realmente?", options: ["La compactación falló y el contexto está corrupto", "La compactación tuvo éxito, pero un archivo o la salida de una herramienta volvió a llenar la ventana de inmediato varias veces seguidas", "A tu plan se le acabaron los tokens"], answer: 1, explain: "La compactación tuvo éxito y luego algo sobredimensionado llenó el contexto repetidamente. Claude Code deja de reintentar para no quemar llamadas a la API en un bucle que no avanza. Arregla la lectura sobredimensionada: léela por partes, usa /compact con un foco o muévela a un subagente."}, {q: "Instalaste ripgrep con brew porque las menciones @file no encontraban nada, pero la búsqueda sigue rota. ¿Qué se te pasó?", options: ["Tienes que reiniciar tu máquina", "También debes definir USE_BUILTIN_RIPGREP=0 para que Claude Code use tu binario en lugar del incluido", "brew instala la versión equivocada: usa apt"], answer: 1, explain: "Instalar ripgrep por sí solo no cambia nada. Debes definir USE_BUILTIN_RIPGREP=0 en tu entorno para decirle a Claude Code que use el binario de tu plataforma en lugar del incluido, que no podía ejecutarse."}, {q: "En WSL, la búsqueda devuelve menos coincidencias de las esperadas pero claude doctor informa de que la búsqueda está OK. ¿Qué pasa?", options: ["doctor miente: el binario de ripgrep está roto", "Leer a través de la frontera entre los sistemas de archivos de Windows y Linux conlleva una penalización de disco, así que la búsqueda rinde menos aunque sigue funcionando", "Tu proyecto es demasiado grande para indexarlo"], answer: 1, explain: "En WSL, las penalizaciones de lectura entre sistemas de archivos hacen que la búsqueda devuelva menos resultados que en un sistema de archivos nativo. Sigue funcionando, por eso doctor informa de que la búsqueda está OK, y eso es lo que la hace difícil de detectar. Mueve el proyecto a /home/, ejecútalo de forma nativa en Windows o haz búsquedas más acotadas."}]} />

## Siguiente

- [La CLI claude: flags que cambian los resultados](/docs/claude-code/cli-flags) — en qué se diferencian `--safe-mode`, `--bare` y `--restricted`, y cuál aísla qué
- [¿Por qué hizo eso Claude?](/docs/contribute/troubleshooting) — solución de problemas del comportamiento del *modelo* en lugar de la herramienta
- [Gestión del contexto](/docs/claude-code/context-management) — `/compact` frente a `/clear`, y cómo mantener las sesiones ligeras
- [Errores y límites de uso](/docs/api/errors-and-rate-limits) — `429`, `529` y estrategia de reintentos en la API
- [Coste en tokens de MCP](/docs/claude-code/mcp-token-cost) — cuando un servidor conectado es, en silencio, el problema

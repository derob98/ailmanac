# Pasar de ChatGPT a Claude

> Source: https://derob98.github.io/ailmanac/es/docs/models/claude-for-chatgpt-users · AILmanac (CC BY 4.0) · last verified 2026-12-23

Pasar de ChatGPT a Claude sin empezar de cero: qué se traslada (memoria, instrucciones, Projects, Custom GPTs, historial de chats), qué hay que reconstruir a mano, el flujo oficial de importación de memoria y un plan de migración de una hora.

<LevelBadge level="beginner" />

Llevas un año o más usando ChatGPT. Conoce tu trabajo, tu tono, los proyectos a los que vuelves una y otra vez. Cambiar parece que significa perder todo eso. En su mayor parte no lo perderás. **Una parte** se traslada con una importación oficial, otra la reconstruyes en unos diez minutos, y una (tu historial completo de chats) no se traslada en absoluto. Saber cuál es cuál es toda la migración.

<Callout type="objectives" items={[
  "Saber qué elementos de ChatGPT se trasladan solos, cuáles se reconstruyen y cuáles se quedan atrás",
  "Ejecutar el flujo oficial de importación de memoria de Claude y comprobar qué conservó realmente",
  "Convertir tus instrucciones personalizadas, Projects y Custom GPTs en sus equivalentes de Claude",
  "Hacer una copia de seguridad de todo tu historial de ChatGPT antes de cancelar nada",
]} />

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
El centro de ayuda de Anthropic indica que la importación de memoria está disponible en los planes Free, Pro, Max, Ultra, Team y Enterprise en la web y en Claude Desktop, salvo en las organizaciones Enterprise que aún usan la experiencia de memoria anterior. Anthropic califica la importación de **experimental**: Claude "may not always successfully incorporate imported memories" (puede que no siempre incorpore con éxito los recuerdos importados). Los nombres de los menús difieren entre el diseño actualizado de Ajustes (**Settings → Your Claude**) y el anterior (**Settings → Memory**). Los planes y los menús cambian, así que revisa la página enlazada antes de fiarte de ellos.
</VerifyNote>

## El mapa de la migración

Cada elemento de ChatGPT cae en uno de tres grupos:

| Lo que tienes en ChatGPT | Dónde va en Claude | Cómo se traslada |
| --- | --- | --- |
| **Memoria** (lo que ChatGPT ha aprendido sobre ti) | La [memoria](/docs/claude-app/memory) de Claude | **Importación oficial**: prompt de exportación en ChatGPT, pegar en Claude |
| **Instrucciones personalizadas** | **Instructions** en Settings → Your Claude ([instrucciones personalizadas](/docs/claude-app/custom-instructions)) | **Copiar y pegar**: unos 2 minutos |
| **Projects** (archivos + instrucciones) | [Projects](/docs/claude-app/projects) de Claude (conocimiento + instrucciones del proyecto) | **Reconstruir**: volver a subir los archivos, pegar las instrucciones |
| **Custom GPTs** | Un **Project** de Claude (para un personaje con archivos de referencia) o una **Skill** (para un procedimiento repetible) | **Reconstruir**: pegar las instrucciones del GPT, volver a subir sus archivos de conocimiento |
| **GPT Actions** (llamadas a API externas) | [Conectores](/docs/claude-app/connectors) (MCP) | **Reconstruir**: encontrar o configurar un conector para el mismo servicio |
| **Canvas** | [Artifacts](/docs/claude-app/artifacts) | Nada que trasladar: es la misma idea |
| **Historial completo de chats** | No se importa | **Se queda atrás**: expórtalo como copia de seguridad y consérvalo |

Así que la importación cubre la primera fila, y solo esa. Todo lo demás te toca a ti, y es sobre todo copiar y pegar.

```mermaid
flowchart LR
  A[ChatGPT] --> B[Memory]
  A --> C[Custom instructions]
  A --> D[Projects and Custom GPTs]
  A --> E[Chat history]
  B -->|official import| F[Claude memory]
  C -->|copy-paste| G[Instructions in Settings]
  D -->|rebuild| H[Claude Projects or Skills]
  E -->|data export| I[Local backup only]
```

## Paso 0: haz una copia de seguridad de ChatGPT antes de tocar nada

Hazlo primero, aunque creas que nunca la vas a mirar. Tus chats antiguos son el único elemento que ninguna importación traslada, y no se pueden recuperar después de eliminar la cuenta.

<Steps items={[
  {title: "Solicita la exportación", body: "En la web: menú del perfil → Settings → Data controls → bajo Export data, selecciona Export y luego Confirm export. Las apps de iOS y Android tienen la misma opción en Data controls."},
  {title: "Espera el correo (puede tardar días)", body: "OpenAI dice que las exportaciones pueden tardar hasta 7 días en llegar y que el enlace de descarga caduca 24 horas después de recibirlo. Descárgala en cuanto llegue, con la sesión iniciada en la misma cuenta."},
  {title: "Comprueba que el ZIP se abre", body: "Tus conversaciones se guardan como JSON dentro del ZIP, y las exportaciones grandes las dividen en varios archivos numerados. Si el ZIP no se extrae, OpenAI sugiere solicitar los datos a través de su Privacy Portal."},
  {title: "Mantenla privada", body: "La exportación contiene todo lo que has escrito alguna vez en ChatGPT. Guárdala como un archivo de contraseñas, no en una carpeta compartida."},
]} />

<VerifyNote lastVerified="2026-12-23" source="https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data">
Centro de ayuda de OpenAI: la exportación por cuenta propia está disponible en ChatGPT Free, Go, Plus, Pro y en los espacios de trabajo Edu elegibles, pero **no** en ChatGPT Business, Enterprise ni en los espacios de trabajo de ChatGPT for Healthcare, donde debes pedírselo al propietario del espacio de trabajo. Una exportación no puede restaurar chats que ya eliminaste.
</VerifyNote>

:::tip[Tu historial sigue siendo útil en Claude, de forma selectiva]
En Claude no hay un botón de "importar todos mis chats". Pero un puñado de conversaciones antiguas puede valer mucho: el hilo largo donde definiste tus precios, o el de tus reglas de edición. Cópialas en un archivo de texto y añádelo al conocimiento del Project de Claude correspondiente. No subas la exportación entera. Un montón enorme de chats antiguos le da a Claude mucho ruido y muy poca señal.
:::

## Paso 1: importa tu memoria (5 minutos)

Claude tiene un flujo integrado para esto. No necesitas escribir tú el prompt de exportación: Claude aporta uno que le pide al otro asistente que liste todo lo que ha guardado sobre ti en un único bloque de código.

<Steps items={[
  {title: "Abre el flujo de importación en Claude", body: "Settings → Your Claude (o Settings → Memory en el diseño anterior) → Import. Muestra el prompt de exportación recomendado por Anthropic y un cuadro de texto."},
  {title: "Ejecuta ese prompt en ChatGPT", body: "Pégalo en un chat nuevo de ChatGPT. Lee el resultado antes de copiarlo: es tu oportunidad de borrar lo sensible o desactualizado, como un trabajo antiguo o tu dirección personal."},
  {title: "Pega el resultado de vuelta en Claude", body: "Pégalo en el cuadro de texto y selecciona Add to memory. Claude extrae la información clave y la guarda como entradas de memoria individuales que puedes revisar en el panel de memoria."},
  {title: "Comprueba qué conservó realmente", body: "Selecciona See what Claude learned about you, o pregunta en un chat nuevo: \"I updated my memory. What did you learn about me?\" Compara la respuesta con lo que pegaste."},
]} />

Qué esperar de la comprobación:

- **Los datos de trabajo se mantienen; las curiosidades personales quizá no.** Anthropic dice que la memoria de Claude se centra en temas relacionados con el trabajo, así que Claude puede descartar detalles personales que nada tienen que ver con el trabajo. Es por diseño, no un error.
- **¿Falta algo importante?** Añádelo a mano: en Settings → Your Claude, selecciona Open junto a la memoria de Claude y usa el cuadro "Tell Claude what to change", o simplemente pídeselo a Claude en el chat.
- **Las importaciones también pueden fallar.** La función está etiquetada como experimental. Si una corrección de ChatGPT es importante ("nunca redondees cifras en los resúmenes financieros"), no confíes en que la memoria la traslade. Ponla en tus instrucciones (Paso 2), donde se aplica a cada chat.

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
El mismo artículo de ayuda cubre la dirección inversa. Puedes pedirle a Claude que escriba literalmente sus recuerdos sobre ti o, en la web y en Claude Desktop, descargarlos como un .zip de archivos Markdown desde Settings → Your Claude → Export memory. En los planes Team y Enterprise la opción solo aparece si la organización permite que los miembros exporten sus propios datos. Así que no quedas atado: el cambio funciona en ambas direcciones.
</VerifyNote>

## Paso 2: traslada tus instrucciones personalizadas (2 minutos)

Las instrucciones personalizadas de ChatGPT se corresponden con las **Instructions** de Claude para toda la cuenta: Settings → Your Claude → Instructions (llamadas "Instructions for Claude" en el diseño anterior). Anthropic dice que lo que pongas ahí se aplica a todas tus conversaciones con Claude.

No pegues a ciegas. Las instrucciones escritas para ChatGPT suelen incluir apaños para manías de ChatGPT que quizá ya no necesites, y cada regla innecesaria hace más difícil seguir las demás. Pídele primero a Claude una pasada de limpieza:

<PromptCard title="Clean up ChatGPT custom instructions for Claude">{`Below are the custom instructions I used in ChatGPT. I'm moving them into
Claude's account-wide Instructions.

1. Keep everything about who I am, what I work on, and how I want answers
   formatted.
2. Flag any rule that looks like a workaround for one specific assistant's
   quirks, and ask me whether I still want it.
3. Merge duplicates and resolve contradictions (ask me if unsure).
4. Return the final version as plain text, under 200 words.

<chatgpt_instructions>
[paste your ChatGPT custom instructions here]
</chatgpt_instructions>`}</PromptCard>

Las etiquetas `<chatgpt_instructions>` no tienen nada de mágico. Solo marcan con claridad dónde empieza y dónde termina tu texto pegado, un hábito que funciona bien con Claude ([etiquetas XML](/docs/prompting/xml-tags)).

## Paso 3: reconstruye Projects y Custom GPTs (10 minutos cada uno)

### Un Project de ChatGPT → un Project de Claude

Son casi lo mismo: un espacio de trabajo con sus propios archivos, instrucciones y chats. Crea un Project de Claude, sube los mismos archivos a su conocimiento y pega las instrucciones del Project en **Set project instructions**. Una diferencia que conviene conocer: Anthropic señala que el contexto **no se comparte entre chats** en un Project de Claude a menos que esté en el conocimiento del proyecto, así que todo lo que un chat averigüe y necesite el siguiente debe ir a un archivo de conocimiento.

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/9517075-what-are-projects">
Los Projects están disponibles en todos los planes, incluido Free, donde puedes crear hasta cinco. Una versión rediseñada (una conversación que divide el trabajo en hilos paralelos en la nube) se está desplegando en beta en Pro, Max y Ultra, y los propietarios de Team y Enterprise controlan si está activada. Los pasos de esta página describen los Projects clásicos. Consulta [Projects](/docs/claude-app/projects) para ambas versiones.
</VerifyNote>

### Un Custom GPT → un Project o una Skill

Un Custom GPT agrupa tres cosas: instrucciones, archivos de conocimiento y, a veces, Actions. En Claude se reparten según *para qué servía* el GPT:

- **Un personaje con material de referencia** ("nuestro editor de voz de marca que conoce nuestra guía de estilo") → un **Project**. Las instrucciones del GPT pasan a ser las instrucciones del proyecto; sus archivos de conocimiento pasan a ser el conocimiento del proyecto.
- **Un procedimiento repetible** ("convertir notas de reunión en nuestro formato de resumen estándar") → una **Skill**. Anthropic describe las skills como carpetas de instrucciones, scripts y recursos que Claude carga cuando son relevantes para la tarea. No abres un chat especial para una: Claude la recoge automáticamente. Consulta [Skills y plugins](/docs/power-user/skills-and-plugins).
- **Actions que llaman a una API externa** → un [conector](/docs/claude-app/connectors). No hay conversión automática. Si existe un conector para el mismo servicio, úsalo. Si no, es una tarea de desarrollador ([MCP](/docs/api/mcp)).

Si creaste el GPT tú mismo, sus instrucciones están en la pestaña Configure del editor de GPT. Cópialas antes de cancelar tu suscripción. (OpenAI está retirando los Custom GPTs en favor de los plugins de todos modos, consulta [ChatGPT para usuarios de Claude](/docs/models/chatgpt-for-claude-users).)

<PromptCard title="Convert a Custom GPT's instructions into Claude project instructions">{`Here are the instructions from a Custom GPT I built in ChatGPT. Rewrite them
as Claude project instructions:

- Keep the role, the audience, the output format and every hard rule.
- Remove references to GPT-specific features (Actions, the GPT store,
  "conversation starters").
- If the instructions assume files I uploaded, list which files I should
  add to the project knowledge.
- If this is really a repeatable step-by-step procedure rather than a
  persona, tell me it would work better as a Skill, and why.

<gpt_instructions>
[paste the GPT's instructions here]
</gpt_instructions>`}</PromptCard>

## Paso 4: los hábitos que cambian

Tus habilidades de prompting se trasladan en su mayor parte: contexto claro, ejemplos y un formato de salida indicado funcionan en cualquier modelo. La [guía de portabilidad](/docs/models/porting-prompts-across-models) cubre los detalles. Algunas cosas se sienten distintas la primera semana:

- **Elige el modelo por la tarea, no por el nombre.** La app de Claude tiene su propio selector de modelos, y la oferta cambia. Consulta [¿Qué Claude debería usar?](/docs/start-here/which-claude) y [modelos y precios](/docs/whats-new/models-and-pricing) en lugar de asignar "el modelo que usaba en ChatGPT" a un nombre de Claude.
- **Dale el documento entero.** Si antes dividías los archivos largos para ChatGPT, prueba primero a pegar o subir todo. Consulta [contexto largo](/docs/prompting/long-context) para saber cómo estructurarlo.
- **Pide el artifact.** Donde abrirías Canvas, pídele a Claude un documento, una página o una app pequeña y se abre como un [artifact](/docs/claude-app/artifacts) sobre el que puedes iterar.
- **Los límites de uso funcionan de otra manera.** Los planes de Claude miden el uso a su manera, así que una rutina intensa de ChatGPT puede alcanzar los límites en puntos distintos. Consulta [planes y facturación](/docs/claude-app/plans-and-billing).

## Tu lista de migración de una hora

<Steps items={[
  {title: "Minuto 0: solicita la exportación de datos de ChatGPT", body: "Puede tardar días en llegar, así que empieza por ahí y sigue trabajando."},
  {title: "Minuto 5: importa la memoria", body: "Settings → Your Claude → Import, ejecuta el prompt en ChatGPT, revisa y tacha, pega de vuelta y luego pregúntale a Claude qué aprendió."},
  {title: "Minuto 15: traslada las instrucciones personalizadas", body: "Límpialas con el prompt de arriba y pégalas en Instructions."},
  {title: "Minuto 20: reconstruye tus dos o tres Projects o GPTs más usados", body: "No todos. Reconstruye los que abriste la semana pasada. El resto puede esperar hasta que de verdad lo eches de menos."},
  {title: "Semana 1: usa ambos en paralelo", body: "Mantén ChatGPT una semana. Cada vez que Claude falle en algo que ChatGPT hacía bien, busca la instrucción, el archivo o el recuerdo que falta y añádelo."},
  {title: "Cuando llegue la exportación: descárgala en 24 horas", body: "Comprueba que se abre y guárdala en privado. Solo entonces cancela o elimina algo del lado de ChatGPT."},
]} />

<Quiz questions={[
  {q: "¿Qué elemento de ChatGPT trae el flujo de importación oficial de Claude?", options: ["Tu historial completo de chats", "Tu memoria: lo que el asistente ha aprendido sobre ti", "Tus Custom GPTs", "Tus Projects y sus archivos"], answer: 1, explain: "La importación integrada cubre solo la memoria. Las instrucciones, los Projects y los Custom GPTs se reconstruyen copiando y pegando, y el historial de chats se queda en tu exportación de datos de ChatGPT."},
  {q: "Importas tu memoria y Claude no menciona tu afición de restaurar bicicletas antiguas. ¿Cuál es la razón probable?", options: ["La importación falló y hay que repetirla", "La memoria de Claude se centra en temas de trabajo, así que puede no conservar detalles personales no relacionados", "Los planes gratuitos no pueden importar memoria", "La memoria solo se actualiza pasados 30 días"], answer: 1, explain: "Anthropic dice que la memoria de Claude está diseñada para centrarse en temas de trabajo y puede no conservar detalles personales importados que no tengan relación con el trabajo. Añádelo a mano si importa."},
  {q: "Un Custom GPT convierte notas de reunión en el formato de resumen estándar de tu equipo. ¿Cuál es su mejor equivalente en Claude?", options: ["Una entrada de memoria", "Una Skill, porque es un procedimiento repetible", "Un estilo", "Un conector"], answer: 1, explain: "Un procedimiento repetible paso a paso encaja con una Skill, que Claude carga cuando la tarea lo requiere. Un personaje con archivos de referencia encaja mejor con un Project."},
]} />

<Callout type="takeaways" items={[
  "Empieza por la exportación de datos de ChatGPT. Es la única copia de tu historial de chats, puede tardar días en llegar y el enlace caduca a las 24 horas.",
  "La memoria se traslada con la importación oficial. Revisa y tacha la exportación antes de pegarla y luego pregúntale a Claude qué aprendió.",
  "Las instrucciones personalizadas, los Projects y los Custom GPTs se trasladan copiando y pegando más un prompt de limpieza. Reconstruye solo los que realmente usas.",
  "Todo lo que deba aplicarse siempre va en Instructions o en las instrucciones del proyecto, no en la memoria importada, que es experimental.",
]} />

## Fuentes

- [Import and export your memory from Claude — Claude Help Center](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude): planes, los pasos de importación, la salvedad del enfoque laboral y la exportación de memoria.
- [Use Claude's personalization features — Claude Help Center](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features): Instructions de cuenta frente a instrucciones de proyecto y skills.
- [What are projects? — Claude Help Center](https://support.claude.com/en/articles/9517075-what-are-projects): Projects en todos los planes, conocimiento del proyecto y el rediseño en beta.
- [What are skills? — Claude Help Center](https://support.claude.com/en/articles/12512176-what-are-skills): qué es una skill y cómo la carga Claude.
- [Exporting your ChatGPT history and data — OpenAI Help Center](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data): pasos de exportación, los plazos de 7 días y 24 horas, y qué planes pueden exportar.

## Siguiente

- **Haz que el cambio se consolide** → [Instrucciones personalizadas](/docs/claude-app/custom-instructions) · [Projects](/docs/claude-app/projects) · [Memoria entre chats](/docs/claude-app/memory)
- **Lleva también tus prompts** → [Portar prompts entre modelos](/docs/models/porting-prompts-across-models)
- **¿Sigues usando ambos?** → [ChatGPT para usuarios de Claude](/docs/models/chatgpt-for-claude-users), el mismo mapa leído en la otra dirección

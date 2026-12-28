# Claude Fable 5.2: la guía de migración

> Source: https://derob98.github.io/ailmanac/es/docs/models/fable-5-2-field-guide · AILmanac (CC BY 4.0) · last verified 2026-11-10

Anthropic lanzó Claude Fable 5.2 y Mythos 5.2 el 9 de noviembre de 2026: la primera versión intermedia de un modelo estrella de Claude que cuesta MENOS que el modelo al que sustituye (8 $/40 $, un 20 % menos). Cuatro cambios incompatibles, una comprobación de prefijo que ahora se aplica a todas las cuentas, líneas de prompt que dejan de funcionar y una tabla oficial de benchmarks con dos filas que la prensa pasó por alto.

<LevelBadge level="intermediate" />

El **9 de noviembre de 2026** Anthropic lanzó **Claude Fable 5.2** (`claude-fable-5-2`) y su gemelo sujeto a verificación **Claude Mythos 5.2** (`claude-mythos-5-2`). Hay algo que hace a esta versión estructuralmente distinta de todos los modelos estrella de Claude anteriores: **es más barata que el modelo al que sustituye.** Fable 5.1 costaba 10 $ por millón de tokens de entrada y 50 $ por millón de salida; Fable 5.2 cuesta **8 $ y 40 $** —un recorte del 20 %— y genera la salida hasta un 30 % más rápido.

Esa es la parte fácil. La difícil es que el cambio más importante de esta versión **no** es una función nueva, y es el que más probablemente rompa una integración que funciona: la comprobación de prefijo de los bloques de razonamiento, que en Fable 5.1 solo daba error en cuentas creadas a partir del 31 de agosto de 2026, **ahora se aplica a todas las cuentas**. El código que edita el historial de la conversación lleva dos meses funcionando sin errores en una cuenta antigua. Devuelve un 400 tras cambiar el ID del modelo.

Esta página es la guía de migración: qué se rompe, qué da y qué no da el recorte de precio, qué líneas de prompt hay que borrar y cómo leer con honestidad los benchmarks de lanzamiento de Anthropic.

<Callout type="objectives" items={[
  "Pasar los cuatro cambios incompatibles por tu propio código, empezando por la comprobación de prefijo que acaba de extenderse a todas las cuentas",
  "Saber qué cambia el recorte del 20 % y qué no, y cuándo el modo rápido compensa pagar el doble de la tarifa",
  "Borrar las líneas de prompt que dejaron de funcionar en silencio, incluida «responde directamente sin deliberar»",
  "Usar la frase de propiedad que multiplica por cinco, aproximadamente, la frecuencia con la que el modelo fusiona código duplicado, y conocer su coste",
  "Leer la tabla de benchmarks de la propia Anthropic, incluidas las dos filas en las que Fable 5.2 no gana",
  "Decidir entre Fable 5.2, Opus 5.5 o seguir en Fable 5.1, y ejecutar la migración en orden",
]} />

<VerifyNote lastVerified="2026-11-10" source="https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2">
Los ID de modelo, las especificaciones, los cuatro cambios incompatibles, los precios, las tarifas del modo rápido, las recomendaciones de esfuerzo, las categorías de rechazo, los destinos de respaldo, el estado de retención y la disponibilidad proceden de la documentación oficial de Anthropic: ["What's new in Claude Fable 5.2"](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2), la [guía de migración](https://platform.claude.com/docs/en/models/fable-5-2/migration-guide), la [vista general de modelos](https://platform.claude.com/docs/en/models/overview) y [Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2), todas leídas el 10 de noviembre de 2026. Las cifras de benchmarks y la afirmación del «mismo modelo subyacente» son de la propia Anthropic, tomadas del [anuncio de lanzamiento](https://www.anthropic.com/claude-fable-and-mythos-5-2). Los hallazgos de comportamiento citados como porcentajes son resultados de pruebas internas de Anthropic tal como se publicaron, no mediciones independientes. Las cabeceras beta pueden cambiar de forma: vuelve a comprobarlas antes de publicar. Para la tabla de modelos actualizada, consulta [Modelos y precios actuales](/docs/whats-new/models-and-pricing).
</VerifyNote>

## La versión en un párrafo

Fable 5.2 es la sucesora de [Fable 5.1](/docs/models/fable-5-1-field-guide): el mismo nivel de clase Mythos por encima de Opus, el mismo contexto de 1M de tokens, la misma salida máxima de 128K, el mismo tokenizador (el introducido con Opus 4.7), el mismo razonamiento adaptativo siempre activo, el mismo comportamiento `stop_reason: "refusal"` dentro de la respuesta y el mismo requisito de retención de 30 días sin ZDR. La recomendación de Anthropic no cambia: **empieza con el Opus actual** —Opus 5.5— y recurre a Fable 5.2 «cuando tus evaluaciones con un modelo Claude Opus a mayor esfuerzo siguen sin cumplir tus requisitos». Lo nuevo: un recorte de precio del 20 %, salida hasta un 30 % más rápida, un modo rápido opcional a 2,5 veces la velocidad de tokens por el doble de precio, cuatro cambios incompatibles y una serie de cambios de prompting que hacen que varias líneas de tu prompt de sistema actual sean inútiles o activamente caras.

## Cuatro cambios incompatibles

Cada uno es un 400, no una degradación silenciosa. Trátalos en este orden: el primero es el que atrapa a quienes no hicieron nada mal.

### 1. La comprobación de prefijo ahora se aplica a todas las cuentas

Este es el cambio que hay que leer dos veces. Cada bloque de razonamiento de Fable 5.2 registra el estado de todo lo que había antes: el prompt `system`, el array `tools` y cada mensaje anterior. Si devuelves un bloque de razonamiento después de que cualquiera de ellos haya cambiado, la API rechaza la solicitud:

```text
The block is bound to a different conversation
```

En **Fable 5.1**, ese 400 solo se producía en cuentas creadas **a partir del 31 de agosto de 2026**. En **Fable 5.2 se produce en todas las cuentas, sea cual sea su antigüedad.** (Mythos 5.1 ya se comportaba así en la API de Claude, de modo que si vienes de Mythos, esta parte no es un cambio para ti.)

La consecuencia es concreta y desagradable: un arnés que reescribe el historial —inyecta un recordatorio en un turno anterior, recorta mensajes antiguos, cambia el prompt de sistema a mitad de sesión, reordena cualquier cosa— ha funcionado sin errores en una cuenta creada antes de esa fecha. Empieza a fallar en cuanto cambias el ID del modelo, y el fallo parece una regresión del modelo nuevo en lugar de un error latente en tu propio código.

:::danger[Pruébalo aunque Fable 5.1 nunca te haya dado error]
«Hoy funciona» no es una prueba. Si tu código construye el array `messages` por su cuenta, que no aparezca este error en Fable 5.1 puede significar solo que tu cuenta es anterior al 31 de agosto de 2026. Haz la prueba antes del cambio, no después.
:::

Estás a salvo sin cambios si se cumplen **todas** estas condiciones: `system` y `tools` permanecen idénticos durante toda la conversación; tu código solo *añade* a `messages`; y cada turno del asistente se devuelve exactamente como lo entregó la API, con cada bloque en su orden original. También estás a salvo si Claude Code, claude.ai, Claude Managed Agents o el Claude Agent SDK construyen tus solicitudes: entonces el ID del modelo es toda la migración.

El parche provisional, si necesitas publicar antes de poder arreglar la edición, es enviar la cabecera beta `thinking-binding-controls-2026-08-01` y establecer `thinking.block_binding.prefix_mismatch_behavior` en `"drop_block"`. La solicitud entonces tiene éxito y cada bloque descartado aparece en un array `input_transformations` de primer nivel. Trátalo como un parche y no como un ajuste: las propias pruebas de Anthropic descubrieron que, cuando se descartaba el razonamiento anterior en cada turno, el modelo **volvía a razonar desde cero y usaba más tokens de salida**. Mídelo en tus propias tareas antes de depender de ello.

Las soluciones duraderas son el conjunto de herramientas de solo añadir: [mensajes de sistema a mitad de conversación](/docs/api/mid-conversation-system-messages) para cambios de instrucciones, mensajes de sistema acotados al turno para recordatorios por turno, y compactación o edición de contexto —en concreto, una compactación que **no** conserve turnos anteriores tras el resumen— para acortar el historial.

### 2. Los bloques de razonamiento de Fable 5.2 son una puerta de un solo sentido

Fable 5.2 y Mythos 5.2 leen los bloques de razonamiento del otro, y leen los de Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.1, Mythos 5.1, Opus 5, Fable 5, Mythos 5 y modelos Opus/Sonnet/Haiku anteriores. **Ningún otro modelo lee los suyos.**

Así que pasar una conversación *a* Fable 5.2 conserva su razonamiento. Sacarla *de* Fable 5.2 pierde el razonamiento de cada turno que se ejecutó allí, y eso incluye Opus 5.5, Fable 5.1 y los dos destinos de respaldo de la propia Fable 5.2, Opus 4.8 y Opus 5. Si usas un enrutador, una degradación para ahorrar costes o un respaldo en el servidor ante rechazos, es un cambio de comportamiento real, no teórico.

El modo de fallo es silencioso: la API descarta el bloque ilegible antes de que el modelo lo vea, la solicitud tiene éxito y los bloques descartados no se facturan. Solo lo ves si envías la cabecera `thinking-binding-controls-2026-08-01` y lees `input_transformations`.

Hay una segunda vinculación además de la del modelo: **los bloques de razonamiento de Fable 5.2 solo funcionan en la cuenta que los produjo**, o en una cuenta vinculada a ella. La solicitud de otra cuenta tiene éxito con el bloque descartado en silencio, informado como `reason: "organization_binding_mismatch"` con la cabecera beta. Esto importa si mueves transcripciones entre entornos.

### 3. `computer_20251124` desaparece fuera de Bedrock

Fable 5.1 aceptaba el uso del ordenador de dos maneras: el conjunto de herramientas `computer_toolset_20260801` y la herramienta antigua `computer_20251124` tras la cabecera beta `computer-use-2025-11-24`. Fable 5.2 y Mythos 5.2 admiten **solo el conjunto de herramientas**. Declarar `computer_20251124` devuelve un 400 `invalid_request_error` en todas las plataformas **excepto Amazon Bedrock**, donde la herramienta antigua sigue funcionando como antes.

Conviene tener presente esa excepción de Bedrock si trabajas en varias plataformas: el mismo cuerpo de solicitud puede ser válido en Bedrock e inválido en la API de Claude.

### 4. Un ejecutor Fable 5.2 necesita un asesor Fable 5.2 o Mythos 5.2

Con la [herramienta de asesor](/docs/api/tool-use) en beta, el asesor debe ser al menos tan capaz como el ejecutor. Un ejecutor Fable 5.2 o Mythos 5.2 acepta **solo** `claude-fable-5-2` o `claude-mythos-5-2` como asesor; cualquier otro valor, incluidos Fable 5.1 y Mythos 5.1, devuelve un 400.

Aquí hay una trampa de orden que muerde una vez y confunde durante una hora. Cambiar el `model` del asesor **es una edición de `tools`**, lo que activa el cambio incompatible n.º 1. Haz el cambio de asesor en **conversaciones nuevas**, no a mitad de una existente. Y si solo quieres actualizar el asesor manteniendo tu ejecutor actual, ponlo en `claude-fable-5-2`: todos los modelos ejecutores lo aceptan.

Un detalle más si tu código lee el texto del consejo en lugar de limitarse a pasarlo: un asesor Fable 5.2 devuelve su consejo **cifrado**.

<Callout type="info" items={[
  "Dos reglas que NO son nuevas en la 5.2, pero siguen siendo los 400 más comunes: el razonamiento adaptativo está siempre activo (tanto thinking.type 'enabled' con budget_tokens como 'disabled' devuelven 400), y un tool_choice forzado ('any' o una herramienta con nombre) devuelve 400. Si vienes de Fable 5.1, Mythos 5.1 u Opus 5.5, ya gestionas ambas. Si vienes de Opus 5 o anteriores, ambas son cambios incompatibles para ti.",
]} />

## La migración, en orden

Anthropic publica un orden explícito. Síguelo: varios de estos pasos interactúan, y hacerlos desordenados obliga a repetir pruebas.

<Steps items={[
  {title: "Cambia el ID del modelo", body: "Establece model en claude-fable-5-2 (o claude-mythos-5-2). Si Claude Code, claude.ai, Managed Agents o el Agent SDK construyen tus solicitudes, has terminado: detente aquí. Claude Code ofrece un atajo /claude-api migrate para bases de código."},
  {title: "Establece el esfuerzo explícitamente en high y luego barre", body: "high es el valor predeterminado de la API. Fíjalo explícitamente de todos modos para que un cambio futuro del valor predeterminado no te lo mueva, y luego ejecuta tus evaluaciones también en medium y xhigh. NO arrastres un nivel ajustado en Fable 5.1 u Opus 5.5: los niveles se recalibran por modelo, así que la misma palabra significa una cantidad distinta de razonamiento."},
  {title: "Comprueba si tu código edita el historial", body: "Si tu código construye el array messages por su cuenta, ejecuta la prueba de la comprobación de prefijo aunque Fable 5.1 nunca haya devuelto el error en tu cuenta. Es el paso que la gente se salta porque producción parece estar bien."},
  {title: "Audita cada cambio de modelo", body: "Localiza cada sitio donde un enrutador, un respaldo o una degradación para ahorrar costes mueve una conversación entre modelos. Todos los modelos excepto Mythos 5.2 descartan los bloques de razonamiento de Fable 5.2, incluidos Opus 5.5 y Fable 5.1."},
  {title: "Pasa el uso del ordenador al conjunto de herramientas", body: "Sustituye computer_20251124 por computer_toolset_20260801 en todas partes salvo Bedrock, donde la herramienta antigua sigue funcionando."},
  {title: "Actualiza el asesor, en una conversación nueva", body: "Establece el model de la herramienta de asesor en claude-fable-5-2 o claude-mythos-5-2. Como esto edita tools, empieza una conversación nueva en lugar de cambiarlo a mitad de sesión."},
  {title: "Lee tus prompts antes de fiarte de tus evaluaciones", body: "Abre tus prompts de sistema, skills, archivos de agentes, archivos de memoria y textos del arnés, y borra o vuelve a probar las líneas de la siguiente sección. Varias cuestan ahora tokens para nada, y una cambia el comportamiento en una dirección que probablemente no quieres."},
  {title: "Ejecuta tu tarea agéntica más larga y vigila cinco comportamientos concretos", body: "Dónde el modelo se detiene pronto, pide aprobaciones que no necesita, se queda callado, delega más de lo que requiere la tarea o añade al código existente donde querías reestructurarlo. Aplica una corrección cada vez y mide su coste en tokens."},
]} />

## Las líneas de prompt que ahora debes borrar

Es la sección que se salta y que no debería. Anthropic documenta varias instrucciones escritas para modelos anteriores que, en Fable 5.2, o dejaron de funcionar o ahora te cuestan dinero.

**«Responde directamente sin deliberar» ya no funciona.** Fable 5.1 solía respetar una línea así. En las pruebas de Anthropic, **no impidió que Fable 5.2 razonara con esfuerzo `medium` o superior**, y con `high` o más el modelo razona antes de casi cada respuesta, incluso ante un saludo. La solución no es una frase mejor, sino un **nivel de esfuerzo más bajo para esos turnos**. Borra la línea y cambia el mando.

**Un presupuesto de tokens escrito en tu prompt te cuesta dinero.** Algunos arneses le dicen al modelo en el prompt cuántos tokens puede usar la tarea y cuántos le quedan. En las pruebas de Anthropic con tareas de programación en `high` y `xhigh`, **quitar un presupuesto grande redujo el coste con un rendimiento equivalente**. (Esto se refiere al *texto en tu prompt*, no a la función beta de presupuestos de tareas de la API, que las pruebas no cubrieron.)

**Instrucciones permanentes de delegar.** Las líneas que empujan trabajo a subagentes se acumulan en prompts de sistema, skills y archivos de agentes. Fable 5.2 delega con facilidad en un arnés cuyos prompts lo invitan, y Anthropic señala que los subagentes pueden suponer una gran parte de lo que cuesta una sesión. Lee esos archivos antes de migrar y comprueba en qué modelo ejecuta tu arnés los subagentes por defecto.

**Los límites de estilo estrictos vuelven la prosa entrecortada.** Fable 5.2 sigue de cerca las reglas de estilo, así que una regla como «una instrucción por frase, en 20 palabras o menos» se cumple ahora con la literalidad suficiente para hacer daño.

**Las líneas «da esa respuesta por cerrada» de la guía de Opus 5.5.** Esas dos frases sí reducen el razonamiento de Fable 5.2 en las preguntas de seguimiento con esfuerzo `high`, y en las pruebas de Anthropic también hicieron al modelo **mucho menos propenso a señalar errores en sus respuestas anteriores.** Es un mal trato en la mayoría de las aplicaciones. Déjalas fuera donde quieras que el modelo siga revisando su propio trabajo.

**Cautelas acumuladas.** Este punto es sutil y específico de lo atentamente que la 5.2 sigue las instrucciones. Las reglas prudentes se acumulan donde el contexto se arrastra —archivos de memoria, notas, archivos de instrucciones, mensajes entre agentes—, y algunas las escribió el propio modelo. Las cifras de Anthropic: con una docena de notas de sesiones anteriores, una de las cuales decía que nunca se reintentara, el modelo reintentaba tras una herramienta ocupada en unos **cuatro intentos de cada diez, frente a casi todos** sin esas notas. Un «detente en el primer error» de un agente revisor en el contexto bastó para que Fable 5.2 dejara de reintentar en aproximadamente un tercio de los intentos, en una configuración donde **Fable 5.1 y Opus 5.5 reintentaban ambas**.

La solución que de verdad funciona es contraintuitiva: **escribe la excepción en la propia regla**, en lugar de añadir una línea aparte que conceda la excepción. Con una regla «nunca» a secas, cuando una persona responsable había aprobado el paso, el modelo lo daba en aproximadamente **uno de cada diez intentos**; una línea aparte que dijera que un paso aprobado tiene luz verde apenas lo movió; reescribir la propia regla para decir que primero se obtenga luz verde lo llevó a unos **nueve de cada diez**.

## Dos añadidos al prompt que se ganan sus tokens

### Termina toda la tarea

Fable 5.2 a veces termina un turno antes de acabar el trabajo: cierra con una lista de lo que queda, una oferta de continuar o una parada ante un obstáculo corriente como un tiempo de espera agotado. Ocurre más con esfuerzo `low` y `medium`. Anthropic publica un texto de prompt de sistema para esto y su efecto medido en sesiones reproducidas de un producto de programación agéntica con esfuerzo `medium`: **aproximadamente la mitad de sesiones terminaron con trabajo factible pendiente**, a cambio de **un 30 % más de tokens de salida**.

<PromptCard title="Termina toda la tarea — añadido al prompt de sistema">
{`# Finishing work
Please avoid stopping while you still owe work the user asked for. Be persistent and do not stop unless needed.

While status notes are welcome, as is clarifying with the user on open decisions, carry on with work that does not depend on the user's answer without unnecessary stops.

If you notice yourself inviting the user to redirect you or offering to wait, instead proceed on the next part of the task. You may meet ordinary obstacles like errors, timeouts, locked files, empty results or failing tools. Diagnose them first, and when they are not real blockers, work through them with the access you have (wait and retry, fix the request, use another tool or source) rather than stopping unnecessarily.

If someone clearly decided something is a hard blocker, such as a file marked not to be touched, access that was intentionally withheld, or a safety guardrail, leave it alone, say plainly what you found, and look for another safe way to finish the task. Stopping before the task is complete is very rarely merited, as in when the task can't move forward without user input, or where the blocker is deliberate and should not be worked past. This does not override the need for confirmation on risky or destructive actions.`}
</PromptCard>

La idea estructural que conviene conservar al adaptarlo: **separa dos tipos de obstáculo**. Los fallos corrientes —errores, tiempos de espera, herramientas ocupadas— se diagnostican y se superan. Los bloqueos deliberados —un archivo marcado como intocable, un acceso retenido a propósito, una barrera de seguridad— se dejan en paz y se informa de ellos. Anthropic señala también que el texto eliminó la mayoría de los finales que piden permiso, pero **no** los finales que enumeran lo pendiente y se detienen.

Una consecuencia para el diseño: como el modelo ahora pregunta menos, **conserva tu propio paso de confirmación para acciones arriesgadas o irreversibles.** El prompt no sustituye a una barrera.

### Di de quién es el código

Este es el efecto medido más llamativo de toda la versión, y es una sola frase. Fable 5.2 responde de cerca a lo que el prompt dice sobre quién es el dueño del código. Cuando el prompt no decía nada sobre la propiedad, o presentaba la base de código como ajena, el modelo tendía a **añadir a la estructura existente aunque eso duplicara código**, y a **informar de problemas cercanos en lugar de arreglarlos**.

<PromptCard title="Propiedad del código — una frase, efecto medido">
{`This codebase is yours: what it's for and how it's built are your call, and you'll keep building on it.`}
</PromptCard>

Las cifras de Anthropic en tareas pequeñas de programación: el modelo fusionó código duplicado en aproximadamente **la mitad** de los intentos con esta frase, y en **menos de una décima parte** sin ella. El efecto se mantuvo incluso cuando la frase estaba dentro de un prompt de sistema largo.

Ahora la factura, porque esto es un compromiso y no una ganancia gratuita. Con la frase, el modelo usó aproximadamente **1,5 veces los tokens de salida**, hizo varios cambios que nadie pidió (muchos de ellos pruebas y documentación nuevas) y —dejando aparte las correcciones de errores— **cambió el comportamiento de una función existente en uno de cada seis a diez intentos**, más a menudo con esfuerzo alto. Su resumen final mencionaba los cambios grandes pero solía omitir los pequeños.

:::warning[Revisa el diff, no el resumen]
Ese último hallazgo es el operativo: el resumen del propio modelo no es un registro de cambios completo de lo que hizo. Y ten en cuenta que un límite de alcance en otra parte del prompt **no** anula esta frase: con «Sin refactorizaciones, renombrados ni limpiezas de paso» antes en el mismo prompt, el modelo seguía fusionando código duplicado en aproximadamente un tercio de los intentos. Deja la frase fuera por completo donde el usuario sea el dueño del código y quiera cambios mínimos.
:::

## Esfuerzo: empieza en high y conoce para qué sirve cada nivel

Fable 5.2 admite los cinco niveles de esfuerzo y usa **`high`** por defecto en la API de Claude. Anthropic lo plantea así: **la mayor parte de la ganancia de capacidad ya está presente en `high`**, y por encima las ganancias son desiguales y dependen de la tarea.

| Nivel | Para qué lo recomienda Anthropic |
|---|---|
| `low` | Conversación rápida, tareas bien especificadas, trabajo de alto volumen, subagentes rápidos. Las puntuaciones aquí quedaron **cerca de las de Fable 5.1 con niveles de esfuerzo más altos**. |
| `medium` | Programación interactiva, chat, trabajo de conocimiento cotidiano. |
| `high` | Programación difícil, investigación, trabajo agéntico, ejecuciones largas sin supervisión. El valor predeterminado. Los turnos tardan notablemente más que en `medium`. |
| `xhigh` | Tu trabajo de programación y agéntico más difícil y de larga duración, *donde hayas medido una mejora*. Subió ligeramente las puntuaciones internas de programación y usó muchos más tokens. |
| `max` | Medir el techo, o problemas abiertos como el descubrimiento científico y las matemáticas, donde el tiempo y los tokens no importan. |

Tres comportamientos que conviene tener presentes al elegir nivel. El modelo es **más propenso a detenerse pronto con menos esfuerzo**, así que combina el trabajo agéntico en `low`/`medium` con el texto «termina toda la tarea» de arriba. Con `high` o más **razona antes de casi cada respuesta**, así que envía los turnos fáciles a un nivel inferior en lugar de intentar quitar el razonamiento con el prompt. Y **el esfuerzo apenas cambia la longitud de la respuesta**: eso es trabajo de prompting, no un mando.

Puedes mezclar niveles en un mismo flujo: planificar en `medium` y subir el esfuerzo para el tramo largo sin supervisión. Para cambiar de nivel a mitad de conversación *sin* reiniciar la caché de prompts, usa el esfuerzo por mensaje (beta, `mid-conversation-output-config-2026-07-01`); establecer un nuevo `effort` de primer nivel reinicia la caché. Más detalle: [Ajuste del esfuerzo](/docs/api/effort-tuning) y [Razonamiento y esfuerzo](/docs/api/thinking-and-effort).

## Lo que de verdad compra el recorte de precio

| | Fable 5.1 | Fable 5.2 | Fable 5.2 modo rápido |
|---|---|---|---|
| Entrada base | 10 $ / MTok | **8 $ / MTok** | 16 $ / MTok |
| Salida | 50 $ / MTok | **40 $ / MTok** | 80 $ / MTok |
| Lecturas de caché | 0,25 $ / MTok | **0,20 $ / MTok** | — |
| Escrituras de caché de 5 min | — | 10 $ / MTok | — |
| Escrituras de caché de 1 h | — | 16 $ / MTok | — |
| Lotes | — | 4 $ entrada / 20 $ salida | — |

Tres cosas que sacar de esa tabla. **El multiplicador de lectura de caché no cambió**: sigue siendo 0,025 veces la entrada base, la misma proporción que introdujo Fable 5.1, así que el ahorro de titular es un 20 % lineal en todo, no una historia nueva de caché. **Los lotes son el habitual 50 % de descuento**, lo que deja la entrada de Fable 5.2 por lotes al precio de Opus 5.5 sin lotes. Y **el modo rápido cuesta exactamente el doble de la tarifa estándar** por una generación de tokens «hasta 2,5 veces» más rápida, lo que lo convierte en una compra de latencia con un rendimiento más o menos en equilibrio o ligeramente favorable: merece la pena cuando hay una persona esperando, no como valor predeterminado.

El modo rápido de Fable 5.2 está disponible en la API de Claude, en las dos vías de Google Cloud y en Microsoft Foundry (donde es un **ID de modelo distinto**, `claude-fable-5-2-fast`, para despliegues alojados por Anthropic). Anthropic también lo lista en Claude Code.

:::tip[El modelo estrella más barato sigue sin ser la opción barata]
Opus 5.5 cuesta 4 $ / 20 $ —la mitad que Fable 5.2— y Opus 5.6, que lo sustituyó como punto de partida recomendado por Anthropic el 21 de diciembre de 2026, tiene el mismo precio de lista ([guía de Opus 5.6 y Sonnet 5.6](/docs/models/opus-5-6-sonnet-5-6-field-guide)). El recorte reduce la diferencia; no cambia el consejo. Recurre a Fable 5.2 cuando tus evaluaciones con Opus a mayor esfuerzo se queden cortas, y consulta [Modelos y precios actuales](/docs/whats-new/models-and-pricing) para las cifras al día.
:::

## Cómo leer con honestidad los benchmarks de lanzamiento

Anthropic publicó una tabla comparativa en el lanzamiento. Aquí está, tal como se publicó, y después las tres cosas que merece la pena notar.

| Benchmark | Fable 5.2 | Fable 5.1 | Opus 5.5 | GPT-6 Astra | Gemini 4 Carbon |
|---|---|---|---|---|---|
| FrontierCode 2.0 (programación agéntica) | 49,1 % *(xhigh)* | 41,1 % *(medium)* | 45,5 % | 42,8 % | — |
| FrontierSWE v2 (programación agéntica) | 69,9 % | 56,3 % | 62,3 % | 65,5 % | 61,2 % |
| AutomationBench (flujos de negocio) | 51,4 % | 31,4 % | 42,5 % | 41,4 % | **53,9 %** |
| Terminal-Bench-Science 0.1 | 74,6 % | 52,6 % | 58,7 % | 68,1 % | 64,8 % |
| WANDR (búsqueda agéntica, relajada) | 82,1 % | 68,7 % | 72,3 % | — | — |
| OSWorld 2.1 (uso del ordenador, parcial) | 89,3 % | 83,5 % | 87,2 % | 79,5 % | 81,5 % |
| RoboDojo Sim (robótica) | 64,9 % | 27,6 % | 39,4 % | 29,8 % | — |
| AA-Briefcase v1.1 (rúbrica) | 66,1 % | 61,5 % | 61,2 % | 52,0 % | 61,8 % |
| AA-Briefcase v1.1 (Elo) | 1785 | 1669 | **1800** | 1569 | 1611 |
| Remote Labor Index | 41,3 % *(high)* | 17,9 % | 21,3 % | 20,8 % | — |
| Humanity's Last Exam (con herramientas) | 74,2 % | 65,6 % | 67,7 % | 57,2 % | — |
| Chartography (gráficos visuales, sin herramientas) | 73,4 % | 44,8 % | 64,4 % | 71,0 % | 72,5 % |

**Primero: la fila principal de programación compara niveles de esfuerzo distintos.** El 49,1 % de Fable 5.2 en FrontierCode 2.0 es con `xhigh`; el 41,1 % de Fable 5.1 es con `medium`. Anthropic lo indica en sus propias notas al pie, y la mayor parte de la cobertura eliminó las etiquetas. No es una cifra inventada: simplemente no es el salto de 8 puntos con los mismos ajustes que parece. La fila FrontierSWE v2 (69,9 % frente a 56,3 %) no tiene esa salvedad y es la comparación de programación más limpia.

**Segundo: Fable 5.2 no arrasa.** Gemini 4 Carbon la supera en AutomationBench (53,9 % frente a 51,4 %) y —la fila que nadie citó— **Opus 5.5 la supera en el Elo de AA-Briefcase, 1800 a 1785**, aunque Fable 5.2 gana la puntuación de rúbrica del mismo benchmark, 66,1 % a 61,2 %. Una puntuación de rúbrica y un Elo cara a cara miden cosas distintas, y aquí discrepan. Si tu carga de trabajo es trabajo de conocimiento y no programación de largo horizonte, esa discrepancia es la línea más relevante para decidir de la tabla, y apunta a ejecutar tus propias evaluaciones en lugar de actualizar por la fuerza de un anuncio de lanzamiento.

**Tercero: los mayores saltos están en los dominios más estrechos.** RoboDojo Sim más que se duplica (27,6 % → 64,9 %) y Remote Labor Index más que se duplica (17,9 % → 41,3 %). Impresionante, y también las filas con menos probabilidad de predecir algo sobre tu aplicación. La lección general y la lista de seis preguntas: [Cómo leer un benchmark de IA sin dejarte engañar](/docs/models/reading-ai-benchmarks).

Por el lado de Mythos, la tabla de Anthropic la puntúa ligeramente por encima de Fable 5.2 justo donde actúan las salvaguardas: **76,3 %** en CyScenarioBench, **89,6 %** en CVE Rediscovery, **85,1 %** en diseño de aglutinantes de novo en 24 horas, **75,3 %** en Terminal-Bench-Science 0.1.

## Fable 5.2 frente a Mythos 5.2

La propia declaración de Anthropic es el marco más claro disponible y merece citarse en lugar de parafrasearse: «Claude Fable y Claude Mythos son el mismo modelo subyacente. Fable tiene sólidas salvaguardas de ciberseguridad y biología para protegerse del uso indebido, lo que nos permite ponerlo a disposición de todos los usuarios».

Así que Mythos 5.2 no es un modelo más grande. Son los mismos pesos sin las salvaguardas de ciberseguridad y biología, disponibles solo para organizaciones verificadas mediante programas como el **Cyber Verification Program**. Anthropic afirma también que las salvaguardas de Fable 5.2 son «tan robustas como las de Fable 5.1 pero producen menos bloqueos innecesarios», de modo que si trabajo legítimo de seguridad o ciencias de la vida activaba los clasificadores en la 5.1, la tasa de falsos positivos debería ser menor antes de que plantees solicitar acceso.

En la práctica: las dos leen los bloques de razonamiento de la otra, así que mover una conversación entre ellas mantiene intacto su razonamiento. Si un rechazo bloquea trabajo legítimo, el camino es un programa de verificación, no un rodeo con el prompt.

## Rechazos y respaldo

Fable 5.2 rechaza dentro de la respuesta: **HTTP 200** con `stop_reason: "refusal"` y un objeto `stop_details` que nombra la categoría. Cinco categorías:

- `cyber` — podría facilitar el desarrollo de malware o exploits
- `bio` — podría facilitar daño biológico, como métodos de laboratorio peligrosos
- `frontier_llm` — podría ayudar a desarrollar modelos de IA competidores
- `reasoning_extraction` — pide al modelo que reproduzca su razonamiento interno en el texto de la respuesta
- `general_harms` — otra área de la política de uso

Dos notas operativas. Los destinos de respaldo permitidos en el servidor para Fable 5.2 son **Opus 4.8 y Opus 5**, y ambos, según el cambio incompatible n.º 2, no pueden leer los bloques de razonamiento de Fable 5.2, así que un respaldo pierde el razonamiento de la conversación. Y **`reasoning_extraction` no tiene respaldo recomendado**, así que ese rechazo se mantiene; la solución es dejar de pedir razonamiento en el texto de la respuesta y leerlo de los bloques de razonamiento con `display: "summarized"`.

## Una contradicción entre fuentes, informada en lugar de resuelta

A 10 de noviembre de 2026, dos páginas oficiales de Anthropic describen de forma distinta el estado de Fable 5.1. La [vista general de modelos](https://platform.claude.com/docs/en/models/overview) lista `claude-fable-5-1` en **«Legacy models (still available)»**. La tabla de estados de [obsolescencia de modelos](https://platform.claude.com/docs/en/about-claude/model-deprecations) la lista como **Active**, sin obsolescencia anunciada y con un suelo de retirada no anterior al 1 de septiembre de 2027.

Son conciliables más que contradictorias, y la distinción es útil: en el vocabulario de ciclo de vida de Anthropic, **Legacy** significa «dejará de recibir actualizaciones y podría quedar obsoleto en el futuro», un peldaño antes de **Deprecated**, que es cuando se asigna una fecha de retirada. La agrupación de la vista general es la señal editorial; la tabla de estados es la contractual. Anthropic se compromete a dar al menos **60 días de preaviso** antes de retirar un modelo publicado, y ese plazo empieza cuando se envía el aviso.

En cualquier caso, no hay motivo para demorarse: Fable 5.1 cuesta ahora **más** que su sucesora. Seguimiento completo del ciclo de vida: [Vigilancia de obsolescencia y migración](/docs/whats-new/deprecations).

## Errores comunes

- **Tomar «funciona en Fable 5.1» como prueba de que tu manejo del historial es correcto.** Puede que solo pruebe que tu cuenta es anterior al 31 de agosto de 2026. Es la forma más probable en que esta migración te muerda.
- **Usar `"drop_block"` como arreglo en lugar de como parche.** Convierte un 400 en una factura: razonamiento descartado significa que el modelo vuelve a razonar.
- **Arrastrar un nivel de esfuerzo.** La misma palabra significa una cantidad distinta de razonamiento en otro modelo. Vuelve a barrer.
- **Dejar líneas de «responde directamente» en el prompt.** Ya no funcionan con `medium` o más y siguen costando tokens. Baja el esfuerzo en su lugar.
- **Añadir la frase de propiedad del código a una base de código que es del usuario.** Multiplica por cinco, aproximadamente, la fusión de duplicados, eleva los tokens de salida ~1,5 veces y cambia el comportamiento de funciones existentes en uno de cada seis a diez intentos. Es lo correcto para algunos repositorios y lo incorrecto para la mayoría del trabajo de clientes.
- **Cambiar el `model` del asesor a mitad de conversación.** Edita `tools`, así que activa la comprobación de prefijo. Solo en conversaciones nuevas.
- **Leer el resumen final del modelo como un diff completo.** Las propias pruebas de Anthropic dicen que los cambios pequeños quedan fuera.
- **Actualizar basándote en la tabla de lanzamiento.** Dos filas van en contra de Fable 5.2, una de ellas frente a Opus 5.5 a menos de la mitad del precio.

## Compruébalo tú mismo

<Quiz questions={[
  {
    q: "Tu agente lleva dos meses en Fable 5.1 sin errores e inyecta un recordatorio de estado en el turno de usuario anterior en cada solicitud. Cambias el ID a claude-fable-5-2 y empiezas a recibir 400. ¿Qué ha pasado?",
    options: [
      "Fable 5.2 eliminó por completo la compatibilidad con ediciones de turnos de usuario, sin alternativa",
      "La comprobación de prefijo de los bloques de razonamiento, que en Fable 5.1 solo daba error en cuentas creadas a partir del 31 de agosto de 2026, se aplica a todas las cuentas en Fable 5.2",
      "El ID del modelo es incorrecto: necesita un sufijo de fecha",
      "Los recordatorios ahora deben enviarse como resultados de herramienta"
    ],
    answer: 1,
    explain: "Es el cambio incompatible n.º 1 y el fallo de migración más probable. Editar cualquier cosa antes de un bloque de razonamiento lo invalida; en Fable 5.1 el 400 resultante solo saltaba en cuentas más nuevas, de modo que las cuentas antiguas ejecutaban un error latente sin problemas. La solución duradera es un historial de solo añadir (mensajes de sistema acotados al turno para recordatorios por turno); el parche es prefix_mismatch_behavior: \"drop_block\", que cuesta tokens de salida porque el modelo vuelve a razonar."
  },
  {
    q: "Usas un enrutador que envía los turnos difíciles a Fable 5.2 y los baratos a Opus 5.5 en la misma conversación. ¿Qué pasa con el razonamiento?",
    options: [
      "Nada: Opus 5.5 es más nuevo que Fable 5.1, así que lee los bloques de Fable 5.2",
      "La solicitud falla con un 400 hasta que actives una cabecera beta",
      "Opus 5.5 descarta los bloques de razonamiento de Fable 5.2 antes de que el modelo los vea; la solicitud tiene éxito, el descarte no se factura y es silencioso salvo que envíes thinking-binding-controls-2026-08-01 y leas input_transformations",
      "Los bloques se convierten en bloques de texto y se facturan como entrada"
    ],
    answer: 2,
    explain: "La conservación es de un solo sentido. Fable 5.2 lee los bloques de modelos anteriores; solo Fable 5.2 y Mythos 5.2 leen los de Fable 5.2. Opus 5.5 y Fable 5.1 los descartan ambos, igual que Opus 4.8 y Opus 5, que son los propios destinos de respaldo de Fable 5.2, así que un respaldo por rechazo también pierde el razonamiento."
  },
  {
    q: "En la tabla de lanzamiento de Anthropic, ¿qué fila argumenta EN CONTRA de pasar trabajo de conocimiento de Opus 5.5 a Fable 5.2?",
    options: [
      "FrontierSWE v2, donde Opus 5.5 puntúa más alto",
      "AA-Briefcase v1.1 Elo, donde Opus 5.5 puntúa 1800 frente a los 1785 de Fable 5.2, aunque Fable 5.2 gana la puntuación de rúbrica del mismo benchmark",
      "Humanity's Last Exam, donde Fable 5.2 pierde ante GPT-6 Astra",
      "RoboDojo Sim, donde la mejora es la menor"
    ],
    answer: 1,
    explain: "La puntuación de rúbrica y el Elo cara a cara del mismo benchmark discrepan, y el Elo favorece a Opus 5.5 a menos de la mitad del precio. Gemini 4 Carbon también supera a Fable 5.2 en AutomationBench (53,9 % frente a 51,4 %). Aparte, la fila principal de FrontierCode 2.0 compara Fable 5.2 con xhigh con Fable 5.1 con medium: etiquetado por Anthropic, omitido por la mayoría de la cobertura."
  },
  {
    q: "El prompt de sistema de una base de código de cliente dice «Sin refactorizaciones, renombrados ni limpiezas de paso». Un compañero añade la frase de propiedad del código para mejorar la estructura. ¿Qué cabe esperar?",
    options: [
      "Nada: el límite de alcance anterior anula la frase de propiedad",
      "Un 400, porque las dos instrucciones entran en conflicto",
      "El modelo sigue fusionando código duplicado en aproximadamente un tercio de los intentos, usa ~1,5 veces los tokens de salida y puede cambiar el comportamiento de funciones existentes en uno de cada seis a diez intentos",
      "La frase de propiedad solo se aplica cuando es la primera línea del prompt"
    ],
    answer: 2,
    explain: "Anthropic probó exactamente esta combinación: el límite de alcance no anula la frase de propiedad. En trabajo de cliente donde el usuario es dueño del código y quiere cambios mínimos, deja la frase fuera en lugar de intentar acotarla, y revisa el diff en lugar del resumen final del modelo, que omite los cambios pequeños."
  }
]} />

## Términos que conviene recordar

<Flashcards cards={[
  {front: "Comprobación de prefijo", back: "La prueba de la API de si algo anterior a un bloque de razonamiento cambió desde que el modelo lo produjo: system, tools o un mensaje anterior. En Fable 5.2 una infracción devuelve el 400 «The block is bound to a different conversation» en TODAS las cuentas; en Fable 5.1 solo en cuentas creadas a partir del 31 de agosto de 2026."},
  {front: "prefix_mismatch_behavior: \"drop_block\"", back: "Ajuste beta (thinking-binding-controls-2026-08-01) que descarta los bloques de razonamiento no válidos y tiene éxito en lugar de dar error, informando de cada uno en un array input_transformations de primer nivel. Un parche: razonamiento descartado significa que el modelo vuelve a razonar y sube los tokens de salida."},
  {front: "computer_toolset_20260801", back: "El conjunto de herramientas de uso del ordenador que exige Fable 5.2. La herramienta anterior computer_20251124 devuelve 400 en todas las plataformas excepto Amazon Bedrock, donde sigue funcionando."},
  {front: "Regla de emparejamiento del asesor", back: "Un ejecutor Fable 5.2 o Mythos 5.2 acepta solo claude-fable-5-2 o claude-mythos-5-2 como asesor. Cambiar el model del asesor edita tools, así que hazlo en conversaciones nuevas. Todo ejecutor acepta un asesor Fable 5.2."},
  {front: "Modo rápido", back: "Modo opcional de Fable 5.2 / Mythos 5.2: hasta 2,5 veces los tokens de salida por segundo por exactamente 2 veces la tarifa (16 $ entrada / 80 $ salida). En Microsoft Foundry es un ID de modelo distinto, claude-fable-5-2-fast."},
  {front: "Fable frente a Mythos", back: "Anthropic: «el mismo modelo subyacente». Fable lleva las salvaguardas de ciberseguridad y biología que permiten ofrecerlo a todos; Mythos es la versión sin ellas, para organizaciones verificadas mediante programas como el Cyber Verification Program. Leen los bloques de razonamiento del otro."},
  {front: "reasoning_extraction", back: "La única categoría de rechazo de Fable 5.2 sin respaldo recomendado en el servidor, por lo que el rechazo se mantiene. Se activa al pedir al modelo que reproduzca su razonamiento interno en el texto de la respuesta; lee en su lugar los bloques de razonamiento con display: \"summarized\"."},
  {front: "Legacy frente a Deprecated", back: "En el vocabulario de ciclo de vida de Anthropic: Legacy = ya no recibe actualizaciones, podría quedar obsoleto más adelante. Deprecated = no recomendado, con fecha de retirada asignada. Fable 5.1 figura ahora como Legacy en la vista general de modelos pero como Active en la tabla de estados."},
]} />

## Conclusiones

<Callout type="takeaways" items={[
  "Que la comprobación de prefijo se extienda a todas las cuentas es el riesgo principal, no una función: el código que edita el historial de la conversación funcionaba sin errores en una cuenta antigua con Fable 5.1 y devuelve un 400 tras el cambio. Pruébalo aunque nunca hayas visto el error.",
  "Es la primera versión intermedia de un modelo estrella de Claude más barata que su predecesora: 8 $/40 $ frente a 10 $/50 $, con el multiplicador de lectura de caché sin cambios en 0,025. No hay argumento de precio para quedarse en Fable 5.1.",
  "Sigue sin ser la opción barata: Opus 5.6, punto de partida recomendado por Anthropic desde el 21 de diciembre de 2026 (sustituyendo a Opus 5.5), cuesta la mitad. Recurre a Fable 5.2 cuando tus evaluaciones con Opus a mayor esfuerzo se queden cortas.",
  "Borra antes de añadir: «responde directamente sin deliberar» ya no funciona con esfuerzo medium o superior, un presupuesto de tokens escrito en el prompt aumentó el coste con el mismo rendimiento, y las líneas «da esa respuesta por cerrada» de Opus 5.5 hacen al modelo mucho menos propenso a señalar sus propios errores anteriores.",
  "La frase de propiedad del código es la línea de mayor impacto de la versión y un compromiso real: la fusión de duplicados pasa de menos de una décima parte de los intentos a aproximadamente la mitad, con ~1,5 veces los tokens de salida y cambios de comportamiento no pedidos en uno de cada seis a diez intentos. Correcta para tu propio repositorio, incorrecta para la mayoría del trabajo de clientes.",
  "Lee la tabla de lanzamiento con sus notas al pie: la fila principal de FrontierCode 2.0 compara xhigh con medium, Gemini 4 Carbon gana AutomationBench y Opus 5.5 gana el Elo de AA-Briefcase a menos de la mitad del precio.",
]} />

## Siguiente

- [Claude Fable 5.1: qué cambió y cómo migrar](/docs/models/fable-5-1-field-guide) — la versión que esta sustituye, y de dónde vienen las reglas del razonamiento siempre activo y de `tool_choice` forzado
- [Claude Opus 5.6 y Sonnet 5.6: la guía](/docs/models/opus-5-6-sonnet-5-6-field-guide) — Opus 5.6 es el modelo con el que Anthropic te dice ahora que empieces, a la mitad de precio
- [Claude Opus 5.5: la guía](/docs/models/opus-5-5-field-guide) — el Opus anterior y la columna de comparación en la tabla de lanzamiento de Fable 5.2
- [Cómo leer un benchmark de IA sin dejarte engañar](/docs/models/reading-ai-benchmarks) — la lista de comprobación detrás de la lectura de la tabla de lanzamiento en esta página

# Ajuste del effort: 5 niveles, valores por defecto por modelo y la trampa de la caché

> Source: https://derob98.github.io/ailmanac/es/docs/api/effort-tuning · AILmanac (CC BY 4.0) · last verified 2026-12-27

El parámetro effort de julio de 2026 tiene cinco niveles — low, medium, high, xhigh, max — y va dentro de output_config, no en el nivel superior. Afecta a las llamadas a herramientas (no solo al razonamiento), invalida la caché de prompts si se cambia a mitad de conversación, y cada modelo tiene un punto de partida recomendado distinto. La guía práctica de ajuste.

<LevelBadge level="intermediate" />

El **22 de julio de 2026** Anthropic integró `effort` en la configuración del modelo de Claude Managed Agents, cerrando el círculo de un control que la Messages API ha ampliado discretamente a cinco niveles. Si todavía copias `effort="high"` en el nivel superior de `messages.create` desde una entrada de blog de principios de 2026, tu solicitud parece válida, pero Claude puede no estar respetando el campo que crees: el parámetro vive ahora dentro de `output_config`, y la API solo aplica los niveles documentados en la ficha del modelo.

Esta es la guía práctica de ajuste: dónde va realmente `effort` en una solicitud, qué hacen de verdad los cinco niveles (cambian el número de llamadas a herramientas, no solo la profundidad de razonamiento), los valores por defecto por modelo que sorprenden, y la trampa que infla el gasto en silencio: cambiar el effort a mitad de conversación invalida la caché de prompts.

<Callout type="objectives" items={[
  "Colocar bien el campo effort — dentro de output_config en la Messages API, en el objeto model en Managed Agents, mediante /effort o CLAUDE_CODE_EFFORT_LEVEL en Claude Code",
  "Elegir un nivel inicial por modelo — high es el valor por defecto de la API en la mayoría de los modelos pero NO en Opus 5.6, Opus 5.5, Sonnet 5.6 y Haiku 5.5, que usan medium, y el effort inicial recomendado varía además (Sonnet 5.5 medium para código agéntico, Sonnet 4.6 medium, Opus 4.7/4.8 xhigh, Fable 5.1 high)",
  "Entender que el effort afecta a TODOS los tokens — texto, llamadas a herramientas y (cuando está activo) el razonamiento — así que bajar el effort reduce el número de llamadas a herramientas, no solo la verbosidad",
  "Evitar la trampa de la caché — variar el effort dentro de una misma conversación invalida el prompt caching y puede duplicar la factura en silencio",
  "Conocer la superficie de effort de Claude Code — /effort, ultrathink (un turno), ultracode (xhigh + permiso multiagente permanente), sobrescritura con la variable de entorno CLAUDE_CODE_EFFORT_LEVEL",
]} />

<VerifyNote lastVerified="2026-12-27" source="https://platform.claude.com/docs/en/build-with-claude/effort">
Verificado contra la documentación oficial de Anthropic sobre effort. Los valores por defecto por modelo, las listas de disponibilidad de `xhigh`/`max`, y el estado beta y la cobertura de modelos del effort por mensaje cambian entre versiones — vuelve a comprobar la fuente antes de fijar comportamiento en producción.
</VerifyNote>

## Los cinco niveles (y dónde encaja «ultracode»)

La escala de effort a 22 de julio de 2026 tiene **cinco** valores que acepta la API:

| Nivel | Qué hace | Cuándo usarlo |
|---|---|---|
| `low` | El más eficiente. Ahorro significativo de tokens con cierta reducción de capacidad. Menos llamadas a herramientas, confirmaciones escuetas, sin preámbulo. | Clasificación simple, cargas de alto volumen, chat, UX sensible a la latencia, subagentes con tareas acotadas |
| `medium` | Equilibrado. Ahorro moderado de tokens frente a high. | Tareas agénticas que necesitan equilibrio entre velocidad, coste y calidad; paso económico por debajo de high |
| `high` | Alta capacidad. **Equivale a omitir el parámetro — en todos los modelos salvo Opus 5.6, Opus 5.5, Sonnet 5.6 y Haiku 5.5, que usan `medium` por defecto.** | Razonamiento complejo, programación difícil, tareas agénticas donde la calidad importa más que la velocidad |
| `xhigh` | Capacidad ampliada para trabajo de largo recorrido. Espera un uso de tokens notablemente mayor que con high. | Tareas agénticas y de código de larga duración (30+ min), presupuestos de tokens de millones, refactorizaciones profundas en varios archivos |
| `max` | Capacidad máxima absoluta, sin límite en el gasto de tokens. | Solo problemas de frontera de verdad. Puede pensar de más en tareas de salida estructurada. |

Ni `max` ni `xhigh` son universales: comprueba el nivel contra el modelo antes de desplegar. `xhigh` es compatible con **todos los modelos desde Claude 4.7** — Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Fable 5, Mythos 5, Opus 5.6, Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Sonnet 5.6, Sonnet 5.5, Sonnet 5 y Haiku 5.5. `max` cubre todos esos más **Mythos Preview, Opus 4.6 y Sonnet 4.6**. Opus 4.5 admite effort pero ninguno de los dos niveles más altos. En palabras de Anthropic: "Not every model that supports `max` supports `xhigh`."

<Callout type="tip" items={[
  "Fijar el effort al valor por defecto del modelo produce exactamente el mismo comportamiento que omitir el parámetro — es 'high' en la mayoría de los modelos, pero 'medium' en Opus 5.6, Opus 5.5, Sonnet 5.6 y Haiku 5.5. No lo fijes «solo para ser explícito» en una conversación con caché, porque escribir el campo en unas solicitudes y no en otras invalida la caché.",
  "'ultracode' no es un sexto nivel. Es xhigh + un permiso permanente para que Claude Code lance flujos de trabajo multiagente, concedido mediante mensajes de sistema a mitad de conversación. La API acepta cinco valores.",
]} />

## La estructura del campo que casi todos los blogs hacen mal

Los artículos de principios de 2026 sobre el parámetro effort muestran un campo de nivel superior:

```python
# WRONG on current models — silently ignored or 400
client.messages.create(
    model="claude-opus-4-8",
    effort="medium",
    ...
)
```

La API actual coloca `effort` dentro de un objeto `output_config`, y lo pasa como hermano de `messages`/`model`:

<PromptCard title="Colocación correcta de effort — Messages API">
{`import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=4096,
    output_config={"effort": "medium"},
    messages=[{
        "role": "user",
        "content": "Analyse the trade-offs between microservices and monoliths."
    }],
)

print(response.content[0].text)`}
</PromptCard>

En Claude Managed Agents (el cambio del 22 de julio de 2026), `effort` va dentro del objeto `model` del agente al crearlo. La sesión no lo fija — lo fija la versión del agente.

<PromptCard title="Colocación correcta de effort — Managed Agents (POST /v1/agents)">
{`# Effort travels with the versioned agent config,
# not the per-run session. Every session pinned to
# this agent version runs at xhigh.

POST https://api.anthropic.com/v1/agents
{
  "name": "code-reviewer",
  "model": {
    "id": "claude-opus-4-8",
    "effort": "xhigh"
  },
  "system_prompt": "You review pull requests for security issues.",
  "tools": [...],
  "mcp_servers": [...]
}`}
</PromptCard>

## El effort no es un control del razonamiento

Este es el segundo gran malentendido. El effort funciona **tanto si el razonamiento está activado como si no**, y cambia los tokens que Claude gasta en partes de la respuesta que no son razonamiento:

- **Llamadas a herramientas.** Menos effort → menos llamadas. Claude combina operaciones en una sola llamada, se salta la exploración opcional y pasa a la acción sin preámbulo.
- **Longitud del texto.** Menos effort → salida más ajustada. Confirmaciones escuetas tras las llamadas a herramientas en lugar de resúmenes detallados. Menos comentarios en el código.
- **Profundidad del razonamiento** (cuando está activo). Menos effort → se salta el razonamiento por completo en prompts fáciles; en los realmente difíciles sigue razonando, solo que menos.

Este último punto importa: con effort `low` Claude seguirá razonando ante un problema de demostración, porque la tarea lo exige. El effort es una *señal de comportamiento*, no un presupuesto estricto de tokens. No esperes un tope rígido.

El parámetro `thinking` y el parámetro `effort` responden a preguntas distintas. `thinking` decide si Claude produce bloques de razonamiento. `effort` decide cuánto trabajo se dedica a toda la respuesta — incluida la frecuencia y profundidad con que Claude razona cuando el adaptive thinking está activo. Pasar `effort="adaptive"` es un error común; `adaptive` es un *modo de razonamiento*, no un nivel de effort.

<Callout type="tip">
En <strong>Opus 4.5</strong> — el único modelo solo de razonamiento extendido que admite effort — se fijan el effort <em>y</em> `budget_tokens` a la vez. Elige el nivel de effort para tu tarea y luego dimensiona el presupuesto de tokens de razonamiento según la profundidad que quieras. Todos los demás modelos compatibles con effort usan adaptive thinking y no aceptan `budget_tokens`.
</Callout>

## Puntos de partida por modelo que sorprenden a los equipos

El valor por defecto de la API es `high` en la mayoría de los modelos compatibles con effort — **pero no en todos. Opus 5.6, Opus 5.5, Sonnet 5.6 y Haiku 5.5 usan `medium` por defecto.** Además, el *effort inicial recomendado* por Anthropic varía según el modelo, y en ese desajuste es donde los equipos gastan de más o de menos.

<Steps items={[
  {title: "Opus 5.6 — empieza en medium, el valor por defecto", body: "Opus 5.6 admite los cinco niveles y usa medium por defecto, como Opus 5.5 — pero un nivel no produce la misma cantidad de razonamiento que en Opus 5.5, así que fija el effort de forma explícita y vuelve a probar. El adaptive thinking está siempre activo, así que el effort es tu control principal. El razonamiento cuenta para max_tokens: en programación agéntica ponlo en 128.000 (el máximo); para otro trabajo en xhigh o max empieza en 64.000 y usa streaming."},
  {title: "Sonnet 5.6 — medium es ahora el valor por defecto", body: "Sonnet 5.6 usa medium por defecto, un nivel por debajo de Sonnet 5.5 y de todos los Sonnet anteriores compatibles con effort, y sus niveles están recalibrados respecto a Sonnet 5.5. Empieza en medium; en low usa menos tokens pero revisa menos su trabajo; si medium no basta, prueba high y xhigh antes de max, que puede usar muchos más tokens sin ganancia. El razonamiento no se puede desactivar: un thinking de tipo 'disabled' o 'between_tools' devuelve 400 en cualquier nivel — omite el campo y empieza en low."},
  {title: "Opus 5.5 — el valor por defecto es medium, no high", body: "Opus 5.5 fue el primer Opus con medium por defecto, así que una solicitud que omite el effort se ejecuta un nivel MÁS BAJO que el mismo código en Opus 5. Si tras migrar la calidad bajó, comprueba esto primero. El adaptive thinking está siempre activo y no se puede desactivar (thinking: {type: 'disabled'} devuelve 400 en cualquier nivel), así que el effort es tu único control sobre cuánto razona y cuánto cuesta la solicitud. Haz un barrido nuevo de niveles en lugar de arrastrar la configuración — a igual nivel, piensa más por turno que Opus 5."},
  {title: "Haiku 5.5 — también medium por defecto, y low es el nivel del ahorro", body: "Otro modelo con medium por defecto, y el primer Haiku que admite effort. Empieza en medium para la mayor parte del trabajo, incluido el código agéntico. Usa low — el más barato y rápido — para chat, tareas cortas con herramientas y solicitudes simples de alto volumen, pero conoce la contrapartida: en prompts de agente largos, con low es más probable que se salte una búsqueda, pare pronto u omita una comprobación. Sube a high para trabajo de conocimiento, tareas de agente más largas y seguimiento estricto de instrucciones. Compara xhigh/max con Sonnet 5.5 en coste y velocidad antes de decidir."},
  {title: "Fable 5.1 y Sonnet 5.5 — high sigue siendo el valor por defecto", body: "Ambos usan high por defecto y admiten los cinco niveles. En Fable 5.1 empieza en high, sube a xhigh/max para el trabajo agéntico y de código más sensible a la capacidad, y baja a medium/low cuando tus evaluaciones muestren que la calidad se mantiene. Los niveles de Sonnet 5.5 están RECALIBRADOS respecto a Sonnet 5 — un nivel ya no compra la misma cantidad de razonamiento, así que repite el barrido. Para código agéntico en Sonnet 5.5 empieza en medium para tareas bien especificadas y pasa a high para las más difíciles; para código agéntico fija max_tokens en 128.000, el máximo del modelo, y usa streaming."},
  {title: "Sonnet 5 — empieza en high (el valor por defecto)", body: "Sonnet 5 usa high por defecto tanto en la API como en Claude Code, y la recomendación coincide. Sube a xhigh solo para las tareas de código y agénticas más difíciles. Baja a medium como medida de ahorro — Sonnet 5 medium es comparable a Sonnet 4.6 high. Usa low para chat y cargas sin código sensibles a la latencia."},
  {title: "Sonnet 4.6 — empieza en medium, sobrescribe el valor por defecto", body: "Sonnet 4.6 usa high por defecto, pero la propia guía de Anthropic recomienda medium como valor equilibrado para la mayoría de las aplicaciones, incluido el código agéntico. Fija effort='medium' de forma explícita — si no, heredas high y pagas una latencia que no pediste."},
  {title: "Opus 4.7 y 4.8 — empieza en xhigh para código, en high para todo lo demás", body: "El valor por defecto es high, pero la recomendación para código y trabajo agéntico es xhigh. Usa high como mínimo para cargas sensibles a la inteligencia. Baja a medium solo cuando tus evaluaciones muestren que la calidad se mantiene. Reserva max para problemas de frontera de verdad — en la mayoría de las cargas max añade un coste significativo por pequeñas mejoras de calidad, y en tareas de salida estructurada puede pensar de más."},
  {title: "Opus 4.7 respeta low/medium con más rigor — pide profundidad en el prompt si la necesitas", body: "Opus 4.7 (y 4.8) acotan el trabajo más estrechamente en low/medium que Opus 4.6. Si observas un razonamiento superficial en un prompt complejo con low, sube el effort en lugar de rodearlo con el prompt. Si la latencia te obliga a quedarte en low, añade una línea dirigida como 'This task involves multistep reasoning. Think carefully before responding.'"},
  {title: "Fable 5 y Mythos 5 — high es el control principal", body: "El effort es la palanca principal de inteligencia, latencia y coste en Fable 5. Empieza en high (el valor por defecto), usa xhigh para el trabajo más sensible a la capacidad y baja a medium o low para tareas rutinarias — los niveles más bajos en Fable 5 aún superan a modelos anteriores en xhigh. Fija un max_tokens grande en high/xhigh, ya que limita el razonamiento y el texto de la respuesta combinados."},
  {title: "Opus 4.7/4.8 en xhigh o max — sube max_tokens al menos a 64k", body: "Ambos modelos pueden gastar mucho entre subagentes y llamadas a herramientas en xhigh/max. Anthropic recomienda empezar con max_tokens en 64k y ajustar desde ahí. Si lo dejas en 4096 obtendrás una respuesta truncada con stop_reason='max_tokens' tras un comienzo prometedor."},
]} />

## La trampa de la caché — la que duplica la factura en silencio

El prompt caching ofrece lecturas de caché a una fracción del precio estándar de entrada (una décima parte en la mayoría de los modelos, menos en los más nuevos — consulta [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)). Cambiar el `output_config.effort` **de nivel superior** entre solicitudes de la misma conversación **invalida la caché**, igual que cambiar de modelo: el effort de nivel superior da forma al prompt renderizado, así que un valor nuevo significa que ningún prefijo en caché coincide. En un contexto largo, es una relectura a precio completo de todo tu historial, en cada turno de seguimiento.

### La vía de escape: effort por mensaje (beta)

Los modelos más nuevos permiten cambiar el effort *sin* perder la caché. Añade un mensaje `role: "system"` con `content` vacío que lleve el nuevo nivel en `output_config.effort`, y todo lo anterior sigue siendo idéntico byte a byte — por lo que el prefijo en caché sigue coincidiendo.

<PromptCard title="Cambiar el effort a mitad de conversación sin fallo de caché">
{`# Beta header required:
#   anthropic-beta: mid-conversation-output-config-2026-07-01

{
  "model": "claude-fable-5-1",
  "max_tokens": 4096,
  "output_config": {"effort": "high"},
  "messages": [
    {"role": "user", "content": "Plan a migration from SQLite to PostgreSQL."},
    {"role": "assistant", "content": "1. Export... 2. Create schema... 3. Import."},
    {"role": "system", "content": [], "output_config": {"effort": "low"}},
    {"role": "user", "content": "Summarize the plan in one sentence."}
  ]
}`}
</PromptCard>

Disponibilidad a 27 de diciembre de 2026: en la Claude API y Google Cloud funciona en **Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Opus 5.6, Opus 5.5, Opus 5, Sonnet 5.6, Sonnet 5.5 y Haiku 5.5**. Las demás plataformas admiten cada una un subconjunto más pequeño y distinto (la Messages API de Amazon Bedrock, por ejemplo, lista solo **Fable 5.1, Mythos 5.1 y Opus 5.5**), así que consulta la [tabla por plataforma](https://platform.claude.com/docs/en/build-with-claude/effort-per-message#feature-availability) antes de depender de ello. Requiere la cabecera beta `mid-conversation-output-config-2026-07-01` — sin ella, un `output_config` por mensaje devuelve `400 messages.N.output_config: Extra inputs are not permitted`. Con la cabecera pero con un modelo no compatible (Fable 5 entre ellos) obtienes `400 output_config.effort requires a model that supports per-turn effort; this model does not`.

Tres modelos se niegan a cambiar el effort por turno cuando el razonamiento está desactivado: **Sonnet 5.5 con `thinking: {"type": "between_tools"}`** y **Opus 5 y Haiku 5.5 con `thinking: {"type": "disabled"}`** devuelven 400 si un nivel por mensaje difiere del que está en vigor. Usa adaptive thinking para variar el effort en esos casos.

En todo lo demás sigue rigiendo la regla de siempre — elige un nivel y mantenlo:

<Callout type="tip" items={[
  "En los modelos sin effort por mensaje, varía el effort ENTRE cargas de trabajo, no DENTRO de una conversación en caché. Elige el nivel al empezar la conversación y mantenlo constante hasta que hagas /clear.",
  "Prefiere el effort por mensaje a un cambio de nivel superior incluso cuando ambos funcionan: en Fable 5.1 un cambio de nivel superior también orienta menos de forma fiable al modelo, porque sus respuestas anteriores se escribieron al nivel antiguo y tiende a mantenerse coherente con ellas.",
  "En Claude Code, /effort a mitad de sesión equivale a cambiar de modelo — espera un gran fallo de caché en el siguiente turno.",
  "Si necesitas más profundidad solo para un turno, usa 'ultrathink' en Claude Code (un impulso de razonamiento más profundo de un turno) en lugar de /effort xhigh — evita cambiar la configuración de la sesión.",
  "Si debes subir para el resto de la sesión, hazlo pronto. Un cambio en el turno 3 es barato; uno en el turno 30 relee 30 turnos de contexto a precio completo.",
]} />

El corolario: fijar `effort="high"` de forma explícita en algunas solicitudes en caché y omitirlo en otras invalida la caché del mismo modo — porque ambos son *equivalentes en comportamiento* pero *distintos en texto*. Elige una convención (fijarlo siempre u omitirlo siempre) y mantenla.

## Claude Code — la superficie en la CLI

Claude Code expone el effort como comando interactivo, indicador de arranque y variable de entorno (gana la prioridad más alta, en orden inverso):

```bash
# In-session (interactive slider, or direct)
/effort
/effort xhigh
/effort auto           # reset to model default

# At launch
claude --effort low

# Environment (overrides everything else)
CLAUDE_CODE_EFFORT_LEVEL=high claude
```

Dos comandos relacionados merece la pena conocerlos porque no son niveles de effort pero se comportan de forma parecida:

- **`ultrathink`** — un impulso de razonamiento más profundo de un solo turno que *no* cambia el effort de la sesión. Úsalo cuando quieras que el siguiente turno piense más a fondo sin invalidar la caché en todos los turnos posteriores.
- **`ultracode`** — fija `xhigh` para toda la sesión **y** concede a Claude Code el permiso permanente de lanzar flujos de trabajo multiagente (mediante mensajes de sistema a mitad de conversación). La API no tiene un valor `ultracode` — es una comodidad de la CLI que combina `xhigh` con un permiso de orquestación.

Reglas de persistencia que conviene recordar: `low`, `medium`, `high` y `xhigh` se conservan entre sesiones de Claude Code una vez fijados. `max` solo se aplica a la sesión actual — hay que volver a aplicarlo la próxima vez.

## Un recorrido de ajuste — un prompt, tres efforts

Para calibrar la intuición, ejecuta el *mismo* prompt a tres niveles y compara la forma de la salida:

<PromptCard title="Prompt de calibración del ajuste (ejecutar en low, high, xhigh)">
{`Task: Review this pull request for security issues.

<pr_diff>
[paste a real diff — 300+ lines, multi-file, at least one auth-touching change]
</pr_diff>

Report: severity-tagged findings + a one-line fix per finding.
Do not restate what the diff does.`}
</PromptCard>

Espera, más o menos:

- **low** — detecta los problemas evidentes de alta gravedad (concatenación de cadenas SQL, entrada de usuario sin comprobar en una cabecera). Pasa por alto errores sutiles de lógica. 1-2 llamadas a herramientas si hay herramientas disponibles. Salida corta. Rápido.
- **high** — análisis completo. Detecta la mayoría de las vulnerabilidades, incluidas las sutiles. Varias llamadas dirigidas a herramientas para leer archivos relacionados. Hallazgos estructurados. Aquí es donde se detienen la mayoría de los equipos.
- **xhigh** — exhaustivo. Considera vectores de ataque novedosos y defensa en profundidad. Lee archivos adyacentes que low/high no tocaron. Muchas más llamadas a herramientas. Uso de tokens notablemente mayor.

Si tus evaluaciones muestran que `high` y `xhigh` producen los mismos hallazgos en tu base de código, publica con `high`. El valor de xhigh aparece precisamente cuando la tarea se beneficia de llamadas repetidas a herramientas y de una exploración detallada — justo cuando Anthropic lo recomienda.

## Sonnet 5 desplazó la calibración — no traslades los niveles a ciegas

Si ejecutabas Sonnet 4.6 con `high` y migraste a Sonnet 5, mantener el mismo nivel hace que Sonnet 5 gaste algo más cercano a lo que Sonnet 4.6 gastaba con `max` — la escala de effort de Sonnet 5 está *desplazada*. La propia guía de Anthropic: **Sonnet 5 medium ≈ Sonnet 4.6 high**. Es una diferencia de coste por solicitud que conviene revisar si reprodujiste tráfico sin ajustar el effort. Consulta la [guía de campo de Sonnet 5](/docs/models/sonnet-5-field-guide) para la historia completa de la migración.

## Afiánzalo

<Flashcards cards={[
  {front: "¿Dónde va el campo effort en la Messages API?", back: "Dentro de un objeto output_config en el nivel superior de messages.create — output_config: {effort: 'medium'}. No como argumento effort de nivel superior."},
  {front: "¿Cuáles son los cinco niveles de effort?", back: "low, medium, high, xhigh, max. high es el valor por defecto en la mayoría de los modelos — pero Opus 5.6, Opus 5.5, Sonnet 5.6 y Haiku 5.5 usan medium."},
  {front: "¿Qué modelos usan medium en lugar de high como effort por defecto?", back: "Opus 5.6, Opus 5.5, Sonnet 5.6 y Haiku 5.5. El código migrado de Opus 5 a Opus 5.5 o 5.6, o de Sonnet 5.5 a Sonnet 5.6, se ejecuta un nivel MÁS BAJO salvo que fijes el effort de forma explícita."},
  {front: "¿Afecta el effort a algo más que al razonamiento?", back: "Sí — afecta a TODOS los tokens de la respuesta: texto, llamadas a herramientas (menos effort → menos llamadas) y razonamiento cuando está activo."},
  {front: "¿Qué pasa si cambias el effort a mitad de conversación?", back: "Un cambio a NIVEL SUPERIOR invalida el prompt caching, igual que cambiar de modelo. La forma por mensaje — un mensaje role:'system' con content vacío y el nuevo output_config.effort, tras la cabecera beta mid-conversation-output-config-2026-07-01 — conserva la caché en los modelos compatibles — en la Claude API: Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Opus 5.6, Opus 5.5, Opus 5, Sonnet 5.6, Sonnet 5.5 y Haiku 5.5."},
  {front: "¿Es 'ultracode' un sexto nivel de effort?", back: "No. Ultracode es una comodidad de la CLI de Claude Code que fija xhigh Y concede el permiso permanente de orquestación multiagente. La API solo acepta los cinco niveles documentados."},
  {front: "¿Cuál es el effort recomendado para Opus 4.7/4.8 en tareas de código?", back: "xhigh — y sube max_tokens al menos a 64k para que el modelo tenga margen para razonar y llamar a herramientas entre subagentes."},
  {front: "¿Cómo se compara la escala de effort de Sonnet 5 con la de Sonnet 4.6?", back: "Desplazada. Sonnet 5 medium equivale aproximadamente a Sonnet 4.6 high. No traslades los niveles de effort 1:1 en la migración."},
  {front: "¿Dónde va el effort en Claude Managed Agents?", back: "Dentro del objeto model de la configuración versionada del agente al crearlo (POST /v1/agents) — no por sesión. Lanzado el 22 de julio de 2026."},
]} />

<Quiz title="Compruébalo tú mismo" questions={[
  {q: "¿Cuál de estos NO es un valor de effort válido en la Messages API?", options: ["low", "medium", "adaptive", "xhigh"], answer: 2, explain: "'adaptive' es un modo de razonamiento, no un nivel de effort. Los cinco valores válidos son low, medium, high, xhigh, max."},
  {q: "Llevas una conversación en caché de 20 turnos y en el turno 21 cambias el effort de NIVEL SUPERIOR de high a xhigh. ¿Qué pasa?", options: ["Nada — el effort es una pista de ejecución que no toca la caché", "La siguiente solicitud cuesta algo más porque Claude piensa más", "La siguiente solicitud invalida la caché y relee los 20 turnos anteriores al precio completo de entrada", "La API devuelve 400 porque el effort no puede cambiar a mitad de conversación"], answer: 2, explain: "El effort de nivel superior da forma al prompt renderizado, así que cambiarlo invalida el prompt caching como cambiar de modelo. En un historial largo puede multiplicar por 10 la factura de entrada del siguiente turno. La forma por mensaje (un mensaje role:'system' tras la beta mid-conversation-output-config-2026-07-01) lo evita en los modelos más nuevos."},
  {q: "Estás en Opus 5.5 y omites por completo el parámetro effort. ¿Qué nivel se ejecuta?", options: ["high — el valor por defecto de la API en todos los modelos", "medium — Opus 5.5 es uno de los modelos con medium por defecto", "low — omitir el effort minimiza el gasto", "xhigh — los modelos Opus usan xhigh por defecto para código"], answer: 1, explain: "Opus 5.6, Opus 5.5, Sonnet 5.6 y Haiku 5.5 usan medium por defecto; cualquier otro modelo compatible con effort usa high. Por eso el código traído de Opus 5 se ejecuta un nivel más bajo que antes salvo que fijes el effort de forma explícita."},
  {q: "Estás en Claude Code y quieres que solo el SIGUIENTE turno razone más a fondo sin tocar el ajuste de effort de tu sesión. ¿Mejor opción?", options: ["/effort max y luego /effort auto después del turno", "Usar ultrathink para ese único turno", "Reiniciar Claude Code con --effort xhigh", "Fijar CLAUDE_CODE_EFFORT_LEVEL=max en una subshell"], answer: 1, explain: "ultrathink es exactamente eso — un impulso de razonamiento más profundo de un turno que no cambia el effort de la sesión, así que no invalida la caché en los turnos siguientes."},
  {q: "En Opus 4.8 con effort='xhigh', tus respuestas se truncan una y otra vez con stop_reason='max_tokens' tras un razonamiento largo. ¿Cuál es la solución más probable?", options: ["Bajar el effort a high", "Subir max_tokens a 64k o más", "Desactivar el razonamiento", "Cambiar a Opus 4.7"], answer: 1, explain: "max_tokens limita el razonamiento y el texto de la respuesta combinados. En xhigh, Anthropic recomienda empezar con max_tokens en 64k. Un límite dimensionado para «solo la respuesta» trunca las respuestas que implican mucho razonamiento interno."},
  {q: "¿Dónde va el effort al crear un agente de Claude Managed Agents (la actualización de julio de 2026)?", options: ["En cada sesión en POST /v1/sessions", "Como campo de nivel superior en POST /v1/agents", "Dentro del objeto model en POST /v1/agents", "En el mensaje de sistema a mitad de conversación"], answer: 2, explain: "La actualización del 22 de julio de 2026 permite pasar 'effort' dentro del objeto model al crear el agente. Las sesiones heredan el effort de la versión del agente fijada — no lo fijas en cada ejecución."},
  {q: "¿Qué cambio hace que Sonnet 5 'medium' se comporte lo más parecido a Sonnet 4.6 en 'high'?", options: ["Sonnet 5 usa una ventana de contexto más pequeña", "La escala de effort se desplazó entre los dos modelos", "Sonnet 5 desactiva el uso de herramientas en medium", "medium se renombró en Sonnet 5"], answer: 1, explain: "La propia guía de Anthropic: Sonnet 5 medium ≈ Sonnet 4.6 high. No traslades los niveles de effort 1:1 en la migración."}
]} />

## Fuentes y lecturas adicionales

- [Anthropic — Effort (build-with-claude/effort)](https://platform.claude.com/docs/en/build-with-claude/effort) — referencia oficial de los cinco niveles, `output_config.effort` y las recomendaciones por modelo
- [Anthropic — Thinking (build-with-claude/thinking)](https://platform.claude.com/docs/en/build-with-claude/thinking) — cómo interactúa el effort con el adaptive thinking y cuándo recurrir a cada control
- [Notas de versión de Anthropic Platform — entrada del 22 de julio de 2026](https://platform.claude.com/docs/en/release-notes/overview) — el lanzamiento de `effort` en Managed Agents y los cambios de webhooks y de inicialización de sesiones publicados el mismo día
- [Prompting Claude Sonnet 5 — calibrar el effort y la profundidad de razonamiento](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5) — el desplazamiento de la escala de effort de Sonnet 5 y cuándo recurrir a xhigh
- [Anthropic — Task budgets](https://platform.claude.com/docs/en/build-with-claude/task-budgets) — presupuestos de tokens orientativos para bucles agénticos completos, un complemento del effort en ejecuciones largas
- [AILmanac — Extended Thinking & Effort](/docs/api/thinking-and-effort) — el marco introductorio que esta página da por supuesto
- [AILmanac — Claude Sonnet 5: la guía de campo](/docs/models/sonnet-5-field-guide) — la historia de migración y recalibración
- [AILmanac — Prompt caching](/docs/api/prompt-caching) — la economía de la caché que hace tan caro el cambio de effort a mitad de conversación


## Siguiente

- [Erosión del código: qué compra realmente un effort más alto en programación de largo recorrido](/docs/frontiers/code-erosion-slopcodebench) — medido, no supuesto: cada campaña en medium superó a cada campaña en xhigh en coste por punto de control superado, y Opus 5.5 en xhigh escribió código más limpio que pasaba menos pruebas
- [La herramienta advisor: Sonnet hace el trabajo, Fable piensa](/docs/api/advisor-tool)

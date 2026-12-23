# Comparativa de agentes de uso del ordenador

> Source: https://derob98.github.io/ailmanac/es/docs/models/computer-use-agents · AILmanac (CC BY 4.0) · last verified 2026-11-30

Claude, GPT y Gemini ya pueden manejar una pantalla, pero cada uno expone un espacio de acciones, un contrato de coordenadas y una barrera de seguridad distintos. Qué se rompe de verdad y cómo construir un bucle que lo aguante.

<LevelBadge level="advanced" />

Todos los grandes laboratorios ofrecen ya un modelo capaz de mirar una pantalla y hacer clic en ella. La herramienta computer use de Anthropic, la herramienta `computer` de OpenAI y la herramienta `computer_use` de Google resuelven la misma clase de problema —hacer una captura, decidir una acción, ejecutarla, volver a capturar— y las tres son *incompatibles entre sí a nivel de protocolo, de formas que no se ven hasta que tus clics empiezan a caer 40 píxeles desviados*.

Esta página es la guía a nivel de harness, no la clasificación. La clasificación cambia cada mes; los modos de fallo de abajo son los mismos desde que salió la primera versión preliminar.

:::caution[Lectura de seguridad relacionada]
Cuando la pantalla que maneja un agente es un *navegador*, el agente queda además por encima de una frontera en la que la web ha confiado durante 30 años: consulta [Los navegadores agénticos rompen la política del mismo origen](/docs/security/agentic-browsers-same-origin) para ver los hallazgos de la UW sobre Atlas, Comet, Gemini in Chrome y Claude for Chrome.
:::

:::tip[Patrón relacionado]
En la variante de *sesión compartida* —un agente que maneja una sesión real de Chromium heredando tus cookies, mediante [ego lite](/docs/models/browser-agents-shared-login) y su skill ego-browser— el bucle de arriba se reduce a un modelo de JavaScript por turno y la postura de seguridad se invierte (el agente tiene tus privilegios por diseño).
:::

<Callout type="objectives" items={[
  "Entender el bucle de agente que comparten los tres proveedores, y los tres puntos donde divergen",
  "Corregir el error de coordenadas que rompe la mayoría de los primeros intentos (Retina, reducción de escala y límites de tamaño de imagen)",
  "Conocer la barrera de seguridad de cada proveedor, porque forma parte del protocolo y no es un añadido opcional",
  "Leer OSWorld con honestidad: qué significa de verdad la referencia humana",
  "Elegir bien el esfuerzo de razonamiento: el ajuste más barato no es el que imaginas",
]} />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool">
Los nombres de modelos, las cabeceras beta, los límites de píxeles y las puntuaciones de benchmarks en este terreno cambian rápido. La `computer_toolset_20260801` de Anthropic no necesita cabecera beta, mientras que sus versiones anteriores de herramienta `computer_2025…` siguen en beta. La *mecánica* que se explica abajo es duradera; vuelve a comprobar cualquier cifra, cabecera o identificador de modelo en la documentación del proveedor enlazada en Fuentes antes de publicar.
</VerifyNote>

## El bucle que todos comparten

Quita las marcas y los tres son la misma máquina de estados:

<Steps items={[
  {title: "Envía la tarea y una captura", body: "El modelo recibe tu instrucción y una imagen de la pantalla actual. Algunos proveedores piden también la URL actual o un breve historial de acciones recientes."},
  {title: "El modelo devuelve una acción, no un resultado", body: "Haz clic en (x, y). Escribe esto. Desplázate aquí. Es una petición para que tu código haga algo: el modelo no puede tocar la máquina por sí mismo."},
  {title: "Tu harness la ejecuta", body: "Esto es cosa tuya. Anthropic lo dice sin rodeos: tu aplicación debe ejecutar la herramienta; Claude no puede ejecutarla directamente. Tú implementas la captura de pantalla, el ratón y el teclado."},
  {title: "Captura de nuevo y devuélvela", body: "La nueva pantalla vuelve como resultado de herramienta. El modelo ve la consecuencia de su propia acción: esa es toda la señal de retroalimentación."},
  {title: "Repite hasta que no vuelva ninguna acción", body: "El final es la ausencia de una nueva petición de acción, no un indicador de 'terminado'. Tu bucle necesita su propio límite de pasos y su detección de bloqueos."},
]} />

La consecuencia que se suele pasar por alto: **la única percepción del mundo que tiene el modelo es la imagen que le envías.** Todos los fallos de abajo son en realidad fallos de esa imagen, o del espacio de coordenadas que implica.

## Dónde divergen los tres

La divergencia no está en «cuál es más listo». Está en el *contrato*.

| | Anthropic (Claude) | OpenAI (GPT) | Google (Gemini) |
|---|---|---|---|
| **Espacio de acciones** | 17 primitivas de escritorio, cada una como herramienta miembro propia de `computer_toolset_20260801`: `screenshot`, `zoom`, `left_click`, `left_click_drag`, `type`, `key`, `scroll`, `hold_key`, `wait`… | Acciones de interfaz estructuradas: `click`, `double_click`, `scroll`, `type`, `keypress`, `drag`, `move`, `wait`, `screenshot` | Un conjunto por entorno: el navegador añade `navigate`, `go_back`, `go_forward`; el móvil añade `open_app`, `list_apps`, `long_press`; el escritorio son órdenes de ratón y teclado a nivel de sistema operativo |
| **Coordenadas** | Píxeles de la captura que devolviste. La toolset no admite dimensiones de pantalla | Píxeles; si reduces la captura, tú vuelves a mapear las coordenadas | **Normalizadas a una cuadrícula de 1000×1000** (0–999 en cada eje), sea cual sea el tamaño de pantalla. Cada acción lleva además un campo `intent` |
| **Fontanería del bucle** | A menudo varios bloques `tool_use` por turno; ejecútalos en orden, responde a **todos** y repite `toolset_name` | `computer_call` con un array `actions` ordenado → `computer_call_output` identificado por `call_id`; `previous_response_id` conserva el historial para que no lo reenvíes | Llamada de función → `function_result` con una captura nueva |
| **Barrera de seguridad** | Clasificadores de inyección analizan automáticamente lo que devuelve la herramienta | `pending_safety_checks` que debes confirmar explícitamente | `safety_decision` con categorías de política |
| **Punto fuerte** | Control general de escritorio / sistema operativo | Escritorio y navegador, más una vía de ejecución de código | Navegador, móvil Android y escritorio, elegido en cada petición |

La fila del espacio de acciones es la que decide la arquitectura. Los conjuntos de navegador y móvil de Google son **semánticos**: `go_back` es un concepto que el modelo puede nombrar. El uso del ordenador de Anthropic es **mecánico**: volver atrás significa que el modelo tiene que encontrar y pulsar el botón de retroceso, o teclear la combinación correcta. Las acciones semánticas solo existen donde el entorno las define; las primitivas mecánicas funcionan en cualquier sitio. (Para el trabajo que no sale de las páginas web, Anthropic remite ahora a una [herramienta browser use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool) aparte, cuyos miembros actúan sobre la propia página.)

Así que portar un agente de uso del ordenador de un proveedor a otro **no** es cambiar de modelo. Es reescribir el ejecutor de acciones del harness. Presupuéstalo así. (La misma lección que en [Comparativa de CLI de agentes de programación](/docs/models/coding-agent-clis-compared): con lo que te casas de verdad es con el harness, no con el modelo.)

## El error de coordenadas que se come tu primera semana

Esto es lo más valioso de toda la página, porque casi todo el mundo tropieza con ello y el síntoma parece «el modelo hace mal los clics».

**No hace mal los clics. Tu imagen y tu espacio de coordenadas no coinciden.**

Tres causas independientes, que se acumulan:

### 1. Retina / HiDPI duplica tu imagen

Las pantallas Retina de macOS capturan con una relación de píxeles de dispositivo de 2: la imagen tiene *el doble* de resolución que las coordenadas lógicas de pantalla. Envíala tal cual y el modelo razona sobre una imagen de 2880 de ancho mientras tu ejecutor de clics piensa en puntos lógicos de 1440 de ancho. Todos los clics caen aproximadamente a la mitad de la posición prevista, de forma constante y en la misma dirección.

Solución: reduce a la mitad antes de enviar, **o** divide entre dos las coordenadas que devuelve el modelo. No ambas cosas.

### 2. Imágenes demasiado grandes: rechazadas en la nueva toolset, reducidas en silencio en el resto

Los modelos tienen límites de tamaño de imagen, y difieren *entre modelos del mismo laboratorio*. Claude Opus 4.7 y los modelos posteriores, incluidos todos los que admiten `computer_toolset_20260801`, aceptan hasta **2.576 píxeles** en el lado largo *y* **4.784 tokens visuales** en total (`⌈width / 28⌉ × ⌈height / 28⌉`, unos 3,75 megapíxeles). Los modelos Claude anteriores aceptan **1.568 píxeles** y unos 1,15 megapíxeles. Comprueba los dos límites: una captura puede superar la prueba del lado largo y aun así exceder el total de tokens.

Lo que pasa por encima del límite depende ahora de la herramienta:

- **`computer_toolset_20260801` falla de forma visible.** La API no reduce la imagen por ti; una captura o una imagen de zoom demasiado grande se rechaza con un error de validación.
- **En el resto, la trampa es silenciosa.** Las entradas de imagen normales se **reducen por ti**, algo en lo que se apoyaban las integraciones antiguas de la herramienta computer. El modelo devuelve entonces coordenadas en el espacio de la imagen que vio *él*, y tú nunca llegas a conocer el factor de escala. OpenAI documenta el mismo riesgo: incluso `detail: "original"` puede redimensionar imágenes que superen los límites del modelo.

En ambos casos la solución es idéntica: **redimensiona siempre en el cliente**, recuerda el factor y vuelve a escalar tú mismo las coordenadas devueltas. Solo las versiones antiguas de la herramienta de Claude quieren además `display_width_px`/`display_height_px` con las dimensiones que realmente enviaste; la toolset **rechaza** esos campos.

### 3. Ajustes de detalle y relación de aspecto

En la herramienta de OpenAI, prefiere `detail: "original"` para las capturas: según OpenAI, conserva la resolución y mejora la precisión de los clics, a cambio de más tokens de entrada. En Gemini, acuérdate de convertir: `x / 1000 * screen_width`. Y si redimensionas sin conservar la relación de aspecto, los clics caen en la *región* correcta y fallan el *objetivo*.

<PromptCard title="Escalado de coordenadas: la forma de la solución">
{`# Before sending: shrink to fit the model's image limit, remember the factor.
# Claude Opus 4.7 and later. Older Claude models: 1568 px and ~1.15 MP.
import math
LONG_EDGE_LIMIT, MAX_VISUAL_TOKENS = 2576, 4784

scale = min(1.0, LONG_EDGE_LIMIT / max(width, height))
sent_w, sent_h = int(width * scale), int(height * scale)
while math.ceil(sent_w / 28) * math.ceil(sent_h / 28) > MAX_VISUAL_TOKENS:
    scale *= 0.99
    sent_w, sent_h = int(width * scale), int(height * scale)
# -> send the resized image. computer_toolset_20260801 takes no display dimensions.

# After the model replies: map its coordinates back to the real screen.
real_x, real_y = model_x / scale, model_y / scale
# On a Retina capture you did NOT pre-downscale, divide by the device pixel ratio too.`}
</PromptCard>

### Chuleta de síntoma → causa

| Síntoma | Casi seguro que |
|---|---|
| Clics desviados siempre en la misma dirección | Se aplican sin escalar coordenadas del espacio de píxeles de la captura a una pantalla de otro tamaño |
| Los clics caen en la zona correcta pero fallan objetivos pequeños | Detalle perdido al reducir, o relación de aspecto distorsionada al redimensionar |
| Mala precisión en todas partes | Resolución demasiado *baja*: prueba 1280x720 como mínimo |
| El modelo lee mal el texto diminuto (títulos de pestaña, nombres de archivo, números de línea) | Necesita hacer zoom y has desactivado o no has implementado `zoom` |

**Recomendaciones de resolución, de los propios proveedores:** Anthropic sugiere 1024x768 o 1280x720 para escritorio general, 1280x800 o 1366x768 para aplicaciones web, y dice explícitamente que no se supere 1920x1080. Los ejemplos actuales de OpenAI usan un viewport de 1440x900. Más grande *no* es mejor: pagas tokens por píxeles y luego tiras el detalle en la reducción.

### La vía de escape del zoom

En `computer_toolset_20260801`, `zoom` es uno de los 17 miembros y está **activado por defecto**: impleméntalo, o retíralo con `"configs": {"zoom": {"enabled": false}}`. (En la antigua `computer_20251124` estaba desactivado hasta que ponías `enable_zoom: true`.) Con él activo, Claude amplía una región cuando necesita leer texto pequeño que no es legible a la resolución base de la captura: nombres de archivo en la barra lateral, títulos de pestaña, texto de la barra de estado, números de línea, etiquetas de botones.

Nota operativa nada obvia: si Claude *no* hace zoom cuando esperas que lo haga, la solución suele ser preguntar por **una región o un elemento concreto** y no por la pantalla en conjunto.

### Migrar desde `computer_20251124`

Claude Fable 5.2, Mythos 5.2, Opus 5.5, Sonnet 5.5 y Haiku 5.5 reciben el uso del ordenador mediante `{"type": "computer_toolset_20260801"}` y devuelven un **400** ante versiones de herramienta que no aceptan, como `computer_20251124` en la Claude API. (En Amazon Bedrock esos modelos todavía la aceptan.) En sentido contrario, Opus 4.7, Opus 4.6 y Sonnet 4.6 admiten *solo* `computer_20251124`, tras la cabecera beta `computer-use-2025-11-24`. Cambiar la cadena de tipo no basta:

<Steps items={[
  {title: "Elimina los campos antiguos", body: "Quita la cabecera beta y borra name, display_width_px, display_height_px, display_number y enable_zoom de la entrada de tools. La toolset rechaza cada uno de esos campos."},
  {title: "Enruta por name y toolset_name", body: "Ya no existe input.action. La acción es el name del bloque tool_use, y el bloque lleva toolset_name: computer. Repite ese toolset_name en cada tool_result."},
  {title: "Gestiona los lotes", body: "Claude devuelve a menudo varias acciones en un solo turno. Ejecútalas en orden y detente en el primer fallo. Cada bloque necesita un resultado: responde a los omitidos con is_error true y exactamente 'Not executed: an earlier computer action in this turn failed.' Dejar uno sin responder hace fallar la petición. Si aún no puedes ejecutar lotes, activa disable_parallel_tool_use en tool_choice."},
  {title: "Confirma antes de cada bloque, no de cada turno", body: "Un lote puede completar una acción de varios pasos dentro de un único turno. Si una persona aprueba las acciones con consecuencias, comprueba antes de que se ejecute cada bloque."},
  {title: "Respeta repeat en key", body: "El miembro key admite un repeat opcional de 1 a 100. Un manejador que ignore campos desconocidos pulsará la tecla una sola vez."},
  {title: "Deja de podar capturas antiguas", body: "En Fable 5.2, Fable 5.1, Mythos 5.2, Mythos 5.1, Opus 5.5, Sonnet 5.5 y Haiku 5.5, eliminar una captura anterior invalida todos los bloques de pensamiento posteriores del historial. Pasadas 20 imágenes por petición se aplica a todas un límite por imagen más estricto, así que redimensiona a menor tamaño en lugar de podar."},
]} />

## Las barreras de seguridad forman parte del protocolo

No lo trates como un accesorio. En las tres API, el mecanismo de seguridad cambia la forma de tu bucle.

**Anthropic** entrenó el modelo para resistir la inyección de prompts *y además* ejecuta clasificadores sobre tus prompts automáticamente cuando intervienen las herramientas de uso del ordenador. Cuando un clasificador detecta una probable inyección **en lo que devuelve la herramienta, como una captura**, orienta al modelo para que compruebe si la instrucción viene realmente del usuario antes de actuar. Es estupendo con una persona presente y encaja mal en una canalización desatendida; por eso existe una exclusión voluntaria, que requiere contactar con soporte.

**OpenAI** expone `pending_safety_checks` que tu código debe confirmar explícitamente (`acknowledged_safety_checks`) antes de que el bucle continúe. La barrera está en tus manos, y saltártela es una decisión que tomas en el código.

**Google** devuelve una `safety_decision` —permitido, `require_confirmation` o bloqueado— basada en categorías de política que incluyen `FINANCIAL_TRANSACTIONS`, `COMMUNICATION_TOOL`, `ACCOUNT_CREATION`, `SENSITIVE_DATA_MODIFICATION` y `LEGAL_TERMS_AND_AGREEMENTS`. Puedes anular algunas categorías, pero Google advierte de que el modelo puede preguntar igualmente, así que gestiona siempre la decisión. El análisis de inyección de prompts en las capturas está disponible como opción voluntaria.

La amenaza es real y concreta: **una captura de pantalla es una entrada no fiable.** El texto que aparece en una página web, en una imagen, en un PDF que abrió el agente: todo llega al modelo por el mismo canal que tus instrucciones. La propia documentación de Anthropic señala que Claude, en algunas circunstancias, seguirá instrucciones halladas en el contenido aunque contradigan las tuyas. Las mitigaciones de todos los proveedores convergen en las mismas tres reglas: aísla el entorno, mantén a una persona en las acciones de alto impacto y trata como hostil todo lo que haya en pantalla.

Si el agente tiene que iniciar sesión, el riesgo sube bruscamente: credenciales más contenido inyectable es la peor combinación en este terreno. Consulta [Proteger agentes locales e híbridos](/docs/models/securing-local-and-hybrid-agents) y [Inyección de prompts](/docs/security/prompt-injection) para el manual defensivo.

## Leer OSWorld con honestidad

**OSWorld** es la vara de medir común, y es buena porque cuesta falsearla: coloca al agente en un sistema operativo real con aplicaciones reales y califica con verificación **basada en ejecución** (un script comprueba si el archivo se guardó de verdad, no si el agente dice haberlo hecho). El benchmark abarca **369 tareas** (361 en el conjunto de evaluación estándar, ya que unas pocas tareas de Google Drive requieren preparación manual) e incluye **134 funciones de evaluación basadas en ejecución**. OSWorld-Verified es la revisión depurada, con los ejemplos rotos señalados por la comunidad ya corregidos y el tiempo de evaluación reducido a cerca de una hora en AWS.

Dos cifras que conviene tener presentes a la vez:

- **La referencia humana es de ~72,4 %.** No del 100 %. Estas tareas son de verdad puñeteras, y las personas también fallan.
- **Cuando se lanzó OSWorld, el mejor modelo obtenía un 12,24 %.**

Los agentes punteros declaran ya puntuaciones de 70 en adelante, lo que significa que el titular «los agentes han alcanzado el nivel humano en el uso del ordenador» es *aritméticamente defendible y prácticamente engañoso*. Una puntuación de benchmark es un resultado de **modelo + harness + andamiaje**, igual que en un benchmark de programación (véase [La brecha entre capacidad y fiabilidad](/docs/frontiers/the-capability-reliability-gap)). Tu harness no es el suyo. Y un 75 % de éxito en tareas sueltas se acumula de forma brutal: un flujo de ocho pasos en el que cada paso es fiable al 95 % tiene éxito alrededor del 66 % de las veces.

Trata OSWorld como prueba de que la *capacidad* existe, y tu propio conjunto de evaluación como la única prueba de que tu *producto* funciona.

## El resultado sobre esfuerzo de razonamiento que nadie espera

Las mediciones internas de Anthropic dan una recomendación que invierte la intuición habitual. Solo está publicada para los modelos que usan la antigua herramienta `computer_20251124`, así que trátala como una hipótesis que probar en los más nuevos (varios de los cuales, de todos modos, no permiten desactivar el pensamiento):

- **Opus 4.7:** esfuerzo `high` por defecto; baja a `low` para cargas de gran volumen o sensibles al coste.
- **Sonnet 4.6 y Opus 4.6:** `medium` es la mejor relación entre precisión y coste. **Evita `max`**: en tareas de interfaz añade coste en tokens sin mejorar la precisión.
- Lo contraintuitivo: en esos modelos, **el esfuerzo `low` usa *menos* tokens de salida que desactivar el pensamiento por completo.** Un poco de razonamiento evita errores, los errores te cuestan reintentos, y los reintentos cuestan muchos más tokens que el razonamiento.

Así que en esos modelos, «desactiva el pensamiento para ahorrar» suele ser un error en el uso del ordenador.

Un matiz más al elegir modelo, de nuevo entre los modelos de `computer_20251124`: la precisión mecánica del clic no está en el mismo eje que la inteligencia. Sonnet 4.6 es mecánicamente *más* preciso al hacer clic que Opus 4.6, y más robusto cuando las capturas se han reducido mucho. Opus 4.7 estrecha esa diferencia y sube el límite de píxeles, de modo que de entrada necesita menos reducción.

<Flashcards cards={[
  {front: "¿Por qué en un Mac los clics caen a la mitad de la posición prevista?", back: "Retina captura con una relación de píxeles de dispositivo de 2: la captura tiene el doble que el espacio lógico de coordenadas. Reduce la imagen a la mitad, o divide entre dos las coordenadas devueltas. No ambas cosas."},
  {front: "¿Por qué la reducción de imágenes en el servidor es una trampa?", back: "El modelo devuelve coordenadas en el espacio de la imagen que vio, y tú nunca conoces el factor de escala. computer_toolset_20260801 ahora rechaza las capturas demasiado grandes con un error de validación. Redimensiona siempre en el cliente."},
  {front: "Límites de imagen de Claude para el uso del ordenador", back: "Opus 4.7 y posteriores: 2.576 px en el lado largo y 4.784 tokens visuales. Modelos anteriores: 1.568 px y ~1,15 MP. Con computer_toolset_20260801, todo lo que supere el límite se rechaza."},
  {front: "Referencia humana de OSWorld", back: "~72,4 %, no el 100 %. Las tareas son difíciles de verdad, y la mejor puntuación inicial de un modelo fue del 12,24 %."},
  {front: "Esfuerzo de razonamiento más barato para el uso del ordenador con Claude", back: "No es 'desactivado'. En Sonnet 4.6 / Opus 4.6, `low` usa menos tokens de salida que desactivar el pensamiento, porque menos errores significa menos reintentos. Evita `max` en tareas de interfaz."},
  {front: "Espacio de acciones de Gemini frente al de Anthropic", back: "Gemini elige un conjunto por entorno, con acciones semánticas en navegador (navigate, go_back) y móvil (open_app), y coordenadas normalizadas de 0 a 999. El uso del ordenador de Claude son primitivas mecánicas de escritorio en píxeles de la captura."},
  {front: "safety_decision / pending_safety_checks", back: "Google devuelve una safety_decision (permitido / require_confirmation / bloqueado) por categoría de política; OpenAI devuelve pending_safety_checks que tu código debe confirmar antes de seguir. La barrera está dentro del bucle, no alrededor."},
]} />

## Un harness que sobrevive al contacto con la realidad

<Steps items={[
  {title: "Sandbox primero, siempre", body: "Un contenedor o una VM sin nada valioso dentro. Todos los proveedores lo dicen y todos lo dicen en serio: tarde o temprano el agente hará clic en algo que no querías."},
  {title: "Fija el espacio de coordenadas", body: "Captura, redimensiona en el cliente al límite de tu modelo y conserva el factor de escala (o convierte desde la cuadrícula 0–999 de Gemini). Escríbelo una vez y no vuelvas a pensar en ello."},
  {title: "Pon un tope al bucle", body: "El final es 'no se devuelve ninguna acción más', algo que nunca ocurre si el agente está atascado en un modal que no puede cerrar. Añade un presupuesto máximo de pasos y un detector de bloqueos (capturas idénticas N veces seguidas)."},
  {title: "Decide explícitamente tu política de barreras de seguridad", body: "Con una persona en el bucle, o desatendido con exclusión voluntaria y un radio de impacto más reducido. No lo descubras por accidente cuando una petición de confirmación bloquee tu tarea cron."},
  {title: "Construye una evaluación de diez tareas antes de la segunda funcionalidad", body: "Verificada por ejecución, como hace OSWorld: comprueba que el mundo cambió, no que el agente diga que cambió. Es la única cifra sobre tu sistema que significa algo."},
  {title: "Prefiere la API a los píxeles siempre que puedas", body: "El agente de uso del ordenador más fiable es el que no necesita usar el ordenador. Si el destino tiene una API, un servidor MCP o una CLI, esa vía es más rápida, más barata y órdenes de magnitud más fiable. Las pantallas son el plan de reserva, no el objetivo."},
]} />

Ese último paso es el estratégico. El uso del ordenador es el adaptador universal para el software sin API: aplicaciones de escritorio heredadas, portales de proveedores, cualquier cosa tras un inicio de sesión sin posibilidad de integración. Es un apaño magnífico, y sigue siendo un apaño. Recurre primero a [MCP y herramientas de verdad](/docs/models/claude-mcp-local-tools).

<Quiz questions={[
  {
    q: "Los clics de tu agente de uso del ordenador salen desviados siempre en la misma dirección. ¿Cuál es la causa más probable?",
    options: [
      "El modelo no es lo bastante inteligente para tareas de interfaz",
      "Se aplican sin escalar coordenadas del espacio de píxeles de la captura a una pantalla de otro tamaño",
      "La resolución de pantalla es demasiado alta para la aplicación",
      "Necesitas activar el pensamiento extendido"
    ],
    answer: 1,
    explain: "Un desvío constante en una dirección es la firma de un desajuste de espacios de coordenadas: típicamente una captura Retina 2x, o una captura que redimensionaste sin volver a escalar las coordenadas devueltas. Redimensiona en el cliente y conserva el factor."
  },
  {
    q: "Cuando una API reduce automáticamente las capturas demasiado grandes, ¿por qué confiar en ello es un error y no una comodidad?",
    options: [
      "Hace más lenta la petición",
      "Elimina información de color que el modelo necesita",
      "El modelo devuelve coordenadas en el espacio de la imagen redimensionada, y nunca conoces el factor de escala para volver a mapearlas",
      "Hace que la petición se rechace"
    ],
    answer: 2,
    explain: "El redimensionado ocurre en el servidor, así que tu código no tiene factor de escala. Las coordenadas del modelo son correctas, pero para una imagen que nunca viste. Redimensiona en el cliente para que el factor sea tuyo. (La computer_toolset_20260801 de Claude, en cambio, rechaza las capturas demasiado grandes.)"
  },
  {
    q: "En el uso del ordenador de Claude con Sonnet 4.6, ¿qué ajuste de esfuerzo de razonamiento suele costar MENOS tokens de salida?",
    options: [
      "Pensamiento desactivado por completo",
      "low",
      "max",
      "Todos cuestan exactamente lo mismo"
    ],
    answer: 1,
    explain: "Contraintuitivo pero documentado: `low` usa menos tokens de salida que desactivar el pensamiento, porque un poco de razonamiento evita errores, y los errores provocan reintentos que cuestan mucho más que el razonamiento. `max` añade coste sin ganar precisión en tareas de interfaz."
  },
  {
    q: "La referencia humana de OSWorld ronda el 72 %. ¿Qué implica sobre un agente que obtiene un 75 %?",
    options: [
      "El agente es sobrehumano y está listo para producción en cualquier tarea de interfaz",
      "El benchmark está roto y hay que ignorarlo",
      "Ha superado un listón difícil en promedio en tareas sueltas, pero la puntuación es un resultado de modelo más harness, y la fiabilidad en varios pasos se acumula a la baja",
      "Significa que el agente tendrá éxito el 75 % de las veces en tu flujo de trabajo"
    ],
    answer: 2,
    explain: "La cifra es real, pero corresponde a una combinación de modelo, harness y andamiaje, no a una puntuación portátil del modelo. Y el éxito por paso se acumula: ocho pasos al 95 % cada uno dan solo ~66 % de principio a fin. Construye tu propia evaluación verificada por ejecución."
  },
  {
    q: "¿Por qué una captura de pantalla se considera una entrada no fiable?",
    options: [
      "Las capturas pueden transportar malware en la codificación de la imagen",
      "El texto que aparece en pantalla llega al modelo por el mismo canal que tus instrucciones, así que el contenido de una página puede actuar como instrucción inyectada",
      "Las capturas son siempre demasiado grandes para la API",
      "El modelo no puede leer de forma fiable el texto de las imágenes"
    ],
    answer: 1,
    explain: "Es inyección de prompts a través de píxeles. La documentación de Anthropic señala que Claude a veces seguirá instrucciones halladas en el contenido aunque contradigan las tuyas. De ahí los clasificadores automáticos de capturas, la safety_decision de Google y los pending_safety_checks de OpenAI: la barrera está integrada en el protocolo."
  }
]} />

## Fuentes y lecturas adicionales

- [Anthropic — Computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) — herramientas miembro, acciones por lotes, la migración desde `computer_20251124`, límites de imagen, escalado de coordenadas, clasificadores de inyección.
- [OpenAI — Computer use guide](https://developers.openai.com/api/docs/guides/tools-computer-use) y [recetas de integración](https://developers.openai.com/api/docs/guides/tools-computer-use-integration) — el bucle `computer_call` / `computer_call_output`, comprobaciones de seguridad, detalle de capturas.
- [Google — Gemini computer use](https://aistudio.google.com/docs/computer-use) — los conjuntos de acciones y las coordenadas normalizadas en navegador, móvil y escritorio; categorías de política de `safety_decision`.
- [OSWorld](http://osworld-v1.xlang.ai/) y [xlang-ai/OSWorld](https://github.com/xlang-ai/OSWorld) — el benchmark, su verificación basada en ejecución y la referencia humana.
- [anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts) — la implementación de referencia `computer-use-demo` (contenedor, pantalla virtual, bucle de agente).
- [openai/openai-cua-sample-app](https://github.com/openai/openai-cua-sample-app) — el harness de referencia de OpenAI para el uso del ordenador.
- [browser-use/browser-use](https://github.com/browser-use/browser-use) — un harness de agente de navegador agnóstico al modelo y muy usado, si quieres el caso del navegador sin construir tú el bucle.


## Siguiente

- [Navegadores con sesión compartida para agentes de IA: el patrón ego lite](/docs/models/browser-agents-shared-login)
- [Agentes de escritorio sin píxeles](/docs/models/desktop-agents-accessibility-tree) — otra arquitectura por completo: leer el árbol de accesibilidad del sistema operativo en lugar de la pantalla, y los errores de coordenadas de arriba dejan de existir. Cubre el contrato de referencias, la resolución que falla en cerrado y la regla de reintento entregado frente a no entregado que también necesitan todos los bucles de esta página

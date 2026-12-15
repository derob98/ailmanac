# AI Gateways: LiteLLM, OpenRouter, Portkey, Vercel

> Source: https://derob98.github.io/ailmanac/es/docs/models/ai-gateways-litellm-openrouter-portkey · AILmanac (CC BY 4.0) · last verified 2026-07-27

Un AI gateway de producción es el router que falta entre tu aplicación y cada modelo: Claude, GPT, Gemini, Llama. Compara LiteLLM, OpenRouter, Portkey y Vercel AI Gateway, y conecta Claude Code a través de tu propio proxy.

<LevelBadge level="intermediate" />

En cuanto tu producto habla con más de un modelo, el enfoque de SDK directo se resquebraja. Cada proveedor tiene su propia clave, sus propios límites de tasa, su propio calendario de caídas y su propia factura. Un **AI gateway** es la pequeña pieza de infraestructura que se sitúa entre tu código y cada modelo (Claude, GPT, Gemini, Llama, Kimi, DeepSeek, tu Ollama local) y convierte «N integraciones frágiles» en «un único endpoint que tú controlas». Esta página compara los cuatro gateways que de verdad se despliegan en producción en 2026 (**LiteLLM, OpenRouter, Portkey y Vercel AI Gateway**) y muestra el flujo de trabajo estrella: apuntar **Claude Code** a tu propio gateway para que un solo proxy gestione enrutamiento, presupuestos, registros y fallback para todo el equipo.

<Callout type="objectives" items={[
  "Entender qué es un AI gateway y los cinco problemas que resuelve (muchos proveedores, una API; fallback; claves virtuales; topes de gasto; observabilidad)",
  "Comparar LiteLLM, OpenRouter, Portkey y Vercel AI Gateway en latencia, precios, posibilidad de autoalojamiento y dónde destaca cada uno",
  "Conectar Claude Code a través de tu propio proxy LiteLLM con ANTHROPIC_BASE_URL y una clave virtual para que el equipo comparta límites y registros",
  "Configurar el fallback de OpenRouter para que una caída de Claude promueva silenciosamente a GPT o Gemini en lugar de mostrar un 5xx a los usuarios",
  "Entender el incidente de cadena de suministro de LiteLLM de marzo de 2026 y cómo fijar versiones de forma segura en producción",
]} />

## El problema: un SDK directo por proveedor no escala

La primera integración con Claude es un cambio de dos líneas: `pip install anthropic`, definir `ANTHROPIC_API_KEY` y listo. La segunda (pongamos que quieres hacer fallback a GPT-5.4 cuando Anthropic te limita) es donde la abstracción se rompe. Ahora tienes dos SDK con formatos de petición distintos, dos paneles, dos facturas, dos cadencias de rotación de claves de API y dos juegos de lógica de reintentos. Añade un tercero para Gemini y un cuarto para tu Ollama local, y cada decisión de producto («limitar este equipo a 500 $/mes», «registrar cada prompt para revisión», «dejar que un cliente traiga su propia clave») se convierte en N implementaciones en vez de una.

Un AI gateway concentra esa fontanería en un solo lugar. En concreto, un gateway de producción te da:

- **Un mismo formato de petición para todos los proveedores.** La mayoría de los gateways hablan la API Chat Completions de OpenAI (o Anthropic Messages, o ambas) y traducen por debajo al proveedor real.
- **Fallback y enrutamiento.** Prueba primero con Claude; ante un 429 o un 5xx, reintenta contra GPT o Gemini sin que quien llama se entere. Lo mismo para techos de latencia y rechazos de moderación de contenido.
- **Claves virtuales.** Emite una clave por usuario o por servicio que corresponde a un subconjunto de modelos, con su propio presupuesto y su propio límite de tasa, para que un script descontrolado no pueda vaciar toda la cuenta.
- **Topes de gasto y registros.** Cada petición se etiqueta, se valora y se guarda. Puedes revocar una clave sin tocar Anthropic ni OpenAI, y puedes demostrar a cumplimiento normativo qué se envió y a dónde.
- **Caché.** La caché de prompts (coincidencia exacta) y la caché semántica (coincidencia aproximada) convierten el tráfico repetido en aciertos gratuitos.

No todos los equipos necesitan las cinco. Pero en cuanto dos de ellas están en tu hoja de ruta, operar un gateway sale más barato que reinventarlas por cada proveedor.

---

## Los cuatro gateways que llegan a producción

No hay un único «ganador»: los cuatro líderes ocupan rincones distintos del espacio de diseño (autoalojado frente a hospedado, código abierto frente a propietario, minimalista frente a panel de control).

| Gateway | Despliegue | Modelo de precios | En qué destaca | No es para |
|---|---|---|---|---|
| **LiteLLM** | Autoalojado (Docker) o SDK | Gratis (OSS); plan Enterprise para SSO/auditoría | Proxy de equipo con claves virtuales, presupuestos, sin recargo por token, funciona con más de 100 proveedores con una sola configuración | Equipos sin DevOps que opere Postgres + Redis |
| **OpenRouter** | Solo hospedado | Precio del proveedor + ~5,5 % de comisión por compra de crédito, sin recargo por petición | Acceso sin operaciones a más de 300 modelos con una clave; ideal para productos que dejan al usuario elegir modelo | Organizaciones con requisitos de cumplimiento que necesitan autoalojamiento o residencia de datos |
| **Portkey** | Gateway OSS (npx) o nube hospedada | OSS gratis; la nube tiene niveles por uso | Latencia de gateway inferior a un milisegundo, caché semántica, guardrails, pruebas canary: el enfoque «panel de control» | Equipos que solo quieren el agregador de claves más simple posible |
| **Vercel AI Gateway** | Solo hospedado | Precio del proveedor, sin recargo por token; gratis con los planes de Vercel | Desarrolladores que ya están en Vercel y quieren unificar AI SDK v5/v6 + Anthropic Messages + las API OpenAI Responses | Infraestructura ajena a Vercel o despliegues aislados de la red |

El eje importante para elegir primero: **autoalojado frente a hospedado**. Si tus datos no pueden salir de tu VPC (sectores regulados, residencia en la UE, revisiones de privacidad corporativas), necesitas un gateway autoalojable: LiteLLM o Portkey OSS. Si prefieres pagar a alguien para que lo opere, OpenRouter o Vercel AI Gateway es cuestión de un clic.

El segundo eje: **cuánto plano de control necesitas realmente**. Si eres un producto de una sola persona que solo quiere probar Kimi K3, Claude y Grok lado a lado sin tres registros, OpenRouter es toda la historia. Si eres una organización de 20 personas donde finanzas quiere el gasto mensual por equipo, seguridad quiere claves virtuales con rotación y plataforma quiere métricas en Grafana, estás construyendo sobre LiteLLM o Portkey.

<VerifyNote lastVerified="2026-07-27" source="https://docs.litellm.ai/docs/simple_proxy">
Las funciones y los precios de los gateways cambian rápido. Dos ejemplos medidos en la fecha de verificación: OpenRouter cobra una **comisión de plataforma del 5,5 % sobre las compras de crédito** (no por petición), y el gateway OSS de Portkey anuncia una **sobrecarga inferior a 1 ms**, mientras que OpenRouter hospedado suele añadir **100–150 ms**. Confírmalo en la página actual de precios y de estado de cada proveedor antes de comprometerte. La clasificación anterior (autoalojado frente a hospedado, minimalista frente a panel de control) es estable; las cifras exactas que hay detrás, no.
</VerifyNote>

---

## Flujo estrella: apunta Claude Code a tu propio proxy LiteLLM

El secreto mejor guardado de Claude Code es que respeta `ANTHROPIC_BASE_URL` y `ANTHROPIC_AUTH_TOKEN`. Apúntalas a tu gateway y Claude Code dejará de hablar directamente con `api.anthropic.com`: hablará con *tu* proxy, que reenvía a Anthropic (o a cualquier otro sitio) con la autenticación que *tú* controlas. Para un equipo, esto cambia tres cosas a la vez:

- **Una clave virtual compartida por desarrollador.** Emites y revocas claves en la interfaz del proxy. Nada de credenciales raíz compartidas en archivos `.env`.
- **Presupuestos y registros por desarrollador.** El proxy etiqueta cada petición, así que «quién gastó ayer los 300 $» es una consulta a la base de datos, no un incidente.
- **Alias de modelos.** Puedes fijar `claude-sonnet-4-6` en el proxy para que la deprecación de un modelo sea un cambio de configuración de una línea, no un grep por todo el repositorio.

Arranca un proxy mínimo en tres pasos:

<Steps items={[
  {title: "Instala LiteLLM con el extra proxy", body: "En un venv nuevo o con uv: uv tool install 'litellm[proxy]'. Esto incorpora el servidor del gateway (FastAPI + interfaz de administración) junto al SDK cliente."},
  {title: "Escribe un config.yaml con los modelos Claude que quieras exponer", body: "Los ID de modelo de la izquierda son el ALIAS que ven quienes llaman (el que quieras); litellm_params.model a la derecha es la ruta REAL del proveedor. Pon tu ANTHROPIC_API_KEY en el entorno, no en el archivo."},
  {title: "Arranca el proxy y apunta Claude Code a él", body: "Ejecuta litellm --config config.yaml (puerto 4000 por defecto). Después define ANTHROPIC_BASE_URL con la URL del proxy y ANTHROPIC_AUTH_TOKEN con una clave virtual. Claude Code enrutará cada llamada a través del proxy sin saberlo."},
]} />

El archivo de configuración que lo hace funcionar:

<PromptCard title="config.yaml — Claude Sonnet/Opus/Haiku detrás de LiteLLM">
{`model_list:
  - model_name: claude-opus-4-7
    litellm_params:
      model: anthropic/claude-opus-4-7
      api_key: os.environ/ANTHROPIC_API_KEY
  - model_name: claude-sonnet-4-6
    litellm_params:
      model: anthropic/claude-sonnet-4-6
      api_key: os.environ/ANTHROPIC_API_KEY
  - model_name: claude-haiku-4-5-20251001
    litellm_params:
      model: anthropic/claude-haiku-4-5-20251001
      api_key: os.environ/ANTHROPIC_API_KEY

litellm_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
  # Optional: enable exact-match prompt caching
  cache: true
  cache_params:
    type: redis
    host: os.environ/REDIS_HOST`}
</PromptCard>

Después, desde la shell de cualquier desarrollador:

<PromptCard title="Apunta Claude Code al proxy (.env por desarrollador)">
{`export ANTHROPIC_BASE_URL="https://llm.internal.example.com"
export ANTHROPIC_AUTH_TOKEN="sk-team-alice-9f4c..."   # a VIRTUAL key issued by the proxy

# now every Claude Code call goes through YOUR gateway
claude --model claude-sonnet-4-6`}
</PromptCard>

La ventaja no evidente es la **clave virtual**. La clave maestra es solo para administración y nunca llega a los portátiles. Cada desarrollador recibe una clave virtual que corresponde *solo a los modelos que permites*, tiene *su propio presupuesto mensual* y puede *revocarse en segundos* sin rotar la clave de Anthropic subyacente. Si se pierde un portátil, eliminas una fila en Postgres, no el acceso de todo el equipo.

> **Cuidado:** las mismas variables de entorno funcionan con las integraciones Bedrock y Vertex de Anthropic, pero hay casos límite con las funciones beta experimentales. Para despliegues en Bedrock, la documentación de LiteLLM recomienda definir `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` en `~/.claude/settings.json` para evitar problemas de compatibilidad de cabeceras.

---

## Flujo estrella n.º 2: fallback silencioso con OpenRouter

Si no quieres alojar nada, el array de fallback de OpenRouter es el camino más corto para «reintentar silenciosamente con otro modelo cuando Claude devuelve 429». Envías una lista ordenada; OpenRouter la recorre de arriba abajo y devuelve el primer modelo que respondió.

<PromptCard title="Fallback Claude → GPT → Gemini en una sola petición (OpenRouter)">
{`import openai

client = openai.OpenAI(
    api_key="YOUR_OPENROUTER_KEY",
    base_url="https://openrouter.ai/api/v1",
)

response = client.chat.completions.create(
    model="anthropic/claude-sonnet-5.5",
    extra_body={
        # Ordered fallback. If the first model 429s, is down, or is
        # rejected by moderation, OpenRouter tries the next one.
        "models": [
            "anthropic/claude-sonnet-5.5",
            "openai/gpt-5.4",
            "google/gemini-2.5-pro",
        ],
    },
    messages=[{"role": "user", "content": "Explain B-trees in one paragraph."}],
)

# 'model' in the response tells you which one actually answered.
print(response.model, "->", response.choices[0].message.content)`}
</PromptCard>

Tres cosas que la gente pasa por alto en el primer intento:

- **La facturación sigue al modelo que respondió**, no al que pediste. Si Claude falla y responde GPT-5.4, pagas la tarifa de GPT-5.4 de OpenRouter por esa petición.
- **El fallback se activa con más cosas que un 5xx.** La limitación de tasa, la caída del proveedor, los errores de validación de longitud de contexto y los rechazos de moderación de contenido promueven todos al siguiente modelo. El último es el filo más peligroso: un rechazo de «moderación» de un proveedor puede enrutar silenciosamente a otro más permisivo, que puede ser o no lo que quieres. Revisa tu lista de fallback con el mismo cuidado que una ACL.
- **No puedes mezclar `models` con `fallbacks`.** El endpoint Messages en formato Anthropic usa un array `fallbacks` distinto. Enviar ambas claves en la misma petición devuelve un 400. Elige el formato que habla tu cliente y mantente en él.

---

## El incidente de cadena de suministro de LiteLLM de marzo de 2026: qué hacer de verdad

El **24 de marzo de 2026** a las 10:39 UTC, un atacante publicó dos versiones maliciosas de LiteLLM en PyPI (**v1.82.7 y v1.82.8**) tras robar las credenciales PyPI del mantenedor mediante un compromiso previo de **Trivy**, un escáner de seguridad que se ejecutaba en el pipeline CI/CD de LiteLLM. PyPI puso los paquetes en cuarentena a las 13:38 UTC (unas tres horas después). Durante la ventana de exposición hubo decenas de miles de descargas. La carga útil era un infostealer con mecanismo de persistencia (un archivo `litellm_init.pth` que se ejecutaba en cada invocación de Python, recolectaba credenciales e instalaba una puerta trasera en systemd). La atribución apunta a un grupo rastreado como **TeamPCP**, que también comprometió Trivy y Checkmarx KICS.

Si ejecutas LiteLLM en cualquier entorno, aplica esto una vez y luego consérvalo en el manual de operaciones de tu plataforma:

<Steps items={[
  {title: "Fija una versión conocida como segura", body: "v1.82.6 y anteriores están limpias. v1.83.0 y posteriores (publicadas mediante el pipeline CI/CD v2 reconstruido de LiteLLM) están limpias. Todo lo intermedio debe desinstalarse y el entorno considerarse contaminado. La imagen Docker oficial (ghcr.io/berriai/litellm) NO fue comprometida: el incidente afectó solo a PyPI."},
  {title: "Busca el archivo de persistencia", body: "Busca litellm_init.pth en site-packages. Si existe, trata la máquina como comprometida: rota todas las credenciales que hubiera en variables de entorno o en disco (Anthropic, OpenAI, nube, base de datos, SSH, tokens de K8s) y haz un análisis forense en busca de la puerta trasera en systemd."},
  {title: "Verifica las firmas de las imágenes Docker con cosign", body: "Desde v1.83.0-nightly, LiteLLM firma sus imágenes. Verificarlas con cosign antes del despliegue detecta una repetición de este incidente en la capa del contenedor."},
  {title: "Prefiere la imagen de contenedor a pip install en producción", body: "La imagen Docker se libró del ataque; el wheel de PyPI no. Es una señal duradera: para un servicio en red que guarda claves de API, ejecutar el contenedor fijado es más seguro que un venv instalado con pip en un host compartido."},
  {title: "Añade alertas de tráfico saliente", body: "El malware contactaba con models.litellm[.]cloud y checkmarx[.]zone, y ninguno es legítimo. Las listas de permitidos de salida en los proxies LLM de producción detectan pronto esta clase de ataque."},
]} />

La lección general no es «no uses LiteLLM», sino «asume que cada dependencia de tu pila de IA, incluidos los escáneres de seguridad, puede ser un vector de entrega». Fija versiones, firma imágenes y coloca tu gateway en un segmento de red que solo alcance a los proveedores de modelos.

<VerifyNote lastVerified="2026-07-27" source="https://docs.litellm.ai/blog/security-update-march-2026">
La guía sobre versiones seguras se verificó en la fecha indicada con la publicación oficial del incidente de LiteLLM y el informe de incidente de PyPI. Antes de instalar o actualizar LiteLLM en producción, vuelve a comprobar las versiones seguras vigentes y cualquier CVE posterior en la página de seguridad del proveedor.
</VerifyNote>

---

## Elige el gateway adecuado para tu situación

<Steps items={[
  {title: "¿Cuántos proveedores y quién opera la infraestructura?", body: "Uno o dos proveedores con un equipo pequeño → sáltate el gateway; los SDK directos bastan. Tres o más proveedores O un equipo donde importa «quién tiene la clave» → gateway. Si tienes DevOps y requisitos de privacidad, autoaloja LiteLLM o Portkey OSS. Si prefieres pagar a otro para que lo opere, OpenRouter (solo hospedado) o Vercel AI Gateway (excelente si ya despliegas allí)."},
  {title: "¿Necesitas claves virtuales, presupuestos y gasto por equipo?", body: "Sí → LiteLLM (nativo, maduro) o Portkey (nativo, además de caché semántica). No → OpenRouter o Vercel AI Gateway son más ligeros."},
  {title: "¿Necesitas enrutar entre proveedores en UNA sola petición?", body: "models[] de OpenRouter y los fallbacks mediante provider-options de Vercel AI Gateway son el camino más corto. LiteLLM también lo hace mediante fallbacks: en la configuración, pero se escribe más como un motor de reglas que como un array de una línea."},
  {title: "¿Es Claude Code el consumidor principal?", body: "Entonces LiteLLM gana con mucha diferencia: es el único gateway con documentación de primera para el patrón ANTHROPIC_BASE_URL + clave virtual, así que un equipo de diez usuarios de Claude Code detrás de un proxy simplemente funciona."},
  {title: "¿Estás regulado o aislado de la red?", body: "Solo autoalojado: contenedor del proxy LiteLLM o Portkey OSS con npx @portkey-ai/gateway. Limita la salida del proxy a los proveedores que está autorizado a alcanzar."},
]} />

Combinaciones habituales que llegan a producción:

- **Desarrollador en solitario / prototipo:** OpenRouter directo. Una clave, más de 300 modelos, listo.
- **Equipo pequeño, Claude primero:** proxy LiteLLM con Anthropic + un proveedor de fallback, claves virtuales por ingeniero, caché de prompts en Redis.
- **Producto nativo de Vercel:** Vercel AI Gateway con el AI SDK; añade OpenRouter como fallback `provider-options` para modelos exóticos.
- **Regulado / UE:** LiteLLM o Portkey OSS autoalojado dentro de la VPC, con enmascaramiento de PII mediante Presidio por delante (consulta [Claude + modelos locales](/docs/models/claude-plus-local-models) para el patrón de redacción de datos).
- **Producto de IA con mucho tráfico repetido:** Portkey (la caché semántica suele lograr una reducción de costes del 30–50 % en cargas de tipo chat, según los propios casos de estudio de Portkey; verifícalo con tu tráfico antes de creer las cifras de titular).

---

## Lo que un gateway NO resuelve

Los gateways son middleware: cambian *cómo* llegas a los modelos, no *cuál* es el modelo adecuado. Dos cosas siguen exigiendo trabajo real:

- **Portabilidad de prompts.** Claude, GPT y Gemini responden de forma distinta al mismo prompt, y las convenciones de system prompt varían. Un gateway no reescribe tu prompt para el proveedor de fallback; para eso están [Portar prompts entre modelos](/docs/models/porting-prompts-across-models) y [Traducción entre IA](/docs/prompting/cross-ai-translation).
- **Evals.** El gateway facilita comparar A/B dos modelos con la misma petición. No puede decirte cuál fue realmente mejor en TU tarea. Ejecuta una evaluación de verdad (consulta [Evals](/docs/power-user/evals)) antes de cambiar los valores por defecto.

Un error común es instalar un gateway y dar por resuelto lo «multimodelo». El gateway es la capa de transporte; la portabilidad y las evaluaciones son la capa de producto.

---

<Quiz title="Compruébalo tú mismo" questions={[
  {q: "¿Cuál es la razón principal para poner un AI gateway entre tu aplicación y los proveedores de modelos cuando usas más de dos?", options: ["Los modelos frontier son más baratos a través de un gateway que directamente", "Los gateways hacen que claves virtuales, presupuestos, fallbacks y registro unificado sean una implementación en vez de N, una por proveedor", "Los gateways aceleran la generación de tokens en más de un 20 %"], answer: 1, explain: "Un gateway concentra las cuestiones transversales (autenticación/claves virtuales, presupuestos, fallback, registros, caché) en un solo lugar para que no las reimplementes por cada SDK. Normalmente NO cambia el coste por token (OpenRouter tiene una pequeña comisión por compra de crédito; la mayoría de los demás no aplica recargo por token) y NO acelera la inferencia del modelo en sí."},
  {q: "Apuntas Claude Code a un proxy LiteLLM con ANTHROPIC_BASE_URL. ¿Qué debe ser ANTHROPIC_AUTH_TOKEN?", options: ["La clave de API raíz de Anthropic, reenviada tal cual", "La clave maestra del proxy (credencial de administración)", "Una clave virtual emitida por el proxy, limitada a los modelos permitidos y con su propio presupuesto"], answer: 2, explain: "Quieres una clave virtual por desarrollador para poder revocar, presupuestar y registrar por usuario sin tocar las credenciales compartidas de Anthropic. La clave maestra es solo para administración y nunca debe llegar a los portátiles; la clave real de Anthropic vive en el proxy, no en las máquinas de los desarrolladores."},
  {q: "El array de fallback de OpenRouter pasa al siguiente modelo cuando el primero falla. ¿Con cuál de estos SÍ se activa?", options: ["Solo con errores de red 5xx", "Errores 5xx, límites de tasa, caídas, errores de longitud de contexto Y rechazos de moderación de contenido", "Solo con límites de tasa (429)"], answer: 1, explain: "OpenRouter trata un rechazo de moderación también como disparador de fallback, lo que suele sorprender. Un proveedor más estricto puede pasar silenciosamente a otro más permisivo. Revisa tu lista de fallback con el mismo cuidado que una ACL."},
  {q: "Necesitas instalar LiteLLM en producción. ¿Qué versiones son seguras tras el incidente de marzo de 2026?", options: ["Cualquiera, PyPI ya lo ha limpiado todo", "v1.82.6 y anteriores, O v1.83.0 y posteriores (v1.82.7 y v1.82.8 están comprometidas)", "Solo las versiones posteriores a v2.0.0"], answer: 1, explain: "Solo v1.82.7 y v1.82.8 eran maliciosas (subidas durante una ventana de unas 3 horas el 24 de marzo de 2026 antes de que PyPI las pusiera en cuarentena). v1.82.6 y anteriores están limpias; v1.83.0+ salen del pipeline CI/CD v2 reconstruido de LiteLLM y están limpias. La imagen Docker oficial nunca se vio afectada."},
  {q: "Eres un desarrollador en solitario en Vercel y quieres probar Claude, GPT y Gemini en una tarde. ¿Qué encaja mejor?", options: ["LiteLLM autoalojado con Postgres y Redis", "Vercel AI Gateway u OpenRouter: hospedados, una clave, cero infraestructura", "Montar tu propio agregador con LangChain"], answer: 1, explain: "Para un desarrollador en solitario sin carga operativa, un gateway hospedado es toda la historia. Vercel AI Gateway es nativo si ya despliegas allí; OpenRouter es la opción universal (más de 300 modelos con una clave). LiteLLM autoalojado es excesivo hasta que necesites claves virtuales y presupuestos por equipo."},
]} />

<Flashcards title="Los AI gateways de un vistazo" cards={[
  {front: "AI gateway (definición)", back: "Middleware entre tu aplicación y los proveedores de modelos. Un formato de petición, N proveedores detrás, más claves virtuales, presupuestos, fallback, registros y caché."},
  {front: "LiteLLM", back: "Proxy OSS autoalojado (o SDK). Gratis, más de 100 proveedores, claves virtuales y presupuestos nativos, la mejor integración con Claude Code mediante ANTHROPIC_BASE_URL. Necesita Postgres + Redis en producción."},
  {front: "OpenRouter", back: "Agregador solo hospedado, una clave para más de 300 modelos, ~5,5 % de comisión por compra de crédito, fallback de primera mediante un array models[]. Ideal para productos sin operaciones que dejan al usuario elegir modelo."},
  {front: "Portkey", back: "Gateway OSS (npx) O nube hospedada. Sobrecarga inferior a 1 ms, caché semántica, guardrails, canary. El enfoque 'panel de control'."},
  {front: "Vercel AI Gateway", back: "Solo hospedado, sin recargo por token, unifica Anthropic Messages + OpenAI Responses + OpenAI Chat Completions. Nativo en despliegues de Vercel."},
  {front: "Clave virtual", back: "Clave emitida por el gateway, limitada a los modelos permitidos, con presupuesto por usuario y revocable con independencia de la clave del proveedor. Nunca entregues a un portátil la clave maestra o la clave de API raíz."},
  {front: "Fallback models[] de OpenRouter", back: "Array ordenado en extra_body; OpenRouter lo recorre y devuelve el primer modelo que respondió. Se activa con 5xx, límites de tasa, caídas, errores de contexto Y rechazos de moderación. Pagas el modelo que realmente respondió."},
  {front: "LiteLLM v1.82.7/1.82.8 (mar. 2026)", back: "Versiones de PyPI comprometidas por un ataque a la cadena de suministro (TeamPCP). Versiones seguras: v1.82.6 y anteriores, o v1.83.0+. La imagen Docker ghcr.io/berriai/litellm no se vio afectada. Busca litellm_init.pth para detectar el archivo de persistencia."},
  {front: "Lo que un gateway NO arregla", back: "La portabilidad de prompts (Claude / GPT / Gemini prefieren planteamientos distintos) y las evals (el gateway puede hacer A/B pero no juzgar qué modelo es mejor para tu tarea)."},
]} />

<Callout type="takeaways" items={[
  "Un AI gateway es el router que falta entre tu aplicación y cada modelo: existe para que claves virtuales, presupuestos, fallback, registros y caché sean una sola implementación en vez de N, una por proveedor",
  "Elige primero según DOS ejes: autoalojado frente a hospedado (LiteLLM/Portkey OSS frente a OpenRouter/Vercel) y minimalista frente a panel de control (OpenRouter/Vercel frente a LiteLLM/Portkey)",
  "El flujo estrella de Claude Code: apunta ANTHROPIC_BASE_URL a tu propio proxy LiteLLM y emite claves virtuales por desarrollador; el equipo comparte límites y registros y puede revocar con un clic sin tocar la clave raíz de Anthropic",
  "El array models[] de OpenRouter es el camino más corto al fallback silencioso Claude → GPT → Gemini, pero ojo: los rechazos de moderación también lo activan; revisa la lista como una ACL",
  "Tras el ataque a la cadena de suministro de LiteLLM de marzo de 2026, fija v1.82.6 o anterior, o v1.83.0+; prefiere la imagen Docker firmada a pip; limita la salida del proxy con una lista de permitidos",
  "Un gateway es transporte, no producto: la portabilidad de prompts y las evals siguen exigiendo trabajo real, por muchos modelos que ahora puedas alcanzar",
]} />

## Fuentes y lecturas adicionales

- [LiteLLM — GitHub (BerriAI/litellm)](https://github.com/BerriAI/litellm) — el repositorio de código y las notas de versión actuales
- [LiteLLM Proxy — documentación oficial](https://docs.litellm.ai/docs/simple_proxy) — instalación, config.yaml, claves virtuales, presupuestos
- [Claude Code con LiteLLM — guía rápida oficial](https://docs.litellm.ai/docs/tutorials/claude_responses_api) — configuración de ANTHROPIC_BASE_URL, curl de verificación, notas de seguridad
- [Documentación del proveedor Anthropic en LiteLLM](https://docs.litellm.ai/docs/providers/anthropic) — modelos Claude compatibles y opciones
- [Security Update: Suspected Supply Chain Incident (March 2026) — blog de LiteLLM](https://docs.litellm.ai/blog/security-update-march-2026) — publicación oficial del incidente, versiones seguras, remediación
- [Incident Report: LiteLLM/Telnyx supply-chain attacks — blog de PyPI](https://blog.pypi.org/posts/2026-04-02-incident-report-litellm-telnyx-supply-chain-attack/) — cronología y mitigaciones de PyPI
- [LiteLLM compromised on PyPI — Datadog Security Labs](https://securitylabs.datadoghq.com/articles/litellm-compromised-pypi-teampcp-supply-chain-campaign/) — análisis del malware (litellm_init.pth, dominios de salida)
- [OpenRouter — documentación de fallbacks de modelos](https://openrouter.ai/docs/guides/routing/model-fallbacks) — el array models[], disparadores, reglas de facturación
- [OpenRouter — preferencias de proveedor](https://openrouter.ai/docs/features/provider-routing) — controles avanzados de enrutamiento
- [Portkey AI Gateway — documentación oficial](https://portkey.ai/docs/product/ai-gateway) — caché semántica, guardrails, canary
- [Portkey Gateway — GitHub (OSS)](https://github.com/Portkey-AI/gateway) — gateway de código abierto autoalojable
- [Vercel AI Gateway — documentación oficial](https://vercel.com/docs/ai-gateway) — modelos, proveedores, BYOK, observabilidad
- [Vercel AI Gateway — compatibilidad con la API Anthropic Messages](https://vercel.com/docs/ai-gateway/sdks-and-apis/anthropic-messages-api) — usar el SDK de Anthropic a través de Vercel AI Gateway

Relacionado en este sitio: [La puerta trasera .pth: LiteLLM 1.107.0](/docs/security/pth-backdoor-litellm-supply-chain) — el segundo compromiso, en **octubre de 2026**, el mecanismo `.pth` detrás de ambos y por qué registrar cuerpos de respuesta en un gateway crea un almacén de credenciales · [Patrones de enrutamiento de modelos](/docs/models/model-routing-patterns) — la guía editorial de los *patrones* que ejecuta tu gateway · [Claude + modelos locales: patrones híbridos](/docs/models/claude-plus-local-models) · [Portar prompts entre modelos](/docs/models/porting-prompts-across-models) · [Traducción entre IA](/docs/prompting/cross-ai-translation) · [Evals](/docs/power-user/evals) · [Lo que cuesta la IA según el proveedor](/docs/models/what-ai-costs-across-providers) · [Proxies de IA del mercado gris («Poison Claude»)](/docs/security/gray-market-ai-proxies) — el mismo mecanismo de enrutamiento, convertido en arma


## Siguiente

- [Agentes de programación locales (y cómo combinarlos con Claude)](/docs/models/local-coding-agents)
- [La puerta trasera .pth: LiteLLM 1.107.0 y el código que se ejecuta antes de tu import](/docs/security/pth-backdoor-litellm-supply-chain) — antes de operar un gateway en producción, lee lo que pasó dos veces en 2026 y qué controles aguantaron de verdad

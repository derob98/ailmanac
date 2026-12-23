# Reflect y Focus

> Source: https://derob98.github.io/ailmanac/es/docs/claude-app/reflect-and-focus · AILmanac (CC BY 4.0) · last verified 2026-12-20

El resumen mensual de Claude, los recordatorios de descanso y las horas de silencio — qué muestran, cómo dependen de la memoria y el equilibrio de privacidad que conviene entender.

<LevelBadge level="beginner" />

<VerifyNote lastVerified="2026-12-20" source="https://support.claude.com/en/articles/15672559-see-your-monthly-recap">
El resumen mensual está disponible para todos, pero los recordatorios de descanso y las horas de silencio siguen en beta, y el diseño de los Ajustes está cambiando. Las rutas exactas, la disponibilidad por plan y lo que muestra el resumen pueden cambiar — consulta los Ajustes y el centro de ayuda para ver el comportamiento actual.
</VerifyNote>

<Callout type="objectives" items={["Entender qué muestra Claude Reflect en tu resumen mensual — y qué no", "Ver por qué depende de tener la memoria activada", "Configurar los recordatorios de descanso y las horas de silencio en Settings → Wellbeing", "Sopesar el verdadero equilibrio de privacidad antes de activarlo", "Saber leer las estadísticas de uso sin dejar que te empujen"]} />

El **9 de julio de 2026**, Claude añadió en beta dos funciones discretamente personales: **Reflect** (un resumen mensual de cómo usas Claude) y los **recordatorios de descanso y horas de silencio**. El resumen pasó a estar disponible para todos el **24 de noviembre de 2026**, cuando además llegó a las apps de iPhone y Android. Ocupan poco espacio, pero conviene entenderlas, porque se apoyan en tu **memoria** y determinan cuánto de tu uso analiza Claude.

## Qué te muestra Reflect

Reflect está en **Settings → Wellbeing → Reflect** (elige «View»); en el diseño anterior de Ajustes es **Settings → Reflect**. Una vez al mes muestra:

- los **temas a los que dedicaste tiempo**,
- tu **día más activo y tu hora punta**, y
- **observaciones sobre cómo trabajas** con Claude.

Está disponible en los planes **Free, Pro, Max y Ultra** — no en Team ni Enterprise — en la **web, Claude Desktop y las apps de iOS y Android**. Se está desplegando de forma gradual, así que no todas las cuentas lo ven aún.

No todo cuenta: el trabajo que se ejecuta solo en tu propio ordenador, como las sesiones locales de Claude Code, no se incluye, ni tampoco los chats de incógnito ni las conversaciones que usaron una integración de salud.

<Callout type="warning">
Reflect **requiere que la [memoria](/docs/claude-app/memory) esté activada.** Esa es la dependencia clave: el resumen se genera a partir de lo que Claude retiene de tus conversaciones. Sin memoria, no hay resumen — y activar la memoria para obtenerlo significa que Claude también lleva datos sobre ti de un chat a otro. Decide primero sobre el equilibrio de la memoria; el resumen viene después.
</Callout>

## Recordatorios de descanso y horas de silencio

Por separado, **Settings → Wellbeing** (**Settings → Time and focus** en el diseño anterior) te permite configurar **recordatorios de descanso opcionales** y **horas de silencio** para gestionar tus propios patrones de trabajo. Están **en beta en Free, Pro, Max y Ultra**. Se configuran en la web o en Claude Desktop, y se aplican en web, escritorio y móvil.

- Un **recordatorio de descanso** te avisa cuando has alcanzado el tiempo diario que elegiste; puedes detenerlo, posponerlo o descartarlo.
- Las **horas de silencio** abarcan los días y las horas de inicio y fin que elijas. Abrir Claude en esa franja muestra un recordatorio de que reservaste ese tiempo, y puedes elegir «Continue».

Ninguno es un bloqueo rígido y ambos son independientes de los límites de uso de tu plan. Desactivar el resumen no los borra.

<Steps items={[{title: "Activa la memoria (si quieres Reflect)", body: "Reflect se genera a partir de la memoria, así que actívala primero — o prescinde de Reflect y usa solo los recordatorios de descanso y las horas de silencio."}, {title: "Abre Settings → Wellbeing → Reflect", body: "En la web, Claude Desktop o las apps móviles, abre tu resumen mensual (Settings → Reflect en el diseño anterior)."}, {title: "Lee tu primer resumen con espíritu crítico", body: "Trata los temas, la hora punta y las «observaciones» como un espejo, no como un marcador."}, {title: "Configura recordatorios de descanso y horas de silencio", body: "En Settings → Wellbeing, añade recordatorios de descanso y horas de silencio que se ajusten a cómo quieres trabajar de verdad."}]} />

## El equilibrio que conviene nombrar

Las funciones de estadísticas de uso son útiles y también, por diseño, **orientadas al engagement**: un resumen que celebra tu «día más activo» es un espejo, pero también puede ser un empujón para volver. La cobertura del lanzamiento de Reflect lo describió como una forma de animar *discretamente* a usar más la IA. No es un motivo para evitarlo — es un motivo para leerlo con criterio.

<Callout type="tip">
Una forma sana de usar Reflect: repasa los *temas* para notar adónde fue realmente tu atención, ignora el enfoque de rachas y picos, y deja que las horas de silencio — no un resumen — decidan cuándo te levantas. El valor está en la perspectiva; la gamificación es opcional.
</Callout>

## Cómo se relaciona con otras funciones de memoria

No confundas las distintas cosas que Claude llama «cercanas a la memoria»:

| Función | Qué hace | ¿Necesita memoria activada? |
|---|---|---|
| [Memoria](/docs/claude-app/memory) | Lleva datos sobre ti de un chat a otro | — (es la memoria) |
| **Reflect** | Resumen mensual de temas, hora punta y observaciones de trabajo | **Sí** |
| **Recordatorios de descanso y horas de silencio** | Avisos opcionales, configurados en Settings → Wellbeing | No |
| [Proyectos](/docs/claude-app/projects) | Contexto acotado para un conjunto de trabajo | No |

<Quiz title="Compruébalo tú mismo" questions={[{q: "¿Por qué Claude Reflect requiere que la memoria esté activada?", options: ["La memoria hace la app más rápida", "El resumen se genera a partir de lo que Claude retiene de tus conversaciones", "Es una restricción arbitraria"], answer: 1, explain: "Reflect resume temas, horas punta y patrones de trabajo — todo sacado de la memoria. Con la memoria desactivada, no hay nada que analizar."}, {q: "¿Qué función NO depende de tener la memoria activada?", options: ["El resumen mensual de Reflect", "Los recordatorios de descanso y las horas de silencio", "Ambas dependen de la memoria"], answer: 1, explain: "Los recordatorios de descanso y las horas de silencio son avisos opcionales sencillos; solo el resumen de Reflect se genera a partir de la memoria."}, {q: "¿Cuál es la forma sensata de leer un resumen de Reflect?", options: ["Tratar el «día más activo» como un objetivo que superar", "Usar los temas como espejo de tu atención e ignorar el enfoque de rachas", "Desactivar todas las estadísticas"], answer: 1, explain: "El desglose por temas es realmente informativo; el enfoque de picos y rachas está orientado al engagement. Quédate con la perspectiva y salta la gamificación."}]} />

<Callout type="takeaways" items={["Reflect (Settings → Wellbeing → Reflect) ofrece un resumen mensual de temas, día más activo, hora punta y observaciones de trabajo — disponible para todos en Free, Pro, Max y Ultra en web, escritorio y móvil.", "Requiere que la memoria esté activada, porque el resumen se construye a partir de lo que Claude retiene sobre ti.", "Los recordatorios de descanso y las horas de silencio (aún en beta) son independientes y no necesitan memoria.", "Los resúmenes de uso están orientados al engagement por diseño — lee los temas como un espejo y deja que las horas de silencio, no las rachas, rijan tus descansos."]} />

## Fuentes y lecturas adicionales

- [See your monthly recap — Claude Help Center](https://support.claude.com/en/articles/15672559-see-your-monthly-recap) — dónde está el resumen, disponibilidad por plan y qué muestra.
- [Set break reminders and quiet hours — Claude Help Center](https://support.claude.com/en/articles/15672868-set-break-reminders-and-quiet-hours) — los ajustes de Wellbeing, paso a paso.
- [Monthly recap is now available on mobile — Claude changelog](https://claude.com/changelog/monthly-recap-comes-to-phones) — la entrada de disponibilidad general del 24 de noviembre de 2026.
- [See a monthly recap of how you use Claude — Claude changelog](https://claude.com/changelog/monthly-recap-and-break-reminders) — el lanzamiento en beta del 9 de julio de 2026.
- [Anthropic's new Claude feature is quietly selling you on AI — TechCrunch](https://techcrunch.com/2026/07/09/anthropics-new-claude-feature-is-quietly-selling-you-on-ai/) — la cobertura que enmarcó el ángulo de engagement de Reflect.
- Relacionado en AILmanac: [Memory Across Chats](/docs/claude-app/memory), [Projects](/docs/claude-app/projects) y [Privacy](/docs/foundations/privacy).


## Siguiente

- [Artifacts: Live, Runnable Outputs](/docs/claude-app/artifacts)

# Seguimiento de obsolescencias y migraciones

> Source: https://derob98.github.io/ailmanac/es/docs/whats-new/deprecations · AILmanac (CC BY 4.0) · last verified 2026-11-30

Modelos retirados, indicadores renombrados y cambios incompatibles con notas de migración.

<LevelBadge level="intermediate" />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/about-claude/model-deprecations">
Los calendarios de obsolescencia y los detalles de migración vienen de Anthropic y cambian: confirma siempre las fechas y los sustitutos en la documentación oficial antes de migrar.
</VerifyNote>

Los modelos se retiran, los parámetros se renombran, el comportamiento cambia. Esta página sigue los **cambios incompatibles** para que las actualizaciones no te sorprendan. Si desarrollas sobre la API, échale un vistazo de vez en cuando.

## Por qué importa

Un ID de modelo fijado acabará **obsoleto (deprecated)** y luego **eliminado**. El código que lo escribe a mano se rompe. Un poco de higiene evita sustos a las 2 de la madrugada.

## Reglas de supervivencia

- **Lee los ID de modelo desde la configuración**, nunca esparzas literales por el código: así migrar es un cambio de una línea.
- **Sigue los anuncios** para conocer las fechas de obsolescencia y los sustitutos recomendados.
- **Vuelve a ejecutar tus [evaluaciones](/docs/foundations/evals)** cuando cambies de modelo: el comportamiento puede variar incluso con un modelo «más nuevo y mejor».
- **Prueba antes de la fecha límite**, no después de la eliminación.

## Tipos de cambio habituales

| Cambio | Ejemplo | Qué hacer |
|---|---|---|
| Modelo retirado | Un ID de modelo antiguo deja de funcionar | Pasar al sucesor recomendado; repetir la evaluación |
| Parámetro sustituido | Un control de razonamiento/presupuesto reemplazado por `effort` | Actualizar las llamadas; ver [Thinking y Effort](/docs/api/thinking-and-effort) |
| Cambio de valor por defecto | Un nuevo modelo/comportamiento por defecto | Fijar de forma intencionada; comprobar que tus prompts siguen funcionando |
| Actualización de endpoint/SDK | Nueva versión mayor del SDK | Leer la guía de migración; actualizar de forma deliberada |

## Seguimiento actual

El calendario de referencia está en la [página oficial de obsolescencia de modelos](https://platform.claude.com/docs/en/about-claude/model-deprecations): confirma allí las fechas antes de migrar. Anthropic avisa con al menos 60 días de antelación antes de retirar un modelo publicado públicamente.

### Modelos obsoletos

Dos modelos de Claude publicados públicamente tienen fecha de retirada en el calendario (comprobado el 30 de noviembre de 2026):

| ID del modelo | Obsoleto | Se retira | Sustituto recomendado por Anthropic |
|---|---|---|---|
| `claude-sonnet-4-5-20250929` | 30 de septiembre de 2026 | **30 de noviembre de 2026** | `claude-sonnet-5-5` |
| `claude-opus-4-5-20251101` | 23 de noviembre de 2026 | **22 de enero de 2027** | `claude-opus-5-5` |

Dos detalles fáciles de pasar por alto:

- **Los nombres cortos también desaparecen.** Los avisos de Anthropic indican que cada retirada incluye el ID sin fecha del mismo modelo, así que `claude-sonnet-4-5` y `claude-opus-4-5` no son una vía de escape.
- **La fecha de Sonnet 4.5 es el propio 30 de noviembre de 2026.** Cuando se comprobó esta página ese día, la tabla de estado seguía diciendo *Deprecated*. Trata cualquier ID fijado que quede como roto, sin esperar a que cambie la etiqueta. Estas fechas cubren las plataformas que opera Anthropic; [las plataformas operadas por socios fijan las suyas](https://platform.claude.com/docs/en/about-claude/model-deprecations#overview).

Ninguno de los dos cambios es un simple intercambio de ID: los sustitutos rechazan varias cosas que los modelos 4.5 aceptaban. Sigue las guías oficiales [Opus 4.5 → Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide#migrating-from-claude-opus-45) y [Sonnet 4.5 → Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide#migrating-from-sonnet-45).

También obsoleto: `claude-mythos-preview`, solo por invitación (obsoleto el 9 de junio de 2026, fecha de retirada por anunciar): pasa al modelo actual con verificación obligatoria, que desde el 9 de noviembre de 2026 es `claude-mythos-5-2`. (`claude-mythos-5` y `claude-mythos-5-1` siguen Active, pero cada uno tiene su propia guía de migración que apunta más arriba en la cadena, así que migrar dos veces sería trabajo en vano.)

### Recién superados: Fable 5.1 y Mythos 5.1

**El 9 de noviembre de 2026 salieron `claude-fable-5-2` y `claude-mythos-5-2`**, y las dos páginas oficiales describen ahora a sus predecesores de forma distinta. La [vista general de modelos](https://platform.claude.com/docs/en/models/overview) incluye `claude-fable-5-1` en **«Legacy models (still available)»**; la [tabla de estado](https://platform.claude.com/docs/en/about-claude/model-deprecations#model-status) sigue mostrándolo como **Active**, sin obsolescencia anunciada y con un suelo de retirada no anterior al 1 de septiembre de 2027. Ambas lecturas son coherentes con el vocabulario de Anthropic — *Legacy* significa «ya no recibe actualizaciones y podría quedar obsoleto en el futuro», un peldaño antes de *Deprecated* —, pero las páginas no dicen lo mismo, así que cita la tabla de estado cuando importe una fecha.

Algo inusual: no hay argumento de coste para esperar. **Fable 5.2 es más barato que Fable 5.1** (8 $/40 $ frente a 10 $/50 $), la primera versión intermedia de un modelo insignia de Claude en la que ocurre. Tampoco es un simple intercambio de ID: la comprobación del prefijo de los bloques de thinking, que con Fable 5.1 solo daba error en cuentas creadas a partir del 31 de agosto de 2026, ahora devuelve un **400 en todas las cuentas**, de modo que un arnés que edita el historial de la conversación puede funcionar bien hoy y fallar justo después del cambio. Consulta [Claude Fable 5.2: guía de migración](/docs/models/fable-5-2-field-guide) para los cuatro cambios incompatibles y el orden de migración.

`claude-haiku-4-5-20251001` es el siguiente ID a vigilar, y el único modelo que sigue **Active** **después** de su fecha mínima posible de retirada: ese suelo era el **15 de octubre de 2026**, y ya pasó. Haiku 4.5 también figura entre los **modelos legacy** de la vista general, con un sucesor directo en `claude-haiku-5-5` (publicado el 7 de octubre de 2026). A 30 de noviembre de 2026, la tabla de estado oficial lo sigue listando como **Active**, sin obsolescencia anunciada, así que las dos lecturas no entran en conflicto: en el vocabulario de ciclo de vida de Anthropic, «legacy» significa *ya no recibe actualizaciones y puede quedar obsoleto en el futuro*, un peldaño antes de «deprecated». Que llegue una fecha «no antes de» es una señal para planificar, no una caída: Anthropic se compromete a un preaviso de al menos 60 días, y ese plazo empieza cuando se emite el aviso, no cuando pasa la fecha mínima. Los dos modelos 4.5 son los ejemplos: el suelo de Sonnet 4.5 era el 29 de septiembre de 2026, su aviso salió el 30 de septiembre y la retirada llegó dos meses después; el aviso de Opus 4.5 salió el 23 de noviembre, un día *antes* de su suelo del 24 de noviembre, con retirada 60 días después del aviso. Si fijas este ID, la migración ya merece programarse en vez de vigilarse, y no es un simple intercambio de ID: consulta [Claude Haiku 5.5: el precipicio de precio de los 100K](/docs/models/haiku-5-5-the-100k-price-cliff) para los cinco cambios que devuelven 400 y los seis que devuelven 200. Confirma en la [tabla oficial de estado de modelos](https://platform.claude.com/docs/en/about-claude/model-deprecations#model-status) antes de migrar.

### Retirados recientemente

- `claude-opus-4-1-20250805` (Opus 4.1) se **retiró el 5 de agosto de 2026**: pasa a `claude-opus-4-8` (o directamente a `claude-opus-5`).
- `claude-opus-4-20250514` (Opus 4) y `claude-sonnet-4-20250514` (Sonnet 4) se **retiraron el 15 de junio de 2026**: los sustitutos que indica Anthropic son ahora `claude-opus-4-8` y `claude-sonnet-5-5` respectivamente. La columna de sustitutos de la página oficial se mantiene al día con cada modelo nuevo, así que vuelve a leerla en lugar de fiarte de un sustituto anotado hace meses.

Las llamadas a cualquier ID retirado devuelven ahora un error de la API. Si tu código aún fija uno de estos, es lo primero que debes arreglar.

### Obsolescencia de parámetros

Los parámetros de muestreo `temperature`, `top_p` y `top_k` van camino de desaparecer, y **ahora hay dos reglas distintas según la versión de la API que envíes.**

- **Con `anthropic-version: 2023-06-01`** (la que envía toda versión mayor de SDK publicada antes del 21 de octubre de 2026): en los **modelos de la generación Claude 4.7 y posteriores** — Opus 4.7, Opus 4.8, Opus 5, Opus 5.5, Sonnet 5, Sonnet 5.5, Haiku 5.5, Fable 5, Fable 5.1, Fable 5.2, Mythos 5, Mythos 5.1, Mythos 5.2 — **y en Claude Mythos Preview**, fijar cualquiera de ellos a un valor **distinto del predeterminado** devuelve un **error 400**. Los valores predeterminados se aceptan y los modelos más antiguos siguen aceptando valores no predeterminados. Fíjate en los números de versión, no en los nombres: **Haiku 5.5 rechaza** los valores de muestreo no predeterminados, mientras que el más antiguo **Haiku 4.5 aún los acepta**, igual que Opus 4.6 y Sonnet 4.6.
- **Con `anthropic-version: 2026-10-21`**: los tres parámetros están **eliminados**. Enviar uno devuelve un **400 en todos los modelos, incluso con el valor predeterminado del parámetro**. Las versiones mayores más recientes de los SDK y la CLI `ant` los han quitado de sus tipos de petición y de sus opciones.

En ambos casos la solución es la misma: omite los tres y orienta el comportamiento con el [prompting](/docs/prompting/prompting-claude) y [Thinking y Effort](/docs/api/thinking-and-effort). El único caso sin sustituto es una temperatura *deliberadamente reducida* en un modelo más antiguo que aún la respeta: las opciones documentadas por Anthropic son dejar de enviar el parámetro o mantener esa petición en `2023-06-01`. El desglose completo de qué versión usas y qué más cambia con ella: [API Version 2026-10-21](/docs/api/api-version-2026-10-21).

Confirma siempre tus ID de modelo con la tabla [Modelos y precios actuales](/docs/whats-new/models-and-pricing); si usas un ID antiguo, planifica una migración.

## Siguiente

- [Errores, límites de tasa y fiabilidad](/docs/api/errors-and-rate-limits)
- [Modelos y precios actuales](/docs/whats-new/models-and-pricing)
- [Evaluar la calidad de la IA (Evals)](/docs/foundations/evals)

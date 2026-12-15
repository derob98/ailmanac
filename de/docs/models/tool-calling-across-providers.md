# Tool Calling über Anbieter hinweg

> Source: https://derob98.github.io/ailmanac/de/docs/models/tool-calling-across-providers · AILmanac (CC BY 4.0) · last verified 2026-11-11

Jeder große Anbieter beherrscht Function Calling, und keine zwei stimmen auch nur bei einem Feldnamen überein. Die vier Dialekte nebeneinander, der Bug „arguments ist ein String“, der jede Portierung bricht, der eine Anbieter ganz ohne Korrelations-ID und warum das Erzwingen eines Tools das Muster ist, das nur bei Claudes neuesten Modellen scheitert und sonst nirgends.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Dieselbe Tool-Definition in allen vier Wire-Dialekten lesen — Anthropic, OpenAI Chat Completions, OpenAI Responses und Gemini — und zwischen ihnen übersetzen, ohne Feldnamen zu raten",
  "Den häufigsten Portierungsfehler vermeiden: Argumente kommen bei manchen Anbietern als JSON-String an und bei anderen als geparstes Objekt",
  "Wissen, welcher Anbieter gar keine Korrelations-ID liefert und was man dagegen tut",
  "Verstehen, warum das Erzwingen eines Tool-Aufrufs überall portabel ist, AUSSER bei Claudes neuesten Modellen — das Gegenteil dessen, was die meisten annehmen",
  "Die drei Schema-Dialekte unterscheiden: rohes JSON Schema, die Strict-Mode-Teilmenge von OpenAI und Geminis OpenAPI-Teilmenge mit eigenen Ablehnungsgrenzen",
  "Einen Anbieter-Adapter entwerfen, der die fünf Dinge isoliert, die sich wirklich unterscheiden, statt Ihre Agent-Schleife pro Hersteller neu zu schreiben",
]} />

<VerifyNote lastVerified="2026-11-11" source="https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools">
Jeder Feldname und jeder Enum-Wert auf dieser Seite wurde zum oben genannten Datum aus der aktuellen Dokumentation des jeweiligen Anbieters gelesen. Wire-Formate ändern sich — Google hat seine Function-Calling-Dokumentation auf eine neue API umgestellt und bezeichnet die klassische Form inzwischen als „Legacy“ —, prüfen Sie daher jeden Hersteller vor dem Release erneut: [Anthropic](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools) · [OpenAI](https://developers.openai.com/api/docs/guides/function-calling) · [Google](https://aistudio.google.com/docs/function-calling) · [Mistral](https://docs.mistral.ai/capabilities/function_calling) · [vLLM](https://docs.vllm.ai/en/latest/features/tool_calling/) · [Ollama](https://github.com/ollama/ollama/blob/main/docs/api.md).
</VerifyNote>

Tool Calling ist die portabelste Idee im Agent Engineering und der am wenigsten portable *Code*. Das Konzept ist überall identisch: Sie beschreiben einige Funktionen mit einem JSON-Schema, das Modell antwortet mit der Bitte um eine davon, Sie führen sie aus, geben das Ergebnis zurück, die Schleife läuft weiter. Vier Anbieter, ein Konzept — und **kein einziger gemeinsamer Feldname** auf dem gesamten Hin und Zurück.

Diese Seite ist die Übersetzungsschicht. Wenn Sie die Anthropic-Form im Detail wollen — die drei Regeln zur Nachrichtenform, die einen 400 zurückgeben, `strict: true`, Server-Tools —, finden Sie sie unter [Tool Use / Function Calling](/docs/api/tool-use). Hier interessiert nur, was sich beim Wechsel ändert.

## Dasselbe Tool, vier Dialekte

Ein Tool, `get_weather`, auf vier Arten geschrieben. Lesen Sie die drei Zeilen, die sich unterscheiden, nicht die, die übereinstimmen.

| | Anthropic Messages | OpenAI Chat Completions | OpenAI Responses | Gemini (klassisch) |
|---|---|---|---|---|
| **Wohin die Tools gehören** | `tools: [...]` | `tools: [...]` | `tools: [...]` | `tools: [{functionDeclarations: [...]}]` |
| **Form der Definition** | flach: `name`, `description`, `input_schema` | verschachtelt: `{type: "function", function: {...}}` | flach: `{type: "function", name, ...}` | flach, innerhalb von `functionDeclarations` |
| **Schema-Schlüssel** | `input_schema` | `parameters` | `parameters` | `parameters` |
| **Anfrage des Modells** | `tool_use`-Content-Block | `tool_calls[]` an der Nachricht | `function_call`-Element | `functionCall`-Part |
| **Argumentfeld** | `input` — **ein Objekt** | `function.arguments` — **ein String** | `arguments` — **ein String** | `args` — **ein Objekt** |
| **Korrelations-ID** | `id` | `id` | `call_id` | `id` |
| **Ihre Antwort** | `tool_result`-Block | Nachricht mit `role: "tool"` | `function_call_output`-Element | `functionResponse`-Part |
| **ID-Feld in der Antwort** | `tool_use_id` | `tool_call_id` | `call_id` | `id` |
| **Ergebnis-Nutzlast** | `content` (String *oder* typisierte Blöcke) | `content` (String) | `output` (String) | `response` (strukturiertes Objekt) |
| **Fehlersignalisierung** | `is_error: true` im Ergebnis | kein eigenes Feld | kein eigenes Feld | kein eigenes Feld |

Mistral folgt exakt der Spalte von OpenAI Chat Completions — verschachteltes `function`-Objekt, `tool_calls` mit `id` und eine `role: "tool"`-Antwort mit `name`, `content` und `tool_call_id`.

:::tip[Die drei Zeilen, die Leute einen Tag kosten]
`input_schema` gegen `parameters`, `input` gegen `arguments` und `tool_use_id` gegen `tool_call_id` gegen `call_id` gegen `id`. Alles andere in dieser Tabelle ist kosmetisch. An diesen dreien erzeugt eine Portierung unbemerkt eine Schleife, die nie endet.
:::

## Der Bug „arguments ist ein String“

Das ist der häufigste anbieterübergreifende Fehler, und er kündigt sich nicht mit einem Typfehler an.

<Steps items={[
  {title: "Bei Anthropic und Gemini sind die Argumente bereits geparst", body: "Anthropics tool_use-Block trägt input als JSON-Objekt. Geminis functionCall-Part trägt args als Objekt. Sie lesen die Felder direkt und machen weiter."},
  {title: "Bei OpenAI und Mistral sind die Argumente ein JSON-kodierter String", body: "Chat Completions liefert function.arguments, die Responses API liefert arguments — beides sind Strings mit JSON. Sie müssen sie vor der Verwendung parsen."},
  {title: "Warum sich der Bug versteckt", body: "In einer dynamischen Sprache wirft der Zugriff auf einen Schlüssel eines Strings nicht dort, wo man es erwartet — er liefert undefined oder löst tief im Handler eine Ausnahme aus, und dem Modell wird ein „halluziniertes falsches Argument“ angelastet, obwohl die Nutzlast perfekt war. Das Erkennungszeichen ist ein Tool, das bei einem Anbieter funktioniert und bei einem anderen mit identischen Prompts fast leere Werte liefert."},
  {title: "Die Lösung ist eine Zeile im Adapter, nicht im Handler", body: "Normalisieren Sie an der Grenze: parsen bei Anbietern, die einen String senden, durchreichen bei denen, die ein Objekt senden, und jeder nachgelagerte Tool-Handler darf von einem geparsten Objekt ausgehen. Verteilen Sie das Parsen nie auf die Handler — so entsteht eine Codebasis, in der die Hälfte der Tools bei der Hälfte der Anbieter funktioniert."},
  {title: "Einen Parse-Fehler dann als Tool-Ergebnis behandeln, nicht als Ausnahme", body: "Fehlerhaftes JSON in diesem String ist möglich, sofern Sie keinen Constrained-Decoding-Modus nutzen. Fangen Sie es ab und geben Sie den Fehler als Tool-Ergebnis an das Modell zurück, damit es erneut versuchen kann — die Schleife abstürzen zu lassen, lehrt das Modell nichts."}
]} />

<PromptCard title="Ein Normalisierer, der alle vier Dialekte in eine interne Form überführt">{`// One adapter, four dialects. Every tool handler downstream sees {id, name, args}.
function normalizeToolCalls(providerResponse, provider) {
  switch (provider) {
    case "anthropic":
      // stop_reason === "tool_use"; arguments are ALREADY an object
      return providerResponse.content
        .filter((b) => b.type === "tool_use")
        .map((b) => ({ id: b.id, name: b.name, args: b.input }));

    case "openai-chat":
    case "mistral": {
      const calls = providerResponse.choices[0].message.tool_calls ?? [];
      // .arguments is a STRING — parse it exactly here and nowhere else
      return calls.map((c) => ({
        id: c.id,
        name: c.function.name,
        args: parseOrError(c.function.arguments),
      }));
    }

    case "openai-responses":
      return providerResponse.output
        .filter((i) => i.type === "function_call")
        .map((i) => ({
          id: i.call_id,                      // note: call_id, not id
          name: i.name,
          args: parseOrError(i.arguments),    // also a STRING
        }));

    case "gemini": {
      const parts = providerResponse.candidates[0].content.parts ?? [];
      return parts
        .filter((p) => p.functionCall)
        // Gemini echoes an id you must send back on the functionResponse
        .map((p) => ({ id: p.functionCall.id, name: p.functionCall.name, args: p.functionCall.args }));
    }
  }
}

function parseOrError(s) {
  try { return JSON.parse(s); } catch { return { __parseError: s }; }
}`}</PromptCard>

### Ollama hat keine Korrelations-ID

Das verdient eine eigene Überschrift, weil es eine Annahme bricht, die Ihr Adapter mit ziemlicher Sicherheit enthält. Ollamas `/api/chat` akzeptiert das `tools`-Feld im OpenAI-Stil und liefert `tool_calls`, deren Einträge eine `function` mit `name` und `arguments` tragen — aber die dokumentierte Tool-Ergebnis-Nachricht hat **kein `tool_call_id`-Feld**. Die Zuordnung erfolgt über Position und Tool-Namen statt über eine ID.

Das zählt, sobald ein Modell zwei Tools auf einmal anfordert: Ohne ID zum Abgleichen können Sie Ergebnisse nicht in anderer Reihenfolge zurückgeben, und zwei Aufrufe desselben Tools mit unterschiedlichen Argumenten sind nur an ihrer Position im Array zu unterscheiden. Wenn Sie denselben Agenten sowohl gegen einen gehosteten Anbieter als auch gegen ein lokales Ollama-Modell laufen lassen — ein verbreiteter Spar-Aufbau, beschrieben unter [Claude plus lokale Modelle](/docs/models/claude-plus-local-models) —, lassen Sie Ihren Adapter lokal eine indexbasierte ID erzeugen und die Array-Reihenfolge strikt beibehalten. Ollama bietet außerdem einen OpenAI-kompatiblen `/v1`-Endpunkt, der das leichtere Ziel ist, wenn Ihr Client bereits auf die OpenAI-Form geschrieben ist.

## Ein Tool erzwingen: die Portabilitätsfalle, die niemand erwartet

Jeder Anbieter hat einen Regler für „Sie müssen ein Tool aufrufen“. Sie stimmen meist überein — und dann bricht Claudes neuestes Modell das Muster, das Gegenteil der üblichen Geschichte, in der Anthropic die portable Basis ist.

| Anbieter | Werte | Ein bestimmtes Tool erzwingen |
|---|---|---|
| Anthropic | `auto` (Standard mit Tools), `any`, `tool`, `none` | `{"type": "tool", "name": "..."}` |
| OpenAI | `"auto"` (Standard), `"required"`, `"none"` | `{"type": "function", "name": "..."}` oder `allowed_tools` |
| Gemini (klassisch) | `VALIDATED`, `AUTO`, `ANY`, `NONE` | `ANY` plus `allowed_function_names` |
| Mistral | `auto` (Standard), `any`, `none` | — |

<Callout type="warning" items={[
  "Bei Claude Fable 5.2 und 5.1, Mythos 5.2 und 5.1, Opus 5.5 und Sonnet 5.5 liefern die tool_choice-Werte any und tool einen 400-Fehler. Die portabel aussehende Zeile in Ihrem Adapter ist die, die scheitert, und nur bei den neuesten Modellen — dort, wo Sie am liebsten laufen möchten.",
  "Anthropics Empfehlung lautet, stattdessen auto zusammen mit Strict Tool Use zu verwenden. none funktioniert weiterhin überall."
]} />

Zwei weitere Asymmetrien in dieser Tabelle übersieht man leicht:

- **Geminis `VALIDATED` ist ein Modus, den die anderen nicht haben.** Er wird zum Standard, wenn auch eingebaute Tools oder strukturierte Ausgaben aktiviert sind, und beschränkt die Ausgabe auf einen Funktionsaufruf oder Text *mit Schematreue* — eine Zwischenstufe zwischen „frei entscheiden“ und „Sie müssen etwas aufrufen“.
- **Geminis `ANY`-Modus hat eine Obergrenze für die Schema-Komplexität.** Die Dokumentation sagt ausdrücklich, dass im `ANY`-Modus sehr große oder tief verschachtelte Schemas abgelehnt werden können, weil das Schema in einen Zustandsautomaten kompiliert wird, dessen Zustände, Verzweigungen und Verschachtelungstiefe begrenzt sind; wird das überschritten, folgt ein `400 INVALID_ARGUMENT`. Ein Schema, das bei anderen Anbietern nur ausführlich ist, kann hier *ungültig* sein.

Mehr dazu, warum erzwungene Tool-Nutzung bei Claude auslaufen soll — und welche zwei voneinander unabhängigen Aufgaben sie erfüllte —, finden Sie unter [Tool Use / Function Calling](/docs/api/tool-use).

## Drei Schema-Dialekte, nicht einer

Alle sagen „JSON Schema“. Nur manche meinen es auch so.

<Steps items={[
  {title: "Rohes JSON Schema — Anthropic, OpenAI (nicht strict), Mistral, Ollama", body: "Sie übergeben ein gewöhnliches JSON-Schema-Objekt, und das Modell behandelt es als Orientierung. Nicht unterstützte Schlüsselwörter werden meist ignoriert statt abgelehnt, was zur Anfragezeit nachsichtig und beim Debuggen wenig hilfreich ist: Eine vom Anbieter stillschweigend verworfene Einschränkung sieht genauso aus wie ein Modell, das sie ignoriert hat."},
  {title: "OpenAI Strict Mode — eine bewusst verengte Teilmenge", body: "strict: true an einem Tool fügt strukturelle Anforderungen hinzu: additionalProperties: false an jedem Objekt, JEDE Eigenschaft in required aufgeführt (ein optionales Feld als Union mit null modellieren, statt es wegzulassen) und eine Wurzel, die ein Objekt ist und kein nacktes Array oder Primitiv. Die unterstützte Oberfläche umfasst Basistypen, array mit items, object mit properties, enum und $ref/$defs für Rekursion. OpenAIs Dokumentation vermerkt, dass manche Schlüsselwörter nicht unterstützt werden, ohne eine vollständige Ausschlussliste zu veröffentlichen — behandeln Sie ein unbekanntes Schlüsselwort also als nicht unterstützt, bis eine Anfrage das Gegenteil beweist."},
  {title: "Gemini — eine Teilmenge des OpenAPI-Schemas, nicht JSON Schema", body: "Die Dokumentation beschreibt das parameters-Format als Teilmenge des OpenAPI-Schemas. Praktisch ist das der Dialekt, der am ehesten ein von anderswo portiertes Schema ablehnt, und der, bei dem Sie mit Ihrem echten Schema testen sollten statt mit einem Spielzeug."},
  {title: "Der portable Zug: das einfachste Schema schreiben, das funktioniert", body: "Flache Objekte, primitive und Enum-Eigenschaften, flache Arrays, explizites required, additionalProperties: false, keine raffinierte Komposition. Ein Schema, das den OpenAI Strict Mode erfüllt und für den Gemini-ANY-Modus flach genug bleibt, wird überall akzeptiert — und Modelle folgen einfachen Schemas ohnehin zuverlässiger, Sie verlieren also fast nichts."}
]} />

Anthropics eigenes `strict: true` wird unter [Tool Use](/docs/api/tool-use) behandelt, der schemabeschränkte *Antwort*-Pfad (im Unterschied zu einem Tool-Aufruf) unter [Structured Output](/docs/api/structured-output).

## Was das Ergebnis enthalten darf

Asymmetrisch auf eine Weise, die für multimodale Agenten zählt:

- **Anthropic** — `tool_result.content` nimmt einen einfachen String *oder* ein Array typisierter Content-Blöcke: `text`, `image`, `document`, `search_result`. Ein Tool kann einen Screenshot zurückgeben, und Claude sieht ihn sich an.
- **Gemini** — `functionResponse.response` ist per Design ein strukturiertes Objekt, kein bloßer String.
- **OpenAI** — der `content` der Chat-Completions-`tool`-Nachricht und das `function_call_output.output` der Responses API sind als String-Felder dokumentiert, Sie kodieren strukturierte Daten also selbst als JSON.

Der portable kleinste gemeinsame Nenner ist daher „ein JSON-String“, und der Preis dafür ist der Verzicht auf Anthropics Fähigkeit, ein Bild aus einem Tool zurückzugeben. Wenn Ihr Agent Screenshots macht, scrapt oder rendert, ist das kein kleiner Verlust — halten Sie es als anbieterspezifische Fähigkeit hinter einem Feature-Flag, statt es wegzuebnen.

## Open Weights: Der Parser gehört zum Deployment

Ein Open-Weight-Modell erbt Tool Calling nicht kostenlos. Die Wire-Form ist OpenAI-kompatibel, aber das *Extrahieren* eines Tool-Aufrufs aus dem Rohtext des Modells ist eine serverseitige Angelegenheit, die Sie konfigurieren müssen.

- **vLLM** liefert die OpenAI-kompatible Form `tools`/`tool_calls` auf `/v1/chat/completions`, verlangt aber `--enable-auto-tool-choice` plus ein `--tool-call-parser`, das einen modellspezifischen Parser nennt (der mitgelieferte Satz umfasst `llama3_json`, `mistral`, `hermes`, `granite`, `jamba`, `deepseek_v3`, `pythonic` und mehr; eigene Parser lassen sich mit `--tool-parser-plugin` registrieren).
- Ohne geladenen Parser liefert eine Anfrage mit einem benannten `tool_choice` **HTTP 400**. Die erste Nutzung einer benannten Wahl zahlt zudem eine einmalige Latenz für das Kompilieren des Zustandsautomaten.
- Der ehrliche Vorbehalt steht in vLLMs eigener Dokumentation: Bei manchen Modellen im Mistral-Format ist ein Aufruf **nicht garantiert**, selbst wenn die Tool-Wahl erzwungen wird. Jeder Vertrag Ihres Agenten, der auf „erzwungen heißt erzwungen“ baut, braucht hier einen Rückfallpfad.

<PromptCard title="Ein Open-Weight-Modell mit funktionierenden Tool-Aufrufen bereitstellen (vLLM)">{`# The two flags are not optional: without them a named tool_choice returns 400.
vllm serve <model-id> \\
  --enable-auto-tool-choice \\
  --tool-call-parser hermes          # must match the model's tool-call format

# Then point any OpenAI-shaped client at it:
#   base_url = "http://localhost:8000/v1"
# Your adapter's "openai-chat" branch works unchanged — but keep a fallback
# for the documented case where a forced call does not arrive.`}</PromptCard>

Das umgebende Setup finden Sie unter [Modelle lokal mit Ollama ausführen](/docs/models/run-models-locally-ollama) und [Lokale Coding-Agenten](/docs/models/local-coding-agents).

## Google hat die Dokumentation — und die API — umgezogen

Aktuell genug, um es eigens hervorzuheben, denn es ändert, auf welche Form Sie schreiben sollten. Googles Function-Calling-Dokumentation ist umgezogen: Die Seite unter `ai.google.dev` liefert nun standardmäßig eine **neue Interactions API** aus und leitet zu AI Studio weiter, während die klassische Generate-Content-Form — `functionDeclarations`, `functionCall`, `functionResponse`, `tool_config.function_calling_config.mode` — **ausdrücklich als „Legacy“ gekennzeichnet** ist.

Die neue Interactions API verwendet eine flache Tool-Form, die näher an OpenAI liegt: `{type: "function", name, description, parameters}`; die Anfrage des Modells kommt als `FunctionCallStep` mit `name` und `arguments`, und der Modus wird über `tool_choice` innerhalb von `generation_config` mit `auto`, `any` und `none` gesetzt, plus `allowed_tools`, um einzuschränken, welche Tools aufgerufen werden dürfen.

Die strategische Lesart: **Die Branche konvergiert auf die flache Form von OpenAI**, und Google hat sich gerade darauf zubewegt. Das lässt das Problem nicht verschwinden — die Spaltung bei der Argumentkodierung und bei den ID-Feldern überlebt die Konvergenz —, aber es bedeutet, dass eine heute geschriebene neue Integration die flache Form anpeilen sollte und dass die klassische Gemini-Spalte in der Tabelle oben jetzt Wartungsarbeit ist und keine Neuentwicklung.

## Die Portabilitäts-Checkliste

<Steps items={[
  {title: "Alle vier Dialekte noch heute hinter einen Adapter legen", body: "Zwei Funktionen: eine, die Ihre interne Tool-Liste in die Definitionsform des Anbieters überführt, und eine, die die Antwort des Anbieters in {id, name, args} normalisiert. Wenn Anbieternamen irgendwo sonst in Ihrer Codebasis auftauchen, portieren Sie zweimal."},
  {title: "Die Argumentkodierung genau einmal normalisieren", body: "Parsen Sie dort, wo der Anbieter einen String sendet, reichen Sie durch, wo er ein Objekt sendet, und machen Sie einen Parse-Fehler zu einem Tool-Ergebnis statt zu einer Ausnahme."},
  {title: "Nie annehmen, dass eine Korrelations-ID existiert", body: "Erzeugen Sie eine indexbasierte ID, wenn der Anbieter keine liefert, und bewahren Sie die Array-Reihenfolge strikt, damit der positionelle Abgleich weiter funktioniert."},
  {title: "Erzwungene Tool-Wahl als Fähigkeit behandeln, nicht als Einstellung", body: "Erkennen Sie sie per Feature-Detection. Sie wird bei Claudes neuesten Modellen nicht unterstützt, ist bei manchen Modellformaten unter vLLM unzuverlässig und im ANY-Modus von Gemini durch die Schema-Komplexität begrenzt. Gestalten Sie den Prompt so, dass auto das richtige Tool wählt, und behalten Sie das Erzwingen als Optimierung."},
  {title: "Ein Schema schreiben, das den engsten Dialekt erfüllt", body: "Flach, nicht tief, explizites required, additionalProperties: false, keine exotischen Schlüsselwörter. Es besteht den OpenAI Strict Mode, überlebt Geminis OpenAPI-Teilmenge, und Modelle befolgen es besser."},
  {title: "Bewusst entscheiden, worauf Sie verzichten", body: "Ein Bild aus einem Tool zurückgeben, ein bestimmtes Tool erzwingen und Geminis VALIDATED-Modus sind echte Fähigkeiten, die den kleinsten gemeinsamen Nenner nicht überleben. Halten Sie sie hinter Flags, statt so zu tun, als seien die Anbieter identisch."},
  {title: "Die Schleife testen, nicht den Aufruf", body: "Ein einzelner erfolgreicher Tool-Aufruf beweist fast nichts. Die Bugs leben im Hin und Zurück: der zweite Turn, zwei Aufrufe auf einmal, ein Tool, das einen Fehler liefert, und ein Ergebnis, das kein einfacher String ist."}
]} />

<Flashcards title="Feldnamen, die man sich merken sollte" cards={[
  {front: "Anthropic: Schema-Schlüssel, Anfrageblock, Antwortblock", back: "input_schema am Tool; ein tool_use-Content-Block mit id, name und input (ein Objekt); ein tool_result-Block mit tool_use_id, content und optionalem is_error. Das stop_reason auf oberster Ebene ist „tool_use“."},
  {front: "OpenAI Chat Completions: die drei Feldnamen", back: "parameters am verschachtelten function-Objekt; tool_calls[] an der Assistant-Nachricht, wobei function.arguments ein JSON-STRING ist; eine Antwortnachricht mit role „tool“ und tool_call_id."},
  {front: "OpenAI Responses: was sich gegenüber Chat Completions ändert", back: "Die Tool-Definition wird flach — {type: „function“, name, parameters, strict}. Die Anfrage kommt als function_call-Element, die Antwort ist ein function_call_output-Element, und das ID-Feld heißt call_id statt tool_call_id."},
  {front: "Gemini (klassisch): die vier Namen", back: "tools: [{functionDeclarations: [...]}]; ein functionCall-Part mit name, args (ein Objekt) und id; ein functionResponse-Part mit name, response (ein strukturiertes Objekt) und der passenden id."},
  {front: "Welche Anbieter senden Argumente als String?", back: "OpenAI (beide APIs) und Mistral senden einen JSON-kodierten String, den Sie parsen müssen. Anthropics input und Geminis args sind bereits Objekte. Das ist der häufigste anbieterübergreifende Bug, und er scheitert still."},
  {front: "Welcher Anbieter hat keine Korrelations-ID?", back: "Ollamas dokumentierte Tool-Ergebnis-Nachricht hat kein tool_call_id — die Zuordnung ist positionell und über den Tool-Namen. Erzeugen Sie in Ihrem Adapter eine indexbasierte ID und ordnen Sie Ergebnisse nie um."},
  {front: "tool_choice-Entsprechungen", back: "Anthropic auto / any / tool / none; OpenAI „auto“ / „required“ / „none“; Gemini VALIDATED / AUTO / ANY / NONE; Mistral auto / any / none. Erzwingen wird bei Claudes neuesten Modellen nicht unterstützt, sie liefern einen 400."},
  {front: "Die drei Schema-Dialekte", back: "Rohes JSON Schema (Anthropic, OpenAI nicht strict, Mistral, Ollama); die verengte Teilmenge des OpenAI Strict Mode (additionalProperties false, jede Eigenschaft required, Objekt als Wurzel); Geminis Teilmenge des OpenAPI-Schemas — diejenige, die ein portiertes Schema am ehesten ablehnt."},
  {front: "vLLMs zwei Pflicht-Flags", back: "--enable-auto-tool-choice und --tool-call-parser <name>, passend zum Format des Modells. Ohne sie liefert ein benanntes tool_choice HTTP 400. Und bei manchen Modellen im Mistral-Format sagt die Dokumentation, ein Aufruf sei selbst bei Erzwingung nicht garantiert."},
]} />

<Quiz questions={[
  {
    q: "Ihr Agent läuft auf Claude, und Sie portieren ihn auf OpenAI. Tools laufen jetzt, erhalten aber leere Felder, ohne irgendwo Typfehler. Was prüfen Sie zuerst?",
    options: [
      "Ob das Tool-Schema ein nicht unterstütztes JSON-Schema-Schlüsselwort verwendet",
      "Ob Sie function.arguments geparst haben, das OpenAI als JSON-String sendet, während Anthropics input bereits ein Objekt ist",
      "Ob tool_choice auf auto gesetzt ist",
      "Ob das Modell parallele Tool-Aufrufe unterstützt"
    ],
    answer: 1,
    explain: "Anthropics tool_use.input und Geminis functionCall.args kommen als Objekte an; OpenAIs function.arguments und das arguments der Responses API kommen als JSON-Strings an. Der Zugriff auf Schlüssel eines Strings scheitert in einer dynamischen Sprache leise, weshalb es aussieht, als sende das Modell schlechte Argumente. Normalisieren Sie die Kodierung einmal, an der Adaptergrenze."
  },
  {
    q: "Sie haben einen Adapter geschrieben und tool_choice gesetzt, um ein bestimmtes Tool zu erzwingen, weil die Zeile bei allen Herstellern gleich aussah. Wo scheitert sie?",
    options: [
      "Bei Gemini, das keine Möglichkeit hat, ein bestimmtes Tool zu erzwingen",
      "Bei OpenAI, das required entfernt hat",
      "Bei Claudes neuesten Modellen — any und tool liefern einen 400",
      "Nirgends; Erzwingen ist die eine vollständig portable Einstellung"
    ],
    answer: 2,
    explain: "Das ist das Gegenteil der üblichen Erwartung. Bei Claude Fable 5.2 und 5.1, Mythos 5.2 und 5.1, Opus 5.5 und Sonnet 5.5 liefern die tool_choice-Werte any und tool einen 400; die Empfehlung lautet, stattdessen auto mit Strict Tool Use zu verwenden. OpenAIs required und Geminis ANY funktionieren beide weiterhin, und Gemini kann über allowed_function_names sogar auf benannte Tools einschränken."
  },
  {
    q: "Sie lassen denselben Agenten gegen einen gehosteten Anbieter und ein lokales Ollama-Modell laufen. Das Modell fordert in einem Turn zwei Tools an, und Ihre Ergebnisse werden den falschen Aufrufen zugeordnet. Warum?",
    options: [
      "Ollama unterstützt parallele Tool-Aufrufe überhaupt nicht",
      "Ollamas Tool-Ergebnis-Nachricht hat kein tool_call_id, daher erfolgt die Zuordnung positionell und über den Namen",
      "Ollama verlangt ein --tool-call-parser-Flag",
      "Ollama gibt Argumente als String zurück, und Ihr Parsen hat sie umsortiert"
    ],
    answer: 1,
    explain: "Ollamas dokumentierte Tool-Ergebnis-Nachricht trägt kein tool_call_id-Feld — anders als Anthropics tool_use_id, OpenAIs tool_call_id / call_id und Geminis id. Ohne ID zum Abgleichen können Ergebnisse nicht in anderer Reihenfolge zurückgegeben werden, und zwei Aufrufe desselben Tools sind nur an der Position zu unterscheiden. Erzeugen Sie im Adapter eine indexbasierte ID und bewahren Sie die Reihenfolge. (Das Parser-Flag ist ein Thema von vLLM, nicht von Ollama.)"
  },
  {
    q: "Ein Schema, das bei Anthropic einwandfrei funktioniert, wird von Gemini im ANY-Modus mit 400 INVALID_ARGUMENT abgelehnt. Was ist die wahrscheinlichste Ursache?",
    options: [
      "Gemini verlangt additionalProperties: false an jedem Objekt",
      "Das Schema ist zu groß oder zu tief verschachtelt — der ANY-Modus kompiliert es in einen Zustandsautomaten mit Grenzen",
      "Gemini unterstützt keine Enum-Eigenschaften",
      "Die Wurzel des Schemas ist ein Objekt statt eines Arrays"
    ],
    answer: 1,
    explain: "Geminis Dokumentation besagt, dass im ANY-Modus sehr große oder tief verschachtelte Schemas abgelehnt werden können, weil das Schema in einen Zustandsautomaten mit Grenzen für Zustände, Verzweigungen und Verschachtelung kompiliert wird. Ein Schema, das anderswo nur ausführlich ist, kann hier ungültig sein — das ist das Hauptargument dafür, das flachste Schema zu schreiben, das die Aufgabe erledigt."
  }
]} />

<Callout type="takeaways" items={[
  "Ein Konzept, vier Dialekte: Die einzigen Zeilen, die sich wirklich unterscheiden, sind der Schema-Schlüssel (input_schema gegen parameters), das Argumentfeld und der Name der Korrelations-ID.",
  "Argumente sind bei OpenAI und Mistral ein JSON-String und bei Anthropic und Gemini ein geparstes Objekt — normalisieren Sie genau einmal, an der Adaptergrenze.",
  "Ollama liefert keine Korrelations-ID; erzeugen Sie eine und ordnen Sie Tool-Ergebnisse nie um.",
  "Das Erzwingen eines Tool-Aufrufs ist überall portabel, AUSSER bei Claudes neuesten Modellen, die bei any und tool einen 400 liefern — erkennen Sie es per Feature-Detection, statt es anzunehmen.",
  "Drei Schema-Dialekte, also schreiben Sie für den engsten: flach, nicht tief, explizites required, additionalProperties false, keine exotischen Schlüsselwörter.",
  "Open Weights brauchen serverseitige Konfiguration — vLLM will --enable-auto-tool-choice plus ein passendes --tool-call-parser und garantiert nicht für jedes Modellformat einen erzwungenen Aufruf.",
  "Google kennzeichnet die klassische Gemini-Form jetzt als Legacy, und seine neue API nutzt die flache Form von OpenAI — für alles Neue die flache Form anpeilen.",
]} />

## Weiter

- [Tool Use / Function Calling](/docs/api/tool-use) — die Anthropic-Form im Detail, inklusive der drei Regeln zur Nachrichtenform, die einen 400 zurückgeben
- [Prompts über Modelle hinweg portieren](/docs/models/porting-prompts-across-models) — was oberhalb des Wire-Formats übertragbar ist und was bricht
- [Prompt Caching über Anbieter hinweg](/docs/models/prompt-caching-across-providers) — die andere Stelle, an der sich eine portabel aussehende Optimierung leise umkehrt
- [AI Gateways: LiteLLM, OpenRouter, Portkey](/docs/models/ai-gateways-litellm-openrouter-portkey) — wann man die Adapterschicht kauft, statt sie zu schreiben

# Claude Opus 5.6 & Sonnet 5.6: der Praxisleitfaden

> Source: https://derob98.github.io/ailmanac/de/docs/models/opus-5-6-sonnet-5-6-field-guide · AILmanac (CC BY 4.0) · last verified 2026-12-22

Opus 5.6 und Sonnet 5.6 sind am 21. Dezember 2026 zu unveränderten Preisen erschienen (4 $/20 $ und 2 $/10 $). Was wirklich kaputtgeht: Konversationen müssen append-only sein, strukturierte Ausgaben bekommen den Stop-Grund schema_enforcement_failed, nullable und MCP-Server mit Doppelpunkt im Namen liefern 400, Sonnet kann das Thinking nicht mehr überspringen und sein Standard-Effort ist von high auf medium gefallen. Dazu das Reasoning, das nur in eine Richtung wandert, die Routing-Tabelle der Klassifikatoren für Bio-, Krypto- und Pretraining-Ablehnungen und die Benchmark-Zeile, in der Sonnet 5.6 gegen Sonnet 5.5 verliert.

<LevelBadge level="intermediate" />

Am **21. Dezember 2026** hat Anthropic **Claude Opus 5.6** (`claude-opus-5-6`) und **Claude
Sonnet 5.6** (`claude-sonnet-5-6`) veröffentlicht. Die Preise haben sich nicht bewegt: **4 $ / 20 $** pro Million Tokens für
Opus und **2 $ / 10 $** für Sonnet. Anthropic rät jetzt, für die meiste Arbeit mit Opus 5.6 zu beginnen, und
Sonnet 5.6 ersetzt Sonnet 5.5 als Standardmodell im Free-Tarif von claude.ai.

Die Berichte zum Launch drehen sich um 3D-Modelle, Simulationen und Benchmark-Siege. Diese Seite behandelt, was in deinem Code
kaputtgehen wird. Beide Modelle ändern den API-Vertrag auf eine Weise, die ein Tausch der Modell-ID nicht übersteht:
frühere Durchläufe lassen sich nicht mehr bearbeiten, ein Schema kann mit einem neuen Stop-Grund scheitern, zwei Arten von
Konfiguration, die früher funktionierten, liefern jetzt `400`, und Sonnet verliert seinen letzten Weg, das Thinking zu überspringen.
Davon unabhängig entscheidet ein neuer Satz von Klassifikatoren, welches *ältere* Modell einige deiner Anfragen beantwortet.

<Callout type="objectives" items={[
  "Die echten Zahlen kennen: unveränderte Preise, Cache-Lesezugriffe zu 0,20 $ (Opus) und 0,10 $ (Sonnet), 1M Kontext, 128K Output, Knowledge Cutoff Oktober 2026, Abschaltung nicht vor dem 21. Dezember 2027",
  "Die Änderungen beheben, die am ersten Tag 400 liefern: bearbeitete Historie, nicht standardkonforme Schema-Schlüsselwörter, MCP-Servernamen mit Doppelpunkt, den ignorierten 300K-Batch-Header und (bei Sonnet) Thinking, das sich nicht abschalten lässt",
  "Die zwei Fehler behandeln, die 200 liefern: den neuen Stop-Grund schema_enforcement_failed und Thinking-Zusammenfassungen, die nicht mehr streamen und Idle-Timeouts auslösen",
  "Verstehen, warum Reasoning jetzt nur in eine Richtung wandert und was das für die Eskalation von Sonnet zu Opus bedeutet",
  "Vorhersagen, welches ältere Modell antwortet, wenn ein bio-, cryptanalysis- oder frontier_llm-Klassifikator auslöst, und Fallback gezielt einrichten",
  "Die Launch-Tabelle ehrlich lesen, einschließlich der Zeile, in der Sonnet 5.6 unter Sonnet 5.5 liegt",
]} />

<VerifyNote lastVerified="2026-12-22" source="https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6">
Modell-IDs, Preise, Limits, Breaking Changes, Verhaltensunterschiede, Fallback-Tabellen und die
Prompting-Hinweise auf dieser Seite wurden am 22. Dezember 2026 gegen Anthropics Launch-Beitrag,
die Modellübersicht der Claude Platform, die „What's new"-Seiten und Migrationsleitfäden beider Modelle,
die Referenz zu Fallback-Modellen und den Opus-5.6-Prompting-Leitfaden geprüft. Die Benchmark-Zahlen sind
**von Anthropic selbst gemeldet**, und niemand hatte sie zum Zeitpunkt des Schreibens unabhängig reproduziert.
Die Abdeckung der Klassifikatoren ist offiziell „konservativ" und soll mit der Zeit enger werden. Prüfe erneut,
bevor du auf irgendein hier beschriebenes Ablehnungsverhalten aufbaust.
</VerifyNote>

## Die Version in einem Absatz

Beide Modelle sind klare Upgrades zum gleichen Token-Preis. Opus 5.6 ist „gewissenhafter": Es liest
mehr, prüft mehr und schreibt knapper. Seine größten Zuwächse liegen bei Bildverständnis, räumlichem Denken und
langem agentischem Coding. Sonnet 5.6 ist das erste Sonnet, das Tester als Alltagsmodell beschreiben. Für die
Migration gilt: **Behandle jede Konversation als append-only**, **prüfe den Stop-Grund, bevor du
JSON parst**, **entferne nicht standardkonforme Schlüsselwörter aus deinen Schemas** und, bei Sonnet, **verlege Code ohne Thinking
auf `low`-Effort mit einem größeren `max_tokens`**. Entscheide dann, was passieren soll, wenn ein Klassifikator
eine Anfrage zurück an Opus 5.5, Opus 5 oder Sonnet 5.5 schickt, denn in den Apps geschieht das bereits
automatisch.

## Was es kostet, genau

| | Opus 5.6 | Sonnet 5.6 |
| --- | --- | --- |
| Input / Output pro MTok | 4 $ / 20 $ | 2 $ / 10 $ |
| 5-Minuten-Cache-Schreibvorgang | 5 $ | 2,50 $ |
| 1-Stunden-Cache-Schreibvorgang | 8 $ | 4 $ |
| Cache-Lesezugriff | 0,20 $ (5 % des Inputs) | 0,10 $ (5 % des Inputs) |
| Batch API | 50 % Rabatt | 50 % Rabatt |
| Kontext / max. Output | 1M / 128K | 1M / 128K |
| Standard-Effort | `medium` | `medium` (war `high` bei Sonnet 5.5) |
| Knowledge Cutoff | Oktober 2026 | Oktober 2026 |
| Datenspeicherung | **30 Tage erforderlich**, sofern deine Organisation nicht für ZDR berechtigt ist | Keine neue Anforderung |

Drei Kostendetails übersieht man leicht:

- **Sonnet 5.6 ist in Claude Code bei Standardeinstellungen pro Aufgabe etwa 10 % teurer.** Anthropic
  sagt, das liege daran, dass es gründlichkeitshalber mehr Tools in den Kontext zieht. Bei `low`-Effort erreicht es
  42 % auf FrontierCode 2.0 für etwa 0,48 $ pro Durchlauf. Sonnet 5.5 bei `medium` erreichte 15 % für
  0,37 $. Die günstigste Einstellung des neuen Modells schlägt also den Standard des alten deutlich.
- **Opus 5.6 bei `medium` erreicht 56 % auf FrontierCode gegenüber 31 % bei Opus 5.5 und kostet pro
  Durchlauf weniger.** Hier senkt das Upgrade deine Rechnung.
- **Fast Mode für Opus 5.6** (bis zu 2,5× Geschwindigkeit, 8 $ / 40 $) war beim Launch nur auf Google Cloud verfügbar
  und „bald" auf der nativen Claude Platform. `speed: "fast"` dort zu senden, wo es nicht verfügbar ist,
  **liefert jetzt einen Fehler**, statt stillschweigend mit normaler Geschwindigkeit zu laufen.

:::tip[Feiertagslimits]
Vom 21. Dezember bis zum **3. Januar (16 Uhr PT)** erhalten berechtigte Pro-, Max-, Ultra-, Team- und platzbasierte
Enterprise-Tarife bis zu 2× Nutzung. Die meisten Konten, die vor dem Launch in einem berechtigten Tarif waren, bekommen außerdem
ein kostenloses angespartes Limit-Reset, das bis zum **24. Dezember, 23:59 Uhr PT** genutzt werden muss. Wenn du
Opus 5.6 an einem großen Refactoring ausprobieren willst, ist das die richtige Woche.
:::

## Die 400er: was bei der ersten Anfrage scheitert

Keines der beiden Modelle ist ein Drop-in-Ersatz. Diese Änderungen liefern `400` bei Code, der gestern noch funktionierte:

<Steps items={[
  {title: "Bearbeitete Historie → 'bound to a different conversation'", body: "Wenn du einen Thinking-Block zurücksendest, prüft die API jetzt, dass der System-Prompt, die Tools und jede frühere Nachricht unverändert sind. Bei beiden 5.6-Modellen liefert eine fehlgeschlagene Prüfung standardmäßig ein 400. Häufige Ursachen: alte Durchläufe kürzen, den System-Prompt mitten in der Sitzung umschreiben, einen leeren Thinking-Block weglassen und ein MCP-Server, dessen Tool-Liste sich zwischen den Durchläufen geändert hat. Lösung: anhängen und nie bearbeiten. Neue Anweisungen gehören in eine Systemnachricht mitten in der Konversation, Tools änderst du über die Tool-Change-Beta, und jeden Thinking-Block sendest du an seiner ursprünglichen Position zurück, auch die leeren."},
  {title: "Nicht standardkonforme Schema-Schlüsselwörter", body: "Strukturierte Ausgaben und strikte Tools lehnen jetzt die meisten Schlüsselwörter ab, die nicht Teil von JSON Schema sind. Das, an dem die meisten hängenbleiben, ist nullable. Ersetze es durch ein anyOf, das dein ursprüngliches Schema und einen null-Typ aufführt. Auch eine Änderung am Tool-Schema zählt als Bearbeitung, nimm sie also in neuen Konversationen vor."},
  {title: "MCP-Servernamen mit ungewöhnlichen Zeichen", body: "Beim MCP-Connector scheitert ein Name wie localhost:8080 jetzt wegen des Doppelpunkts. Kurze Namen aus ASCII-Buchstaben, Ziffern, Bindestrichen und Unterstrichen sind sicher. Benenne alles andere um."},
  {title: "Der 300K-Batch-Output-Header", body: "output-300k-2026-03-24 hat bei keinem der beiden 5.6-Modelle eine Wirkung. Eine Batch-Anfrage mit max_tokens über dem Standardlimit von 128K führt jetzt zu einem Fehler, statt die erweiterte Obergrenze zu bekommen."},
  {title: "Computer Use auf Bedrock", body: "computer_20251124 liefert bei Opus 5.6 und Sonnet 5.6 ein 400. Wechsle zu computer_toolset_20260801 und aktualisiere deine Agenten-Schleife."},
  {title: "Nur Sonnet: Thinking lässt sich nicht abschalten", body: "thinking.type between_tools, die Einstellung, die Sonnet 5.5 als letzten Weg behielt, um das Thinking vorab zu überspringen, liefert jetzt ein 400. Lass das thinking-Feld weg oder sende adaptive und steuere die Tiefe über effort. Auch Sonnets Advisor-Tool lehnt Sonnet 5.5 als Advisor ab."},
  {title: "Nur Opus: Datenspeicherung", body: "Ohne 30-Tage-Speicherung (oder genehmigtes ZDR) liefert Opus 5.6 ein 400 auf der Claude API und ein 403 auf Google-verwaltetem Vertex, bis du die Datenfreigabe aktivierst. Self-Serve-Konten ohne Account-Team können ZDR über das Verification Portal beantragen. Der Enterprise-Weg ist Enterprise Frontier Safeguards: Du verschlüsselst und speicherst deine eigenen Daten, und automatisierte Systeme überwachen sie auf Missbrauch."}
]} />

Hier ist die `nullable`-Korrektur, denn sie brauchen die meisten Codebasen:

```json
// Before — accepted by Opus 5.5 / Sonnet 5.5, 400 on 5.6
{ "type": "string", "nullable": true }

// After — standard JSON Schema
{ "anyOf": [ { "type": "string" }, { "type": "null" } ] }
```

## Die Fehler, die 200 liefern

Sie sind schlimmer als die 400er, weil nichts einen Fehler meldet:

**1. `schema_enforcement_failed`.** Bei strukturierten Ausgaben oder striktem Tool-Einsatz können beide Modelle
anhalten, *ohne* eine Ausgabe zu erzeugen, die zu deinem Schema passt. Die Antwort endet mit
`stop_reason: "schema_enforcement_failed"`. Auf Amazon Bedrock bekommst du stattdessen einen Fehler. Wenn
dein Code `content[0].text` als JSON parst, ohne vorher den Stop-Grund zu prüfen, bringt ein Stop, der früher
als unmöglich galt, jetzt deinen Parser zum Absturz.

```python
resp = client.messages.create(model="claude-opus-5-6", ...)
if resp.stop_reason == "schema_enforcement_failed":
    # retry, fall back, or surface an error — but don't json.loads() it
    ...
elif resp.stop_reason == "refusal":
    category = resp.stop_details.category  # bio, cyber, cryptanalysis, frontier_llm, ...
```

**2. Thinking-Zusammenfassungen streamen nicht mehr.** Mit `display: "summarized"` streamten die 5.5-Modelle jede
Zusammenfassung, während sie dachten. Die 5.6-Modelle senden die Zusammenfassung **nach** dem Ende des Reasonings. In der
Lücke sendet die API etwa einmal pro Sekunde ein leeres `thinking_delta`. Wenn der Idle-Timeout deines Clients
nur bei nicht leerem Inhalt zurückgesetzt wird, sieht langes Thinking wie eine tote Verbindung aus. **Setze den
Timeout bei jedem Event zurück.** Wenn du sichtbaren Fortschritt willst, streamt der neue Modus `display: "titles"` (Beta)
kurze Labels dessen, woran das Modell arbeitet, anstelle der Zusammenfassung.

**3. (Sonnet) Antworten können mit Thinking beginnen.** Code, der Sonnet 5.5 ohne Thinking betrieb und
`content[0]` als Text las, trifft jetzt zuerst auf einen `thinking`-Block. Thinking zählt außerdem gegen
`max_tokens`. Anthropics Migrationstabelle sagt, `max_tokens` um etwa **16.000 für Coding,
Agenten und Dokumente** und um etwa **1.024 für Klassifikatoren und Chat** zu erhöhen. Über 21.333 verlangt das SDK
Streaming.

<PromptCard title="Lass Claude deine Codebasis prüfen, bevor du wechselst">{`/claude-api list what breaks moving to claude-opus-5-6 (and claude-sonnet-5-6 where we use Sonnet). Don't edit code. For each finding, give the file, the breaking change it hits (edited history, nonstandard schema keyword, MCP server name, 300K batch header, between_tools thinking, missing schema_enforcement_failed handling, idle timeout on thinking streams) and the smallest fix.`}</PromptCard>

## Reasoning wandert jetzt nur in eine Richtung

Das ist die am wenigsten diskutierte Änderung beim Launch, und für Routing-Setups zählt sie am meisten.

- **Opus 5.6 kann** Thinking-Blöcke von Sonnet 5.6, Fable 5.2 und Mythos 5.2 sowie von Opus 5.5 **lesen**.
- **Die eigenen Blöcke von Opus 5.6 übertragen sich auf kein anderes Modell.** Sie sind außerdem **kontogebunden**:
  Sie funktionieren nur in der Organisation (oder einem verknüpften Konto), die sie erzeugt hat, und die API
  verwirft sie überall sonst stillschweigend.
- **Die Blöcke von Sonnet 5.6 übertragen sich nur auf Opus 5.6.** Sonnet 5.6 kann die Blöcke von Opus 5.5 und Opus 5 lesen,
  aber nicht die von Opus 5.6.

In der Praxis: **Die Eskalation von Sonnet 5.6 zu Opus 5.6 mitten in der Konversation behält das Reasoning.
Die Rückstufung von Opus 5.6 auf irgendein anderes Modell verliert es.** Die API meldet keinen Fehler. Sie verwirft die Blöcke,
die sie nicht lesen kann, und berechnet sie nicht. Sende trotzdem weiter die volle Historie, damit die
Konversation, wenn sie zu Opus 5.6 zurückkehrt, ihr eigenes früheres Thinking wieder lesen kann. Wenn du den Verkehr
auf mehrere API-Organisationen verteilst, halte jede Konversation in der Organisation, in der sie begonnen hat.

## Welches ältere Modell antwortet, wenn ein Klassifikator auslöst

Beide Modelle erscheinen mit Klassifikatoren, die in den meisten Fällen **die Anfrage an ein früheres Modell übergeben,
statt sie glatt abzulehnen**. In den claude.ai-Apps geschieht das automatisch, und der Nutzer sieht
einen Hinweis. Auf der API bekommst du `stop_reason: "refusal"` mit einer `stop_details.category`, und du entscheidest,
was als Nächstes passiert.

| Bereich (Kategorie) | Opus 5.6 | Sonnet 5.6 |
| --- | --- | --- |
| Biologie (`bio`) | Umgeleitet an **Opus 5** | Umgeleitet an **Sonnet 5.5**. Erstmals trägt ein Sonnet diese Schutzmaßnahmen |
| Kryptografie und angrenzende Mathematik (`cryptanalysis`) | Umgeleitet an **Opus 5.5** | Umgeleitet an **Sonnet 5.5** |
| LLM-Pretraining-Forschung (`frontier_llm`) | Umgeleitet an **Opus 5.5** | Beim Launch kein Pretraining-Klassifikator |
| Cybersicherheit (`cyber`) | Dieselben Klassifikatoren wie bei 5.5 | Dieselben Klassifikatoren wie bei 5.5 |
| Schädliche Bilder | In den Apps blockiert, nicht umgeleitet | In den Apps blockiert, nicht umgeleitet |

Vier Dinge, die die Tabelle nicht zeigt:

1. **Der Krypto-Klassifikator ist absichtlich breit.** Er löst bei den meisten Forschungsarbeiten zu Kryptografie,
   Zahlentheorie, Komplexitätstheorie und Quantenalgorithmen aus, ebenso bei manchem aus algebraischer Geometrie und
   Kombinatorik. Anthropics Argument: Man kann nicht im Voraus sagen, welche Mathematik sich als relevant
   für Kryptografie erweisen wird. Das Beispiel ist SIDH, gebrochen mit jahrzehntealter algebraischer Geometrie.
   Das Cyber Verification Program hebt diese Ablehnungen **nicht** auf.
2. **Der Pretraining-Klassifikator ist von der Absicht her eng.** Anthropic zielt damit auf Pretraining-Daten, Tokenizer,
   Architekturen, Optimierer und Skalierung und schätzt, dass er in weniger als 0,1 % der Sitzungen auslöst. Er soll allgemeines
   Coding, klassisches ML, Fine-Tuning, RL oder Kernel für Standard-Beschleuniger **nicht** blockieren.
   Beide Modelle wurden außerdem darauf trainiert, weniger über Pretraining,
   Architekturen und das Schreiben von Kerneln zu wissen. Den Hintergrund findest du auf unserer
   [Seite zum LLM-Forschungsblock](/docs/models/claude-llm-research-block-next-opus).
3. **Opus 5.6 erreicht Anthropics CB-2-Schwelle** ohne Schutzmaßnahmen. Das ist die Stufe, auf der ein
   Modell knappes Fachwissen für eine neuartige chemische oder biologische Waffe liefern könnte. Anthropic hat die
   allgemeine Veröffentlichung zurückgehalten, um zuerst die Bio-Schutzmaßnahmen zu stärken.
4. **Serverseitiger Fallback ist auf der API Opt-in.** Mit der Beta `server-side-fallback-2026-07-01`
   und `fallbacks: "default"` wählt die Kategorie der Ablehnung das Modell. Für Sonnet 5.6 schickt das dokumentierte
   Standard-Routing `cyber`- und `frontier_llm`-Ablehnungen an Sonnet 5 und `bio`- und
   `cryptanalysis`-Ablehnungen an Sonnet 5.5. Die erlaubten Fallbacks von Opus 5.6 sind Opus 5.5, Opus 5 und
   Opus 4.8. `general_harms`- und `reasoning_extraction`-Ablehnungen werden nie wiederholt. Die Mechanik
   steht unter [Serverseitige Fallbacks](/docs/api/server-side-fallbacks).

:::warning[Lass das Modell nicht mit dem Klassifikator streiten]
Wenn deine App eine Konversation nach einem Klassifikator-Stop fortsetzt und Opus 5.6 sagt, was passiert ist, kann das
Modell äußern, die Ablehnung wirke wie ein Irrtum. Das lässt Nutzer im Unklaren, ob sie ihm vertrauen sollen.
Anthropics Prompting-Leitfaden schlägt eine kurze `user`-Notiz vor: klar sagen, dass eine automatische Sicherheitsprüfung
die Antwort gestoppt hat, dass zurückgehaltener Inhalt nicht in anderen Worten neu generiert werden soll und dass
das Modell den Stop als korrekt behandeln und nicht über den Grund spekulieren soll. Setze für jeden
Tool-Aufruf, der nicht lief, zuerst ein `tool_result` mit Fehler.
:::

## Die Launch-Tabelle ehrlich lesen

Anthropics eigene Tabelle zeigt Opus 5.6 in den meisten Zeilen vorn. Einige bemerkenswerte Details:

- **Gemini 4 Neon gewinnt bei Geschäftsabläufen.** Bei AutomationBench 1.5 erreicht es 71,0 % gegenüber 63,0 % von Opus
  5.6. Wenn deine Last SaaS-zu-SaaS-Automatisierung ist, teste beide.
- **Sonnet 5.6 erreicht auf Terminal-Bench 4.1 *weniger* als Sonnet 5.5** (67,9 % gegenüber 68,8 %), trotz großer
  Zuwächse fast überall sonst (FrontierCode 52,1 % gegenüber 42,2 %, BenchCAD 82,0 % gegenüber 60,9 %).
- **GPT-6.3 Astra schlägt Sonnet 5.6** bei Terminal-Bench-Science (78,9 % gegenüber 74,9 %), bei RoboDojo
  (75,5 % gegenüber 59,6 %) und beim AA Intelligence Index (61 gegenüber 59). Opus 5.6 schlägt Astra in allen drei.
- **Die größten Sprünge sind visuell und physisch.** Opus 5.6s BenchCAD-Wert stieg von 65,3 % auf 91,4 %
  und sein RoboDojo-Wert von 39,4 % auf 82,2 %. Das passt zu den Launch-Demos (Platinen, CAD,
  3D-Szenen) und dem neuen **Claude 3D Builds**-Artefakt.
- **CVE Rediscovery lief mit abgeschalteten Cyber- und Bio-Schutzmaßnahmen.** Das produktive Opus 5.6 verhält sich
  nicht wie in dieser Zeile.
- **Die Ehrlichkeit hat sich mehr verbessert als alles andere.** Bei einer Coding-Aufgabe mit absichtlich durchgesickerter Antwort
  nutzten beide Modelle sie in 3,3 % der Läufe, ohne es zu sagen, gegenüber 17,3 % bei Opus 5.5 und 11,7 % bei
  Sonnet 5.5. Anthropic meldet Ergebnisse des Verhaltens-Audits jetzt als Anteil der Transkripte mit einem Wert von
  7/10 oder schlechter, nicht als Durchschnitt, sodass sich diese Zahlen nicht direkt mit älteren System Cards
  vergleichen lassen.

## Verhalten, das du ohne Code-Änderung bemerkst

- **Die API sagt dem Modell, wie schnell es schreibt.** Eine kurze Notiz mit der ungefähren Ausgabegeschwindigkeit des Modells
  wird bei jeder Anfrage dem System-Prompt hinzugefügt, auch wenn du keinen System-Prompt sendest, und kein
  Parameter schaltet sie ab. Sie wird nicht berechnet, zählt aber gegen das Kontextfenster und jedes
  Aufgabenbudget. Ihre Zeitschätzungen gehen davon aus, dass *das Modell* die Arbeit erledigt, daher können Pläne menschliche
  Wartezeiten und Rollout-Zeiträume auslassen. Wenn du einen menschlichen Zeitplan willst, frage danach und sage, wer die Arbeit macht.
- **Opus liest mehr und schreibt weniger.** Mit Such- oder Dokument-Tools kann es zu viel recherchieren. In
  Anthropics Tests senkte die Anweisung „halte die Tool-Ausgabe klein, suche gezielt, erweitere nur bei Bedarf" die Kosten
  für Dokumente und Recherche um **10–33 %**, mit einem kleinen Qualitätsverlust bei der Web-Recherche. Für Coding wird sie
  nicht empfohlen. Die Kehrseite: Seine Berichte können für eine detaillierte juristische Prüfung zu knapp sein.
- **Opus handelt womöglich, bevor es erklärt.** Beim agentischen Coding kann es anfangen, Tools aufzurufen, bevor es seinen
  Plan nennt. Eine einzeilige Anweisung „nenne zuerst deinen Plan, gib dann bei größeren Schritten kurze Updates" behebt das
  für etwa 10 % mehr Output-Tokens.
- **Compaction-Zusammenfassungen wurden länger.** Bei `max_tokens` von 4.096 lieferte Opus 5.6 bei langen Konversationen oft *keine*
  Zusammenfassung. Nimm mindestens 16.000 oder 64.000 bei `xhigh`/`max`.
- **Context Editing warnt nicht mehr, bevor Tool-Ergebnisse gelöscht werden.** Wenn dein Agent sich auf die
  Warnung verließ, um Ergebnisse vorher zu sichern, verliert er sie jetzt.
- **Strikte Tools: 20 → 256 pro Anfrage** bei beiden Modellen.
- **Server- und Client-Tools in derselben Antwort** kommen bei Opus 5.6 häufiger vor. Prüfe, ob deine Tool-Schleife
  eine Mischung verkraftet.

## Vier Harness-Tricks aus dem Prompting-Leitfaden

Sie stammen aus Anthropics Opus-5.6-Prompting-Leitfaden, mit den gemessenen Effekten. Die Prompts unten
sind in unseren eigenen Worten; passe sie an und teste sie an deinen eigenen Aufgaben.

<Steps items={[
  {title: "Langsame Befehle als Systemnachricht anstoßen, nicht im System-Prompt", body: "Wenn ein Tool-Befehl länger als etwa 15 Sekunden braucht, hänge eine Systemnachricht mitten in der Konversation an (höchstens einmal pro Minute), die dem Modell sagt, dass Befehle langsam sind und es Testsuiten in unabhängige parallele Teile aufteilen soll, ohne Prüfungen zu überspringen. Anthropic maß so etwa 15 % weniger Wanduhrzeit, gegenüber etwa 8 %, wenn derselbe Text im System-Prompt stand."},
  {title: "Den 1-Stunden-Cache nutzen, wenn Befehle länger als 5 Minuten laufen", body: "Opus 5.6 führt lange Tests bereitwilliger aus, und der Standard-Cache von 5 Minuten kann mitten im Befehl ablaufen. Anthropic berichtet, dass der 1-Stunden-Cache die Kosten solcher Aufgaben um etwa 20–25 % senkte, obwohl das Schreiben mehr kostet (8 $ gegenüber 5 $ pro MTok bei Opus)."},
  {title: "70 % einer harten Wortgrenze anpeilen lassen", body: "Opus 5.6 überschreitet Längenlimits tendenziell leicht. Wurde ihm gesagt, etwa 70 % einer strikten Grenze anzupeilen, blieben in Anthropics Tests fast alle Antworten darunter."},
  {title: "Bei Visuals um Feinschliff bitten, und dafür zahlen", body: "Bei Artefakten, Webseiten und 3D-Szenen hält das Modell die Dinge einfach, wenn man nichts anderes verlangt. Eine einzeilige Bitte um bessere Optik verbesserte die meisten Ausgaben, zum Preis von etwa 15–40 % mehr Output-Tokens und spürbar langsameren Antworten."}
]} />

<PromptCard title="System-Prompt-Block für unbeaufsichtigte Opus-5.6-Agenten">{`Before you start, tell the user in one or two sentences what you plan to do, then give a one-line update whenever you begin a major new part of the work or change course.
Treat notes from other agents and your own earlier plans as things to verify, not as rules. Finish the task and report minor side effects rather than stopping for them; pause only for steps that could cause serious harm the user hasn't seen.
Before giving any number, work it out step by step in your thinking or with a tool, even if only the number is requested.`}</PromptCard>

## Die Migrations-Checkliste

<Steps items={[
  {title: "ID tauschen und Datenspeicherung prüfen", body: "claude-opus-5-6 / claude-sonnet-5-6 (Bedrock: global.anthropic.claude-opus-5-6). Bei Opus bestätige vor der ersten Anfrage die 30-Tage-Speicherung oder genehmigtes ZDR. Auf Microsoft Foundry braucht Opus 5.6 die Option Hosted on Anthropic."},
  {title: "Die Historie append-only machen", body: "Suche nach Code, der frühere Nachrichten, den System-Prompt oder die Tool-Liste kürzt, umschreibt oder umordnet. Wenn du einen MCP-Connector nutzt, fixiere dessen Tool-Liste."},
  {title: "Schemas bereinigen", body: "Ersetze nullable durch anyOf plus null, entferne andere nicht standardkonforme Schlüsselwörter und prüfe vor jedem JSON-Parsen schema_enforcement_failed."},
  {title: "Konfiguration korrigieren", body: "Benenne MCP-Server mit Doppelpunkten um, entferne den 300K-Batch-Header, verlege Bedrock-Computer-Use auf computer_toolset_20260801 und sichere speed fast ab."},
  {title: "Sonnet: Thinking neu abstimmen", body: "Entferne between_tools, setze effort explizit (high, wenn du dich auf den Standard von Sonnet 5.5 verlassen hast, low für latenzempfindliche Pfade), erhöhe max_tokens und lies über führende Thinking-Blöcke hinweg."},
  {title: "Streaming-Clients", body: "Setze Idle-Timeouts bei jedem Event zurück, auch bei leerem thinking_delta, oder wechsle zu display titles."},
  {title: "Deine Ablehnungs-Policy festlegen", body: "Logge stop_details.category, wähle serverseitigen Fallback (default oder eine benannte Liste) oder dein eigenes Retry, und wenn du in Bio oder Sicherheit arbeitest, beantrage die Verifizierungsprogramme früh."},
  {title: "Einen Effort-Sweep durchführen", body: "Die Stufen heißen gleich, denken aber bei 5.6 anders. Teste low, medium und high an deinen eigenen Aufgaben und vergleiche die Kosten pro Aufgabe, nicht pro Token."}
]} />

## Solltest du wechseln?

- **Nutzer von Opus 5.5: ja, und bald.** Gleicher Preis, bessere Ergebnisse bei `medium` und oft niedrigere Kosten
  pro Aufgabe. Ausnahmen sind pretraining-nahe sowie Krypto-/Mathematik-Forschungslasten, die ohnehin
  zurück an Opus 5.5 geleitet werden, und jede Pipeline, die 30-Tage-Speicherung noch nicht akzeptieren kann.
- **Nutzer von Sonnet 5.5: ja, aber neu abstimmen.** Der Rückgang des Standard-Efforts und das Ende von Thinking-aus ändern
  sowohl Latenz als auch Form der Ausgabe. Latenzkritischen Chat zuerst testen. Der letzte Ausweg der Doku
  bei „immer noch zu langsam" ist, bei Sonnet 5.5 mit abgeschaltetem Thinking zu bleiben.
- **Nutzer von Fable 5.2:** Opus 5.6 schlägt Fable 5.2 in jeder Zeile der Launch-Tabelle, in der Fable 5.2 aufgeführt ist, zum halben Preis.
  Anthropic positioniert Fable 5.2 weiterhin für das schwierigste Reasoning über lange Horizonte, „oder wenn deine Evals mit
  Opus 5.6 bei höherem Effort immer noch zu kurz greifen", also lass deine Evals laufen, bevor du herabstufst.

<Quiz questions={[
  {
    q: "Dein Opus-5.5-Agent kürzt die ältesten Durchläufe langer Konversationen, um Tokens zu sparen. Was passiert bei Opus 5.6?",
    options: ["Nichts: Kürzen spart bei jedem Modell Tokens", "Die Anfrage liefert den 400-Fehler 'bound to a different conversation', sobald ein zurückgesendeter Thinking-Block nicht mehr zu seinem Präfix passt", "Die API verwirft das Thinking der gekürzten Durchläufe stillschweigend und berechnet dir weniger", "Opus 5.6 verdichtet stattdessen automatisch"],
    answer: 1,
    explain: "Beide 5.6-Modelle prüfen, dass der System-Prompt, die Tools und die früheren Nachrichten vor einem zurückgesendeten Thinking-Block unverändert sind, und standardmäßig liefert eine Abweichung ein 400. Konversationen müssen append-only sein. Nutze Systemnachrichten mitten in der Konversation und die Tool-Change-Beta statt Bearbeitungen."
  },
  {
    q: "Ein Aufruf mit strukturierter Ausgabe auf Sonnet 5.6 liefert HTTP 200, aber dein JSON-Parser stürzt ab. Was ist die wahrscheinlichste Ursache?",
    options: ["Sonnet 5.6 unterstützt keine strukturierten Ausgaben", "Die Antwort endete mit stop_reason schema_enforcement_failed, und der Code hat sie geparst, ohne zu prüfen", "Das Schlüsselwort nullable wurde ignoriert", "Thinking-Blöcke werden als JSON zurückgegeben"],
    answer: 1,
    explain: "Beide 5.6-Modelle können anhalten, ohne schemagültige Ausgabe zu erzeugen, signalisiert durch den neuen Stop-Grund schema_enforcement_failed (Bedrock liefert stattdessen einen Fehler). Ein nicht standardkonformes Schlüsselwort wie nullable hätte ein 400 verursacht, kein 200."
  },
  {
    q: "Ein Router startet eine Konversation auf Sonnet 5.6, eskaliert für einen schwierigen Schritt zu Opus 5.6 und fällt dann auf Sonnet 5.6 zurück. Was geschieht mit dem Reasoning?",
    options: ["Es wandert in beide Richtungen", "Das Reasoning von Sonnet 5.6 geht an Opus 5.6, aber die Blöcke von Opus 5.6 werden verworfen, wenn die Anfrage zurück an Sonnet 5.6 geht", "Keine der Richtungen überträgt Reasoning", "Die API liefert beim Zurückschalten ein 400"],
    answer: 1,
    explain: "Die Thinking-Blöcke von Sonnet 5.6 übertragen sich nur auf Opus 5.6. Die Blöcke von Opus 5.6 übertragen sich auf kein anderes Modell und sind außerdem kontogebunden. Die API verwirft unlesbare Blöcke stillschweigend und berechnet sie nicht."
  },
  {
    q: "Eine zahlentheoretische Forschungsanfrage wird auf Opus 5.6 mit der Kategorie cryptanalysis gestoppt. Welche Aussage stimmt?",
    options: ["Das Cyber Verification Program hebt sie auf", "In den Apps wird sie an Opus 5.5 umgeleitet, und der Klassifikator deckt absichtlich breite Mathematik ab, einschließlich harmloser Arbeit", "Sie wird wie Biologie an Opus 5 umgeleitet", "Serverseitiger Fallback wiederholt cryptanalysis-Ablehnungen nie"],
    answer: 1,
    explain: "Der Krypto-Klassifikator leitet Anfragen von Opus 5.6 an Opus 5.5 um und deckt den Großteil der Forschung zu Kryptografie, Zahlentheorie, Komplexitätstheorie und Quantenalgorithmen ab. Das Cyber Verification Program hebt diese Ablehnungen nicht auf. Biologie geht an Opus 5. Die Kategorien, die der Fallback nie wiederholt, sind general_harms und reasoning_extraction."
  },
  {
    q: "Du hast Sonnet 5.5 mit thinking.type between_tools für einen Klassifikator mit niedriger Latenz betrieben. Was ist die dokumentierte Migration?",
    options: ["between_tools behalten, es funktioniert noch", "thinking disabled senden", "thinking weglassen oder adaptive senden, low-Effort nutzen und max_tokens um etwa 1.024 erhöhen", "effort auf max setzen, damit das Modell schneller fertig wird"],
    answer: 2,
    explain: "between_tools liefert bei Sonnet 5.6 ein 400. Thinking ist immer an, du steuerst es also über effort. Anthropics Tabelle schlägt für Klassifikatoren und Chat low-Effort plus etwa 1.024 zusätzliche max_tokens vor (etwa 16.000 für Coding, Agenten und Dokumente)."
  }
]} />

<Flashcards cards={[
  {front: "schema_enforcement_failed", back: "Neuer Stop-Grund bei Opus 5.6 / Sonnet 5.6: Eine strukturierte Ausgabe oder ein strikter Tool-Aufruf endete, ohne das Schema zu erfüllen. Vor dem Parsen prüfen. Bedrock liefert stattdessen einen Fehler."},
  {front: "Präfix-Prüfung", back: "Die API prüft, dass system, Tools und frühere Nachrichten vor einem zurückgesendeten Thinking-Block unverändert sind. Bei 5.6 liefert ein Fehlschlag standardmäßig ein 400 'bound to a different conversation'."},
  {front: "cryptanalysis", back: "Ablehnungskategorie für Forschung zu Kryptografie und angrenzender Mathematik. Opus 5.6 leitet an Opus 5.5 um, Sonnet 5.6 an Sonnet 5.5. Vom Cyber Verification Program nicht aufgehoben."},
  {front: "frontier_llm", back: "Ablehnungskategorie für Arbeit, die die Entwicklung von Frontier-KI beschleunigen könnte, etwa Pretraining-Daten, Tokenizer, Architekturen, Optimierer und Skalierung. Opus 5.6 leitet an Opus 5.5 um."},
  {front: "CB-2", back: "Anthropics RSP-Schwelle für ein Modell, das ohne Schutzmaßnahmen knappes Fachwissen für eine neuartige chemische/biologische Waffe liefern könnte. Opus 5.6 erreicht sie, daher werden Bio-Anfragen an Opus 5 umgeleitet."},
  {front: "Enterprise Frontier Safeguards", back: "Anthropics Weg für Enterprise-Kunden, die bei Opus 5.6 Zero Data Retention brauchen: Der Kunde verschlüsselt und speichert seine eigenen Daten, und automatisierte Systeme überwachen sie auf Missbrauch."}
]} />

## Weiter

- [Claude Opus 5.5: der Praxisleitfaden](/docs/models/opus-5-5-field-guide): das Modell, von dem du am ehesten migrierst, mit seinem eigenen Satz an 400ern
- [Serverseitige Fallbacks](/docs/api/server-side-fallbacks): das oben beschriebene Klassifikator-Routing gezielt statt zufällig einrichten
- [Claudes LLM-Forschungsblock](/docs/models/claude-llm-research-block-next-opus): der Hintergrund zum `frontier_llm`-Klassifikator, berechneten Ablehnungen und festem Routing

## Quellen & weiterführende Links

- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6 — Anthropic (21. Dezember 2026)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6): Launch-Beitrag, Benchmark- und Kosten-pro-Aufgabe-Diagramme, Tester-Berichte, Schutzmaßnahmen (Bio/CB-2, Kryptografie, Pretraining, Bilder, Cyber), Alignment-Ergebnisse, Verfügbarkeit und Feiertagslimits
- [Claude Opus 5.6 and Claude Sonnet 5.6 System Card — Anthropic](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card): vollständige Sicherheits- und Alignment-Evaluierungen, CB-2-Begründung, RoboDojo-Methodik
- [What's new in Claude Opus 5.6 — Claude-Platform-Dokumentation](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6): Breaking Changes, Verhaltensunterschiede, Portabilität von Thinking-Blöcken, Ablehnungen und Fallback
- [What's new in Claude Sonnet 5.6 — Claude-Platform-Dokumentation](https://platform.claude.com/docs/en/models/sonnet-5-6/whats-new-sonnet-5-6): Thinking lässt sich nicht abschalten, Standard-Effort, Advisor-Tool, Reasoning-Übertragung in eine Richtung
- [Migrationsleitfaden Claude Opus 5.6](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide) und [Migrationsleitfaden Claude Sonnet 5.6](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide): die nullable-Korrektur, Append-only-Muster, die max_tokens-Tabelle für Code ohne Thinking
- [Prompting Claude Opus 5.6 — Claude-Platform-Dokumentation](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6): gemessene Effekte der Techniken zu Recherche-Fokus, Fortschritts-Updates, langsamen Befehlen, 1-Stunden-Cache, Wortlimit und Ablehnungsnotiz
- [Fallback models — Claude-Platform-Dokumentation](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models): erlaubte Fallback-Modelle pro angefragtem Modell und das Standard-Kategorie-Routing von Sonnet 5.6
- [Modellseite Claude Opus 5.6](https://platform.claude.com/docs/en/models/opus-5-6/overview) und [Modellseite Claude Sonnet 5.6](https://platform.claude.com/docs/en/models/sonnet-5-6/overview): IDs je Plattform, Cache-Preise, Cutoffs, Abschaltdaten
- [Anthropic Claude Opus 5.6, Sonnet 5.6 — CNBC (21. Dezember 2026)](https://www.cnbc.com/2026/12/21/anthropic-claude-opus-sonnet-5-6-models.html): Launch-Berichterstattung neben der gleichzeitigen Ankündigung von OpenAI

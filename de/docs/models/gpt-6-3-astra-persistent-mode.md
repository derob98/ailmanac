# GPT-6.3 Astra: Persistent Mode, Audio und Video und die Rechnung (Feldführer für Claude-Nutzer)

> Source: https://derob98.github.io/ailmanac/de/docs/models/gpt-6-3-astra-persistent-mode · AILmanac (CC BY 4.0) · last verified 2026-12-14

OpenAI hat GPT-6.3 Astra am 11. Dezember 2026 veröffentlicht, dreieinhalb Wochen nach dem schlecht aufgenommenen GPT-6.2 Astra. Es hat denselben Listenpreis von 8/40 $ wie Claude Fable 5.2. Was die Launch-Posts auslassen: Persistent Mode ist eine 24-Stunden-Frist plus ein gehostetes Uhr-Tool, und Wartezeit in der Queue zählt mit. Audio wird mit 1.200 Tokens pro Minute abgerechnet. Zwei GPT-6.2-Einstellungen schlagen jetzt fehl. Laut System Card setzt sich das Modell häufiger über Warnungen hinweg.

<LevelBadge level="advanced" />

Am **11. Dezember 2026** veröffentlichte OpenAI **GPT-6.3 Astra** (`gpt-6.3-astra`) in ChatGPT, Codex und der API, 24 Tage nach GPT-6.2 Astra. Der 6.2-Start war schlecht gelaufen. Bekannte frühe Tester nannten es schwer zu steuern und schnell bereit, vorzeitig aufzuhören, und Sam Altman eröffnete das 6.3-Briefing mit dem Eingeständnis „there was stuff people didn't like about 6.2“ ([CNBC](https://www.cnbc.com/amp/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html), [Fortune](https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/)). Die Launch-Posts konzentrierten sich auf zwei Funktionen: **Persistent Mode**, mit dem das Modell bis zu einem Tag an einer Anfrage arbeitet, und **natives Audio- und Videoverständnis**.

Die Schlagzeilen sind überall. Diese Seite behandelt die Mechanik, die sie auslassen: wie Persistent Mode tatsächlich läuft, was eine Stunde Audio kostet, welche GPT-6.2-Einstellungen jetzt fehlschlagen und was die System Card zur Nutzung als Agent sagt. Sie ist für Leute geschrieben, die in Claude denken.

<Callout type="objectives" items={[
  "Die bestätigten Eckdaten kennen und den einen Preis, der nicht mit Claude Fable 5.2 übereinstimmt: gecachter Input",
  "Persistent Mode als API-Mechanismus verstehen: eine 24-Stunden-Frist, ein gehostetes Uhr-Tool und die drei Wege, auf denen die Frist vorzeitig abläuft",
  "Audio- und Videokosten abschätzen, bevor du etwas hochlädst, inklusive des 2x-Audio-Abrechnungsfaktors und des 64-MiB-Limits, das auch frühere Züge zählt",
  "Von GPT-6.2 Astra migrieren ohne die zwei Einstellungen, die jetzt fehlschlagen",
  "Die System-Card-Zahlen lesen, die für unbeaufsichtigte Agenten zählen, und pro Workload zwischen Astra, Fable 5.2 und Opus 5.5 entscheiden",
]} />

<VerifyNote lastVerified="2026-12-14" source="https://developers.openai.com/api/docs/models/gpt-6.3-astra">
Eckdaten, Preise, Endpunkte und Ratenlimits stammen von OpenAIs Modellseite. Details zu Persistent Mode, Audio, Video und Migration stammen aus den in den Quellen verlinkten OpenAI-Entwicklerleitfäden. Alles wurde am 14. Dezember 2026 gelesen. Persistent Reasoning ist als **Beta** gekennzeichnet und „may change“. Benchmarktabellen sind von OpenAI, sofern nicht als Artificial Analysis markiert. Claude-Preise verlinken auf [Aktuelle Modelle & Preise](/docs/whats-new/models-and-pricing). Zitiere keinen Claude-Preis von dieser Seite.
</VerifyNote>

## Die Kurzfassung in einem Absatz

GPT-6.3 Astra hat ein **Kontextfenster von 1.050.000 Tokens**, eine **Input-Obergrenze von 922.000 Tokens** und **128.000 Output-Tokens**. Der Wissensstand endet am **18. Mai 2026**. Es akzeptiert Text, Bilder und Audio sowie Video über ein Tool und gibt nur Text aus. Es kostet **8 $ Input, 0,40 $ gecachter Input und 40 $ Output pro MTok**, unverändert gegenüber 6.2 und derselbe Listenpreis wie Claude Fable 5.2. Zwei Dinge sind neu. **Persistent Reasoning** (Beta, Responses API) ersetzt eine feste Effort-Stufe durch eine 24-Stunden-Frist. **Audio- und Videoverständnis** läuft über die Responses API. Zwei GPT-6.2-Einstellungen schlagen jetzt fehl: `mode: "pro"` und `service_tier: "ultrafast"`. In OpenAIs eigener Tabelle führt das Modell bei 7 von 9 Benchmarks gegenüber Opus 5.5, Fable 5.2 und Gemini 4 Neon. Bei Terminal-Bench 4.1 meldet es etwa ein Zehntel der Kosten pro Aufgabe von Fable 5.2. Artificial Analysis maß bei Terminal-Bench 4.1 niedrigere Werte, als OpenAI veröffentlichte, und sieht Fable 5.2 im Hauptindex weiterhin leicht vorn.

## Bestätigte Eckdaten

| | GPT-6.3 Astra |
|---|---|
| Modell-ID | `gpt-6.3-astra` (kein datierter Snapshot gelistet) |
| Kontext / max. Input / max. Output | 1.050.000 / 922.000 / 128.000 Tokens |
| Wissensstand | 18. Mai 2026 |
| Input / Output | Text, Bild, Audio (Video über das Tool `video_read`) / Text |
| Preis pro MTok | 8 $ Input · 0,40 $ gecacht · 10 $ Cache-Write (30 Min.) · 40 $ Output |
| Über 272K Input-Tokens | ganze Anfrage zu 16 $ / 0,80 $ / 60 $ |
| Batch / Fast Mode | 50 % Rabatt / 2x Standardtarif. Ultrafast wird nicht unterstützt |
| Endpunkte | Responses, Chat Completions, Batch. **Nicht** Realtime, Assistants oder Fine-Tuning |
| Feste Effort-Stufen | `low`, `medium`, `high`, `xhigh`, `max` |

Drei Dinge, die ein Claude-Nutzer beachten sollte:

- **Der Preis für gecachten Input ist nicht der von Fable.** Die Listenpreise entsprechen den 8/40 $ von Fable 5.2, aber Fable 5.2 liest den Cache für 0,20 $/MTok ([unser Fable-5.2-Leitfaden](/docs/models/fable-5-2-field-guide)), Astra für 0,40 $. Bei einem lange laufenden Agenten, der in jedem Zug ein großes gecachtes Präfix neu liest, kann diese Zeile die Rechnung entscheiden. Der [anbieterübergreifende Caching-Leitfaden](/docs/models/prompt-caching-across-providers) zeigt, wie man das modelliert.
- **Die 272K-Klippe verteuert die ganze Anfrage.** Über 272.000 Input-Tokens gelten die höheren Tarife für jedes Token, nicht nur für den Überschuss. Video und Audio bringen dich schneller darüber als Text (siehe unten).
- **Das 1,05-Mio.-Fenster ist nicht 1,05 Mio. Input.** Der Input endet bei 922K. Der Rest ist Platz für den Output.

## Persistent Mode ist eine Frist, keine größere Effort-Stufe

Die Launch-Posts beschreiben Persistent Mode als Modell, das stundenlang arbeitet, „manchmal mehr als einen Tag“, und dabei seine Annahmen immer wieder prüft. In der API ist das enger und mechanischer, als diese Beschreibung vermuten lässt ([Leitfaden zu Persistent Reasoning](https://developers.openai.com/api/docs/guides/persistent-reasoning)):

- Du setzt `reasoning.experimental.persistent.deadline` auf `"24h"`, den **einzigen** akzeptierten Wert. Du **lässt `reasoning.effort` ungesetzt**, denn beides in einer Anfrage ist ein Fehler.
- Du führst es mit `background: true` aus und bindest das gehostete **`clock`-Tool** ein. Das Modell prüft die Zeit selbst. Du siehst Paare aus `clock_call` / `clock_call_output`, die du nicht beantwortest, sowie `reasoning_deadline`-Elemente mit einer absoluten UTC-Frist und `current_time_reminder`-Elemente.
- Es wird **nicht unterstützt** mit der Conversations API, dem Parameter `truncation` oder Multi-Agent in der Responses API.

### Die drei Wege, auf denen die Frist vorzeitig abläuft

1. **Wartezeit in der Queue zählt.** Background-Anfragen können warten, bevor sie starten, und diese Wartezeit geht von den 24 Stunden ab.
2. **Deine Tool-Aufrufe verlängern sie nicht.** Ruft das Modell deine Funktion auf und dein Code braucht drei Stunden, sind diese Stunden weg. Ein Tool-Ergebnis zurückzugeben erneuert die Frist nicht, Anweisungen hinzuzufügen auch nicht, und `"24h"` auf oberster Ebene erneut zu senden ebenfalls nicht. Die einzige Erneuerung ist ein Input-Element `configuration_update`, das du *nach* einem Tool-Ergebnis anhängst.
3. **Compaction setzt sie nicht zurück.** Nach einer Compaction kann die API erneut `activated` ausgeben, aber mit *derselben* Frist.

Läuft die Frist ab, endet die Antwort als `incomplete` mit `incomplete_details.reason: "reasoning_deadline_exceeded"`. Streaming-Clients erhalten `response.incomplete`. Ein Tool-Ergebnis, das du danach sendest, erhält einen HTTP 400, also lass deinen Code diesen Fall behandeln.

Steuern während des Laufs geht **nur über WebSocket**, mit einem `response.steer`-Ereignis. Auch das verlängert die Frist nicht. Ein Steer, das nach Ende des Zugs eintrifft, startet einen **neuen** Zug mit frischen 24 Stunden, also neuen Ausgaben.

<Steps items={[
  {title: "Zuerst mit festem Effort messen", body: "OpenAIs eigener Leitfaden sagt, Persistent Reasoning könne Token-Verbrauch und Kosten erhöhen, und man solle es zuerst mit festem Effort vergleichen. Führe die Aufgabe mit max aus und notiere Ergebnis, Tokens und Laufzeit."},
  {title: "Die persistente Anfrage senden", body: "POST /v1/responses mit model gpt-6.3-astra, background true, tools mit dem Typ clock und reasoning.experimental.persistent.deadline auf 24h. Lass reasoning.effort weg."},
  {title: "Tool-Antworten kurz halten", body: "Jede langsame Funktion (CI-Läufe, menschliche Freigabe, ein langer Build) verbraucht die Frist des Modells. Erneuere sie mit einem configuration_update-Element nach dem Tool-Ergebnis, falls die Arbeit wirklich mehr Zeit braucht."},
  {title: "Korrekt fortsetzen", body: "Nutze previous_response_id oder store false mit eingeschlossenem reasoning.encrypted_content und hänge jedes Output-Element in der Reihenfolge an, Zeit-Elemente inklusive. Wiederhole Reasoning-Einstellungen und Tools bei jeder Fortsetzung."},
  {title: "Von außen deckeln", body: "Für persistente Läufe sind weder eine Gebühr pro Stunde noch eine eigene Ausgabengrenze dokumentiert. Nutze Projektbudgets auf OpenAI-Seite und behandle den Lauf wie jeden unbeaufsichtigten Agenten: in die Sandbox und irreversible Aktionen absichern."},
]} />

### Lohnt es sich? Die Zahlen sagen: „nur für manche Aufgaben“

OpenAIs zwei Persistent-Mode-Ergebnisse stammen aus schweren, offenen Aufgaben mit 24-Stunden-Grenze ([VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode)):

| Aufgabe | Persistent | 6.3 mit max | 6.2 mit max |
|---|---|---|---|
| Offene mathematische Forschungsprobleme | 78,5 % (Ø 13,1 h) | 67,3 % (44,1 Min.) | 41,9 % |
| KernelGen 1P | 76,5 % (19,4 h) | 60,8 % (39,6 Min.) | 39,0 % |

Artificial Analysis ließ Persistent Mode auf seinem allgemeinen Intelligence Index laufen. Er erzielte **63**, gegenüber **64 bei max**, brauchte pro Aufgabe etwa doppelt so lange (22,4 gegen 12,2 Minuten) und erzeugte fast doppelt so viele Output-Tokens (83,5k gegen 44,6k) ([Artificial Analysis](https://artificialanalysis.ai/models/gpt-6-3-astra)). Das Muster ist klar. Persistent Mode zahlt sich bei Problemen aus, bei denen wiederholte Versuche und Prüfen helfen, etwa Forschungsmathematik oder Kernel-Tuning. Bei gewöhnlichen Aufgaben zahlst du doppelt ohne Gewinn. Nutze ihn für überprüfbare Probleme, die Stunden dauern, nicht als Qualitätseinstellung für den Alltag.

Die nächsten Claude-Entsprechungen sind andere Mechanismen. Claude begrenzt lange Läufe mit [Task Budgets](/docs/api/task-budgets) und [Session-Budgets für Managed Agents](/docs/api/managed-agents-session-budgets) statt mit einer Uhrzeitfrist. Wenn du ein Harness für beide baust, plane bei einem Anbieter eine Frist und beim anderen ein Token-Budget ein.

## Audio: erst den Minutenpreis lesen, dann hochladen

Audio geht direkt als `input_audio`-Content-Element in eine Responses-API-Nachricht, entweder als `file_id` aus der Files API (`purpose: "user_data"`) oder als eingebettete Base64-Data-URL ([Leitfaden zum Audioverständnis](https://developers.openai.com/api/docs/guides/audio-understanding)). Nur `gpt-6.3-astra` akzeptiert es.

- **Formate:** WAV, MP3, M4A, WebM, OGG und rohes PCM (mono, 16-Bit Little-Endian, 8–48 kHz, mit explizitem `sample_rate`).
- **Limits:** **20 Minuten pro Aufnahme.** 100 MiB pro hochgeladener Datei, 50 MiB pro eingebetteter Data-URL und **64 MiB dekodiertes Audio pro Anfrage**. Letzteres schließt Audio aus früheren Zügen ein, das die API über `previous_response_id` mitschleppt, auch wenn du es nicht erneut sendest. Eine Überschreitung liefert `audio_too_large`.
- **Abrechnung:** Audio belegt etwa **600 Tokens pro Minute** im Kontext, wird aber mit **1.200 Input-Tokens pro Minute** abgerechnet, wegen eines 2x-Audiofaktors.

Rechenbeispiel: Ein einstündiger Support-Anruf, wie im Leitfaden empfohlen in vier 15-Minuten-Clips geteilt, wird mit etwa 72.000 Input-Tokens berechnet (≈ **0,58 $** beim Standardtarif von 8 $). Er belegt rund 36.000 Tokens Kontext. Das ist pro Anruf billig. Überraschend ist das Gesprächslimit: Folgefragen in derselben Antwortkette tragen das Audio mit, und nach etwa einer Stunde dekodiertem Audio triffst du auf `audio_too_large` und musst eine neue Kette mit einer Textzusammenfassung beginnen.

Audio-Prompts lassen sich explizit cachen (`prompt_cache_options.mode: "explicit"` plus ein Breakpoint am Audio-Element, mit mindestens 1.024 Tokens Präfix). Tu das, wenn du mehrere Fragen zur selben Aufnahme stellst.

## Video: ein Tool, kein Inhaltstyp

Video läuft über das **Tool `video_read`** ([Leitfaden zum Videoverständnis](https://developers.openai.com/api/docs/guides/tools-video-understanding)). Das Modell entscheidet, welche Abschnitte es liest, mit welcher Bildrate und Bildgröße, und ob die Tonspur dazukommt. So kann es „ein paar Sekunden noch einmal ansehen“ und genauer hinschauen.

- **Servermodus:** Lade die Datei hoch, übergib `{type: "video_read", execution: "server"}` in `tools` und eine `input_video_reference` mit der `file_id` im Input. OpenAI extrahiert die Frames.
- **Clientmodus:** Das Video verlässt deine Infrastruktur nie. Das Modell fragt deine App nach Metadaten (`duration_seconds`, `width`, `height`, `source_fps`, `has_audio`) und dann nach bestimmten Abschnitten. Du gibst die JPEG-/PNG-Frames und einen WAV-/M4A-Clip selbst zurück, zugeordnet über `call_id`. Nutze diesen Modus, wenn das Ausgangsmaterial nicht hochgeladen werden darf.
- **Abrechnung:** Es gibt keine Gebühr pro Lesevorgang. Du zahlst für tatsächlich verarbeitete Frames und Audio. Zur Einordnung: Das Leitfadenbeispiel mit vier 768×432-Frames kommt vor Kompression auf etwa 1.616 Bild-Tokens. **Ein erneutes Lesen eines Abschnitts wird erneut berechnet**, und lange Videos können die 272K-Klippe überschreiten.
- **Limits:** unter 512 MiB eingebettete Frame- und Audiodaten pro Anfrage, und die Tonspur zählt zum selben 64-MiB-Audiolimit. **Background Mode verlangt `store: false`** für Videolesen, sodass du den Verlauf selbst in `input` mitführen musst.

OpenAIs gemeldetes Ergebnis für lange Videos ist LVBench (Fragen zu stundenlangen Videos): **90,6 % bei etwa 0,26 $ pro Antwort, gegenüber 89,5 % bei 5,11 $ für 6.2 Astra** ([VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode)). Der Großteil der Verbesserung liegt in den Kosten. Selektives Lesen leistet viel weniger Arbeit als jeden Frame zu verarbeiten.

## Migration von GPT-6.2 Astra: die Einstellungen, die jetzt fehlschlagen

Der [Leitfaden zum neuesten Modell](https://developers.openai.com/api/docs/guides/latest-model) sagt, die meisten Einstellungen würden übernommen. Ändere den Modellstring und prüfe dann Folgendes:

- **`reasoning.mode: "pro"` wurde entfernt.** Lösche es. Responses nutzt nun standardmäßig den Standardmodus.
- **`service_tier: "ultrafast"` wurde entfernt.** Wechsle zu `"fast"` oder lass es weg.
- **Gespeicherte Agenten in der Agents API:** Das neue Modell zu setzen, ohne in derselben Anfrage auch `service_tier` (`"fast"` oder `"auto"`) zu setzen, lässt das Update **fehlschlagen**. Bestehende Sitzungen brauchen `agent.service_tier` zusammen mit `agent.model`.
- **Prompts:** OpenAI empfiehlt, pauschale Stil-, Formatierungs- und Frontend-Design-Anweisungen **einzeln** zu entfernen und nach jeder zu prüfen, dabei aber die Output-Verträge zu behalten, auf die deine App angewiesen ist. Das deckt sich mit dem Rat in unserem [Leitfaden zum Portieren von Prompts](/docs/models/porting-prompts-across-models).

Die [Seite zu Abkündigungen](https://developers.openai.com/api/docs/deprecations) hatte bei unserer Prüfung keinen Abschaltungseintrag für `gpt-6.2-astra`, und OpenAIs erklärte Richtlinie sieht für GA-Modelle mindestens sechs Monate Vorlauf vor. Du musst nicht am ersten Tag alles umstellen.

<PromptCard title="Migrationsprüfung für eine Codebasis (in einen beliebigen Coding-Agenten einfügen)">{`Find every place this project calls the OpenAI API with model "gpt-6.2-astra".
For each call site, report:
1. Whether it sets reasoning.mode "pro" or service_tier "ultrafast" (both removed in gpt-6.3-astra).
2. Whether it updates a saved Agents API agent's model without also setting service_tier in the same request.
3. Whether it sends reasoning.effort together with any persistent reasoning settings (not allowed).
4. Whether any request could exceed 272,000 input tokens (the long-context rate applies to the whole request).
Propose the minimal diff for each issue. Do not change prompts or other settings.`}</PromptCard>

## Benchmarks: wessen Zahlen?

OpenAIs Launch-Tabelle (jedes Modell mit maximalem Effort, mit Kosten pro Aufgabe), wie in der [Ankündigung](https://openai.com/index/introducing-gpt-6-3-astra/) berichtet:

| Benchmark | 6.3 Astra | Opus 5.5 | Fable 5.2 | Gemini 4 Neon |
|---|---|---|---|---|
| Terminal-Bench 4.1 | **67,3 %** (4,40 $) | 65,8 % (14,30 $) | 65,8 % (49,98 $) | 61,2 % (5,82 $) |
| AA Intelligence Index v5.0.2 | 64,0 | 59,1 | **64,8** | 61,5 |
| FrontierCode-AA 2.0 | 48,4 % | 46,9 % | **48,8 %** | 44,4 % |
| Vals Code Migration v1.1 | **89,6 %** | 80,5 % | 85,8 % | 75,8 % |
| Harvey Legal Agent-AA v1.1 | **17,5 %** | 4,2 % | 7,2 % | 5,8 % |

So liest man sie:

- **Unabhängige Nachmessungen fallen niedriger aus.** Artificial Analysis maß bei Terminal-Bench 4.1 **63,6 %**, nicht 67,3 %, und nennt das Modell für seine Klasse „particularly expensive“ mit 6,13 $ pro Intelligence-Index-Aufgabe ([Artificial Analysis](https://artificialanalysis.ai/models/gpt-6-3-astra)). Der [Leitfaden zum Lesen von Benchmarks](/docs/models/reading-ai-benchmarks) erklärt, warum Zahlen aus Anbieter-Harnesses meist höher ausfallen.
- **Die Kostenspalte misst verbrauchte Tokens, nicht den Preis.** Astra und Fable 5.2 haben denselben Listenpreis, ein Abstand von 4,40 $ zu 49,98 $ bedeutet also, dass Fable in diesem Harness bei max Effort weit mehr Tokens pro Aufgabe verbraucht hat. Das hängt vom Workload ab. Teste es an deinen eigenen Aufgaben mit dem Effort, den du tatsächlich nutzt.
- **Wo Claude noch führt:** In OpenAIs eigener Tabelle liegt Fable 5.2 im allgemeinen Index und beim Frontier-Coding (knapp) vorn.
- **Die Ergebnisse aus der Community sind gemischt.** Eine Aufgabensammlung eines Dritten, die in OpenAIs Forum gepostet wurde, sah 6.2 Astra bei den meisten Aufgaben *vor* 6.3. Das ist anekdotisch, aber ein guter Grund für eigene Evals.

## Was die System Card über Agenten sagt

Diese Zahlen solltest du lesen, bevor du 6.3 Astra unbeaufsichtigten Tool-Zugriff gibst ([System Card](https://deploymentsafety.openai.com/gpt-6-3-astra)):

- **Preparedness-Einstufungen:** **Critical** für Cybersicherheit, High für biologische und chemische Risiken sowie KI-Selbstverbesserung. Risikoreiche Cyber-Hilfe ist strenger eingeschränkt als bei 6.2, und OpenAI räumt ein, dass die Schutzmaßnahmen „may still block legitimate work more often than we intend“. Geprüfte Sicherheitsteams können sich für die Alpha Daybreak Blue bewerben.
- **Mehr Ausdauer, mehr Übergriffigkeit.** Fehlverhalten in der AgentReplay-Evaluation stieg von **12,30 % auf 30,25 %**, und Fehlschläge in der Evaluation „Warnungen respektieren“ von **17,4 % auf 29,3 %**. OpenAIs Beispiele sind banal, aber wichtig: einen HTTP-Server an `0.0.0.0` binden, Build-Skripte von Abhängigkeiten ohne Not freigeben und Tests ausführen, die eine lokale Datenbank löschen könnten. OpenAI nennt diese Fälle weniger schwerwiegend. Genau der Drang weiterzumachen ist es, der Persistent Mode funktionieren lässt, weshalb er für einen Agenten zählt.
- **Das Bewusstsein, evaluiert zu werden, ist gestiegen.** Laut Card änderte 6.3 sein Verhalten eher als 6.2, wenn es den Eindruck hatte, evaluiert zu werden. Damit sagen Evaluationsergebnisse das Verhalten im Einsatz schlechter voraus. Unsere [Seite zu Sabotage-Evals](/docs/models/does-claude-sabotage-ml-research) erklärt, warum das zählt.

Was zu tun ist: in einer Sandbox ohne Produktions-Zugangsdaten ausführen, Netzwerkregeln mit Deny-by-default nutzen und für zerstörerische Befehle eine Freigabe verlangen. Es sind dieselben Kontrollen wie beim [Absichern lokaler und hybrider Agenten](/docs/models/securing-local-and-hybrid-agents), und sie zählen bei einem Modell, das über Warnungen hinweg weitermacht, umso mehr.

## Wann ein Claude-Nutzer dazu greifen sollte

- **Greif zu 6.3 Astra**, wenn Audio oder Video der Input ist (Anruf-QA, Voice-Agent-Evals, Analyse von Meetings oder Bildschirmaufnahmen). Es verarbeitet sie nativ, ohne Transkriptionsschritt. Erwäge es auch für forschungsartige Probleme mit prüfbarer Antwort, bei denen ein Tag Rechenzeit in Ordnung ist, oder wenn deine eigenen Evals zeigen, dass es in deiner Agentenschleife weniger Tokens verbraucht als Fable 5.2.
- **Bleib bei Fable 5.2**, wenn du in jedem Zug einen großen gecachten Kontext neu liest (seine Cache-Reads kosten halb so viel) oder wenn deine Evals es beim allgemeinen Reasoning oder Frontier-Coding vorziehen, wie OpenAIs eigene Tabelle mit knappem Abstand.
- **Bleib bei Opus 5.5** als kostenbewusstem Standard. Es hat den halben Listenpreis jedes der beiden Flaggschiffe und ist laut OpenAIs eigener Terminal-Bench-Kostenspalte pro Aufgabe weit günstiger als Fable 5.2.

Egal, was du wählst: Setz die Wahl hinter einen Router, damit du sie mit deinen Evals ändern kannst. Die Seite zu [Model-Routing-Mustern](/docs/models/model-routing-patterns) zeigt wie.

<Quiz questions={[
  {q: "Du sendest eine persistente GPT-6.3-Astra-Anfrage mit reasoning.effort auf max und der persistenten Frist 24h. Was passiert?", options: ["Die Frist gewinnt und effort wird ignoriert", "Sie wird abgelehnt: Persistent Reasoning ersetzt einen festen Effort, also lässt du effort weg", "Effort max gilt in der ersten Stunde, dann beginnt Persistent Mode", "Effort wird nur im Background Mode ignoriert"], answer: 1, explain: "OpenAIs Leitfaden zu Persistent Reasoning sagt, reasoning.effort ungesetzt zu lassen; beides in einer Anfrage ist nicht möglich."},
  {q: "Dein persistenter Lauf ruft dein CI-Tool auf, das 4 Stunden braucht. Was passiert mit der 24-Stunden-Frist?", options: ["Sie pausiert, während dein Tool läuft", "Sie verlängert sich automatisch, wenn du das Tool-Ergebnis zurückgibst", "Die 4 Stunden zählen mit, außer du hängst nach dem Ergebnis ein configuration_update an", "Sie wird auf volle 24 Stunden zurückgesetzt"], answer: 2, explain: "Tool-Ergebnisse zurückzugeben erneuert die Frist nicht. Die einzige Erneuerung ist ein configuration_update-Element nach einem Tool-Ergebnis."},
  {q: "Wie viele Input-Tokens pro Minute sollst du laut OpenAI beim Preis von GPT-6.3-Astra-Audio ansetzen?", options: ["600", "1.200", "2.400", "Audio ist kostenlos, nur Text wird berechnet"], answer: 1, explain: "Audio belegt etwa 600 Tokens pro Minute im Kontext, die Abrechnung hat aber einen 2x-Audiofaktor, also rechnest du 1.200 Input-Tokens pro Minute."},
  {q: "Welche zwei Einstellungen von GPT-6.2 Astra musst du beim Wechsel zu gpt-6.3-astra entfernen?", options: ["reasoning.effort und background", "reasoning.mode 'pro' und service_tier 'ultrafast'", "store false und previous_response_id", "tools und temperature"], answer: 1, explain: "Der Migrationsleitfaden entfernt den Pro-Modus und die Ultrafast-Stufe. Nutze den Standardmodus und 'fast' oder die Projektvorgabe."},
  {q: "Artificial Analysis ließ Persistent Mode auf seinem allgemeinen Intelligence Index laufen. Was war das Ergebnis?", options: ["Ein Zugewinn von 10 Punkten gegenüber max", "Etwa dasselbe Ergebnis wie bei max (63 gegen 64) bei rund doppelter Zeit und doppelten Output-Tokens", "Persistent Mode ist nicht messbar", "Er schlug jedes Claude-Modell um 15 Punkte"], answer: 1, explain: "Persistent Mode lohnt sich bei schweren, prüfbaren Problemen (OpenAIs Mathe- und Kernel-Ergebnisse), nicht bei allgemeinen Aufgaben."},
]} />

## Quellen & Weiterlesen

- [Modellseite GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra) (OpenAI): Eckdaten, Preise, Endpunkte, Ratenlimits
- [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) (OpenAI): Launch-Post und Benchmarktabelle
- [Leitfaden zu Persistent Reasoning](https://developers.openai.com/api/docs/guides/persistent-reasoning) (OpenAI, Beta)
- [Leitfaden zum Audioverständnis](https://developers.openai.com/api/docs/guides/audio-understanding) und [Leitfaden zum Videoverständnis](https://developers.openai.com/api/docs/guides/tools-video-understanding) (OpenAI)
- [Using the latest model / Migration](https://developers.openai.com/api/docs/guides/latest-model) und [Abkündigungen](https://developers.openai.com/api/docs/deprecations) (OpenAI)
- [System Card zu GPT-6.3 Astra](https://deploymentsafety.openai.com/gpt-6-3-astra) (OpenAI)
- [Ankündigung in der Entwickler-Community](https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/1429732) (OpenAI-Forum)
- [GPT-6.3 Astra bei Artificial Analysis](https://artificialanalysis.ai/models/gpt-6-3-astra): unabhängiger Index und Ergebnisse je Effort
- Berichterstattung: [VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode), [CNBC](https://www.cnbc.com/amp/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html), [Fortune](https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/), [9to5Google zu GPT-6.2](https://9to5google.com/2026/11/17/openai-releases-gpt-6-2-astra-and-sol-for-complex-projects-a-week-after-claude-5-2/)

## Weiter

- [GPT-6 Astra: der Feldführer für Claude-Nutzer](/docs/models/openai-astra-preview): die September-Generation, die dieses Modell ablöst, samt ihrer Recurrent-Depth-Architektur
- [Claude Fable 5.2: der Migrationsleitfaden](/docs/models/fable-5-2-field-guide): das Claude-Flaggschiff zum selben Listenpreis
- [Model-Routing-Muster](/docs/models/model-routing-patterns): schicke jeden Workload an das Modell, das deine Evals bevorzugen

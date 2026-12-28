# Zero Data Retention bei allen Anbietern: Was es tatsächlich abdeckt

> Source: https://derob98.github.io/ailmanac/de/docs/models/zero-data-retention-across-providers · AILmanac (CC BY 4.0) · last verified 2026-12-23

ZDR ist eine Einstellung je Funktion, je Organisation und je Plattform, kein einzelner Schalter. Was es bei Anthropic, OpenAI, Google Vertex und OpenRouter bedeutet: nicht berechtigte Funktionen, die trotzdem erfolgreich laufen, die Web-Search-Version, die stillschweigend aussteigt, ein OpenRouter-Standard, der Safety Retention erlaubt, und was OpenRouters neues Verified-ZDR-Audit hinzufügt.

<LevelBadge level="advanced" />

„Wir haben ZDR“ ist einer der häufigsten Sätze im KI-Einkauf und einer der ungenauesten.
Jeder große Anbieter bietet irgendeine Form von **Zero Data Retention** an, und jeder definiert sie
anders. Jeder wendet sie außerdem **je Funktion**, **je Organisation oder Projekt** und
**je Plattform** an. Eine Anfrage kann unter einem ZDR-Vertrag erfolgreich sein und trotzdem eine Kopie deiner Daten
irgendwo hinterlassen, ohne einen Fehler zurückzugeben.

Am **21. Dezember 2026** hat OpenRouter **Verified ZDR** gestartet. Es ist eine Stufe über dem bisherigen ZDR-Label:
Anbieter müssen ein vierteljährliches unabhängiges Audit ihres Codes und ihrer Infrastruktur oder eine
Sicherheitsbewertung durch einen großen Anbieter bestehen. Dieser Start stellt die Frage, die diese Seite beantwortet: *Was steht hinter dem
ZDR-Versprechen, auf das du dich verlässt, und wo hört es auf?*

<Callout type="objectives" items={[
  "Erklären, warum ZDR je Funktion, je Organisation/Projekt und je Plattform gilt und warum eine erfolgreiche Anfrage nichts beweist",
  "Die Anthropic-Funktionen erkennen, die außerhalb von ZDR liegen, darunter die Web-Search- und Web-Fetch-Versionen, die standardmäßig aussteigen, und die Ein-Zeilen-Lösung",
  "Wissen, was OpenAIs ZDR erzwingt (store=false) und was es dennoch behält (zustandsbehaftete Endpunkte, markierte Bilder, temporärer Hintergrundzustand)",
  "Wissen, welche Google-Vertex-Funktionen auch bei gewünschter Zero Retention Daten speichern und warum eine ZDR-Freigabe von einer direkten API nicht auf eine Cloud übergeht",
  "OpenRouter so konfigurieren, dass zdr=true wirklich nur ZDR bedeutet, und wissen, was Verified ZDR obendrauf bringt",
]} />

<VerifyNote lastVerified="2026-12-23" source="Anthropic 'API and data retention', OpenAI 'Data controls in the OpenAI platform', Google Cloud 'Vertex AI and zero data retention', OpenRouter ZDR docs and the 21 Dec 2026 Verified ZDR announcement" />

## Das mentale Modell: ZDR ist eine Matrix, kein Schalter

Bevor es um die Anbieterdetails geht, merke dir drei Fakten. Sie gelten bei jedem unten behandelten Anbieter.

1. **ZDR deckt Endpunkte und Funktionen ab, nicht dein Konto.** Der einfache Inferenzaufruf ist
   fast immer berechtigt. Zustandsbehaftete Funktionen sind es nicht: Batch-Jobs, Dateispeicher, gehostete Code-Container,
   serverseitige Konversationsobjekte und Agentensitzungen. Sie existieren, um Daten zu halten, also halten sie sie.
2. **Nicht berechtigte Funktionen werden meist nicht blockiert.** Anthropic sagt es offen: Unter ZDR gilt
   „verlasse dich nicht darauf, dass die API die Funktion blockiert“. Der Aufruf einer nicht berechtigten Funktion bedeutet, dass die Daten, die sie
   verarbeitet, unter die normale Aufbewahrungsrichtlinie dieser Funktion fallen. Deine Anfrage liefert weiterhin
   `200 OK`.
3. **ZDR reist nicht mit.** Es wird jeweils für eine Organisation, ein Projekt oder ein Cloud-Projekt
   aktiviert. Anthropic weitet es nicht auf neue Organisationen unter demselben Konto aus. Google stellt klar,
   dass eine ZDR-Freigabe bei der direkten Anthropic- oder OpenAI-API nicht gilt, wenn du dieselben
   Modelle über Vertex aufrufst.

Dazu kommt ein vierter Fakt, den jeder Anbieter in seine Richtlinie schreibt: **Markierte Inhalte sind die
Ausnahme.** ZDR beseitigt die *routinemäßige* Speicherung. Es beseitigt nicht die Aufbewahrung zur Missbrauchsabwehr. Die
[Sicht der Sicherheits-Pipeline](/docs/security/who-reads-your-ai-chats-safety-review-escalation) behandelt diese
Seite ausführlich. Diese Seite behandelt die Funktions- und Routing-Seite.

## Anthropic: drei Regelungen und eine Funktionstabelle

Anthropic dokumentiert inzwischen **drei** Regelungen zum Datenumgang für die Claude API:

- **Legacy ZDR.** Prompts und Antworten werden nach der Rückgabe der Antwort nicht gespeichert, außer
  wenn es für die rechtliche Compliance oder zur Missbrauchsbekämpfung nötig ist. Du bekommst es über den Vertrieb oder dein Account-Team,
  und es wird je Organisation aktiviert.
- **Enterprise Frontier Safeguards (EFS ZDR).** In der Beta. Bei EFS bedeutet „nicht gespeichert“, nicht gespeichert
  *von Anthropic*: Die Sicherheitsdaten werden versiegelt und stattdessen in **deinen eigenen** Speicher geschrieben. EFS ist
  außerdem der Weg, einige Covered Models ohne Datenspeicherung durch Anthropic zu nutzen.
- **HIPAA-Readiness.** Ein breiteres Bündel an Schutzmaßnahmen für PHI, keine sofortige Löschung. Wenn du mit
  PHI arbeitest, verweist Anthropic dich auf diese Regelung, und ZDR brauchst du dann nicht zusätzlich.

### Funktionen außerhalb von ZDR

Diese Funktionen nutzen alle die API, die du ohnehin aufrufst, und die API hindert dich nicht daran:

| Funktion | ZDR-berechtigt? | Was gespeichert bleibt |
| --- | --- | --- |
| Messages, Token-Zählung, Prompt-Caching, Zitate, Inline-PDFs, Memory-Tool (clientseitig), Bash/Text-Editor/Computer-Use (clientseitig) | Ja | Nach der Antwort nichts (KV-Daten des Prompt-Caches bleiben für die Cache-TTL im Speicher) |
| Strukturierte Ausgaben / `strict: true`-Tools | Ja (eingeschränkt) | Das **JSON-Schema** wird bis zu 24 Stunden nach der letzten Nutzung gecacht |
| Cache-Diagnose | Ja (eingeschränkt) | Ein kurzlebiger Fingerabdruck aus Hashes und Token-Zahl-Schätzungen |
| Batch API | **Nein** | 29 Tage Aufbewahrung |
| Files API | **Nein** | Bis du die Datei löschst oder sie abläuft |
| Codeausführung / programmatischer Tool-Aufruf | **Nein** | Container-Daten bis zu 30 Tage |
| MCP-Connector, Agent Skills | **Nein** | Standardrichtlinie |
| Nachrichten-Threads | **Nein** | Verschlüsselt im Speicher gehalten, innerhalb von 1 Stunde nach letzter Nutzung gelöscht |
| Managed Agents (von Anthropic gehostet) | **Nein** | Sitzungsprotokolle bleiben bestehen, bis du sie löschst |
| Console / Workbench | **Nein** | Überhaupt nicht abgedeckt |

Die eingeschränkte Zeile bei den strukturierten Ausgaben übersieht man leicht. Anthropics HIPAA-Hinweise sagen, kompilierte Schemas werden getrennt vom Nachrichteninhalt gecacht und **erhalten nicht
denselben Schutz**. Halte sensible Werte aus Eigenschaftsnamen, `enum`-Werten, `const`-Werten und
`pattern`-Regexen heraus und setze sie stattdessen in die Nachricht.

### Die Web-Search-Falle

Anthropics neuere Server-Tools **`web_search_20260209`** und **`web_fetch_20260209`** sowie spätere
Versionen sind **standardmäßig nicht ZDR-berechtigt**. Der Grund ist das dynamische Filtern. Du schaltest es
je Tool mit `"allowed_callers": ["direct"]` ab, wodurch das Tool wieder unter ZDR fällt. Wenn deine
Integration auf die neue Tool-Version umgestiegen ist, weil sie bessere Ergebnisse liefert, ist sie mit derselben Änderung womöglich aus
ZDR ausgestiegen.

```json
{
  "type": "web_search_20260209",
  "name": "web_search",
  "allowed_callers": ["direct"]
}
```

Zwei kleinere Anthropic-Details sind nützlich:

- **ZDR-Organisationen können die API nicht aus einem Browser aufrufen.** Cross-Origin-Anfragen (CORS) werden
  abgelehnt, also leite Aufrufe über dein eigenes Backend.
- **Covered Models brauchen Aufbewahrung.** Fable, Mythos und seit dem 21. Dezember auch **Opus 5.6** erfordern
  30 Tage Aufbewahrung, sofern deine Organisation sich nicht für die Nutzung unter ZDR qualifiziert. Eine Anfrage einer ZDR-Organisation
  ohne das liefert einen `400 invalid_request_error` (Mythos liefert einen `404`). Die übliche Lösung ist ein
  separater Workspace mit aktivierter 30-Tage-Aufbewahrung. Die Details zur Modellseite stehen im
  [Opus-5.6-Praxisleitfaden](/docs/models/opus-5-6-sonnet-5-6-field-guide).

## OpenAI: ZDR versus Modified Abuse Monitoring

OpenAIs Standard ist, dass Missbrauchsüberwachungs-Logs, die Prompts und Antworten enthalten können, für
**bis zu 30 Tage** aufbewahrt werden. Freigegebene Kunden wählen eine von zwei Kontrollen, für die gesamte Organisation
oder je Projekt:

- **Modified Abuse Monitoring** hält deine Inhalte auf allen Endpunkten aus den Missbrauchs-Logs heraus. Die komplette
  Plattform funktioniert weiter.
- **Zero Data Retention** leistet dasselbe und **erzwingt zusätzlich `store` auf `false`** bei `/v1/responses`
  und `/v1/chat/completions`, selbst wenn die Anfrage `store: true` sendet.

Was ZDR bei OpenAI nicht ändert:

- **Zustandsbehaftete Endpunkte behalten ihren Zustand.** Conversations, ChatKit-Threads, Assistants/Threads, Vektorspeicher,
  Dateien, Fine-Tuning und `/v1/agents` sind alle als *nicht* ZDR-berechtigt markiert. Sie behalten Daten,
  bis sie gelöscht werden. Assistants-Objekte werden **30 Tage nach** dem Löschen entfernt und
  **unbegrenzt** aufbewahrt, wenn du sie nie löschst.
- **Markierte Bilder und Dateien werden aufbewahrt.** Jede Bild- und Dateieingabe wird auf CSAM geprüft, und ein
  positiver Treffer wird *selbst unter ZDR* zur manuellen Prüfung aufbewahrt.
- **Manche Zustände sind temporär.** Prompt-Caching kann verschlüsselte KV-Tensoren bis zu 24 Stunden im GPU-lokalen Speicher halten.
  Antworten im Hintergrundmodus werden etwa 10 Minuten lang auf die Platte geschrieben, damit du sie
  abrufen kannst. Gehostete Container (Code Interpreter, gehostete Shell, gehostete Skills) schreiben in
  flüchtigen Speicher, solange sie laufen.
- **Projekteinstellungen können aussteigen.** Ein Projekt kann auf **None** gesetzt werden, was die
  Kontrolle auf Organisationsebene für dieses Projekt deaktiviert. Prüfe die Projekteinstellungen, nicht nur die Organisation.

OpenAI behält sich außerdem vor, bestimmte Modelle für bestimmte Kunden mit schriftlicher Vorankündigung von ZDR auszuschließen.
Das heißt je nach Regelung „Safety Retention“ oder „Private Retention with Private
Safety Processing“. ZDR bei einem Modell heute garantiert nicht ZDR bei
jedem Modell.

## Google Vertex: Funktionen, die standardmäßig speichern

Googles Seite zu Vertex und ZDR ist größtenteils eine Liste von Dingen, die du abschalten oder vermeiden musst.

- **Grounding mit Google Search** speichert abgeleitete Anfragen und Kontext bis zu **3 Tage**, und
  Google sagt, es gebe keine Möglichkeit, das zu deaktivieren. Die empfohlene Alternative für ZDR ist Web
  Grounding for Enterprise.
- **Grounding mit Google Maps** speichert Prompts, Kontext und Ausgabe **30 Tage**, ebenfalls ohne
  Opt-out.
- **Implizites Caching ist standardmäßig an und hat zwei Stufen.** Das Caching im Arbeitsspeicher hält Daten bis zu
  24 Stunden. Das **Durable Caching** lagert abgeleitete KV-Daten **at rest** in verschlüsselten Speicher aus, wenn der Arbeitsspeicher
  voll ist, und wird ebenfalls innerhalb von 24 Stunden gelöscht. Wenn deine Richtlinie ruhende Daten verbietet, schalte
  Durable Caching je Projekt ab oder das Caching ganz.
- **Session Resumption** der Live API hält Sitzungsdaten bis zu 24 Stunden, wenn aktiviert. Sie ist
  standardmäßig aus.
- **Request-Response-Logging** nach BigQuery ist standardmäßig aus. Es einzuschalten speichert Daten, so ist es gedacht.

Partnermodelle auf Vertex folgen den Regeln ihres jeweiligen Anbieters, und diese Regeln gehen nicht mit über:

- **Claude Opus 5.6, Fable und Mythos** sind als Advanced AI eingestuft. Google protokolliert deren
  Prompts und Antworten standardmäßig bis zu **30 Tage**. ZDR für Fable und Mythos auf
  Vertex zu bekommen heißt, das **Google-Cloud-Projekt** bei Anthropics EFS anzumelden. Zu Opus 5.6 rät Google,
  dein Account-Team zu kontaktieren.
- **Flaggschiffmodelle von OpenAI auf Vertex** werden standardmäßig ebenfalls 30 Tage protokolliert. Google stellt klar,
  dass **`store: false` dort ZDR nicht aktiviert**. ZDR muss für jedes Projekt freigegeben werden.

<Callout type="warning" title="Gleiches Modell, andere Plattform, andere Aufbewahrung">
Eine Last von der direkten API eines Anbieters auf dasselbe Modell in einem Cloud-Marktplatz zu verlagern (oder
umgekehrt), ist eine Änderung der Datenaufbewahrung. Prüfe die Aufbewahrung im Rahmen der Migration neu, nicht
danach.
</Callout>

## OpenRouter: Stufen, Standardwerte und Verified ZDR

Ein Router fügt eine Schicht hinzu: Die Routing-Entscheidung ist der Ort, an dem ZDR durchgesetzt wird. OpenRouter kennzeichnet jeden
Endpunkt mit einer dieser Datenrichtlinien:

| Stufe | Bedeutung |
| --- | --- |
| **Retention and Training** | Darf nach der Richtlinie des Anbieters gespeichert und zum Training genutzt werden |
| **Provisional** | Neuer oder ungeprüfter Anbieter. Gilt nicht als ZDR und ist aus, solange du nicht zustimmst |
| **Safety Retention** | Darf Prompts und Antworten, *ob markiert oder nicht*, nur zur Missbrauchsprävention behalten. Wird nie zum Training genutzt |
| **Standard ZDR** | Der Anbieter hat keine Aufbewahrung attestiert. OpenRouter testet das fortlaufend mit Canaries und Fingerprinting |
| **Verified ZDR** | Standard ZDR plus ein **vierteljährliches unabhängiges Audit** (oder, für große Clouds und Erstanbieter-Labore, eine bestandene Stripe-Anbieter-Sicherheitsbewertung) |

Wenn OpenRouter für einen Endpunkt keine klare Richtlinie feststellen kann, nimmt es an, dass der Endpunkt **speichert
und trainiert**.

### Der Standard, der Leute überrascht

Wenn du ZDR durchsetzt, über Datenschutzeinstellungen, eine Guardrail oder `provider.zdr: true` in einer Anfrage,
wählst du zugleich, ob **Safety-Retention**-Endpunkte zählen. Wenn du nie wählst, **erlauben Self-Serve-
Konten Safety Retention**, und nur Enterprise-Konten setzen standardmäßig auf ZDR only. Auf einem
Self-Serve-Konto kann `zdr: true` also trotzdem zu einem Endpunkt routen, der deine
Prompts behalten darf. Das betrifft vor allem Google: Seit dem **18. Oktober 2026** verlangt Google Safety Retention
für seine Modelle auf Vertex und behält vom Klassifikator markierte Prompts bis zu 90 Tage. Das heißt,
**ZDR only** macht die meisten Google-Modelle unverfügbar.

<Steps items={[
  {title: "ZDR only ausdrücklich wählen", body: "Setze in den OpenRouter-Datenschutzeinstellungen die Safety-Retention-Auswahl für beide Gruppen (Google und Alle anderen Modelle) auf ZDR only. Bei Guardrails heißen die Felder allow_safety_retention_google und allow_safety_retention_other. Eine Guardrail kann nur strenger als das Konto sein."},
  {title: "Bei Bedarf je Modellgruppe durchsetzen", body: "ZDR für Konto und Guardrail lässt sich je Gruppe (Anthropic, OpenAI, Google, SpaceXSI, alle anderen) mit den enforce_zdr_*-Feldern setzen. Das alte Feld enforce_zdr ist veraltet."},
  {title: "Das Anfrage-Flag als Untergrenze nutzen", body: "provider.zdr: true ist ein ODER mit den Konto- und Guardrail-Einstellungen. Es kann ZDR für eine Anfrage einschalten, aber nie eine weiter oben gesetzte Durchsetzung ausschalten."},
  {title: "Daran denken, dass Tools außerhalb des Routings liegen", body: "Die ZDR-Durchsetzung gilt nur für das Inferenz-Routing. Plugins und Server-Tools wie Web Search können auf Drittdiensten mit eigener Aufbewahrung laufen. Bei erzwungenem ZDR wird die Firecrawl-Engine abgelehnt."},
  {title: "Verified ZDR für regulierte Daten einschalten", body: "Verified ZDR beschränkt das Routing auf Endpunkte mit Audit- oder Anbieterbewertungs-Badge (127 Modelle am ersten Tag). Rechne mit einem kleineren Modellpool."}
]} />

<PromptCard title="ZDR-Untergrenze je Anfrage bei OpenRouter">{`{
  "model": "<provider>/<model-slug>",
  "messages": [{ "role": "user", "content": "..." }],
  "provider": { "zdr": true }
}`}</PromptCard>

### Was das Verified-ZDR-Audit tatsächlich prüft

Das Audit-Design ist der Teil, den man am ehesten übernehmen sollte, selbst wenn du OpenRouter nie nutzt. Es geht von einer
unbequemen Beobachtung aus: Ein Anbieter kann ZDR **in gutem Glauben attestieren und trotzdem versehentlich
Daten behalten**, durch ein eingeschaltetes Zugriffsprotokoll, einen Debug-Modus, einen Crash-Dump, einen Cache ohne
Ablauf oder gespiegelten Datenverkehr. Deshalb macht der Auditor Folgendes:

- Er verfolgt jede Anfrage vom Edge über Load Balancer, Gateways und Proxys bis zur Inferenz-
  Engine und hält fest, wo Inhalte im Klartext sichtbar sind;
- er prüft den Quellcode auf jeden Weg, auf dem Inhalte oder **abgeleitete Daten** den Speicher verlassen könnten, einschließlich Logs,
  Exception-Tracker, Core-Dumps, Metrik-Labels, Queues sowie Hashes, Embeddings oder Token-Zahlen,
  die sich auf Inhalte zurückführen ließen;
- er gleicht die ausgerollte Konfiguration mit dem Code per Cloud-Lesezugriff ab, einschließlich Log-Aufbewahrung,
  Speicher-Lifecycle-Regeln, Swap und Speicher-Snapshots;
- wo vereinbart, schickt er **Canary-Werte** durch das System und sucht danach nach ihnen.

Anbieter bezahlen den Auditor direkt, daher lässt sich der Status nicht bei OpenRouter kaufen. Auditoren müssen jede bezahlte Beziehung zum Anbieter
in den vorherigen 24 Monaten offenlegen, und der vollständige Bericht geht gleichzeitig an OpenRouter, wenn er an den Anbieter
geht. **Modal** ist der erste Anbieter, der den Audit-Pfad durchlaufen hat.

Zwei Einschränkungen. Erstens ist ein Audit eine Momentaufnahme, weshalb es sich jedes Quartal wiederholt und durch
fortlaufende Canary-Tests gestützt wird. Zweitens unterscheiden sich die Definitionen weiterhin. OpenRouter zählt das Prompt-Caching im Arbeitsspeicher
nicht als Aufbewahrung, während Googles *Durable* Cache abgeleitete KV-Daten at rest schreibt. Ob
ein Endpunkt mit Cache *deine* Definition erfüllt, ist eine Frage an diesen Anbieter, nicht etwas, das man
aus einem Badge ableiten sollte. (Dieser letzte Punkt ist unsere Schlussfolgerung aus dem Vergleich der beiden Dokumente.)

## Ein Fünf-Minuten-ZDR-Audit für deinen eigenen Stack

<PromptCard title="Audit-Prompt: meine tatsächliche Datenaufbewahrung abbilden">{`You are auditing the data retention of an AI integration. For each call site in this codebase:
1. Name the provider, the platform (direct API, Bedrock, Vertex, Foundry, OpenRouter) and the endpoint.
2. List every feature used on that call: batch, files, code execution / hosted containers,
   server-side conversation state, MCP connector, web search or fetch (and the tool version),
   structured outputs, background mode, grounding, caching settings.
3. Flag any feature that is NOT eligible for zero data retention on that platform, and any
   sensitive values placed in JSON schemas.
4. Flag places where the same model is reached through two platforms with different retention.
Output a table: call site | platform | feature | ZDR eligible? | what is kept | fix.
Do not assume a 200 OK means the feature is covered.`}</PromptCard>

<Quiz questions={[
  {
    q: "Deine Anthropic-Organisation hat Legacy ZDR. Ein Entwickler fügt die Batch API hinzu, um Kosten zu sparen, und jede Anfrage ist erfolgreich. Was ist mit den Daten passiert?",
    options: ["Die API hätte Batches unter ZDR abgelehnt, also hat sich nichts geändert", "Batch liegt außerhalb von ZDR: Diese Jobs folgen der 29-tägigen Batch-Aufbewahrungsrichtlinie", "Batch erbt ZDR, weil es das Messages-Format nutzt", "Nur Metadaten werden aufbewahrt"],
    answer: 1,
    explain: "Anthropic führt die Batch API als nicht ZDR-berechtigt (29 Tage Aufbewahrung) und warnt davor, sich darauf zu verlassen, dass die API nicht berechtigte Funktionen blockiert. Eine erfolgreiche Anfrage ist kein Beweis für Abdeckung."
  },
  {
    q: "Du bist in einer ZDR-Organisation auf web_search_20260209 umgestiegen. Was brauchst du, um ZDR-berechtigt zu bleiben?",
    options: ["Nichts, Web Search ist immer berechtigt", "Setze \"allowed_callers\": [\"direct\"] am Tool, um das dynamische Filtern abzuschalten", "Auf die Batch API wechseln", "HIPAA-Readiness aktivieren"],
    answer: 1,
    explain: "Die Web-Search- und Web-Fetch-Versionen ab 20260209 sind wegen des dynamischen Filterns standardmäßig nicht ZDR-berechtigt. allowed_callers: [\"direct\"] schaltet das ab."
  },
  {
    q: "Auf einem Self-Serve-OpenRouter-Konto sendest du provider.zdr: true und hast die Safety-Retention-Einstellung nie geändert. Welche Endpunkte dürfen die Anfrage bedienen?",
    options: ["Nur Verified-ZDR-Endpunkte", "Nur ZDR-Endpunkte", "ZDR-Endpunkte plus Safety-Retention-Endpunkte", "Jeder Endpunkt, der nicht trainiert"],
    answer: 2,
    explain: "Wenn du nie wählst, erlauben Self-Serve-Konten Safety Retention, und Enterprise-Konten setzen standardmäßig auf ZDR only. Wähle ZDR only ausdrücklich, um sie auszuschließen."
  },
  {
    q: "Du rufst ein OpenAI-Flaggschiffmodell über Vertex auf und setzt store: false. Ist das ZDR?",
    options: ["Ja, store: false ist der ZDR-Schalter", "Nur wenn deine direkte OpenAI-Organisation ZDR hat", "Nein: Google sagt, store: false aktiviert dort kein ZDR, und ZDR muss für jedes Google-Cloud-Projekt freigegeben werden", "Ja, weil Google Partnermodelle nie protokolliert"],
    answer: 2,
    explain: "Advanced-AI-Modelle auf Vertex werden standardmäßig bis zu 30 Tage protokolliert. ZDR-Freigaben der direkten API gehen nicht mit über, und store: false ändert daran nichts."
  },
  {
    q: "Welche Vertex-Funktion speichert Daten, ohne dass sich die Speicherung abschalten lässt?",
    options: ["Implizites Caching im Arbeitsspeicher", "Grounding mit Google Search (abgeleitete Anfragen bis zu 3 Tage)", "Session Resumption", "Request-Response-Logging"],
    answer: 1,
    explain: "Google sagt, die Logs des Search-Groundings ließen sich nicht deaktivieren, und verweist für ZDR auf Web Grounding for Enterprise. Caching lässt sich abschalten, und Session Resumption sowie Request-Response-Logging sind standardmäßig aus."
  }
]} />

<Flashcards title="ZDR-Vokabular" cards={[
  {front: "Modified Abuse Monitoring (OpenAI)", back: "Hält deine Inhalte auf allen Endpunkten aus den Missbrauchs-Logs heraus, während die komplette Plattform weiterläuft. Anders als ZDR erzwingt es store=false nicht."},
  {front: "Safety Retention (OpenRouter)", back: "Prompts und Antworten dürfen, markiert oder nicht, nur zur Missbrauchsprävention und nie für Training behalten werden. Auf Self-Serve-Konten unter zdr=true erlaubt, solange du nicht ZDR only wählst."},
  {front: "Verified ZDR", back: "OpenRouter-Stufe seit dem 21. Dez. 2026: Standard ZDR plus ein vierteljährliches unabhängiges Audit von Code und Infrastruktur (oder eine Stripe-Anbieterbewertung für große Clouds und Labore)."},
  {front: "EFS ZDR (Anthropic)", back: "Enterprise Frontier Safeguards: Anthropic speichert die Daten nicht, und versiegelte Sicherheitsdaten gehen in kundeneigenen Speicher. Weg zu einigen Covered Models ohne Aufbewahrung durch Anthropic. Beta."},
  {front: "Covered Models", back: "Anthropic-Modelle, die 30 Tage Aufbewahrung brauchen, sofern die Organisation sich nicht für ZDR qualifiziert: Fable und Mythos 5.x sowie Opus 5.6."},
  {front: "Durable Caching (Vertex)", back: "Stufe des impliziten Caches, die abgeleitete KV-Daten at rest schreibt, wenn der Arbeitsspeicher voll ist, innerhalb von 24 h gelöscht. Standardmäßig an, je Projekt abschaltbar."}
]} />

<Callout type="takeaways" items={[
  "ZDR gilt je Funktion, je Organisation oder Projekt und je Plattform. Der einfache Inferenzaufruf ist abgedeckt, zustandsbehaftete Funktionen in der Regel nicht, und sie liefern keinen Fehler",
  "Prüfe bei Anthropic die Tool-Version: Die Web-Search- und Fetch-Tools 20260209 brauchen allowed_callers: [\"direct\"], um unter ZDR zu bleiben. Halte sensible Werte aus JSON-Schemas heraus",
  "Bei OpenAI erzwingt ZDR store=false, aber zustandsbehaftete Endpunkte, markierte Bilder und kurzlebiger Hintergrund- oder Cache-Zustand bleiben",
  "Bei Vertex speichern Search- und Maps-Grounding Daten ohne Opt-out, und Durable Caching schreibt standardmäßig at rest. ZDR der direkten API geht nicht mit über",
  "Wähle bei OpenRouter ausdrücklich ZDR only. Verified ZDR ist das erste öffentliche, wiederkehrende Audit, ob ein ZDR-Versprechen zum tatsächlichen Verhalten der Systeme passt",
]} />

## Quellen und weiterführende Lektüre

- [Anthropic — API and data retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention): Legacy ZDR, EFS ZDR, HIPAA-Readiness, die Tabelle zur Funktionsberechtigung, Covered Models und die Ausnahme beim dynamischen Filtern von Web Search und Fetch
- [Anthropic — Enterprise Frontier Safeguards overview](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview): kundeneigener Speicher für versiegelte Sicherheitsdaten
- [OpenAI — Data controls in the OpenAI platform](https://developers.openai.com/api/docs/guides/your-data): ZDR vs. Modified Abuse Monitoring, die Aufbewahrungstabelle je Endpunkt, CSAM-Bildausnahme, Hintergrundmodus und Cache-Zustand
- [Google Cloud — Vertex AI and zero data retention](https://cloud.google.com/vertex-ai/generative-ai/docs/vertex-ai-zero-data-retention): Grounding-Speicherung, Kontrollen für implizites und Durable Caching, ZDR für Partnermodelle von Claude und OpenAI
- [OpenRouter — Zero Data Retention docs](https://openrouter.ai/docs/guides/features/zdr): Datenrichtlinien-Stufen, Safety-Retention-Standardwerte, Durchsetzung je Modellgruppe und je Anfrage, Haltung zum Caching, BYOK und private Endpunkte
- [OpenRouter — Introducing Verified ZDR (21 Dec 2026)](https://openrouter.ai/blog/announcements/verified-zdr/): das Audit-Programm, die ZDR-Definition, gegen die Auditoren testen, und die Qualifikationspfade

## Weiter

- [Wer liest deine KI-Chats: Sicherheitsprüfung und Eskalation](/docs/security/who-reads-your-ai-chats-safety-review-escalation): die andere Hälfte von ZDR, wohin markierte Inhalte gehen und warum die Klassifizierung weiterläuft
- [KI-Gateways: LiteLLM, OpenRouter, Portkey, Vercel](/docs/models/ai-gateways-litellm-openrouter-portkey): wo die ZDR-Durchsetzung auf Routing-Ebene in einen Multi-Provider-Stack passt
- [Serverseitiger Konversationszustand bei allen Anbietern](/docs/models/server-side-conversation-state): die zustandsbehafteten Funktionen, die der häufigste Weg aus ZDR heraus sind

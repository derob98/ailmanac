# Computer-Use-Agents im Vergleich

> Source: https://derob98.github.io/ailmanac/de/docs/models/computer-use-agents · AILmanac (CC BY 4.0) · last verified 2026-11-30

Claude, GPT und Gemini können jetzt alle einen Bildschirm steuern – aber jeder legt einen anderen Aktionsraum, Koordinaten-Vertrag und Sicherheits-Gate offen. Was tatsächlich bricht und wie du eine Schleife baust, die es übersteht.

<LevelBadge level="advanced" />

Jedes große Labor liefert nun ein Modell aus, das einen Bildschirm ansehen und darauf klicken kann. Anthropics Computer-Use-Tool, OpenAIs `computer`-Tool und Googles `computer_use`-Tool lösen alle dieselbe Art von Problem – einen Screenshot machen, eine Aktion entscheiden, sie ausführen, wieder einen Screenshot machen – und alle drei sind *auf Protokoll-Ebene untereinander inkompatibel, auf eine Weise, die nicht offensichtlich ist, bis deine Klicks 40 Pixel daneben landen*.

Diese Seite ist der Leitfaden auf Harness-Ebene, nicht das Ranking. Das Ranking ändert sich monatlich; die untenstehenden Fehlermodi sind seit dem ersten Preview dieselben.

:::caution[Passende Lektüre zur Sicherheit]
Wenn der Bildschirm, den ein Agent steuert, ein *Browser* ist, landet der Agent zudem oberhalb einer Grenze, auf die sich das Web seit 30 Jahren verlässt – siehe [Agentische Browser brechen die Same-Origin-Policy](/docs/security/agentic-browsers-same-origin) mit den Befunden der UW zu Atlas, Comet, Gemini in Chrome und Claude for Chrome.
:::

:::tip[Verwandtes Muster]
Bei der *Shared-Login*-Variante – ein Agent, der über [ego lite](/docs/models/browser-agents-shared-login) und dessen ego-browser-Skill eine echte Chromium-Sitzung mit deinen geerbten Cookies steuert – schrumpft die obige Schleife zu einem Modell mit einem JavaScript pro Turn, und die Sicherheitslage kehrt sich um (der Agent hat per Design deine Berechtigungen).
:::

<Callout type="objectives" items={[
  "Die Agent-Schleife verstehen, die alle drei Anbieter teilen – und die drei Stellen, an denen sie divergieren",
  "Den Koordinatenfehler beheben, an dem die meisten ersten Versuche scheitern (Retina, Herunterskalieren und Bildgrößenlimits)",
  "Das Sicherheits-Gate jedes Anbieters kennen, denn es ist Teil des Protokolls, kein optionaler Zusatz",
  "OSWorld ehrlich lesen: was die menschliche Baseline tatsächlich bedeutet",
  "Reasoning-Effort richtig wählen – die günstigste Einstellung ist nicht die, die du erraten würdest",
]} />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool">
Modellnamen, Beta-Header, Pixellimits und Benchmark-Werte ändern sich in diesem Bereich schnell. Anthropics `computer_toolset_20260801` braucht keinen Beta-Header, während die früheren Tool-Versionen `computer_2025…` noch Beta sind. Die *Mechanik* unten ist beständig; prüfe jede konkrete Zahl, jeden Header und jede Modell-ID vor dem Release anhand der unter Quellen verlinkten Anbieterdokumentation.
</VerifyNote>

## Die Schleife, die alle teilen

Nimm das Branding weg, und alle drei sind derselbe Zustandsautomat:

<Steps items={[
  {title: "Sende die Aufgabe plus einen Screenshot", body: "Das Modell erhält deine Anweisung und ein Bild des aktuellen Bildschirms. Manche Anbieter wollen zusätzlich die aktuelle URL oder eine kurze Historie der letzten Aktionen."},
  {title: "Das Modell gibt eine Aktion zurück, kein Ergebnis", body: "Klick bei (x, y). Tippe dies. Scrolle hier. Es ist eine Aufforderung an deinen Code, etwas zu tun – das Modell kann die Maschine selbst nicht berühren."},
  {title: "Dein Harness führt sie aus", body: "Das gehört dir. Anthropic sagt es klar: Deine Anwendung muss das Tool ausführen; Claude kann es nicht direkt ausführen. Du implementierst die Screenshot-Erfassung, die Maus, die Tastatur."},
  {title: "Erneut screenshotten, zurückspeisen", body: "Der neue Bildschirm geht als Tool-Ergebnis zurück. Das Modell sieht die Konsequenz seiner eigenen Aktion – das ist das gesamte Feedback-Signal."},
  {title: "Wiederholen, bis keine Aktion mehr zurückkommt", body: "Beendigung ist das Ausbleiben einer weiteren Aktionsanforderung, kein „fertig“-Flag. Deine Schleife braucht eine eigene Schrittobergrenze und Stall-Erkennung."},
]} />

Die Konsequenz, die Menschen übersehen: **Die einzige Wahrnehmung des Modells von der Welt ist das Bild, das du ihm sendest.** Jedes Versagen unten ist eigentlich ein Versagen dieses Bildes oder des Koordinatenraums, den es impliziert.

## Wo die drei divergieren

Die Divergenz ist nicht „welches ist schlauer“. Es ist der *Vertrag*.

| | Anthropic (Claude) | OpenAI (GPT) | Google (Gemini) |
|---|---|---|---|
| **Aktionsraum** | 17 Desktop-Primitive, jedes ein eigenes Member-Tool von `computer_toolset_20260801`: `screenshot`, `zoom`, `left_click`, `left_click_drag`, `type`, `key`, `scroll`, `hold_key`, `wait`… | Strukturierte UI-Aktionen: `click`, `double_click`, `scroll`, `type`, `keypress`, `drag`, `move`, `wait`, `screenshot` | Ein Satz pro Umgebung: Browser ergänzt `navigate`, `go_back`, `go_forward`; Mobil ergänzt `open_app`, `list_apps`, `long_press`; Desktop sind Maus- und Tastaturbefehle auf Betriebssystemebene |
| **Koordinaten** | Pixel des Screenshots, den du zurückgegeben hast. Das Toolset nimmt keine Display-Maße entgegen | Pixel; wenn du den Screenshot verkleinerst, rechnest du die Koordinaten zurück | **Auf ein 1000×1000-Raster normalisiert** (0–999 je Achse), unabhängig von der Bildschirmgröße. Jede Aktion trägt außerdem ein Feld `intent` |
| **Schleifen-Verdrahtung** | Oft mehrere `tool_use`-Blöcke pro Turn; der Reihe nach ausführen, **jeden** beantworten, `toolset_name` zurückgeben | `computer_call` mit geordnetem `actions`-Array → `computer_call_output` mit Schlüssel `call_id`; `previous_response_id` trägt den Verlauf, du sendest ihn nicht erneut | Funktionsaufruf → `function_result` mit frischem Screenshot |
| **Sicherheitsschranke** | Injection-Klassifikatoren prüfen automatisch, was das Tool zurückliefert | `pending_safety_checks`, die du ausdrücklich bestätigen musst | `safety_decision` mit Richtlinienkategorien |
| **Stärke** | Allgemeine Desktop-Steuerung auf Betriebssystemebene | Desktop und Browser, plus ein Weg über Codeausführung | Browser, Android-Mobilgeräte und Desktop, pro Request gewählt |

Die Zeile zum Aktionsraum entscheidet über die Architektur. Googles Browser- und Mobil-Sätze sind **semantisch** – `go_back` ist ein Konzept, das das Modell benennen kann. Anthropics Computer Use ist **mechanisch** – zurückgehen heißt, das Modell muss den Zurück-Button finden und anklicken oder die richtige Tastenkombination drücken. Semantische Aktionen gibt es nur, wo die Umgebung sie definiert; mechanische Primitive funktionieren überall. (Für Arbeit, die innerhalb von Webseiten bleibt, verweist Anthropic inzwischen auf ein separates [Browser-Use-Tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool), dessen Member direkt auf der Seite agieren.)

Also: Einen Computer-Use-Agent zwischen Anbietern zu portieren ist **kein** Modelltausch. Es ist das Neuschreiben des Action-Executors im Harness. Kalkuliere entsprechend. (Dieselbe Lektion wie [Coding-Agent-CLIs im Vergleich](/docs/models/coding-agent-clis-compared): das Harness, nicht das Modell, ist das, mit dem du tatsächlich verheiratet bist.)

## Der Koordinaten-Bug, der deine erste Woche frisst

Das ist die einzelne wertvollste Sache auf dieser Seite, denn fast jeder trifft darauf, und das Symptom sieht aus wie „das Modell ist schlecht im Klicken“.

**Es ist nicht schlecht im Klicken. Dein Bild und dein Koordinatenraum widersprechen sich.**

Drei unabhängige Ursachen, die sich stapeln:

### 1. Retina / HiDPI verdoppelt dein Bild

macOS-Retina-Displays erfassen Screenshots mit einem Device-Pixel-Ratio von 2 – das Bild ist *doppelt* so hoch aufgelöst wie die logischen Bildschirmkoordinaten. Sende es roh, und das Modell überlegt zu einem 2880 Pixel breiten Bild, während dein Klick-Executor in 1440 Pixel breiten logischen Punkten denkt. Jeder Klick landet bei etwa der halben beabsichtigten Position, konsistent, in eine Richtung.

Fix: Vor dem Senden um 2 herunterskalieren, **oder** die vom Modell zurückgegebenen Koordinaten halbieren. Nicht beides.

### 2. Übergroße Bilder: beim neuen Toolset abgelehnt, anderswo stillschweigend verkleinert

Modelle haben Bildgrößenlimits – und sie unterscheiden sich *auch zwischen Modellen desselben Labors*. Claude Opus 4.7 und neuere Modelle, einschließlich aller, die `computer_toolset_20260801` unterstützen, akzeptieren bis zu **2.576 Pixel** an der langen Kante *und* insgesamt **4.784 visuelle Tokens** (`⌈width / 28⌉ × ⌈height / 28⌉`, rund 3,75 Megapixel). Ältere Claude-Modelle akzeptieren **1.568 Pixel** und rund 1,15 Megapixel. Prüfe beide Limits: Ein Screenshot kann den Test der langen Kante bestehen und trotzdem die Token-Summe überschreiten.

Was oberhalb des Limits passiert, hängt jetzt vom Tool ab:

- **`computer_toolset_20260801` scheitert laut.** Die API verkleinert nicht für dich; ein übergroßer Screenshot oder ein übergroßes Zoom-Bild wird mit einem Validierungsfehler abgelehnt.
- **Anderswo ist die Falle lautlos.** Gewöhnliche Bildeingaben werden **für dich verkleinert**, worauf sich ältere Computer-Tool-Integrationen verlassen haben. Das Modell liefert dann Koordinaten im Raum des Bildes, das *es* gesehen hat, und du erfährst den Skalierungsfaktor nie. OpenAI dokumentiert dieselbe Gefahr: Selbst `detail: "original"` kann Bilder verkleinern, die die Limits des Modells überschreiten.

So oder so ist die Lösung dieselbe: **Skaliere immer clientseitig**, merke dir den Faktor und rechne die zurückgegebenen Koordinaten selbst wieder hoch. Nur die älteren Claude-Tool-Versionen wollen zusätzlich `display_width_px`/`display_height_px` auf die tatsächlich gesendeten Maße gesetzt – das Toolset **lehnt** diese Felder **ab**.

### 3. Detail-Einstellungen und Seitenverhältnis

Beim Tool von OpenAI solltest du für Screenshots `detail: "original"` bevorzugen: Laut OpenAI bleibt so die Auflösung erhalten und die Klickgenauigkeit steigt, auf Kosten von mehr Eingabe-Tokens. Bei Gemini nicht das Umrechnen vergessen: `x / 1000 * screen_width`. Und wenn du ohne Beibehaltung des Seitenverhältnisses skalierst, landen Klicks in der richtigen *Region* und verfehlen das *Ziel*.

<PromptCard title="Koordinaten-Skalierung – die Form des Fixes">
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

### Symptom → Ursache Spickzettel

| Symptom | Fast sicher |
|---|---|
| Klicks durchgehend in eine Richtung versetzt | Koordinaten aus dem Pixelraum des Screenshots werden unskaliert auf ein Display anderer Größe angewendet |
| Klicks landen im richtigen Bereich, verfehlen aber kleine Ziele | Detail durch Downscaling verloren oder Seitenverhältnis beim Resize verzerrt |
| Genauigkeit überall schlecht | Auflösung zu *niedrig* – probiere 1280x720 als Untergrenze |
| Modell liest winzigen Text falsch (Tab-Titel, Dateinamen, Zeilennummern) | Es muss zoomen, und du hast `zoom` deaktiviert oder nicht implementiert |

**Empfehlungen zur Auflösung, von den Anbietern selbst:** Anthropic schlägt 1024x768 oder 1280x720 für den allgemeinen Desktop vor, 1280x800 oder 1366x768 für Web-Apps, und sagt ausdrücklich, man solle nicht über 1920x1080 gehen. Die aktuellen Beispiele von OpenAI nutzen einen Viewport von 1440x900. Größer ist *nicht* besser – du bezahlst Tokens für Pixel und wirfst die Details beim Herunterskalieren wieder weg.

### Die Zoom-Notluke

In `computer_toolset_20260801` ist `zoom` eines der 17 Member und **standardmäßig aktiv**: Implementiere es oder halte es mit `"configs": {"zoom": {"enabled": false}}` zurück. (Im älteren `computer_20251124` war es aus, bis du `enable_zoom: true` gesetzt hast.) Ist es aktiv, zoomt Claude in einen Bereich, wenn es kleinen Text lesen muss, der in der Grundauflösung des Screenshots nicht lesbar ist: Dateinamen in der Seitenleiste, Tab-Titel, Text in der Statusleiste, Zeilennummern, Button-Beschriftungen.

Nicht offensichtliche Betriebs-Notiz: Wenn Claude *nicht* zoomt, wenn du es erwartest, ist der Fix meist, nach **einer spezifischen Region oder einem Element** zu fragen, statt nach dem Bildschirm als Ganzem.

### Umstieg von `computer_20251124`

Claude Fable 5.2, Mythos 5.2, Opus 5.5, Sonnet 5.5 und Haiku 5.5 nutzen Computer Use über `{"type": "computer_toolset_20260801"}` und geben für Tool-Versionen, die sie nicht akzeptieren, einen **400** zurück, etwa für `computer_20251124` in der Claude API. (Auf Amazon Bedrock akzeptieren diese Modelle es noch.) In der Gegenrichtung unterstützen Opus 4.7, Opus 4.6 und Sonnet 4.6 *nur* `computer_20251124`, hinter dem Beta-Header `computer-use-2025-11-24`. Den Typ-String zu ändern reicht nicht:

<Steps items={[
  {title: "Alte Felder entfernen", body: "Streiche den Beta-Header und lösche name, display_width_px, display_height_px, display_number und enable_zoom aus dem tools-Eintrag. Das Toolset lehnt jedes dieser Felder ab."},
  {title: "Nach name plus toolset_name verteilen", body: "Es gibt kein input.action mehr. Die Aktion ist der name des tool_use-Blocks, und der Block trägt toolset_name: computer. Gib diesen toolset_name in jedem tool_result zurück."},
  {title: "Batches verarbeiten", body: "Claude liefert oft mehrere Aktionen in einem Turn. Führe sie der Reihe nach aus und stoppe beim ersten Fehler. Jeder Block braucht ein Ergebnis: Beantworte die übersprungenen mit is_error true und genau 'Not executed: an earlier computer action in this turn failed.' Bleibt einer unbeantwortet, schlägt der Request fehl. Wenn du noch keine Batches ausführen kannst, setze disable_parallel_tool_use in tool_choice."},
  {title: "Vor jedem Block bestätigen, nicht pro Turn", body: "Ein Batch kann eine mehrstufige Aktion innerhalb eines einzigen Turns abschließen. Wenn ein Mensch folgenreiche Aktionen freigibt, prüfe vor der Ausführung jedes Blocks."},
  {title: "repeat bei key beachten", body: "Das Member key nimmt ein optionales repeat von 1 bis 100. Ein Handler, der unbekannte Felder ignoriert, drückt die Taste nur einmal."},
  {title: "Alte Screenshots nicht mehr ausdünnen", body: "Bei Fable 5.2, Fable 5.1, Mythos 5.2, Mythos 5.1, Opus 5.5, Sonnet 5.5 und Haiku 5.5 macht das Entfernen eines früheren Screenshots jeden späteren Thinking-Block im Verlauf ungültig. Ab mehr als 20 Bildern pro Request gilt für alle ein strengeres Limit je Bild, also verkleinere stärker, statt auszudünnen."},
]} />

## Sicherheits-Gates sind Teil des Protokolls

Behandle das nicht als Anbau. In allen drei APIs verändert der Sicherheitsmechanismus die Form deiner Schleife.

**Anthropic** hat das Modell darauf trainiert, Prompt-Injection zu widerstehen, *und* lässt automatisch Klassifikatoren über deine Prompts laufen, sobald die Computer-Use-Tools im Spiel sind. Erkennt ein Klassifikator eine wahrscheinliche Injection **in dem, was das Tool zurückliefert, etwa in einem Screenshot**, lenkt er das Modell dahin, vor dem Handeln zu prüfen, ob die Anweisung wirklich vom Nutzer kam. Das ist großartig, wenn ein Mensch dabei ist, und passt schlecht zu einer unbeaufsichtigten Pipeline – weshalb es ein Opt-out gibt, für das man den Support kontaktieren muss.

**OpenAI** legt `pending_safety_checks` offen, die dein Code explizit bestätigen muss (`acknowledged_safety_checks`), bevor die Schleife fortfährt. Das Gate liegt in deinen Händen, und es zu überspringen ist eine Entscheidung, die du im Code triffst.

**Google** liefert eine `safety_decision` – erlaubt, `require_confirmation` oder blockiert –, gesteuert von Richtlinienkategorien wie `FINANCIAL_TRANSACTIONS`, `COMMUNICATION_TOOL`, `ACCOUNT_CREATION`, `SENSITIVE_DATA_MODIFICATION` und `LEGAL_TERMS_AND_AGREEMENTS`. Manche Kategorien kannst du überschreiben, aber Google warnt, dass das Modell trotzdem nachfragen kann – behandle die Entscheidung also immer. Eine Prüfung der Screenshots auf Prompt-Injection ist als Opt-in verfügbar.

Die Bedrohung ist real und spezifisch: **Ein Screenshot ist nicht vertrauenswürdige Eingabe.** Text, der auf einer Webseite, in einem Bild, in einem PDF gerendert wird, das der Agent öffnete – all das erreicht das Modell über denselben Kanal wie deine Anweisungen. Anthropics eigene Dokumentation merkt an, dass Claude unter manchen Umständen Anweisungen befolgt, die in Inhalten gefunden werden, auch wenn sie deinen widersprechen. Die Gegenmaßnahme jedes Anbieters konvergiert auf dieselben drei Regeln: die Umgebung isolieren, einen Menschen bei Aktionen mit hoher Wirkung dazwischenhalten und alles auf dem Bildschirm als feindlich behandeln.

Wenn der Agent sich anmelden muss, steigt dieses Risiko stark – Zugangsdaten plus injizierbarer Inhalt ist die schlimmste Kombination in diesem Bereich. Siehe [Lokale und hybride Agents absichern](/docs/models/securing-local-and-hybrid-agents) und [Prompt Injection](/docs/security/prompt-injection) für das Verteidigungs-Playbook.

## OSWorld ehrlich lesen

**OSWorld** ist der geteilte Maßstab, und er ist ein guter, weil er schwer zu fälschen ist: Er wirft einen Agent in ein echtes OS mit echten Anwendungen und bewertet mit **ausführungsbasierter** Verifikation – ein Skript prüft, ob die Datei tatsächlich gespeichert wurde, nicht, ob der Agent es behauptete. Der Benchmark umfasst **369 Aufgaben** (361 im Standard-Bewertungssatz, da eine Handvoll Google-Drive-Aufgaben manuelles Setup braucht) und liefert **134 ausführungsbasierte Bewertungsfunktionen**. OSWorld-Verified ist die bereinigte Revision, mit von der Community gemeldeten kaputten Beispielen behoben und der Bewertungszeit auf etwa eine Stunde auf AWS reduziert.

Zwei Zahlen, die man zusammen halten sollte:

- **Die menschliche Baseline liegt bei ~72,4 %.** Nicht 100 %. Diese Aufgaben sind wirklich fummelig, und Menschen verhauen sie auch.
- **Als OSWorld startete, erzielte das beste Modell 12,24 %.**

Frontier-Agents melden nun Ergebnisse in den 70ern und darüber – was bedeutet, dass die Schlagzeile „Agents haben bei Computer-Use menschliches Niveau erreicht“ *arithmetisch verteidigbar und praktisch irreführend* ist. Ein Benchmark-Ergebnis ist ein **Modell + Harness + Scaffold**-Resultat, genau wie ein Coding-Benchmark (siehe [Die Fähigkeits-Zuverlässigkeits-Lücke](/docs/frontiers/the-capability-reliability-gap)). Dein Harness ist nicht ihr Harness. Und eine Erfolgsrate von 75 % bei Einzelaufgaben kumuliert brutal: Ein achtstufiger Workflow, bei dem jeder Schritt zu 95 % zuverlässig ist, gelingt etwa 66 % der Zeit.

Behandle OSWorld als Beleg dafür, dass die *Fähigkeit* existiert, und deinen eigenen Eval-Satz als einzigen Beleg dafür, dass dein *Produkt* funktioniert.

## Das Reasoning-Effort-Ergebnis, das niemand erwartet

Anthropics internes Benchmarking liefert eine Empfehlung, die die übliche Intuition umkehrt. Sie ist nur für die Modelle veröffentlicht, die das ältere Tool `computer_20251124` nutzen – behandle sie bei neueren also als zu testende Hypothese (bei mehreren davon lässt sich das Thinking ohnehin nicht abschalten):

- **Opus 4.7:** `high`-Effort als Standard; auf `low` senken für durchsatzstarke oder kostensensible Workloads.
- **Sonnet 4.6 und Opus 4.6:** `medium` ist das beste Genauigkeits-zu-Kosten-Verhältnis. **Vermeide `max`** – bei UI-Aufgaben fügt es Token-Kosten hinzu, ohne die Genauigkeit zu verbessern.
- Das Kontraintuitive: Bei diesen Modellen nutzt **`low`-Effort *weniger* Output-Tokens als das komplette Deaktivieren des Denkens.** Ein wenig Denken verhindert Fehler, und Fehler kosten dich Wiederholungen – und Wiederholungen kosten weit mehr Tokens als das Denken.

Bei diesen Modellen ist „Thinking abschalten, um Geld zu sparen“ für Computer Use also oft falsch.

Noch ein Haken bei der Modellwahl, wieder unter den `computer_20251124`-Modellen: Mechanische Klickpräzision liegt nicht auf derselben Achse wie Intelligenz. Sonnet 4.6 klickt mechanisch *präziser* als Opus 4.6 und ist robuster, wenn Screenshots stark verkleinert wurden. Opus 4.7 verringert diesen Abstand und hebt das Pixellimit an, sodass von vornherein weniger verkleinert werden muss.

<Flashcards cards={[
  {front: "Warum landen Klicks auf einem Mac bei der halben beabsichtigten Position?", back: "Retina erfasst mit Device-Pixel-Ratio 2 – der Screenshot ist 2x der logische Koordinatenraum. Skaliere das Bild um 2 herunter oder halbiere die zurückgegebenen Koordinaten. Nicht beides."},
  {front: "Warum ist serverseitiges Verkleinern von Bildern eine Falle?", back: "Das Modell liefert Koordinaten im Raum des Bildes, das es gesehen hat, und du erfährst den Skalierungsfaktor nie. computer_toolset_20260801 lehnt übergroße Screenshots inzwischen stattdessen mit einem Validierungsfehler ab. Immer clientseitig skalieren."},
  {front: "Claude-Bildlimits für Computer Use", back: "Opus 4.7 und neuer: 2.576 px an der langen Kante und 4.784 visuelle Tokens. Ältere Modelle: 1.568 px und ~1,15 MP. Mit computer_toolset_20260801 wird alles über dem Limit abgelehnt."},
  {front: "OSWorld menschliche Baseline", back: "~72,4 % – nicht 100 %. Die Aufgaben sind wirklich schwer, und das ursprüngliche beste Modell-Ergebnis war 12,24 %."},
  {front: "Günstigster Reasoning-Effort für Claude Computer Use", back: "Nicht „aus“. Bei Sonnet 4.6 / Opus 4.6 nutzt `low` weniger Output-Tokens als das Deaktivieren des Denkens, weil weniger Fehler weniger Wiederholungen bedeuten. Vermeide `max` bei UI-Aufgaben."},
  {front: "Aktionsraum von Gemini vs. Anthropic", back: "Gemini wählt pro Umgebung einen Satz, mit semantischen Aktionen im Browser (navigate, go_back) und mobil (open_app) und auf 0–999 normalisierten Koordinaten. Claude Computer Use sind mechanische Desktop-Primitive in Screenshot-Pixeln."},
  {front: "safety_decision / pending_safety_checks", back: "Google gibt ein safety_decision zurück (allowed / require_confirmation / blocked) nach Policy-Kategorie; OpenAI gibt pending_safety_checks zurück, die dein Code vor dem Fortfahren bestätigen muss. Das Gate ist in der Schleife, nicht um sie herum."},
]} />

## Ein Harness, das den Kontakt übersteht

<Steps items={[
  {title: "Zuerst sandboxen, immer", body: "Ein Container oder eine VM ohne irgendetwas Wertvolles darin. Jeder Anbieter sagt das und alle meinen es ernst: Der Agent wird irgendwann etwas anklicken, das du nicht beabsichtigt hast."},
  {title: "Den Koordinatenraum festnageln", body: "Aufnehmen, clientseitig auf das Limit deines Modells verkleinern und den Skalierungsfaktor behalten (oder aus Geminis 0–999-Raster umrechnen). Einmal schreiben und nie wieder darüber nachdenken."},
  {title: "Begrenze die Schleife", body: "Beendigung ist „keine weitere Aktion zurückgegeben“ – was nie auslöst, wenn der Agent in einem Modal steckt, das er nicht schließen kann. Füge ein Max-Schritt-Budget und einen Stall-Detektor hinzu (identische Screenshots N-mal in Folge)."},
  {title: "Entscheide deine Sicherheits-Gate-Policy explizit", body: "Mensch-in-der-Schleife oder unbeaufsichtigt mit Opt-out und engerem Wirkungsbereich. Entdecke das nicht zufällig, wenn ein Bestätigungs-Prompt deinen Cron-Job blockiert."},
  {title: "Baue einen Zehn-Aufgaben-Eval, bevor du Feature zwei baust", body: "Ausführungsverifiziert, wie OSWorld es macht: prüfe, dass sich die Welt änderte, nicht dass der Agent es sagte. Das ist die einzige Zahl über dein System, die etwas bedeutet."},
  {title: "Bevorzuge die API vor den Pixeln, wo du kannst", body: "Der zuverlässigste Computer-Use-Agent ist der, der den Computer nicht benutzen muss. Hat das Ziel eine API, einen MCP-Server oder ein CLI, ist dieser Pfad schneller, günstiger und um Größenordnungen zuverlässiger. Bildschirme sind der Rückfall, nicht das Ziel."},
]} />

Dieser letzte Schritt ist der strategische. Computer Use ist der universelle Adapter für Software ohne API – Legacy-Desktop-Apps, Anbieter-Portale, alles hinter einem Login ohne Integrationsgeschichte. Es ist ein großartiger Hack, und es ist immer noch ein Hack. Greif zuerst nach [MCP und echten Tools](/docs/models/claude-mcp-local-tools).

<Quiz questions={[
  {
    q: "Die Klicks deines Computer-Use-Agents sind konsistent in eine Richtung versetzt. Was ist die wahrscheinlichste Ursache?",
    options: [
      "Das Modell ist nicht intelligent genug für UI-Aufgaben",
      "Koordinaten aus dem Pixelraum des Screenshots werden unskaliert auf ein Display anderer Größe angewendet",
      "Die Bildschirmauflösung ist zu hoch für die Anwendung",
      "Du musst Extended Thinking aktivieren"
    ],
    answer: 1,
    explain: "Ein gleichbleibender Versatz in eine Richtung ist die Signatur eines Konflikts zwischen Koordinatenräumen – klassisch eine Retina-2x-Aufnahme oder ein Screenshot, den du skaliert hast, ohne die zurückgegebenen Koordinaten wieder hochzurechnen. Skaliere clientseitig und behalte den Faktor."
  },
  {
    q: "Wo eine API übergroße Screenshots automatisch verkleinert: Warum ist es ein Bug und keine Bequemlichkeit, sich darauf zu verlassen?",
    options: [
      "Es macht den Request langsamer",
      "Es entfernt Farbinformationen, die das Modell braucht",
      "Das Modell gibt Koordinaten im Raum des herunterskalierten Bildes zurück, und du erfährst nie den Skalierungsfaktor, um sie zurückzubilden",
      "Es führt dazu, dass der Request abgelehnt wird"
    ],
    answer: 2,
    explain: "Das Verkleinern passiert serverseitig, dein Code hat also keinen Skalierungsfaktor. Die Koordinaten des Modells sind richtig – für ein Bild, das du nie gesehen hast. Skaliere clientseitig, damit dir der Faktor gehört. (Claudes computer_toolset_20260801 lehnt übergroße Screenshots stattdessen ab.)"
  },
  {
    q: "Für Claude Computer Use auf Sonnet 4.6, welche Reasoning-Effort-Einstellung kostet typischerweise die WENIGSTEN Output-Tokens?",
    options: [
      "Denken komplett deaktiviert",
      "low",
      "max",
      "Sie sind alle identisch in den Kosten"
    ],
    answer: 1,
    explain: "Kontraintuitiv, aber dokumentiert: `low` nutzt weniger Output-Tokens als das Ausschalten des Denkens, weil ein wenig Reasoning Fehler verhindert, und Fehler verursachen Wiederholungen, die weit mehr kosten als das Denken. `max` fügt bei UI-Aufgaben Kosten ohne Genauigkeitsgewinn hinzu."
  },
  {
    q: "Die OSWorld-Menschen-Baseline liegt bei rund 72 %. Was impliziert das über einen Agent, der 75 % erzielt?",
    options: [
      "Der Agent ist übermenschlich und produktionsreif für jede UI-Aufgabe",
      "Der Benchmark ist kaputt und sollte ignoriert werden",
      "Er nahm eine hohe Hürde bei durchschnittlichen Einzelaufgaben – aber das Ergebnis ist ein Modell+Harness-Resultat, und mehrstufige Zuverlässigkeit kumuliert nach unten",
      "Es bedeutet, dass der Agent bei deinem Workflow 75 % der Zeit erfolgreich sein wird"
    ],
    answer: 2,
    explain: "Die Zahl ist real, aber sie ist eine Paarung aus Modell, Harness und Scaffold – kein portables Modell-Ergebnis. Und Erfolg pro Schritt kumuliert: acht Schritte zu je 95 % sind nur ~66 % Ende-zu-Ende. Baue deinen eigenen ausführungsverifizierten Eval."
  },
  {
    q: "Warum gilt ein Screenshot als nicht vertrauenswürdige Eingabe?",
    options: [
      "Screenshots können Malware in der Bildkodierung tragen",
      "Auf dem Bildschirm gerenderter Text erreicht das Modell über denselben Kanal wie deine Anweisungen, sodass Seiteninhalt als injizierte Anweisung wirken kann",
      "Screenshots sind immer zu groß für die API",
      "Das Modell kann Text in Bildern nicht zuverlässig lesen"
    ],
    answer: 1,
    explain: "Das ist Prompt-Injection über Pixel. Anthropics Dokumentation merkt an, dass Claude manchmal Anweisungen befolgt, die in Inhalten gefunden werden, auch wenn sie deinen widersprechen. Daher die automatischen Screenshot-Klassifizierer, Googles safety_decision und OpenAIs pending_safety_checks – das Gate ist ins Protokoll eingebaut."
  }
]} />

## Quellen & weiterführende Literatur

- [Anthropic — Computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) — Member-Tools, Batch-Aktionen, die Migration von `computer_20251124`, Bildlimits, Koordinatenskalierung, Injection-Klassifikatoren.
- [OpenAI — Computer use guide](https://developers.openai.com/api/docs/guides/tools-computer-use) und [Integrationsrezepte](https://developers.openai.com/api/docs/guides/tools-computer-use-integration) — die Schleife `computer_call` / `computer_call_output`, Safety-Checks, Screenshot-Detailstufe.
- [Google — Gemini computer use](https://aistudio.google.com/docs/computer-use) — die Aktionssätze und normalisierten Koordinaten für Browser, Mobil und Desktop; Richtlinienkategorien der `safety_decision`.
- [OSWorld](http://osworld-v1.xlang.ai/) und [xlang-ai/OSWorld](https://github.com/xlang-ai/OSWorld) — der Benchmark, seine ausführungsbasierte Verifikation und die menschliche Baseline.
- [anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts) — die Referenzimplementierung `computer-use-demo` (Container, virtuelles Display, Agentenschleife).
- [openai/openai-cua-sample-app](https://github.com/openai/openai-cua-sample-app) — OpenAIs Referenz-Computer-Use-Harness.
- [browser-use/browser-use](https://github.com/browser-use/browser-use) — ein weit genutztes modell-agnostisches Browser-Agent-Harness, wenn du den Browser-Fall willst, ohne die Schleife selbst zu bauen.


## Als Nächstes

- [Shared-Login-Browser für KI-Agenten: Das ego-lite-Muster](/docs/models/browser-agents-shared-login)
- [Desktop-Agenten ohne Pixel](/docs/models/desktop-agents-accessibility-tree) — eine ganz andere Architektur: den Accessibility-Baum des Betriebssystems lesen statt den Bildschirm, und die obigen Koordinatenfehler gibt es nicht mehr. Behandelt den Ref-Vertrag, die Fail-closed-Auflösung und die Retry-Regel „zugestellt oder nicht zugestellt“, die auch jede Schleife auf dieser Seite braucht

# Claudes Sperre für LLM-Forschung: Was sich mit dem nächsten Opus ändert

> Source: https://derob98.github.io/ailmanac/de/docs/models/claude-llm-research-block-next-opus · AILmanac (CC BY 4.0) · last verified 2026-12-21

Am 18. Dezember 2026 kündigte Anthropic an, dass sein nächstes Opus LLM-Pretraining-Arbeit (Daten, Tokenizer, Architekturen, Optimierer, Skalierung) für alle Nutzer und jede Modellgröße blockiert und dass öffentliche Modelle seit Fable 5.2 darauf trainiert sind, bei der KI-Forschung und -Entwicklung nahe an Opus 5.5 zu bleiben. Was blockiert und was nur verlangsamt wird, warum manche Ablehnungen berechnet werden, wie eine einzige Ablehnung eine Stunde Ihrer Unterhaltung auf ein anderes Modell verlegen kann, worin sich das von der Klausel „keine konkurrierenden Modelle“ unterscheidet, die jeder Anbieter schon hat, und ein Routing-Plan für ML-Teams.

<LevelBadge level="intermediate" />

Am **18. Dezember 2026** veröffentlichte Anthropic [*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research), einen Beitrag von Mitgründer und Responsible Scaling Officer Sam McCandlish. Ab seinem **nächsten Opus-Modell** wird Claude es ablehnen, bei der ersten Stufe des Baus eines großen Sprachmodells zu helfen. Zwei Tage später hatte der Beitrag [817 Punkte auf Hacker News](https://news.ycombinator.com/item?id=50960304). Die Top-Meldung des Tages mit 1.420 Punkten war die [Kündigung eines Claude-Ultra-Abonnenten](https://verne.sh/goodbye-anthropic/) genau deswegen. Mistrals CEO [antwortete](https://twitter.com/arthurmensch/status/2134902728568774739) mit einem Link zum Chinchilla-Skalierungspaper, dessen Mitautor er ist.

Die meiste Berichterstattung bleibt bei der Schlagzeile stehen. Diese Seite behandelt, was Sie zum Planen brauchen: die genaue Grenze, die Hälfte der Richtlinie, die schon in den Gewichten steckt, das API-Verhalten, das Ihre Rechnung und Ihre Logs trifft, und wohin LLM-Forschungsarbeit weiterhin gehen kann.

<Callout type="objectives" items={[
  "Ihre eigene Arbeit mit den fünf von Anthropic genannten Bereichen in blockiert, im Training verlangsamt oder unberührt einteilen",
  "Erklären, warum eine Sperre sichtbar ist, eine Trainingsänderung aber nie, und welche von beiden Fable 5.2 schon betrifft",
  "Die drei API-Verhaltensweisen erkennen, die Teams überraschen: berechnete Ablehnungen, haftendes Routing und verlorenes Thinking",
  "Eine Vertragsklausel („baue keine konkurrierenden Modelle“) von einer Fähigkeitssperre unterscheiden, bei Anthropic, OpenAI und Google",
  "Einen Routing-Plan aufstellen, der ein ML-Team produktiv hält, ohne die Schutzmaßnahme umgehen zu wollen"
]} />

<VerifyNote lastVerified="2026-12-21" source="https://www.anthropic.com/news/expanding-safeguards-ai-research">
Die Sperre ist für ein Modell angekündigt, das noch nicht erschienen ist. Ihr genauer Kategoriename, die Fallback-Ziele und die Rate falsch positiver Treffer sind nicht öffentlich. Die API-Fakten unten beschreiben aktuelle Modelle, nach Anthropics Dokumentation zu Ablehnungen und Fallback, gelesen am 21. Dezember 2026. Prüfen Sie beides erneut, wenn das nächste Opus erscheint.
</VerifyNote>

## Teil 1: Zwei Mechanismen, ein Ziel

Die Ankündigung enthält zwei getrennte Maßnahmen. Sie lassen sich leicht verwechseln und verhalten sich gegensätzlich.

| | **Sperren** | **Trainingsänderungen** |
|---|---|---|
| Beginn | Mit dem nächsten Opus-Modell | Schon aktiv seit Claude Fable 5.2 (November 2026) |
| Funktionsweise | Ein Klassifikator markiert die Anfrage | In die Gewichte eingebaut: Das Modell weiß in diesen Bereichen weniger |
| Für Sie sichtbar? | Ja. Anthropic sagt, jede Sperre wird angezeigt | Nein. Es gibt kein Signal pro Anfrage |
| Kann ein Fallback helfen? | Ja, ein früheres Claude kann die Arbeit fortsetzen | Nein. Nichts löst aus, also fällt auch nichts zurück |
| Betrifft | LLM-Pretraining-Daten, Tokenizer, Modellarchitekturen, Optimierer, Skalierung | Pretraining-Methoden, KI-Architekturen und **Kernels** |

Anthropic nennt für beide ein Ziel: veröffentlichte Modelle sollen bei LLM-Forschung und -Entwicklung nicht viel besser werden als **Claude Opus 5.5**. Opus 5.5 ist damit die erklärte Obergrenze für öffentliche Modelle in diesem einen Bereich, auch wenn sie sich überall sonst weiter verbessern.

Die entscheidende Asymmetrie steckt in den letzten beiden Zeilen. Eine Sperre ist lästig, aber Sie sehen sie und können umrouten. Eine Trainingsänderung ist gar nicht zu sehen. Wirkt Fable 5.2 bei einer Tokenizer- oder Kernel-Aufgabe schwächer, als seine anderen Benchmarks vermuten lassen, ist das das erwartete Ergebnis, kein Bug, und andere Prompts beheben es nicht.

:::note[Warum Kernels von einer Spalte in die andere gewandert sind]
Die System Card von Opus 5.5 nannte Accelerator-Kernel-Arbeit als Beispiel für eine *blockierte* Frontier-LLM-Fähigkeit (siehe [Sabotiert Claude ML-Forschung?](/docs/models/does-claude-sabotage-ml-research)). Der neue Beitrag sagt, die meiste Kernel-Arbeit **wird auf dem nächsten Opus nicht blockiert**. Sie wird stattdessen über das Training verlangsamt, damit benachbarte legitime Arbeit wie GPU-Code für Spiele weiter funktioniert. Kernel-Arbeit wird weniger wahrscheinlich abgelehnt und eher einfach mittelmäßig.
:::

## Teil 2: Wo die Grenze verläuft

Aus dem Beitrag, in unseren eigenen Worten:

- **Auf dem nächsten Opus blockiert.** Arbeit an LLM-Pretraining-Daten, Tokenizern, Modellarchitekturen, Optimierern und Skalierung, **bei jeder Modellgröße**. Ein Spielzeugmodell mit 100 Mio. Parametern ist nicht ausgenommen.
- **Noch nicht blockiert.** Der Großteil der Reinforcement-Learning-Arbeit und der Kernel-Arbeit. Anthropic erwartet, bei künftigen Modellen Sperren hinzuzufügen, *möglicherweise auch für RL*.
- **Nicht im Visier.** Programmieren im Allgemeinen und maschinelles Lernen auf Modellen, die keine LLMs sind: Der Beitrag nennt Finanzmodelle, Empfehlungssysteme und Betrugspräventions-Tools.
- **Trotzdem betroffen.** Anthropic sagt, die Sperren „werden nicht perfekt sein“ und würden manche legitime Forschung markieren, besonders nahe am LLM-Training, und manchmal fachfremde Arbeit. **Eine Rate falsch positiver Treffer wird nicht veröffentlicht.**

Drei Details widersprechen dem, was man gern annimmt:

1. **Standardmäßig gilt sie für alle.** Anthropic nennt zwei Gründe: Es kann oft nicht erkennen, wer eine Anfrage sendet, und ein veröffentlichter Compute Multiplier verbreitet sich binnen Stunden weltweit.
2. **Es ist kein Verifizierungsweg dokumentiert.** Für Cyber- und Bio-Ablehnungen gibt es je ein Verifizierungsprogramm, und die Dokumentation zu den Ablehnungskategorien verlinkt beide. Weder der Beitrag noch die Dokumentation nennen eines für LLM-Forschung. Behandeln Sie jede Behauptung, es gebe eine „Allowlist“, als unbestätigt, bis Anthropic sie dokumentiert.
3. **Anthropics eigene Forschungsmodelle sind ausgenommen.** Der Beitrag sagt das direkt und begründet es: Findet ein internes Modell einen Multiplier, kann Anthropic ihn absichern, prüfen, was damit gebaut wird, und das Tempo drosseln. Die Entdeckungen eines veröffentlichten Modells lassen sich nicht zurückrufen. Ob man dieses Argument überzeugend findet, ist eine andere Frage. Die Asymmetrie ist jedenfalls Absicht und kein Zufall.

<Flashcards cards={[
  {front: "Compute Multiplier (CM)", back: "Eine algorithmische Verbesserung, die dieselbe Fähigkeit mit weniger Chips erreicht. Ein mittlerer könnte den Rechenbedarf halbieren. Sie summieren sich multiplikativ: Drei Halbierungen teilen den Rechenaufwand durch acht."},
  {front: "Sperre (nächstes Opus)", back: "Eine von einem Klassifikator ausgelöste Ablehnung bei LLM-Pretraining-Arbeit. Dem Nutzer angezeigt; die Arbeit kann auf einem früheren Claude weiterlaufen, automatisch in Anthropics Apps und per Opt-in in der API."},
  {front: "Trainingsänderung (seit Fable 5.2)", back: "In die Gewichte eingebaut, sodass sich das Modell bei Pretraining-Methoden, Architekturen und Kernels langsamer verbessert. Nie ausgelöst, nie sichtbar, nie mit Fallback."},
  {front: "Die Opus-5.5-Obergrenze", back: "Anthropics erklärtes Ziel: Veröffentlichte Modelle sollen bei LLM-F&E nicht wesentlich über Claude Opus 5.5 hinauskommen."},
  {front: "frontier_llm", back: "Die bestehende API-Ablehnungskategorie für Anfragen, die helfen könnten, konkurrierende KI-Modelle zu entwickeln. Wird schon vor jeder Ausgabe berechnet. Ob die Sperre des nächsten Opus diesen Wert verwendet, ist nicht bestätigt."},
  {front: "14-tägige Wartefrist", back: "Anthropic sagt, es teste eine Wartezeit, bevor es seine eigenen neuen Frontier-Modelle für Fähigkeitsforschung einsetzt. Es unterstützt Gesetze mit 60–90 Tagen Wartezeit für jeden Entwickler."}
]} />

## Teil 3: Warum Anthropic sagt, dass es das tut

Das Argument beruht auf einer Idee. Chips lassen sich kontrollieren, weil nur wenige Fabriken sie herstellen. **Compute Multiplier sind Ideen.** Sie entstehen aus günstigen Experimenten, wandern über Paper, Leaks, geteilten Code und Jobwechsel und lassen sich nicht zurücknehmen, sobald sie geteilt sind.

Die Zahlen aus dem Beitrag sind wissenswert, weil sie erklären, wie streng die Richtlinie ist:

- Ein mittlerer Multiplier könnte die für eine bestimmte Fähigkeit nötigen Chips **halbieren**, und Multiplier **summieren sich multiplikativ**: Drei Halbierungen bedeuten **ein Achtel** des Rechenaufwands.
- Ein Multiplier, für den menschliche Forscher früher **über ein Jahr** brauchten, könnte ein Frontier-Modell nach Angaben von Anthropic heute in **Stunden** finden.
- US-Labore liegen „selten mehr als sechs bis 12 Monate vorn“ gegenüber den besten chinesischen Modellen, und Anthropic sagt, dieser Vorsprung hänge von Chips *und* Algorithmen ab.

Der Beitrag nennt drei Risiken: die Verbreitung von Modellen ohne Schutzmaßnahmen, eine Selbstverbesserungsschleife, die schneller läuft, als Menschen sie beaufsichtigen können, und das Schrumpfen des Abstands zu China. Ob diese die Kosten rechtfertigen, ist die eigentliche Debatte. Was der Beitrag **nicht** enthält, sind unabhängige Belege dafür, dass die Sperren wirken. Die stützenden Zahlen (Fable 5.2 mindestens so ehrlich wie eine Version ohne die Änderungen und im Rauschen bei Halluzination, allgemeinem Coding und klassischem ML) stammen alle aus Anthropics internen Evaluierungen.

Der Beitrag enthält auch ein Eingeständnis: Die Schutzmaßnahme vom Juni bei Fable 5 schwächte Antworten, **ohne die Nutzer zu informieren**, und McCandlish nennt das heute „die falsche Entscheidung“. Diese Vorgeschichte ist der Grund, warum „jede Sperre wird sichtbar sein“ die Zusage ist, an der man Anthropic messen sollte.

## Teil 4: Eine Vertragsklausel ist keine Fähigkeitssperre

„Claude hilft Ihnen nicht, ein konkurrierendes Modell zu bauen“ ist nicht neu. Jeder große Anbieter verbietet das bereits vertraglich:

| Anbieter | Was die Bedingungen sagen (sinngemäß) | Durchgesetzt durch |
|---|---|---|
| Anthropic | Commercial Terms D.4: Die Dienste nicht nutzen, um ein konkurrierendes Produkt zu bauen, einschließlich des Trainings konkurrierender KI-Modelle | Vertrag, plus die Ablehnungskategorie `frontier_llm` bei aktuellen Modellen |
| OpenAI | Terms of Use: Output nicht nutzen, um Modelle zu entwickeln, die mit OpenAI konkurrieren | Vertrag |
| Google | Gemini-API-Bedingungen: Die Dienste nicht nutzen, um Modelle zu entwickeln, die mit ihnen konkurrieren | Vertrag |

Die Richtlinie vom 18. Dezember geht in zwei Punkten über alle drei hinaus. Erstens geht es um **das Thema, nicht um den Wettbewerber**: Sie blockiert Pretraining-Forschung, egal wer sie betreibt und was er damit vorhat, auch eine Wissenschaftlerin, die ein kleines Modell trainiert. Zweitens hat sie eine **Fähigkeitsseite**: Durch die Trainingsänderungen kann das Modell schlechter helfen, und das hat nichts damit zu tun, was Sie tun dürfen.

Wir haben bis zum 21. Dezember 2026 keine vergleichbare veröffentlichte Richtlinie eines anderen großen Labors für seine veröffentlichten Modelle gefunden (unsere Recherche, keine Aussage einer Quelle). Deshalb spaltete sich die Reaktion genau an diesen Linien. Anbieter offener Gewichte präsentieren sich als der Ort für diese Arbeit (Menschs Antwort endete mit *#lechat #DeClaude*), und Anthropics Beitrag schließt mit der Bitte an jeden Frontier-Entwickler, offenzulegen, wie seine veröffentlichten Modelle die KI-Forschung beschleunigen.

## Teil 5: Die API-Verhaltensweisen, die Sie überraschen werden

Diese Verhaltensweisen sehen Sie schon heute bei aktuellen Modellen mit `frontier_llm`-Ablehnungen. Fable 5.2 und Sonnet 5.5 liefern beide diese Kategorie. Rechnen Sie damit, dass das nächste Opus genauso arbeitet, mit dem Vorbehalt, dass der Kategoriename der neuen Sperre nicht bestätigt ist.

**1. Diese Ablehnung wird berechnet, auch bei null Ausgabe.** Anthropics [Preisseite zu Ablehnungen](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/pricing) unterteilt die Kategorien. Eine Ablehnung vor jeder Ausgabe ist bei `cyber`, `cryptanalysis` und `general_harms` kostenlos, wird aber bei `bio`, `frontier_llm` und `reasoning_extraction` **berechnet**. Ein ML-Team, das einen langen Kontext in eine Sperre laufen lässt, zahlt für die Eingabe und zahlt dann noch einmal für den Wiederholungsversuch auf dem Fallback-Modell.

**2. Eine Ablehnung kann die nächste Stunde umlenken.** Beim [serverseitigen Fallback](/docs/api/server-side-fallbacks) können nach einer Ablehnung „spätere Anfragen in dieser Unterhaltung direkt an das Fallback-Modell gehen“, und zwar für **etwa eine Stunde** (Anthropic nennt das Sticky Routing). Claude Code verhält sich ähnlich: Nach einem markierten Zug bleibt die Sitzung auf dem Fallback-Modell, bis Sie `/model` ausführen. Eine grenzwertige Frage früh in einem langen Agentenlauf kann jeden späteren Schritt auf einem älteren Modell festhalten.

**3. Der Fallback kann das Thinking nicht lesen.** Kein zulässiges Fallback-Modell kann die Thinking-Blöcke des ablehnenden Modells lesen. Die API verwirft sie stillschweigend, ohne Fehler. Der Fallback antwortet ohne die Argumentationskette, die dorthin geführt hat.

Ein paar kleinere Punkte:

- **Haiku 5.5 hat keinen serverseitigen Fallback** und kein Fallback-Guthaben. Eine Ablehnung bleibt dort eine Ablehnung.
- **Das Standard-Routing von Sonnet 5.5** leitet `frontier_llm`-Ablehnungen an Sonnet 5. Die Dokumentation sagt das ausdrücklich.
- **Ablehnungen zählen nicht als Fehler.** Anthropics eigener Rat lautet, Ablehnungen und vom Fallback gelieferte Antworten getrennt zu protokollieren und auf die Differenz zu alarmieren. Sonst kann ein Dashboard voller 200er eine Pipeline verbergen, die leise auf dem Modell des Vorjahres läuft.

<PromptCard title="Protokollieren, welches Modell tatsächlich geantwortet hat (beliebiges SDK, beliebige Sprache)">{`For every Messages API response, record:
- response.model          (the model that answered, not the one you asked for)
- response.stop_reason    ("refusal" means blocked)
- response.stop_details?.category
- any content block with type == "fallback"  -> from.model, to.model, trigger.category

Alert when: share of answers served by a fallback model > X% in an hour,
or any stop_reason == "refusal" with category "frontier_llm" on a job tagged ML.`}</PromptCard>

## Teil 6: Ein Routing-Plan für ML-Teams

Ziel ist, produktiv zu bleiben und für sich selbst sichtbar zu bleiben. Es geht **nicht** darum, die Schutzmaßnahme zu umgehen. Eine blockierte Anfrage so lange umzuformulieren, bis sie durchgeht, widerspricht dem Geist der Richtlinie und vermutlich den Bedingungen, und es ist ohnehin brüchig: Die Trainingsänderung gilt trotzdem.

<Steps items={[
  {title: "Ihre Arbeit nach Anthropics fünf Bereichen sortieren", body: "Listen Sie auf, welche Ihrer Aufgaben Pretraining-Daten, Tokenizer, Architekturen, Optimierer oder Skalierung betreffen. Diese werden auf dem nächsten Opus blockiert. RL und Kernels sind noch nicht blockiert, werden aber im Training verlangsamt. Alles andere (Produktcode, Datenpipelines für Nicht-LLM-Modelle, Eval-Harness-Infrastruktur) sollte unberührt bleiben."},
  {title: "Festlegen, was eine Sperre in jeder Pipeline bewirken soll", body: "Interaktive Nutzung: Lassen Sie den sichtbaren Fallback laufen und akzeptieren Sie das ältere Modell. Unbeaufsichtigte Läufe: Seien Sie explizit. Aktivieren Sie entweder den serverseitigen Fallback per Opt-in mit der Beta server-side-fallback-2026-07-01 und fallbacks auf „default“, oder lassen Sie den Lauf laut scheitern. In Claude Code fragt switchModelsOnFlag auf false zuerst nach, lässt nicht-interaktive Läufe aber bei einer Ablehnung enden."},
  {title: "Nach einer Sperre eine neue Unterhaltung beginnen", body: "Wegen des Sticky Routings (etwa eine Stunde in der API) und des sitzungsweiten Wechsels in Claude Code sollten Sie LLM-Forschungsfragen aus den langen Agentensitzungen heraushalten, in denen Sie für alles andere das neueste Modell wollen."},
  {title: "Dem LLM-Forschungsanteil ein ausdrückliches Zuhause geben", body: "Wählen Sie bewusst eines: ein früheres Claude (Opus 5.5 ist das Niveau, das Anthropic als Ziel nennt) oder ein Open-Weight-Modell, das Sie selbst betreiben und bei dem kein Klassifikator eines Anbieters dazwischenhängt. Siehe Modelle selbst betreiben im Bereich Modelle."},
  {title: "Budgetieren und messen", body: "frontier_llm-Ablehnungen werden vor der Ausgabe berechnet, eine blockierte Anfrage mit langem Kontext kostet also echtes Geld. Erfassen Sie Ablehnungen und vom Fallback gelieferte Antworten als eigene Metriken und prüfen Sie die Grenze erneut, wenn das nächste Opus erscheint."}
]} />

:::tip[Bevor Sie annehmen, dass es Sie trifft]
Die meisten, die Claude für ML-nahe Arbeit nutzen, schreiben Trainings-*Infrastruktur*: Data Loader, Eval-Harnesses, Dashboards, Deployment. Der Beitrag zielt auf die Forschung, die Compute Multiplier hervorbringt, nicht auf gewöhnliches Engineering rund um Modelle. Rechnen Sie an den Rändern mit falsch positiven Treffern, aber verlegen Sie nicht Ihren gesamten Stack wegen einer Schlagzeile.
:::

<Quiz questions={[
  {
    q: "Ihr Team findet Claude Fable 5.2 bei einer eigenen Attention-Kernel-Aufgabe spürbar schwächer, als seine Coding-Werte vermuten lassen, und es gab keine Ablehnung. Was ist die wahrscheinlichste Erklärung?",
    options: [
      "Ein versteckter Klassifikator verschlechtert die Antwort stillschweigend",
      "Die Trainingsänderungen seit Fable 5.2 begrenzen, was das Modell über Kernels weiß; nichts löst aus, also wird nichts angezeigt",
      "Die Anfrage wurde per serverseitigem Fallback an Opus 4.8 geleitet",
      "Kernel-Arbeit ist auf Fable 5.2 blockiert, und die Ablehnung ging verloren"
    ],
    answer: 1,
    explain: "Trainingsänderungen sind Teil der Gewichte und werden nie durch eine Anfrage ausgelöst, also gibt es weder Ablehnung noch Fallback. Anthropic sagt, sie betreffen Pretraining-Methoden, Architekturen und Kernels. Ein Fallback würde als Fallback-Block und mit einem anderen response.model erscheinen."
  },
  {
    q: "Welche Aufgabe nimmt Anthropic auf dem nächsten Opus ausdrücklich NICHT ins Visier?",
    options: [
      "Einen Tokenizer für ein Forschungsmodell mit 100 Mio. Parametern entwerfen",
      "Einen Optimierer-Schedule für das LLM-Pretraining abstimmen",
      "Ein Betrugserkennungsmodell für eine Bank bauen",
      "Skalierungsgesetze für eine Familie kleiner LLMs anpassen"
    ],
    answer: 2,
    explain: "Die Sperre betrifft LLM-Pretraining-Daten, Tokenizer, Architekturen, Optimierer und Skalierung bei jeder Modellgröße, das Spielzeugmodell ist also nicht ausgenommen. ML auf Nicht-LLM-Systemen wie Betrugsprävention ist ausdrücklich nicht im Visier."
  },
  {
    q: "Eine 400K-Token-Anfrage an ein aktuelles Modell erhält vor jeder Ausgabe eine frontier_llm-Ablehnung. Was wird Ihnen berechnet?",
    options: [
      "Nichts: Ablehnungen vor der Ausgabe sind immer kostenlos",
      "Die Eingabe-Tokens: frontier_llm gehört zu den Kategorien, die schon vor der Ausgabe berechnet werden",
      "Nur eine pauschale Ablehnungsgebühr",
      "Nur die Ausgabe-Tokens, die null sind"
    ],
    answer: 1,
    explain: "Laut Anthropics Preisseite sind Ablehnungen vor der Ausgabe bei cyber, cryptanalysis und general_harms kostenlos, bei bio, frontier_llm und reasoning_extraction aber berechnet. Ein Wiederholungsversuch auf einem Fallback-Modell wird zusätzlich berechnet."
  },
  {
    q: "Was unterscheidet die Richtlinie vom 18. Dezember von der Klausel „keine konkurrierenden Modelle“ in den Bedingungen von OpenAI und Google?",
    options: [
      "Nichts: Sie übernimmt nur dieselbe Klausel in Anthropics Bedingungen",
      "Sie zielt auf ein Forschungsthema für jeden Nutzer unabhängig von der Absicht und senkt zusätzlich über das Training, was das Modell kann",
      "Sie gilt nur für chinesische Labore",
      "Sie betrifft nur Nutzer im kostenlosen Tarif"
    ],
    answer: 1,
    explain: "Die Vertragsklauseln beschränken, was Sie mit dem Dienst tun dürfen. Die neue Richtlinie blockiert Pretraining-Forschung standardmäßig für alle Nutzer, wer auch immer sie sind, und koppelt das mit Trainingsänderungen auf Gewichtsebene, die das Modell in diesem Bereich weniger leistungsfähig machen."
  },
  {
    q: "Nach einer blockierten Frage früh in einer langen API-Unterhaltung mit aktiviertem serverseitigem Fallback: Womit sollten Sie rechnen?",
    options: [
      "Nur dieser eine Zug wird vom Fallback-Modell beantwortet",
      "Spätere Anfragen in dieser Unterhaltung können etwa eine Stunde lang direkt an das Fallback-Modell gehen",
      "Die Unterhaltung wird geschlossen und muss neu gestartet werden",
      "Das ursprüngliche Modell liest im nächsten Zug das Thinking des Fallbacks erneut"
    ],
    answer: 1,
    explain: "Anthropic dokumentiert Sticky Routing von etwa einer Stunde nach einem Fallback. Unabhängig davon können Fallback-Modelle das Thinking des ablehnenden Modells nicht lesen; es wird ohne Fehler verworfen. Halten Sie Forschungsfragen aus langen Sitzungen heraus, in denen Sie das neueste Modell wollen."
  }
]} />

## Quellen und weiterführende Lektüre

- Anthropic, Sam McCandlish: [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research) (18. Dezember 2026), die Primärquelle für Umfang, Begründung, Trainingsänderungen, interne Ausnahme und Wartefrist
- Claude-Dokumentation: [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback) · [Refusal categories](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/categories) · [Fallback models](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models) · [Server-side fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback) · [Refusals and fallback pricing](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/pricing) (alle gelesen am 21. Dezember 2026)
- Anthropic: [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms), Abschnitt D.4 · OpenAI: [Terms of Use](https://openai.com/policies/row-terms-of-use/) · Google: [Gemini API Additional Terms](https://ai.google.dev/gemini-api/terms)
- Hacker News: [Diskussion zur Ankündigung](https://news.ycombinator.com/item?id=50960304) (817 Punkte) · [Goodbye, Anthropic](https://verne.sh/goodbye-anthropic/), die Reaktion des Abonnenten, die am 21. Dezember die Startseite anführte
- Arthur Mensch: [Antwort auf X](https://twitter.com/arthurmensch/status/2134902728568774739) mit Link auf Hoffmann et al., [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556) (Chinchilla)
- Ground Truth: [Anthropic says its next Opus will block some AI-pretraining research](https://groundtruth.day/news/anthropic-public-model-ai-research-safeguards-2026-12-20.html), eine nützliche Zweitlektüre dazu, was der Beitrag belegt und was nicht

## Weiter

- [Sabotiert Claude ML-Forschung? Was die Belege zeigen](/docs/models/does-claude-sabotage-ml-research): die versteckte Schutzmaßnahme vom Juni, die engen Sperren von Opus 5.5 und wie man in Claude-Code-Transkripten zählt, welches Modell geantwortet hat
- [Serverseitige Fallbacks und Fallback-Guthaben](/docs/api/server-side-fallbacks): die Request- und Response-Mechanik des Opt-in-Fallbacks
- [Modelle lokal mit Ollama betreiben](/docs/models/run-models-locally-ollama): der Open-Weight-Weg für Arbeit, die Sie lieber aus dem Klassifikator jedes Anbieters heraushalten

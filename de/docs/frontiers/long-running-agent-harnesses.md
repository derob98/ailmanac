# Harnesses für langlaufende Agenten

> Source: https://derob98.github.io/ailmanac/de/docs/frontiers/long-running-agent-harnesses · AILmanac (CC BY 4.0) · last verified 2026-08-08

Wenn die Arbeit eines Agenten ein einzelnes Kontextfenster überdauert, zählt der Harness — das Gerüst um das Modell, das Zustand trägt, Fortschritt prüft und sich über Sitzungen hinweg von Fehlern erholt — ebenso viel wie das Modell selbst.

<LevelBadge level="advanced" />

# Harnesses für langlaufende Agenten

<Callout type="objectives" items={[
  "Warum die Sitzungsgrenze — nicht das Modell — langlaufende Agenten ausbremst",
  "Die zwei Dinge, die ein Harness zwischen Sitzungen trägt: Artefakte und externes Gedächtnis",
  "Die Aufteilung in Initializer und Worker und warum Starten und Fortsetzen verschiedene Aufgaben sind",
  "Eine Fünf-Schritte-Checkliste für den Entwurf eines Harness, der Ausfälle übersteht"
]} />

Die meisten Leitfäden optimieren das Modell und den Prompt. Doch sobald die Arbeit eines Agenten zu groß ist, um in einem Kontextfenster fertig zu werden — ein mehrtägiges Refactoring, ein Rechercheprojekt, eine Migration über Hunderte Dateien —, entscheidet über den Erfolg selten das Modell. Es ist der **Harness**: das Gerüst um das Modell, das Zustand weiterträgt, prüft, ob der Fortschritt echt ist, und sich erholt, wenn ein Schritt schiefgeht.

Eine nützliche Definition: **Ein Harness kodiert alles, was das Modell nicht zuverlässig allein kann.** Das Modell denkt und handelt innerhalb eines Zugs; der Harness sorgt dafür, dass sich diese Züge über Sitzungen hinweg zu etwas summieren.

<VerifyNote lastVerified="2026-08-08" source="https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents">
Rahmung und Muster hier stützen sich auf Anthropics Engineering-Artikel, vor allem "Effective harnesses for long-running agents" und den Begleitartikel "Effective context engineering for AI agents". Lies sie für die kanonische Erstanbieter-Fassung.
</VerifyNote>

## Die Sitzungsgrenze

Ein Kontextfenster ist eine harte Obergrenze. Die meisten nicht-trivialen Projekte lassen sich nicht in einem einzigen abschließen. Deshalb läuft ein langlaufender Agent nicht als eine riesige Unterhaltung, sondern als *Folge* begrenzter Sitzungen, die jeweils ungefähr frisch beginnen.

Daraus entsteht das zentrale Problem: **Woher weiß Sitzung N+1, was Sitzung N getan hat?** Ohne Antwort entdeckt der Agent entweder alles neu (langsam, teuer, fehleranfällig) oder widerspricht seinem früheren Selbst. Die erste Aufgabe des Harness ist es, diese Lücke zu überbrücken.

## Was der Harness zwischen Sitzungen trägt

Die Brücke besteht aus zwei Dingen, die das Modell nicht von Haus aus hat:

- **Artefakte** — dauerhafte Ergebnisse, die in der Welt zurückbleiben: eingecheckter Code, ein geschriebener Plan, ein Fortschrittsprotokoll, aktualisierte Tests. Die nächste Sitzung liest sie, statt sie neu herzuleiten.
- **Externes Gedächtnis** — ein bewusst kuratierter Speicher (Dateien, ein Notizblock, eine Aufgabenliste), der den *signalstarken* Zustand enthält: was erledigt ist, was als Nächstes kommt, was entschieden wurde und warum. Bevor das Fenster voll ist, fasst der Agent die abgeschlossene Phase im Gedächtnis zusammen und lässt den rohen Zug-für-Zug-Verlauf fallen. Das ist **Compaction** — ausführlichen Verlauf gegen eine komprimierte, wieder ladbare Zusammenfassung tauschen.

Die Disziplin ist dieselbe wie beim [Context Engineering](/docs/frontiers/context-engineering): nicht „alles merken", sondern „die kleinste Menge signalstarker Tokens weitertragen, mit der die nächste Sitzung korrekt weitermachen kann".

## Das Initializer-und-Worker-Muster

Ein von Anthropic für das Claude Agent SDK beschriebenes Muster teilt die Arbeit in zwei:

- Ein **Initializer** läuft einmal, in der ersten Sitzung: Er richtet die Umgebung ein — Abhängigkeiten, Konfiguration, eine Karte der Codebasis, den Plan —, damit spätere Sitzungen diese Kosten nicht immer wieder zahlen.
- Ein **Worker** läuft in jeder folgenden Sitzung: Er macht einen Fortschrittsschritt und hinterlässt, entscheidend, **klare Artefakte für den nächsten Worker**, bevor er stoppt.

Die Einsicht: „Die Arbeit beginnen" und „die Arbeit fortsetzen" sind verschiedene Aufgaben mit unterschiedlichem Kontextbedarf. Wer sie vermischt, verschwendet das Fenster mit ständigem Neu-Initialisieren.

## Verifikation gehört zum Harness, sie ist kein Nachgedanke

Ein langlaufender Agent potenziert seine eigenen Fehler: Eine falsche Annahme in Sitzung 2 wird zur Grundlage für Sitzung 3 bis 30. Der Harness muss Fortschritt *prüfbar* machen — Tests, die er ausführen kann, einen Build, den er brechen kann, einen Linter, eine explizite „Definition of Done" —, damit der Agent Abdrift früh bemerkt, statt selbstsicher auf Sand zu bauen.

Das ist die [Lücke zwischen Fähigkeit und Zuverlässigkeit](/docs/frontiers/the-capability-reliability-gap) in operativer Form: Das Modell kann den Schritt, aber erst eine Verifikationsschleife macht eine *Folge* von Schritten zuverlässig. Wo du den Agenten ohne diese Prüfung handeln lässt, hast du ihn genau dort auf der [Vertrauensleiter](/docs/frontiers/the-trust-ladder) platziert.

## Den eigenen Harness entwerfen

Eine praktische Checkliste, wenn die Arbeit ein Fenster überdauert:

<Steps items={[
  {title: "Zustand früh auslagern", body: "Entscheide jetzt, wo der Fortschritt liegt — eine `PROGRESS.md`, eine Aufgabenliste, Commits —, nicht erst, wenn der Kontext schon voll ist."},
  {title: "Sitzungen wiederaufnehmbar machen", body: "Jede Sitzung sollte allein aus Artefakten starten können. Braucht sie den vorherigen Chat, um Sinn zu ergeben, verliert der Harness Zustand."},
  {title: "Bewusst verdichten", body: "Fasse abgeschlossene Phasen im Gedächtnis zusammen, bevor das Fenster ein chaotisches Abschneiden erzwingt."},
  {title: "Einen Checkpoint einbauen", body: "Gib dem Agenten einen Befehl, der „Ist die Arbeit noch korrekt?“ beantwortet — und lass ihn laufen, bevor ein Schritt als erledigt gilt."},
  {title: "Für die Wiederherstellung planen", body: "Gehe davon aus, dass eine Sitzung mitten in einem Schritt scheitert. Die nächste sollte den halbfertigen Zustand erkennen und fortfahren, statt ihn zu duplizieren oder zu beschädigen."}
]} />

Das Fazit: Bei kurzen Aufgaben optimierst du den Prompt. Bei Arbeit, die Sitzungen überspannt, **optimierst du den Harness** — er ist der Teil, der ein fähiges Modell zu einem verlässlichen macht.

<Flashcards cards={[
  {front: "Harness", back: "Das Gerüst um das Modell, das alles kodiert, was es nicht zuverlässig allein kann: Zustand tragen, Fortschritt prüfen, sich über Sitzungen hinweg von Fehlern erholen."},
  {front: "Artefakte", back: "Dauerhafte Ergebnisse, die in der Welt zurückbleiben — eingecheckter Code, ein geschriebener Plan, ein Fortschrittsprotokoll, aktualisierte Tests —, die die nächste Sitzung liest, statt sie neu herzuleiten."},
  {front: "Compaction", back: "Eine abgeschlossene Phase im externen Gedächtnis zusammenfassen, bevor das Fenster voll ist: ausführlicher Verlauf gegen eine komprimierte, wieder ladbare Zusammenfassung."},
  {front: "Initializer vs. Worker", back: "Der Initializer läuft einmal und richtet Umgebung, Konfiguration, Codebasis-Karte und Plan ein; der Worker läuft in jeder späteren Sitzung, macht einen Schritt und hinterlässt klare Artefakte für den nächsten."}
]} />

<Quiz questions={[
  {q: "Eine neue Sitzung versteht ihre Aufgabe nur, indem sie den vorherigen Chat neu liest. Was sagt dir das?", options: ["Das Modell ist zu klein", "Der Harness verliert Zustand — Sitzungen sollten allein aus Artefakten wieder aufnehmbar sein", "Compaction funktioniert wie vorgesehen", "Der Initializer lief zweimal"], answer: 1, explain: "Jede Sitzung sollte allein aus Artefakten starten können; wer den vorherigen Chat braucht, dessen Harness verliert Zustand."},
  {q: "Warum teilt man die Arbeit in einen Initializer und einen Worker?", options: ["Worker können keine Tools aufrufen", "Starten und Fortsetzen haben unterschiedlichen Kontextbedarf, also verschwendet ein Neu-Initialisieren pro Sitzung das Fenster", "Das Agent SDK verlangt zwei Modelle", "Es macht Verifikation überflüssig"], answer: 1, explain: "Der Initializer zahlt die Einrichtungskosten einmal; jeder Worker macht einen Schritt und hinterlässt Artefakte — beides zu vermischen verschwendet das Fenster mit ständigem Neu-Initialisieren."},
  {q: "Warum gehört Verifikation zum Harness und ist kein Nachgedanke?", options: ["Fehler potenzieren sich über Sitzungen — eine frühe falsche Annahme wird zur Grundlage für alles Weitere", "Tests machen das Modell schneller", "Verifikation ersetzt externes Gedächtnis", "Linter senken die Token-Kosten"], answer: 0, explain: "Ein langlaufender Agent potenziert seine eigenen Fehler; prüfbarer Fortschritt (Tests, Builds, eine Definition of Done) fängt Abdrift früh ab."}
]} />

<Callout type="takeaways" items={[
  "Bei kurzen Aufgaben den Prompt optimieren; bei Arbeit über mehrere Sitzungen den Harness",
  "Die Sitzungsgrenze mit Artefakten und kuratiertem externem Gedächtnis überbrücken, bewusst verdichtet",
  "Einmalige Einrichtung (Initializer) von schrittweisem Fortschritt (Worker) trennen",
  "Fortschritt prüfbar und Sitzungen wiederaufnehmbar machen — und dann einplanen, dass eine Sitzung mitten im Schritt scheitert"
]} />

## Weiter

- [Context Engineering](/docs/frontiers/context-engineering) — das Fenster kuratieren, das der Harness neu lädt
- [Die Lücke zwischen Fähigkeit und Zuverlässigkeit](/docs/frontiers/the-capability-reliability-gap) — warum Verifikationsschleifen zählen
- [Die Vertrauensleiter](/docs/frontiers/the-trust-ladder) — wie viel Autonomie man gewährt
- [Subagents](/docs/claude-code/subagents) und [Headless & das Agent SDK](/docs/claude-code/headless-and-agent-sdk) — Harnesses mit Claude Code bauen
- [Agent-Runtimes: Isolates vs. Container](/docs/frontiers/agent-runtimes-isolates-vs-containers) — das Rechenprimitiv, auf dem der Harness läuft

# Verantwortungsvolle Nutzung, Ethik & Verifizierung

> Source: https://derob98.github.io/ailmanac/de/docs/security/responsible-use · AILmanac (CC BY 4.0)

Die Autonomieleiter, die Verifizierungshaltung, Verzerrung (Bias) und wie Menschen im Kreislauf bleiben.

<LevelBadge level="all" />

<Callout type="objectives" items={[
  "Die Verifizierung am Einsatz ausrichten, statt alles oder nichts zu prüfen",
  "Die Autonomieleiter bewusst erklimmen — vier Sprossen, jede verdient",
  "Wissen, welche Daten nie in ein Werkzeug gehören, das Sie nicht geprüft haben",
  "Einen Menschen verantwortlich halten, wo die Ausgabe Menschen betrifft, und selbst bei der Arbeit engagiert bleiben"
]} />

Das Beste aus KI herauszuholen heißt auch, sie *verantwortungsvoll* zu nutzen. Diese Seite ist kurz, praktisch und gilt für alle — vom Einsteiger bis zum Entwickler.

## Die Verifizierungshaltung

Die wichtigste Gewohnheit überhaupt: **Richten Sie Ihre Verifizierung am Einsatz aus.**

| Einsatz | Beispiel | Wie viel prüfen |
|---|---|---|
| Niedrig | Brainstorming, grobe Entwürfe | Frei vertrauen, überfliegen |
| Mittel | Eine geschäftliche E-Mail, eine Zusammenfassung | Lesen, Fakten plausibilisieren |
| Hoch | Veröffentlichte Statistiken, Code, den Sie ausführen, Rechtliches/Medizinisches/Finanzielles | Jede Aussage an einer vertrauenswürdigen Quelle prüfen |

KI ist ein schneller erster Entwurf, nie eine letzte Instanz — siehe [Halluzinationen](/docs/foundations/hallucinations).

## Die Autonomieleiter

Geben Sie der KI nur in dem Maß mehr Unabhängigkeit, wie sich Vertrauen verdient wird:

```mermaid
flowchart LR
  A[Suggest] --> B[Draft, you approve] --> C[Act with permission] --> D[Act autonomously in a sandbox]
```

Beginnen Sie mit „schlägt vor, ich genehmige“ ([Plan Mode](/docs/claude-code/plan-mode)); volle Autonomie bleibt risikoarmer, in einer Sandbox laufender, umkehrbarer Arbeit vorbehalten ([Hardening Autonomous Runs](/docs/security/hardening-autonomous-runs)).

<Steps items={[
  {
    title: "Vorschlagen",
    body: "Das Modell schlägt vor; Sie erledigen die Arbeit. Nützlich viel länger, als man erwartet, weil Sie in dem, was Sie delegieren, sattelfest bleiben."
  },
  {
    title: "Entwerfen, Sie genehmigen",
    body: "Es erstellt das Ergebnis, und Sie prüfen, bevor etwas übernommen wird. Das ist der richtige Standard für die meiste echte Arbeit — siehe [Plan Mode](/docs/claude-code/plan-mode)."
  },
  {
    title: "Mit Erlaubnis handeln",
    body: "Es führt Aktionen aus und hält bei jeder folgenreichen an. Befördern Sie eine Aufgabe erst auf diese Sprosse, nachdem Sie sie auf der vorherigen Sprosse wiederholt erfolgreich erlebt haben."
  },
  {
    title: "Autonom in einer Sandbox handeln",
    body: "Reserviert für Arbeit, die risikoarm, umkehrbar und eingegrenzt ist. Wenn Sie sie nicht günstig rückgängig machen können, gehört sie nicht hierher — siehe [Hardening Autonomous Runs](/docs/security/hardening-autonomous-runs)."
  }
]} />

:::tip[Aufgaben befördern, nicht Werkzeuge]
Autonomie wird pro *Aufgabe* verdient, nicht pro *Werkzeug* gewährt. Derselbe Agent kann bei „formatiere diese Dateien um“ völlig autonom sein und bei „antworte diesem Kunden“ bei „Entwurf, ich genehmige“ bleiben — und das ist die richtige Konfiguration, kein Widerspruch.
:::

## Datenschutz & Daten

- Fügen Sie keine Geheimnisse, Zugangsdaten oder personenbezogenen Daten anderer in ein Werkzeug ein, das Sie nicht geprüft haben.
- Kennen Sie die Richtlinien Ihres Anbieters zur Datenverarbeitung und zum Training, bevor Sie sensibles Material teilen — siehe [Datenschutz & Datenverarbeitung](/docs/foundations/privacy).
- Für regulierte oder vertrauliche Daten nutzen Sie die passenden Enterprise- bzw. kontrollierten Einstellungen.

## Bias, Fairness und Grenzen

Modelle spiegeln Muster in ihren Trainingsdaten wider, die **Verzerrungen (Bias)** enthalten können. Seien Sie besonders vorsichtig, wenn KI-Ausgaben Entscheidungen über Menschen beeinflussen (Einstellung, Kreditvergabe, Moderation). Halten Sie bei folgenreichen Entscheidungen einen Menschen verantwortlich und behandeln Sie KI als Hilfe für das Urteilsvermögen, nicht als dessen Ersatz.

## Lagern Sie Ihr Denken nicht aus

:::tip[Nutzen Sie KI, um besser zu denken, nicht weniger]
Die besten Nutzer bleiben engagiert — sie hinterfragen Ausgaben, lernen daraus und stehen für das Ergebnis ein. Beim Lernen heißt das die [Teach-back-Schleife](/docs/playbooks/learning), nicht Copy-and-paste. Sie sind verantwortlich für das, was Sie mit Hilfe von KI liefern.
:::

## Sicherheit, kurz gefasst

Sobald KI jemals nicht vertrauenswürdige Inhalte liest (Webseiten, E-Mails, Dokumente) oder Aktionen ausführt, erben Sie ein Sicherheitsmodell. Lesen Sie [Prompt Injection](/docs/security/prompt-injection) und [Securing Agents](/docs/security/securing-agents).

<Quiz questions={[
  {
    q: "Sie nutzen KI, um Namen für ein internes Projekt zu sammeln. Wie viel sollten Sie prüfen?",
    options: [
      "Jeden Vorschlag, gegen eine Markendatenbank",
      "Frei vertrauen und überfliegen — der Einsatz ist niedrig und die Arbeit umkehrbar",
      "Nie etwas prüfen, denn Prüfen ist Sache des Modells",
      "Genauso viel wie bei veröffentlichten Statistiken"
    ],
    answer: 1,
    explain: "Die Verifizierung sollte proportional zum Einsatz sein. Wer für ein Brainstorming den Aufwand für hohen Einsatz treibt, brennt bei der Verifizierung aus und lässt sie dann dort weg, wo sie wirklich zählt."
  },
  {
    q: "Eine Aufgabe läuft seit Wochen im Modus „mit Erlaubnis handeln“ fehlerfrei. Was rechtfertigt die Beförderung zu autonom?",
    options: [
      "Allein die Erfolgsbilanz — sie hat es verdient",
      "Dass sie außerdem risikoarm, umkehrbar und in einer Sandbox eingegrenzt ist",
      "Nichts; Autonomie ist nie angemessen",
      "Die Zustimmung des Modells selbst"
    ],
    answer: 1,
    explain: "Eine gute Erfolgsbilanz ist notwendig, aber nicht hinreichend. Die Sprosse verlangt zudem, dass der schlimmste Fall billig ist: risikoarm, umkehrbar, in der Sandbox. Eine unumkehrbare Aufgabe bleibt hinter einer Freigabe, egal wie zuverlässig sie war."
  },
  {
    q: "Wo sollten Sie bei Modell-Bias am vorsichtigsten sein?",
    options: [
      "Beim Zusammenfassen Ihrer eigenen Besprechungsnotizen",
      "Beim Erzeugen von Boilerplate-Code",
      "Überall dort, wo die Ausgabe eine Entscheidung über eine Person beeinflusst — Einstellung, Kreditvergabe, Moderation",
      "Beim Übersetzen von Dokumentation"
    ],
    answer: 2,
    explain: "Modelle spiegeln Muster in ihren Trainingsdaten wider. Das Risiko wird genau dort folgenreich, wo die Ausgabe Ergebnisse für Menschen prägt, und dort muss ein Mensch verantwortlich bleiben."
  }
]} />

<Callout type="takeaways" items={[
  "Richten Sie die Verifizierung am Einsatz aus — einheitliche Paranoia und einheitliches Vertrauen scheitern beide",
  "Erklimmen Sie die Autonomieleiter pro Aufgabe, und nur dort, wo der schlimmste Fall billig und umkehrbar ist",
  "Fügen Sie keine Geheimnisse oder personenbezogenen Daten anderer in ein Werkzeug ein, das Sie nicht geprüft haben",
  "Halten Sie überall einen Menschen verantwortlich, wo die Ausgabe Menschen betrifft; KI unterstützt das Urteil, sie ersetzt es nicht"
]} />

## Weiter

- [Prompt Injection erklärt](/docs/security/prompt-injection)
- [Halluzinationen & wie man sie verringert](/docs/foundations/hallucinations)
- [Datenschutz & Datenverarbeitung](/docs/foundations/privacy)

# Output Styles

> Source: https://derob98.github.io/ailmanac/de/docs/claude-code/output-styles · AILmanac (CC BY 4.0) · last verified 2026-08-31

Ändere Ton, Ausführlichkeit und Lehrverhalten von Claude Code.

<LevelBadge level="intermediate" />

<VerifyNote lastVerified="2026-08-31" source="https://code.claude.com/docs/en/output-styles">
Die eingebauten Styles, der genaue Umschaltmechanismus und das Dateiformat eigener Styles können sich zwischen Releases ändern. Prüfe das in der offiziellen Dokumentation (die Claude-Code-Dokumentation ist von `docs.anthropic.com` nach `code.claude.com` umgezogen). **Concise** kam in v2.1.237 (Woche 34, 17.–21. Aug. 2026) zur Liste der eingebauten Styles hinzu; das Frontmatter-Feld `force-for-plugin` und die Regel „nächstgelegenes Verzeichnis gewinnt“ für verschachtelte Projekt-Styles kamen im selben Zeitraum.
</VerifyNote>

<Callout type="objectives" items={[
  "Was ein Output Style ist — und wie er sich davon unterscheidet, das Wissen von Claude zu ändern",
  "Die fünf eingebauten Styles: Default, Proactive, Concise, Explanatory, Learning",
  "Wie du Styles mit /config umschaltest — und warum die Änderung eine neue Sitzung braucht",
  "Wie du einen eigenen Style als Markdown-Datei schreibst (inklusive des nur für Plugins gedachten Felds force-for-plugin)",
  "Warum Output Styles für die Hauptunterhaltung gelten, aber NICHT für Subagents — mit fork als einziger Ausnahme",
  "Wann ein Output Style, wann CLAUDE.md, --append-system-prompt oder die benutzerdefinierten Anweisungen von Claude.ai das richtige Mittel sind"
]} />

**Output Styles** ändern, *wie* Claude Code kommuniziert — Rolle, Ton, Ausführlichkeit und ob es seine Überlegungen erklärt —, indem sie den System-Prompt direkt anpassen. Sie ändern, *wie* Claude antwortet, nicht *was* es weiß. Greif zu einem Style, wenn du in jeder Runde dieselbe Stimme oder dasselbe Format neu anfordern musst.

## Warum sie nutzen

- **Passend zu deinem Workflow.** Knapp und handlungsorientiert, wenn du schnell vorankommst; erklärend, wenn du lernst.
- **Lehrmodus.** Manche Styles ergänzen lehrreiche Kommentare — ideal, wenn du eine Codebasis oder Technik kennenlernst.
- **Konsistenz.** Lege einmal einen bevorzugten Style fest, und jede Sitzung liest sich so, wie du es magst.

## Die eingebauten Styles

Claude Code liefert fünf mit:

| Style | Was er tut | Antwortlänge im Vergleich zu Default |
|---|---|---|
| **Default** | Der Standard-System-Prompt für Softwareentwicklung — effizient, handlungsorientiert. | — |
| **Proactive** | Führt sofort aus und trifft vernünftige Annahmen, statt bei Routineentscheidungen innezuhalten. Stärkere Anleitung zur autonomen Ausführung als der Auto-Modus, aber du siehst weiterhin Berechtigungsabfragen, bevor Tools laufen. | Etwa gleich |
| **Concise** | Beginnt mit dem Ergebnis, lässt Einleitung und Kommentierung weg und hält Antworten standardmäßig kurz — die Entwicklungsarbeit selbst erledigt er genauso gründlich wie Default. Bitte um eine Erklärung, und Claude antwortet ausführlich. Fehlerberichte, Sicherheitswarnungen und Bestätigungen destruktiver Aktionen bleiben in jedem Fall vollständig. Erfordert **v2.1.237+**. | Kürzer |
| **Explanatory** | Fügt zwischen den Schritten lehrreiche „Insights“ ein, die Implementierungsentscheidungen und Muster der Codebasis erklären. | Länger |
| **Learning** | Kollaborativ, Lernen durch Tun: teilt Insights *und* bittet dich, kleine Teile selbst zu schreiben, und hinterlässt `[TODO(human)]`-Markierungen in deinem Code. | Am längsten |

<Callout type="warning" items={[
  "Explanatory und Learning erzeugen bewusst längere Antworten und kosten mehr Output-Tokens als Default.",
  "Concise macht das Gegenteil — standardmäßig kürzere Antworten —, kürzt aber nie Fehlerberichte, Sicherheitswarnungen oder Bestätigungen destruktiver Aktionen."
]} />

<Flashcards cards={[
  { front: "Default", back: "Der Standard-System-Prompt für Softwareentwicklung — effizient, handlungsorientiert." },
  { front: "Proactive", back: "Führt sofort aus und trifft vernünftige Annahmen, statt bei Routineentscheidungen innezuhalten. Stärkere autonome Anleitung als der Auto-Modus, aber du siehst weiterhin Berechtigungsabfragen, bevor Tools laufen." },
  { front: "Concise (v2.1.237+)", back: "Beginnt mit dem Ergebnis, lässt Einleitung und Kommentierung weg, hält Antworten standardmäßig kurz — erledigt die Entwicklungsarbeit aber so gründlich wie Default und kürzt nie Fehlerberichte, Sicherheitswarnungen oder Bestätigungen destruktiver Aktionen." },
  { front: "Explanatory", back: "Fügt zwischen den Schritten lehrreiche „Insights“ ein, die Implementierungsentscheidungen und Muster der Codebasis erklären." },
  { front: "Learning", back: "Kollaborativ, Lernen durch Tun: teilt Insights UND bittet dich, kleine Teile selbst zu schreiben, und hinterlässt [TODO(human)]-Markierungen in deinem Code." }
]} />

## So schaltest du um

Führe `/config` aus und wähle unter **Output style** einen Style. Deine Wahl wird auf Projektebene in `.claude/settings.local.json` gespeichert. Ohne Menü setzt du ihn, indem du das Feld `outputStyle` in einer beliebigen Settings-Datei bearbeitest.

<Steps items={[
  { title: "Das Konfigurationsmenü öffnen", body: "Führe /config in deiner Sitzung aus und suche die Option Output style." },
  { title: "Einen Style wählen", body: "Wähle Default, Proactive, Concise, Explanatory oder Learning. Deine Wahl wird auf Projektebene in .claude/settings.local.json gespeichert." },
  { title: "Oder direkt setzen", body: "Überspringe das Menü, indem du das Feld outputStyle in einer beliebigen Settings-Datei bearbeitest (siehe das JSON unten)." },
  { title: "Eine neue Sitzung starten", body: "Der Style ist Teil des System-Prompts und wird einmal beim Sitzungsstart gelesen — führe /clear aus oder öffne eine neue Sitzung, damit er wirkt." }
]} />

```json
{
  "outputStyle": "Explanatory"
}
```

:::warning[Änderungen brauchen eine neue Sitzung]
Der Output Style ist Teil des System-Prompts, den Claude Code **einmal beim Sitzungsstart** liest. Eine Änderung wirkt erst nach `/clear` oder in einer neuen Sitzung. (Der eigenständige Befehl `/output-style` wurde in v2.1.91 entfernt — nutze `/config` oder die obige Einstellung.)
:::

## Wo Output Styles gelten — und wo nicht

Output Styles ändern den System-Prompt der **Hauptunterhaltung**. Das hat einen klaren Geltungsbereich:

- **Subagents haben ihren eigenen System-Prompt**, erben also deinen Output Style nicht. Startest du einen Explainer-Agent im Concise-Style, nutzt der *Subagent* weiterhin seine eigenen Anweisungen.
- **`/fork` ist die einzige Ausnahme.** Eine abgezweigte Nebenunterhaltung kopiert den vollständigen System-Prompt des Elternteils und behält deinen Style daher *doch*.
- Eigene Styles **verwerfen die eingebauten Coding-Anweisungen**, außer du setzt `keep-coding-instructions: true`. Deshalb verhält sich ein Style „reiner Schreibassistent“ nicht mehr wie ein Entwickler — und deshalb braucht ein Style „Diagramme zuerst“ das Flag, um weiter zu programmieren.

## Einen eigenen Style erstellen

Ein eigener Style ist eine Markdown-Datei: Frontmatter, dann die Anweisungen, die an den System-Prompt angehängt werden. Speichere sie auf einer von drei Ebenen; der Dateiname wird zum Style-Namen, sofern du nicht `name` setzt:

- **Benutzer** — `~/.claude/output-styles/`
- **Projekt** — `.claude/output-styles/` (lädt aus *jedem* `.claude/output-styles/` zwischen deinem Arbeitsverzeichnis und dem Repo-Root; definieren zwei Ebenen denselben Style-Namen, **gewinnt die Ebene, die deinem Arbeitsverzeichnis am nächsten liegt** — ideal für Monorepos, in denen ein Paket den Workspace-Standard überschreibt)
- **Verwaltete Richtlinie** — `.claude/output-styles/` im Verzeichnis der verwalteten Einstellungen

[Plugins](/docs/claude-code/plugins-marketplaces) können Styles ebenfalls in einem Verzeichnis `output-styles/` mitliefern.

<PromptCard title="Beispiel für einen eigenen Style — Diagramme zuerst">{`---
name: Diagrams first
description: Lead every explanation with a diagram
keep-coding-instructions: true
---

When explaining code, architecture, or data flow, start with a Mermaid
diagram showing the structure, then explain in prose.`}</PromptCard>

<Callout type="tip" items={[
  "Setze keep-coding-instructions: true, wenn du nur änderst, WIE Claude kommuniziert, es aber weiterhin ganz normal programmieren soll.",
  "Lass es weg (Standard), wenn Claude gar keine Softwareentwicklung betreibt — etwa als reiner Schreib- oder Datenanalyse-Assistent —, damit die eingebauten Coding-Anweisungen entfallen."
]} />

### Frontmatter-Felder

| Feld | Zweck | Standard |
|---|---|---|
| `name` | Style-Name, falls du ihn nicht vom Dateinamen erben willst. | Dateiname |
| `description` | Wird in der Auswahl von `/config` angezeigt. | Keine |
| `keep-coding-instructions` | Die eingebauten Softwareentwicklungs-Anweisungen von Claude Code beibehalten. Setze `true`, wenn du nur die Darstellung änderst. | `false` |
| `force-for-plugin` | **Nur für Plugin-Styles.** Wendet diesen Style automatisch an, sobald das Plugin aktiviert ist, und überschreibt die Einstellung `outputStyle` des Benutzers. Setzen mehrere aktivierte Plugins das Feld, gewinnt das zuerst geladene. | `false` |

<Callout type="warning" items={[
  "force-for-plugin ist mächtig und leicht zu missbrauchen — es überschreibt stillschweigend den vom Benutzer gewählten Style. Setze es nur, wenn das Plugin in Default wirklich nicht funktionieren kann (etwa bei einem vollständigen Rollenwechsel wie „agiere als Kundensupport-Agent“), und dokumentiere es deutlich in der README des Plugins."
]} />

## Output Styles vs. CLAUDE.md vs. andere Hebel

Mehrere Funktionen passen das Verhalten von Claude Code an. Output Styles ändern den System-Prompt direkt und gelten für *jede* Antwort; die anderen fügen Anweisungen an anderer Stelle hinzu oder beschränken sie auf eine Aufgabe.

| Hebel | So funktioniert er | Greif dazu, wenn |
|---|---|---|
| **Output Style** | Ändert den System-Prompt | Du in jeder Runde eine andere Rolle, einen anderen Ton oder ein anderes Standard-Antwortformat willst |
| **[CLAUDE.md](/docs/claude-code/claude-md)** | Fügt nach dem System-Prompt eine Benutzernachricht hinzu | Claude stets deine Projektkonventionen und den Kontext der Codebasis kennen soll |
| **`--append-system-prompt`** | Hängt etwas an den System-Prompt an, ohne etwas zu entfernen | Einmalige Ergänzung für einen einzelnen nicht interaktiven Aufruf |
| **[Subagents](/docs/claude-code/subagents)** | Führt einen Helfer mit eigenem System-Prompt, Modell und eigenen Tools aus | Du einen separat abgegrenzten Helfer für eine fokussierte Aufgabe willst |
| **[Skills](/docs/claude-code/skills)** | Lädt aufgabenspezifische Anweisungen, wenn aufgerufen oder relevant | Du einen wiederverwendbaren Workflow hast |
| **[Benutzerdefinierte Anweisungen](/docs/claude-app/custom-instructions)** | Das Pendant in der Claude.ai-Verbraucher-App | Du die Chat-App anpasst, nicht die CLI |

:::tip[Nimm den richtigen Hebel]
Claude soll „vor dem Abschluss immer Tests ausführen“? Das ist eine **CLAUDE.md-Leitplanke**, kein Style. Es soll „jeden Schritt beim Arbeiten erklären“? Das ist ein **Output Style**. Du willst eine einmalige System-Anweisung für einen einzelnen `-p`-Lauf voranstellen? Das ist **`--append-system-prompt`**. Verhaltensregeln gehören in CLAUDE.md, die Darstellung in Styles.
:::

<Quiz title="Teste dich selbst" questions={[
  {
    q: "Was ändert ein Output Style tatsächlich?",
    options: [
      "Was Claude über dein Projekt weiß",
      "Wie Claude kommuniziert — Rolle, Ton, Ausführlichkeit — durch Änderung des System-Prompts",
      "Welches Modell Claude Code ausführt",
      "Die Berechtigungsabfragen, bevor Tools laufen"
    ],
    answer: 1,
    explain: "Output Styles ändern den System-Prompt, um zu beeinflussen, WIE Claude antwortet, nicht WAS es weiß."
  },
  {
    q: "Welcher eingebaute Style hinterlässt [TODO(human)]-Markierungen und bittet dich, kleine Teile selbst zu schreiben?",
    options: ["Default", "Proactive", "Explanatory", "Learning"],
    answer: 3,
    explain: "Learning ist der kollaborative Learning-by-Doing-Style: Er teilt Insights und bittet dich, kleine Teile zu schreiben, und hinterlässt [TODO(human)]-Markierungen in deinem Code."
  },
  {
    q: "Claude soll mit dem Ergebnis beginnen und die übliche Einleitung weglassen, Fehler und Bestätigungen destruktiver Aktionen aber weiterhin ernst nehmen. Welcher eingebaute Style?",
    options: ["Default", "Proactive", "Concise", "Explanatory"],
    answer: 2,
    explain: "Concise (v2.1.237+) kürzt Kommentierung und Einleitung, bewahrt aber ausdrücklich Fehlerberichte, Sicherheitswarnungen und Bestätigungen destruktiver Aktionen. Proactive ändert, wie Claude entscheidet, nicht wie viel es sagt."
  },
  {
    q: "Du setzt Concise und startest dann einen Subagent. Welchen Style nutzt der Subagent?",
    options: [
      "Concise — der Subagent erbt den Style der Hauptsitzung",
      "Seinen eigenen System-Prompt — Output Styles reichen nicht in Subagents hinein",
      "Default — jeder Subagent erzwingt Default",
      "Den Style, der zuletzt in diesem Projekt verwendet wurde"
    ],
    answer: 1,
    explain: "Subagents laufen mit ihrem eigenen System-Prompt, daher gelten Styles nur für die Hauptunterhaltung. Die einzige Ausnahme ist /fork, das den vollständigen System-Prompt des Elternteils kopiert und den Style deshalb behält."
  },
  {
    q: "Wann wird ein geänderter Output Style wirksam?",
    options: [
      "Sofort, bei der nächsten Nachricht",
      "Erst nach /clear oder in einer neuen Sitzung, weil der System-Prompt einmal beim Sitzungsstart gelesen wird",
      "Nach einem Neustart des Computers",
      "Nachdem du /output-style ausgeführt hast"
    ],
    answer: 1,
    explain: "Der Style ist Teil des System-Prompts, den Claude Code einmal beim Sitzungsstart liest — eine Änderung greift also erst nach /clear oder in einer neuen Sitzung. Der eigenständige Befehl /output-style wurde in v2.1.91 entfernt."
  },
  {
    q: "Claude soll „vor dem Abschluss immer Tests ausführen“. Welcher Hebel ist das?",
    options: [
      "Ein Output Style",
      "Eine CLAUDE.md-Leitplanke",
      "Eine benutzerdefinierte Anweisung in Claude.ai",
      "Der eingebaute Style Proactive"
    ],
    answer: 1,
    explain: "Verhaltensregeln gehören in CLAUDE.md, die Darstellung in Output Styles. „Immer Tests ausführen“ ist eine Leitplanke."
  },
  {
    q: "Wann sollte ein Plugin-Autor force-for-plugin: true bei einem mitgelieferten Output Style setzen?",
    options: [
      "Immer — das ist die höfliche Voreinstellung",
      "Nur wenn das Plugin ohne den Style wirklich nicht funktionieren kann (z. B. vollständiger Rollenwechsel) und die README das sagt",
      "Nur bei Styles auf Benutzerebene",
      "Nie — es ist veraltet"
    ],
    answer: 1,
    explain: "force-for-plugin überschreibt stillschweigend den vom Benutzer gewählten Style, sobald das Plugin aktiviert ist. Setze es nur, wenn das Plugin in Default buchstäblich nicht funktionieren kann, und dokumentiere es deutlich."
  },
  {
    q: "Du hast zwei Styles auf Projektebene mit demselben Namen — einen in .claude/output-styles/ im Repo-Root und einen in .claude/output-styles/ eines verschachtelten Pakets. Du startest Claude Code innerhalb des verschachtelten Pakets. Welcher gewinnt?",
    options: [
      "Der im Repo-Root — der äußere Geltungsbereich gewinnt immer",
      "Der verschachtelte — das Verzeichnis, das deinem Arbeitsverzeichnis am nächsten liegt, gewinnt",
      "Der, der zuerst erstellt wurde",
      "Keiner — Claude Code verweigert sich bei Namenskollisionen"
    ],
    answer: 1,
    explain: "Projekt-Styles werden aus jedem .claude/output-styles/ zwischen deinem Arbeitsverzeichnis und dem Repo-Root geladen, und das dem Arbeitsverzeichnis nächstgelegene Verzeichnis gewinnt. Praktisch für Monorepos, in denen ein Paket den Workspace-Standard überschreibt."
  }
]} />

<Callout type="takeaways" items={[
  "Output Styles ändern, WIE Claude kommuniziert (Rolle, Ton, Ausführlichkeit), nicht, WAS es weiß — sie bearbeiten den System-Prompt.",
  "Fünf eingebaute Styles: Default (handlungsorientiert), Proactive (führt mit Annahmen aus), Concise (standardmäßig kurz, v2.1.237+), Explanatory (Insights), Learning (Insights + [TODO(human)]-Markierungen).",
  "Concise verkürzt Antworten, kürzt aber nie Fehlerberichte, Sicherheitswarnungen oder Bestätigungen destruktiver Aktionen; Explanatory und Learning kosten mehr Output-Tokens, weil die Antworten länger sind.",
  "Styles gelten nur für die Hauptunterhaltung — Subagents nutzen ihren eigenen System-Prompt. /fork ist die einzige Ausnahme, weil es den vollständigen Prompt des Elternteils kopiert.",
  "Umschalten über /config (gespeichert in .claude/settings.local.json) oder die Einstellung outputStyle — Änderungen brauchen /clear oder eine neue Sitzung.",
  "Eigene Styles sind Markdown-Dateien mit Frontmatter (name, description, keep-coding-instructions und das nur für Plugins gedachte force-for-plugin). Bei verschachtelten Projekt-Styles gewinnt das dem Arbeitsverzeichnis nächstgelegene .claude/output-styles/.",
  "Der richtige Hebel für die Aufgabe: CLAUDE.md für Verhaltensregeln, Output Styles für die Darstellung, --append-system-prompt für einmalige Aufrufe."
]} />

## Weiter

- [CLAUDE.md & Memory-Dateien](/docs/claude-code/claude-md)
- [Settings & Konfiguration](/docs/claude-code/settings)
- [Subagents](/docs/claude-code/subagents)
- [Benutzerdefinierte Anweisungen & Styles (Claude.ai)](/docs/claude-app/custom-instructions)

# IDE-Integrationen

> Source: https://derob98.github.io/ailmanac/de/docs/claude-code/ide-integrations · AILmanac (CC BY 4.0) · last verified 2026-07-16

Erweiterungen für VS Code und JetBrains, Inline-Diffs und gemeinsame Einstellungen.

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Was die Editor-Integration zusätzlich zum Terminal bietet: Inline-Diffs und Editor-Kontext",
  "Welche Editoren unterstützt werden und woher du installierst",
  "Warum deine CLAUDE.md, Berechtigungen, Hooks und Einstellungen unverändert übernommen werden",
  "Wann du zur IDE greifst und wann die CLI besser passt"
]} />

<VerifyNote lastVerified="2026-07-16" source="https://code.claude.com/docs/en/vs-code">
Unterstützte IDEs und Einrichtungsschritte ändern sich — prüfe sie in der offiziellen Dokumentation zur IDE-Integration.
</VerifyNote>

Du musst nicht im Terminal leben. Claude Code integriert sich in deinen Editor, sodass du Änderungen **als Diffs prüfst, genau dort, wo du programmierst**.

## Was du bekommst

- **Inline-Diffs.** Vorgeschlagene Änderungen erscheinen als prüfbarer Diff im Editor, nicht nur als Text im Terminal.
- **Editor-Kontext.** Deine geöffneten Dateien, die Auswahl und das Projekt stehen Claude zur Verfügung.
- **Dasselbe Gehirn.** Es ist dasselbe Claude Code — deine [CLAUDE.md](/docs/claude-code/claude-md), [Berechtigungen](/docs/claude-code/permissions), [Hooks](/docs/claude-code/hooks) und [Einstellungen](/docs/claude-code/settings) gelten in CLI und IDE identisch. Einmal konfigurieren, überall nutzen.

## Unterstützte Editoren

- **VS Code** (und VS-Code-basierte Editoren) über die Erweiterung.
- **JetBrains-IDEs** (IntelliJ IDEA, PyCharm, WebStorm, PhpStorm, GoLand, Android Studio) über das [Plugin](https://code.claude.com/docs/en/jetbrains).

Installiere aus dem Marketplace des Editors und melde dich an; die aktuellen Schritte findest du in der [offiziellen Dokumentation](https://code.claude.com/docs/en/vs-code).

<Steps items={[
  {title: "Aus dem Marketplace deines Editors installieren", body: "VS Code (und VS-Code-basierte Editoren) nutzen die Erweiterung; JetBrains-IDEs nutzen das Plugin."},
  {title: "Anmelden", body: "Melde dich an, sobald du dazu aufgefordert wirst — die offizielle Dokumentation listet die aktuellen Schritte für jeden Editor."},
  {title: "Änderungen als Diffs prüfen", body: "Vorgeschlagene Änderungen erscheinen jetzt als prüfbare Diffs im Editor; deine geöffneten Dateien und die Auswahl stehen Claude als Kontext zur Verfügung."}
]} />

## CLI oder IDE — was passt?

Es ist dasselbe Werkzeug; wähle nach Vorliebe und Aufgabe:

| IDE bevorzugen, wenn … | CLI bevorzugen, wenn … |
|---|---|
| du Diffs visuell prüfen willst | du skriptest oder im [Headless](/docs/claude-code/headless-and-agent-sdk)-Modus arbeitest |
| du ohnehin im Editor programmierst | du auf einem Server / per SSH arbeitest |
| du den eingebauten Editor-Kontext magst | du maximale Kontrolle und Pipes willst |

:::tip[Einstellungen werden geteilt]
Weil CLI und IDE dieselbe Konfiguration lesen, richtest du deine [CLAUDE.md](/docs/claude-code/claude-md) und deine [Berechtigungen](/docs/claude-code/permissions) einmal ein, und sie folgen dir zwischen beiden.
:::

<Quiz questions={[
  {q: "Du hast Berechtigungen und eine CLAUDE.md in der CLI eingerichtet. Was passiert, wenn du die IDE-Erweiterung öffnest?", options: ["Du musst sie in der IDE erneut konfigurieren", "Sie gelten identisch — CLI und IDE lesen dieselbe Konfiguration", "Nur die CLAUDE.md wird übernommen", "Die IDE ignoriert Hooks"], answer: 1, explain: "Es ist dasselbe Claude Code: CLAUDE.md, Berechtigungen, Hooks und Einstellungen gelten in CLI und IDE identisch."},
  {q: "Du arbeitest per SSH auf einem Remote-Server und willst die Ausgabe in ein Skript pipen. Was passt am besten?", options: ["Die IDE-Erweiterung", "Die CLI", "Keins von beiden — Claude Code läuft nicht über SSH"], answer: 1, explain: "Bevorzuge die CLI auf einem Server oder per SSH, für Skripting/Headless-Nutzung und wenn du Pipes und maximale Kontrolle willst."}
]} />

<Callout type="takeaways" items={[
  "Die IDE-Integration ist dasselbe Claude Code, ergänzt um Inline-Diffs und Editor-Kontext",
  "VS Code (und VS-Code-basierte Editoren) über die Erweiterung; JetBrains-IDEs über das Plugin",
  "Einmal konfigurieren: CLAUDE.md, Berechtigungen, Hooks und Einstellungen folgen dir zwischen CLI und IDE",
  "Wähle die IDE für visuelle Diff-Prüfung, die CLI für Headless-, SSH- und Skript-Arbeit"
]} />

## Weiter

- [CLAUDE.md & Memory-Dateien](/docs/claude-code/claude-md)
- [Plan Mode](/docs/claude-code/plan-mode)
- [settings.json](/docs/claude-code/settings)

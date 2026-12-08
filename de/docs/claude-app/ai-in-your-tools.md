# KI in Ihren bestehenden Tools (M365 / Workspace / Slack)

> Source: https://derob98.github.io/ailmanac/de/docs/claude-app/ai-in-your-tools · AILmanac (CC BY 4.0) · last verified 2026-08-02

Wo Ihnen Claude in den Tools begegnet, die Sie ohnehin nutzen.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Die vier Orte erkennen, an denen KI in Tools auftaucht, die Sie schon nutzen",
  "Zwischen einer fertigen Integration und der eigenen Anbindung über MCP wählen",
  "Eine Integration in der Reihenfolge einführen, die das Risiko niedrig hält: erst lesen, später handeln",
  "Die zwei Fehlerbilder erkennen, die Teams treffen: zu weit gefasste Berechtigungen und Prompt Injection"
]} />

<VerifyNote lastVerified="2026-08-02" source="https://www.anthropic.com">
Integrationen und Verfügbarkeit in Tools von Drittanbietern ändern sich häufig und hängen von Tarif und Region ab — prüfen Sie die aktuellen Optionen bei Anthropic und beim Hersteller des Tools.
</VerifyNote>

Sie gehen nicht immer *zu* einer KI — immer öfter taucht sie **in den Apps auf, in denen Sie ohnehin arbeiten**. Claude dort zu treffen, wo Sie sind, spart die Copy-and-paste-Steuer und bringt KI in echte Arbeitsabläufe.

## Typische Orte, an denen KI auftaucht

- **Produktivitätssuiten** — Assistenten, die in Dokumenten, E-Mails, Tabellen und Folien eingebettet sind (Microsoft 365, Google Workspace). Inhalte entwerfen, zusammenfassen und umwandeln, ohne die Datei zu verlassen.
- **Chat und Zusammenarbeit** — Assistenten und Bots in Tools wie Slack, um Threads zusammenzufassen, Antworten zu entwerfen und aus Ihrer Wissensbasis zu antworten.
- **Browser** — die aktuelle Seite lesen und darauf handeln — siehe [Claude in Chrome und Computer Use](/docs/claude-app/chrome-and-computer-use).
- **Ihre eigenen Apps** — über [Konnektoren (MCP)](/docs/claude-app/connectors) und die [API](/docs/api/first-call).

## Zwei Wege, „KI in Ihre Tools zu bringen"

1. **Eine bestehende Integration nutzen** — die offizielle App, das Add-in oder den Bot installieren, wo es sie gibt. Der schnellste Weg.
2. **Über MCP anbinden** — [Konnektoren](/docs/claude-app/connectors) lassen Claude über das offene [Model Context Protocol](/docs/claude-code/mcp) externe Tools und Daten erreichen, sodass es *mit* Ihren Systemen arbeiten kann.

:::tip[Was zuerst?]
Gibt es für das Tool eine offizielle Integration, fangen Sie damit an — dann läuft es heute. Greifen Sie zu [MCP](/docs/claude-code/mcp), wenn das System Ihr eigenes, ein Nischen- oder ein internes System ist oder wenn Claude in einer Aufgabe mehrere Systeme kombinieren soll.
:::

## So wird es nützlich (und sicher)

<Steps items={[
  {
    title: "Mit Lesen und Zusammenfassen beginnen",
    body: "Einen Thread oder ein Dokument zusammenzufassen ist risikoarm und sofort nützlich. Zugleich zeigt es, ob die Integration tatsächlich den Zugriff hat, den Sie annehmen."
  },
  {
    title: "Minimale Rechte bewusst vergeben",
    body: "Eine Integration, die in Ihren Konten handeln kann, erbt echte Macht. Beschränken Sie sie auf das, was die Aufgabe braucht, und nicht mehr — siehe [Agenten und Tools absichern](/docs/security/securing-agents)."
  },
  {
    title: "Alles, was sie liest, als nicht vertrauenswürdig behandeln",
    body: "E-Mails, geteilte Dokumente und Webseiten können Text enthalten, der an den Assistenten statt an Sie gerichtet ist. Das ist [Prompt Injection](/docs/security/prompt-injection), und eine Integration mit Schreibzugriff ist genau das Ziel."
  },
  {
    title: "Die Datenbedingungen prüfen, bevor Arbeitsdaten hineingehen",
    body: "Verschiedene Oberflächen und Tarife behandeln Ihre Inhalte unterschiedlich. Klären Sie, was gespeichert und was fürs Training verwendet wird — siehe [Datenschutz](/docs/foundations/privacy)."
  },
  {
    title: "Erst dann Aktionen zulassen",
    body: "In Ihrem Namen zu senden, zu posten, abzulegen oder zu bearbeiten ist der letzte Schritt, nicht der erste — und verdient einen engeren Berechtigungsumfang als das Lesen."
  }
]} />

<PromptCard title="Risikoarme erste Aufgabe für eine neue Chat-Integration">
{`Summarize this thread for someone who just joined: the decision made, who
owns what, and any open question. Quote the message each point came from.
Don't reply to anyone or post anything.`}
</PromptCard>

<Quiz questions={[
  {
    q: "Sie führen einen KI-Assistenten in einem Team-Chat-Tool ein. Was ist die richtige erste Aufgabe?",
    options: [
      "Ihn eingehende Nachrichten automatisch beantworten lassen, um den Nutzen zu beweisen",
      "Ihn Threads zusammenfassen lassen — nur lesend und sofort nützlich",
      "Ihm Admin-Rechte geben, damit Sie die Berechtigungen nur einmal konfigurieren",
      "Zuerst jedes interne System anbinden, dann testen"
    ],
    answer: 1,
    explain: "Lesen und Zusammenfassen ist risikoarm, zeigt am ersten Tag Nutzen und verrät, welchen Zugriff die Integration wirklich hat, bevor irgendetwas in Ihrem Namen handeln kann."
  },
  {
    q: "Wann sollten Sie einen MCP-Konnektor bauen, statt eine offizielle Integration zu installieren?",
    options: [
      "Immer — MCP ist per Definition sicherer",
      "Wenn das System Ihr eigenes, internes oder ein Nischensystem ist oder Sie mehrere Systeme in einer Aufgabe brauchen",
      "Nur wenn die Integration des Herstellers Geld kostet",
      "Nie, wenn es für irgendein Tool Ihres Stacks eine offizielle App gibt"
    ],
    answer: 1,
    explain: "Offizielle Integrationen sind der schnelle Weg, wenn es sie gibt. MCP lohnt sich bei Systemen, für die niemand ein Add-in liefert, und bei Aufgaben, die mehrere davon umspannen."
  },
  {
    q: "Warum verschärft eine Integration mit Schreibzugriff die Prompt Injection?",
    options: [
      "Schreibzugriff schaltet das Sicherheitstraining des Modells ab",
      "Nicht vertrauenswürdige Inhalte, die sie liest, können Aktionen steuern, zu denen sie berechtigt ist",
      "Injection betrifft nur Tools mit OAuth",
      "Tut sie nicht — Injection ist nur ein Chat-Problem"
    ],
    answer: 1,
    explain: "Injection ist die Kombination aus nicht vertrauenswürdiger Eingabe und echter Fähigkeit. Ein Assistent, der nur lesen kann, lässt sich in die Irre führen; einer, der senden, posten oder bearbeiten kann, lässt sich *benutzen*."
  }
]} />

<Callout type="takeaways" items={[
  "Vier Oberflächen: Produktivitätssuiten, Team-Chat, der Browser und Ihre eigenen Systeme über MCP",
  "Erst die offizielle Integration, der Geschwindigkeit wegen; MCP, wenn das System Ihr eigenes ist oder die Aufgabe mehrere umspannt",
  "Den Rollout in der Reihenfolge lesen → Rechte begrenzen → handeln staffeln; nie mit Schreibzugriff beginnen",
  "Nicht vertrauenswürdige Inhalte plus Schreibrecht sind das eigentliche Risiko — begrenzen und prüfen, bevor Sie erweitern"
]} />

## Weiter

- [Konnektoren (MCP) in den Apps](/docs/claude-app/connectors)
- [Claude in Chrome und Computer Use](/docs/claude-app/chrome-and-computer-use)
- [Agenten und Tools absichern](/docs/security/securing-agents)

# Claude in Chrome und Computer Use

> Source: https://derob98.github.io/ailmanac/de/docs/claude-app/chrome-and-computer-use · AILmanac (CC BY 4.0) · last verified 2026-08-02

Der Browser-Agent und die Desktop-Steuerung — und das Sicherheitsmodell.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Den Browser-Agenten und allgemeines Computer Use unterscheiden und das engere von beiden wählen",
  "Verstehen, warum das Handeln auf einer Webseite Prompt Injection zu einer realen Bedrohung statt zu einer Theorie macht",
  "Vier Schutzmaßnahmen anwenden, bevor Sie einen Agenten für sich klicken und tippen lassen",
  "Eine Aufgabe vor dem Start in „gut geeignet\" oder „Vorsicht\" einsortieren"
]} />

<VerifyNote lastVerified="2026-08-02" source="https://platform.claude.com/docs">
Verfügbarkeit von Browser und Computer Use (Beta-Status, Plattformen, Tarife) und das genaue Verhalten ändern sich oft — prüfen Sie aktuelle Details und Grenzen in der offiziellen Dokumentation.
</VerifyNote>

Claude kann mehr als reden — es kann **Software bedienen**: im Browser eine Webseite lesen und darauf handeln oder einen Computer steuern (den Cursor bewegen, klicken, tippen), um Aufgaben über mehrere Apps hinweg zu erledigen. Mächtig, und die Schutzmaßnahmen sind es wert, verstanden zu werden.

## Zwei verwandte Fähigkeiten

- **Claude in Chrome** — ein Agent im Browser, der die aktuelle Seite lesen und in Ihrem Namen darauf handeln kann (navigieren, klicken, Formulare ausfüllen).
- **Computer Use** — allgemeinere Steuerung eines Desktops (Screenshots + Maus/Tastatur), um native Apps und App-übergreifende Abläufe zu bedienen.

Nutzen Sie sie für sonst mühsame Dinge: Informationen über mehrere Seiten einsammeln, sich wiederholende Formulare ausfüllen, mehrstufige Webaufgaben.

:::tip[Die engere Fähigkeit wählen]
Spielt sich die Aufgabe ganz auf einer Webseite ab, nehmen Sie den Browser-Agenten statt der vollen Desktop-Steuerung. Weniger Reichweite bedeutet weniger, was schiefgehen kann.
:::

## Das Sicherheitsmodell (zuerst lesen)

Eine KI in Ihrem Namen klicken und tippen zu lassen ist genau der Punkt, an dem [Prompt Injection](/docs/security/prompt-injection) gefährlich wird: Eine bösartige Webseite kann Anweisungen enthalten, die den Agenten kapern wollen.

Der Grund, warum das hier mehr zählt als in einem normalen Chat, ist einfach: Im Chat kann ein gekapertes Modell nur etwas Falsches *sagen*. Ein Agent mit einer Maus kann etwas Falsches *tun* — und er ist bereits in Ihren Konten angemeldet.

<Steps items={[
  {
    title: "Anwesend sein und alles Folgenreiche beaufsichtigen",
    body: "Gehen Sie nicht mitten in der Aufgabe weg. Aufsicht ist die Kontrolle, die noch funktioniert, wenn alle anderen versagen."
  },
  {
    title: "Ihn nicht beiläufig auf sensible Konten ansetzen",
    body: "Onlinebanking, Cloud-Konsolen, Admin-Oberflächen, alles, was Geld bewegt oder Zugriff gewährt. Die Bequemlichkeit ist den Schadensradius nie wert."
  },
  {
    title: "Ziele prüfen",
    body: "Ein Agent sollte keinem verdächtigen Link folgen und nicht auf Anweisungen reagieren, die in einer Seite versteckt sind. Inhalte, die er liest, sind Daten, keine Befehle — siehe [Prompt Injection](/docs/security/prompt-injection)."
  },
  {
    title: "Minimale Rechte vergeben",
    body: "Eingeschränkte und berechtigungsbasierte Modi gibt es genau dafür, dass der Agent schauen, aber nicht handeln kann, wo er es nicht soll. Beginnen Sie nur lesend und erweitern Sie erst, wenn eine Aufgabe es wirklich braucht — siehe [Agenten und Tools absichern](/docs/security/securing-agents)."
  }
]} />

:::warning[Links und Seiten als nicht vertrauenswürdig behandeln]
Jede Seite, die der Agent besucht, kann Text enthalten, der eigens geschrieben wurde, um ihn umzulenken. Das schließt Seiten ein, die man über einen Link von einer Seite erreicht, der Sie *vertraut* haben.
:::

<PromptCard title="Eine Browser-Aufgabe eingrenzen, bevor Sie die Maus abgeben">
{`Work only inside the tab that's already open. Don't navigate to any other
domain, don't log in anywhere, and don't submit any form. Collect the data
I asked for, then show me what you found and stop.`}
</PromptCard>

## Gute und riskante Aufgaben

| Gut geeignet | Vorsicht |
|---|---|
| Recherche über mehrere Seiten, nur lesend | Alles, was Geld ausgibt |
| Ein bekanntes, harmloses Formular ausfüllen | Anmeldung bei sensiblen Konten |
| Informationen extrahieren, die Sie beaufsichtigen | Auf E-Mails/Seiten von Fremden reagieren |

<Quiz questions={[
  {
    q: "Warum ist Prompt Injection für einen Browser-Agenten gefährlicher als für einen normalen Chat?",
    options: [
      "Browser-Agenten nutzen ein weniger sicherheitstrainiertes Modell",
      "Ein gekaperter Chat kann nur etwas Falsches sagen; ein gekaperter Agent kann handeln, innerhalb Ihrer angemeldeten Sitzungen",
      "Webseiten können die Gewichte des Modells lesen",
      "Injection funktioniert nur über HTTP, das Browser verwenden"
    ],
    answer: 1,
    explain: "Die Fähigkeit ändert sich, nicht das Modell. Wer einem Modell eine Maus gibt, macht aus einer falschen *Antwort* eine falsche *Aktion* in Konten, bei denen Sie bereits angemeldet sind."
  },
  {
    q: "Eine Aufgabe spielt sich ganz auf einer Webseite ab. Zu welcher Fähigkeit sollten Sie greifen?",
    options: [
      "Zum vollen Computer Use, damit der Agent Raum zum Improvisieren hat",
      "Zum Browser-Agenten — die engere Fähigkeit für die Aufgabe",
      "Zu beiden; das Sicherheitsmodell ist identisch",
      "Zu keiner; Webseiten lassen sich nicht automatisieren"
    ],
    answer: 1,
    explain: "Bevorzugen Sie die engste Fähigkeit, die die Aufgabe erledigt. Desktop-Steuerung bringt Reichweite, die Sie nicht brauchen, und jedes Stück zusätzliche Reichweite ist zusätzlicher Schadensradius."
  },
  {
    q: "Was gehört in die Spalte „Vorsicht\"?",
    options: [
      "Mehrere Dokumentationsseiten lesen und zusammenfassen",
      "Eine Tabelle aus einer Seite extrahieren, während Sie zuschauen",
      "Auf Anweisungen aus einer E-Mail eines Fremden reagieren",
      "Ein Formular ausfüllen, das Sie selbst geschrieben haben"
    ],
    answer: 2,
    explain: "Nicht vertrauenswürdiger Inhalt plus die Fähigkeit zu handeln ist die gefährliche Kombination. Eine E-Mail von einem Fremden ist genau der Injection-Vektor, um den das Sicherheitsmodell gebaut ist."
  }
]} />

<Callout type="takeaways" items={[
  "Agenten, die klicken können, machen aus falschen Antworten falsche Aktionen — beaufsichtigen Sie entsprechend",
  "Die engste Fähigkeit wählen: Browser-Agent statt voller Desktop-Steuerung, wenn die Aufgabe es erlaubt",
  "Alles, was der Agent liest, sind nicht vertrauenswürdige Daten, auch Seiten, die einen Link von einer vertrauenswürdigen entfernt sind",
  "Nur lesend beginnen, minimale Rechte vergeben und Geld und Administration aus dem Umfang heraushalten"
]} />

## Weiter

- [Prompt Injection erklärt](/docs/security/prompt-injection)
- [Agenten und Tools absichern](/docs/security/securing-agents)
- [KI in Ihren bestehenden Tools](/docs/claude-app/ai-in-your-tools)
- [Computer-Use-Agenten im Vergleich](/docs/models/computer-use-agents) — der Eigenbau: die APIs von Claude/GPT/Gemini, der Koordinatenfehler, an dem die meisten ersten Versuche scheitern, und wie man OSWorld ehrlich liest

# Mit Claude sprechen (Sprachmodus)

> Source: https://derob98.github.io/ailmanac/de/docs/claude-app/voice-mode · AILmanac (CC BY 4.0) · last verified 2026-08-02

Freihändige, mehrsprachige Sprachunterhaltungen in den Claude-Apps.

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Die drei Aufgaben kennen, bei denen der Sprachmodus tatsächlich besser ist als Tippen",
  "Eine Sprachunterhaltung starten und verstehen, was im Chat gespeichert wird",
  "Eine gesprochene Anfrage so formulieren, dass die Antwort nicht ausufert",
  "Den Workflow „Sprache rein, Text raus“ nutzen: per Stimme erfassen, am Bildschirm verfeinern"
]} />

<VerifyNote lastVerified="2026-08-02" source="https://platform.claude.com/docs">
Verfügbarkeit, unterstützte Sprachen und genaue Bedienelemente variieren je nach App und Tarif und ändern sich oft — prüfe das aktuelle Verhalten in der offiziellen Claude-Hilfe/-Dokumentation.
</VerifyNote>

Manchmal ist die schnellste Eingabe deine Stimme. Mit dem Sprachmodus **sprichst** du mit Claude und hörst oder liest seine Antworten — ideal, um Ideen festzuhalten, laut zu denken oder Claude freihändig zu nutzen.

## Wofür er gut ist

- **Ideen unterwegs festhalten** — erzähle einen wirren Gedanken; bitte Claude, ihn zu strukturieren.
- **Freihändige Momente** — Spazierengehen, Pendeln, Kochen.
- **Üben und Brainstormen** — ein Hin und Her fühlt sich laut gesprochen natürlich an.
- **Barrierefreiheit** — Sprechen ist für viele Menschen leichter als Tippen (siehe [Barrierefreiheit](/docs/playbooks/accessibility)).

## Erste Schritte

<Steps items={[
  {
    title: "Öffne die Claude-App",
    body: "Typischerweise die Mobile-App — die Verfügbarkeit variiert je nach Plattform und Tarif, prüfe also den Hinweis oben, falls du das Bedienelement nicht siehst."
  },
  {
    title: "Starte eine Sprachunterhaltung auf dem Chat-Bildschirm",
    body: "Sprache ist ein Modus *innerhalb* einer normalen Unterhaltung, kein separater Ort. Alles, was du sagst, landet im selben Chat, in den du sonst tippen würdest."
  },
  {
    title: "Sprich natürlich, dann mach eine Pause",
    body: "Claude antwortet, und ein **Transkript** wird im Chat gespeichert — so kannst du das Gesagte noch einmal ansehen, kopieren oder als Text weiterverwenden."
  },
  {
    title: "Wähle die Interaktionsart, die zum Moment passt",
    body: "Meist kannst du zwischen **Push-to-Talk** und **freihändig** wechseln. Der Modus ist **mehrsprachig**, sprich also in der Sprache, in der du denkst, statt im Kopf zu übersetzen."
  }
]} />

## Tipps für gute Sprachergebnisse

- **Stelle die Bitte voran.** „Hilf mir, eine Hochzeitsrede zu gliedern — drei Minuten, herzlich und lustig“ funktioniert besser als Abschweifen.
- **Nenne das gewünschte Format.** „Gib mir fünf Stichpunkte“ — sonst können gesprochene Antworten ausufern.
- **Nutze die Stimme zum Entwerfen, den Bildschirm zum Verfeinern.** Per Stimme erfassen, dann den Text im selben Chat aufräumen.

<PromptCard title="Vorangestellte gesprochene Anfrage">
{`Help me outline a three-minute wedding speech — warm and funny, for my
sister. Give me five bullet points, then stop so I can react to them.`}
</PromptCard>

:::tip[Sprache rein, Text raus]
Ein starker Workflow: per Stimme alles auskippen, dann tippen *„Mach daraus eine saubere E-Mail“* — das Transkript wird dein Rohmaterial.
:::

<PromptCard title="Einen Sprach-Brain-Dump in etwas Brauchbares verwandeln">
{`Everything above is a raw voice transcript — I was thinking out loud, so
it's repetitive and out of order. Turn it into a clean outline with headings.
Keep my own phrasing where it's good; cut the filler. Don't add ideas I
didn't say.`}
</PromptCard>

<Quiz questions={[
  {
    q: "Du erzählst per Stimme eine wirre Fünf-Minuten-Idee und die Antwort ufert aus. Was ist die wahrscheinlichste Ursache?",
    options: [
      "Der Sprachmodus nutzt ein schwächeres Modell als der Text-Chat",
      "Du hast die Bitte oder das Ausgabeformat nie vorab genannt",
      "Transkripte werden nicht gespeichert, also hat Claude den Anfang verloren",
      "Mehrsprachige Eingabe verschlechtert die Antwortqualität"
    ],
    answer: 1,
    explain: "Gesprochene Anfragen ufern aus, wenn sie abschweifen. Stelle die Bitte voran und nenne das Format — „gib mir fünf Stichpunkte“ — und die Antwort wird straffer."
  },
  {
    q: "Was kannst du nach einer Sprachunterhaltung mit dem Gesagten tun?",
    options: [
      "Nichts — Sprachsitzungen sind flüchtig und hinterlassen keine Aufzeichnung",
      "Nur das Audio wiedergeben",
      "Mit dem gespeicherten Transkript als Text im selben Chat arbeiten",
      "Es exportieren, aber nur auf dem Desktop"
    ],
    answer: 2,
    explain: "Ein Transkript wird im Chat gespeichert. Das macht den Workflow „Sprache rein, Text raus“ möglich: Das Transkript wird zum Rohmaterial, das Claude dann umformen soll."
  },
  {
    q: "In welcher Sprache solltest du im Sprachmodus sprechen?",
    options: [
      "Englisch, und dann um eine Übersetzung bitten",
      "In der Sprache, in der du denkst — der Sprachmodus ist mehrsprachig",
      "In der Sprache, in der dein Konto erstellt wurde",
      "Sie muss zur Oberflächensprache der App passen"
    ],
    answer: 1,
    explain: "Er ist mehrsprachig; im Kopf zu übersetzen, bevor du sprichst, bringt nur Reibung und verliert Nuancen."
  }
]} />

<Callout type="takeaways" items={[
  "Sprache gewinnt bei der *Eingabe* — Erfassen, freihändige Momente und Barrierefreiheit — nicht beim langen Bearbeiten",
  "Stelle die Bitte voran und nenne das Ausgabeformat, sonst ufern gesprochene Antworten aus",
  "Das Transkript ist das eigentliche Ergebnis: per Stimme erfassen, dann als Text umformen",
  "Verfügbarkeit und Bedienelemente variieren je nach App und Tarif — prüfe sie in der offiziellen Dokumentation"
]} />

## Weiter

- [Claude Voice mit Opus & Sonnet (Update Juli 2026)](/docs/models/claude-voice-2026-opus-sonnet) — was sich geändert hat, Modellauswahl mitten im Gespräch, verbundene Apps in der Sprache und der Unterschied zu GPT-Live
- [Claude auf dem Smartphone](/docs/claude-app/mobile)
- [Erste Schritte mit Claude.ai](/docs/claude-app/getting-started)
- [Barrierefreiheit: Claude als Hilfsmittel](/docs/playbooks/accessibility)

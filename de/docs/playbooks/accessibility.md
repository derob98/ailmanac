# Barrierefreiheit: Claude als Hilfsmittel

> Source: https://derob98.github.io/ailmanac/de/docs/playbooks/accessibility · AILmanac (CC BY 4.0)

Claude bei Legasthenie, Sehschwäche, Neurodivergenz und beim Sprachenlernen nutzen.

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Fünf Wege nennen, wie Claude als Hilfsmittel dienen kann: Leselast, Sehschwäche, Konzentration, Sprachenlernen und Schreibangst",
  "Drei fertige Prompts kopieren, die Texte an dein Tempo, Format und deine Sprache anpassen",
  "Die Grenzen kennen: eine Hilfe, kein Arzt, und du entscheidest, was du teilst"
]} />

Eine der sinnvollsten Anwendungen von KI bekommt am wenigsten Aufmerksamkeit: als **Hilfsmittel**. Claude kann Informationen an *dich* anpassen – an dein Tempo, dein Format, deine Sprache – und so wirklich für Chancengleichheit sorgen.

## Wie Claude hilft

- **Legasthenie / Leselast** – „schreib das in kurzen, einfachen Sätzen um“, „fasse die wichtigsten Punkte zusammen“, „erkläre das in einfacher Sprache“.
- **Sehschwäche** – kombiniere es mit dem [Sprachmodus](/docs/claude-app/voice-mode), um zuzuhören und zu diktieren; bitte um sauberen, gut strukturierten Text, mit dem Screenreader gut zurechtkommen. Wenn du die CLI nutzt: Claude Code hat einen eigenen [Screenreader-Modus und Einstellungen zur Barrierefreiheit](/docs/claude-code/accessibility).
- **Neurodivergenz / Konzentration (ADHS usw.)** – „mach daraus eine Checkliste“, „was ist der eine nächste Schritt?“, verwandle eine Textwand in einen klaren Plan, entwirf die E-Mail, bei der du feststeckst.
- **Sprachlernende** – übersetzen, vereinfachen, Redewendungen erklären, Konversation üben oder denselben Gedanken auf verschiedenen Schwierigkeitsstufen bekommen.
- **Angst vor dem Schreiben** – hol dir einen wertfreien ersten Entwurf, auf den du reagieren kannst, das senkt die Einstiegshürde.

## Prompts zum Ausprobieren

Ersetze den Teil in geschweiften Klammern durch deinen eigenen Text.

<PromptCard title="Leicht lesbar machen">{`Rewrite this so it's easy to read: short sentences, simple words, one idea per
line. Keep all the meaning. Text: {paste}`}</PromptCard>

<PromptCard title="In eine Checkliste verwandeln">{`Turn this into a step-by-step checklist with the single most important step
marked. {paste}`}</PromptCard>

<PromptCard title="In deiner Sprache lernen">{`Explain this in {your language}, then give me 3 phrases to practice.`}</PromptCard>

## Denk daran

- **Es ist eine Hilfe, kein Arzt.** Bei gesundheitlichen, medizinischen oder rechtlichen Entscheidungen wende dich an eine Fachperson – prüfe alles Wichtige ([Verantwortungsvolle Nutzung](/docs/security/responsible-use)).
- **Sprache und Mobilgerät** machen es überall verfügbar ([Sprachmodus](/docs/claude-app/voice-mode), [Mobil](/docs/claude-app/mobile)).
- **Deine Daten gehören dir** – teile nur, womit du dich wohlfühlst ([Datenschutz](/docs/foundations/privacy)).

:::tip[Die Website selbst]
Auch AILmanac will barrierefrei sein – klare Sprache, Niveau-Badges, per Tastatur bedienbar, guter Kontrast. Du hast ein Problem mit der Barrierefreiheit gefunden? [Sag es uns](/docs/contribute/contribute-in-10-minutes).
:::

<Quiz title="Teste dich" questions={[
  {q: "Du hast eine Sehschwäche und nutzt Claude Code meist im Terminal. Worauf verweist dich diese Seite?", options: ["Auf nichts: Die CLI ist nicht barrierefrei", "Auf den eigenen Screenreader-Modus und die Barrierefreiheits-Einstellungen von Claude Code, dazu den Sprachmodus zum Zuhören und Diktieren", "Nur auf die mobile App"], answer: 1, explain: "Die Seite verbindet den Sprachmodus mit sauberem, screenreader-freundlichem Text und verlinkt für CLI-Nutzer den Screenreader-Modus und die Einstellungen von Claude Code."},
  {q: "Eine Textwand hindert dich daran, mit einer Aufgabe zu beginnen. Welches Prompt-Muster dieser Seite passt am besten?", options: ["Um eine längere, ausführlichere Version bitten", "Claude bitten, daraus eine Checkliste zu machen und den einen nächsten Schritt zu nennen", "Claude bitten, sie in eine andere Sprache zu übersetzen"], answer: 1, explain: "Für Konzentration und Neurodivergenz schlägt die Seite „mach daraus eine Checkliste“ und „was ist der eine nächste Schritt?“ vor."},
  {q: "Claude hat dir einen Brief über eine medizinische Entscheidung vereinfacht. Was solltest du tun, bevor du danach handelst?", options: ["Direkt danach handeln: Die Vereinfachung behält den ganzen Sinn", "Alles Wichtige mit einer Fachperson prüfen: Claude ist eine Hilfe, kein Arzt", "Claude bitten, die eigene Antwort zu bestätigen"], answer: 1, explain: "Die Seite sagt es deutlich: Bei gesundheitlichen, medizinischen oder rechtlichen Entscheidungen eine Fachperson fragen und alles Wichtige prüfen."}
]} />

<Callout type="takeaways" items={[
  "Claude kann Informationen an dein Tempo, Format und deine Sprache anpassen – ein Hilfsmittel, das wirklich für Chancengleichheit sorgt.",
  "Bitte um die Form, die du brauchst: kurze Sätze, eine Checkliste mit einem nächsten Schritt oder denselben Gedanken auf anderem Niveau oder in anderer Sprache.",
  "Sprachmodus und der Screenreader-Modus von Claude Code helfen bei Sehschwäche; mobil ist alles überall verfügbar.",
  "Es ist eine Hilfe, kein Arzt: Prüfe wichtige Entscheidungen und teile nur, womit du dich wohlfühlst."
]} />

## Weiter

- [Mit Claude sprechen (Sprachmodus)](/docs/claude-app/voice-mode)
- [Barrierefreiheit in Claude Code (Screenreader-Modus)](/docs/claude-code/accessibility)
- [Lernen und Studieren](/docs/playbooks/learning)
- [Produktivität im Alltag](/docs/playbooks/productivity)

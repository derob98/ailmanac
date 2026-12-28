# Von ChatGPT zu Claude wechseln

> Source: https://derob98.github.io/ailmanac/de/docs/models/claude-for-chatgpt-users · AILmanac (CC BY 4.0) · last verified 2026-12-23

Von ChatGPT zu Claude wechseln, ohne bei null anzufangen: was mitkommt (Memory, Anweisungen, Projects, Custom GPTs, Chatverlauf), was du von Hand neu aufbauen musst, der offizielle Memory-Import und ein Migrationsplan für eine Stunde.

<LevelBadge level="beginner" />

Du nutzt ChatGPT seit einem Jahr oder länger. Es kennt deinen Job, deinen Ton, die Projekte, zu denen du immer wieder zurückkehrst. Beim Wechsel fühlt es sich an, als würdest du das alles verlieren. Das meiste verlierst du nicht. **Einiges** zieht über einen offiziellen Import um, einiges baust du in etwa zehn Minuten neu auf, und ein Teil (dein vollständiger Chatverlauf) zieht gar nicht um. Zu wissen, was was ist, ist die ganze Migration.

<Callout type="objectives" items={[
  "Wissen, welche ChatGPT-Inhalte automatisch mitkommen, welche du neu aufbaust und welche zurückbleiben",
  "Den offiziellen Memory-Import von Claude ausführen und prüfen, was tatsächlich übernommen wurde",
  "Deine benutzerdefinierten Anweisungen, Projects und Custom GPTs in ihre Claude-Entsprechungen überführen",
  "Deinen gesamten ChatGPT-Verlauf sichern, bevor du irgendetwas kündigst",
]} />

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
Das Hilfezentrum von Anthropic nennt den Memory-Import für die Tarife Free, Pro, Max, Ultra, Team und Enterprise im Web und in Claude Desktop, mit Ausnahme von Enterprise-Organisationen, die noch die alte Memory-Funktion nutzen. Anthropic bezeichnet den Import als **experimentell**: Claude "may not always successfully incorporate imported memories" (übernimmt importierte Erinnerungen möglicherweise nicht immer erfolgreich). Die Menünamen unterscheiden sich zwischen dem aktualisierten Einstellungslayout (**Settings → Your Claude**) und dem älteren (**Settings → Memory**). Tarife und Menüs ändern sich, prüfe also die verlinkte Seite, bevor du dich darauf verlässt.
</VerifyNote>

## Die Migrationskarte

Jeder ChatGPT-Bestandteil gehört in einen von drei Bereichen:

| Was du in ChatGPT hast | Wo es in Claude landet | Wie es umzieht |
| --- | --- | --- |
| **Memory** (was ChatGPT über dich gelernt hat) | Claudes [Memory](/docs/claude-app/memory) | **Offizieller Import**: Export-Prompt in ChatGPT, Einfügen in Claude |
| **Benutzerdefinierte Anweisungen** | **Instructions** unter Settings → Your Claude ([benutzerdefinierte Anweisungen](/docs/claude-app/custom-instructions)) | **Kopieren und Einfügen**: etwa 2 Minuten |
| **Projects** (Dateien + Anweisungen) | Claude-[Projects](/docs/claude-app/projects) (Wissen + Projektanweisungen) | **Neu aufbauen**: Dateien erneut hochladen, Anweisungen einfügen |
| **Custom GPTs** | Ein Claude-**Project** (für eine Persona mit Referenzdateien) oder ein **Skill** (für ein wiederholbares Verfahren) | **Neu aufbauen**: Anweisungen des GPT einfügen, seine Wissensdateien erneut hochladen |
| **GPT Actions** (Aufrufe externer APIs) | [Konnektoren](/docs/claude-app/connectors) (MCP) | **Neu aufbauen**: einen Konnektor für denselben Dienst finden oder einrichten |
| **Canvas** | [Artifacts](/docs/claude-app/artifacts) | Nichts umzuziehen: es ist dieselbe Idee |
| **Vollständiger Chatverlauf** | Wird nicht importiert | **Bleibt zurück**: als Backup exportieren und aufbewahren |

Der Import deckt also die erste Zeile ab, und nur diese. Alles andere ist deine Aufgabe, und meistens ist es Kopieren und Einfügen.

```mermaid
flowchart LR
  A[ChatGPT] --> B[Memory]
  A --> C[Custom instructions]
  A --> D[Projects and Custom GPTs]
  A --> E[Chat history]
  B -->|official import| F[Claude memory]
  C -->|copy-paste| G[Instructions in Settings]
  D -->|rebuild| H[Claude Projects or Skills]
  E -->|data export| I[Local backup only]
```

## Schritt 0: ChatGPT sichern, bevor du etwas anfasst

Mach das zuerst, auch wenn du glaubst, du schaust nie wieder hinein. Deine alten Chats sind der eine Bestandteil, den kein Import mitnimmt, und nach dem Löschen des Kontos bekommst du sie nicht zurück.

<Steps items={[
  {title: "Den Export anfordern", body: "Im Web: Profilmenü → Settings → Data controls → unter Export data auf Export klicken, dann Confirm export. Die iOS- und Android-Apps haben dieselbe Option unter Data controls."},
  {title: "Auf die E-Mail warten (kann Tage dauern)", body: "OpenAI sagt, dass der Export bis zu 7 Tage brauchen kann und der Download-Link 24 Stunden nach Erhalt abläuft. Lade ihn sofort herunter, sobald er ankommt, und bleibe dabei im selben Konto angemeldet."},
  {title: "Prüfen, ob sich die ZIP-Datei öffnen lässt", body: "Deine Unterhaltungen liegen als JSON in der ZIP-Datei, und größere Exporte teilen sie auf mehrere nummerierte Dateien auf. Lässt sich die ZIP-Datei nicht entpacken, empfiehlt OpenAI, die Daten stattdessen über sein Privacy Portal anzufordern."},
  {title: "Privat halten", body: "Der Export enthält alles, was du je in ChatGPT eingegeben hast. Bewahre ihn wie eine Passwortdatei auf, nicht in einem geteilten Ordner."},
]} />

<VerifyNote lastVerified="2026-12-23" source="https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data">
Hilfezentrum von OpenAI: Der Selbstbedienungs-Export ist bei ChatGPT Free, Go, Plus, Pro und berechtigten Edu-Workspaces verfügbar, aber **nicht** bei ChatGPT Business, Enterprise oder ChatGPT for Healthcare-Workspaces, wo du den Workspace-Inhaber fragen musst. Ein Export kann bereits gelöschte Chats nicht wiederherstellen.
</VerifyNote>

:::tip[Dein Verlauf ist in Claude trotzdem nützlich, aber selektiv]
In Claude gibt es keinen Button „alle meine Chats importieren". Aber eine Handvoll alter Unterhaltungen kann viel wert sein: der lange Thread, in dem du deine Preise erarbeitet hast, oder der mit deinen Redaktionsregeln. Kopiere sie in eine Textdatei und füge sie dem Wissen des passenden Claude-Projects hinzu. Lade nicht den gesamten Export hoch. Ein riesiger Haufen alter Chats gibt Claude viel Rauschen und sehr wenig Signal.
:::

## Schritt 1: Memory importieren (5 Minuten)

Claude hat dafür einen eingebauten Ablauf. Du musst den Export-Prompt nicht selbst schreiben: Claude liefert einen, der den anderen Assistenten bittet, alles, was er über dich gespeichert hat, in einem einzigen Codeblock aufzulisten.

<Steps items={[
  {title: "Den Import-Ablauf in Claude öffnen", body: "Settings → Your Claude (oder Settings → Memory im älteren Layout) → Import. Er zeigt den von Anthropic empfohlenen Export-Prompt und ein Textfeld."},
  {title: "Diesen Prompt in ChatGPT ausführen", body: "Füge ihn in einen neuen ChatGPT-Chat ein. Lies die Ausgabe, bevor du sie kopierst: Das ist deine Chance, Sensibles oder Veraltetes zu löschen, etwa einen alten Job oder deine Privatadresse."},
  {title: "Das Ergebnis in Claude einfügen", body: "Füge es in das Textfeld ein und wähle Add to memory. Claude extrahiert die wichtigsten Informationen und speichert sie als einzelne Memory-Einträge, die du im Memory-Bereich prüfen kannst."},
  {title: "Prüfen, was tatsächlich übernommen wurde", body: "Wähle See what Claude learned about you oder frage in einem neuen Chat: \"I updated my memory. What did you learn about me?\" Vergleiche die Antwort mit dem, was du eingefügt hast."},
]} />

Was du von der Prüfung erwarten kannst:

- **Berufliche Details bleiben, persönliche Nebensächlichkeiten vielleicht nicht.** Anthropic sagt, dass Claudes Memory sich auf arbeitsbezogene Themen konzentriert, sodass Claude persönliche Details ohne Bezug zur Arbeit verwerfen kann. Das ist Absicht, kein Fehler.
- **Fehlt etwas Wichtiges?** Füge es von Hand hinzu: Wähle in Settings → Your Claude neben Claudes Memory Open und nutze das Feld „Tell Claude what to change", oder bitte Claude einfach im Chat darum.
- **Importe können auch etwas verfehlen.** Die Funktion ist als experimentell gekennzeichnet. Wenn eine Korrektur aus ChatGPT wichtig ist („Zahlen in Finanzzusammenfassungen nie runden"), verlass dich nicht darauf, dass das Memory sie mitnimmt. Schreibe sie in deine Anweisungen (Schritt 2), wo sie in jedem Chat gilt.

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
Derselbe Hilfeartikel behandelt die Gegenrichtung. Du kannst Claude bitten, seine Erinnerungen an dich wörtlich auszugeben oder sie im Web und in Claude Desktop unter Settings → Your Claude → Export memory als .zip mit Markdown-Dateien herunterzuladen. In den Tarifen Team und Enterprise erscheint die Option nur, wenn die Organisation den Mitgliedern erlaubt, ihre eigenen Daten zu exportieren. Du sitzt also nicht fest: Der Wechsel funktioniert in beide Richtungen.
</VerifyNote>

## Schritt 2: Benutzerdefinierte Anweisungen übertragen (2 Minuten)

Die benutzerdefinierten Anweisungen von ChatGPT entsprechen Claudes kontoweiten **Instructions**: Settings → Your Claude → Instructions (im älteren Layout „Instructions for Claude"). Anthropic sagt, dass alles, was du dort einträgst, für alle deine Unterhaltungen mit Claude gilt.

Füge nicht blind ein. Für ChatGPT geschriebene Anweisungen enthalten oft Umgehungen für ChatGPT-Eigenheiten, die du vielleicht nicht mehr brauchst, und jede unnötige Regel macht die anderen schwerer befolgbar. Lass Claude zuerst eine Bereinigung vornehmen:

<PromptCard title="Clean up ChatGPT custom instructions for Claude">{`Below are the custom instructions I used in ChatGPT. I'm moving them into
Claude's account-wide Instructions.

1. Keep everything about who I am, what I work on, and how I want answers
   formatted.
2. Flag any rule that looks like a workaround for one specific assistant's
   quirks, and ask me whether I still want it.
3. Merge duplicates and resolve contradictions (ask me if unsure).
4. Return the final version as plain text, under 200 words.

<chatgpt_instructions>
[paste your ChatGPT custom instructions here]
</chatgpt_instructions>`}</PromptCard>

Die `<chatgpt_instructions>`-Tags sind keine Magie. Sie markieren nur klar, wo dein eingefügter Text beginnt und endet, eine Gewohnheit, die mit Claude gut funktioniert ([XML-Tags](/docs/prompting/xml-tags)).

## Schritt 3: Projects und Custom GPTs neu aufbauen (je 10 Minuten)

### Ein ChatGPT-Project → ein Claude-Project

Das ist fast dasselbe: ein Workspace mit eigenen Dateien, Anweisungen und Chats. Lege ein Claude-Project an, lade dieselben Dateien in sein Wissen hoch und füge die Anweisungen des Projects unter **Set project instructions** ein. Ein Unterschied, den du kennen solltest: Anthropic weist darauf hin, dass der Kontext in einem Claude-Project **nicht zwischen Chats geteilt wird**, sofern er nicht im Projektwissen steht. Alles, was ein Chat herausfindet und der nächste braucht, gehört daher in eine Wissensdatei.

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/9517075-what-are-projects">
Projects sind in allen Tarifen verfügbar, auch in Free, wo du bis zu fünf anlegen kannst. Eine überarbeitete Version (eine Unterhaltung, die Arbeit in parallele Cloud-Threads aufteilt) wird als Beta für Pro, Max und Ultra ausgerollt, wobei Team- und Enterprise-Inhaber steuern, ob sie aktiv ist. Die Schritte auf dieser Seite beschreiben klassische Projects. Siehe [Projects](/docs/claude-app/projects) für beide Versionen.
</VerifyNote>

### Ein Custom GPT → ein Project oder ein Skill

Ein Custom GPT bündelt drei Dinge: Anweisungen, Wissensdateien und manchmal Actions. In Claude verteilen sie sich danach, *wofür* der GPT gedacht war:

- **Eine Persona mit Referenzmaterial** („unser Brand-Voice-Redakteur, der unseren Styleguide kennt") → ein **Project**. Die Anweisungen des GPT werden zu Projektanweisungen, seine Wissensdateien zum Projektwissen.
- **Ein wiederholbares Verfahren** („Besprechungsnotizen in unser Standard-Zusammenfassungsformat bringen") → ein **Skill**. Anthropic beschreibt Skills als Ordner mit Anweisungen, Skripten und Ressourcen, die Claude lädt, wenn sie für die Aufgabe relevant sind. Dafür öffnest du keinen speziellen Chat: Claude greift ihn automatisch auf. Siehe [Skills & Plugins](/docs/power-user/skills-and-plugins).
- **Actions, die eine externe API aufrufen** → ein [Konnektor](/docs/claude-app/connectors). Es gibt keine automatische Umwandlung. Existiert ein Konnektor für denselben Dienst, nutze ihn. Andernfalls ist das eine Entwickleraufgabe ([MCP](/docs/api/mcp)).

Wenn du den GPT selbst gebaut hast, stehen seine Anweisungen im Tab Configure des GPT-Editors. Kopiere sie heraus, bevor du dein Abo kündigst. (OpenAI stellt Custom GPTs ohnehin zugunsten von Plugins ein, siehe [ChatGPT für Claude-Nutzer](/docs/models/chatgpt-for-claude-users).)

<PromptCard title="Convert a Custom GPT's instructions into Claude project instructions">{`Here are the instructions from a Custom GPT I built in ChatGPT. Rewrite them
as Claude project instructions:

- Keep the role, the audience, the output format and every hard rule.
- Remove references to GPT-specific features (Actions, the GPT store,
  "conversation starters").
- If the instructions assume files I uploaded, list which files I should
  add to the project knowledge.
- If this is really a repeatable step-by-step procedure rather than a
  persona, tell me it would work better as a Skill, and why.

<gpt_instructions>
[paste the GPT's instructions here]
</gpt_instructions>`}</PromptCard>

## Schritt 4: Die Gewohnheiten, die sich ändern

Deine Prompting-Fähigkeiten übertragen sich größtenteils: klarer Kontext, Beispiele und ein angegebenes Ausgabeformat funktionieren bei jedem Modell. Der [Portierungsleitfaden](/docs/models/porting-prompts-across-models) behandelt die Details. Einiges fühlt sich in der ersten Woche anders an:

- **Wähle das Modell nach der Aufgabe, nicht nach dem Namen.** Claudes App hat eine eigene Modellauswahl, und das Angebot ändert sich. Schau in [Welches Claude soll ich nutzen?](/docs/start-here/which-claude) und [Modelle & Preise](/docs/whats-new/models-and-pricing), statt „das Modell, das ich in ChatGPT genutzt habe" einem Claude-Namen zuzuordnen.
- **Gib ihm das ganze Dokument.** Wenn du lange Dateien für ChatGPT zerstückelt hast, versuche zuerst, alles einzufügen oder hochzuladen. Siehe [langer Kontext](/docs/prompting/long-context), wie du es strukturierst.
- **Frag nach dem Artifact.** Wo du Canvas öffnen würdest, bitte Claude um ein Dokument, eine Seite oder eine kleine App, und sie öffnet sich als [Artifact](/docs/claude-app/artifacts), das du iterativ weiterentwickeln kannst.
- **Nutzungslimits funktionieren anders.** Claude-Tarife messen die Nutzung auf ihre eigene Weise, sodass eine intensive ChatGPT-Routine an anderen Stellen an Limits stoßen kann. Siehe [Tarife & Abrechnung](/docs/claude-app/plans-and-billing).

## Deine Migrations-Checkliste für eine Stunde

<Steps items={[
  {title: "Minute 0: den ChatGPT-Datenexport anfordern", body: "Er kann Tage brauchen, also starte damit zuerst und arbeite weiter."},
  {title: "Minute 5: Memory importieren", body: "Settings → Your Claude → Import, den Prompt in ChatGPT ausführen, prüfen und schwärzen, zurückfügen, dann Claude fragen, was es gelernt hat."},
  {title: "Minute 15: benutzerdefinierte Anweisungen übertragen", body: "Mit dem Prompt oben bereinigen und in Instructions einfügen."},
  {title: "Minute 20: deine zwei oder drei meistgenutzten Projects oder GPTs neu aufbauen", body: "Nicht alle. Baue die neu, die du letzte Woche geöffnet hast. Der Rest kann warten, bis du ihn wirklich vermisst."},
  {title: "Woche 1: beide parallel nutzen", body: "Behalte ChatGPT eine Woche lang. Jedes Mal, wenn Claude etwas falsch macht, das ChatGPT richtig gemacht hat, finde die fehlende Anweisung, Datei oder Erinnerung und füge sie hinzu."},
  {title: "Wenn der Export ankommt: innerhalb von 24 Stunden herunterladen", body: "Prüfe, dass er sich öffnen lässt, und bewahre ihn privat auf. Erst dann kündige oder lösche etwas auf der ChatGPT-Seite."},
]} />

<Quiz questions={[
  {q: "Welchen ChatGPT-Bestandteil übernimmt der offizielle Import-Ablauf von Claude?", options: ["Deinen vollständigen Chatverlauf", "Dein Memory: was der Assistent über dich gelernt hat", "Deine Custom GPTs", "Deine Projects und ihre Dateien"], answer: 1, explain: "Der eingebaute Import deckt nur das Memory ab. Anweisungen, Projects und Custom GPTs baust du per Kopieren und Einfügen neu auf, und der Chatverlauf bleibt in deinem ChatGPT-Datenexport."},
  {q: "Du importierst dein Memory, und Claude erwähnt dein Hobby, Oldtimer-Fahrräder zu restaurieren, nicht. Was ist der wahrscheinliche Grund?", options: ["Der Import ist fehlgeschlagen und muss wiederholt werden", "Claudes Memory konzentriert sich auf arbeitsbezogene Themen, daher werden unzusammenhängende persönliche Details möglicherweise nicht behalten", "Kostenlose Tarife können kein Memory importieren", "Memory aktualisiert sich erst nach 30 Tagen"], answer: 1, explain: "Anthropic sagt, dass Claudes Memory darauf ausgelegt ist, sich auf Arbeitsthemen zu konzentrieren, und importierte persönliche Details ohne Arbeitsbezug möglicherweise nicht behält. Füge es von Hand hinzu, wenn es wichtig ist."},
  {q: "Ein Custom GPT bringt Besprechungsnotizen in das Standard-Zusammenfassungsformat deines Teams. Was ist seine beste Entsprechung in Claude?", options: ["Ein Memory-Eintrag", "Ein Skill, weil es ein wiederholbares Verfahren ist", "Ein Stil", "Ein Konnektor"], answer: 1, explain: "Ein wiederholbares Verfahren Schritt für Schritt passt zu einem Skill, den Claude lädt, wenn die Aufgabe es verlangt. Eine Persona mit Referenzdateien passt besser zu einem Project."},
]} />

<Callout type="takeaways" items={[
  "Starte zuerst den ChatGPT-Datenexport. Er ist die einzige Kopie deines Chatverlaufs, kann Tage brauchen, und der Link läuft nach 24 Stunden ab.",
  "Memory zieht über den offiziellen Import um. Prüfe und schwärze den Export, bevor du ihn einfügst, und frage dann Claude, was es gelernt hat.",
  "Benutzerdefinierte Anweisungen, Projects und Custom GPTs ziehen per Kopieren und Einfügen plus Bereinigungs-Prompt um. Baue nur die neu auf, die du wirklich nutzt.",
  "Alles, was immer gelten muss, gehört in Instructions oder Projektanweisungen, nicht in importiertes Memory, das experimentell ist.",
]} />

## Quellen

- [Import and export your memory from Claude — Claude Help Center](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude): Tarife, die Import-Schritte, der Hinweis auf den Arbeitsfokus und der Memory-Export.
- [Use Claude's personalization features — Claude Help Center](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features): kontoweite Instructions im Vergleich zu Projektanweisungen und Skills.
- [What are projects? — Claude Help Center](https://support.claude.com/en/articles/9517075-what-are-projects): Projects in jedem Tarif, Projektwissen und das Beta-Redesign.
- [What are skills? — Claude Help Center](https://support.claude.com/en/articles/12512176-what-are-skills): was ein Skill ist und wie Claude ihn lädt.
- [Exporting your ChatGPT history and data — OpenAI Help Center](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data): Export-Schritte, die Fristen von 7 Tagen und 24 Stunden und welche Tarife exportieren können.

## Weiter

- **Den Wechsel festigen** → [Benutzerdefinierte Anweisungen](/docs/claude-app/custom-instructions) · [Projects](/docs/claude-app/projects) · [Memory über Chats hinweg](/docs/claude-app/memory)
- **Auch deine Prompts mitnehmen** → [Prompts zwischen Modellen portieren](/docs/models/porting-prompts-across-models)
- **Nutzt du noch beide?** → [ChatGPT für Claude-Nutzer](/docs/models/chatgpt-for-claude-users), dieselbe Karte in der Gegenrichtung gelesen

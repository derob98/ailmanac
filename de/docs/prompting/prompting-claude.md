# Prompting speziell für Claude

> Source: https://derob98.github.io/ailmanac/de/docs/prompting/prompting-claude · AILmanac (CC BY 4.0) · last verified 2026-09-30

Was wirklich Claude-spezifisch ist vs. universell.

<LevelBadge level="intermediate" />

<VerifyNote lastVerified="2026-09-30" source="https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices">
Anthropics Prompt-Engineering-Leitfaden ändert sich mit jeder Modellgeneration, und der modellspezifische Teil bewegt sich am schnellsten. Zwei Punkte dieser Seite sind versionsabhängig: vorbefüllte letzte Assistant-Turns liefern bei Claude 4.6 und späteren Modellen einen 400-Fehler, und der Rat, nachdrückliche Formulierungen zurückzunehmen, gilt ab der Generation Opus 4.5/4.6. Prüfe an der Quelle nach, bevor du dich auf einen von beiden verlässt.
</VerifyNote>

Das meiste am [Prompting](/docs/prompting/basics) ist universell. Aber ein paar Techniken sind bei Claude besonders wirksam — und mehrere Gewohnheiten aus älteren Modellen sind heute kontraproduktiv oder werden von der API ganz abgelehnt. Diese Lektion trennt das Signal vom Rauschen: was heute tatsächlich Claude-spezifisch ist.

<Callout type="objectives" items={["Die Claude-spezifischen Techniken erkennen, in die es sich zu investieren lohnt — XML-Tags, Klarheit, Rollen, Thinking und Beispiele", "Die Alt-Modell-Gewohnheiten verlernen (GROSSBUCHSTABEN, Drohungen, überkonstruiertes Scaffolding), die jetzt nach hinten losgehen", "Wissen, dass das Prefilling des letzten Assistant-Turns ab Claude 4.6 abgeschafft ist — und was es ersetzt hat", "Verstehen, was beim Modellwechsel erneut zu prüfen ist"]} />

## Setze bei Claude auf diese

Das sind die Züge, die sich bei Claude am meisten auszahlen. Der erste ist die wertvollste Gewohnheit, die du dir aneignen kannst.

- **[XML-Tags](/docs/prompting/xml-tags).** Claude ist gut auf strukturierte Prompts mit benannten Tags für Eingaben, Anweisungen und Beispiele abgestimmt. Aktuelle Modelle lesen auch saubere Überschriften und Leerraum gut, Tags sind also nicht mehr zwingend — aber sie bleiben der zuverlässigste Weg, die Abschnitte eines langen Prompts voneinander getrennt zu halten.
- **Sei klar und direkt.** Nenne das Ziel, die Beschränkungen und wie „fertig“ aussieht. Claude folgt expliziten Anweisungen genau.
- **Gib ihm eine Rolle** im [System-Prompt](/docs/prompting/system-prompts) — ein Satz genügt, um Ton und Fokus zu verschieben.
- **Lass es bei schwierigen Problemen nachdenken** — bitte um Schritt-für-Schritt-Reasoning oder nutze [Extended Thinking/Effort](/docs/api/thinking-and-effort) bei Reasoning-Modellen (wo du oft *nicht* explizit um CoT bitten musst).
- **Nutze Beispiele** ([Few-Shot](/docs/prompting/few-shot)) für Format und Randfälle. Claude liest Beispiele genau, ein gutes Beispiel schlägt also fünf schlampige.
- **Erlaube ihm, unsicher zu sein.** Eine ausdrückliche Zeile wie „sag es, statt zu raten“ ist einer der billigsten Zuverlässigkeitsgewinne.

### Das Ausgabeformat festlegen — ohne Prefilling

Prefilling — den Anfang von Claudes Antwort vorzugeben, damit es im gewünschten Format fortfährt — war jahrelang *der* Claude-spezifische Format-Hebel. Er ist abgeschafft: **Bei Claude 4.6 und späteren Modellen liefert eine Anfrage, deren letzte Nachricht ein vorbefüllter Assistant-Turn ist, einen 400-Fehler.** Anthropics erklärter Grund: Das Befolgen von Anweisungen ist so weit fortgeschritten, dass die meisten Prefill-Anwendungsfälle es nicht mehr brauchen. Frühere Modelle akzeptieren Prefills weiterhin, und Assistant-Nachrichten *an anderer Stelle* der Unterhaltung — [Few-Shot-Beispiele](/docs/prompting/few-shot), frühere Turns — sind nicht betroffen.

So gelingt die Migration, Altfall für Altfall:

<Steps items={[
  {title: "JSON oder ein Schema erzwingen", body: "Nutze Structured Outputs (/docs/api/structured-output), die die Antwort auf ein Schema beschränken, oder beschreibe einfach die Form — aktuelle Modelle treffen komplexe Schemas zuverlässig, wenn man es ihnen sagt. Für Klassifikation ist ein Tool mit einem Enum-Feld die robusteste Option."},
  {title: "Die Einleitung „Here is the summary:“ loswerden", body: "Setze eine direkte Anweisung in den System-Prompt: direkt antworten, keine Einleitung, nicht mit „Here is“ oder „Based on“ beginnen. Alternativ lässt du das Modell innerhalb eines benannten Tags schreiben und liest nur diesen."},
  {title: "Eine unnötige Verweigerung umgehen", body: "Klares Prompting im User-Turn genügt jetzt; die Kalibrierung von Verweigerungen hat sich deutlich verbessert. Verweigert es trotzdem, muss wahrscheinlich die Bitte selbst umformuliert werden (/docs/api/refusals-and-safety)."},
  {title: "Eine abgeschnittene Antwort fortsetzen", body: "Verlege die Fortsetzung in einen User-Turn, der das Ende des unterbrochenen Textes zitiert und Claude bittet, dort weiterzumachen — oder wiederhole die Anfrage einfach, wenn niemand auf die Latenz achtet."}
]} />

<Callout type="tip" items={["Schnelltest, ob du noch von Prefill abhängst: Durchsuche deine Codebasis nach einem `messages`-Array, dessen letztes Element die Rolle `assistant` hat. Bei Claude 4.6+ ist jedes davon ein 400 in Wartestellung."]} />

## Lass diese alten Gewohnheiten fallen

Neuere, wörtlich folgende Claude-Modelle ändern die Regeln. Tricks, die bei älteren Modellen halfen, stehen jetzt im Weg.

<Callout type="warning" items={["Lass GROSSBUCHSTABEN und Droh-Prompts (\"DU MUSST… SONST\") sein. Aktuelle Modelle reagieren stärker auf den System-Prompt als die Modelle, für die dieser Stil erfunden wurde, daher führt verschärfte Sprache jetzt zu übereifrigen Tool-Aufrufen statt zu Befolgung.", "Überkonstruiere nicht mit aufwendigem \"Jailbreak-artigem\" Scaffolding — klare, ehrliche Anweisungen übertreffen Tricks.", "Stapele nicht alle Techniken auf einmal. Rolle plus XML plus Few-Shot plus Chain-of-Thought plus Schema, alles blind hinzugefügt, ist die häufigste Form von Prompt-Überkonstruktion. Füge eins hinzu, miss, behalte, was geholfen hat.", "Weniger ist oft mehr — ein knapper Prompt schlägt einen wuchernden, der die Bitte begräbt."]} />

## Claude vs. andere Modelle

Die *Prinzipien* übertragen sich (siehe [KI-übergreifende Prompt-Übersetzung](/docs/prompting/cross-ai-translation)), aber ein paar Dinge sind als Claude-spezifisch merkenswert.

<Steps items={[{title: "Standardmäßig XML-Tags zur Strukturierung", body: "Wickle Eingaben, Anweisungen und Beispiele in benannte Tags. Claudes Tag-Affinität macht das zur zuverlässigsten Strukturierungsgewohnheit in langen Prompts."}, {title: "Lege die dauerhaften Regeln in den system-Parameter, nicht in den User-Turn", body: "Anthropics `system` ist ein Request-Parameter auf oberster Ebene, kein Eintrag in `messages` — siehe /docs/prompting/system-prompts. Es ist außerdem der am besten gecachte Teil der Anfrage."}, {title: "Prüfe Ton und Formatierung beim Modellwechsel erneut", body: "Wenn du von Claude weggehst, prüfe Tonintensität und Formatierungshinweise erneut; was hier wörtlich ist, überträgt sich vielleicht nicht sauber."}]} />

<Flashcards title="Claude-spezifische Schnellreferenz" cards={[{front: "Wertvollste Claude-Gewohnheit", back: "Strukturierte Prompts mit benannten XML-Tags für Eingaben, Anweisungen und Beispiele — besonders in langen Prompts."}, {front: "Prefilling des letzten Assistant-Turns", back: "Abgeschafft. Liefert bei Claude 4.6 und späteren Modellen einen 400-Fehler. Nutze stattdessen Structured Outputs, eine „keine Einleitung“-Anweisung oder ein Tool mit Enum-Feld."}, {front: "GROSSBUCHSTABEN / Droh-Prompts", back: "Lass sie sein. Aktuelle Modelle reagieren stärker auf den System-Prompt als die Modelle, auf die dieser Stil zielte; Schreien erzeugt Übertriggern, keinen Gehorsam."}, {front: "Überkonstruiertes Scaffolding", back: "Vermeide es. Klare, ehrliche Anweisungen übertreffen Jailbreak-artige Tricks — und alle Techniken auf einmal zu stapeln ist ein eigener Fehlermodus."}, {front: "Extended Thinking / Effort", back: "Bei Reasoning-Modellen lass Claude bei schwierigen Problemen nachdenken — du musst oft nicht explizit um Chain-of-Thought bitten."}, {front: "Billigster Zuverlässigkeitsgewinn", back: "Unsicherheit ausdrücklich erlauben: Sag Claude, es soll sagen, dass es etwas nicht weiß, statt zu raten."}]} />

<Callout type="takeaways" items={["XML-Tags bleiben die wertvollste Claude-Strukturierungsgewohnheit, auch wenn aktuelle Modelle sie bei kurzen Prompts nicht mehr verlangen.", "Prefilling des letzten Assistant-Turns ist abgeschafft — ein 400 bei Claude 4.6+. Migriere zu Structured Outputs, einem Ausgabevertrag oder Tools.", "Aktuelle Claude-Modelle folgen Anweisungen wörtlich und gewichten den System-Prompt stark — sei klar und direkt, nicht laut.", "Weniger ist mehr: ein knapper, ehrlicher Prompt schlägt aufwendiges Scaffolding und schlägt das Stapeln aller Techniken auf einmal.", "Prinzipien übertragen sich über Modelle hinweg, aber prüfe Tonintensität und Formatierungshinweise beim Wechsel erneut."]} />

<Quiz title="Überprüfe dich selbst" questions={[{q: "Welche Technik wird als die wertvollste Claude-Strukturierungsgewohnheit beschrieben?", options: ["GROSSBUCHSTABEN-Betonung", "Benannte XML-Tags für Eingaben, Anweisungen und Beispiele", "Droh-artiges Prompting"], answer: 1, explain: "Claude ist gut auf strukturierte Prompts mit benannten XML-Tags abgestimmt. Aktuelle Modelle kommen auch mit sauberen Überschriften zurecht, aber Tags bleiben der zuverlässigste Weg, Abschnitte in einem langen Prompt zu trennen."}, {q: "Du sendest eine Anfrage, deren letzte Nachricht ein Assistant-Turn mit einer öffnenden Klammer ist, um JSON zu erzwingen. Was passiert bei Claude 4.6 oder später?", options: ["Claude setzt das JSON wie beabsichtigt fort", "Die Anfrage liefert einen 400-Fehler — vorbefüllte letzte Assistant-Turns werden nicht mehr unterstützt", "Die Klammer wird stillschweigend entfernt", "Claude bittet dich um Klärung"], answer: 1, explain: "Ab Claude 4.6 werden vorbefüllte Antworten im letzten Assistant-Turn nicht unterstützt, und solche Anfragen liefern einen 400. Nutze stattdessen Structured Outputs oder eine direkte Anweisung."}, {q: "Was solltest du mit GROSSBUCHSTABEN- und \"DU MUSST… SONST\"-Prompts bei aktuellen Claude-Modellen tun?", options: ["Sie aggressiver einsetzen", "Sie zurücknehmen — diese Modelle reagieren stärker auf den System-Prompt, daher führt nachdrückliche Sprache zu Übertriggern", "Sie mit aufwendigem Scaffolding kombinieren"], answer: 1, explain: "Anthropics Empfehlung ab der Generation Opus 4.5/4.6 ist, die Sprache zurückzunehmen: normale Formulierungen schlagen verschärfte, die jetzt Tools und Skills übertriggern."}]} />

## Weiter

- [System-Prompts](/docs/prompting/system-prompts)
- [Prompts mit XML-Tags strukturieren](/docs/prompting/xml-tags)
- [KI-übergreifende Prompt-Übersetzung](/docs/prompting/cross-ai-translation)
- [Benannte Techniken, bewertet](/docs/prompting/named-techniques) — ein Urteil zu jeder berühmten Prompting-Technik

# Gemini Helium für Claude-Nutzer: gleicher Preis wie Hydrogen, weniger Tokens, fünf Migrationsfallen (Dez. 2026)

> Source: https://derob98.github.io/ailmanac/de/docs/models/gemini-helium-field-guide · AILmanac (CC BY 4.0) · last verified 2026-12-22

Google hat Gemini Helium am 18. Dezember 2026 als Nachfolger von Gemini 4 Hydrogen veröffentlicht, zum exakt gleichen Preis wie Hydrogen (1,50 $ / 7,50 $ pro 1 Mio. Tokens). Die Ersparnis liegt in der Token-Zahl: Laut Google erreicht es Hydrogens Spitzenwert mit über 40 % weniger Output-Tokens. Was die Berichte zum Launch auslassen: Die Modell-ID hat weder Version noch datierten Snapshot, explizites Caching ist entfallen, PDFs kommen nur noch als Seitenbilder an, Cache-Schreibvorgänge werden ab dem 12. Januar 2027 berechnet, und der Coding-Benchmark im Vordergrund liegt bei 9,1 %.

<LevelBadge level="intermediate" />

Google hat **Gemini Helium** am **18. Dezember 2026** veröffentlicht, rund fünf Wochen nach dem Modell, das es ersetzt, **Gemini 4 Hydrogen**. Es kostet genau so viel wie Hydrogen, ist der neue Standard für den Gemini-Agenten und wurde am selben Tag in der kostenlosen wie in der kostenpflichtigen API-Stufe allgemein verfügbar.

Die Berichterstattung fasste es als „schneller und günstiger" zusammen. Nur die erste Hälfte betrifft die Preisliste. Die Preisliste hat sich nicht bewegt. Bewegt hat sich, wie viele Tokens das Modell verbraucht: Google sagt, Helium **erreicht Hydrogens höchsten Intelligenzwert mit über 40 % weniger Output-Tokens** bei der Standardeinstellung. Das ist dieselbe Geschichte, die Anthropic mit [Sonnet 5.5](/docs/models/sonnet-5-5-field-guide) erzählt hat: unveränderte Preisliste, Ersparnis über die Token-Zahl. Du holst sie nur ab, wenn sich deine eigene Last so verhält wie die von Google.

Diese Lektion richtet sich an Claude-Nutzer, die entscheiden, ob sie Arbeit auf Helium routen, oder die eine Hydrogen-Integration portieren. Sie behandelt die Zahlen, die zählen, die fünf Änderungen, die eine bestehende Integration brechen oder unbemerkt verschlechtern, die Caching-Preisänderung drei Wochen nach dem Launch und wie man eine Benchmark-Tabelle liest, die Helium mit nichts außer dem Vorgänger vergleicht.

<Callout type="objectives" items={[
  "Wissen, was erschienen ist: Modell-ID gemini-helium, 1,50 $ / 7,50 $ pro 1 Mio. Tokens, ein 1-Mio.-Fenster, das sich Input, Thinking und Output teilen, Thinking-Level standardmäßig high",
  "Erklären, warum „gleicher Preis, 40 % weniger Output-Tokens“ eine Aussage pro Aufgabe ist, die du messen musst, und kein Rabatt, den du bekommst",
  "Einen Hydrogen- oder Claude-Aufruf migrieren, ohne in die fünf Fallen zu tappen: explizites Caching, PDF-Text, Video-Sampling, Sampling-Parameter, Thought-Blöcke",
  "Die Gemini-4-Caching-Änderung vom 12. Januar 2027 einplanen (Schreiben mit 1,25x Input, Lesen mit 0,05x, TTL 5 Minuten)",
  "Googles Launch-Tabelle richtig lesen: Jede Zeile ist Helium gegen Hydrogen, und der Absolutwert der Coding-Zeile ist 9,1 %"
]} />

<VerifyNote lastVerified="2026-12-22" source="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">
Das Launch-Datum, die Aussagen „über 40 % weniger Output-Tokens" und „bis zu doppelt so schnell", die Schätzung von 20–30 % geringeren Live-Coding-Kosten und alle Benchmark-Werte stammen aus Googles Launch-Beitrag. Modell-ID, Limits, Modalitäten und Funktionsliste stammen von der [Gemini-Helium-Modellseite](https://aistudio.google.com/docs/models/gemini-helium). Preise und die Caching-Änderung vom 12. Januar 2027 stammen von der [Gemini-API-Preisseite](https://aistudio.google.com/docs/pricing). Thinking-Level und Migrationshinweise stammen aus [What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium) und dem [Thinking-Leitfaden](https://aistudio.google.com/docs/thinking). Die Nachfolge von Hydrogen und die Deprecations im Dezember stammen aus dem [Gemini-API-Changelog](https://aistudio.google.com/docs/changelog). **Zum Zeitpunkt dieser Prüfung nicht veröffentlicht:** ein Knowledge Cutoff für Helium, eine Preisstufe für langen Kontext und ein Abschaltdatum für Hydrogen. Drittquellen sind sich uneinig, ob kostenlose Nutzer Helium direkt bekommen oder nur über die automatische Modellauswahl. Googles Beitrag sagt, kostenlose Nutzer erreichen es in der Gemini-App über die automatische Auswahl, daher verwenden wir diese Fassung.
</VerifyNote>

## Die Version in einem Satz

Helium ersetzt Hydrogen zum Hydrogen-Preis und lohnt einen Versuch, wo Gemini ohnehin in deinen Stack passt. Es ändert deine Rechnung nur, wenn es bei *deinen* Aufgaben wirklich weniger Tokens verbraucht, und es ändert deine Integration an fünf Stellen, ob du das eingeplant hast oder nicht.

## Die Modellkarte auf einen Blick

| | Gemini Helium |
|---|---|
| Modell-ID | `gemini-helium` (als „Stable" geführt, ohne datierte oder Preview-Variante) |
| Ersetzt | `gemini-4-hydrogen` (abgelöst, nicht abgeschaltet; kein Abschaltdatum veröffentlicht) |
| Kontextfenster | 1.048.576 Tokens, von Input, Thinking und Output **gemeinsam** genutzt |
| Max. Output | standardmäßig 65.536 pro Anfrage, bis zum vollen 1-Mio.-Fenster |
| Input | Text, Bild, Video, Audio, Dokumente (PDF, Office, OpenDocument) |
| Output | nur Text (keine Bildgenerierung, keine Audiogenerierung, keine Live API) |
| Thinking | `thinking_level`: `minimal`, `low`, `medium`, `high` (Standard), `xhigh` |
| Tools | Function Calling, strukturierte Ausgaben, Code-Ausführung, Computer Use, Grounding mit Google Search und Maps, URL-Kontext, Dateisuche, Tool Retrieval (Preview) |
| Caching | **Nur implizit.** Explizites Caching wird nicht unterstützt |
| Preis, Standard | 1,50 $ Input / 7,50 $ Output pro 1 Mio. Tokens (Output enthält Thinking); Cache-Lesezugriffe 0,075 $ |
| Preis, Batch oder Flex | 0,75 $ / 3,75 $; Priority 2,70 $ / 13,50 $ |
| Kostenlose Stufe | Ja. Daten der kostenlosen Stufe werden zur Verbesserung von Googles Produkten genutzt |

Zwei Zeilen verdienen einen zweiten Blick, bevor es weitergeht.

**Die Modell-ID enthält keine Version.** Frühere Generationen nutzten IDs wie `gemini-3.8-flash` oder `gemini-4-hydrogen`. Helium heißt schlicht `gemini-helium`, und die Modellseite führt keinen datierten Snapshot auf, den du festschreiben könntest. Google sagt, Helium gehöre in seiner Entwicklerdokumentation zur Gemini-4-Familie, aber der Name verrät es nicht mehr. Wenn du ein stabiles Verhalten für einen Audit-Trail oder eine Eval-Baseline brauchst, lies [Ist das Modell abgebaut worden?](/docs/models/is-the-model-nerfed), um zu verstehen, warum Pinning wichtig ist. Entscheide dann, ob eine nicht festschreibbare ID für diese Last akzeptabel ist.

**Der Output enthält Thinking.** `max_output_tokens` zählt Thinking-Tokens mit, und eine Antwort, die die Grenze erreicht, kommt unvollständig zurück. Bei der Standardstufe `high` ist ein fest eingetragenes kleines Limit aus einer älteren Integration der schnellste Weg zu abgeschnittenen Antworten. Googles eigener Migrationshinweis sagt, man solle es erhöhen, bis zu 65.536.

## „Gleicher Preis, weniger Tokens": was du wirklich sparst

Google macht drei Kostenaussagen, und jede wird unter anderen Bedingungen gemessen:

- **Über 40 % weniger Output-Tokens** als Hydrogen, auf der *Standard*-Thinking-Stufe, bei gleichem *Spitzen*-Intelligenzwert wie Hydrogen.
- **Bis zu doppelt so schnelle** Coding-Durchläufe, gemessen bei `xhigh`.
- **20 % bis 30 % niedrigere** geschätzte Live-Coding-Kosten, gemessen bei `medium`.

Sie stammen aus drei verschiedenen Einstellungen, also lassen sie sich nicht stapeln. Die 40 % betreffen außerdem nur Output-Tokens, und der Input macht bei einem Agenten oft den größten Teil der Rechnung aus. Hier ein durchgerechnetes Beispiel für einen Agenten-Durchlauf mit 30.000 Input- und 4.000 Output-Tokens auf Hydrogen:

| | Input-Kosten | Output-Kosten | Summe |
|---|---|---|---|
| Hydrogen (4.000 Output) | 30.000 × 1,50 $/M = 0,045 $ | 4.000 × 7,50 $/M = 0,030 $ | **0,075 $** |
| Helium, wenn der Output um 40 % sinkt (2.400) | 0,045 $ | 2.400 × 7,50 $/M = 0,018 $ | **0,063 $** |

Eine Senkung der Output-Tokens um 40 % wird bei diesem inputlastigen Durchlauf zu einer **Senkung der Rechnung um 16 %**. Bei outputlastiger Arbeit, etwa langer Textgenerierung oder einem großen Refactoring, nähert sich die Ersparnis der Schlagzeilenzahl. Bei retrievallastigen Agenten schrumpft sie weiter. Miss dein eigenes Verhältnis, bevor du die Schlagzeilenzahl in ein Budget schreibst.

Dieselbe Rechnung liefert den Vergleich mit dem Arbeitspferd von Claude. [Sonnet 5.5](/docs/models/sonnet-5-5-field-guide) steht mit 2 $ / 10 $ in der Liste, kostet also im selben Durchlauf mit denselben Token-Zahlen 0,10 $. Heliums Preisliste liegt bei Input und Output jeweils 25 % niedriger. Aber „dieselben Token-Zahlen" ist die Annahme, die zwischen Anbietern nie hält: Tokenizer unterscheiden sich, ebenso die Ausgabelänge. Deshalb bepreist der [Kostenleitfaden über Anbieter hinweg](/docs/models/what-ai-costs-across-providers) pro *Aufgabe*, nicht pro Token. Aktuelle Claude-Preise stehen immer unter [Modelle & Preise](/docs/whats-new/models-and-pricing).

## Migration von Hydrogen (oder von Claude)

Googles Migrationshinweise führen Verhaltensänderungen auf, auf die eine funktionierende Hydrogen-Integration stößt. Zwei davon erzeugen Fehler. Zwei liefern ein 200 und verändern das Ergebnis still, und genau diese beiden sind gefährlich.

<Steps items={[
  {title: "Explizites Caching entfernen", body: "Helium unterstützt nur implizites Caching. Aufrufe, die cachedContents, caches.create oder ein Feld cached_content verwenden, müssen diese weglassen. Wenn dein Kostenmodell explizite Cache-Treffer auf einem langen gemeinsamen Präfix annahm, miss neu: Das implizite Caching entscheidet selbst, was wiederverwendet wird."},
  {title: "Festlegen, was deine PDFs senden sollen", body: "Standardmäßig sendet Helium von einem PDF nur die gerenderten Seitenbilder (page_image). Die extrahierte Textebene ist nicht mehr enthalten. Die Anfrage gelingt weiterhin, aber die Extraktionsqualität bei textdichten Dokumenten kann sich ändern. Für das alte Verhalten setze content_layers auf [\"page_image\", \"page_text\"]."},
  {title: "Video-Sampling festschreiben, wenn du darauf angewiesen bist", body: "Lässt du processing weg, verwendet Helium jetzt \"auto\" (agentisches Videoverständnis). Wenn deine Pipeline ein festes Frame-Sampling mit 1 FPS voraussetzt, etwa für planbare Kosten oder reproduzierbare Evals, setze \"processing\": \"static\"."},
  {title: "Sampling-Parameter entfernen", body: "Googles Migrationshinweise sagen, temperature, top_p und top_k zu entfernen. Ein temperature oder top_p außerhalb des Bereichs liefert ein 400, ebenso top_k in der Interactions API. Ein Claude-Port, der temperature=0.2 aus Gewohnheit mitschleppt, ist der übliche Verdächtige."},
  {title: "Thought-Blöcke unverändert zurückgeben", body: "Im zustandslosen Modus sendest du Thought-Blöcke genau so zurück, wie du sie erhalten hast. Das entspricht der Regel, die Claude-Nutzer von Thinking-Blöcken bereits kennen."},
  {title: "max_output_tokens erhöhen und Evals erneut laufen lassen", body: "Thinking zählt gegen das Output-Limit, und das Fenster wird geteilt, sodass ein altes 8K-Limit eine Antwort mit viel Thinking abschneiden kann. Erhöhe es und lass dein Eval-Set dann bei default, low und minimal neu laufen, um die günstigste Stufe zu finden, die noch besteht."}
]} />

<PromptCard title="Minimaler Helium-Aufruf mit explizitem Thinking-Level (REST)">
{`curl "https://generativelanguage.googleapis.com/v1beta/models/gemini-helium:generateContent" \\
  -H "x-goog-api-key: $GEMINI_API_KEY" \\
  -H "Content-Type: application/json" \\
  -d '{
    "contents": [{"role": "user", "parts": [{"text": "Summarize the attached changelog in five bullets."}]}],
    "generationConfig": {
      "thinkingConfig": {"thinkingLevel": "low"},
      "maxOutputTokens": 65536
    }
  }'`}
</PromptCard>

Der Name `thinking_level` folgt der snake_case-Form im Thinking-Leitfaden von Google. Der REST-Body oben verwendet die camelCase-JSON-Form. Im [Thinking-Leitfaden](https://aistudio.google.com/docs/thinking) steht das genaue Feld, das deine SDK-Version erwartet.

Die neue Stufe `minimal` ist die einzige echte Ergänzung am Thinking-Regler. Hydrogen bot `low` bis `xhigh`, beide Modelle stehen standardmäßig auf `high`, und Helium fügt unten `minimal` hinzu. Für Extraktion, Klassifikation und Routing, wo Reasoning Kosten hinzufügt und kaum Genauigkeit, ist `minimal` die erste Einstellung zum Testen. Der [Vergleich der Reasoning-Modelle](/docs/models/reasoning-models-compared) erklärt, warum die niedrigste Stufe, die deine Evals besteht, meist die richtige ist.

## Die Caching-Änderung drei Wochen nach dem Launch

Auf der Preisseite steht ein Hinweis, der für jedes Gemini-4-Modell gilt, Helium eingeschlossen: **Ab dem 12. Januar 2027 kosten Cache-Schreibvorgänge das 1,25-Fache des Basis-Input-Preises, Cache-Lesezugriffe werden mit 0,05x berechnet, und die Standard-TTL beträgt 5 Minuten.**

Da Helium nur implizites Caching unterstützt, entscheidest du nicht, was geschrieben wird. Führe vor diesem Datum ein Experiment durch: Sende den echten Verkehr eines Tages und vergleiche die Zahl der gecachten Tokens mit deiner Rechnung. Ein Präfix, der innerhalb von fünf Minuten nur einmal wiederverwendet wird, ist die Break-even-Falle aus [Prompt Caching über Anbieter hinweg](/docs/models/prompt-caching-across-providers): Mit einem Schreibaufschlag kostet das Cachen von etwas, das du nur einmal liest, *mehr* als es nicht zu cachen.

<Callout type="warning" items={[
  "Der Aufschlag von 1,25x beim Schreiben entspricht dem, was Anthropic für 5-Minuten-Cache-Schreibvorgänge berechnet. Ein Claude-Kostenmodell, dem du bereits traust, lässt sich also mit zwei Änderungen übertragen: den Lesepreis von 0,05x einsetzen und bedenken, dass du bei Helium die Breakpoints nicht wählen kannst.",
  "Setze ein Lesezeichen auf die Preisseite und prüfe sie nach dem 12. Januar 2027 erneut. Dieser Leitfaden gibt den Hinweis wieder, wie er veröffentlicht ist, nicht eine Rechnung, die wir gesehen haben."
]} />

## Die Launch-Tabelle lesen

Jede Zeile in Googles Tabelle vergleicht Helium mit **Hydrogen und sonst nichts**. Es gibt keine Claude-Spalte, keine GPT-Spalte und keine Zeile aus dem Harness eines anderen Anbieters. Das ist kein Trick. So sieht ein Nachfolger-Launch aus. Aber es heißt, dass die Tabelle dir „Upgrade von Hydrogen" sagen kann und nichts über „Wechsel von Claude".

| Benchmark (Googles Zahlen) | Helium | Hydrogen |
|---|---|---|
| Artificial Analysis Intelligence Index v5.1 (xhigh) | 55 | 50 |
| HLE-Diamond (xhigh) | 64,7 % | 58,8 % |
| Agents' Last Exam | 74,3 % | 67,3 % |
| GraphWalks, 256K–1M Tokens | 86,8 % | 58,5 % |
| SWE-sweep, mini-SWE-Harness | **9,1 %** | 5,3 % |
| SWE-sweep, Antigravity-CLI-Harness | 18,9 % | 13,5 % |
| Gray Swan indirekte Prompt Injection (Angriffserfolg, niedriger ist besser) | 1,3 % | 3,7 % |

Drei Dinge fallen auf.

**Die Coding-Zeile ist in absoluten Zahlen niedrig.** SWE-sweep verbesserte sich relativ um etwa 70 %, von 5,3 % auf 9,1 %, ein echter Gewinn bei einem sehr schweren Benchmark. Trotzdem ist die Zahl, die man sich merken sollte, die Neun Prozent, nicht die prozentuale Veränderung. Dasselbe Modell verdoppelt seinen Wert in Googles eigenem CLI-Harness, und genau das ist der Harness-Effekt, vor dem [So liest du einen KI-Benchmark](/docs/models/reading-ai-benchmarks) warnt: Das Gerüst verschiebt den Wert so stark wie das Modell.

**Retrieval über langen Kontext ist der größte Gewinn.** GraphWalks über 256K–1M Tokens stieg von 58,5 % auf 86,8 %. Wenn du Gemini für Arbeit mit ganzen Repositories oder langen Dokumenten routest, ist das die Zeile, die zuerst einen Test rechtfertigt. Kombiniere sie mit [Langer Kontext](/docs/prompting/long-context), um solche Prompts zu strukturieren.

**Die Indexzahl ist versionsspezifisch.** Google nennt den Intelligence Index **v5.1**. Werte aus anderen Indexversionen, auch die Zahlen auf mehreren unserer älteren Modellseiten, liegen nicht auf derselben Skala. Bevor du Heliums 55 mit einem anderen Modell vergleichst, stelle sicher, dass beide Zahlen aus derselben Indexversion stammen.

Die Zeile zur Prompt Injection ist eine gute Nachricht für alle, die dem Modell Tools geben, die nicht vertrauenswürdige Inhalte lesen: 1,3 % Angriffserfolg, gesunken von 3,7 %. Null ist es trotzdem nicht, und an [Schutz vor Prompt Injection](/docs/security/prompt-injection) ändert sich dadurch nichts.

## Zwei Deprecations im Dezember, die du am selben Tag prüfen solltest

Derselbe Changelog, der Helium angekündigt hat, vermerkt auch stille Modell-Umleitungen. Wenn du ältere Gemini-IDs aufrufst, prüfe diese, bevor du Helium für irgendetwas verantwortlich machst:

- **15. Dezember 2026:** `gemini-4-argon` ist veraltet, und Anfragen werden jetzt an `gemini-4-carbon` geleitet. Wenn du unserem [Argon-Leitfaden](/docs/models/gemini-4-argon-field-guide) gefolgt bist, hat sich das Modell geändert, das diese Aufrufe beantwortet.
- **1. Dezember 2026:** `gemini-2.5-pro` wird an `gemini-3.8-flash` geleitet, und `gemini-2.5-flash` an `gemini-3.5-flash-lite`.

Eine Umleitung hält deinen Code am Laufen und ändert das Modell darunter. Das ist das stärkste Argument dafür, zu protokollieren, welches Modell jede Anfrage bedient hat, und die Evals nach jedem Changelog-Eintrag eines Anbieters neu laufen zu lassen. [Ist das Modell abgebaut worden?](/docs/models/is-the-model-nerfed) enthält das Protokoll.

## Wann du zu Helium greifst und wann du bei Claude bleibst

<Callout type="tip" items={[
  "Teste Helium für: Gemini-Arbeit mit hohem Volumen, die du schon auf Hydrogen betreibst (gleicher Preis, wahrscheinlich weniger Tokens), Retrieval über lange Dokumente mit Hunderttausenden Tokens und multimodale Eingaben mit Audio oder Video, die Claude nicht akzeptiert.",
  "Bleib bei Claude für: Lasten, die einen festgeschriebenen, datierten Modell-Snapshot brauchen, Prompts, die von expliziten Cache-Breakpoints abhängen, und agentisches Coding, wo Heliums eigene Launch-Tabelle beim Coding-Benchmark im Vordergrund bei 9,1 % endet.",
  "Routen statt wechseln: Mit Model-Routing-Mustern schickst du Langdokument- oder Audio-Jobs an Helium und lässt den Rest bei Claude, hinter einer einzigen Schnittstelle."
]} />

Zur Routing-Schicht selbst siehe [Model-Routing-Muster](/docs/models/model-routing-patterns) und [KI-Gateways](/docs/models/ai-gateways-litellm-openrouter-portkey).

## Kurzer Check

<Quiz questions={[
  {
    q: "Helium kostet pro Token genauso viel wie Hydrogen, und Google sagt, es nutze über 40 % weniger Output-Tokens. Wie viel günstiger ist ein Agenten-Durchlauf mit 30.000 Input- und 4.000 Output-Tokens ungefähr?",
    options: [
      "40 % günstiger",
      "Etwa 16 % günstiger, weil die Senkung nur den Output betrifft und der Input diesen Durchlauf dominiert",
      "Überhaupt nicht günstiger",
      "Etwa 60 % günstiger, weil Thinking-Tokens kostenlos sind"
    ],
    answer: 1,
    explain: "Der Input bleibt bei 0,045 $. Der Output sinkt von 0,030 $ auf 0,018 $, die Summe geht also von 0,075 $ auf 0,063 $, etwa 16 %. Thinking-Tokens werden als Output berechnet, sie sind nicht kostenlos."
  },
  {
    q: "Deine Hydrogen-Pipeline extrahiert Tabellen aus PDFs. Nach dem Wechsel der Modell-ID auf gemini-helium gelingen die Anfragen weiterhin, aber die Genauigkeit sinkt bei textdichten Seiten. Was ist die wahrscheinlichste Ursache?",
    options: [
      "Helium akzeptiert keine PDFs",
      "Helium sendet standardmäßig nur gerenderte Seitenbilder; füge page_text zu content_layers hinzu",
      "Die kostenlose Stufe kürzt PDFs",
      "Explizites Caching wurde entfernt"
    ],
    answer: 1,
    explain: "Standardmäßig wird nur page_image gesendet. Wird content_layers auf [\"page_image\", \"page_text\"] gesetzt, kehrt die extrahierte Textebene zurück. Es ist eine stille Änderung: kein Fehler, nur ein anderer Input."
  },
  {
    q: "Warum kann Googles Launch-Tabelle dir nicht sagen, ob du eine Last von Claude auf Helium verlagern solltest?",
    options: [
      "Sie nutzt private Benchmarks",
      "Jede Zeile vergleicht Helium nur mit Hydrogen, es gibt also keine Spalte über Anbieter hinweg, und manche Zeilen ändern sich mit dem Harness",
      "Sie weist nur Kosten aus",
      "Die Zahlen sind gerundet"
    ],
    answer: 1,
    explain: "Ein Nachfolger-Launch vergleicht mit dem Vorgänger. SWE-sweep wandert allein durch den Harness-Wechsel von 9,1 % auf 18,9 %, selbst innerhalb von Googles Tabelle zählt das Gerüst also so viel wie das Modell."
  }
]} />

<Flashcards cards={[
  { front: "Gemini Helium: Datum, ID, Vorgänger", back: "18. Dezember 2026. gemini-helium, Stable, ohne datierten Snapshot. Löst gemini-4-hydrogen ab, für das kein Abschaltdatum veröffentlicht ist." },
  { front: "Helium-Preise", back: "1,50 $ Input / 7,50 $ Output pro 1 Mio. Tokens (Output enthält Thinking), Cache-Lesezugriffe 0,075 $. Batch und Flex zum halben Preis. Priority 2,70 $ / 13,50 $. Identisch mit Hydrogen." },
  { front: "Thinking-Level", back: "minimal, low, medium, high (Standard), xhigh. minimal ist neu gegenüber Hydrogen. max_output_tokens schließt Thinking ein." },
  { front: "Die zwei stillen Migrationsänderungen", back: "PDFs senden standardmäßig nur Seitenbilder (page_text zu content_layers hinzufügen). Die Video-Verarbeitung steht standardmäßig auf auto (static für festes 1 FPS setzen)." },
  { front: "12. Januar 2027", back: "Gemini-4-Caching-Änderung: Schreiben mit 1,25x Basis-Input, Lesen mit 0,05x, Standard-TTL 5 Minuten. Helium hat nur implizites Caching." },
  { front: "Umleitungen im Dezember", back: "gemini-4-argon geht an gemini-4-carbon (15. Dez.). gemini-2.5-pro geht an gemini-3.8-flash und gemini-2.5-flash an gemini-3.5-flash-lite (1. Dez.)." }
]} />

<Callout type="takeaways" items={[
  "Helium behält Hydrogens Preisliste von 1,50 $ / 7,50 $. Die Ersparnis kommt aus weniger Output-Tokens, und bei inputlastigen Agenten-Durchläufen sind 40 % weniger Output-Tokens eher eine um 16 % kleinere Rechnung.",
  "Die ID hat weder Version noch datierten Snapshot. Entscheide, ob das akzeptabel ist, bevor du eine Eval-Baseline darauf aufbaust.",
  "Fünf Migrationspunkte: explizites Caching entfernen, PDF-content_layers wählen, Video-processing festschreiben, Sampling-Parameter entfernen, Thought-Blöcke unverändert zurückgeben. Dann max_output_tokens erhöhen.",
  "Ab dem 12. Januar 2027 kosten Gemini-4-Cache-Schreibvorgänge das 1,25-Fache des Inputs. Miss vorher deine Trefferquote beim impliziten Cache.",
  "Die Launch-Tabelle ist nur Helium gegen Hydrogen. Retrieval über langen Kontext (GraphWalks 86,8 %) sticht heraus. Coding (SWE-sweep 9,1 %) ist kein Grund, Claude zu verlassen."
]} />

## Quellen & weiterführende Links

- [Google: Gemini Helium, fast AI for high-volume workloads (offizieller Blog, 18. Dezember 2026)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/): Launch-Aussagen, Verfügbarkeit, Benchmark-Tabelle
- [Google AI Studio: Gemini-Helium-Modellseite](https://aistudio.google.com/docs/models/gemini-helium): Modell-ID, Limits, Modalitäten, Funktionen
- [Google AI Studio: What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium): Thinking-Level und Migrationshinweise
- [Google AI Studio: Gemini-API-Preise](https://aistudio.google.com/docs/pricing): Preisliste, Batch/Flex/Priority, der Caching-Hinweis vom 12. Januar 2027
- [Google AI Studio: Gemini-API-Changelog](https://aistudio.google.com/docs/changelog): Nachfolge von Hydrogen, Deprecations und Umleitungen im Dezember

## Weiter

- [Gemini für Claude-Nutzer](/docs/models/gemini-for-claude-users): die breitere Orientierung, falls Gemini neu für dich ist
- [Gemini 3.8 Flash für Claude-Nutzer](/docs/models/gemini-3-8-flash): das bisherige Arbeitspferd und die Thinking-Gewohnheiten, die weiter gelten
- [Was KI bei verschiedenen Anbietern kostet](/docs/models/what-ai-costs-across-providers): Preislisten pro Token in Budgets pro Aufgabe übersetzen

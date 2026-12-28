# Mistral 5 Nano und Flash: offene Gewichte mit einer Lizenz, die du lesen musst (Dez. 2026)

> Source: https://derob98.github.io/ailmanac/de/docs/models/mistral-5-nano-flash-open-weight · AILmanac (CC BY 4.0) · last verified 2026-12-22

Am 17. Dezember 2026 hat Mistral Mistral 5 Nano (95B gesamt, 6,7B aktiv) und Mistral 5 Flash (422B gesamt, 24B aktiv) in die Public Preview gebracht: offene Gewichte, 1M Kontext, 256K Output, Text und Bild als Eingabe, zu 0,105 $ / 0,30 $ und 0,21 $ / 0,60 $ pro 1 Mio. Tokens. Was zählt, bevor du darauf aufbaust: Die „modifizierte MIT“-Lizenz verlangt für jede Nutzung eine separate kommerzielle Vereinbarung, wenn du das Modell anderen bereitstellst oder dein Unternehmen über 1 Mrd. $ im Jahr umsetzt; Flash gleicht im Index mit DeepSeek V4.1 Flash, kostet aber pro Output-Token halb so viel; und „Preview“ heißt, dass das Red Teaming noch läuft.

<LevelBadge level="intermediate" />

Mistral hat seine **Mistral-5**-Generation am **17. Dezember 2026** mit zwei Modellen in der **Public Preview** eröffnet: **Mistral 5 Nano** und **Mistral 5 Flash**. Beide sind Mixture-of-Experts-Modelle, die mit NVIDIA über die Nemotron Coalition gebaut wurden. Beide haben herunterladbare Gewichte auf Hugging Face, ein **Kontextfenster von 1 Mio. Tokens**, **256K maximalen Output** und Text-und-Bild-Eingabe. Beide laufen auf Mistrals API, zu Preisen deutlich unter den aktuellen Arbeitspferd-Stufen von Claude, GPT und Gemini.

Dazu kommt eine Lizenz, die sich leicht falsch lesen lässt. Die Gewichte stehen unter einer „modifizierten MIT"-Lizenz, und die Modifikation hat es in sich. Diese Lektion behandelt, was die beiden Modelle sind, was sie gehostet und selbst betrieben kosten, den Lizenztest, den du vor dem ersten Code durchführen solltest, und wo sie neben Claude einzuordnen sind.

<Callout type="objectives" items={[
  "Die beiden Modelle unterscheiden: Nano (95B gesamt, 6,7B aktiv, eine GPU) gegen Flash (422B gesamt, 24B aktiv, ein Multi-GPU-Knoten)",
  "Den Lizenztest anwenden: Stellt dich die Model-as-a-Service-Klausel oder die Umsatzklausel über 1 Mrd. $ außerhalb von „offen“?",
  "Sie ehrlich mit Claude Haiku 5.5 und DeepSeek V4.1 Flash preislich vergleichen, einschließlich der 100K-Token-Marke, an der der Vergleich mit Haiku kippt",
  "Die Gewichte mit den von Mistral veröffentlichten Einstellungen bereitstellen: der vLLM-Fork, die Parser für Reasoning und Tool-Calls, reasoning_effort und das empfohlene Sampling",
  "„Public Preview“ richtig lesen: was noch fehlt und welche Warnungen von Mistral selbst man ernst nehmen sollte"
]} />

<VerifyNote lastVerified="2026-12-22" source="https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview">
Veröffentlichungsdatum, Preview-Status sowie Kontext- und Output-Limits stammen aus Mistrals Release Note. Modell-IDs, Aliasse und Funktionen stammen von den Modellseiten [Mistral 5 Nano](https://docs.mistral.ai/models/mistral-5-nano) und [Mistral 5 Flash](https://docs.mistral.ai/models/mistral-5-flash). Preise stammen von [Mistrals Preisseite](https://docs.mistral.ai/inference/pricing). Genaue Parameterzahlen, Präzision, benötigte Hardware, Reasoning-Stufen, empfohlenes Sampling, Serving-Flags, bekannte Einschränkungen und die Benchmark-Tabellen stammen aus den Hugging-Face-Model-Cards für [Nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) und [Flash](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview). Lizenzbedingungen stammen aus der [LICENSE.md von Nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md). Die Flash-Model-Card nennt denselben Lizenznamen und dieselben Bedingungen, aber die Lizenzdatei von Flash selbst haben wir nicht gelesen. **Ungeklärt:** Die Modellseiten der Dokumentation zeigen mehrere Output-Modalitäts-Icons, während die Hugging-Face-Karten „text out" sagen. Wir behandeln den Output als reinen Text. Batch-Preise erschienen bei unserer Prüfung nicht auf der Preisseite. Die Benchmarks sind Mistrals eigene Tabellen mit Zitaten aus Artificial-Analysis-Indizes; zum Zeitpunkt dieser Prüfung war kein unabhängiger Lauf veröffentlicht.
</VerifyNote>

## Die Version in einem Satz

Nano ist ein günstiges Langkontext-Modell, das auf einer einzelnen Rechenzentrums-GPU läuft, und Flash ist ein offenes Modell der DeepSeek-Klasse zum halben Spitzen-Output-Preis von DeepSeek. Keines von beiden ist im MIT-Sinn „offen", wenn du Inferenz verkaufst oder in einem großen Unternehmen arbeitest, also lies zuerst die Lizenz.

## Die zwei Modelle auf einen Blick

| | Mistral 5 Nano | Mistral 5 Flash |
|---|---|---|
| API-ID (Alias) | `mistral-5-nano` (`mistral-5-0-nano`) | `mistral-5-flash` (`mistral-5-0-flash`) |
| Hugging-Face-Repo | `mistralai/NemoChonk-Nano-95B-A7B-Preview` | `mistralai/NemoChonk-Flash-422B-A24B-Preview` |
| Parameter, gesamt / aktiv | 95,2B / 6,7B | 422,1B / 24,1B |
| Kontext / max. Output | 1M / 256K | 1M / 256K |
| Input / Output | Text + Bild / Text | Text + Bild / Text |
| Mistrals Ziel | Arbeit mit hohem Volumen, latenz- und kostensensibel | Agentische Arbeit und Coding |
| API-Preis pro 1 Mio. Tokens (Input / gecacht / Output) | 0,105 $ / 0,0125 $ / 0,30 $ | 0,21 $ / 0,025 $ / 0,60 $ |
| Benötigte Hardware (Model Card) | 1× H100 oder 1× H200 | 8× H100, 4× H200, 2× B200 oder 2× B300 |
| Reasoning-Aufwand | `low`, `high` (Standard), `max` | `low`, `high` (Standard), `max` |
| Status | Public Preview | Public Preview |

Mistral führt auf der Preisseite außerdem **regionale Inferenz mit +10 %** auf. Wenn die Daten in einer Region bleiben müssen, nimm in deiner Schätzung diese Spalte, nicht die Schlagzeilenzahl.

Ein Hinweis zu den Namen, über den man stolpert: Das Hugging-Face-Repo nennt Nano „A7B", die Model Card nennt aber **6,7B** aktive Parameter. Der Repo-Name ist gerundet; die Model Card hat den exakten Wert.

## Der Lizenztest: vor allem anderen durchführen

Die Gewichte erscheinen unter der **Mistral 5 Ecosystem Open-Weight License**. Die Lizenzdatei beschreibt sich selbst als „eine modifizierte Version der MIT-Lizenz", und die Modifikation ist ein Tor vor allem anderen. In einfachen Worten (das ist unsere Lesart, keine Rechtsberatung):

- Wenn du ein **Model-as-a-Service-Geschäft** betreibst, also einem Dritten Zugriff auf das Modell oder ein Derivat für Inferenz oder Post-Training gibst, über eine API, einen gehosteten Endpunkt oder irgendeinen anderen Weg, **oder**
- der Umsatz deiner Organisation **über 1 Milliarde US-Dollar in irgendwelchen 12 aufeinanderfolgenden Monaten** liegt,

dann brauchst du **vor jeder Nutzung des Modells oder seiner Derivate zu irgendeinem Zweck eine separate kommerzielle Lizenz von Mistral**.

Die Lizenz enthält auch Ausnahmen. Das Einbetten des Modells in ein Endnutzerprodukt oder das bloße Weiterleiten von Anfragen zählt nicht als Model-as-a-Service. Internes, vorübergehendes Testen und Benchmarking ist ausgenommen, ebenso jede Nutzung über Mistrals eigene Produkte.

<Steps items={[
  {title: "Zuerst den Umsatz prüfen", body: "Wenn dein Unternehmen in irgendeinem 12-Monats-Fenster 1 Mrd. $ Umsatz überschreitet, halte an: Du brauchst vor jeder Nutzung eine kommerzielle Vereinbarung, auch für interne Produktivnutzung. Die Ausnahme für interne Tests deckt vorübergehende Evaluierung ab, nicht das Deployment."},
  {title: "Dann prüfen, was du auslieferst", body: "Machst du das Modell oder einen Fine-Tune davon so zugänglich, dass jemand außerhalb deiner Organisation Prompts senden und Completions erhalten kann? Das ist der Model-as-a-Service-Fall, und er braucht ebenfalls die separate Lizenz."},
  {title: "Dann die Ausnahme prüfen", body: "Ein Produkt, in dem das Modell eine eingebettete Komponente ist, etwa eine Funktion in deiner App, bei der Nutzer das Modell nie direkt ansprechen, ist von der Definition von Model-as-a-Service ausgenommen. Trifft das auf dich zu und liegst du unter der Umsatzgrenze, gelten die MIT-ähnlichen Bedingungen."},
  {title: "Den Hinweis behalten", body: "Wie MIT verlangt die Lizenz den Copyright-Hinweis in Kopien. Lege die LICENSE-Datei jeder weiterverteilten Gewichtsdatei oder jedem Fine-Tune bei."},
  {title: "Im Zweifel die API nutzen", body: "Der Aufruf von Mistrals eigener gehosteter API zählt als Nutzung über Mistrals Produkte und ist ausgenommen. Wenn die Lizenzfrage unklar ist und du kein Self-Hosting brauchst, umgeht die API sie."}
]} />

Vergleiche das mit [DeepSeek-V4.1-Flash](/docs/models/deepseek-v4-1-flash-open-weight-1m), das reines MIT ist, und [Qwen4-35B-A3B](/docs/models/qwen4-35b-a3b-open-weight-local), das Apache 2.0 ist. „Offene Gewichte" sagt nichts über die Lizenz. Unsere Seite zur [Fähigkeits-Schwärzung in offenen Gewichten](/docs/security/capability-redaction-open-weights) behandelt die anderen Wege, auf denen sich ein herunterladbarer Checkpoint von dem unterscheiden kann, was der Name nahelegt.

## Was es kostet, gegenüber Claude und DeepSeek

**Nano gegen Claude Haiku 5.5.** [Haiku 5.5](/docs/models/haiku-5-5-the-100k-price-cliff) steht bei 0,10 $ / 0,50 $ pro 1 Mio. Tokens für Prompts bis 100.000 Tokens und bei 0,50 $ / 2,50 $ darüber, wobei die ganze Anfrage neu bepreist wird. Unterhalb der Kante haben beide Modelle etwa denselben Input-Preis, und Nanos Output ist 40 % günstiger. Darüber macht Nanos einziger Listenpreis es etwa **5-mal günstiger beim Input und 8-mal günstiger beim Output**. Für Langdokument-Jobs zwischen 100K und 1M Tokens ist diese Lücke der Hauptgrund, Nano zu testen. Ob sie bei deiner Aufgabe hält, beantwortet nur eine Eval; siehe [Agenten evaluieren](/docs/playbooks/evaluating-agents).

**Flash gegen DeepSeek V4.1 Flash.** Auf dem Artificial Analysis Intelligence Index v5.0.2, wie in Mistrals eigener Tabelle zitiert, erreicht Flash **40,4** gegen **40,6** von DeepSeek V4.1 Flash 1214, praktisch ein Gleichstand. Zu den Spitzenpreisen auf unserer [V4.1-Flash-Seite](/docs/models/deepseek-v4-1-flash-open-weight-1m) (0,30 $ / 1,20 $) ist Flash beim Input 30 % günstiger und beim Output **halb so teuer**. Außerhalb der Spitzenzeit halbiert DeepSeek seine Preise auf 0,15 $ / 0,60 $, was es beim Input günstiger und beim Output gleich macht. Wenn deine Jobs außerhalb der Spitzenzeit laufen können, verschwindet der Preisvorteil also. Prüfe DeepSeeks aktuellen Preis für das 1214-Update erneut, bevor du entscheidest. Beide sind offene Gewichte mit 1M Kontext; der eigentliche Unterschied ist die Lizenz.

Keiner der beiden Vergleiche macht diese Modelle zu einem Claude-Ersatz. Mistrals Indexwerte stehen auf v5.0.2. Werte, die auf anderen Indexversionen zitiert werden, einschließlich Googles v5.1-Zahl für [Gemini Helium](/docs/models/gemini-helium-field-guide), sind nicht direkt vergleichbar. Aktuelle Claude-Preise stehen unter [Modelle & Preise](/docs/whats-new/models-and-pricing).

## Mistrals Benchmark-Tabellen, mit Vorsicht gelesen

| Mistrals Zahlen (Artificial Analysis, Max-Aufwand) | Nano | Flash |
|---|---|---|
| Intelligence Index v5.0.2 | 35,6 | 40,4 |
| Coding Agent Index v2.1 | 31,1 | 43,1 |
| Terminal-Bench 4.1 | 32,8 | 44,4 |
| HLE-Diamond | 24,6 | 32,7 |
| Cyber Index v1 (vorläufig) | 64,4 | 65,0 |

Zwei Lesehinweise. Erstens: Das sind Werte bei **Max**-Reasoning-Aufwand, nicht beim Standard `high`, rechne also bei der Standardeinstellung mit niedrigeren Werten und weniger Tokens. Zweitens wird jedes Modell mit einer handverlesenen Vergleichsgruppe verglichen: Nano mit kleinen offenen Modellen (Inkling 2 Small, Qwen4 35B A3B, Qwen3.8-Flash-Next), Flash mit DeepSeek V4.1 Flash 1214 und GLM-5.3. Das ist eine vernünftige Wahl, aber kein Vergleich mit Claude, GPT oder Gemini. [So liest du einen KI-Benchmark](/docs/models/reading-ai-benchmarks) erklärt, warum die Vergleichsmenge Teil der Aussage ist.

## Die Gewichte betreiben

Mistrals Model Cards verweisen auf einen **von Mistral gepflegten vLLM-Fork**, der den Mistral-Tokenizer samt Parsern für Reasoning und Tool-Calls enthält. Wenn du mit Standard-vLLM servierst oder ein generisches Chat-Template vor die Gewichte setzt, werden Reasoning und Tool-Calls womöglich nicht korrekt geparst. Nutze den Fork, bis die Upstream-Unterstützung bestätigt ist.

<PromptCard title="Mistral 5 Nano mit den veröffentlichten Parsern servieren (vLLM-Fork)">
{`# From Mistral's vLLM fork (linked from the Hugging Face model card)
vllm serve mistralai/NemoChonk-Nano-95B-A7B-Preview \\
  --reasoning-parser mistral \\
  --tool-call-parser mistral

# Per request: reasoning_effort = low | high (default) | max
# Recommended sampling from the model card:
#   temperature=1.0, top_p=1.0, min_p=0.005`}
</PromptCard>

Bevor du Hardware planst, beachte diese Punkte:

- **Die Quantisierung wird aus dem Checkpoint automatisch erkannt.** Ein `--quantization`-Flag brauchst du nicht. Die Nano-Karte nennt MXFP4-Präzision, gibt aber auch „1× H100 oder 1× H200 (FP8)" als Anforderung an, die Karte vermischt also zwei Formate. Dimensioniere die Hardware nach der genannten Anforderung, nicht nach dem kleineren Format.
- **Grobe Speicherrechnung (unsere Schätzung, nicht von Mistral):** MXFP4 speichert etwa 4,25 Bit pro Parameter, Nanos 95,2B Parameter ergeben also rund 50 GB Gewichte vor KV-Cache und Aktivierungen. Deshalb reicht eine 80-GB-H100. Es zeigt auch, dass ein Consumer-Rechner mit 64 GB bestenfalls knapp wäre. Flash, mit rund 224 GB MXFP4-Gewichten nach derselben Rechnung, ist ein Multi-GPU-Job.
- **Beide Checkpoints liefern spekulatives Decoding mit 3-Token-MTP mit.** Durchsatzzahlen anderer Modelle übertragen sich nicht; miss deine eigenen.
- **Quantisierungen von Drittanbietern gibt es** (hunderte für Nano). Sie stammen nicht von Mistral. Behandle jedes Community-GGUF so, wie [GGUF-Malware](/docs/security/gguf-chat-template-malware) es sagt: Prüfe das Chat-Template, bevor du es ausführst.

Für den allgemeinen lokalen Ablauf beginne mit [Modelle lokal mit Ollama ausführen](/docs/models/run-models-locally-ollama). Zur Frage, ob sich Self-Hosting überhaupt lohnt, siehe [Lokales Modell oder Claude?](/docs/models/local-or-claude-agent).

## Was „Public Preview" hier bedeutet

Mistral ist offen über die Lücken. Die Model Card sagt, **externes Red Teaming läuft noch**, mit Ergebnissen, die veröffentlicht werden, sobald sie vorliegen. Sie führt auch Nanos bekannte Einschränkungen auf: Es sei „nicht Klassenbester bei offensiven Cyber-Fähigkeiten" und „kann empfindlich auf die Prompt-Formatierung reagieren". Der zweite Punkt zählt in der Praxis am meisten. Ein auf Claude abgestimmter Prompt braucht hier womöglich mehr Arbeit als üblich, und [Prompts zwischen Modellen portieren](/docs/models/porting-prompts-across-models) ist die Checkliste dafür.

Mistral hat nicht veröffentlicht, was sich vor der allgemeinen Verfügbarkeit ändern darf oder wann sie kommt. Preview-IDs und -Gewichte können sich unter dir ändern, also fixiere beim Self-Hosting die exakte Hugging-Face-Revision und lass die Evals erneut laufen, wenn Mistral die Release Notes aktualisiert.

<Callout type="tip" items={[
  "Teste Nano für: Extraktion und Klassifikation mit hohem Volumen und Langdokument-Arbeit jenseits von 100K Tokens, wo der Langprompt-Preis von Haiku 5.5 greift und Nanos einziger Preis um ein Mehrfaches günstiger ist.",
  "Teste Flash für: agentische und Coding-Lasten mit offenen Gewichten, bei denen du sonst DeepSeek V4.1 Flash nutzen würdest und die Lizenzbedingungen zu dir passen.",
  "Bleib bei Claude für: anspruchsvolles agentisches Coding, alles, was heute eine abgeschlossene Sicherheitsevaluierung braucht, und Prompts, die du dir nicht leisten kannst, wegen Formatempfindlichkeit neu abzustimmen."
]} />

## Kurzer Check

<Quiz questions={[
  {
    q: "Ein Startup mit unter 1 Mrd. $ Umsatz will einen öffentlichen API-Endpunkt anbieten, der einen Fine-Tune von Mistral 5 Flash bereitstellt. Was verlangt die Lizenz?",
    options: [
      "Nichts, weil sie MIT-lizenziert ist",
      "Eine separate kommerzielle Lizenz von Mistral, weil Dritten Inferenz-Zugriff zu geben der Model-as-a-Service-Fall ist",
      "Nur eine Namensnennung in der API-Dokumentation",
      "Eine Lizenz erst, wenn der Umsatz 1 Mrd. $ übersteigt"
    ],
    answer: 1,
    explain: "Die Model-as-a-Service-Klausel gilt unabhängig vom Umsatz: Einem Dritten Inferenz-Zugriff auf das Modell oder ein Derivat zu geben, etwa über eine API, erfordert vor jeder Nutzung eine separate Vereinbarung."
  },
  {
    q: "Wie verhält sich bei einem Prompt mit 300.000 Tokens der Listenpreis von Mistral 5 Nano zu dem von Claude Haiku 5.5?",
    options: [
      "Etwa gleich",
      "Nano ist beim Input etwa 5-mal und beim Output 8-mal günstiger, weil Haiku 5.5 Anfragen über 100K Tokens neu bepreist",
      "Haiku 5.5 ist günstiger",
      "Nano kann keinen Prompt mit 300.000 Tokens aufnehmen"
    ],
    answer: 1,
    explain: "Über 100K Tokens berechnet Haiku 5.5 0,50 $ / 2,50 $. Nano steht mit 0,105 $ / 0,30 $ bei einem 1M-Fenster in der Liste. Unter 100K sind die Input-Preise fast identisch."
  },
  {
    q: "Warum solltest du vorsichtig sein, wenn du den Indexwert 40,4 von Mistral 5 Flash mit dem veröffentlichten Indexwert eines anderen Modells vergleichst?",
    options: [
      "Weil Mistral seine Zahlen rundet",
      "Weil er bei Max-Aufwand auf Index v5.0.2 gemessen wurde und eine Zahl aus einer anderen Indexversion oder Aufwandsstufe nicht auf derselben Skala liegt",
      "Weil Artificial Analysis keine offenen Modelle testet",
      "Weil Flash keinen Reasoning-Modus hat"
    ],
    answer: 1,
    explain: "Mistrals Tabelle nutzt Max-Aufwand und den Intelligence Index v5.0.2. Google zitiert zum Beispiel Gemini Helium auf v5.1. Vergleiche nur Gleiches mit Gleichem."
  }
]} />

<Flashcards cards={[
  { front: "Mistral 5 Nano", back: "mistral-5-nano. MoE mit 95,2B gesamt / 6,7B aktiv. 1M Kontext, 256K Output, Text + Bild als Eingabe. 0,105 $ / 0,30 $ pro 1 Mio. (gecachter Input 0,0125 $). Eine H100 oder H200." },
  { front: "Mistral 5 Flash", back: "mistral-5-flash. MoE mit 422,1B gesamt / 24,1B aktiv. 1M / 256K. 0,21 $ / 0,60 $ pro 1 Mio. (gecachter Input 0,025 $). 8× H100, 4× H200, 2× B200 oder 2× B300." },
  { front: "Das Lizenz-Tor", back: "Mistral 5 Ecosystem Open-Weight License, ein modifiziertes MIT. Ein Model-as-a-Service-Geschäft oder über 1 Mrd. $ Umsatz in irgendwelchen 12 Monaten braucht für jede Nutzung eine separate kommerzielle Lizenz. Internes vorübergehendes Testen und Nutzung über Mistrals Produkte sind ausgenommen." },
  { front: "Serving-Einstellungen", back: "Mistrals vLLM-Fork mit --reasoning-parser mistral und --tool-call-parser mistral. reasoning_effort low / high (Standard) / max. temperature 1.0, top_p 1.0, min_p 0.005." },
  { front: "Preview-Vorbehalte", back: "Externes Red Teaming läuft noch. Nano reagiert empfindlich auf die Prompt-Formatierung. Kein GA-Datum und keine Liste von Änderungen veröffentlicht." }
]} />

<Callout type="takeaways" items={[
  "Zwei MoEs mit offenen Gewichten, beide mit 1M Kontext: Nano läuft auf einer einzelnen Rechenzentrums-GPU, Flash braucht einen Multi-GPU-Knoten.",
  "„Modifiziertes MIT“ hat ein echtes Tor: Model-as-a-Service oder über 1 Mrd. $ Umsatz heißt eine separate kommerzielle Lizenz für jede Nutzung. Führe den Lizenztest durch, bevor du Code schreibst.",
  "Nanos größter Vorteil gegenüber Haiku 5.5 liegt oberhalb von 100K Tokens. Flash gleicht im Index mit DeepSeek V4.1 Flash zum halben Spitzen-Output-Preis, doch DeepSeeks Preis außerhalb der Spitzenzeit löscht diesen Vorteil aus.",
  "Nutze Mistrals vLLM-Fork und die Parser. Generische Templates können das Parsen von Reasoning und Tool-Calls brechen.",
  "Es ist eine Preview: Fixiere die Revision, lass die Evals bei Updates erneut laufen und rechne damit, Prompts wegen Formatempfindlichkeit neu abzustimmen."
]} />

## Quellen & weiterführende Links

- [Mistral: Mistral 5 Nano und Mistral 5 Flash in der Public Preview (Release Note, 17. Dezember 2026)](https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview)
- [Mistral-Dokumentation: Mistral 5 Nano](https://docs.mistral.ai/models/mistral-5-nano) und [Mistral 5 Flash](https://docs.mistral.ai/models/mistral-5-flash), Modellseiten
- [Mistral-Dokumentation: Preise](https://docs.mistral.ai/inference/pricing)
- [Hugging Face: Model Card NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) und [Lizenz](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md)
- [Hugging Face: Model Card NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)

## Weiter

- [Mistral Large 4 (Le Chonk)](/docs/models/mistral-large-4-le-chonk): Mistrals 1,05T-Flaggschiff und seine gestaffelte Veröffentlichung
- [DeepSeek-V4.1-Flash](/docs/models/deepseek-v4-1-flash-open-weight-1m): die MIT-lizenzierten offenen Gewichte, mit denen Flash im Index gleichzieht
- [Lokales Modell oder Claude?](/docs/models/local-or-claude-agent): wann sich Self-Hosting lohnt

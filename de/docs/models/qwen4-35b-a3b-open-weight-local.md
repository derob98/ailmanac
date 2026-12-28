# Qwen4-35B-A3B: Das „35B“-Modell, das sich als 57B herunterlädt, und wie man es richtig betreibt

> Source: https://derob98.github.io/ailmanac/de/docs/models/qwen4-35b-a3b-open-weight-local · AILmanac (CC BY 4.0) · last verified 2026-12-07

Alibabas erstes Open-Weight-Qwen4 (4. Dezember 2026, Apache 2.0) ist ein multimodales MoE mit 1M Kontext. Der Name sagt 35B, die Safetensors enthalten aber 56,8 Mrd. Parameter, sodass ein 4-Bit-GGUF rund 33 GB groß ist, nicht 20. Diese Seite erklärt die Hybridarchitektur, die den KV-Cache für 1M Tokens bei etwa 21 GB hält, die 20,5 Mrd. große n-Gramm-Tabelle, die man auf SSD auslagern kann, die Tokenizer-Spaltung, die Token-IDs verändert, das Preserved-Thinking-Protokoll und die Einstellungen, die wirklich zählen.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={["Die Hardware richtig dimensionieren: warum ein Modell namens 35B-A3B ein 114-GB-BF16-Download und ein ~33-GB-4-Bit-GGUF ist","Die drei Architekturentscheidungen verstehen, die 1M Tokens Kontext auf einer Maschine bezahlbar machen, und den KV-Cache selbst aus config.json abschätzen","Wissen, welcher Teil des Modells mit wenig Tempoverlust auf SSD liegen kann und warum","Die Protokollfallen vermeiden: Preserved Thinking, den Jinja-Kompatibilitäts-Tokenizer, der andere Token-IDs erzeugt, und Tool-Argumente, die als Strings zurückkommen","Reasoning-Aufwand, Sampling und Speculative-Decoding-Einstellungen aus der Quelle wählen statt aus Gewohnheit"]} />

Am 4. Dezember 2026 stellte das Qwen-Team das erste Open-Weight-Modell der
Qwen4-Reihe auf Hugging Face: **Qwen4-35B-A3B**, Apache 2.0, Text-, Bild-
und Videoeingabe und ein natives Kontextfenster von 1.048.576 Tokens. Drei
Tage später hat das Repository 6.000 Likes und 100.000 Downloads
überschritten, mit Day-0-Unterstützung in transformers, llama.cpp, Ollama,
MLX, vLLM und SGLang.

Die meisten Berichte wiederholen den Namen und das Benchmark-Diagramm. Die
nützlicheren Fakten stehen weiter unten in der Model Card und im
Hugging-Face-Launch-Post. Fang mit dem an, der entscheidet, ob es auf deiner
Maschine überhaupt läuft.

<VerifyNote lastVerified="2026-12-07" source="https://huggingface.co/Qwen/Qwen4-35B-A3B">
Parameterzahlen, Layer-Aufbau, Sampling-Vorgaben und Reasoning-Stufen stammen aus der offiziellen Model Card und `config.json`. Dateigrößen stammen aus der Hugging-Face-API für `Qwen/Qwen4-35B-A3B` und `ggml-org/Qwen4-35B-A3B-GGUF` sowie aus der Ollama-Tagliste `qwen4`, alle am 7. Dezember 2026 gelesen. Durchsatzzahlen sind die eigenen Benchmarks des Hugging-Face-Launch-Posts, keine unabhängigen Messungen. Engine-Flags ändern sich schnell, also prüfe die verlinkten Rezepte, bevor du eines kopierst.
</VerifyNote>

## Die Ein-Satz-Version

Qwen4-35B-A3B ist ein MoE mit 256 Experten, das pro Token wenig rechnet
(die Model Card sagt 3 Mrd. aktiv, der Hugging-Face-Post etwa 3,8 Mrd.),
aber zusätzlich zu seinen 35 Mrd. „Haupt“-Gewichten eine n-Gramm-Nachschlagetabelle
mit 20,5 Mrd. Parametern und einen 2-Mrd.-Kopf für
Multi-Token-Prediction mitbringt. Du lädst und speicherst etwa 57 Mrd.
Parameter, während Rechenaufwand pro Token und KV-Cache klein bleiben, weil
nur jeder vierte Layer einen solchen hält.

## Falle 1: „35B“ ist nicht das, was du herunterlädst

Die Model Card nennt die Parameter als *„35B with 3B activated, plus 20B
n-gram embedding and 2B MTP“*. Der Name zählt nur die erste Zahl.
Die Safetensors-Metadaten auf dem Hub summieren sich auf **56.823.261.808
BF16-Parameter**, das sind **113,6 GB** auf der Platte. Quantisierte Builds
skalieren von dieser Summe aus, nicht von 35 Mrd.:

| Build | Größe (gelesen am 07.12.2026) | Quelle |
|---|---|---|
| BF16 safetensors | 113,6 GB | `Qwen/Qwen4-35B-A3B` |
| GGUF Q8_0 | ~49,0 GB, plus 0,6 GB Vision-Projektor | `ggml-org/Qwen4-35B-A3B-GGUF` |
| GGUF Q4_K_M | ~32,9 GB, plus 0,6 GB Vision-Projektor | `ggml-org/Qwen4-35B-A3B-GGUF` |
| GGUF Q2_K | ~27,9 GB | `ggml-org/Qwen4-35B-A3B-GGUF` |
| Ollama `qwen4:latest` / `35b-a3b` | 36–37 GB | ollama.com/library/qwen4 |
| MTP-Drafter (optional) | 1,1 GB (Q4_0) bis 3,8 GB (BF16) | `ggml-org/Qwen4-35B-A3B-GGUF` |

Die praktische Folge: Ein dichtes 35B-Modell mit 4 Bit ist normalerweise eine
20-GB-Datei, die auf eine 24-GB-GPU passt. Dieses nicht. Wenn du eine
Maschine nach dem Namen dimensioniert hast, fasst eine 24-GB-Karte oder ein
32-GB-Mac den Standard-Ollama-Tag nicht zusammen mit einem brauchbaren
Kontext. Plane 48 GB Unified Memory oder mehr ein, oder Auslagerung (siehe
Falle 2).

Beachte auch, dass Q2_K nur etwa 5 GB gegenüber Q4_K_M spart. Das ist unsere
Lesart der Dateiliste, und sie legt nahe, dass ein großer Teil der Datei bei
geringeren Bitbreiten kaum schrumpft. Auf 2 Bit zu gehen bringt wenig Platz
und kostet Qualität.

## Wie es 1M Tokens Kontext auf eine Maschine bekommt

Der Decoder besteht aus zehn Wiederholungen eines Vier-Layer-Blocks: drei
**Gated-DeltaNet**-Layer, dann ein **Qwen-Sparse-Attention-Layer (QSA)**,
jeweils gefolgt von einem MoE-Block. Die beiden Layertypen gehen
unterschiedlich mit Speicher um:

- **Gated DeltaNet** ist ein Linear-Attention-Layer. Er hält ein Gedächtnis
  fester Größe und aktualisiert es mit jedem Token, sodass er keinen
  wachsenden KV-Cache aufbaut, egal wie lang der Kontext wird.
- **QSA**-Layer können auf jedes frühere Token zurückblicken. Ein kleiner
  Indexer mittelt Keys über Gruppen von vier Tokens und wählt bis zu 512
  Gruppen pro Query, sodass jeder Attention-Schritt höchstens etwa 2.048
  echte Tokens liest statt alle.

Den KV-Cache kannst du selbst aus `config.json` abschätzen. Nur die 10
QSA-Layer speichern Keys und Values: 2 KV-Heads × 256 Dimensionen × 2
(K und V) × 2 Byte = **20.480 Byte pro Token**. Bei 1.048.576 Tokens sind das
etwa **21 GB in BF16**. Hielten alle 40 Layer einen Cache derselben Form,
wären es etwa 86 GB. Das ist unsere eigene Rechnung aus der veröffentlichten
Konfiguration; den kleinen Indexer-Cache und den festen DeltaNet-Zustand
lässt sie weg. Engines können ihn weiter verkleinern: Das vLLM-Rezept im
Launch-Post speichert den KV-Cache als `nvfp4` und die Indexer-Keys als `fp8`.

Der Kompromiss: Sparse Attention liest nur die Tokens, die der Indexer
auswählt. Ob das für *deine* Aufgabe mit langen Dokumenten reicht, musst du
testen, nicht annehmen. Die Seite zu
[Strata und Qwen3.8-Flash-Next](/docs/models/strata-qwen-flash-next-gaming-gpu)
zeigt, wie eine KV-Einstellung Needle-Tests bestehen und trotzdem bei echten
Dokumenten an Genauigkeit verlieren kann. Hier gilt dieselbe Vorsicht.

## Falle 2: Über ein Drittel des Modells ist eine Nachschlagetabelle

Layer 2 enthält das **Per-Layer-n-Gram-Embedding (PLE)**, eine Tabelle mit
20,5 Mrd. Parametern, indiziert durch die letzten zwei und letzten drei
Tokens. Laut Hugging-Face-Post liest jedes Token davon nur **16 Zeilen**
(acht für das Bigramm, acht für das Trigramm), gatet sie und addiert sie zu
den Residual-Strömen.

Wegen dieses Zugriffsmusters ist die Tabelle der naheliegende Kandidat, um
von der GPU herunterzuwandern. Sie macht über ein Drittel der gespeicherten
Parameter aus, aber fast nichts vom Rechenaufwand pro Token, und jeder
Schritt berührt nur wenige Kilobyte davon. Die oMLX-Runtime für Apple Silicon
unterstützt laut demselben Post bereits **PLE-Offloading auf SSD**. Bei
anderen Engines lies deren Qwen4-Hinweise, bevor du dieselbe Option
annimmst. Ein llama.cpp-Äquivalent haben wir nicht bestätigt.

## Falle 3: Der Tokenizer hat zwei Pfade, und sie sind sich bei den IDs uneinig

Qwen liefert einen **Referenz-Tokenizer** (`encoding_qwen4.py`, braucht
`tiktoken` und `trust_remote_code=True`) und empfiehlt ihn. Ein
Jinja-Chat-Template liegt unter `tokenizer-compat/` *nur zur
Abwärtskompatibilität* bei.

Der Unterschied liegt darin, wie Steuertokens erkannt werden. Die
Referenzimplementierung unterscheidet echte Steuertokens von denselben
Zeichen, die im Inhalt getippt wurden. Ihr eigenes Beispiel zeigt, wie
`<think>` in einer Nutzernachricht als gewöhnlicher Text tokenisiert wird,
nicht als Reasoning-Begrenzer. Der Kompatibilitätspfad rendert denselben
*String*, aber die Tokenizer-README warnt, dass sich die resultierenden
**Token-IDs unterscheiden können**.

Daraus folgen zwei Konsequenzen, die zweite ist unsere Schlussfolgerung:

1. Wenn du Ausgaben oder Log-Wahrscheinlichkeiten zwischen Engines
   vergleichst (etwa transformers gegen einen GGUF-Build mit
   Jinja-Template), können kleine Abweichungen vom Tokenisierungspfad
   stammen, nicht von den Gewichten.
2. Text, der wie ein Steuertoken *aussieht* und von einem Nutzer, einer
   Webseite oder einem Tool-Ergebnis kommt, wird nur von dem Pfad sicher
   behandelt, der beides trennt. Wenn du nicht vertrauenswürdige Inhalte in
   einen lokalen Agenten speist, bevorzuge Engines und Modi mit der
   Referenzkodierung und lies
   [GGUF-Malware: Das Chat-Template ist ein Programm](/docs/security/gguf-chat-template-malware)
   zu den Risiken auf Template-Seite.

Ein zweites, leiseres Kompatibilitätsproblem betrifft **Tool-Argumente**. Der
Kompatibilitäts-Parser für Antworten belässt den Parametertext wie
geschrieben. Ein Wert wie `75001` bleibt ein String, außer du übergibst
dieselben `tools=`-Schemas an einen transformers-Parser, der sie unterstützt
(die README sagt, er sei mit 5.24.0 getestet). Ältere Parser, auch 5.13.0,
liefern Strings. Prüfe die Typen in deinem Tool-Handler, statt dem Parsing
zu vertrauen.

## Falle 4: Thinking bleibt standardmäßig erhalten, und dein Client muss mitmachen

Qwen4 denkt standardmäßig mit `reasoning_effort="high"`, mit
`preserve_thinking` **an**. Das offizielle Beispiel hängt das
`reasoning_content` der Assistant-Nachricht zusammen mit dem `content` wieder
an den Nachrichtenverlauf an. Viele OpenAI-kompatible Chat-Clients lassen
Reasoning-Felder beim Neuaufbau des Verlaufs weg. Mit einem solchen Client
sieht das Modell seine früheren Überlegungen nie, auch wenn die Einstellung
sagt, sie blieben erhalten. Das ist unsere Schlussfolgerung aus dem
Protokoll, also prüfe, was dein Client tatsächlich sendet.

Die Aufwandsstufen sind `xhigh`, `high` (Vorgabe), `low` und `off`.
`enable_thinking=False` funktioniert weiterhin und entspricht `off`. Das
Modell kann auch direkt ohne Nachdenken antworten, wenn es eine Aufgabe für
einfach hält, selbst oberhalb von `off`. Die Model Card warnt, dass
**geringerer Aufwand in Agentenschleifen nicht automatisch schneller ist**.
Flachere Analyse kann mehr Fehlschläge und Wiederholungen verursachen, was
Gesamtzeit und Tokens erhöhen kann. Miss die Zeit bis zum Abschluss der
ganzen Aufgabe, nicht die Zeit pro Zug.

## Einstellungen, die zählen

<Steps items={[{title: "Sampling nach Modus wählen, nicht aus Gewohnheit", body: "Thinking: temperature 1.0, top_p 0.95, top_k 20, presence_penalty 0. Ohne Thinking: temperature 0.7, top_p 0.80, top_k 20, presence_penalty 1.5. Die Card erlaubt presence_penalty von 0 bis 2 gegen endlose Wiederholungen, warnt aber, dass hohe Werte Sprachmischung verursachen können."}, {title: "Genug Raum zum Fertigwerden geben", body: "Für agentische Arbeit im 1M-Fenster schlägt die Card bis zu 262.144 Tokens Reasoning und 131.072 für die Endantwort vor, wo dein Framework sie getrennt begrenzen lässt. Ein niedriges max_tokens schneidet Denkläufe ab."}, {title: "Den MTP-Drafter einschalten", body: "Das Modell bringt einen eigenen Multi-Token-Prediction-Kopf mit. In llama.cpp: --spec-type draft-mtp --spec-draft-n-max 3. Der Launch-Post maß +22 % Generierungstempo mit Q4 auf einem Apple M5. Die vLLM- und SGLang-Rezepte nutzen 2 Draft-Tokens."}, {title: "Das Videobudget nur bei Bedarf erhöhen", body: "Der mitgelieferte Video-Preprozessor ist bewusst konservativ. Für stundenlange Videos empfiehlt die Card longest_edge 469762048 (etwa 224k Video-Tokens) in video_preprocessor_config.json oder die entsprechende Engine-Überschreibung."}, {title: "Die dedizierten Parser nutzen", body: "In vLLM und SGLang mit --tool-call-parser qwen4 und --reasoning-parser qwen4 ausliefern. Ein generischer Parser kann Reasoning und Tool-Aufrufe falsch trennen."}]} />

<PromptCard title="Lokaler Schnellstart (llama.cpp, Q4 mit MTP-Drafter)">{`llama serve -hf ggml-org/Qwen4-35B-A3B-GGUF:Q4_K_M \\
  --spec-type draft-mtp --spec-draft-n-max 3

# then, from any OpenAI-compatible client:
curl http://localhost:8080/v1/chat/completions -H "Content-Type: application/json" -d '{
  "model": "qwen4",
  "messages": [{"role": "user", "content": "Summarise this repo layout"}],
  "chat_template_kwargs": {"reasoning_effort": "low"}
}'`}</PromptCard>

Das Äquivalent mit Ollama ist `ollama run qwen4`. Es zieht den 36–37 GB
großen Standard-Tag, also prüfe zuerst deinen freien Speicher.

## Wie schnell, auf welcher Hardware

Der Hugging-Face-Launch-Post berichtet für BF16 auf **einer einzelnen H200
(141 GB)** mit MTP Speculative Decoding:

| Engine | Eine Anfrage | 64 gleichzeitige Anfragen |
|---|---|---|
| vLLM | ~330 tok/s, ~90 ms bis zum ersten Token | ~2.660 Ausgabe-tok/s |
| SGLang | ~260 tok/s, ~80 ms bis zum ersten Token | ~2.180 Ausgabe-tok/s |

Das sind Herstellerzahlen auf Rechenzentrums-Hardware. Auf einem Mac oder
einer Consumer-GPU erwarte einen Bruchteil davon. Die +22 % durch MTP auf
einem M5 sind die bisher einzige veröffentlichte Apple-Silicon-Zahl.

## Eine Trainingslektion im Launch-Post

Der Hugging-Face-Post enthält ein kleines RL-Feintuning-Rezept (TRLs
asynchrones GRPO, LoRA), das dem Modell beibringt, Sicherheitsmeldungen zu
triagieren. Sein eigenes Ergebnis ist eine nützliche Warnung. Bei 12
zurückgehaltenen Aufgaben bestand das Basismodell **4**, der Adapter nach 50
Updates **6** und der Adapter nach 100 Updates **3**, unter dem Basismodell,
*während die Trainingsbelohnung weiter stieg*. Behalte eine Evaluation auf
zurückgehaltenen Daten und wähle Checkpoints damit, nicht mit der
Belohnungskurve.

## Wann du danach greifen solltest

- **Gute Wahl:** ein privates, Apache-lizenziertes lokales Modell für lange
  Dokumente, Screenshots oder Video, auf einem Mac mit 48 GB+ oder einer
  einzelnen großen GPU, und selbst gehostetes Serving, bei dem geringer
  Rechenaufwand pro Token hohe Parallelität billig macht.
- **Zweimal überlegen:** 24-GB-Karten ohne Auslagerung; Workloads, bei denen
  jedes Token eines langen Kontexts exakt gelesen werden muss; Aufgaben, bei
  denen Frontier-Qualität mehr zählt als Datenschutz oder Kosten. Dafür siehe
  [Lokal oder Claude für Agentenarbeit](/docs/models/local-or-claude-agent).
- **Erst vergleichen:** Das größere Qwen3.8-Flash-Next nutzt dieselbe
  Architekturfamilie. Der Hugging-Face-Post nennt das neue Modell *in manchen
  Aufgaben vergleichbar oder besser*, also gewinnt es nicht immer.

<Flashcards title="Qwen4-Vokabular" cards={[{front: "A3B", back: "Etwa 3 Mrd. Parameter pro Token aktiv (der HF-Post sagt ~3,8 Mrd.). Das beschreibt den Rechenaufwand pro Token, nicht die Dateigröße."}, {front: "PLE (Per-Layer-n-Gram-Embedding)", back: "Eine Nachschlagetabelle mit 20,5 Mrd. Parametern in Layer 2, indiziert durch die jüngsten Bigramme und Trigramme. Jedes Token liest 16 Zeilen, sodass sie günstig auslagerbar ist."}, {front: "Gated DeltaNet", back: "Linear-Attention-Layer mit Gedächtnis fester Größe. Drei von vier Qwen4-Layern, und er lässt keinen KV-Cache wachsen."}, {front: "QSA (Qwen Sparse Attention)", back: "Jeder vierte Layer. Ein Indexer wählt bis zu 512 Vierer-Tokengruppen, sodass jeder Schritt höchstens etwa 2.048 Tokens irgendwo im Kontext betrachtet."}, {front: "MTP", back: "Multi-Token-Prediction-Kopf (etwa 2 Mrd. Parameter), der Tokens für Speculative Decoding vorschlägt."}, {front: "preserve_thinking", back: "Standardmäßig an. Früheres reasoning_content bleibt im Verlauf, aber nur, wenn dein Client es zurücksendet."}]} />

## Quiz

<Quiz questions={[{q: "Warum braucht der standardmäßige 4-Bit-Build von Qwen4-35B-A3B rund 33–37 GB statt ~20 GB?", options: ["Ollama speichert ihn in BF16", "Das Modell speichert ~56,8 Mrd. Parameter: 35 Mrd. Hauptgewichte plus eine 20,5-Mrd.-n-Gramm-Tabelle und einen 2-Mrd.-MTP-Kopf", "Der 1M-Kontext ist in der Datei vorbelegt", "Der Vision-Encoder ist 15 GB groß"], answer: 1, explain: "Der Name zählt nur die Hauptgewichte. Die Safetensors enthalten 56,8 Mrd. Parameter, und quantisierte Dateien skalieren von dieser Summe aus."}, {q: "Wie groß ist der BF16-KV-Cache beim vollen 1M-Token-Kontext laut der Rechnung aus der Konfiguration ungefähr?", options: ["Etwa 2 GB", "Etwa 21 GB", "Etwa 86 GB", "Etwa 340 GB"], answer: 1, explain: "Nur die 10 QSA-Layer halten KV: 2 Heads × 256 Dimensionen × 2 × 2 Byte = 20.480 Byte pro Token, etwa 21 GB bei 1M Tokens. Mit allen 40 Layern wären es etwa 86 GB."}, {q: "Welcher Teil des Modells ist der beste Kandidat für SSD-Auslagerung, und warum?", options: ["Die MoE-Experten, weil sie dünn besetzt sind", "Die QSA-Layer, weil es wenige sind", "Die PLE-Tabelle, weil jedes Token nur 16 ihrer Zeilen liest", "Der Vision-Encoder, weil er optional ist"], answer: 2, explain: "Die n-Gramm-Tabelle ist über ein Drittel der gespeicherten Parameter, aber jeder Schritt liest nur wenige Kilobyte davon. oMLX unterstützt das Auslagern auf SSD bereits."}, {q: "Du setzt reasoning_effort in einem mehrstufigen Agenten auf low, um Zeit zu sparen, und die Gesamtlaufzeit steigt. Was sagt die Model Card?", options: ["Das ist ein Bug", "Geringerer Aufwand kann mehr Fehlschläge und Wiederholungen bedeuten, sodass die ganze Aufgabe länger dauern kann", "Low deaktiviert Tools", "Low wird nur in SGLang unterstützt"], answer: 1, explain: "Die Latenz pro Zug sinkt, aber flachere Analyse kann Wiederholungen hinzufügen. Miss die Zeit bis zum Abschluss der ganzen Aufgabe."}, {q: "Ein Tool-Aufruf liefert die Postleitzahl 75001 als String '75001', obwohl dein Schema integer verlangt. Wahrscheinlichste Ursache?", options: ["Das Modell ignoriert Schemas", "Du hast den Jinja-Kompatibilitäts-Parser genutzt, ohne tools= an einen Parser zu übergeben, der typisierte Argumente unterstützt", "MTP-Decoding verfälscht Zahlen", "Ganzzahlen werden in Qwen4 nicht unterstützt"], answer: 1, explain: "Der Kompatibilitäts-Parser belässt den Parametertext wie geschrieben. Übergib dieselben Tool-Schemas an einen Parser, der sie unterstützt, oder wandle die Typen in deinem Handler um."}]} />

## Quellen & Weiterlesen

- [Model Card Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B): Parameteraufschlüsselung, Layer-Aufbau, Sampling, Reasoning-Aufwand, Hinweise zu Ausgabelänge und Video
- [Tokenizer-README zu Qwen4](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/README-tokenizer.md): Referenzkodierung gegen Jinja-Kompatibilität, Unterschiede bei Token-IDs, typisiertes Parsen von Tool-Argumenten
- [`config.json`](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/config.json): die Layertypen und Head-Größen hinter der KV-Cache-Schätzung
- [Hugging-Face-Launch-Post: Qwen4](https://huggingface.co/blog/qwen4): QSA-Indexer, PLE-Lookups, Engine-Rezepte, MTP-Beschleunigung, H200-Durchsatz, TRL-GRPO-Beispiel
- [ggml-org/Qwen4-35B-A3B-GGUF](https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF): offizielle GGUF-Quantisierungen, Vision-Projektor, MTP-Drafter-Dateien
- [Ollama-Bibliothek: qwen4](https://ollama.com/library/qwen4/tags): Tag-Größen
- [vLLM-Rezept](https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B) und [SGLang-Cookbook](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B)
- [heise: Qwen4 opens up](https://www.heise.de/en/news/Qwen4-opens-up-Alibaba-releases-model-with-open-weights-11549776.html): Berichterstattung zum Start

## Weiter

- [Modelle lokal mit Ollama betreiben](/docs/models/run-models-locally-ollama): der praktische Einstieg, falls du noch nie ein lokales Modell ausgeliefert hast
- [Strata: ein 125B-MoE mit 94 tok/s auf einer 12-GB-Karte](/docs/models/strata-qwen-flash-next-gaming-gpu): die größere Schwesterarchitektur und die Qualitätsrechnung aggressiver lokaler Tricks
- [DeepSeek, Qwen & die offenen Modelle](/docs/models/deepseek-qwen-open-models): wo Qwen in der Open-Weight-Landschaft steht

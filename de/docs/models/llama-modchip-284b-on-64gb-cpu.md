# llama-modchip: ein 284B-Modell auf 64 GB RAM, ehrlich gelesen

> Source: https://derob98.github.io/ailmanac/de/docs/models/llama-modchip-284b-on-64gb-cpu · AILmanac (CC BY 4.0) · last verified 2026-11-11

483 Punkte auf Hacker News dafür, DeepSeek-V4-Flash auf einer Laptop-CPU ohne GPU auszuführen. Der Mechanismus ist echt und wirklich clever — zwei neue Block-64-Tensortypen mit SIMD-Dekodierung in einer einzigen Instruktion, die Suche einer Schach-Engine als Speculator ohne Draft-Modell und Huge Pages, die dTLB-Misses pro Token von 18,42 Mio. auf 0,31 Mio. senken. Aber es ist eine 1,69-Bit-Quantisierung, die „verlustfreien“ Zahlen werden gegen die ohnehin schon 1,7-Bit-Datei gemessen statt gegen BF16, und in einem Thread mit 208 Kommentaren hat niemand die Schlagzeile auf 64 GB x86 reproduziert. Was es ist, was man ausführen sollte und was man bezweifeln sollte.

<LevelBadge level="advanced" />

Am **8. November 2026** erreichte ein GitHub-Projekt namens [llama-modchip](https://github.com/synchopate/llama-modchip) auf Hacker News **483 Punkte und 208 Kommentare** unter dem Titel *„284B DeepSeek on 64GB RAM, no GPU.“* Es steht jetzt bei **926 Sternen**, erst am 29. Oktober angelegt.

Die Behauptung ist von der Sorte, die Leute einen neuen Tab öffnen lässt: ein MoE der Frontier-Klasse mit 284 Milliarden Parametern, das mit **9–10 Token pro Sekunde reinem Decode** auf einer 16-Kern-Laptop-CPU läuft, mit **null GPUs und null Swap**. Und die Technik darunter ist echt — es gibt hier zwei neue GGML-Tensortypen, einen Speculative Decoder, der von Schach-Engines geborgt ist, und eine Erkenntnis zum Speicher-Paging, die die meiste CPU-Inferenzarbeit übersieht.

Es gibt auch eine Lücke zwischen dem, was die README behauptet, und dem, was jemand unabhängig gemessen hat, und der Thread hat sie nie ganz festgenagelt. Zwei der am stärksten hochgewählten Kommentare waren *skeptisch gegenüber der Qualität*, eine der am stärksten hochgewählten *Verteidigungen* beschrieb einen Mechanismus, den das Projekt nicht verwendet, und das projekteigene Community-Leaderboard mit 20 Einträgen betrifft — fast vollständig — ein **anderes, viel kleineres Modell**.

Diese Seite trennt die drei.

<Callout type="objectives" items={[
  "Mit der Zahl beginnen, die die Schlagzeile auslässt: Das ist eine gemischte Quantisierung mit ~1,69 Bit pro Gewicht, wobei der Großteil der Experten-Gewichte bei 1,5–2 Bit liegt",
  "Den tatsächlichen Mechanismus verstehen — und warum „SSD-Streaming“ (die am stärksten hochgewählte Verteidigung des Threads) genau falsch herum ist",
  "Die zwei wirklich neuen Teile kennenlernen: Block-64-Tensortypen, die mit EINER SIMD-Instruktion dekodiert werden, und einen Speculator ohne Draft-Modell, gebaut aus der Suche einer Schach-Engine",
  "Sehen, warum Transparent Huge Pages, nicht die Arithmetik, der dominierende Flaschenhals bei CPU-MoE sind — 18,42 Mio. dTLB-Misses pro Token herunter auf 0,31 Mio.",
  "Die Messfalle erkennen: Die „verlustfrei“- und „KLD 1.00000“-Zahlen beziehen sich auf die bereits quantisierte Datei, nicht auf BF16. Es gibt nirgends eine Perplexity-gegen-BF16-Tabelle für das 284B",
  "Wissen, dass niemand die Schlagzeile auf 64 GB x86-CPU reproduziert hat und warum das Community-Leaderboard nicht sagt, was es zu sagen scheint",
  "Es trotzdem ausführen, wenn Sie wollen — mit den richtigen Flags, den richtigen Erwartungen und einer Einstellung, die den Long-Context-Recall von perfekt auf null bringt"
]} />

## Die Ein-Satz-Version

`llama-modchip` ist ein **Patch-Set gegen llama.cpp** plus ein Offline-GGUF-Transcoder, der `DeepSeek-V4-Flash-0731` (284,33B insgesamt, **13,17B aktiv**, MoE) in eine gemischte Quantisierung mit durchschnittlich **1,69 bpw** und **56,56 GiB auf der Platte** umpackt, sodass alle Gewichte auf einer 64-GB-Maschine **im RAM resident** bleiben — und seinen Einfallsreichtum dann in Speicherzugriffsmuster und Spekulation steckt statt in Arithmetik.

## 1. Die Zahl, die die Schlagzeile auslässt

Vor allem anderen: **Das ist ein Modell unter 2 Bit.** Die Mischung ist nicht einheitlich, was der interessante Teil ist, aber der Großteil hat sehr geringe Präzision:

| Komponente | Format | Bit/Gewicht |
|---|---|---|
| 256 geroutete Experten (der Großteil, ~48,2 GiB) | `IQ1_S`, mit sensitivitätsverankerten Schichten bei `IQ1_M` / `IQ2_XXS` | **1,5625** / 1,75 / 2,06 |
| MLA `attn_k_b` + Sparse-Indexer-Tensoren | **Fractal-64** (`GGML_TYPE_Q2_0`), transkodiert aus Q5_K | 3,75 |
| Einige aktive dichte/geteilte Projektionen (v2.5.0) | **LUT-VQ3-64** (`GGML_TYPE_VQ3_0`) | 3,00 |
| Dichte MLA-Projektionen, geteilte Experten, Blöcke 0–2, Embeddings | `Q5_K` / `Q6_K` / `F32` | 5–32 |
| **Effektiver Durchschnitt** | — | **1,69** |

Zwei Hacker-News-Kommentatoren rechneten das nach, was die README nicht tut. Einer, der `DeepSeek-V4-Flash-0731` ausgiebig genutzt hatte, sagte, es brauche etwa 150 GB RAM, um mit unquantisiertem KV richtig zu laufen, dass selbst ein 97-GB-Build in Q2XS „sehr deutliche Divergenz“ zeige und dass ein lobotomiertes Modell zu betreiben, nur um sagen zu können, man habe es getan, nicht bemerkenswert sei. Ein anderer merkte an, die finale GGUF sei etwa **75 % so groß wie der kleinste Community-Build in `IQ1_S`** — „was allein schon viel über seine Qualität aussagen sollte“ — und dass der vom Projekt genannte Ausgangspunkt `IQ2_XXS` mit 76,87 GiB zu keiner veröffentlichten Community-Quantisierung passe, was nahelegt, dass `IQ1_S` und `IQ2_XXS` irgendwo verwechselt wurden.

Es gibt im Thread ein echtes Gegenargument, und es verdient gleiche Gewichtung: Eine Quantisierung unter 4 Bit eines *viel größeren* Modells schlägt oft eine 4-Bit-Quantisierung eines kleineren, und ein Kommentator argumentierte, dass, weil dieses Modell nativ 4-Bit ist, eine 2-Bit-Quantisierung davon näher an einer 4-Bit-Quantisierung eines BF16-Modells liegt, als die Rohzahl vermuten lässt. Falls das zutrifft, verändert es das Qualitätsbild wesentlich. **Niemand im Thread lieferte in die eine oder andere Richtung Belege.**

<Callout type="warning">
Die Qualitätsbelege des Projekts entscheiden das nicht, wegen dessen, womit sie gemessen werden. Die „verlustfrei“-Behauptung und die Zahlen `1.00000` für Logit-Kosinus / KLD vergleichen die gepatchte Laufzeit mit der **ungepatchten Laufzeit auf derselben bereits 1,7-Bit-Datei** — sie zeigen also, dass die Patches das Dekodieren nicht beschädigen. Sie sind kein Vergleich mit BF16. Es gibt im Repo **nirgends eine Perplexity-gegen-BF16-Tabelle für das 284B**. Die einzige veröffentlichte Perplexity-Zahl betrifft das 30B-Modell Nemotron (2,086 ± 0,037, von der Community beigetragen).
</Callout>

## 2. Es ist das Gegenteil von SSD-Streaming

Die am stärksten hochgewählte *Verteidigung* im Thread lobte das „Prefill per SSD-Streaming“ des Projekts. Das ist ein Missverständnis, und es lohnt sich, es zu korrigieren, weil es das Design umkehrt.

Der ganze Sinn ist, **unter die RAM-Obergrenze zu kommen, damit nichts von der Platte gestreamt wird.** Die Prämisse der Modellkarte ist ausdrücklich: Eine Datei mit 76,87 GiB auf einer 64-GB-Maschine löst entweder den Linux-OOM-Killer aus oder streamt von NVMe, und Streaming lässt den Durchsatz zusammenbrechen. Die Behauptung lautet **0 Bytes Swap**, bei resident etwa **57,6–58,9 GiB** (die Quellen widersprechen sich; siehe §7). NVMe taucht in der Pipeline genau einmal auf — als der Ort, von dem die Quell-GGUF beim Offline-Transkodieren gelesen wird. Im Inferenzpfad kommt es nicht vor.

Wenn Sie den echten Ansatz mit Expert-Streaming von der SSD wollen: Das ist eine andere Architektur mit anderen Abwägungen — siehe [Colibrì: ein 744B-MoE von Ihrer SSD ausführen](/docs/models/colibri-stream-frontier-moe-from-ssd).

## 3. Was wirklich neu ist

Drei Teile hier sind nicht nur Tuning, und sie sind der Grund, warum das bei Leuten Aufmerksamkeit fand, die Inferenz-Engines bauen.

### Block-64-Tensortypen, die Sie mit einer Instruktion dekodieren

Die Low-Bit-K-Quants des Standard-llama.cpp verwenden einen **Super-Block mit 256 Gewichten** und entpacken mit einer Folge von Shifts und Masken. `llama-modchip` fügt stattdessen zwei Block-64-Typen hinzu:

- **Fractal-64** (`GGML_TYPE_Q2_0 = 40`): 30 Bytes pro 64 Gewichte = **3,75 bpw**. Ein FP16-Super-Scale, 4-Bit-Sub-Scales und eine nichtlineare Lookup-Tabelle mit 8 Stufen — dekodiert mit einem einzigen `VPSHUFB`.
- **LUT-VQ3-64** (`GGML_TYPE_VQ3_0 = 43`): 24 Bytes pro 64 Gewichte = **3,00 bpw**. 128 dreidimensionale Lloyd-Max-Zentroide, dauerhaft in **sechs ZMM-Registern** gehalten und mit `VPERMI2B` von AVX-512 VBMI dekodiert.

Der genannte Grund für Block-64 ist erfreulich konkret: Der 256-Gewichte-Super-Block von Q3_K teilt Nemotrons Zwischendimension **1856** nicht. Eine Blockgröße, gewählt, um zum Modell zu passen, statt zur Konvention.

Auch die bei der Transkodierung verwendete Experten-Wichtigkeitsmetrik ist kalibrierungsfrei — ein geschlossener SwiGLU-Second-Moment-Proxy, den der Autor SwiGLU-H2 nennt, berechnet als `‖W_gate[j,:]‖² · ‖W_up[j,:]‖²`. Kein Kalibrierdatensatz, was eine ganze Klasse von Fehlern der Art „mit den falschen Daten quantisiert“ beseitigt.

### Eine Schach-Engine als Speculative Decoder

Speculative Decoding braucht normalerweise ein kleines Draft-Modell. Das Projekt argumentiert, dass das auf der CPU rechnerisch unmöglich ist: Ein 1B-Parameter-Draft-Modell mit 600 MB und 5 Schritten bedeutet **3,0 GB DDR5-Lesezugriffe ≈ 40 ms**, gegenüber einem Forward-Pass des Zielmodells von 25 ms. Der Draft kostet mehr als das, wofür er entwirft.

Also gibt es kein Draft-Modell. Stattdessen gibt es eine **1,64 MB** große Struktur, die in L2/L3 resident bleibt: eine FNV-64-Hash-Kaskade, einen PPM-Prädiktor, Skip-Grams, ein Makro-Codebuch mit 11.382 Einträgen, eine lineare Hot-Logit-Sonde — und obendrauf eine **Zobrist-Transpositionstabelle mit Principal-Variation-Search und Singular-Horizon-Extension**, direkt aus dem Design von Schach-Engines übernommen. Der Autor nennt es „Stockfish-PVS“.

Behaupteter Effekt: Decode von 9,06–9,95 tok/s auf **11,5–14,7 tok/s**, und im v2.5.0-Fall „agentic tool burst“ **19,4–25,3 tok/s** — was Sinn ergibt, weil Agenten-Transkripte extrem vorhersagbarer Text sind.

### Huge Pages sind der Flaschenhals, nicht FLOPs

Die Zahl, die Ihre Sicht auf CPU-MoE-Inferenz umrahmen sollte: Das Aktivieren von `MADV_HUGEPAGE` (2-MB-Transparent-Huge-Pages) auf der Gewichtsarena soll die **dTLB-Load-Misses von 18,42 Millionen pro Token auf 0,31 Millionen** senken — eine Reduktion um etwa das 59-Fache.

Das ist ein Problem der Adressübersetzung, kein Rechenproblem. Die übrige mikroarchitektonische Arbeit folgt demselben Thema: nicht-temporales Prefetch (`_MM_HINT_NTA`) für kalte KV- und MoE-Gewichtsströme, In-Memory-Umpacken `q4_0_8x8` mit AVX-512 VNNI, 1:1-Pinning auf physische Kerne über `OMP_PROC_BIND=close`, CCD-bewusste Thread-Platzierung, vierstufiges Prefill-Tiling über Register/L1D/L2/L3 und ein registerstationärer AVX-512-FlashAttention-Kernel.

### Der eine Trick, der sich unabhängig davon überträgt

Selbst wenn Sie dieses Projekt nie ausführen, übernehmen Sie das: **KV-Cache-Snapshots in `/dev/shm`.** Starten Sie `llama-server` mit `--slot-save-path /dev/shm`, dann `POST /slots/0?action=restore`, um ein gespeichertes Präfix neu zu laden. Der behauptete Effekt bei einem 85 MB großen Prompt-Präfix im Stil von Claude Code mit 40 Tools ist eine Wiederherstellung in **Dutzenden Millisekunden** gegenüber einer **kalten Prompt-Auswertung von 65,8 Sekunden**.

Das ist die Einstellung mit dem größten Hebel für alle, die ein lokales Modell hinter einem Agent-Harness betreiben, denn Agenten-Präfixe sind lang, bei jedem Aufruf identisch und würden sonst jedes Mal von Grund auf neu ausgewertet. (Die berichtete Wiederherstellungszeit variiert in den eigenen Dokumenten des Projekts stark — 10,4, 13, 13,06, 17,2–39,3, 18,9 und 32,6 ms tauchen alle auf. Behandeln Sie die *Größenordnung* als die Behauptung.)

## 4. Das Reproduktionsproblem

Das ist der Teil, den ein sorgfältiger Leser am meisten braucht, und er steht in keiner der Berichterstattungen.

Das Repo hat ein Community-Leaderboard mit etwa **20 Einträgen**, jeder mit einem GitHub-Issue verlinkt — was wie starke unabhängige Validierung aussieht. **Fast jeder Eintrag betrifft das 30B-Modell Nemotron, nicht das 284B DeepSeek.** Der Issue-Tracker fungiert als Leaderboard statt als Fehlerwarteschlange: 18 von 20 offenen Issues sind Benchmark-Einreichungen.

Für das 30B sind die Reproduktionen echt und breit, was für sich genommen wissenswert ist — ein Threadripper PRO 7985WX erreichte 73,84–80,14 tok/s Decode, AWS Graviton3 mit 8 vCPUs ~41–45, ein reiner AVX2-EPYC 7402P 27,29 und ein Laptop mit Ryzen 7 5700U 13,04–14,48. Das ist eine wirklich nützliche Streuung.

Für das **284B auf 64 GB x86-CPU — die eigentliche Schlagzeile — gibt es genau einen Datenpunkt von Dritten, und er ist nicht diese Konfiguration**: ein Apple **M5 Max mit 64 GB Unified Memory**, der 20,70–23,60 tok/s von `llama-server` meldet, mit fünf reinen `IQ1_S`-MoE-Schichten, die auf die CPU gepinnt sind, und dem Rest auf **Metal**. Das ist GPU-beschleunigt, auf einer anderen ISA. Jede reine CPU-Zahl zum 284B geht auf den eigenen Ryzen 9 9955HX des Autors zurück.

<Callout type="key">
Ein Leaderboard mit 20 Einträgen, das ein *anderes Modell* validiert, ist der häufigste Weg, wie Behauptungen zur lokalen Inferenz verifiziert aussehen, obwohl sie es nicht sind. Prüfen Sie beim Lesen so etwas: Sind die Reproduktionen von der Schlagzeilen-Konfiguration, nicht vom leichten Fall des Projekts? Hier ist der leichte Fall 25-mal kleiner.
</Callout>

Zwei weitere Dinge aus dem Thread zum Mitnehmen:

- **Die vorkompilierten Binärdateien laufen nicht überall.** Mindestens zwei Personen meldeten Fehler auf Hardware ohne AVX-512 — „Illegal instruction (core dumped)“ bei einer, und bei einer anderen funktionierte keine der Binärdateien auf einem Xeon der Haswell-Ära, wobei die Dokumentation zum Neubau als unzureichend beurteilt wurde. AVX2-Fallbacks existieren in den Patches; die ausgelieferten Binärdateien setzen mehr voraus.
- **Die Kommentare „es ist unbenutzbar langsam“ betreffen einen anderen Aufbau.** Ein Sub-Thread, der ~116 s für eine kurze Übersetzung und ~4 s für 43 Eingabe-Token meldet, hängt an einer Demo, die jemand auf einer Maschine mit 128 GB Unified Memory ausführte — und es wird nie gesagt, dass `llama-modchip` beteiligt war. Der Autor der Demo antwortete, die Latenz stamme von Max-Thinking-Standards und nicht von der Inferenzgeschwindigkeit. Rechnen Sie diese Zahlen nicht diesem Projekt zu.
- **Die README wirkt maschinengeschrieben**, und mindestens sechs Kommentatoren sagten das unabhängig voneinander. Das ist eine Stilkritik, keine technische, aber deshalb verbrachte der Thread mehr Zeit mit Stimmungen als mit der Arithmetik, die wirklich zählt.

## 5. Was es auf der Referenzmaschine misst

Alle Zahlen unten stammen vom Autor, auf einem **AMD Ryzen 9 9955HX** (Zen 5, 16 Kerne / 32 Threads, 2 CCDs, 64 MB L3), **64 GB Dual-Channel-DDR5** (~71,7 GB/s anhaltend Multi-Core-Lesen), **ohne GPU, ohne Swap**, Linux.

| Konfiguration | Prefill | Decode |
|---|---|---|
| Ungepatchte `UD-IQ1_S`-Baseline, dieselbe Maschine | **OOM / Swap** | 5,91 tok/s |
| v2.5.0, verlustfreies Top-6 | ~41,1 tok/s | **9,05 tok/s** |
| v2.4.0 Fractal-64, Top-6 | 43,2–44,4 tok/s | 7,74–9,95 tok/s |
| Top-5 (`LLAMA_MOE_TOP_K=5`) | — | 9,68–10,15 tok/s |
| Top-4 + Gate-first-SwiGLU | — | 10,12–10,74 tok/s |
| Mit Stockfish-PVS-Spekulation | — | **11,5–14,7 tok/s** |
| v2.5.0 agentic tool burst | — | 19,4–25,3 tok/s |

**Lesen Sie die Prefill-Spalte, nicht die Decode-Spalte, wenn Sie das zum Coden einsetzen wollen.** Bei ~43 tok/s Prompt-Auswertung dauert eine Datei mit 2.000 Token etwa **45 Sekunden** bis zum ersten Ausgabe-Token — es sei denn, sie trifft den `/dev/shm`-Präfix-Cache. Für interaktive Agentenarbeit ist das die bindende Beschränkung, nicht die 9–14 tok/s Decode. Dieselbe Lektion in der gehosteten Welt ist [warum Agenten Token verbrennen](/docs/models/why-agents-burn-tokens).

## 6. Ausführen, und die eine Einstellung, die den Recall stillschweigend zerstört

<Steps items={[
  {title: "Zuerst ehrlich Ihre CPU prüfen", body: "Der Schlagzeilenpfad will AVX-512 mit VBMI (Zen 5 oder gleichwertig). AVX2 funktioniert, aber langsamer, und die vorkompilierten Binärdateien sind bei Nutzern mit älterer Hardware gescheitert. Das Repo liefert scripts/check_cpu_readiness.py — beachten Sie, dass der dokumentierte Aufruf ein entferntes Skript direkt in python3 pipet, laden Sie es also herunter und lesen Sie es, bevor Sie es ausführen, statt es per curl zu pipen."},
  {title: "Das quantisierte Modell holen, nicht das Original", body: "Das lauffähige Artefakt ist Synchopate/DeepSeek-V4-Flash-0731-Fractal-64GB-CPU-GGUF auf Hugging Face (3 Shards, MIT-getaggt, ~601 Downloads im letzten Monat). Es bündelt vorkompilierte Binärdateien llama-server-modchip und llama-cli-modchip für linux-x86_64."},
  {title: "Versuchen Sie das nicht mit Ollama oder LM Studio", body: "Sie scheitern mit „unknown tensor type 40“. Die neuen Typen existieren nur in der gepatchten Laufzeit. Es gibt außerdem keinen Vulkan- oder CUDA-Shader für Q2_0, daher müssen diese Tensoren in einem hybriden GPU-Aufbau auf der CPU bleiben — nutzen Sie MXFP4 oder Q4_0 für alles, was auf die GPU soll."},
  {title: "Den Server mit zu den physischen Kernen passenden Threads starten", body: "Setzen Sie -t und -tb auf Ihre Anzahl physischer Kerne (16 auf der Referenzmaschine), -fa on, und halten Sie -c zunächst moderat. Der 284B-Quickstart des Projekts verwendet -c 32768, nicht die 262144, die für die Behauptungen zum residenten RAM benutzt wurden — an der Kontextlänge geht Ihr restlicher RAM drauf."},
  {title: "Den Präfix-Cache einschalten, bevor Sie irgendetwas benchmarken", body: "Fügen Sie --slot-save-path /dev/shm hinzu und stellen Sie das Tool-Definitions-Präfix Ihres Agenten per POST /slots/0?action=restore wieder her. Das ist der Unterschied zwischen einer kalten Prompt-Auswertung von 65 Sekunden und einem Warmstart, und es dominiert jeden anderen Tuning-Regler für Agenten-Workloads."},
  {title: "LLAMA_ATTN_WINDOW auf 0 lassen, außer Sie haben gemessen, dass Sie sich das leisten können", body: "Mit 4096 gewinnen Sie etwa 24 % weniger DDR5-Verkehr pro Token und erzielen 0,0 von 10,0 beim Passkey-Retrieval außerhalb des Fensters — gegenüber 10,0 von 10,0 bei deaktiviertem Fenster. Voller Recall oder schnell; das Projekt ist bei diesem Zielkonflikt eindeutig, und der Standard ist der sichere."},
  {title: "MoE-Top-k-Reduktion als Regler mit Klippe behandeln", body: "Top-6 herunter auf 4 wird als sicher dargestellt und ist für die Schlagzeilenzahl standardmäßig aus. Die eigenen Notizen des Projekts beschreiben ein Top-k von 2 als Ursache für Kollaps des Richtungsunterraums und ausufernde Generierung. Prüfen Sie die Qualität bei jedem Schritt nach unten an Ihrer eigenen Aufgabe, statt der Leiter zu vertrauen."}
]} />

<PromptCard title="Das 284B unter Linux x86-64 mit der vorkompilierten Binärdatei und einem warmen Agenten-Präfix ausführen">
{`# 1. Fetch the quantised model (~56.6 GiB, 3 shards)
hf download Synchopate/DeepSeek-V4-Flash-0731-Fractal-64GB-CPU-GGUF --local-dir ./dsv4

# 2. Serve it. -t/-tb = PHYSICAL cores. Pin threads to cores.
chmod +x ./dsv4/llama-server-modchip-linux-x86_64
OMP_PROC_BIND=close OMP_PLACES=cores \\
LLAMA_ATTN_WINDOW=0 \\
./dsv4/llama-server-modchip-linux-x86_64 \\
  -m ./dsv4/DeepSeek-V4-Flash-0731-Fractal-00001-of-00003.gguf \\
  -c 32768 -t 16 -tb 16 -b 2048 -ub 512 -fa on --jinja \\
  --slot-save-path /dev/shm --port 8080

# 3. After the first call establishes your tool-definition prefix, snapshot it:
curl -X POST "http://localhost:8080/slots/0?action=save" -d '{"filename":"agent-prefix.bin"}'

# 4. On every later cold start, restore instead of re-evaluating the prefix:
curl -X POST "http://localhost:8080/slots/0?action=restore" -d '{"filename":"agent-prefix.bin"}'

# Verify the claim yourself, on YOUR task — not on the bundled quality gate:
#   - a long-context recall probe with LLAMA_ATTN_WINDOW=0 and =4096
#   - your real prompts, compared against the same model via a hosted API`}
</PromptCard>

## 7. Die internen Widersprüche, aufgelistet

Ein Projekt, das so viele Zahlen veröffentlicht, widerspricht sich selbst, und dieses tut es. Nichts davon disqualifiziert; alles davon bedeutet, dass Sie messen statt zitieren sollten.

| Größe | Werte in README / FAQ / Modellkarte / Benchmark-Tabellen |
|---|---|
| Bytes auf der Platte | 60.729.886.080 gegen 60.730.782.208 |
| Residenter Speicher (VmRSS) | 57,61 gegen 58,31 gegen 58,80 gegen 58,9 GiB |
| Plattengröße | 56,56 GiB (v2.4.0) gegen 56,07 GiB (v2.5.0) |
| Fractal-64 SQNR | 17,75 dB / +1,45 dB gegenüber Q3_K — oder 17,78 dB / +1,53 dB |
| KV-Wiederherstellungszeit | 10,4 / 13 / 13,06 / 17,2–39,3 / 18,9 / 32,6 ms |
| **Architektur des Basismodells** | **„61 layers, 256 routed experts, top-8 active“** gegen **„43L MLA + 256+1s MoE … all 6 routed experts + 1 shared (Top-6)“** — beides kann nicht stimmen |

Die letzte Zeile ist die, die zählt, weil die Top-k-Zahl die Bezugsgröße der Pruning-Leiter in §6 ist. Und beachten Sie, dass der Thread **v2.4.0** diskutierte; die README ist inzwischen zu **v2.5.0** weitergezogen, sodass mehrere von Kommentatoren zitierte Zahlen nicht mehr zur aktuellen Dokumentation passen.

<Callout type="note">
Das Verzeichnis `paper/` des Repos enthält ein im Selbstverlag veröffentlichtes PDF. Es ist nicht begutachtet worden, und mindestens ein Kommentator wies es rundheraus zurück. Die Arbeit an Tensortypen und Kerneln lässt sich durch Lesen der Patches prüfen; die Qualitätsbehauptungen lassen sich aus dem Paper nicht prüfen.
</Callout>

## Sollten Sie es ausführen?

Eine direkte Antwort, nach Fall:

- **Um zu lernen, wie moderne CPU-Inferenz tatsächlich funktioniert** — ja, uneingeschränkt. Die Patches sind die lesbarste praktische Demonstration von Block-64-SIMD-Dekodierung, THP/TLB-Effekten und Speculation ohne Draft, die öffentlich existiert. Lesen Sie `patches/` und `ARCHITECTURE.md`.
- **Um das 30B Nemotron lokal auszuführen** — ja. Das ist die Konfiguration, die ~20 unabhängige Personen über eine breite Hardware-Palette gemessen haben, inklusive reinem AVX2 und Graviton. Es ist der gut belegte Fall des Projekts.
- **Um Frontier-Qualität auf einem 64-GB-Laptop zu bekommen** — nein. Eine Quantisierung mit 1,69 bpw ohne veröffentlichten BF16-Vergleich, einem Datenpunkt von Dritten auf anderer Hardware und glaubwürdigen Einwänden von Leuten, die das Basismodell genutzt haben, ist keine Grundlage, einer Ausgabe zu vertrauen, die Sie nicht prüfen werden. Wenn Sie die tatsächliche Qualität des Modells brauchen, rufen Sie es gehostet auf und nutzen Sie dies für das, worin lokale Modelle wirklich besser sind — siehe [Claude plus lokale Modelle](/docs/models/claude-plus-local-models) und [Ein privater lokaler KI-Stack](/docs/models/private-local-ai-stack).
- **Um Agentenkosten zu senken** — messen Sie Prefill, nicht Decode, und schalten Sie den `/dev/shm`-Präfix-Cache ein, bevor Sie entscheiden. Diese eine Einstellung kann mehr zählen als die Modellwahl.

<Flashcards title="CPU-Inferenz-Vokabular aus diesem Projekt" cards={[
  {front: "bpw (Bits pro Gewicht)", back: "Die eigentliche Währung der lokalen Inferenz. Das 284B dieses Projekts liegt im Schnitt bei 1,69 bpw — die Schlagzeile „läuft auf 64 GB“ ist eine Aussage über bpw, nicht über das Modell."},
  {front: "Fractal-64 / GGML_TYPE_Q2_0 = 40", back: "30 Bytes pro 64 Gewichte (3,75 bpw): FP16-Super-Scale, 4-Bit-Sub-Scales, nichtlineare LUT mit 8 Stufen, mit einem einzigen VPSHUFB dekodiert. Standardlaufzeiten kennen es nicht — Ollama und LM Studio scheitern mit „unknown tensor type 40“."},
  {front: "LUT-VQ3-64 / GGML_TYPE_VQ3_0 = 43", back: "24 Bytes pro 64 Gewichte (3,00 bpw): 128 dreidimensionale Lloyd-Max-Zentroide in sechs ZMM-Registern, mit VPERMI2B von AVX-512 VBMI dekodiert."},
  {front: "Warum Block-64 statt Block-256", back: "Der 256-Gewichte-Super-Block von Q3_K teilt Nemotrons Zwischendimension 1856 nicht. Blockgröße gewählt, um zu den Formen des Modells zu passen, nicht zur Konvention."},
  {front: "MADV_HUGEPAGE / dTLB-Druck", back: "2-MB-Transparent-Huge-Pages auf der Gewichtsarena. Soll die dTLB-Load-Misses pro Token von 18,42 Mio. auf 0,31 Mio. senken — Beleg dafür, dass CPU-MoE-Inferenz durch Adressübersetzung begrenzt ist, nicht durch FLOPs."},
  {front: "Speculative Decoding ohne Draft", back: "Kein kleines Draft-Modell (ein 1B-Draft über 5 Schritte = ~3,0 GB DDR5-Lesezugriffe ≈ 40 ms, mehr als der Ziel-Pass mit 25 ms). Ersetzt durch ein in L2/L3 residentes Ensemble mit 1,64 MB plus eine Zobrist-Transpositionstabelle und Principal-Variation-Search aus Schach-Engines."},
  {front: "LLAMA_ATTN_WINDOW", back: "Sliding-Window-Attention. 4096 spart ~24 % DDR5-Verkehr pro Token und erzielt 0,0/10,0 beim Passkey-Retrieval außerhalb des Fensters; 0 (der Standard) erzielt 10,0/10,0. Nie ohne Recall-Test setzen."},
  {front: "--slot-save-path /dev/shm", back: "Snapshot und Wiederherstellung des KV-Caches. Macht aus einer kalten Prompt-Auswertung von 65,8 Sekunden für ein langes Agenten-Präfix eine Wiederherstellung in Dutzenden Millisekunden. Die am besten übertragbare Idee des Projekts."},
  {front: "SwiGLU-H2", back: "Ein kalibrierungsfreier Proxy für die Wichtigkeit von Experten — das Produkt der quadrierten Zeilennormen von W_gate und W_up —, der entscheidet, welche Experten mehr Bits bekommen. Kein Kalibrierdatensatz, also kein Fehlermodus „mit den falschen Daten quantisiert“."},
  {front: "„Verlustfrei“ (wie hier verwendet)", back: "Bedeutet, dass die gepatchte Laufzeit auf derselben bereits 1,7-Bit-Datei mit der UNGEPATCHTEN Laufzeit übereinstimmt. Es bedeutet NICHT verlustfrei gegenüber BF16. Ein BF16-Perplexity-Vergleich für das 284B ist nicht veröffentlicht."}
]} />

<Quiz questions={[
  {
    q: "Wie bringt llama-modchip ein 284B-Modell in 64 GB RAM unter?",
    options: [
      "Indem es inaktive Experten von NVMe streamt, sobald der Router sie aufruft",
      "Indem es die Datei per Memory-Mapping einbindet und das Betriebssystem ein- und auslagern lässt",
      "Indem es sie in eine gemischte Quantisierung mit durchschnittlich 1,69 bpw umpackt, sodass jedes Gewicht im RAM resident bleibt",
      "Indem es jeweils nur die 13,17B aktiven Parameter im Speicher hält"
    ],
    answer: 2,
    explain: "Es ist das Gegenteil von SSD-Streaming — ein viel hochgewähltes Missverständnis im HN-Thread. Der Sinn ist, die Datei unter die RAM-Obergrenze zu bringen (56,56 GiB auf der Platte, ~58 GiB resident, 0 Swap), damit nichts gestreamt wird. Das MoE-Routing kann bei jedem Token jeden Experten aufrufen, daher senkt die Anzahl aktiver Parameter den Speicherbedarf nie."
  },
  {
    q: "Das Repo meldet Logit-Kosinus-Ähnlichkeit und KLD von 1.00000 und nennt das Ergebnis verlustfrei. Verlustfrei relativ zu was?",
    options: [
      "Relativ zu den originalen BF16-Gewichten",
      "Relativ zur ungepatchten llama.cpp-Laufzeit, die dieselbe bereits 1,7-Bit-Datei liest",
      "Relativ zur gehosteten DeepSeek-API",
      "Relativ zu einer Q4_0-Quantisierung desselben Modells"
    ],
    answer: 1,
    explain: "Es zeigt, dass die Patches das Dekodieren nicht beschädigen — eine echte und notwendige Prüfung, aber keine Qualitätsaussage. Es gibt im Projekt nirgends eine Perplexity-gegen-BF16-Tabelle für das 284B. Die einzige veröffentlichte Perplexity-Zahl wurde von der Community beigetragen und betrifft das 30B-Modell Nemotron."
  },
  {
    q: "Das Leaderboard des Repos hat etwa 20 Community-Einträge. Was ist der Haken?",
    options: [
      "Die Einträge sind selbst gemeldet und haben keine Issue-Links",
      "Fast alle benchmarken das 30B-Modell Nemotron, nicht die 284B-Schlagzeilen-Konfiguration",
      "Sie wurden alle vom Autor unter verschiedenen Handles ausgeführt",
      "Sie nutzten alle GPUs"
    ],
    answer: 1,
    explain: "Die 30B-Reproduktionen sind echt und breit — Threadripper, Graviton3, EPYC nur mit AVX2, mehrere Laptops. Aber für das 284B auf 64 GB x86-CPU gibt es genau einen Datenpunkt von Dritten, und der ist ein Apple M5 Max mit Metal. Jede reine CPU-Zahl zum 284B geht auf die eigene Maschine des Autors zurück."
  },
  {
    q: "Sie wollen das hinter einem Coding-Agenten nutzen. Welche Zahl sollte Ihre Entscheidung leiten?",
    options: [
      "Decode-Durchsatz, 9–14 tok/s",
      "Prefill-Durchsatz, ~43 tok/s",
      "Residenter Speicher, ~58 GiB",
      "Effektive Bits pro Gewicht, 1,69"
    ],
    answer: 1,
    explain: "Bei ~43 tok/s Prompt-Auswertung kostet eine Datei mit 2.000 Token etwa 45 Sekunden bis zum ersten Ausgabe-Token. Bei Agentenarbeit dominiert das die Decode-Rate von 9–14 tok/s — weshalb der KV-Snapshot-Trick über /dev/shm, der eine kalte Präfix-Auswertung von 65,8 Sekunden in eine Wiederherstellung in Dutzenden Millisekunden verwandelt, die Einstellung mit dem größten Hebel im Projekt ist."
  },
  {
    q: "Was kostet Sie die Einstellung LLAMA_ATTN_WINDOW=4096?",
    options: [
      "Etwa 24 % mehr Speicherbandbreite pro Token",
      "Nichts Messbares; es ist eine reine Optimierung",
      "Den Recall außerhalb des Fensters: 0,0 von 10,0 beim Passkey-Retrieval, gegenüber 10,0 von 10,0 bei deaktiviertem Fenster",
      "Die Kompatibilität mit den vorkompilierten Binärdateien"
    ],
    answer: 2,
    explain: "Es spart etwa 24 % DDR5-Verkehr pro Token und zerstört den exakten Recall jenseits des Fensters — der projekteigene Nadeltest bewertet es mit 0,0/10,0 gegenüber perfekten 10,0/10,0 bei Fenster 0. Der Standard ist die sichere Einstellung; die schnelle ist nur sicher, wenn Ihre Aufgabe nie etwas aus früherem Kontext abrufen muss."
  }
]} />

<Callout type="takeaways" items={[
  "Beginnen Sie mit bpw, nicht mit der Parameterzahl: 284B mit 1,69 Bit pro Gewicht, wobei der Großteil der Experten bei 1,5–2 Bit liegt. „Läuft auf 64 GB“ ist eine Behauptung über Quantisierung.",
  "Es ist kein SSD-Offload — es ist das Gegenteil. Das Designziel ist, unter die RAM-Obergrenze zu passen, damit nichts gestreamt wird. Die am stärksten hochgewählte Verteidigung des Threads hat das falsch herum verstanden.",
  "Die Technik ist wirklich gut: Block-64-Tensortypen, mit einer SIMD-Instruktion dekodiert, PVS und Zobrist-Tabelle einer Schach-Engine als Speculator ohne Draft und Huge Pages, die dTLB-Misses pro Token um das 59-Fache senken. Das lässt sich in den Patches lesen und ist Ihre Zeit wert.",
  "„Verlustfrei“ bedeutet hier gegenüber der ungepatchten Laufzeit auf derselben 1,7-Bit-Datei, nicht gegenüber BF16. Es gibt keinen BF16-Perplexity-Vergleich für das 284B. Messen Sie an Ihrer eigenen Aufgabe, bevor Sie Ausgaben vertrauen.",
  "Das Leaderboard mit 20 Einträgen validiert das 30B Nemotron, nicht das 284B. Es gibt einen Datenpunkt von Dritten zum 284B, und er nutzte Metal auf einem M5 Max. Prüfen Sie, dass eine Reproduktion zur Schlagzeilen-Konfiguration passt, nicht zum leichten Fall.",
  "LLAMA_ATTN_WINDOW=4096 bringt das Passkey-Retrieval außerhalb des Fensters von 10,0/10,0 auf 0,0/10,0 für ~24 % weniger Bandbreite. Lassen Sie es auf 0, außer Sie haben gemessen, dass Ihre Aufgabe nie Long-Range-Recall braucht.",
  "Der modellunabhängig übertragbare Gewinn: --slot-save-path /dev/shm plus eine Slot-Wiederherstellung macht aus einer kalten Agenten-Präfix-Auswertung von 65,8 Sekunden Dutzende Millisekunden. Bei Agenten-Workloads ist Prefill die Beschränkung, und das ist die Lösung."
]} />

<VerifyNote lastVerified="2026-11-11" source="https://github.com/synchopate/llama-modchip">
Sternezahl (926), Fork-Zahl (71), Erstellungsdatum (29. Oktober 2026) und Lizenz (Apache-2.0) stammen am 11. November 2026 aus der GitHub-API — dieses Projekt bewegt sich schnell, und die README ist seit dem Hacker-News-Thread bereits von v2.4.0 auf v2.5.0 weitergegangen, sodass mehrere in diesem Thread zitierte Zahlen nicht mehr zur aktuellen Dokumentation passen. Tensortyp-Definitionen, bpw-Zahlen, Benchmark-Tabellen, die dTLB- und Nadeltest-Zahlen und alle Tuning-Flags sind die eigenen Angaben des Autors aus der README, `FAQ.md` und `ARCHITECTURE.md`; nichts davon ist unabhängig verifiziert. Das Repo des quantisierten Modells ist MIT-getaggt, das Code-Repo steht unter Apache-2.0. Die in §7 aufgelisteten Selbstwidersprüche bestanden zum Zeitpunkt des Schreibens und können später bereinigt werden.
</VerifyNote>

## Quellen & weiterführende Literatur

- [synchopate/llama-modchip](https://github.com/synchopate/llama-modchip) — das Projekt. Apache-2.0, 926 Sterne, angelegt am 29. Oktober 2026, README bei v2.5.0. Quelle für die Tensortyp-Definitionen, die Benchmark-Tabellen, die Spezifikation der Referenzmaschine, die Tuning-Umgebungsvariablen und das Community-Leaderboard
- [patches/](https://github.com/synchopate/llama-modchip/tree/main/patches) — die eigentlichen Diffs gegen llama.cpp, inklusive der Varianten für Apple Silicon und Zen 5. Der ehrliche Weg, die technischen Behauptungen zu bewerten: diese lesen statt der README
- [Synchopate/DeepSeek-V4-Flash-0731-Fractal-64GB-CPU-GGUF](https://huggingface.co/Synchopate/DeepSeek-V4-Flash-0731-Fractal-64GB-CPU-GGUF) — das lauffähige 284B-Artefakt: 3 Shards, MIT-getaggt, 284,33B insgesamt / 13,17B aktiv, mit vorkompilierten Linux-x86-64-Binärdateien. Quelle für die Quantisierungsmischung und die Zahlen zum residenten Speicher
- [Synchopate/NVIDIA-Nemotron-3.5-30B-A3B-Fractal-64-CPU-GGUF](https://huggingface.co/Synchopate/NVIDIA-Nemotron-3.5-30B-A3B-Fractal-64-CPU-GGUF) — das 30B-Modell, das das Community-Leaderboard tatsächlich misst, und der gut belegte Fall des Projekts
- [Issue-Tracker](https://github.com/synchopate/llama-modchip/issues) — 18 von 20 offenen Issues sind `[Benchmark]`-Einreichungen, jede der Beleg für eine Leaderboard-Zeile. Es lohnt sich, sie zu überfliegen, um zu sehen, um welches Modell es in jeder Zeile wirklich geht
- [Hacker News: „Llama-modchip: 284B DeepSeek on 64GB RAM, no GPU“](https://news.ycombinator.com/item?id=50411961) — 483 Punkte, 208 Kommentare, 8. November 2026. Quelle für die Qualitätseinwände, die Rechnung zur GGUF-Größe, das Gegenargument, dass eine 2-Bit-Quantisierung eines nativen 4-Bit-Modells näher an 4-Bit liegt, als es klingt, die Meldungen zu illegalen Instruktionen und das Missverständnis zum SSD-Streaming. Beachten Sie, dass der Einreicher nicht der Autor ist und der Autor nicht kommentierte
- [deepseek-ai/DeepSeek-V4-Flash-0731](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-0731) — das quantisierte Basismodell
- Verwandt auf AILmanac: [Modelle lokal mit Ollama ausführen](/docs/models/run-models-locally-ollama) · [Colibrì: ein 744B-MoE von Ihrer SSD ausführen](/docs/models/colibri-stream-frontier-moe-from-ssd) — die echte Architektur mit Expert-Streaming, die diese hier bewusst vermeidet · [Ternäre Quantisierung in der Praxis: Bonsai 2 27B in 5,95 GB](/docs/models/ternary-quantization-bonsai-2-27b) — dieselbe Frage „wie niedrig können Bits gehen“ mit einer anderen Antwort · [Strata: ein 125B-MoE mit 94 tok/s auf einer 12-GB-Karte](/docs/models/strata-qwen-flash-next-gaming-gpu) · [Warum ein 35-KB-System-Prompt bei einem lokalen Modell bricht](/docs/models/large-system-prompts-on-local-models) · [Wie man einen KI-Benchmark liest, ohne sich täuschen zu lassen](/docs/models/reading-ai-benchmarks)

## Weiter

- [Colibrì: ein 744B-MoE von Ihrer SSD ausführen](/docs/models/colibri-stream-frontier-moe-from-ssd) — die Architektur, deren Gegenteil dieses Projekt ist: was es tatsächlich an tok/s kostet, wenn man Experten von der Platte streamt
- [Ternäre Quantisierung in der Praxis: Bonsai 2 27B in 5,95 GB](/docs/models/ternary-quantization-bonsai-2-27b) — das andere Ende der Low-Bit-Frage, inklusive der Frage, warum Standard-llama.cpp es lädt und stillschweigend Unsinn ausgibt
- [Claude plus lokale Modelle](/docs/models/claude-plus-local-models) — die realistische Schlussfolgerung dieser Seite: welche Aufgaben man dem lokalen 1,69-Bit-Modell gibt und welche an ein gehostetes

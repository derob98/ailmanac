# Qwen4-35B-A3B: il modello \"35B\" che si scarica come 57B, e come farlo girare bene

> Source: https://derob98.github.io/ailmanac/it/docs/models/qwen4-35b-a3b-open-weight-local · AILmanac (CC BY 4.0) · last verified 2026-12-07

Il primo Qwen4 a pesi aperti di Alibaba (4 dicembre 2026, Apache 2.0) è un MoE multimodale con 1M di contesto. Il nome dice 35B; i safetensors contengono 56,8B parametri, quindi un GGUF a 4 bit pesa circa 33 GB, non 20. Questa pagina spiega l'architettura ibrida che tiene la KV cache da 1M token vicino ai 21 GB, la tabella n-gram da 20,5B che puoi spostare su SSD, la divisione del tokenizer che cambia gli ID dei token, il protocollo del thinking preservato e le impostazioni che contano davvero.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={["Dimensionare correttamente l'hardware: perché un modello chiamato 35B-A3B è un download BF16 da 114 GB e un GGUF a 4 bit da ~33 GB","Capire le tre scelte di architettura che rendono sostenibile 1M di token di contesto su una sola macchina, e stimare la KV cache da config.json","Sapere quale parte del modello può stare su SSD con poco costo in velocità, e perché","Evitare le trappole di protocollo: thinking preservato, il tokenizer compatibile Jinja che produce ID diversi e gli argomenti degli strumenti che tornano come stringhe","Scegliere sforzo di ragionamento, campionamento e speculative decoding partendo dalla fonte, non dall'abitudine"]} />

Il 4 dicembre 2026 il team Qwen ha pubblicato su Hugging Face il primo
modello a pesi aperti della serie Qwen4: **Qwen4-35B-A3B**, Apache 2.0, con
input testo, immagine e video e una finestra di contesto nativa di 1.048.576
token. Tre giorni dopo il repository ha superato i 6.000 like e i 100.000
download, con supporto dal primo giorno in transformers, llama.cpp, Ollama,
MLX, vLLM e SGLang.

Gran parte della stampa ripete il nome e il grafico dei benchmark. I fatti
più utili stanno più in basso nella model card e nel post di lancio di
Hugging Face. Comincia da quello che decide se il modello gira sulla tua
macchina.

<VerifyNote lastVerified="2026-12-07" source="https://huggingface.co/Qwen/Qwen4-35B-A3B">
Conteggi dei parametri, disposizione dei layer, valori di campionamento predefiniti e livelli di sforzo vengono dalla model card ufficiale e da `config.json`. Le dimensioni dei file vengono dall'API di Hugging Face per `Qwen/Qwen4-35B-A3B` e `ggml-org/Qwen4-35B-A3B-GGUF` e dall'elenco dei tag `qwen4` di Ollama, tutti letti il 7 dicembre 2026. I numeri di throughput sono benchmark del post di lancio di Hugging Face, non misure indipendenti. I flag dei motori cambiano in fretta: controlla le ricette linkate prima di copiarne una.
</VerifyNote>

## La versione in una frase

Qwen4-35B-A3B è un MoE a 256 esperti che fa poco calcolo per token (la model
card dice 3B attivi, il post di Hugging Face circa 3,8B), ma si porta dietro
una tabella di lookup n-gram da 20,5B parametri e una testa di predizione
multi-token da 2B sopra i suoi 35B di pesi "principali". Scarichi e
memorizzi circa 57B parametri, mentre il lavoro per token e la KV cache
restano piccoli, perché solo un layer su quattro ne tiene una.

## Trappola 1: "35B" non è ciò che scarichi

La model card elenca i parametri come *"35B with 3B activated, plus 20B
n-gram embedding and 2B MTP"*. Il nome conta solo il primo numero. I
metadati safetensors sull'Hub sommano a **56.823.261.808 parametri BF16**,
cioè **113,6 GB** su disco. Le versioni quantizzate si ridimensionano a
partire da quel totale, non da 35B:

| Versione | Dimensione (letta il 2026-12-07) | Fonte |
|---|---|---|
| Safetensors BF16 | 113,6 GB | `Qwen/Qwen4-35B-A3B` |
| GGUF Q8_0 | ~49,0 GB, più 0,6 GB di proiettore visivo | `ggml-org/Qwen4-35B-A3B-GGUF` |
| GGUF Q4_K_M | ~32,9 GB, più 0,6 GB di proiettore visivo | `ggml-org/Qwen4-35B-A3B-GGUF` |
| GGUF Q2_K | ~27,9 GB | `ggml-org/Qwen4-35B-A3B-GGUF` |
| Ollama `qwen4:latest` / `35b-a3b` | 36–37 GB | ollama.com/library/qwen4 |
| Drafter MTP (opzionale) | da 1,1 GB (Q4_0) a 3,8 GB (BF16) | `ggml-org/Qwen4-35B-A3B-GGUF` |

La conseguenza pratica: un modello denso da 35B a 4 bit di solito è un file
da 20 GB che sta in una GPU da 24 GB. Questo no. Se hai dimensionato la
macchina dal nome, una scheda da 24 GB o un Mac da 32 GB non terranno il tag
predefinito di Ollama insieme a un contesto utile. Prevedi 48 GB di memoria
unificata o più, oppure l'offload (vedi Trappola 2).

Nota anche che Q2_K risparmia solo circa 5 GB rispetto a Q4_K_M. È la nostra
lettura dell'elenco dei file, e suggerisce che buona parte del file non si
riduce molto a larghezze di bit inferiori. Scendere a 2 bit libera poco
spazio e costa qualità.

## Come fa a stare 1M di token di contesto su una sola macchina

Il decoder è composto da dieci ripetizioni di un blocco di quattro layer:
tre layer **Gated DeltaNet**, poi uno di **Qwen Sparse Attention (QSA)**,
ciascuno seguito da un blocco MoE. I due tipi di layer gestiscono la memoria
in modi diversi:

- **Gated DeltaNet** è un layer di attenzione lineare. Tiene una memoria di
  dimensione fissa e la aggiorna a ogni token, quindi non fa crescere una KV
  cache per quanto lungo diventi il contesto.
- I layer **QSA** possono guardare indietro a qualsiasi token precedente. Un
  piccolo indexer fa la media delle chiavi su gruppi di quattro token e
  sceglie fino a 512 gruppi per query, così ogni passo di attenzione legge al
  massimo circa 2.048 token veri invece di tutti.

Puoi stimare tu la KV cache da `config.json`. Solo i 10 layer QSA conservano
chiavi e valori: 2 teste KV × 256 dimensioni × 2 (K e V) × 2 byte =
**20.480 byte per token**. A 1.048.576 token fa circa **21 GB in BF16**. Se
tutti i 40 layer tenessero una cache della stessa forma, sarebbero circa
86 GB. È un nostro calcolo sul config pubblicato, ed esclude la piccola
cache dell'indexer e lo stato fisso di DeltaNet. I motori possono ridurla
ancora: la ricetta vLLM nel post di lancio memorizza la KV cache in
`nvfp4` e le chiavi dell'indexer in `fp8`.

Il compromesso è che l'attenzione sparsa legge solo i token scelti
dall'indexer. Se sia abbastanza per il *tuo* task su documenti lunghi è da
verificare, non da presumere. La pagina su
[Strata e Qwen3.8-Flash-Next](/docs/models/strata-qwen-flash-next-gaming-gpu)
mostra come un'impostazione KV possa superare i test "needle" perdendo però
accuratezza su documenti veri. Qui vale la stessa cautela.

## Trappola 2: più di un terzo del modello è una tabella di lookup

Il layer 2 contiene il **per-layer n-gram embedding (PLE)**, una tabella da
20,5B parametri indicizzata dagli ultimi due e tre token. Secondo il post di
Hugging Face, ogni token ne legge solo **16 righe** (otto per il bigramma,
otto per il trigramma), le filtra con un gate e le somma ai flussi residui.

Questo schema di accesso è il motivo per cui la tabella è la candidata
naturale da spostare fuori dalla GPU. Conta per oltre un terzo dei parametri
che memorizzi ma quasi nulla del calcolo per token, e ogni passo ne tocca
pochi kilobyte. Il runtime oMLX per Apple Silicon supporta già l'**offload
del PLE su SSD**, secondo lo stesso post. Per gli altri motori, controlla le
loro note su Qwen4 prima di presumere che l'opzione esista. Non abbiamo
confermato un equivalente in llama.cpp.

## Trappola 3: il tokenizer ha due percorsi, e non concordano sugli ID

Qwen distribuisce un **tokenizer di riferimento** (`encoding_qwen4.py`,
richiede `tiktoken` e `trust_remote_code=True`) e lo consiglia. Un template
di chat Jinja è incluso in `tokenizer-compat/` *solo per compatibilità
all'indietro*.

La differenza sta nel modo in cui si riconoscono i token di controllo.
L'implementazione di riferimento distingue i veri token di controllo dagli
stessi caratteri digitati nel contenuto. Il suo esempio mostra `<think>`
dentro un messaggio utente tokenizzato come testo normale, non come
delimitatore del ragionamento. Il percorso compatibile produce la stessa
*stringa*, ma il README del tokenizer avverte che gli **ID dei token
risultanti possono differire**.

Ne seguono due conseguenze, la seconda è una nostra deduzione:

1. Se confronti output o log-prob tra motori (per esempio transformers contro
   una build GGUF che usa il template Jinja), le piccole differenze possono
   venire dal percorso di tokenizzazione, non dai pesi.
2. Un testo che *sembra* un token di controllo, proveniente da un utente, una
   pagina web o il risultato di uno strumento, è gestito in sicurezza solo dal
   percorso che distingue i due casi. Se passi contenuti non fidati a un
   agente locale, preferisci motori e modalità che usano la codifica di
   riferimento, e leggi
   [Malware GGUF: il template di chat è un programma](/docs/security/gguf-chat-template-malware)
   per i rischi lato template.

Un secondo problema di compatibilità, più silenzioso, riguarda gli
**argomenti degli strumenti**. Il parser compatibile delle risposte lascia il
testo dei parametri com'è scritto. Un valore come `75001` resta una stringa,
a meno che tu non passi gli stessi schemi `tools=` a un parser transformers
che li supporta (il README dice che è stato testato con la 5.24.0). I parser
più vecchi, 5.13.0 inclusa, restituiscono stringhe. Valida i tipi nel
gestore dello strumento invece di fidarti del parsing.

## Trappola 4: il thinking è preservato per default, e il client deve collaborare

Qwen4 ragiona per impostazione predefinita con `reasoning_effort="high"` e
`preserve_thinking` **attivo**. L'esempio ufficiale riaggiunge il
`reasoning_content` dell'assistente alla cronologia dei messaggi insieme al
`content`. Molti client di chat compatibili con OpenAI scartano i campi di
ragionamento quando ricostruiscono la cronologia. Con un client così il
modello non vede mai il suo ragionamento precedente, anche se l'impostazione
dice che è preservato. È una nostra deduzione dal protocollo, quindi
controlla cosa invia davvero il tuo client.

I livelli di sforzo sono `xhigh`, `high` (predefinito), `low` e `off`.
`enable_thinking=False` funziona ancora ed equivale a `off`. Il modello può
anche rispondere direttamente senza ragionare quando giudica semplice un
task, anche sopra `off`. La model card avverte che **uno sforzo più basso non
è automaticamente più veloce nei cicli agente**. Un'analisi più superficiale
può causare più errori e tentativi, facendo salire tempo e token totali.
Misura il tempo per finire l'intero task, non il tempo per turno.

## Le impostazioni che contano

<Steps items={[{title: "Scegli il campionamento per modalità, non per abitudine", body: "Thinking: temperature 1.0, top_p 0.95, top_k 20, presence_penalty 0. Senza thinking: temperature 0.7, top_p 0.80, top_k 20, presence_penalty 1.5. La card ammette presence_penalty da 0 a 2 contro le ripetizioni infinite, ma avverte che valori alti possono mescolare le lingue."}, {title: "Dagli spazio per finire", body: "Per il lavoro agentico dentro la finestra da 1M, la card suggerisce fino a 262.144 token di ragionamento e 131.072 di risposta finale se il tuo framework permette di limitarli separatamente. Un max_tokens basso tronca il ragionamento."}, {title: "Attiva il drafter MTP", body: "Il modello include la propria testa di predizione multi-token. In llama.cpp: --spec-type draft-mtp --spec-draft-n-max 3. Il post di lancio ha misurato +22% di velocità di generazione con Q4 su un Apple M5. Le ricette vLLM e SGLang usano 2 token di draft."}, {title: "Alza il budget video solo quando serve", body: "Il preprocessore video fornito è volutamente prudente. Per video di un'ora la card consiglia longest_edge 469762048 (circa 224k token video) in video_preprocessor_config.json, o l'override equivalente del motore."}, {title: "Usa i parser dedicati", body: "In vLLM e SGLang, servi con --tool-call-parser qwen4 e --reasoning-parser qwen4. Un parser generico può separare male ragionamento e chiamate agli strumenti."}]} />

<PromptCard title="Avvio rapido in locale (llama.cpp, Q4 con drafter MTP)">{`llama serve -hf ggml-org/Qwen4-35B-A3B-GGUF:Q4_K_M \\
  --spec-type draft-mtp --spec-draft-n-max 3

# then, from any OpenAI-compatible client:
curl http://localhost:8080/v1/chat/completions -H "Content-Type: application/json" -d '{
  "model": "qwen4",
  "messages": [{"role": "user", "content": "Summarise this repo layout"}],
  "chat_template_kwargs": {"reasoning_effort": "low"}
}'`}</PromptCard>

L'equivalente con Ollama è `ollama run qwen4`. Scarica il tag predefinito da
36–37 GB, quindi controlla prima la memoria libera.

## Quanto è veloce, e su cosa

Il post di lancio di Hugging Face riporta, per BF16 su un **singolo H200
(141 GB)** con speculative decoding MTP:

| Motore | Una richiesta | 64 richieste concorrenti |
|---|---|---|
| vLLM | ~330 tok/s, ~90 ms al primo token | ~2.660 token di output/s |
| SGLang | ~260 tok/s, ~80 ms al primo token | ~2.180 token di output/s |

Sono numeri dei fornitori su hardware da datacenter. Su un Mac o una GPU
consumer aspettati una frazione. Il +22% da MTP su un M5 è l'unico dato su
Apple Silicon pubblicato finora.

## Una lezione di addestramento nel post di lancio

Il post di Hugging Face include una piccola ricetta di fine-tuning RL (GRPO
asincrono di TRL, LoRA) che insegna al modello a fare il triage degli avvisi
di sicurezza. Il suo stesso risultato è un avvertimento utile. Su 12 task
tenuti da parte, il modello base ne ha superati **4**, l'adapter dopo 50
aggiornamenti **6** e l'adapter dopo 100 aggiornamenti **3**, meno del
modello base, *mentre la reward di addestramento continuava a salire*. Tieni
una valutazione separata e scegli i checkpoint con quella, non con la curva
della reward.

## Quando sceglierlo

- **Buona scelta:** un modello locale privato con licenza Apache per
  documenti lunghi, screenshot o video, su un Mac da 48 GB o più o su una
  sola GPU grande, e il serving in proprio dove il poco calcolo per token
  rende economica l'alta concorrenza.
- **Pensaci due volte:** schede da 24 GB senza offload; carichi in cui ogni
  token di un contesto lungo va letto esattamente; task in cui la qualità di
  frontiera conta più di privacy o costo. Per quelli, vedi
  [Locale o Claude per il lavoro agentico](/docs/models/local-or-claude-agent).
- **Confronta prima:** il più grande Qwen3.8-Flash-Next usa la stessa
  famiglia di architettura. Il post di Hugging Face definisce il nuovo
  modello *comparabile o migliore in alcuni task*, il che significa che non
  vince sempre.

<Flashcards title="Vocabolario di Qwen4" cards={[{front: "A3B", back: "Circa 3B parametri attivi per token (il post HF dice ~3,8B). Descrive il calcolo per token, non la dimensione del file."}, {front: "PLE (per-layer n-gram embedding)", back: "Una tabella di lookup da 20,5B parametri nel layer 2, indicizzata da bigrammi e trigrammi recenti. Ogni token legge 16 righe, quindi l'offload costa poco."}, {front: "Gated DeltaNet", back: "Layer di attenzione lineare con memoria di dimensione fissa. Tre layer Qwen4 su quattro, e non fa crescere nessuna KV cache."}, {front: "QSA (Qwen Sparse Attention)", back: "Un layer su quattro. Un indexer sceglie fino a 512 gruppi di quattro token, così ogni passo guarda al massimo circa 2.048 token ovunque nel contesto."}, {front: "MTP", back: "Testa di predizione multi-token (circa 2B parametri) che abbozza token per lo speculative decoding."}, {front: "preserve_thinking", back: "Attivo per default. Il reasoning_content precedente resta nella cronologia, ma solo se il client lo rimanda."}]} />

## Quiz

<Quiz questions={[{q: "Perché la versione predefinita a 4 bit di Qwen4-35B-A3B richiede circa 33–37 GB invece di ~20 GB?", options: ["Ollama la memorizza in BF16", "Il modello memorizza ~56,8B parametri: 35B di pesi principali più una tabella n-gram da 20,5B e una testa MTP da 2B", "Il contesto da 1M è preallocato nel file", "L'encoder visivo pesa 15 GB"], answer: 1, explain: "Il nome conta solo i pesi principali. I safetensors contengono 56,8B parametri, e i file quantizzati si ridimensionano da quel totale."}, {q: "Quanto è grande circa la KV cache BF16 al contesto pieno di 1M token, secondo il calcolo sul config?", options: ["Circa 2 GB", "Circa 21 GB", "Circa 86 GB", "Circa 340 GB"], answer: 1, explain: "Solo i 10 layer QSA tengono KV: 2 teste × 256 dim × 2 × 2 byte = 20.480 byte per token, circa 21 GB a 1M token. Con tutti i 40 layer sarebbero circa 86 GB."}, {q: "Quale parte del modello è la migliore candidata all'offload su SSD, e perché?", options: ["Gli esperti MoE, perché sono sparsi", "I layer QSA, perché sono pochi", "La tabella PLE, perché ogni token ne legge solo 16 righe", "L'encoder visivo, perché è opzionale"], answer: 2, explain: "La tabella n-gram è oltre un terzo dei parametri memorizzati, ma ogni passo ne legge pochi kilobyte. oMLX supporta già l'offload su SSD."}, {q: "Imposti reasoning_effort a low in un agente multi-step per risparmiare tempo, e il tempo totale aumenta. Cosa dice la model card?", options: ["È un bug", "Uno sforzo più basso può significare più errori e tentativi, quindi l'intero task può richiedere più tempo", "Low disattiva gli strumenti", "Low è supportato solo in SGLang"], answer: 1, explain: "La latenza per turno scende, ma un'analisi più superficiale può aggiungere tentativi. Misura il tempo per finire l'intero task."}, {q: "Una chiamata a uno strumento restituisce il CAP 75001 come stringa '75001' quando il tuo schema dice integer. Causa più probabile?", options: ["Il modello ignora gli schemi", "Hai usato il parser compatibile Jinja senza passare tools= a un parser che supporta gli argomenti tipizzati", "Il decoding MTP corrompe i numeri", "Gli interi non sono supportati in Qwen4"], answer: 1, explain: "Il parser compatibile lascia il testo dei parametri com'è scritto. Passa gli stessi schemi a un parser che li supporta, o converti i tipi nel gestore."}]} />

## Fonti e approfondimenti

- [Model card di Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B): ripartizione dei parametri, disposizione dei layer, campionamento, sforzo di ragionamento, consigli su lunghezza dell'output e video
- [README del tokenizer Qwen4](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/README-tokenizer.md): codifica di riferimento contro compatibilità Jinja, differenze negli ID, parsing tipizzato degli argomenti
- [`config.json`](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/config.json): tipi di layer e dimensioni delle teste dietro la stima della KV cache
- [Post di lancio di Hugging Face: Qwen4](https://huggingface.co/blog/qwen4): indexer QSA, lookup PLE, ricette dei motori, accelerazione MTP, throughput su H200, esempio TRL GRPO
- [ggml-org/Qwen4-35B-A3B-GGUF](https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF): quantizzazioni GGUF ufficiali, proiettore visivo, file del drafter MTP
- [Libreria Ollama: qwen4](https://ollama.com/library/qwen4/tags): dimensioni dei tag
- [Ricetta vLLM](https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B) e [cookbook SGLang](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B)
- [heise: Qwen4 si apre](https://www.heise.de/en/news/Qwen4-opens-up-Alibaba-releases-model-with-open-weights-11549776.html): notizia del lancio

## Prossimo

- [Eseguire modelli in locale con Ollama](/docs/models/run-models-locally-ollama): il punto di partenza pratico se non hai mai servito un modello locale
- [Strata: un MoE da 125B a 94 tok/s su una scheda da 12 GB](/docs/models/strata-qwen-flash-next-gaming-gpu): l'architettura sorella maggiore, e il conto in qualità dei trucchi locali aggressivi
- [DeepSeek, Qwen e i modelli aperti](/docs/models/deepseek-qwen-open-models): dove si colloca Qwen nel panorama dei pesi aperti

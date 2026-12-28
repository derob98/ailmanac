# Mistral 5 Nano e Flash: pesi aperti con una licenza da leggere (dic 2026)

> Source: https://derob98.github.io/ailmanac/it/docs/models/mistral-5-nano-flash-open-weight · AILmanac (CC BY 4.0) · last verified 2026-12-22

Il 17 dicembre 2026 Mistral ha messo in public preview Mistral 5 Nano (95B totali, 6,7B attivi) e Mistral 5 Flash (422B totali, 24B attivi): pesi aperti, contesto da 1M, output da 256K, testo e immagini in ingresso, a $0,105 / $0,30 e $0,21 / $0,60 per 1M di token. Cosa conta prima di costruirci sopra: la licenza «MIT modificata» richiede un accordo commerciale separato, per qualsiasi uso, se servi il modello ad altri o se la tua azienda fattura oltre $1 miliardo l'anno; Flash pareggia DeepSeek V4.1 Flash sull'indice ma costa la metà per token di output; e «preview» significa che il red teaming è ancora in corso.

<LevelBadge level="intermediate" />

Mistral ha aperto la generazione **Mistral 5** il **17 dicembre 2026** con due modelli in **public preview**: **Mistral 5 Nano** e **Mistral 5 Flash**. Sono entrambi modelli mixture-of-experts costruiti con NVIDIA tramite la Nemotron Coalition. Entrambi hanno pesi scaricabili su Hugging Face, una **finestra di contesto da 1M di token**, **256K di output massimo** e input di testo e immagini. Entrambi sono sull'API di Mistral, con prezzi ben al di sotto delle attuali fasce «cavallo di battaglia» di Claude, GPT e Gemini.

Arrivano anche con una licenza facile da fraintendere. I pesi sono sotto una licenza «MIT modificata», e la modifica pesa parecchio. Questa lezione spiega cosa sono i due modelli, quanto costano in hosting e in self-hosting, il test di licenza da fare prima di scrivere codice e dove si collocano rispetto a Claude.

<Callout type="objectives" items={[
  "Distinguere i due modelli: Nano (95B totali, 6,7B attivi, una GPU) contro Flash (422B totali, 24B attivi, un nodo multi-GPU)",
  "Applicare il test di licenza: la clausola Model-as-a-Service o quella dei $1 miliardo di fatturato ti mettono fuori da «aperto»?",
  "Confrontare onestamente i prezzi con Claude Haiku 5.5 e DeepSeek V4.1 Flash, incluso il punto dei 100K token in cui il confronto con Haiku si ribalta",
  "Servire i pesi con le impostazioni pubblicate da Mistral: il suo fork di vLLM, i parser di reasoning e tool call, reasoning_effort e il campionamento consigliato",
  "Leggere correttamente «public preview»: cosa manca ancora e quali avvertenze di Mistral stessa prendere sul serio"
]} />

<VerifyNote lastVerified="2026-12-22" source="https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview">
La data di rilascio, lo stato di preview e i limiti di contesto e output provengono dalla nota di rilascio di Mistral. ID dei modelli, alias e funzioni provengono dalle pagine dei modelli [Mistral 5 Nano](https://docs.mistral.ai/models/mistral-5-nano) e [Mistral 5 Flash](https://docs.mistral.ai/models/mistral-5-flash). I prezzi provengono dalla [pagina dei prezzi di Mistral](https://docs.mistral.ai/inference/pricing). Conteggi esatti dei parametri, precisione, hardware richiesto, livelli di reasoning, campionamento consigliato, flag di serving, limitazioni note e tabelle dei benchmark provengono dalle model card su Hugging Face per [Nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) e [Flash](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview). I termini di licenza provengono dal [LICENSE.md di Nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md). La model card di Flash riporta lo stesso nome e gli stessi termini di licenza, ma non abbiamo letto il file di licenza di Flash. **Non risolto:** le pagine dei modelli nella documentazione mostrano diverse icone di modalità di output, mentre le card su Hugging Face dicono «text out». Trattiamo l'output come solo testo. I prezzi Batch non comparivano sulla pagina dei prezzi quando l'abbiamo controllata. I benchmark sono le tabelle di Mistral stessa, che citano indici di Artificial Analysis; al momento di questa verifica non era stata pubblicata alcuna esecuzione indipendente.
</VerifyNote>

## La versione in una frase

Nano è un modello economico a contesto lungo che gira su una sola GPU da data center, e Flash è un modello aperto di classe DeepSeek a metà del prezzo di picco di DeepSeek per l'output. Nessuno dei due è «aperto» nel senso MIT se vendi inferenza o lavori in una grande azienda, quindi leggi prima la licenza.

## I due modelli in breve

| | Mistral 5 Nano | Mistral 5 Flash |
|---|---|---|
| ID API (alias) | `mistral-5-nano` (`mistral-5-0-nano`) | `mistral-5-flash` (`mistral-5-0-flash`) |
| Repo Hugging Face | `mistralai/NemoChonk-Nano-95B-A7B-Preview` | `mistralai/NemoChonk-Flash-422B-A24B-Preview` |
| Parametri, totali / attivi | 95,2B / 6,7B | 422,1B / 24,1B |
| Contesto / output massimo | 1M / 256K | 1M / 256K |
| Input / output | Testo + immagini / testo | Testo + immagini / testo |
| Obiettivo di Mistral | Lavoro ad alto volume, sensibile a latenza e costi | Lavoro agentico e di coding |
| Prezzo API per 1M di token (input / in cache / output) | $0,105 / $0,0125 / $0,30 | $0,21 / $0,025 / $0,60 |
| Hardware richiesto (model card) | 1× H100 o 1× H200 | 8× H100, 4× H200, 2× B200 o 2× B300 |
| Reasoning effort | `low`, `high` (default), `max` | `low`, `high` (default), `max` |
| Stato | Public preview | Public preview |

Mistral indica sulla pagina dei prezzi anche l'**inferenza regionale a +10%**. Se ti serve che i dati restino in una regione, usa quella colonna nella tua stima, non quella di copertina.

Una nota sui nomi che fa inciampare: il repo su Hugging Face chiama Nano «A7B», ma la model card riporta **6,7B** parametri attivi. Il nome del repo è arrotondato; la model card ha la cifra esatta.

## Il test di licenza: fallo prima di tutto

I pesi escono sotto la **Mistral 5 Ecosystem Open-Weight License**. Il file di licenza si descrive come «una versione modificata della licenza MIT», e la modifica è un cancello davanti a tutto il resto. In parole semplici (è la nostra lettura, non una consulenza legale):

- Se gestisci un'attività **Model-as-a-Service**, cioè dai a una terza parte accesso al modello o a un derivato per inferenza o post-training, via API, endpoint ospitato o qualsiasi altra via, **oppure**
- il fatturato della tua organizzazione è **superiore a $1 miliardo di dollari in qualsiasi periodo di 12 mesi consecutivi**,

allora ti serve una **licenza commerciale separata da Mistral prima di usare il modello o i suoi derivati per qualsiasi scopo**.

La licenza prevede anche delle eccezioni. Integrare il modello in un prodotto per l'utente finale, o limitarsi a inoltrare le richieste, non conta come Model-as-a-Service. I test e i benchmark interni e temporanei sono esenti, così come qualsiasi uso tramite i prodotti di Mistral.

<Steps items={[
  {title: "Controlla prima il fatturato", body: "Se la tua azienda supera $1 miliardo di fatturato in una qualsiasi finestra di 12 mesi, fermati: ti serve un accordo commerciale prima di qualsiasi uso, compreso l'uso interno in produzione. L'esenzione per i test interni copre la valutazione temporanea, non il deployment."},
  {title: "Poi controlla cosa stai distribuendo", body: "Stai esponendo il modello, o un suo fine-tune, in modo che qualcuno fuori dalla tua organizzazione possa mandargli prompt e ricevere completamenti? È il caso Model-as-a-Service, e richiede anch'esso la licenza separata."},
  {title: "Poi controlla l'eccezione", body: "Un prodotto in cui il modello è un componente incorporato, come una funzione dentro la tua app in cui gli utenti non si rivolgono mai direttamente al modello, è escluso dalla definizione di Model-as-a-Service. Se ti riguarda e sei sotto la soglia di fatturato, valgono i termini in stile MIT."},
  {title: "Conserva l'avviso", body: "Come MIT, la licenza richiede l'avviso di copyright nelle copie. Tieni il file LICENSE con qualsiasi peso o fine-tune ridistribuito."},
  {title: "Nel dubbio, usa l'API", body: "Chiamare l'API ospitata da Mistral conta come uso tramite i prodotti di Mistral, che è esente. Se la questione di licenza non è chiara e non ti serve il self-hosting, l'API la evita."}
]} />

Confronta con [DeepSeek-V4.1-Flash](/docs/models/deepseek-v4-1-flash-open-weight-1m), che è MIT puro, e [Qwen4-35B-A3B](/docs/models/qwen4-35b-a3b-open-weight-local), che è Apache 2.0. «Pesi aperti» non dice nulla sulla licenza. La nostra pagina sulla [redazione delle capacità nei pesi aperti](/docs/security/capability-redaction-open-weights) tratta gli altri modi in cui un checkpoint scaricabile può differire da ciò che il nome suggerisce.

## Quanto costa, rispetto a Claude e DeepSeek

**Nano contro Claude Haiku 5.5.** [Haiku 5.5](/docs/models/haiku-5-5-the-100k-price-cliff) è a listino $0,10 / $0,50 per 1M di token per prompt fino a 100.000 token, e $0,50 / $2,50 oltre, ricalcolando il prezzo dell'intera richiesta. Sotto la soglia i due modelli hanno circa lo stesso prezzo di input, e l'output di Nano costa il 40% in meno. Sopra, la tariffa unica di Nano lo rende circa **5 volte più economico sull'input e 8 volte sull'output**. Per i lavori su documenti lunghi tra 100K e 1M di token, quel divario è il motivo principale per provare Nano. Se regge sul tuo task lo dice solo una eval; vedi [Valutare gli agenti](/docs/playbooks/evaluating-agents).

**Flash contro DeepSeek V4.1 Flash.** Sull'Artificial Analysis Intelligence Index v5.0.2, come citato nella tabella di Mistral stessa, Flash ottiene **40,4** contro il **40,6** di DeepSeek V4.1 Flash 1214, praticamente un pareggio. Alle tariffe di picco della nostra [pagina su V4.1-Flash](/docs/models/deepseek-v4-1-flash-open-weight-1m) ($0,30 / $1,20), Flash costa il 30% in meno sull'input e **la metà sull'output**. Fuori picco, DeepSeek dimezza i prezzi a $0,15 / $0,60, il che lo rende più economico sull'input e pari sull'output: se i tuoi lavori possono girare fuori picco, il vantaggio di prezzo sparisce. Ricontrolla la tariffa attuale di DeepSeek per l'aggiornamento 1214 prima di decidere. Entrambi sono pesi aperti a contesto da 1M; la vera differenza è la licenza.

Nessuno dei due confronti fa di questi modelli un sostituto di Claude. I punteggi dell'indice di Mistral sono sulla v5.0.2. I punteggi citati su altre versioni dell'indice, compresa la cifra v5.1 di Google per [Gemini Helium](/docs/models/gemini-helium-field-guide), non sono direttamente confrontabili. I prezzi attuali di Claude sono su [Modelli e prezzi](/docs/whats-new/models-and-pricing).

## Le tabelle di benchmark di Mistral, lette con cautela

| Cifre di Mistral (Artificial Analysis, impegno Max) | Nano | Flash |
|---|---|---|
| Intelligence Index v5.0.2 | 35,6 | 40,4 |
| Coding Agent Index v2.1 | 31,1 | 43,1 |
| Terminal-Bench 4.1 | 32,8 | 44,4 |
| HLE-Diamond | 24,6 | 32,7 |
| Cyber Index v1 (preliminare) | 64,4 | 65,0 |

Due note di lettura. Primo, sono al livello di reasoning **Max**, non al `high` predefinito, quindi aspettati punteggi più bassi, e meno token, al default. Secondo, ogni modello è confrontato con un gruppo di pari scelto a mano: Nano con piccoli modelli aperti (Inkling 2 Small, Qwen4 35B A3B, Qwen3.8-Flash-Next), Flash con DeepSeek V4.1 Flash 1214 e GLM-5.3. È una scelta ragionevole, ma non è un confronto con Claude, GPT o Gemini. [Come leggere un benchmark AI](/docs/models/reading-ai-benchmarks) spiega perché l'insieme di confronto fa parte dell'affermazione.

## Far girare i pesi

Le model card di Mistral rimandano a un **fork di vLLM mantenuto da Mistral** che include il tokenizer Mistral più i parser per reasoning e tool call. Se servi con vLLM standard, o metti un chat template generico davanti ai pesi, reasoning e tool call potrebbero non essere analizzati correttamente. Usa il fork finché il supporto upstream non è confermato.

<PromptCard title="Servire Mistral 5 Nano con i parser pubblicati (fork di vLLM)">
{`# From Mistral's vLLM fork (linked from the Hugging Face model card)
vllm serve mistralai/NemoChonk-Nano-95B-A7B-Preview \\
  --reasoning-parser mistral \\
  --tool-call-parser mistral

# Per request: reasoning_effort = low | high (default) | max
# Recommended sampling from the model card:
#   temperature=1.0, top_p=1.0, min_p=0.005`}
</PromptCard>

Prima di pianificare l'hardware, tieni a mente questi punti:

- **La quantizzazione viene rilevata automaticamente dal checkpoint.** Non serve un flag `--quantization`. La card di Nano indica la precisione MXFP4 ma dà anche «1× H100 o 1× H200 (FP8)» come requisito, quindi la card mescola due formati. Dimensiona l'hardware sul requisito dichiarato, non sul formato più piccolo.
- **Aritmetica approssimativa della memoria (nostra stima, non di Mistral):** MXFP4 occupa circa 4,25 bit per parametro, quindi i 95,2B parametri di Nano fanno circa 50 GB di pesi prima di KV cache e attivazioni. Per questo basta una H100 da 80 GB. Mostra anche che una macchina consumer da 64 GB sarebbe al limite, nella migliore delle ipotesi. Flash, con circa 224 GB di pesi MXFP4 con lo stesso calcolo, è un lavoro multi-GPU.
- **Entrambi i checkpoint includono la speculative decoding MTP a 3 token.** I numeri di throughput di altri modelli non si trasferiscono; misura i tuoi.
- **Esistono quantizzazioni di terze parti** (centinaia per Nano). Non sono di Mistral. Tratta qualsiasi GGUF della community come indica [malware nei GGUF](/docs/security/gguf-chat-template-malware): controlla il chat template prima di eseguirlo.

Per il flusso locale in generale, parti da [Eseguire modelli in locale con Ollama](/docs/models/run-models-locally-ollama). Per decidere se il self-hosting valga la pena, vedi [Modello locale o Claude?](/docs/models/local-or-claude-agent).

## Cosa significa «public preview» qui

Mistral è franca sulle lacune. La model card dice che il **red teaming esterno è in corso**, con risultati da pubblicare quando disponibili. Elenca anche le limitazioni note di Nano: «non è il migliore della categoria sulle capacità informatiche offensive» e «può essere sensibile alla formattazione del prompt». Il secondo punto conta di più nella pratica. Un prompt tarato su Claude può richiedere qui più lavoro del solito, e [Portare i prompt tra modelli](/docs/models/porting-prompts-across-models) è la checklist da usare.

Mistral non ha pubblicato cosa potrà cambiare prima della disponibilità generale, né quando arriverà. ID e pesi della preview possono cambiare sotto i tuoi piedi, quindi fissa la revisione esatta su Hugging Face se fai self-hosting e rilancia le eval quando Mistral aggiorna le note di rilascio.

<Callout type="tip" items={[
  "Prova Nano per: estrazione e classificazione ad alto volume e lavoro su documenti lunghi oltre 100K token, dove vale la tariffa per prompt lunghi di Haiku 5.5 e la tariffa unica di Nano costa molte volte meno.",
  "Prova Flash per: carichi agentici e di coding a pesi aperti in cui altrimenti useresti DeepSeek V4.1 Flash e i termini di licenza ti vanno bene.",
  "Resta su Claude per: coding agentico difficile, qualsiasi cosa richieda oggi una valutazione di sicurezza conclusa e prompt che non puoi permetterti di ritarare per la sensibilità al formato."
]} />

## Verifica rapida

<Quiz questions={[
  {
    q: "Una startup con meno di $1 miliardo di fatturato vuole offrire un endpoint API pubblico che serve un fine-tune di Mistral 5 Flash. Cosa richiede la licenza?",
    options: [
      "Niente, perché è con licenza MIT",
      "Una licenza commerciale separata da Mistral, perché dare a terzi accesso all'inferenza è il caso Model-as-a-Service",
      "Solo l'attribuzione nella documentazione dell'API",
      "Una licenza solo quando il fatturato supera $1 miliardo"
    ],
    answer: 1,
    explain: "La clausola Model-as-a-Service si applica indipendentemente dal fatturato: dare a terzi accesso all'inferenza del modello o di un derivato, per esempio tramite API, richiede un accordo separato prima di qualsiasi uso."
  },
  {
    q: "Per un prompt da 300.000 token, come si confronta il prezzo di listino di Mistral 5 Nano con quello di Claude Haiku 5.5?",
    options: [
      "Più o meno uguale",
      "Nano costa circa 5 volte meno sull'input e 8 volte meno sull'output, perché Haiku 5.5 ricalcola le richieste oltre 100K token",
      "Haiku 5.5 costa meno",
      "Nano non può accettare un prompt da 300.000 token"
    ],
    answer: 1,
    explain: "Oltre 100K token Haiku 5.5 fattura $0,50 / $2,50. Nano è a listino $0,105 / $0,30 con una finestra da 1M. Sotto i 100K i prezzi di input sono quasi identici."
  },
  {
    q: "Perché bisogna stare attenti a confrontare il punteggio d'indice 40,4 di Mistral 5 Flash con quello pubblicato di un altro modello?",
    options: [
      "Perché Mistral arrotonda i suoi numeri",
      "Perché è misurato a impegno Max sull'indice v5.0.2, e una cifra di un'altra versione dell'indice o di un altro livello di impegno non è sulla stessa scala",
      "Perché Artificial Analysis non testa i modelli aperti",
      "Perché Flash non ha una modalità di reasoning"
    ],
    answer: 1,
    explain: "La tabella di Mistral usa l'impegno Max e l'Intelligence Index v5.0.2. Google, per esempio, cita Gemini Helium sulla v5.1. Confronta solo cose omogenee."
  }
]} />

<Flashcards cards={[
  { front: "Mistral 5 Nano", back: "mistral-5-nano. MoE da 95,2B totali / 6,7B attivi. Contesto 1M, output 256K, testo + immagini in ingresso. $0,105 / $0,30 per 1M (input in cache $0,0125). Una H100 o H200." },
  { front: "Mistral 5 Flash", back: "mistral-5-flash. MoE da 422,1B totali / 24,1B attivi. 1M / 256K. $0,21 / $0,60 per 1M (input in cache $0,025). 8× H100, 4× H200, 2× B200 o 2× B300." },
  { front: "Il cancello della licenza", back: "Mistral 5 Ecosystem Open-Weight License, un MIT modificato. Un'attività Model-as-a-Service o oltre $1 miliardo di fatturato in 12 mesi richiede una licenza commerciale separata per qualsiasi uso. Test interni temporanei e uso tramite i prodotti di Mistral sono esenti." },
  { front: "Impostazioni di serving", back: "Fork di vLLM di Mistral con --reasoning-parser mistral e --tool-call-parser mistral. reasoning_effort low / high (default) / max. temperature 1.0, top_p 1.0, min_p 0.005." },
  { front: "Avvertenze della preview", back: "Red teaming esterno ancora in corso. Nano è sensibile alla formattazione del prompt. Nessuna data di GA né elenco delle modifiche pubblicati." }
]} />

<Callout type="takeaways" items={[
  "Due MoE a pesi aperti, entrambi con contesto da 1M: Nano gira su una sola GPU da data center, Flash richiede un nodo multi-GPU.",
  "«MIT modificata» ha un cancello reale: Model-as-a-Service o oltre $1 miliardo di fatturato significa una licenza commerciale separata per qualsiasi uso. Fai il test di licenza prima di scrivere codice.",
  "Il vantaggio maggiore di Nano su Haiku 5.5 è oltre i 100K token. Flash pareggia DeepSeek V4.1 Flash sull'indice a metà del suo prezzo di picco per l'output, anche se la tariffa fuori picco di DeepSeek cancella quel vantaggio.",
  "Usa il fork di vLLM di Mistral e i suoi parser. I template generici possono rompere l'analisi di reasoning e tool call.",
  "È una preview: fissa la revisione, rilancia le eval agli aggiornamenti e aspettati di ritarare i prompt per la sensibilità al formato."
]} />

## Fonti e approfondimenti

- [Mistral: Mistral 5 Nano e Mistral 5 Flash in public preview (nota di rilascio, 17 dicembre 2026)](https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview)
- [Documentazione Mistral: Mistral 5 Nano](https://docs.mistral.ai/models/mistral-5-nano) e [Mistral 5 Flash](https://docs.mistral.ai/models/mistral-5-flash), pagine dei modelli
- [Documentazione Mistral: Prezzi](https://docs.mistral.ai/inference/pricing)
- [Hugging Face: model card di NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) e [licenza](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md)
- [Hugging Face: model card di NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)

## Prossimi passi

- [Mistral Large 4 (Le Chonk)](/docs/models/mistral-large-4-le-chonk): il modello di punta da 1,05T di Mistral e il suo rilascio a fasi
- [DeepSeek-V4.1-Flash](/docs/models/deepseek-v4-1-flash-open-weight-1m): il modello a pesi aperti con licenza MIT che Flash pareggia sull'indice
- [Modello locale o Claude?](/docs/models/local-or-claude-agent): quando il self-hosting vale la pena

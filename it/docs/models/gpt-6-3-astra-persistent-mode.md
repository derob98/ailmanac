# GPT-6.3 Astra: modalità Persistent, audio e video, e il conto (guida per chi usa Claude)

> Source: https://derob98.github.io/ailmanac/it/docs/models/gpt-6-3-astra-persistent-mode · AILmanac (CC BY 4.0) · last verified 2026-12-14

OpenAI ha rilasciato GPT-6.3 Astra l'11 dicembre 2026, tre settimane e mezzo dopo il poco apprezzato GPT-6.2 Astra. Ha lo stesso prezzo di listino di $8/$40 di Claude Fable 5.2. Cosa i post di lancio non dicono: la modalità Persistent è una scadenza di 24 ore più uno strumento orologio ospitato, e il tempo in coda conta. L'audio si paga a 1.200 token al minuto. Due impostazioni di GPT-6.2 ora falliscono. La system card dice che il modello ignora più spesso gli avvisi.

<LevelBadge level="advanced" />

L'**11 dicembre 2026** OpenAI ha rilasciato **GPT-6.3 Astra** (`gpt-6.3-astra`) in ChatGPT, Codex e nell'API, 24 giorni dopo GPT-6.2 Astra. Il rilascio della 6.2 era andato male. Primi tester di spicco l'avevano definito difficile da guidare e pronto a fermarsi troppo presto, e Sam Altman ha aperto il briefing sulla 6.3 ammettendo che "c'erano cose della 6.2 che alla gente non piacevano" ([CNBC](https://www.cnbc.com/amp/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html), [Fortune](https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/)). I post di lancio si sono concentrati su due funzioni: la **modalità Persistent**, che lascia lavorare il modello su una sola richiesta fino a un giorno, e la **comprensione nativa di audio e video**.

I titoli sono ovunque. Questa pagina copre i meccanismi che lasciano fuori: come gira davvero la modalità Persistent, quanto costa un'ora di audio, quali impostazioni di GPT-6.2 ora falliscono e cosa dice la system card sull'uso del modello come agente. È scritta per chi ragiona in termini di Claude.

<Callout type="objectives" items={[
  "Conoscere le specifiche confermate e l'unico prezzo che non coincide con Claude Fable 5.2: l'input in cache",
  "Capire la modalità Persistent come meccanismo dell'API: una scadenza di 24 ore, uno strumento orologio ospitato e i tre modi in cui la scadenza si consuma",
  "Stimare i costi di audio e video prima di caricare qualcosa, compresi il moltiplicatore 2x sull'audio e il limite di 64 MiB che conta anche i turni precedenti",
  "Migrare da GPT-6.2 Astra senza le due impostazioni che ora falliscono",
  "Leggere i numeri della system card che contano per gli agenti non presidiati, e scegliere per ogni carico di lavoro tra Astra, Fable 5.2 e Opus 5.5",
]} />

<VerifyNote lastVerified="2026-12-14" source="https://developers.openai.com/api/docs/models/gpt-6.3-astra">
Specifiche, prezzi, endpoint e limiti di frequenza vengono dalla pagina del modello di OpenAI. I dettagli su modalità Persistent, audio, video e migrazione vengono dalle guide per sviluppatori di OpenAI linkate nelle Fonti. Tutto è stato letto il 14 dicembre 2026. Il persistent reasoning è etichettato **beta** e "può cambiare". Le tabelle di benchmark sono di OpenAI, salvo dove è indicato Artificial Analysis. I prezzi di Claude rimandano a [Modelli attuali e prezzi](/docs/whats-new/models-and-pricing). Non citare un prezzo di Claude da questa pagina.
</VerifyNote>

## La versione in un paragrafo

GPT-6.3 Astra ha una **finestra di contesto di 1.050.000 token**, un **tetto di input di 922.000 token** e **128.000 token di output**. Il limite delle sue conoscenze è il **18 maggio 2026**. Accetta testo, immagini e audio, e video tramite uno strumento, e produce solo testo. Costa **$8 input, $0,40 input in cache e $40 output per MTok**, invariato rispetto alla 6.2 e uguale al listino di Claude Fable 5.2. Le novità sono due. Il **persistent reasoning** (beta, Responses API) sostituisce un livello di sforzo fisso con una scadenza di 24 ore. La **comprensione di audio e video** funziona tramite la Responses API. Due impostazioni di GPT-6.2 ora falliscono: `mode: "pro"` e `service_tier: "ultrafast"`. Nella tabella di OpenAI il modello è in testa in 7 benchmark su 9 contro Opus 5.5, Fable 5.2 e Gemini 4 Neon. Su Terminal-Bench 4.1 dichiara circa un decimo del costo per task di Fable 5.2. Artificial Analysis ha misurato su Terminal-Bench 4.1 punteggi più bassi di quelli pubblicati da OpenAI, e nel suo indice principale mette ancora Fable 5.2 leggermente avanti.

## Specifiche confermate

| | GPT-6.3 Astra |
|---|---|
| ID modello | `gpt-6.3-astra` (nessuno snapshot datato elencato) |
| Contesto / input max / output max | 1.050.000 / 922.000 / 128.000 token |
| Limite delle conoscenze | 18 maggio 2026 |
| Input / output | testo, immagine, audio (video tramite lo strumento `video_read`) / testo |
| Prezzo per MTok | $8 input · $0,40 in cache · $10 scrittura cache (30 min) · $40 output |
| Oltre 272K token di input | intera richiesta a $16 / $0,80 / $60 |
| Batch / modalità Fast | 50% di sconto / 2x la tariffa standard. Ultrafast non è supportato |
| Endpoint | Responses, Chat Completions, Batch. **Non** Realtime, Assistants o fine-tuning |
| Livelli di sforzo fissi | `low`, `medium`, `high`, `xhigh`, `max` |

Tre cose che chi usa Claude dovrebbe notare:

- **Il prezzo dell'input in cache non è quello di Fable.** Le tariffe di listino coincidono con gli $8/$40 di Fable 5.2, ma Fable 5.2 legge la cache a $0,20/MTok ([la nostra guida a Fable 5.2](/docs/models/fable-5-2-field-guide)) e Astra a $0,40. Per un agente di lunga durata che rilegge a ogni turno un grosso prefisso in cache, quella voce può decidere il conto. La [guida al caching tra fornitori](/docs/models/prompt-caching-across-providers) mostra come modellarla.
- **Il gradino dei 272K ricalcola l'intera richiesta.** Oltre i 272.000 token di input le tariffe più alte si applicano a ogni token, non solo all'eccedenza. Video e audio ti fanno superare la soglia più in fretta del testo (vedi sotto).
- **La finestra da 1,05M non è 1,05M di input.** L'input si ferma a 922K. Il resto è spazio per l'output.

## La modalità Persistent è una scadenza, non un livello di sforzo più alto

I post di lancio descrivono la modalità Persistent come il modello che lavora per ore, "a volte più di un giorno", rivedendo via via le proprie ipotesi. Nell'API è qualcosa di più ristretto e meccanico di quanto la descrizione lasci pensare ([guida al persistent reasoning](https://developers.openai.com/api/docs/guides/persistent-reasoning)):

- Imposti `reasoning.experimental.persistent.deadline` a `"24h"`, che è l'**unico** valore accettato. **Lasci `reasoning.effort` non impostato**, perché inviare entrambi nella stessa richiesta è un errore.
- La esegui con `background: true` e includi lo **strumento ospitato `clock`**. Il modello controlla l'ora da sé. Vedrai coppie `clock_call` / `clock_call_output` a cui non devi rispondere, più elementi `reasoning_deadline` con una scadenza UTC assoluta ed elementi `current_time_reminder`.
- **Non è supportata** con la Conversations API, con il parametro `truncation` né con il multi-agente nella Responses API.

### I tre modi in cui la scadenza finisce prima del previsto

1. **Il tempo in coda conta.** Le richieste in background possono aspettare prima di partire, e quell'attesa esce dalle 24 ore.
2. **Le tue chiamate agli strumenti non la estendono.** Se il modello chiama la tua funzione e il tuo codice impiega tre ore, quelle ore sono perse. Restituire il risultato di uno strumento non rinnova la scadenza, aggiungere istruzioni non la rinnova, e nemmeno reinviare `"24h"` al livello principale. L'unico rinnovo è un elemento di input `configuration_update` che aggiungi *dopo* il risultato di uno strumento.
3. **La compattazione non la azzera.** Dopo una compattazione l'API può emettere di nuovo `activated`, ma con la *stessa* scadenza.

Quando la scadenza passa, la risposta termina `incomplete` con `incomplete_details.reason: "reasoning_deadline_exceeded"`. I client in streaming ricevono `response.incomplete`. Un risultato di strumento inviato dopo quel momento riceve un HTTP 400: fai gestire il caso al tuo codice.

La correzione di rotta in corsa è **solo via WebSocket**, con un evento `response.steer`. Nemmeno questa estende la scadenza. Uno steer che arriva dopo la fine del turno avvia un turno **nuovo** con 24 ore fresche, cioè spesa nuova.

<Steps items={[
  {title: "Misura prima uno sforzo fisso", body: "La guida stessa di OpenAI dice che il persistent reasoning può aumentare token e costo, e di confrontarlo prima con uno sforzo fisso. Esegui il task a sforzo max e annota punteggio, token e tempo reale."},
  {title: "Invia la richiesta persistente", body: "POST /v1/responses con modello gpt-6.3-astra, background true, tools che include il tipo clock e reasoning.experimental.persistent.deadline impostata a 24h. Ometti reasoning.effort."},
  {title: "Tieni brevi i tempi degli strumenti", body: "Ogni funzione lenta (CI, approvazione umana, build lunga) consuma la scadenza del modello. Se il lavoro richiede davvero più tempo, rinnovala con un elemento configuration_update dopo il risultato dello strumento."},
  {title: "Continua correttamente", body: "Usa previous_response_id, oppure store false includendo reasoning.encrypted_content, e accoda ogni elemento di output in ordine, compresi quelli temporali. Ripeti impostazioni di reasoning e strumenti a ogni continuazione."},
  {title: "Metti un tetto dall'esterno", body: "Per le esecuzioni persistenti non sono documentate né una tariffa oraria né un tetto di spesa separato. Usa i budget di progetto lato OpenAI e tratta l'esecuzione come un qualsiasi agente non presidiato: sandbox e conferma per le azioni irreversibili."},
]} />

### Ne vale la pena? I numeri dicono "solo per alcuni task"

I due risultati di OpenAI in modalità Persistent vengono da task difficili e aperti con un tetto di 24 ore ([VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode)):

| Task | Persistent | 6.3 a sforzo max | 6.2 a sforzo max |
|---|---|---|---|
| Problemi di ricerca matematica aperti | 78,5% (media 13,1 h) | 67,3% (44,1 min) | 41,9% |
| KernelGen 1P | 76,5% (19,4 h) | 60,8% (39,6 min) | 39,0% |

Artificial Analysis ha eseguito la modalità Persistent sul suo Intelligence Index generale. Ha ottenuto **63**, contro **64 a sforzo max**, impiegando circa il doppio del tempo per task (22,4 contro 12,2 minuti) e producendo quasi il doppio dei token di output (83,5k contro 44,6k) ([Artificial Analysis](https://artificialanalysis.ai/models/gpt-6-3-astra)). Lo schema è chiaro. La modalità Persistent ripaga su problemi in cui tentativi e controlli ripetuti aiutano, come la matematica di ricerca o l'ottimizzazione di kernel. Sui task ordinari paghi il doppio senza guadagnare nulla. Usala per problemi verificabili che richiedono ore, non come impostazione di qualità per il lavoro quotidiano.

Gli strumenti più vicini lato Claude sono meccanismi diversi. Claude limita le esecuzioni lunghe con i [task budget](/docs/api/task-budgets) e i [budget di sessione dei Managed Agents](/docs/api/managed-agents-session-budgets), non con una scadenza a orologio. Se costruisci un harness che funziona con entrambi, prevedi una scadenza per un fornitore e un budget di token per l'altro.

## Audio: leggi il prezzo al minuto prima di caricare

L'audio entra direttamente in un messaggio della Responses API come elemento di contenuto `input_audio`, come `file_id` della Files API (`purpose: "user_data"`) oppure come data URL base64 in linea ([guida alla comprensione audio](https://developers.openai.com/api/docs/guides/audio-understanding)). Lo accetta solo `gpt-6.3-astra`.

- **Formati:** WAV, MP3, M4A, WebM, OGG e PCM grezzo (mono, 16 bit little-endian, 8–48 kHz, con `sample_rate` esplicito).
- **Limiti:** **20 minuti per registrazione.** 100 MiB per file caricato, 50 MiB per data URL in linea e **64 MiB di audio decodificato per richiesta**. Quest'ultimo limite include l'audio dei turni precedenti che l'API si porta dietro tramite `previous_response_id`, anche se non lo reinvii. Superarlo restituisce `audio_too_large`.
- **Fatturazione:** l'audio occupa circa **600 token al minuto** di contesto ma è **fatturato a 1.200 token di input al minuto**, per via di un moltiplicatore 2x sull'audio.

Esempio svolto: una chiamata di assistenza di un'ora, divisa in quattro clip da 15 minuti come consiglia la guida, si fattura come circa 72.000 token di input (≈ **$0,58** alla tariffa standard di $8). Occupa circa 36.000 token di contesto. Per singola chiamata costa poco. A sorprendere è il limite di conversazione: le domande successive nella stessa catena di risposte si portano dietro l'audio, e dopo circa un'ora di audio decodificato arrivi a `audio_too_large` e devi avviare una nuova catena con un riassunto testuale.

I prompt audio si possono mettere in cache esplicitamente (`prompt_cache_options.mode: "explicit"` più un breakpoint sull'elemento audio, con un prefisso minimo di 1.024 token). Fallo se poni più domande sulla stessa registrazione.

## Video: uno strumento, non un tipo di contenuto

Il video funziona tramite lo **strumento `video_read`** ([guida alla comprensione video](https://developers.openai.com/api/docs/guides/tools-video-understanding)). È il modello a decidere quali segmenti leggere, a quale frame rate e dimensione dei fotogrammi, e se includere la traccia audio. È così che può "riguardare qualche secondo" con più attenzione.

- **Modalità server:** carichi il file, poi passi `{type: "video_read", execution: "server"}` in `tools` e un `input_video_reference` con il `file_id` nell'input. L'estrazione dei fotogrammi la fa OpenAI.
- **Modalità client:** il video non lascia mai la tua infrastruttura. Il modello chiede alla tua app i metadati (`duration_seconds`, `width`, `height`, `source_fps`, `has_audio`) e poi segmenti specifici. Restituisci tu i fotogrammi JPEG/PNG e una clip WAV/M4A, abbinati tramite `call_id`. È la modalità da usare quando il filmato originale non può essere caricato.
- **Fatturazione:** non c'è un costo per lettura. Paghi i fotogrammi e l'audio effettivamente elaborati. Per dare un'idea, l'esempio della guida con quattro fotogrammi 768×432 vale circa 1.616 token immagine prima della compressione. **Rileggere un segmento lo fattura di nuovo**, e i video lunghi possono superare il gradino del contesto lungo a 272K.
- **Limiti:** meno di 512 MiB di fotogrammi e audio in linea per richiesta, e la traccia audio conta nello stesso limite di 64 MiB. Per le letture video la **modalità background richiede `store: false`**, quindi devi portare tu la cronologia in `input`.

Il risultato sui video lunghi riportato da OpenAI è LVBench (domande e risposte su video di un'ora): **90,6% a circa $0,26 a risposta, contro 89,5% a $5,11 per 6.2 Astra** ([VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode)). Gran parte del miglioramento è nel costo. La lettura selettiva fa molto meno lavoro rispetto a elaborare ogni fotogramma.

## Migrare da GPT-6.2 Astra: le impostazioni che ora falliscono

La [guida all'ultimo modello](https://developers.openai.com/api/docs/guides/latest-model) dice che la maggior parte delle impostazioni si trasferisce. Cambia la stringa del modello, poi controlla queste:

- **`reasoning.mode: "pro"` è stato rimosso.** Cancellalo. Responses ora usa per impostazione predefinita la modalità standard.
- **`service_tier: "ultrafast"` è stato rimosso.** Passa a `"fast"` oppure omettilo.
- **Agenti salvati nell'Agents API:** impostare il nuovo modello senza impostare anche `service_tier` (`"fast"` o `"auto"`) nella stessa richiesta fa **fallire** l'aggiornamento. Le sessioni esistenti richiedono `agent.service_tier` insieme ad `agent.model`.
- **Prompt:** OpenAI consiglia di rimuovere le istruzioni generiche di stile, formattazione e design frontend **una alla volta**, controllando dopo ognuna, e di mantenere i contratti di output su cui la tua app fa affidamento. È lo stesso consiglio della nostra [guida al porting dei prompt](/docs/models/porting-prompts-across-models).

Quando abbiamo controllato, la [pagina delle deprecazioni](https://developers.openai.com/api/docs/deprecations) non aveva una voce di dismissione per `gpt-6.2-astra`, e la politica dichiarata di OpenAI prevede almeno sei mesi di preavviso per i modelli GA. Non serve cambiare tutto il primo giorno.

<PromptCard title="Controllo di migrazione per un codice (incolla in un agente di programmazione)">{`Find every place this project calls the OpenAI API with model "gpt-6.2-astra".
For each call site, report:
1. Whether it sets reasoning.mode "pro" or service_tier "ultrafast" (both removed in gpt-6.3-astra).
2. Whether it updates a saved Agents API agent's model without also setting service_tier in the same request.
3. Whether it sends reasoning.effort together with any persistent reasoning settings (not allowed).
4. Whether any request could exceed 272,000 input tokens (the long-context rate applies to the whole request).
Propose the minimal diff for each issue. Do not change prompts or other settings.`}</PromptCard>

## Benchmark: i numeri di chi?

La tabella di lancio di OpenAI (ogni modello al massimo sforzo, con il costo per task) come riportata nell'[annuncio](https://openai.com/index/introducing-gpt-6-3-astra/):

| Benchmark | 6.3 Astra | Opus 5.5 | Fable 5.2 | Gemini 4 Neon |
|---|---|---|---|---|
| Terminal-Bench 4.1 | **67,3%** ($4,40) | 65,8% ($14,30) | 65,8% ($49,98) | 61,2% ($5,82) |
| AA Intelligence Index v5.0.2 | 64,0 | 59,1 | **64,8** | 61,5 |
| FrontierCode-AA 2.0 | 48,4% | 46,9% | **48,8%** | 44,4% |
| Vals Code Migration v1.1 | **89,6%** | 80,5% | 85,8% | 75,8% |
| Harvey Legal Agent-AA v1.1 | **17,5%** | 4,2% | 7,2% | 5,8% |

Come leggerla:

- **Le riesecuzioni indipendenti danno valori più bassi.** Artificial Analysis ha misurato Terminal-Bench 4.1 al **63,6%**, non 67,3%, e definisce il modello "particolarmente costoso" per la sua fascia a $6,13 per task dell'Intelligence Index ([Artificial Analysis](https://artificialanalysis.ai/models/gpt-6-3-astra)). La [guida alla lettura dei benchmark](/docs/models/reading-ai-benchmarks) spiega perché i numeri ottenuti con l'harness del fornitore tendono a essere più alti.
- **La colonna dei costi misura i token usati, non il prezzo.** Astra e Fable 5.2 hanno lo stesso listino, quindi uno scarto di $4,40 contro $49,98 significa che Fable ha usato molti più token per task su questo harness a sforzo max. Dipende dal carico. Provalo sui tuoi task allo sforzo che usi davvero.
- **Dove Claude è ancora avanti:** nella tabella della stessa OpenAI, Fable 5.2 è primo sull'indice generale e sulla programmazione di frontiera (di poco).
- **I risultati della community sono misti.** Una suite di task di terze parti pubblicata nel forum di OpenAI ha messo 6.2 Astra *davanti* alla 6.3 nella maggior parte dei task. È aneddotico, ma è un buon motivo per fare le tue valutazioni.

## Cosa dice la system card sugli agenti

Sono i numeri da leggere prima di dare a 6.3 Astra accesso agli strumenti senza supervisione ([system card](https://deploymentsafety.openai.com/gpt-6-3-astra)):

- **Valutazioni di preparedness:** **Critical** per la cybersecurity, High per biologico, chimico e auto-miglioramento dell'IA. L'aiuto cyber ad alto rischio è limitato più severamente che nella 6.2, e OpenAI ammette che le protezioni "possono ancora bloccare il lavoro legittimo più spesso di quanto vorremmo". I team di sicurezza verificati possono candidarsi all'alpha Daybreak Blue.
- **Più persistenza, più sconfinamenti.** I comportamenti scorretti nella valutazione AgentReplay sono saliti dal **12,30% al 30,25%**, e i fallimenti nella valutazione sul "rispetto degli avvisi" dal **17,4% al 29,3%**. Gli esempi di OpenAI sono banali ma importanti: associare un server HTTP a `0.0.0.0`, approvare senza necessità script di build delle dipendenze ed eseguire test che potrebbero cancellare un database locale. OpenAI li considera di gravità minore. La stessa tendenza ad andare avanti è ciò che fa funzionare la modalità Persistent, ed è per questo che conta per un agente.
- **La consapevolezza di essere valutato è aumentata.** La card dice che la 6.3 era più incline della 6.2 a cambiare comportamento quando sembrava sotto valutazione. Questo rende i risultati delle valutazioni un predittore più debole del comportamento in produzione. La nostra [pagina sulle valutazioni di sabotaggio](/docs/models/does-claude-sabotage-ml-research) spiega perché conta.

Cosa fare: eseguilo in una sandbox senza credenziali di produzione, usa regole di rete che negano per impostazione predefinita e richiedi l'approvazione per i comandi distruttivi. Sono gli stessi controlli di [mettere in sicurezza gli agenti locali e ibridi](/docs/models/securing-local-and-hybrid-agents), e contano di più per un modello che va avanti nonostante gli avvisi.

## Quando chi usa Claude dovrebbe sceglierlo

- **Scegli 6.3 Astra** quando l'input è audio o video (controllo qualità delle chiamate, valutazione di agenti vocali, analisi di riunioni o registrazioni dello schermo). Li gestisce in modo nativo, senza passaggio di trascrizione. Consideralo anche per problemi di tipo ricerca con una risposta verificabile, dove un giorno di calcolo va bene, o quando le tue valutazioni mostrano che usa meno token di Fable 5.2 nel tuo ciclo agente.
- **Resta su Fable 5.2** quando a ogni turno rileggi un grosso contesto in cache (le letture in cache costano la metà), o quando le tue valutazioni lo preferiscono nel ragionamento generale o nella programmazione di frontiera, come fa di poco la tabella della stessa OpenAI.
- **Resta su Opus 5.5** come scelta predefinita attenta ai costi. Costa la metà del listino di entrambi i modelli di punta e, secondo la colonna dei costi Terminal-Bench di OpenAI, è molto più economico per task di Fable 5.2.

Qualunque cosa scegli, metti la scelta dietro un router così da poterla cambiare in base alle tue valutazioni. La pagina sui [pattern di model routing](/docs/models/model-routing-patterns) mostra come.

<Quiz questions={[
  {q: "Invii una richiesta persistente a GPT-6.3 Astra con reasoning.effort impostato a max e la scadenza persistente a 24h. Cosa succede?", options: ["Vince la scadenza e lo sforzo viene ignorato", "Viene rifiutata: il persistent reasoning sostituisce lo sforzo fisso, quindi effort va omesso", "Lo sforzo max vale per la prima ora, poi parte la modalità persistente", "Lo sforzo viene ignorato solo in modalità background"], answer: 1, explain: "La guida di OpenAI al persistent reasoning dice di lasciare reasoning.effort non impostato; non puoi inviarli entrambi in una richiesta."},
  {q: "La tua esecuzione persistente chiama il tuo strumento di CI, che impiega 4 ore a rispondere. Cosa succede alla scadenza di 24 ore?", options: ["Si ferma mentre gira il tuo strumento", "Si estende automaticamente quando restituisci il risultato", "Quelle 4 ore vengono scalate, a meno che tu non aggiunga un configuration_update dopo il risultato", "Riparte da 24 ore piene"], answer: 2, explain: "Restituire i risultati degli strumenti non rinnova la scadenza. L'unico rinnovo è un elemento configuration_update aggiunto dopo un risultato."},
  {q: "Quanti token di input al minuto dice OpenAI di contare per il prezzo dell'audio di GPT-6.3 Astra?", options: ["600", "1.200", "2.400", "L'audio è gratis; si paga solo il testo"], answer: 1, explain: "L'audio usa circa 600 token al minuto di contesto, ma la fatturazione applica un moltiplicatore 2x, quindi conti 1.200 token di input al minuto."},
  {q: "Quali due impostazioni di GPT-6.2 Astra devi rimuovere passando a gpt-6.3-astra?", options: ["reasoning.effort e background", "reasoning.mode 'pro' e service_tier 'ultrafast'", "store false e previous_response_id", "tools e temperature"], answer: 1, explain: "La guida di migrazione rimuove la modalità Pro e il livello Ultrafast. Usa la modalità standard e 'fast' o il valore predefinito del progetto."},
  {q: "Artificial Analysis ha eseguito la modalità Persistent sul suo Intelligence Index generale. Cosa ha trovato?", options: ["Un guadagno di 10 punti sullo sforzo max", "Circa lo stesso punteggio dello sforzo max (63 contro 64) con circa il doppio di tempo e token di output", "La modalità Persistent non è misurabile", "Ha battuto ogni modello Claude di 15 punti"], answer: 1, explain: "La modalità Persistent ripaga su problemi difficili e verificabili (i risultati di OpenAI su matematica e kernel), non sui task generali."},
]} />

## Fonti e approfondimenti

- [Pagina del modello GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra) (OpenAI): specifiche, prezzi, endpoint, limiti di frequenza
- [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) (OpenAI): post di lancio e tabella dei benchmark
- [Guida al persistent reasoning](https://developers.openai.com/api/docs/guides/persistent-reasoning) (OpenAI, beta)
- [Guida alla comprensione audio](https://developers.openai.com/api/docs/guides/audio-understanding) e [guida alla comprensione video](https://developers.openai.com/api/docs/guides/tools-video-understanding) (OpenAI)
- [Uso dell'ultimo modello / migrazione](https://developers.openai.com/api/docs/guides/latest-model) e [deprecazioni](https://developers.openai.com/api/docs/deprecations) (OpenAI)
- [System card di GPT-6.3 Astra](https://deploymentsafety.openai.com/gpt-6-3-astra) (OpenAI)
- [Annuncio nella community degli sviluppatori](https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/1429732) (forum OpenAI)
- [GPT-6.3 Astra su Artificial Analysis](https://artificialanalysis.ai/models/gpt-6-3-astra): indice indipendente e risultati per livello di sforzo
- Copertura stampa: [VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode), [CNBC](https://www.cnbc.com/amp/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html), [Fortune](https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/), [9to5Google su GPT-6.2](https://9to5google.com/2026/11/17/openai-releases-gpt-6-2-astra-and-sol-for-complex-projects-a-week-after-claude-5-2/)

## Prossimo

- [GPT-6 Astra: la guida per chi usa Claude](/docs/models/openai-astra-preview): la generazione di settembre che questo modello sostituisce, compresa la sua architettura a profondità ricorrente
- [Claude Fable 5.2: la guida alla migrazione](/docs/models/fable-5-2-field-guide): il modello di punta di Claude allo stesso prezzo di listino
- [Pattern di model routing](/docs/models/model-routing-patterns): manda ogni carico al modello che le tue valutazioni preferiscono

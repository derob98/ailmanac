# Zero Data Retention tra i provider: che cosa copre davvero

> Source: https://derob98.github.io/ailmanac/it/docs/models/zero-data-retention-across-providers · AILmanac (CC BY 4.0) · last verified 2026-12-23

La ZDR è un'impostazione per singola funzione, per organizzazione e per piattaforma, non un interruttore unico. Che cosa significa su Anthropic, OpenAI, Google Vertex e OpenRouter: funzioni non idonee che riescono comunque, la versione di web search che esce di nascosto dalla ZDR, un'impostazione predefinita di OpenRouter che consente la conservazione per sicurezza e che cosa aggiunge il nuovo audit Verified ZDR di OpenRouter.

<LevelBadge level="advanced" />

«Abbiamo la ZDR» è una delle frasi più comuni negli acquisti di AI e una delle meno precise.
Ogni grande provider offre una forma di **Zero Data Retention** e ognuno la definisce in modo
diverso. Ognuno la applica inoltre **per funzione**, **per organizzazione o progetto** e
**per piattaforma**. Una richiesta può riuscire in regime di ZDR e lasciare comunque una copia dei
tuoi dati da qualche parte, senza restituire alcun errore.

Il **21 dicembre 2026** OpenRouter ha lanciato **Verified ZDR**. È un livello sopra la sua etichetta
ZDR esistente: i provider devono superare un audit indipendente trimestrale del loro codice e della
loro infrastruttura, oppure una valutazione di sicurezza di un grande fornitore. Questo lancio pone
la domanda a cui risponde questa pagina: *che cosa sta dietro la promessa di ZDR su cui fai
affidamento, e dove si ferma?*

<Callout type="objectives" items={[
  "Spiegare perché la ZDR vale per singola funzione, per organizzazione/progetto e per piattaforma, e perché una richiesta che riesce non dimostra nulla",
  "Individuare le funzioni Anthropic fuori dalla ZDR, comprese le versioni di web search e web fetch che escono per impostazione predefinita, e la correzione in una riga",
  "Sapere che cosa impone la ZDR di OpenAI (store=false) e che cosa conserva comunque (endpoint con stato, immagini segnalate, stato temporaneo in background)",
  "Sapere quali funzioni di Google Vertex memorizzano dati anche quando vuoi zero conservazione, e perché l'approvazione ZDR di un'API diretta non si trasferisce a un cloud",
  "Configurare OpenRouter perché zdr=true significhi davvero solo ZDR, e sapere che cosa aggiunge Verified ZDR",
]} />

<VerifyNote lastVerified="2026-12-23" source="Anthropic 'API and data retention', OpenAI 'Data controls in the OpenAI platform', Google Cloud 'Vertex AI and zero data retention', OpenRouter ZDR docs and the 21 Dec 2026 Verified ZDR announcement" />

## Il modello mentale: la ZDR è una matrice, non un interruttore

Prima dei dettagli dei provider, tieni a mente tre fatti. Valgono per tutti i provider trattati qui sotto.

1. **La ZDR copre endpoint e funzioni, non il tuo account.** La semplice chiamata di inferenza è
   quasi sempre idonea. Le funzioni con stato no: job batch, archiviazione di file, container di
   codice ospitati, oggetti di conversazione lato server e sessioni di agenti. Esistono per
   conservare i dati, quindi li conservano.
2. **Le funzioni non idonee di solito non sono bloccate.** Lo dice apertamente Anthropic: con la ZDR,
   «non fare affidamento sull'API per bloccare la funzione». Chiamare una funzione non idonea
   significa che i dati che gestisce ricadono nella normale politica di conservazione di quella
   funzione. La tua richiesta restituisce comunque `200 OK`.
3. **La ZDR non viaggia.** Si abilita per una sola organizzazione, progetto o progetto cloud alla
   volta. Anthropic non la estende alle nuove organizzazioni dello stesso account. Google afferma
   che un'approvazione ZDR sull'API diretta di Anthropic o OpenAI non vale quando chiami gli stessi
   modelli tramite Vertex.

C'è anche un quarto fatto che ogni provider scrive nella propria politica: **i contenuti segnalati
sono l'eccezione.** La ZDR elimina la conservazione *di routine*. Non elimina la conservazione per
la risposta agli abusi. La [vista sulla pipeline di sicurezza](/docs/security/who-reads-your-ai-chats-safety-review-escalation)
approfondisce quell'aspetto. Questa pagina tratta il lato delle funzioni e dell'instradamento.

## Anthropic: tre configurazioni e una tabella delle funzioni

Anthropic documenta oggi **tre** configurazioni di gestione dei dati per la Claude API:

- **ZDR legacy.** Prompt e risposte non vengono memorizzati a riposo dopo la restituzione della
  risposta, salvo quando serve per conformità legale o per contrastare l'abuso. Si ottiene tramite
  il commerciale o il tuo referente di account, ed è abilitata per organizzazione.
- **Enterprise Frontier Safeguards (EFS ZDR).** In beta. Con EFS, «non memorizzato» significa non
  memorizzato *da Anthropic*: i dati di sicurezza vengono sigillati e scritti invece nel **tuo**
  spazio di archiviazione. EFS è anche la via per usare alcuni Covered Models senza che Anthropic
  conservi dati.
- **HIPAA readiness.** Un insieme più ampio di salvaguardie per le PHI, non la cancellazione
  immediata. Se tratti PHI, è la configurazione a cui Anthropic ti indirizza, e non serve anche la ZDR.

### Funzioni fuori dalla ZDR

Tutte queste funzioni usano l'API che già chiami, e l'API non ti impedirà di usarle:

| Funzione | Idonea alla ZDR? | Che cosa viene conservato |
| --- | --- | --- |
| Messages, conteggio dei token, prompt caching, citazioni, PDF inline, memory tool (lato client), bash/text-editor/computer-use (lato client) | Sì | Niente dopo la risposta (i dati KV della cache dei prompt restano in memoria per il TTL della cache) |
| Output strutturati / strumenti con `strict: true` | Sì (con riserva) | Lo **schema JSON** viene messo in cache per un massimo di 24 ore dopo l'ultimo uso |
| Diagnostica della cache | Sì (con riserva) | Un'impronta di breve durata fatta di hash e stime del numero di token |
| Batch API | **No** | Conservazione per 29 giorni |
| Files API | **No** | Finché non elimini il file o scade |
| Esecuzione di codice / chiamata programmatica di strumenti | **No** | Dati del container fino a 30 giorni |
| MCP connector, Agent Skills | **No** | Politica standard |
| Message threads | **No** | Tenuti cifrati in memoria, eliminati entro 1 ora dall'ultimo uso |
| Managed Agents (ospitati da Anthropic) | **No** | Le trascrizioni delle sessioni persistono finché non le elimini |
| Console / Workbench | **No** | Non coperti affatto |

La riga con riserva per gli output strutturati è facile da perdere. La guida HIPAA di Anthropic
dice che gli schemi compilati vengono messi in cache separatamente dal contenuto dei messaggi e
**non godono delle stesse protezioni**. Tieni i valori sensibili fuori da nomi di proprietà, valori
`enum`, valori `const` e regex `pattern`, e mettili nel messaggio.

### L'insidia della web search

I nuovi strumenti server di Anthropic, **`web_search_20260209`** e **`web_fetch_20260209`** e le
versioni successive, **non sono idonei alla ZDR per impostazione predefinita**. Il motivo è il
filtraggio dinamico. Lo disattivi per strumento con `"allowed_callers": ["direct"]`, che rimette lo
strumento sotto la ZDR. Se la tua integrazione è passata alla nuova versione dello strumento per i
risultati migliori, potrebbe essere uscita dalla ZDR nello stesso cambio.

```json
{
  "type": "web_search_20260209",
  "name": "web_search",
  "allowed_callers": ["direct"]
}
```

Due dettagli minori di Anthropic utili da conoscere:

- **Le organizzazioni ZDR non possono chiamare l'API da un browser.** Le richieste cross-origin
  (CORS) vengono rifiutate, quindi instrada le chiamate attraverso il tuo backend.
- **I Covered Models richiedono conservazione.** Fable, Mythos e, dal 21 dicembre, **Opus 5.6**
  richiedono 30 giorni di conservazione a meno che la tua organizzazione abbia i requisiti per
  usarli in regime di ZDR. Una richiesta da un'organizzazione ZDR senza questo requisito restituisce
  un `400 invalid_request_error` (Mythos restituisce un `404`). La correzione abituale è un
  workspace separato con la conservazione a 30 giorni attivata. I dettagli lato modello sono nella
  [guida a Opus 5.6](/docs/models/opus-5-6-sonnet-5-6-field-guide).

## OpenAI: ZDR contro Modified Abuse Monitoring

L'impostazione predefinita di OpenAI è che i log di monitoraggio degli abusi, che possono contenere
prompt e risposte, vengano conservati per **fino a 30 giorni**. I clienti approvati scelgono uno di
due controlli, per l'intera organizzazione o per ogni progetto:

- **Modified Abuse Monitoring** tiene il tuo contenuto fuori dai log degli abusi su tutti gli
  endpoint. L'intera piattaforma continua a funzionare.
- **Zero Data Retention** fa lo stesso e inoltre **forza `store` a `false`** su `/v1/responses` e
  `/v1/chat/completions`, anche quando la richiesta invia `store: true`.

Che cosa la ZDR non cambia in OpenAI:

- **Gli endpoint con stato conservano lo stato.** Conversations, thread di ChatKit,
  Assistants/threads, vector store, file, fine-tuning e `/v1/agents` sono tutti segnati come *non*
  idonei alla ZDR. Conservano i dati finché non vengono eliminati. Gli oggetti Assistants vengono
  rimossi **30 giorni dopo** l'eliminazione, e conservati **a tempo indeterminato** se non li
  elimini mai.
- **Immagini e file segnalati vengono conservati.** Ogni immagine e file in ingresso viene
  scansionato per CSAM, e un riscontro positivo viene conservato per revisione manuale *anche con
  la ZDR*.
- **Parte dello stato è temporanea.** Il prompt caching può tenere tensori KV cifrati su
  archiviazione locale alla GPU per fino a 24 ore. Le risposte in modalità background vengono
  scritte su disco per circa 10 minuti perché tu possa recuperarle. I container ospitati (code
  interpreter, hosted shell, hosted skills) scrivono su archiviazione effimera finché sono attivi.
- **Le impostazioni di progetto possono escludersi.** Un progetto può essere impostato su **None**,
  che disattiva il controllo a livello di organizzazione per quel progetto. Verifica le
  impostazioni dei progetti, non solo quelle dell'organizzazione.

OpenAI si riserva inoltre il diritto di rendere specifici modelli non idonei alla ZDR per specifici
clienti, con preavviso scritto. Questo si chiama «Safety Retention» o «Private Retention with
Private Safety Processing», a seconda della configurazione. La ZDR su un modello oggi non
garantisce la ZDR su ogni modello.

## Google Vertex: funzioni che memorizzano per impostazione predefinita

La pagina di Google su Vertex e ZDR è in gran parte un elenco di cose da disattivare o evitare.

- **Grounding with Google Search** memorizza query derivate e contesto per fino a **3 giorni**, e
  Google dice che non c'è modo di disattivarlo. L'alternativa che raccomanda per la ZDR è Web
  Grounding for Enterprise.
- **Grounding with Google Maps** memorizza prompt, contesto e output per **30 giorni**, sempre senza
  opt-out.
- **L'implicit caching è attivo per impostazione predefinita e ha due livelli.** La cache in memoria
  conserva i dati per fino a 24 ore. La **cache durevole** riversa i dati KV derivati su
  archiviazione cifrata **a riposo** quando la memoria si riempie, ed è anch'essa eliminata entro 24
  ore. Se la tua politica vieta i dati a riposo, disattiva la cache durevole per progetto, oppure
  disattiva del tutto la cache.
- **La ripresa della sessione** per la Live API conserva i dati di sessione per fino a 24 ore se
  abilitata. È disattivata per impostazione predefinita.
- **Il logging di richieste e risposte** su BigQuery è disattivato per impostazione predefinita.
  Attivarlo memorizza dati, per scelta progettuale.

I modelli partner su Vertex seguono le regole del proprio provider, e le regole non si trasferiscono:

- **I modelli Claude Opus 5.6, Fable e Mythos** sono designati Advanced AI. Google registra i loro
  prompt e le loro risposte per fino a **30 giorni** per impostazione predefinita. Ottenere la ZDR
  per Fable e Mythos su Vertex significa iscrivere il **progetto Google Cloud** a EFS di Anthropic.
  Google ti dice di contattare il tuo referente di account per Opus 5.6.
- **I modelli di punta di OpenAI su Vertex** sono anch'essi registrati per 30 giorni per impostazione
  predefinita. Google è esplicita: **impostare `store: false` non abilita la ZDR lì**. La ZDR deve
  essere approvata per ogni progetto.

<Callout type="warning" title="Stesso modello, piattaforma diversa, conservazione diversa">
Spostare un carico di lavoro dall'API diretta di un provider allo stesso modello su un marketplace
cloud (o viceversa) è un cambio di conservazione dei dati. Ricontrolla la conservazione come parte
della migrazione, non dopo.
</Callout>

## OpenRouter: livelli, impostazioni predefinite e Verified ZDR

Un router aggiunge un livello: la decisione di instradamento è il punto in cui la ZDR viene fatta
rispettare. OpenRouter etichetta ogni endpoint con una di queste politiche sui dati:

| Livello | Significato |
| --- | --- |
| **Retention and Training** | Può essere memorizzato e usato per l'addestramento secondo la politica del provider |
| **Provisional** | Provider nuovo o non verificato. Non trattato come ZDR, e disattivato salvo opt-in |
| **Safety Retention** | Può conservare prompt e risposte, *segnalati o meno*, solo per la prevenzione degli abusi. Mai usati per l'addestramento |
| **Standard ZDR** | Il provider ha attestato la non conservazione. OpenRouter lo verifica di continuo con canary e fingerprinting |
| **Verified ZDR** | Standard ZDR più un **audit indipendente trimestrale** (o, per i grandi cloud e i laboratori diretti, una valutazione di sicurezza del fornitore superata con Stripe) |

Se OpenRouter non riesce a stabilire una politica chiara per un endpoint, assume che l'endpoint
**conservi e addestri**.

### L'impostazione predefinita che sorprende

Quando imponi la ZDR, tramite le impostazioni di privacy, un guardrail o `provider.zdr: true` su una
richiesta, scegli anche se gli endpoint **Safety Retention** contino. Se non scegli mai, **gli
account self-serve consentono Safety Retention**, e solo gli account enterprise usano per default
solo la ZDR. Quindi su un account self-serve, `zdr: true` può comunque instradare a un endpoint a
cui è consentito conservare i tuoi prompt. Conta soprattutto per Google: dal **18 ottobre 2026**
Google richiede Safety Retention per i suoi modelli su Vertex, conservando i prompt segnalati dal
classificatore per fino a 90 giorni. Questo significa che **solo ZDR** rende non disponibili la
maggior parte dei modelli Google.

<Steps items={[
  {title: "Scegli esplicitamente solo ZDR", body: "Nelle impostazioni di privacy di OpenRouter, imposta la scelta Safety Retention su ZDR only per entrambi i gruppi (Google e All other models). Sui guardrail i campi sono allow_safety_retention_google e allow_safety_retention_other. Un guardrail può essere solo più restrittivo dell'account."},
  {title: "Imponi per gruppo di modelli se serve", body: "La ZDR di account e guardrail può essere impostata per gruppo (Anthropic, OpenAI, Google, SpaceXSI, all other) con i campi enforce_zdr_*. Il campo legacy enforce_zdr è deprecato."},
  {title: "Usa il flag della richiesta come soglia minima", body: "provider.zdr: true è un OR con le impostazioni di account e guardrail. Può attivare la ZDR per una singola richiesta ma non può mai disattivare un'imposizione stabilita a livello superiore."},
  {title: "Ricorda che gli strumenti sono fuori dall'instradamento", body: "L'imposizione della ZDR vale solo per l'instradamento dell'inferenza. Plugin e strumenti server come la web search possono girare su servizi di terze parti con la propria conservazione. Con la ZDR imposta, il motore Firecrawl viene rifiutato."},
  {title: "Attiva Verified ZDR per i dati regolamentati", body: "Verified ZDR limita l'instradamento agli endpoint con un badge di audit o di valutazione del fornitore (127 modelli il primo giorno). Aspettati un insieme di modelli più ristretto."}
]} />

<PromptCard title="Soglia minima ZDR per richiesta su OpenRouter">{`{
  "model": "<provider>/<model-slug>",
  "messages": [{ "role": "user", "content": "..." }],
  "provider": { "zdr": true }
}`}</PromptCard>

### Che cosa verifica davvero l'audit Verified ZDR

La struttura dell'audit è la parte più utile da prendere in prestito, anche se non usi mai
OpenRouter. Parte da un'osservazione scomoda: un provider può attestare la ZDR **in buona fede e
conservare comunque dati per errore**, a causa di un log di accesso lasciato attivo, di una
modalità di debug, di un crash dump, di una cache senza scadenza o di un mirroring del traffico.
Quindi l'auditor:

- traccia ogni richiesta dall'edge attraverso load balancer, gateway e proxy fino al motore di
  inferenza, e registra dove il contenuto è visibile in chiaro;
- esamina il codice sorgente per ogni via con cui contenuto o **dati derivati** potrebbero uscire
  dalla memoria, inclusi log, tracker di eccezioni, core dump, etichette di metriche, code, e hash,
  embedding o conteggi di token riconducibili al contenuto;
- confronta la configurazione distribuita con il codice tramite accesso cloud in sola lettura,
  inclusi conservazione dei log, regole del ciclo di vita dell'archiviazione, swap e snapshot della
  memoria;
- dove concordato, invia **valori canary** attraverso il sistema e li cerca in seguito.

I provider pagano direttamente l'auditor, quindi lo stato non può essere comprato da OpenRouter.
Gli auditor devono dichiarare qualsiasi rapporto a pagamento con il provider nei 24 mesi
precedenti, e il report completo va a OpenRouter nello stesso momento in cui va al provider.
**Modal** è il primo provider ad aver percorso la via dell'audit.

Due avvertenze. Primo, un audit è un'istantanea, ed è per questo che si ripete ogni trimestre ed è
sostenuto da test canary continui. Secondo, le definizioni restano diverse. OpenRouter non considera
conservazione il prompt caching in memoria, mentre la cache *durevole* di Google scrive dati KV
derivati a riposo. Se un endpoint con cache soddisfi *la tua* definizione è una domanda da porre a
quel provider, non qualcosa da dedurre da un badge. (Quest'ultimo punto è una nostra inferenza dal
confronto dei due documenti.)

## Un audit ZDR di cinque minuti per il tuo stack

<PromptCard title="Prompt di audit: mappa la mia reale conservazione dei dati">{`You are auditing the data retention of an AI integration. For each call site in this codebase:
1. Name the provider, the platform (direct API, Bedrock, Vertex, Foundry, OpenRouter) and the endpoint.
2. List every feature used on that call: batch, files, code execution / hosted containers,
   server-side conversation state, MCP connector, web search or fetch (and the tool version),
   structured outputs, background mode, grounding, caching settings.
3. Flag any feature that is NOT eligible for zero data retention on that platform, and any
   sensitive values placed in JSON schemas.
4. Flag places where the same model is reached through two platforms with different retention.
Output a table: call site | platform | feature | ZDR eligible? | what is kept | fix.
Do not assume a 200 OK means the feature is covered.`}</PromptCard>

<Quiz questions={[
  {
    q: "La tua organizzazione Anthropic ha la ZDR legacy. Uno sviluppatore aggiunge la Batch API per ridurre i costi, e ogni richiesta riesce. Che cosa è successo ai dati?",
    options: ["L'API avrebbe rifiutato i batch in regime di ZDR, quindi non è cambiato nulla", "Il batch è fuori dalla ZDR: quei job seguono la politica di conservazione batch di 29 giorni", "Il batch eredita la ZDR perché usa il formato Messages", "Vengono conservati solo i metadati"],
    answer: 1,
    explain: "Anthropic segna la Batch API come non idonea alla ZDR (conservazione di 29 giorni) e avverte di non fare affidamento sull'API per bloccare le funzioni non idonee. Una richiesta riuscita non è prova di copertura."
  },
  {
    q: "Sei passato a web_search_20260209 su un'organizzazione ZDR. Che cosa ti serve per restare idoneo alla ZDR?",
    options: ["Niente, la web search è sempre idonea", "Impostare \"allowed_callers\": [\"direct\"] sullo strumento per disattivare il filtraggio dinamico", "Passare alla Batch API", "Abilitare HIPAA readiness"],
    answer: 1,
    explain: "Le versioni 20260209 e successive di web search e web fetch non sono idonee alla ZDR per impostazione predefinita a causa del filtraggio dinamico. allowed_callers: [\"direct\"] lo disattiva."
  },
  {
    q: "Su un account OpenRouter self-serve invii provider.zdr: true e non hai mai cambiato l'impostazione Safety Retention. Quali endpoint possono servire la richiesta?",
    options: ["Solo endpoint Verified ZDR", "Solo endpoint ZDR", "Endpoint ZDR più endpoint Safety Retention", "Qualsiasi endpoint che non addestri"],
    answer: 2,
    explain: "Se non scegli mai, gli account self-serve consentono Safety Retention, mentre gli account enterprise usano per default solo la ZDR. Scegli esplicitamente solo ZDR per escluderli."
  },
  {
    q: "Chiami un modello di punta di OpenAI tramite Vertex e imposti store: false. È ZDR?",
    options: ["Sì, store: false è l'interruttore della ZDR", "Solo se la tua organizzazione OpenAI diretta ha la ZDR", "No: Google dice che store: false non abilita la ZDR lì, e la ZDR deve essere approvata per ogni progetto Google Cloud", "Sì, perché Google non registra mai i modelli partner"],
    answer: 2,
    explain: "I modelli Advanced AI su Vertex vengono registrati fino a 30 giorni per impostazione predefinita. Le approvazioni ZDR sull'API diretta non si trasferiscono, e store: false non cambia le cose."
  },
  {
    q: "Quale funzione di Vertex memorizza dati senza modo di disattivare la memorizzazione?",
    options: ["L'implicit caching in memoria", "Grounding with Google Search (query derivate fino a 3 giorni)", "La ripresa della sessione", "Il logging di richieste e risposte"],
    answer: 1,
    explain: "Google dice che i log del grounding con Search non si possono disattivare, e indica Web Grounding for Enterprise per la ZDR. La cache si può disattivare, mentre la ripresa della sessione e il logging di richieste e risposte sono disattivati per impostazione predefinita."
  }
]} />

<Flashcards title="Vocabolario ZDR" cards={[
  {front: "Modified Abuse Monitoring (OpenAI)", back: "Tiene il tuo contenuto fuori dai log degli abusi su tutti gli endpoint mentre l'intera piattaforma continua a funzionare. A differenza della ZDR, non forza store=false."},
  {front: "Safety Retention (OpenRouter)", back: "Prompt e risposte possono essere conservati, segnalati o meno, solo per la prevenzione degli abusi e mai per l'addestramento. Consentito con zdr=true sugli account self-serve a meno che tu scelga solo ZDR."},
  {front: "Verified ZDR", back: "Livello OpenRouter dal 21 dic 2026: Standard ZDR più un audit indipendente trimestrale di codice e infrastruttura (o una valutazione del fornitore con Stripe per grandi cloud e laboratori)."},
  {front: "EFS ZDR (Anthropic)", back: "Enterprise Frontier Safeguards: Anthropic non memorizza i dati, e i dati di sicurezza sigillati vanno in uno spazio di archiviazione del cliente. Via per usare alcuni Covered Models senza conservazione da parte di Anthropic. Beta."},
  {front: "Covered Models", back: "Modelli Anthropic che richiedono 30 giorni di conservazione a meno che l'organizzazione abbia i requisiti per la ZDR: Fable e Mythos 5.x e Opus 5.6."},
  {front: "Durable caching (Vertex)", back: "Livello di cache implicita che scrive dati KV derivati a riposo quando la memoria si riempie, eliminati entro 24h. Attivo per impostazione predefinita, disattivabile per progetto."}
]} />

<Callout type="takeaways" items={[
  "La ZDR vale per singola funzione, per organizzazione o progetto e per piattaforma. La chiamata di inferenza di base è coperta, le funzioni con stato in generale no, e non restituiscono un errore",
  "Su Anthropic, controlla la versione dello strumento: gli strumenti web search e fetch 20260209 richiedono allowed_callers: [\"direct\"] per restare sotto la ZDR. Tieni i valori sensibili fuori dagli schemi JSON",
  "Su OpenAI, la ZDR forza store=false, ma restano gli endpoint con stato, le immagini segnalate e lo stato di breve durata di background o cache",
  "Su Vertex, il grounding con Search e Maps memorizza dati senza opt-out, e la cache durevole scrive a riposo per impostazione predefinita. La ZDR dell'API diretta non si trasferisce",
  "Su OpenRouter, scegli esplicitamente solo ZDR. Verified ZDR è il primo audit pubblico e ripetuto che verifica se una promessa di ZDR corrisponde a come si comportano i sistemi",
]} />

## Fonti e approfondimenti

- [Anthropic — API and data retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention): ZDR legacy, EFS ZDR, HIPAA readiness, la tabella di idoneità delle funzioni, i Covered Models e l'eccezione del filtraggio dinamico di web search e fetch
- [Anthropic — Enterprise Frontier Safeguards overview](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview): archiviazione di proprietà del cliente dei dati di sicurezza sigillati
- [OpenAI — Data controls in the OpenAI platform](https://developers.openai.com/api/docs/guides/your-data): ZDR contro Modified Abuse Monitoring, la tabella di conservazione per endpoint, l'eccezione CSAM per le immagini, lo stato di background mode e caching
- [Google Cloud — Vertex AI and zero data retention](https://cloud.google.com/vertex-ai/generative-ai/docs/vertex-ai-zero-data-retention): archiviazione del grounding, controlli di implicit e durable caching, ZDR dei modelli partner per Claude e OpenAI
- [OpenRouter — Zero Data Retention docs](https://openrouter.ai/docs/guides/features/zdr): livelli di politica sui dati, impostazioni predefinite di Safety Retention, imposizione per gruppo di modelli e per richiesta, posizione sul caching, BYOK ed endpoint privati
- [OpenRouter — Introducing Verified ZDR (21 Dec 2026)](https://openrouter.ai/blog/announcements/verified-zdr/): il programma di audit, la definizione di ZDR contro cui testano gli auditor e i percorsi di qualificazione

## Avanti

- [Chi legge le tue chat con l'AI: revisione di sicurezza ed escalation](/docs/security/who-reads-your-ai-chats-safety-review-escalation): l'altra metà della ZDR, dove vanno i contenuti segnalati e perché la classificazione continua a funzionare
- [Gateway AI: LiteLLM, OpenRouter, Portkey, Vercel](/docs/models/ai-gateways-litellm-openrouter-portkey): dove si colloca l'imposizione della ZDR a livello di instradamento in uno stack multi-provider
- [Stato della conversazione lato server tra i provider](/docs/models/server-side-conversation-state): le funzioni con stato, che sono il modo più comune di uscire dalla ZDR

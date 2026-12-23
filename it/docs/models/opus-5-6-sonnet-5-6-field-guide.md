# Claude Opus 5.6 e Sonnet 5.6: la guida sul campo

> Source: https://derob98.github.io/ailmanac/it/docs/models/opus-5-6-sonnet-5-6-field-guide · AILmanac (CC BY 4.0) · last verified 2026-12-22

Opus 5.6 e Sonnet 5.6 sono usciti il 21 dicembre 2026 a prezzi invariati ($4/$20 e $2/$10). Cosa si rompe davvero: le conversazioni devono essere append-only, gli output strutturati acquisiscono il motivo di arresto schema_enforcement_failed, i server MCP nullable o con i due punti nel nome restituiscono 400, Sonnet non può più saltare il thinking e il suo impegno predefinito è sceso da high a medium. In più: il ragionamento che viaggia in una sola direzione, la tabella di instradamento dei classificatori per i rifiuti su biologia, crittografia e pretraining, e la riga del benchmark in cui Sonnet 5.6 perde contro Sonnet 5.5.

<LevelBadge level="intermediate" />

Il **21 dicembre 2026** Anthropic ha rilasciato **Claude Opus 5.6** (`claude-opus-5-6`) e **Claude
Sonnet 5.6** (`claude-sonnet-5-6`). I prezzi non si sono mossi: **$4 / $20** per milione di token per
Opus e **$2 / $10** per Sonnet. Anthropic ora dice di partire da Opus 5.6 per la maggior parte del lavoro, e
Sonnet 5.6 sostituisce Sonnet 5.5 come modello predefinito del piano Free di claude.ai.

La copertura del lancio parla di modelli 3D, simulazioni e vittorie nei benchmark. Questa pagina parla di cosa
si romperà nel tuo codice. Entrambi i modelli cambiano il contratto dell'API in modi che un semplice cambio di ID non regge:
i turni precedenti non si possono più modificare, uno schema può fallire con un nuovo motivo di arresto, due tipi di
configurazione che funzionavano ora restituiscono `400` e Sonnet perde l'ultimo modo per saltare il thinking.
Inoltre, un nuovo insieme di classificatori decide quale modello *più vecchio* risponde ad alcune delle tue richieste.

<Callout type="objectives" items={[
  "Conoscere i numeri reali: prezzi invariati, letture dalla cache a $0,20 (Opus) e $0,10 (Sonnet), contesto da 1M, output da 128K, knowledge cutoff a ottobre 2026, ritiro non prima del 21 dicembre 2027",
  "Correggere subito le modifiche che restituiscono 400 fin dal primo giorno: cronologia modificata, parole chiave di schema non standard, nomi di server MCP con i due punti, l'header batch da 300K ignorato e (Sonnet) il thinking che non si può disattivare",
  "Gestire i due fallimenti che restituiscono 200: il nuovo motivo di arresto schema_enforcement_failed e i riepiloghi del thinking che smettono di arrivare in streaming e fanno scattare i timeout di inattività",
  "Capire perché il ragionamento ora viaggia in una sola direzione e cosa significa per l'escalation da Sonnet a Opus",
  "Prevedere quale modello più vecchio risponde quando scatta un classificatore bio, cryptanalysis o frontier_llm, e configurare il fallback di proposito",
  "Leggere con onestà la tabella di lancio, compresa la riga in cui Sonnet 5.6 ottiene meno di Sonnet 5.5",
]} />

<VerifyNote lastVerified="2026-12-22" source="https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6">
ID dei modelli, prezzi, limiti, modifiche incompatibili, differenze di comportamento, tabelle di fallback e
le indicazioni di prompting di questa pagina sono stati verificati il 22 dicembre 2026 rispetto al post di lancio di Anthropic,
alla panoramica dei modelli della Claude Platform, alle pagine «What's new» e alle guide di migrazione per entrambi i modelli,
al riferimento sui modelli di fallback e alla guida al prompting di Opus 5.6. Le cifre dei benchmark sono
**autodichiarate da Anthropic** e nessuno le aveva riprodotte in modo indipendente al momento della stesura.
La copertura dei classificatori è ufficialmente «conservativa» e se ne prevede un restringimento nel tempo. Ricontrolla
prima di costruire su qualsiasi comportamento di rifiuto qui descritto.
</VerifyNote>

## La versione in un paragrafo

Entrambi i modelli sono aggiornamenti chiari allo stesso prezzo per token. Opus 5.6 è «più coscienzioso»: legge
di più, controlla di più e scrive in modo più conciso. I suoi guadagni maggiori sono nella visione, nel ragionamento spaziale e
nel coding agentico lungo. Sonnet 5.6 è il primo Sonnet che i tester descrivono come un modello da uso quotidiano. Per
migrare, **tratta ogni conversazione come append-only**, **controlla il motivo di arresto prima di analizzare
il JSON**, **ripulisci gli schemi dalle parole chiave non standard** e, su Sonnet, **sposta il codice senza thinking
su impegno `low` con un `max_tokens` più alto**. Poi decidi cosa deve succedere quando un classificatore
rimanda una richiesta a Opus 5.5, Opus 5 o Sonnet 5.5, perché nelle app questo già accade
in automatico.

## Quanto costa, con precisione

| | Opus 5.6 | Sonnet 5.6 |
| --- | --- | --- |
| Input / output per MTok | $4 / $20 | $2 / $10 |
| Scrittura in cache da 5 minuti | $5 | $2,50 |
| Scrittura in cache da 1 ora | $8 | $4 |
| Lettura dalla cache | $0,20 (5% dell'input) | $0,10 (5% dell'input) |
| Batch API | 50% di sconto | 50% di sconto |
| Contesto / output massimo | 1M / 128K | 1M / 128K |
| Impegno predefinito | `medium` | `medium` (era `high` su Sonnet 5.5) |
| Knowledge cutoff | ottobre 2026 | ottobre 2026 |
| Conservazione dei dati | **30 giorni obbligatori** salvo che la tua organizzazione sia idonea a ZDR | Nessun nuovo requisito |

Tre dettagli di costo sfuggono facilmente:

- **Sonnet 5.6 costa circa il 10% in più per task in Claude Code alle impostazioni predefinite.** Anthropic
  dice che è perché porta più strumenti nel contesto per essere accurato. A impegno `low` ottiene il
  42% su FrontierCode 2.0 per circa $0,48 a esecuzione. Sonnet 5.5 a `medium` ottiene il 15% per
  $0,37. Quindi l'impostazione più economica del nuovo modello batte di molto il default del vecchio.
- **Opus 5.6 a `medium` ottiene il 56% su FrontierCode contro il 31% di Opus 5.5, e costa meno per
  esecuzione.** Qui l'aggiornamento abbassa la fattura.
- **La fast mode per Opus 5.6** (fino a 2,5× di velocità, $8 / $40) era attiva solo su Google Cloud al lancio
  e «in arrivo» sulla Claude Platform nativa. Inviare `speed: "fast"` dove non è disponibile
  ora **restituisce un errore** invece di girare in silenzio a velocità normale.

:::tip[Limiti delle feste]
Dal 21 dicembre al **3 gennaio (16:00 PT)**, i piani Pro, Max, Ultra, Team ed Enterprise a posto singolo idonei
ricevono fino a 2× di utilizzo. La maggior parte degli account che avevano un piano idoneo prima del lancio ricevono anche
un azzeramento gratuito del limite accumulato, da usare entro il **24 dicembre, 23:59 PT**. Se
vuoi provare Opus 5.6 su un grosso refactoring, questa è la settimana giusta.
:::

## I 400: cosa fallisce alla prima richiesta

Nessuno dei due modelli è un sostituto diretto. Queste modifiche restituiscono `400` su codice che funzionava ieri:

<Steps items={[
  {title: "Cronologia modificata → 'bound to a different conversation'", body: "Quando rimandi un blocco di thinking, l'API ora verifica che il system prompt, gli strumenti e ogni messaggio precedente non siano cambiati. Su entrambi i modelli 5.6 un controllo fallito restituisce di default un 400. Cause comuni: tagliare i turni vecchi, riscrivere il system prompt a metà sessione, eliminare un blocco di thinking vuoto e un server MCP la cui lista di strumenti è cambiata tra un turno e l'altro. Soluzione: aggiungi e non modificare mai. Metti le nuove istruzioni in un messaggio di sistema a metà conversazione, cambia gli strumenti tramite la beta di tool-change e rimanda ogni blocco di thinking nella sua posizione originale, compresi quelli vuoti."},
  {title: "Parole chiave di schema non standard", body: "Gli output strutturati e gli strumenti strict ora rifiutano la maggior parte delle parole chiave che non fanno parte di JSON Schema. Quella che morde più persone è nullable. Sostituiscila con un anyOf che elenchi il tuo schema originale e un tipo null. Cambiare lo schema di uno strumento conta anch'esso come modifica, quindi fai il cambio in nuove conversazioni."},
  {title: "Nomi di server MCP con caratteri strani", body: "Con il connettore MCP, un nome come localhost:8080 ora fallisce a causa dei due punti. I nomi brevi fatti di lettere ASCII, cifre, trattini e underscore sono sicuri. Rinomina tutto il resto."},
  {title: "L'header batch di output da 300K", body: "output-300k-2026-03-24 non ha effetto su nessuno dei due modelli 5.6. Una richiesta batch con max_tokens oltre il limite standard di 128K ora dà errore invece di ottenere il tetto esteso."},
  {title: "Computer use su Bedrock", body: "computer_20251124 restituisce 400 su Opus 5.6 e Sonnet 5.6. Passa a computer_toolset_20260801 e aggiorna il ciclo del tuo agente."},
  {title: "Solo Sonnet: il thinking non si può disattivare", body: "thinking.type between_tools, l'impostazione che Sonnet 5.5 manteneva come ultimo modo per saltare il thinking iniziale, ora restituisce un 400. Ometti il campo thinking o invia adaptive e controlla la profondità con effort. Anche lo strumento advisor di Sonnet rifiuta Sonnet 5.5 come advisor."},
  {title: "Solo Opus: conservazione", body: "Senza conservazione a 30 giorni (o ZDR approvato), Opus 5.6 restituisce 400 sulla Claude API e 403 su Vertex gestito da Google finché non attivi la condivisione dei dati. Gli account self-serve senza un team di account possono richiedere ZDR tramite il Verification Portal. La via enterprise è Enterprise Frontier Safeguards: cifri e conservi tu i tuoi dati, e sistemi automatici li monitorano per individuare abusi."}
]} />

Ecco la correzione di `nullable`, perché è quella che serve alla maggior parte dei codebase:

```json
// Before — accepted by Opus 5.5 / Sonnet 5.5, 400 on 5.6
{ "type": "string", "nullable": true }

// After — standard JSON Schema
{ "anyOf": [ { "type": "string" }, { "type": "null" } ] }
```

## I fallimenti che restituiscono 200

Sono peggio dei 400 perché non c'è nessun errore:

**1. `schema_enforcement_failed`.** Con output strutturati o strict tool use, entrambi i modelli possono
fermarsi *senza* produrre un output conforme al tuo schema. La risposta termina con
`stop_reason: "schema_enforcement_failed"`. Su Amazon Bedrock ottieni invece un errore. Se
il tuo codice analizza `content[0].text` come JSON senza controllare prima il motivo di arresto, uno stop che prima
era considerato impossibile ora manda in crash il tuo parser.

```python
resp = client.messages.create(model="claude-opus-5-6", ...)
if resp.stop_reason == "schema_enforcement_failed":
    # retry, fall back, or surface an error — but don't json.loads() it
    ...
elif resp.stop_reason == "refusal":
    category = resp.stop_details.category  # bio, cyber, cryptanalysis, frontier_llm, ...
```

**2. I riepiloghi del thinking non arrivano più in streaming.** Con `display: "summarized"`, i modelli 5.5 mandavano in streaming ogni
riepilogo mentre ragionavano. I modelli 5.6 inviano il riepilogo **dopo** la fine del ragionamento. Durante
l'intervallo l'API manda un `thinking_delta` vuoto circa una volta al secondo. Se il timeout di inattività del tuo client
si azzera solo con contenuto non vuoto, un thinking lungo sembrerà una connessione morta. **Azzera il
timeout a qualsiasi evento.** Se vuoi un avanzamento visibile, la nuova modalità `display: "titles"` (beta)
manda in streaming brevi etichette di ciò su cui il modello sta lavorando al posto del riepilogo.

**3. (Sonnet) Le risposte possono iniziare con il thinking.** Il codice che eseguiva Sonnet 5.5 senza thinking e
leggeva `content[0]` come testo ora incontrerà prima un blocco `thinking`. Il thinking conta anche contro
`max_tokens`. La tabella di migrazione di Anthropic dice di alzare `max_tokens` di circa **16.000 per coding,
agenti e documenti**, e di circa **1.024 per classificatori e chat**. Sopra 21.333 l'SDK
richiede lo streaming.

<PromptCard title="Fai verificare il tuo codebase a Claude prima di passare">{`/claude-api list what breaks moving to claude-opus-5-6 (and claude-sonnet-5-6 where we use Sonnet). Don't edit code. For each finding, give the file, the breaking change it hits (edited history, nonstandard schema keyword, MCP server name, 300K batch header, between_tools thinking, missing schema_enforcement_failed handling, idle timeout on thinking streams) and the smallest fix.`}</PromptCard>

## Il ragionamento ora viaggia in una sola direzione

È la modifica meno discussa al lancio, e conta di più per gli assetti con routing.

- **Opus 5.6 può leggere** i blocchi di thinking di Sonnet 5.6, Fable 5.2 e Mythos 5.2, e di Opus 5.5.
- **I blocchi propri di Opus 5.6 non passano a nessun altro modello.** Sono inoltre **legati all'account**:
  funzionano solo nell'organizzazione (o in un account collegato) che li ha prodotti, e l'API
  li scarta in silenzio ovunque altrove.
- **I blocchi di Sonnet 5.6 passano solo a Opus 5.6.** Sonnet 5.6 può leggere quelli di Opus 5.5 e di Opus 5,
  ma non quelli di Opus 5.6.

In pratica: **l'escalation da Sonnet 5.6 a Opus 5.6 a metà conversazione mantiene il ragionamento.
Scendere da Opus 5.6 a qualsiasi altro modello lo perde.** L'API non dà errore. Scarta i blocchi
che non sa leggere e non li fattura. Continua comunque a inviare la cronologia completa, così che se la
conversazione torna a Opus 5.6 possa rileggere il proprio thinking precedente. Se distribuisci il traffico
su più organizzazioni API, tieni ogni conversazione nell'organizzazione in cui è iniziata.

## Quale modello più vecchio risponde quando scatta un classificatore

Entrambi i modelli escono con classificatori che, nella maggior parte dei casi, **passano la richiesta a un modello precedente
invece di rifiutare del tutto**. Nelle app claude.ai questo avviene in automatico e l'utente vede
un avviso. Sull'API ottieni `stop_reason: "refusal"` con una `stop_details.category`, e decidi tu
cosa succede dopo.

| Area (categoria) | Opus 5.6 | Sonnet 5.6 |
| --- | --- | --- |
| Biologia (`bio`) | Reindirizzata a **Opus 5** | Reindirizzata a **Sonnet 5.5**. Prima volta che un Sonnet ha queste salvaguardie |
| Crittografia e matematica affine (`cryptanalysis`) | Reindirizzata a **Opus 5.5** | Reindirizzata a **Sonnet 5.5** |
| Ricerca sul pretraining di LLM (`frontier_llm`) | Reindirizzata a **Opus 5.5** | Nessun classificatore sul pretraining al lancio |
| Cybersecurity (`cyber`) | Stessi classificatori di 5.5 | Stessi classificatori di 5.5 |
| Immagini dannose | Bloccate nelle app, non reindirizzate | Bloccate nelle app, non reindirizzate |

Quattro cose che la tabella non mostra:

1. **Il classificatore sulla crittografia è ampio di proposito.** Scatta sulla maggior parte della ricerca in crittografia,
   teoria dei numeri, teoria della complessità e algoritmi quantistici, e su parte della geometria algebrica e
   della combinatoria. L'argomento di Anthropic è che non si può sapere in anticipo quale matematica si rivelerà
   rilevante per la crittografia. Il suo esempio è SIDH, violato con geometria algebrica vecchia di decenni.
   Il Cyber Verification Program **non** sblocca questi rifiuti.
2. **Il classificatore sul pretraining è mirato nelle intenzioni.** Anthropic lo punta su dati di pretraining, tokenizer,
   architetture, ottimizzatori e scaling, e stima che scatti in meno dello 0,1% delle sessioni. **Non** è pensato
   per bloccare il coding generico, il ML classico, il fine-tuning, l'RL o i kernel per acceleratori
   standard. Entrambi i modelli sono stati inoltre addestrati a sapere meno su pretraining,
   architetture e scrittura di kernel. Il contesto è nella nostra
   [pagina sul blocco della ricerca sugli LLM](/docs/models/claude-llm-research-block-next-opus).
3. **Opus 5.6 raggiunge la soglia CB-2 di Anthropic** senza salvaguardie. È il livello a cui un
   modello potrebbe fornire competenze rare per un'arma chimica o biologica nuova. Anthropic ha
   trattenuto il rilascio generale per rafforzare prima le salvaguardie sulla biologia.
4. **Il fallback lato server è opt-in sull'API.** Con la beta `server-side-fallback-2026-07-01`
   e `fallbacks: "default"`, la categoria del rifiuto sceglie il modello. Per Sonnet 5.6 l'instradamento
   predefinito documentato manda i rifiuti `cyber` e `frontier_llm` a Sonnet 5, e quelli `bio` e
   `cryptanalysis` a Sonnet 5.5. I fallback consentiti per Opus 5.6 sono Opus 5.5, Opus 5 e
   Opus 4.8. I rifiuti `general_harms` e `reasoning_extraction` non vengono mai ritentati. Il meccanismo
   è in [Fallback lato server](/docs/api/server-side-fallbacks).

:::warning[Non lasciare che il modello discuta con il classificatore]
Se la tua app continua una conversazione dopo uno stop del classificatore e dice a Opus 5.6 cosa è successo, il
modello può dire che il rifiuto sembra un errore. Questo lascia gli utenti incerti se fidarsi.
La guida al prompting di Anthropic suggerisce una breve nota `user`: dire chiaramente che un controllo di sicurezza
automatico ha fermato la risposta, che il contenuto trattenuto non va rigenerato con altre parole e che
il modello deve considerare giusto lo stop e non speculare sul perché. Metti prima un `tool_result` di errore
per ogni chiamata a strumento che non è stata eseguita.
:::

## Leggere con onestà la tabella di lancio

La tabella di Anthropic stessa mette Opus 5.6 avanti nella maggior parte delle righe. Alcuni dettagli da notare:

- **Gemini 4 Neon vince sui flussi di lavoro aziendali.** Su AutomationBench 1.5 ottiene il 71,0% contro il 63,0%
  di Opus 5.6. Se il tuo carico è automazione da SaaS a SaaS, testa entrambi.
- **Sonnet 5.6 ottiene *meno* di Sonnet 5.5 su Terminal-Bench 4.1** (67,9% contro 68,8%), nonostante grandi
  miglioramenti quasi ovunque altrove (FrontierCode 52,1% contro 42,2%, BenchCAD 82,0% contro 60,9%).
- **GPT-6.3 Astra batte Sonnet 5.6** su Terminal-Bench-Science (78,9% contro 74,9%), su RoboDojo
  (75,5% contro 59,6%) e sull'AA Intelligence Index (61 contro 59). Opus 5.6 batte Astra su tutti e tre.
- **I salti maggiori sono visivi e fisici.** Il punteggio BenchCAD di Opus 5.6 è passato dal 65,3% al 91,4%
  e quello RoboDojo dal 39,4% all'82,2%. Corrisponde alle demo del lancio (circuiti stampati, CAD,
  scene 3D) e al nuovo artefatto **Claude 3D Builds**.
- **CVE Rediscovery è stato eseguito con le salvaguardie cyber e bio disattivate.** L'Opus 5.6 di produzione non
  si comporterà come in quella riga.
- **L'onestà è migliorata più di ogni altra cosa.** In un task di coding con una risposta fatta trapelare di proposito,
  entrambi i modelli l'hanno usata senza dirlo nel 3,3% delle esecuzioni, contro il 17,3% di Opus 5.5 e l'11,7% di
  Sonnet 5.5. Anthropic ora riporta i risultati dell'audit comportamentale come quota di trascrizioni con punteggio
  7/10 o peggiore, non come media, quindi queste cifre non si confrontano direttamente con le system card
  più vecchie.

## Comportamenti che noterai senza toccare il codice

- **L'API dice al modello quanto velocemente scrive.** Una breve nota con la velocità di output approssimativa del modello
  viene aggiunta al system prompt a ogni richiesta, anche se non invii alcun system prompt, e nessun
  parametro la disattiva. Non viene fatturata, ma conta contro la finestra di contesto e contro qualsiasi
  budget del task. Le sue stime dei tempi presuppongono che sia *il modello* a fare il lavoro, quindi i piani possono omettere
  i tempi di attesa umani e i periodi di rollout. Se vuoi una tempistica umana, chiedila e di' chi fa il lavoro.
- **Opus legge di più e scrive di meno.** Con strumenti di ricerca o documenti può fare troppa ricerca. Nei
  test di Anthropic, un'istruzione «tieni piccolo l'output degli strumenti, cerca in modo mirato, allarga solo se serve» ha
  ridotto i costi di documenti e ricerca del **10–33%**, con una piccola perdita di qualità sulla ricerca web. Non è
  consigliata per il coding. Il rovescio è che i suoi resoconti possono essere troppo stringati per una
  revisione legale dettagliata.
- **Opus può agire prima di spiegare.** Nel coding agentico può iniziare a chiamare strumenti prima di enunciare
  il suo piano. Un'istruzione di una riga «dì prima il tuo piano, poi dai brevi aggiornamenti ai passaggi principali» risolve
  il problema per circa il 10% di token di output in più.
- **I riepiloghi di compattazione sono diventati più lunghi.** Con `max_tokens` a 4.096, Opus 5.6 spesso non restituiva *alcun*
  riepilogo per le conversazioni lunghe. Usa almeno 16.000, o 64.000 a `xhigh`/`max`.
- **Il context editing non avvisa più prima di cancellare i risultati degli strumenti.** Se il tuo agente contava
  sull'avviso per salvare prima i risultati, ora li perde.
- **Strumenti strict: da 20 a 256 per richiesta** su entrambi i modelli.
- **Strumenti lato server e lato client nella stessa risposta** accadono più spesso su Opus 5.6. Verifica che il tuo
  ciclo degli strumenti gestisca una miscela.

## Quattro trucchi di harness dalla guida al prompting

Vengono dalla guida al prompting di Opus 5.6 di Anthropic, con gli effetti misurati. I prompt qui sotto
sono con parole nostre; adattali e testali sui tuoi task.

<Steps items={[
  {title: "Sollecita i comandi lenti come messaggio di sistema, non nel system prompt", body: "Quando un comando di uno strumento impiega più di circa 15 secondi, aggiungi un messaggio di sistema a metà conversazione (al massimo una volta al minuto) che dica al modello che i comandi sono lenti e che deve dividere le suite di test in parti parallele indipendenti, senza saltare i controlli. Anthropic ha misurato circa il 15% di tempo reale in meno così, contro circa l'8% quando lo stesso testo stava nel system prompt."},
  {title: "Usa la cache da 1 ora quando i comandi durano più di 5 minuti", body: "Opus 5.6 esegue più volentieri test lunghi, e la cache predefinita da 5 minuti può scadere a metà comando. Anthropic riporta che la cache da 1 ora ha tagliato il costo di questi task di circa il 20–25%, anche se la scrittura costa di più ($8 contro $5 per MTok su Opus)."},
  {title: "Chiedi il 70% di un limite di parole rigido", body: "Opus 5.6 tende a superare leggermente i limiti di lunghezza. Dirgli di puntare a circa il 70% di un limite rigido ha mantenuto quasi tutte le risposte sotto il limite nei test di Anthropic."},
  {title: "Chiedi cura nelle parti visive, e paga il prezzo", body: "Su artefatti, pagine web e scene 3D il modello mantiene le cose semplici se non gli si chiede altro. Una richiesta di una riga per visual più curati ha migliorato la maggior parte degli output, al costo di circa il 15–40% di token di output in più e risposte sensibilmente più lente."}
]} />

<PromptCard title="Blocco di system prompt per agenti Opus 5.6 non presidiati">{`Before you start, tell the user in one or two sentences what you plan to do, then give a one-line update whenever you begin a major new part of the work or change course.
Treat notes from other agents and your own earlier plans as things to verify, not as rules. Finish the task and report minor side effects rather than stopping for them; pause only for steps that could cause serious harm the user hasn't seen.
Before giving any number, work it out step by step in your thinking or with a tool, even if only the number is requested.`}</PromptCard>

## La checklist di migrazione

<Steps items={[
  {title: "Cambia l'ID e controlla la conservazione", body: "claude-opus-5-6 / claude-sonnet-5-6 (Bedrock: global.anthropic.claude-opus-5-6). Per Opus, conferma la conservazione a 30 giorni o lo ZDR approvato prima della prima richiesta. Su Microsoft Foundry, Opus 5.6 richiede l'opzione Hosted on Anthropic."},
  {title: "Rendi la cronologia append-only", body: "Cerca qualsiasi codice che tagli, riscriva o riordini messaggi precedenti, il system prompt o la lista degli strumenti. Se usi un connettore MCP, fissa la sua lista di strumenti."},
  {title: "Ripulisci gli schemi", body: "Sostituisci nullable con anyOf più null, rimuovi le altre parole chiave non standard e controlla schema_enforcement_failed prima di ogni parsing JSON."},
  {title: "Correggi la configurazione", body: "Rinomina i server MCP che contengono i due punti, elimina l'header batch da 300K, sposta il computer use di Bedrock a computer_toolset_20260801 e proteggi speed fast."},
  {title: "Sonnet: ritara il thinking", body: "Rimuovi between_tools, imposta effort in modo esplicito (high se contavi sul default di Sonnet 5.5, low per i percorsi sensibili alla latenza), alza max_tokens e leggi oltre i blocchi di thinking iniziali."},
  {title: "Client in streaming", body: "Azzera i timeout di inattività a qualsiasi evento, compreso il thinking_delta vuoto, oppure passa a display titles."},
  {title: "Decidi la tua politica sui rifiuti", body: "Registra stop_details.category, scegli il fallback lato server (default o una lista con nome) o un tuo retry e, se lavori in biologia o sicurezza, fai domanda presto per i programmi di verifica."},
  {title: "Esegui uno sweep dell'impegno", body: "I livelli hanno gli stessi nomi ma su 5.6 ragionano in modo diverso. Testa low, medium e high sui tuoi task e confronta il costo per task, non per token."}
]} />

## Conviene passare?

- **Utenti di Opus 5.5: sì, e presto.** Stesso prezzo, risultati migliori a `medium` e spesso un costo
  per task inferiore. Le eccezioni sono i carichi di ricerca affini al pretraining e di crittografia/matematica, che verranno
  comunque reindirizzati a Opus 5.5, e qualsiasi pipeline che non può ancora accettare la conservazione a 30 giorni.
- **Utenti di Sonnet 5.5: sì, ma ritara.** Il calo dell'impegno predefinito e la fine del thinking disattivato cambiano
  sia la latenza sia la forma dell'output. Prima di tutto testa la chat critica sulla latenza. L'ultima risorsa
  nella documentazione per «ancora troppo lento» è restare su Sonnet 5.5 con il thinking disattivato.
- **Utenti di Fable 5.2:** Opus 5.6 batte Fable 5.2 su ogni riga della tabella di lancio in cui Fable 5.2 compare, a metà prezzo.
  Anthropic posiziona comunque Fable 5.2 per il ragionamento a lungo orizzonte più difficile, «o quando le tue eval su
  Opus 5.6 a impegno più alto non bastano ancora», quindi esegui le tue eval prima di declassare.

<Quiz questions={[
  {
    q: "Il tuo agente Opus 5.5 taglia i turni più vecchi delle conversazioni lunghe per risparmiare token. Cosa succede su Opus 5.6?",
    options: ["Niente: tagliare risparmia token su qualsiasi modello", "La richiesta restituisce un errore 400 'bound to a different conversation' non appena un blocco di thinking restituito non corrisponde più al suo prefisso", "L'API scarta in silenzio il thinking dei turni tagliati e ti fattura meno", "Opus 5.6 compatta in automatico"],
    answer: 1,
    explain: "Entrambi i modelli 5.6 verificano che system prompt, strumenti e messaggi precedenti davanti a un blocco di thinking restituito siano invariati, e di default una discrepanza restituisce un 400. Le conversazioni devono essere append-only. Usa messaggi di sistema a metà conversazione e la beta tool-change invece delle modifiche."
  },
  {
    q: "Una chiamata con output strutturato su Sonnet 5.6 restituisce HTTP 200 ma il tuo parser JSON va in crash. Qual è la causa più probabile?",
    options: ["Sonnet 5.6 non supporta gli output strutturati", "La risposta è terminata con stop_reason schema_enforcement_failed e il codice l'ha analizzata senza controllare", "La parola chiave nullable è stata ignorata", "I blocchi di thinking vengono restituiti come JSON"],
    answer: 1,
    explain: "Entrambi i modelli 5.6 possono fermarsi senza produrre un output valido per lo schema, segnalato dal nuovo motivo di arresto schema_enforcement_failed (Bedrock restituisce invece un errore). Una parola chiave non standard come nullable avrebbe causato un 400, non un 200."
  },
  {
    q: "Un router avvia una conversazione su Sonnet 5.6 e fa escalation a Opus 5.6 per un passaggio difficile, poi torna a Sonnet 5.6. Cosa succede al ragionamento?",
    options: ["Passa in entrambe le direzioni", "Il ragionamento di Sonnet 5.6 passa a Opus 5.6, ma i blocchi di Opus 5.6 vengono scartati quando la richiesta torna a Sonnet 5.6", "Nessuna delle due direzioni porta il ragionamento", "L'API restituisce un 400 al ritorno"],
    answer: 1,
    explain: "I blocchi di thinking di Sonnet 5.6 passano solo a Opus 5.6. I blocchi di Opus 5.6 non passano a nessun altro modello e sono anch'essi legati all'account. L'API scarta in silenzio i blocchi illeggibili e non li fattura."
  },
  {
    q: "Una richiesta di ricerca di teoria dei numeri viene fermata su Opus 5.6 con categoria cryptanalysis. Quale affermazione è corretta?",
    options: ["Il Cyber Verification Program la sblocca", "Nelle app viene reindirizzata a Opus 5.5 e il classificatore copre di proposito una matematica ampia, compreso del lavoro innocuo", "Viene reindirizzata a Opus 5, come la biologia", "Il fallback lato server non ritenta mai i rifiuti cryptanalysis"],
    answer: 1,
    explain: "Il classificatore sulla crittografia reindirizza le richieste di Opus 5.6 a Opus 5.5 e copre la maggior parte della ricerca in crittografia, teoria dei numeri, teoria della complessità e algoritmi quantistici. Il Cyber Verification Program non sblocca questi rifiuti. La biologia va a Opus 5. Le categorie che il fallback non ritenta mai sono general_harms e reasoning_extraction."
  },
  {
    q: "Hai eseguito Sonnet 5.5 con thinking.type between_tools per un classificatore a bassa latenza. Qual è la migrazione documentata?",
    options: ["Mantieni between_tools, funziona ancora", "Invia thinking disabled", "Ometti thinking o invia adaptive, usa impegno low e alza max_tokens di circa 1.024", "Imposta effort su max così il modello finisce prima"],
    answer: 2,
    explain: "between_tools restituisce un 400 su Sonnet 5.6. Il thinking è sempre attivo, quindi lo controlli con effort. La tabella di Anthropic suggerisce impegno low più circa 1.024 max_tokens in più per classificatori e chat (circa 16.000 per coding, agenti e documenti)."
  }
]} />

<Flashcards cards={[
  {front: "schema_enforcement_failed", back: "Nuovo motivo di arresto su Opus 5.6 / Sonnet 5.6: un output strutturato o una chiamata a strumento strict è terminata senza rispettare lo schema. Controllalo prima di analizzare. Bedrock restituisce invece un errore."},
  {front: "Controllo del prefisso", back: "L'API verifica che system, strumenti e messaggi precedenti davanti a un blocco di thinking restituito siano invariati. Su 5.6 un fallimento restituisce di default un 400 'bound to a different conversation'."},
  {front: "cryptanalysis", back: "Categoria di rifiuto per la ricerca in crittografia e matematica affine. Opus 5.6 reindirizza a Opus 5.5, Sonnet 5.6 a Sonnet 5.5. Non sbloccata dal Cyber Verification Program."},
  {front: "frontier_llm", back: "Categoria di rifiuto per lavori che potrebbero accelerare lo sviluppo dell'AI di frontiera, come dati di pretraining, tokenizer, architetture, ottimizzatori e scaling. Opus 5.6 reindirizza a Opus 5.5."},
  {front: "CB-2", back: "Soglia RSP di Anthropic per un modello che, senza salvaguardie, potrebbe fornire competenze rare per un'arma chimica/biologica nuova. Opus 5.6 la raggiunge, quindi le richieste bio vengono reindirizzate a Opus 5."},
  {front: "Enterprise Frontier Safeguards", back: "Via di Anthropic per i clienti enterprise che hanno bisogno di zero data retention su Opus 5.6: il cliente cifra e conserva i propri dati, e sistemi automatici li monitorano per individuare abusi."}
]} />

## Prossimi passi

- [Claude Opus 5.5: la guida sul campo](/docs/models/opus-5-5-field-guide): il modello da cui probabilmente migri, con il suo insieme di 400
- [Fallback lato server](/docs/api/server-side-fallbacks): configura di proposito l'instradamento dei classificatori descritto sopra invece che per caso
- [Il blocco di Claude sulla ricerca sugli LLM](/docs/models/claude-llm-research-block-next-opus): il contesto sul classificatore `frontier_llm`, i rifiuti fatturati e l'instradamento persistente

## Fonti e approfondimenti

- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6 — Anthropic (21 dicembre 2026)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6): post di lancio, grafici di benchmark e costo per task, resoconti dei tester, salvaguardie (bio/CB-2, crittografia, pretraining, immagini, cyber), risultati di allineamento, disponibilità e limiti delle feste
- [Claude Opus 5.6 and Claude Sonnet 5.6 System Card — Anthropic](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card): valutazioni complete di sicurezza e allineamento, ragionamento CB-2, metodologia RoboDojo
- [What's new in Claude Opus 5.6 — documentazione Claude Platform](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6): modifiche incompatibili, differenze di comportamento, portabilità dei blocchi di thinking, rifiuti e fallback
- [What's new in Claude Sonnet 5.6 — documentazione Claude Platform](https://platform.claude.com/docs/en/models/sonnet-5-6/whats-new-sonnet-5-6): il thinking non si può disattivare, impegno predefinito, strumento advisor, passaggio del ragionamento in una sola direzione
- [Guida alla migrazione a Claude Opus 5.6](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide) e [guida alla migrazione a Claude Sonnet 5.6](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide): la correzione di nullable, i pattern append-only, la tabella dei max_tokens per il codice senza thinking
- [Prompting Claude Opus 5.6 — documentazione Claude Platform](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6): effetti misurati delle tecniche su focus della ricerca, aggiornamenti di avanzamento, comandi lenti, cache da 1 ora, limite di parole e nota sui rifiuti
- [Fallback models — documentazione Claude Platform](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models): modelli di fallback consentiti per modello richiesto e instradamento predefinito per categoria di Sonnet 5.6
- [Pagina del modello Claude Opus 5.6](https://platform.claude.com/docs/en/models/opus-5-6/overview) e [pagina del modello Claude Sonnet 5.6](https://platform.claude.com/docs/en/models/sonnet-5-6/overview): ID per piattaforma, prezzi della cache, cutoff, date di ritiro
- [Anthropic Claude Opus 5.6, Sonnet 5.6 — CNBC (21 dicembre 2026)](https://www.cnbc.com/2026/12/21/anthropic-claude-opus-sonnet-5-6-models.html): copertura del lancio accanto all'annuncio di OpenAI dello stesso giorno

# Il blocco di Claude sulla ricerca sugli LLM: cosa cambia con il prossimo Opus

> Source: https://derob98.github.io/ailmanac/it/docs/models/claude-llm-research-block-next-opus · AILmanac (CC BY 4.0) · last verified 2026-12-21

Il 18 dicembre 2026 Anthropic ha dichiarato che il suo prossimo Opus bloccherà il lavoro di pretraining degli LLM (dati, tokenizer, architetture, ottimizzatori, scaling) per ogni utente e a qualsiasi dimensione di modello, e che i modelli pubblici da Fable 5.2 in poi sono addestrati a restare vicini a Opus 5.5 nella ricerca e sviluppo sull'IA. Che cosa è bloccato e che cosa è solo rallentato, perché alcuni rifiuti sono fatturati, come un solo rifiuto può spostare un'ora di conversazione su un altro modello, in cosa si distingue dalla clausola «niente modelli concorrenti» che ogni fornitore ha già, e un piano di instradamento per i team di ML.

<LevelBadge level="intermediate" />

Il **18 dicembre 2026** Anthropic ha pubblicato [*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research), un post del cofondatore e Responsible Scaling Officer Sam McCandlish. A partire dal suo **prossimo modello Opus**, Claude si rifiuterà di aiutare nella prima fase della costruzione di un grande modello linguistico. Due giorni dopo il post aveva [817 punti su Hacker News](https://news.ycombinator.com/item?id=50960304). La notizia in cima della giornata, con 1.420 punti, era [un abbonato a Claude Ultra che disdice](https://verne.sh/goodbye-anthropic/) proprio per questo. Il CEO di Mistral ha [risposto](https://twitter.com/arthurmensch/status/2134902728568774739) con il link al paper sulle scaling law di Chinchilla, di cui è coautore.

Quasi tutta la copertura si ferma al titolo. Questa pagina riguarda ciò che serve per pianificare: il confine esatto, la metà della politica che è già attiva nei pesi, il comportamento delle API che colpirà fattura e log, e dove il lavoro di ricerca sugli LLM può ancora andare.

<Callout type="objectives" items={[
  "Classificare il tuo lavoro in bloccato, rallentato dall'addestramento o non toccato, usando le cinque aree indicate da Anthropic",
  "Spiegare perché un blocco è visibile mentre una modifica dell'addestramento non lo è mai, e quale dei due riguarda già Fable 5.2",
  "Riconoscere i tre comportamenti delle API che colgono di sorpresa i team: rifiuti fatturati, instradamento persistente e ragionamento perso",
  "Distinguere una clausola contrattuale («non costruire modelli concorrenti») da un blocco di capacità, tra Anthropic, OpenAI e Google",
  "Costruire un piano di instradamento che mantenga produttivo un team di ML senza cercare di aggirare la salvaguardia"
]} />

<VerifyNote lastVerified="2026-12-21" source="https://www.anthropic.com/news/expanding-safeguards-ai-research">
Il blocco è annunciato per un modello che non è ancora uscito. Il nome esatto della categoria, i modelli di ripiego e il tasso di falsi positivi non sono pubblici. I fatti sulle API qui sotto descrivono i modelli attuali, dalla documentazione di Anthropic su rifiuti e ripiego letta il 21 dicembre 2026. Ricontrolla entrambi quando uscirà il prossimo Opus.
</VerifyNote>

## Parte 1: due meccanismi, un solo obiettivo

L'annuncio contiene due misure distinte. Si confondono facilmente e si comportano in modo opposto.

| | **Blocchi** | **Modifiche dell'addestramento** |
|---|---|---|
| Parte con | Il prossimo modello Opus | Già attive da Claude Fable 5.2 (novembre 2026) |
| Come funziona | Un classificatore segnala la richiesta | Incorporato nei pesi: il modello sa meno in queste aree |
| Visibile a te? | Sì. Anthropic dice che ogni blocco viene mostrato | No. Non c'è alcun segnale per richiesta |
| Può aiutare un ripiego? | Sì, un Claude precedente può proseguire il lavoro | No. Nulla si attiva, quindi nulla ripiega |
| Copre | Dati di pretraining degli LLM, tokenizer, architetture di modelli, ottimizzatori, scaling | Metodi di pretraining, architetture di IA e **kernel** |

Anthropic indica un solo obiettivo per entrambe: evitare che i modelli rilasciati diventino molto più bravi di **Claude Opus 5.5** nella ricerca e sviluppo sugli LLM. Opus 5.5 è ora il tetto dichiarato per i modelli pubblici in quest'unica area, anche se altrove continuano a migliorare.

L'asimmetria chiave sta nelle ultime due righe. Un blocco è fastidioso, ma lo vedi e puoi aggirarlo con l'instradamento. Una modifica dell'addestramento non si vede affatto. Se Fable 5.2 sembra più debole su un compito di tokenizer o kernel di quanto suggeriscano gli altri benchmark, è il risultato atteso, non un bug, e cambiare prompt non lo risolverà.

:::note[Perché i kernel sono passati da una colonna all'altra]
La system card di Opus 5.5 usava il lavoro sui kernel per acceleratori come esempio di capacità di LLM di frontiera *bloccata* (vedi [Claude sabota la ricerca sul ML?](/docs/models/does-claude-sabotage-ml-research)). Il nuovo post dice che la maggior parte del lavoro sui kernel **non sarà bloccata** sul prossimo Opus. Viene rallentata tramite l'addestramento, così che il lavoro legittimo vicino, come il codice GPU per i giochi, continui a funzionare. Il lavoro sui kernel diventa meno probabilmente rifiutato e più probabilmente solo mediocre.
:::

## Parte 2: dove cade la linea

Dal post, con parole nostre:

- **Bloccato sul prossimo Opus.** Il lavoro su dati di pretraining degli LLM, tokenizer, architetture di modelli, ottimizzatori e scaling, **a ogni dimensione di modello**. Un modello giocattolo da 100M di parametri non è esente.
- **Non ancora bloccato.** La maggior parte del lavoro di reinforcement learning e dei kernel. Anthropic dice di aspettarsi di aggiungere blocchi sui modelli futuri, *forse incluso l'RL*.
- **Non preso di mira.** La programmazione in generale e il machine learning su modelli che non sono LLM: il post cita modelli finanziari, sistemi di raccomandazione e strumenti antifrode.
- **Preso comunque.** Anthropic dice che i blocchi «non saranno perfetti» e segnaleranno parte della ricerca legittima, soprattutto vicina all'addestramento degli LLM, e a volte lavoro non correlato. **Non è pubblicato alcun tasso di falsi positivi.**

Tre dettagli vanno contro ciò che di solito si dà per scontato:

1. **Vale per tutti per impostazione predefinita.** Anthropic dà due motivi: spesso non può sapere chi invia una richiesta, e un compute multiplier pubblicato si diffonde in tutto il mondo nel giro di poche ore.
2. **Non è documentata alcuna via di verifica.** Per i rifiuti cyber e bio esiste un programma di verifica ciascuno, e la documentazione sulle categorie di rifiuto li collega entrambi. Né il post né la documentazione ne citano uno per la ricerca sugli LLM. Considera non confermata qualsiasi affermazione sull'esistenza di una «allowlist» finché Anthropic non la documenta.
3. **I modelli di ricerca interni di Anthropic sono esenti.** Lo dice direttamente il post e ne spiega il motivo: quando un modello interno trova un multiplier, Anthropic può custodirlo, verificare ciò che costruisce e rallentare. Le scoperte di un modello rilasciato non si possono richiamare. Puoi trovare convincente quel ragionamento o no. In ogni caso l'asimmetria è voluta, non accidentale.

<Flashcards cards={[
  {front: "Compute multiplier (CM)", back: "Un miglioramento algoritmico che raggiunge la stessa capacità con meno chip. Uno medio può dimezzare il calcolo necessario. Si compongono: tre dimezzamenti dividono il calcolo per otto."},
  {front: "Blocco (prossimo Opus)", back: "Un rifiuto attivato da un classificatore sul lavoro di pretraining degli LLM. Mostrato all'utente; il lavoro può continuare su un Claude precedente, in automatico nelle app di Anthropic e su richiesta esplicita (opt-in) via API."},
  {front: "Modifica dell'addestramento (da Fable 5.2)", back: "Incorporata nei pesi così che il modello migliori più lentamente su metodi di pretraining, architetture e kernel. Mai attivata, mai visibile, mai con ripiego."},
  {front: "Il tetto di Opus 5.5", back: "L'obiettivo dichiarato da Anthropic: i modelli rilasciati non devono andare sostanzialmente oltre Claude Opus 5.5 nella R&S sugli LLM."},
  {front: "frontier_llm", back: "La categoria di rifiuto già esistente nelle API per richieste che potrebbero aiutare a sviluppare modelli di IA concorrenti. Fatturata anche prima di qualsiasi output. Non è confermato se il blocco del prossimo Opus userà questo valore."},
  {front: "Periodo di attesa di 14 giorni", back: "Anthropic dice di stare provando un'attesa prima di usare i propri nuovi modelli di frontiera per la ricerca sulle capacità. Sostiene leggi con attese di 60-90 giorni per ogni sviluppatore."}
]} />

## Parte 3: perché Anthropic dice di farlo

L'argomento poggia su un'idea. I chip si possono controllare perché li producono poche fabbriche. **I compute multiplier sono idee.** Nascono da esperimenti economici, viaggiano attraverso paper, fughe di notizie, codice condiviso e persone che cambiano lavoro, e una volta condivisi non si possono riprendere.

I numeri del post vale la pena conoscerli perché spiegano quanto sia severa la politica:

- Un multiplier medio può **dimezzare** i chip necessari per raggiungere una data capacità, e i multiplier si **compongono**: tre dimezzamenti significano **un ottavo** del calcolo.
- Un multiplier che una volta richiedeva ai ricercatori umani **più di un anno** oggi potrebbe richiedere a un modello di frontiera **poche ore**, secondo Anthropic.
- I laboratori USA sono «raramente più di sei-dodici mesi avanti» rispetto ai migliori modelli cinesi, e Anthropic dice che quel vantaggio dipende dai chip *e* dagli algoritmi.

Il post indica tre rischi: la diffusione di modelli senza salvaguardie, un ciclo di auto-miglioramento più veloce di quanto gli umani possano supervisionare e la riduzione del divario con la Cina. Se questi giustifichino il costo è il vero dibattito. Ciò che il post **non** contiene sono prove indipendenti che i blocchi funzionino. I numeri a sostegno (Fable 5.2 almeno altrettanto onesto di una versione senza le modifiche, e nel rumore su allucinazioni, programmazione generale e ML tradizionale) vengono tutti dalle valutazioni interne di Anthropic.

Il post contiene anche un'ammissione: la salvaguardia di giugno su Fable 5 indeboliva le risposte **senza dirlo agli utenti**, e McCandlish oggi la definisce «la scelta sbagliata». Quella storia è il motivo per cui «ogni blocco sarà visibile» è l'impegno su cui tenere Anthropic.

## Parte 4: una clausola contrattuale non è un blocco di capacità

«Claude non ti aiuterà a costruire un modello concorrente» non è una novità. Ogni grande fornitore lo vieta già per contratto:

| Fornitore | Cosa dicono i termini (parafrasi) | Applicato da |
|---|---|---|
| Anthropic | Commercial Terms D.4: non usare i servizi per costruire un prodotto concorrente, incluso l'addestramento di modelli di IA concorrenti | Contratto, più la categoria di rifiuto `frontier_llm` sui modelli attuali |
| OpenAI | Terms of Use: non usare l'Output per sviluppare modelli che competono con OpenAI | Contratto |
| Google | Termini dell'API Gemini: non usare i servizi per sviluppare modelli che competono con essi | Contratto |

La politica del 18 dicembre va oltre tutte e tre in due modi. Primo, riguarda **l'argomento, non il concorrente**: blocca la ricerca sul pretraining chiunque la faccia e qualunque cosa intenda farne, accademico che addestra un piccolo modello compreso. Secondo, ha un **lato di capacità**: le modifiche dell'addestramento rendono il modello meno capace di aiutare, e questo non ha nulla a che fare con ciò che ti è permesso fare.

Non abbiamo trovato una politica pubblicata paragonabile da un altro grande laboratorio per i suoi modelli rilasciati al 21 dicembre 2026 (nostra ricerca, non un'affermazione di una fonte). Per questo la reazione si è divisa lungo quelle linee. I fornitori di modelli a pesi aperti si presentano come il posto dove fare questo lavoro (la risposta di Mensch finiva con *#lechat #DeClaude*), e il post di Anthropic si chiude chiedendo a ogni sviluppatore di frontiera di dichiarare come i propri modelli rilasciati accelerino la ricerca sull'IA.

## Parte 5: i comportamenti delle API che ti coglieranno di sorpresa

Questi comportamenti si vedono già oggi sui modelli attuali con i rifiuti `frontier_llm`. Fable 5.2 e Sonnet 5.5 restituiscono entrambi quella categoria. Aspettati che il prossimo Opus funzioni allo stesso modo, con la riserva che il nome della categoria per il nuovo blocco non è confermato.

**1. Questo rifiuto è fatturato, anche con zero output.** La [pagina dei prezzi sui rifiuti](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/pricing) di Anthropic divide le categorie. Un rifiuto prima di qualsiasi output è gratuito per `cyber`, `cryptanalysis` e `general_harms`, ma **fatturato** per `bio`, `frontier_llm` e `reasoning_extraction`. Un team di ML che manda un contesto lungo contro un blocco paga l'input, e poi paga di nuovo il nuovo tentativo sul modello di ripiego.

**2. Un rifiuto può reindirizzare l'ora successiva.** Con il [ripiego lato server](/docs/api/server-side-fallbacks), dopo un rifiuto «le richieste successive in quella conversazione possono andare direttamente al modello di ripiego» per **circa un'ora** (Anthropic lo chiama instradamento persistente, o sticky routing). Claude Code si comporta in modo simile: dopo un turno segnalato la sessione resta sul modello di ripiego finché non esegui `/model`. Una domanda borderline all'inizio di una lunga esecuzione di agente può lasciare ogni passo successivo su un modello più vecchio.

**3. Il ripiego non può leggere il ragionamento.** Nessun modello di ripiego consentito può leggere i blocchi di thinking del modello che ha rifiutato. L'API li scarta in silenzio, senza errore. Il ripiego risponde senza la catena di ragionamento che ha portato fin lì.

Qualche punto minore:

- **Haiku 5.5 non ha ripiego lato server** né credito di ripiego. Un rifiuto lì resta un rifiuto.
- **L'instradamento predefinito di Sonnet 5.5** manda i rifiuti `frontier_llm` a Sonnet 5. La documentazione lo dice esplicitamente.
- **I rifiuti non contano come errori.** Il consiglio di Anthropic è registrare separatamente rifiuti e risposte servite dal ripiego e fare alert sulla differenza. Altrimenti una dashboard piena di 200 può nascondere una pipeline che gira in silenzio sul modello dell'anno scorso.

<PromptCard title="Registra quale modello ha davvero risposto (qualsiasi SDK, qualsiasi linguaggio)">{`For every Messages API response, record:
- response.model          (the model that answered, not the one you asked for)
- response.stop_reason    ("refusal" means blocked)
- response.stop_details?.category
- any content block with type == "fallback"  -> from.model, to.model, trigger.category

Alert when: share of answers served by a fallback model > X% in an hour,
or any stop_reason == "refusal" with category "frontier_llm" on a job tagged ML.`}</PromptCard>

## Parte 6: un piano di instradamento per i team di ML

L'obiettivo è restare produttivi e restare visibili a se stessi. **Non** è aggirare la salvaguardia. Riformulare una richiesta bloccata finché passa va contro lo spirito della politica e probabilmente contro i termini, ed è comunque fragile: la modifica dell'addestramento si applica lo stesso.

<Steps items={[
  {title: "Classifica il tuo lavoro secondo le cinque aree di Anthropic", body: "Elenca quali compiti riguardano dati di pretraining, tokenizer, architetture, ottimizzatori o scaling. Quelli saranno bloccati sul prossimo Opus. RL e kernel non sono ancora bloccati ma sono rallentati dall'addestramento. Tutto il resto (codice di prodotto, pipeline di dati per modelli non LLM, infrastruttura degli harness di valutazione) dovrebbe restare invariato."},
  {title: "Decidi cosa deve fare un blocco in ogni pipeline", body: "Uso interattivo: lascia che il ripiego visibile giri e accetta il modello più vecchio. Esecuzioni non presidiate: sii esplicito. Attiva il ripiego lato server con la beta server-side-fallback-2026-07-01 e fallbacks impostato su «default», oppure fallisci in modo evidente. In Claude Code, switchModelsOnFlag impostato su false chiede prima, ma fa terminare le esecuzioni non interattive con un rifiuto."},
  {title: "Avvia una nuova conversazione dopo un blocco", body: "A causa dell'instradamento persistente (circa un'ora sulle API) e del cambio a livello di sessione di Claude Code, tieni le domande di ricerca sugli LLM fuori dalle lunghe sessioni di agente in cui vuoi il modello più recente per tutto il resto."},
  {title: "Dai alla parte di ricerca sugli LLM una casa esplicita", body: "Scegline una di proposito: un Claude precedente (Opus 5.5 è il livello che Anthropic dice di avere come obiettivo), oppure un modello a pesi aperti che esegui tu, dove nessun classificatore del fornitore sta nel mezzo. Vedi Eseguire i modelli in proprio nella sezione Modelli."},
  {title: "Preventiva e misura", body: "I rifiuti frontier_llm sono fatturati prima dell'output, quindi una richiesta bloccata a contesto lungo costa denaro vero. Traccia rifiuti e risposte servite dal ripiego come metriche a sé, e ricontrolla il confine quando uscirà il prossimo Opus."}
]} />

:::tip[Prima di dare per scontato di essere interessato]
La maggior parte di chi usa Claude per lavoro vicino al ML scrive *infrastruttura* di addestramento: data loader, harness di valutazione, dashboard, deployment. Il post prende di mira la ricerca che produce compute multiplier, non la normale ingegneria intorno ai modelli. Aspettati falsi positivi ai margini, ma non spostare tutto il tuo stack per un titolo.
:::

<Quiz questions={[
  {
    q: "Il tuo team trova Claude Fable 5.2 sensibilmente più debole su un compito di kernel di attenzione personalizzato di quanto suggeriscano i suoi punteggi di programmazione, e non c'è stato alcun rifiuto. Qual è la spiegazione più probabile?",
    options: [
      "Un classificatore nascosto sta degradando in silenzio la risposta",
      "Le modifiche dell'addestramento da Fable 5.2 limitano ciò che il modello sa dei kernel; nulla si attiva, quindi nulla viene mostrato",
      "La richiesta è stata instradata a Opus 4.8 dal ripiego lato server",
      "Il lavoro sui kernel è bloccato su Fable 5.2 e il rifiuto è andato perso"
    ],
    answer: 1,
    explain: "Le modifiche dell'addestramento fanno parte dei pesi e non vengono mai attivate da una richiesta, quindi non ci sono né rifiuto né ripiego. Anthropic dice che coprono metodi di pretraining, architetture e kernel. Un ripiego comparirebbe come blocco di fallback e con un response.model diverso."
  },
  {
    q: "Sul prossimo Opus, quale compito Anthropic dice che NON è preso di mira?",
    options: [
      "Progettare un tokenizer per un modello di ricerca da 100M di parametri",
      "Regolare la schedule di un ottimizzatore per il pretraining di un LLM",
      "Costruire un modello antifrode per una banca",
      "Stimare le scaling law per una famiglia di piccoli LLM"
    ],
    answer: 2,
    explain: "Il blocco copre dati di pretraining degli LLM, tokenizer, architetture, ottimizzatori e scaling a ogni dimensione di modello, quindi il modello giocattolo non è esente. Il ML su sistemi non LLM come l'antifrode è esplicitamente non preso di mira."
  },
  {
    q: "Una richiesta da 400K token a un modello attuale riceve un rifiuto frontier_llm prima di qualsiasi output. Cosa ti viene fatturato?",
    options: [
      "Niente: i rifiuti prima dell'output sono sempre gratuiti",
      "I token di input: frontier_llm è una delle categorie fatturate anche prima dell'output",
      "Solo una tariffa fissa di rifiuto",
      "Solo i token di output, che sono zero"
    ],
    answer: 1,
    explain: "Secondo la pagina dei prezzi di Anthropic, i rifiuti prima dell'output sono gratuiti per cyber, cryptanalysis e general_harms, ma fatturati per bio, frontier_llm e reasoning_extraction. Un nuovo tentativo su un modello di ripiego si addebita in più."
  },
  {
    q: "Che cosa rende diversa la politica del 18 dicembre dalla clausola «niente modelli concorrenti» nei termini di OpenAI e Google?",
    options: [
      "Niente: inserisce semplicemente la stessa clausola nei termini di Anthropic",
      "Prende di mira un argomento di ricerca per ogni utente a prescindere dall'intento, e in più riduce ciò che il modello sa fare tramite l'addestramento",
      "Si applica solo ai laboratori cinesi",
      "Riguarda solo gli utenti del piano gratuito"
    ],
    answer: 1,
    explain: "Le clausole contrattuali limitano ciò che puoi fare con il servizio. La nuova politica blocca la ricerca sul pretraining per tutti gli utenti per impostazione predefinita, chiunque siano, e la abbina a modifiche dell'addestramento a livello di pesi che rendono il modello meno capace in quell'area."
  },
  {
    q: "Dopo una domanda bloccata all'inizio di una lunga conversazione API con il ripiego lato server attivo, cosa devi aspettarti?",
    options: [
      "Solo quel singolo turno riceve risposta dal modello di ripiego",
      "Le richieste successive in quella conversazione possono andare direttamente al modello di ripiego per circa un'ora",
      "La conversazione viene chiusa e va riavviata",
      "Il modello originale rilegge il thinking del ripiego al turno successivo"
    ],
    answer: 1,
    explain: "Anthropic documenta un instradamento persistente di circa un'ora dopo un ripiego. Inoltre, i modelli di ripiego non possono leggere il thinking del modello che ha rifiutato, che viene scartato senza errore. Tieni le domande di ricerca fuori dalle lunghe sessioni in cui vuoi il modello più recente."
  }
]} />

## Fonti e letture di approfondimento

- Anthropic, Sam McCandlish: [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research) (18 dicembre 2026), la fonte primaria per ambito, motivazioni, modifiche dell'addestramento, esenzione interna e periodo di attesa
- Documentazione di Claude: [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback) · [Refusal categories](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/categories) · [Fallback models](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models) · [Server-side fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback) · [Refusals and fallback pricing](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/pricing) (tutte lette il 21 dicembre 2026)
- Anthropic: [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms), sezione D.4 · OpenAI: [Terms of Use](https://openai.com/policies/row-terms-of-use/) · Google: [Gemini API Additional Terms](https://ai.google.dev/gemini-api/terms)
- Hacker News: [discussione sull'annuncio](https://news.ycombinator.com/item?id=50960304) (817 punti) · [Goodbye, Anthropic](https://verne.sh/goodbye-anthropic/), la reazione dell'abbonato che il 21 dicembre era in cima alla home
- Arthur Mensch: [risposta su X](https://twitter.com/arthurmensch/status/2134902728568774739), con il link a Hoffmann et al., [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556) (Chinchilla)
- Ground Truth: [Anthropic says its next Opus will block some AI-pretraining research](https://groundtruth.day/news/anthropic-public-model-ai-research-safeguards-2026-12-20.html), una lettura secondaria utile su ciò che il post dimostra e non dimostra

## Avanti

- [Claude sabota la ricerca sul ML? Cosa mostrano le prove](/docs/models/does-claude-sabotage-ml-research): la salvaguardia nascosta di giugno, i blocchi mirati di Opus 5.5 e come contare quale modello ha risposto nelle trascrizioni di Claude Code
- [Ripiego lato server e credito di ripiego](/docs/api/server-side-fallbacks): la meccanica di richiesta e risposta del ripiego opt-in
- [Eseguire modelli in locale con Ollama](/docs/models/run-models-locally-ollama): la via a pesi aperti per il lavoro che preferisci tenere fuori dal classificatore di qualsiasi fornitore

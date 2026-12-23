# Harness per agenti di lunga durata

> Source: https://derob98.github.io/ailmanac/it/docs/frontiers/long-running-agent-harnesses · AILmanac (CC BY 4.0) · last verified 2026-08-08

Quando il lavoro di un agente supera una singola finestra di contesto, l'harness — l'impalcatura attorno al modello che porta lo stato, verifica i progressi e si riprende dai guasti tra le sessioni — conta quanto il modello stesso.

<LevelBadge level="advanced" />

# Harness per agenti di lunga durata

<Callout type="objectives" items={[
  "Perché a rompere gli agenti di lunga durata è il muro della sessione, non il modello",
  "Le due cose che un harness porta da una sessione all'altra: artefatti e memoria esterna",
  "La divisione tra initializer e worker, e perché iniziare e proseguire sono lavori diversi",
  "Una checklist in cinque passi per progettare un harness che sopravviva ai guasti"
]} />

La maggior parte delle guide ottimizza il modello e il prompt. Ma quando il lavoro di un agente è troppo grande per essere completato in una sola finestra di contesto — un refactoring di più giorni, un progetto di ricerca, una migrazione su centinaia di file — ciò che decide il successo raramente è il modello. È l'**harness**: l'impalcatura attorno al modello che porta avanti lo stato, verifica che i progressi siano reali e si riprende quando un passo va storto.

Una definizione utile: **un harness codifica tutto ciò che il modello non sa fare in modo affidabile da solo.** Il modello ragiona e agisce all'interno di un turno; l'harness fa sì che quei turni, tra una sessione e l'altra, si sommino in qualcosa.

<VerifyNote lastVerified="2026-08-08" source="https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents">
L'impostazione e i pattern qui descritti attingono agli articoli di ingegneria di Anthropic, in particolare "Effective harnesses for long-running agents" e il suo complemento "Effective context engineering for AI agents". Leggili per la versione canonica di prima parte.
</VerifyNote>

## Il muro della sessione

Una finestra di contesto è un tetto rigido. La maggior parte dei progetti non banali non può essere completata in una sola. Perciò un agente di lunga durata non gira come un'unica conversazione gigante: gira come una *sequenza* di sessioni limitate, ciascuna che parte più o meno da zero.

Questo crea il problema centrale: **come fa la sessione N+1 a sapere cosa ha fatto la sessione N?** Senza una risposta, l'agente o riscopre tutto (lento, costoso, soggetto a errori) o contraddice il suo io precedente. Il primo compito dell'harness è colmare questo divario.

## Cosa porta l'harness da una sessione all'altra

Il ponte è costruito con due cose che il modello non ha in modo nativo:

- **Artefatti** — output durevoli lasciati nel mondo: codice committato, un piano scritto, un registro dei progressi, test aggiornati. La sessione successiva li legge invece di ricavarli di nuovo.
- **Memoria esterna** — un archivio curato con cura (file, un blocco appunti, una lista di task) che contiene lo stato *ad alto segnale*: cosa è fatto, cosa viene dopo, cosa è stato deciso e perché. Prima che la finestra si riempia, l'agente riassume la fase completata in memoria e lascia cadere la cronologia grezza turno per turno. Questa è la **compattazione** (compaction): si scambia una cronologia prolissa con un riassunto compresso e ricaricabile.

La disciplina è la stessa del [context engineering](/docs/frontiers/context-engineering): non «ricordare tutto», ma «portare avanti il più piccolo insieme di token ad alto segnale che permette alla sessione successiva di proseguire correttamente».

## Il pattern initializer e worker

Un pattern descritto da Anthropic per il Claude Agent SDK divide il lavoro in due:

- Un **initializer** gira una sola volta, nella prima sessione: prepara l'ambiente — dipendenze, configurazione, una mappa del codice, il piano — così le sessioni successive non pagano ogni volta quel costo.
- Un **worker** gira in ogni sessione successiva: fa un incremento di progresso e, soprattutto, **lascia artefatti chiari per il worker seguente** prima di fermarsi.

L'intuizione è che «iniziare il lavoro» e «proseguire il lavoro» sono compiti diversi con esigenze di contesto diverse. Confonderli spreca la finestra a reinizializzare ogni volta.

## La verifica fa parte dell'harness, non è un ripensamento

Un agente di lunga durata accumula i propri errori: un'ipotesi sbagliata nella sessione 2 diventa le fondamenta delle sessioni dalla 3 alla 30. L'harness deve rendere i progressi *verificabili* — test che può eseguire, una build che può rompere, un linter, una «definizione di fatto» esplicita — così l'agente individua presto la deriva invece di costruire con sicurezza sulla sabbia.

È il [divario tra capacità e affidabilità](/docs/frontiers/the-capability-reliability-gap) in forma operativa: il modello è capace di compiere il passo, ma solo un ciclo di verifica rende affidabile una *sequenza* di passi. Dove lasci agire l'agente senza quel controllo è esattamente il punto in cui lo hai collocato sulla [scala della fiducia](/docs/frontiers/the-trust-ladder).

## Progettare il tuo harness

Una checklist pratica quando il lavoro supererà una finestra:

<Steps items={[
  {title: "Esternalizza lo stato presto", body: "Decidi subito dove vivono i progressi — un `PROGRESS.md`, una lista di task, i commit — non quando il contesto è già pieno."},
  {title: "Rendi le sessioni riprendibili", body: "Ogni sessione dovrebbe poter partire dai soli artefatti. Se per avere senso ha bisogno della chat precedente, l'harness sta perdendo stato."},
  {title: "Compatta con metodo", body: "Riassumi le fasi concluse in memoria prima che sia la finestra a forzare un troncamento disordinato."},
  {title: "Inserisci un checkpoint", body: "Dai all'agente un comando che risponda a «il lavoro è ancora corretto?» — e fallo eseguire prima di dichiarare concluso un passo."},
  {title: "Pianifica il recupero", body: "Parti dal presupposto che una sessione fallirà a metà di un passo. La successiva dovrebbe rilevare lo stato a metà e proseguire, non duplicarlo né corromperlo."}
]} />

La conclusione: per i compiti brevi ottimizza il prompt. Per il lavoro che attraversa più sessioni, **ottimizza l'harness**: è la parte che trasforma un modello capace in uno affidabile.

<Flashcards cards={[
  {front: "Harness", back: "L'impalcatura attorno al modello che codifica tutto ciò che non sa fare in modo affidabile da solo: portare lo stato, verificare i progressi, riprendersi dai guasti tra le sessioni."},
  {front: "Artefatti", back: "Output durevoli lasciati nel mondo — codice committato, un piano scritto, un registro dei progressi, test aggiornati — che la sessione successiva legge invece di ricavarli di nuovo."},
  {front: "Compattazione (compaction)", back: "Riassumere una fase conclusa nella memoria esterna prima che la finestra si riempia, scambiando una cronologia prolissa con un riassunto compresso e ricaricabile."},
  {front: "Initializer vs worker", back: "L'initializer gira una volta per preparare ambiente, configurazione, mappa del codice e piano; il worker gira in ogni sessione successiva, fa un incremento e lascia artefatti chiari per il seguente."}
]} />

<Quiz questions={[
  {q: "Una nuova sessione riesce a capire il proprio compito solo rileggendo la chat precedente. Cosa ti dice?", options: ["Il modello è troppo piccolo", "L'harness sta perdendo stato: le sessioni dovrebbero riprendere dai soli artefatti", "La compattazione funziona come previsto", "L'initializer è stato eseguito due volte"], answer: 1, explain: "Ogni sessione dovrebbe poter partire dai soli artefatti; aver bisogno della chat precedente significa che l'harness sta perdendo stato."},
  {q: "Perché dividere il lavoro in un initializer e un worker?", options: ["I worker non possono chiamare strumenti", "Iniziare il lavoro e proseguirlo hanno esigenze di contesto diverse, quindi reinizializzare a ogni sessione spreca la finestra", "L'Agent SDK richiede due modelli", "Elimina la necessità di verifica"], answer: 1, explain: "L'initializer paga il costo di preparazione una volta sola; ogni worker fa un incremento e lascia artefatti — confonderli spreca la finestra a reinizializzare ogni volta."},
  {q: "Perché la verifica fa parte dell'harness invece di essere un ripensamento?", options: ["Gli errori si accumulano tra le sessioni: un'ipotesi sbagliata iniziale diventa le fondamenta di tutto ciò che segue", "I test rendono il modello più veloce", "La verifica sostituisce la memoria esterna", "I linter riducono il costo in token"], answer: 0, explain: "Un agente di lunga durata accumula i propri errori; progressi verificabili (test, build, una definizione di fatto) individuano presto la deriva."}
]} />

<Callout type="takeaways" items={[
  "Per i compiti brevi ottimizza il prompt; per il lavoro che attraversa più sessioni, ottimizza l'harness",
  "Supera il muro della sessione con artefatti e memoria esterna curata, compattata con metodo",
  "Separa la preparazione una tantum (initializer) dal progresso incrementale (worker)",
  "Rendi i progressi verificabili e le sessioni riprendibili — poi pianifica il caso in cui una sessione fallisca a metà di un passo"
]} />

## Prossimi passi

- [Context Engineering](/docs/frontiers/context-engineering) — curare la finestra che l'harness ricarica
- [Il divario tra capacità e affidabilità](/docs/frontiers/the-capability-reliability-gap) — perché i cicli di verifica contano
- [La scala della fiducia](/docs/frontiers/the-trust-ladder) — quanta autonomia concedere
- [Subagenti](/docs/claude-code/subagents) e [Headless e Agent SDK](/docs/claude-code/headless-and-agent-sdk) — costruire harness con Claude Code
- [Runtime per agenti: isolate vs container](/docs/frontiers/agent-runtimes-isolates-vs-containers) — la primitiva di calcolo su cui gira l'harness

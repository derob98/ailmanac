# L'emivita della freschezza

> Source: https://derob98.github.io/ailmanac/it/docs/frontiers/freshness-half-life · AILmanac (CC BY 4.0) · last verified 2026-08-21

Ogni fatto sull'IA decade a una velocità diversa. Una lente per decidere cosa memorizzare, cosa ricontrollare e su cosa non fidarsi mai della memoria.

<LevelBadge level="all" />

<Callout type="objectives" items={[
  "Spiegare perché i fatti sull'IA invecchiano a velocità diverse e cos'è una 'emivita della freschezza'",
  "Scegliere la mossa giusta per ogni fatto: tenerlo in memoria, ricontrollarlo, o linkarlo invece di memorizzarlo",
  "Ordinare i fatti nelle quattro fasce (volatile, veloce, lento, durevole) e riconoscere la 'confusione di fascia'",
  "Copiare per i tuoi appunti e documenti il sistema su cui gira AILmanac"
]} />

# L'emivita della freschezza

Ecco una lente attorno a cui è costruito AILmanac, e l'idea più utile che possiamo darti sul lavoro con l'IA:

> **Non tutti i fatti sull'IA invecchiano alla stessa velocità. Quindi non dovresti trattarli allo stesso modo.**

Il prezzo di un modello, il nome del modello "migliore", il funzionamento dei transformer: sono tutti "fatti", ma uno cambia ogni settimana, uno ogni mese e uno non cambia davvero da anni. Se li tieni tutti e tre in testa con la stessa sicurezza, nel giro di un mese avrai torto con convinzione su due di essi.

Un modello che troviamo utile: assegna a ogni fatto un'**emivita della freschezza** — un'idea approssimativa di quanto tempo passa prima che ci sia il 50% di probabilità che sia superato — e poi decidi come gestirlo *in base a quell'emivita*, non a quanto ti sembra importante.

## La mossa centrale: adatta la gestione all'emivita

Con un fatto puoi fare solo tre cose:

- **Tenerlo in cache** — lo tieni in testa e agisci senza ricontrollare.
- **Ricontrollarlo** — presumi che possa essere cambiato; verificalo su una fonte prima di farci affidamento.
- **Linkarlo, non memorizzarlo** — non conservare mai il valore; conserva un puntatore al posto in cui vive il valore aggiornato.

L'errore che fanno quasi tutti è tenere in cache cose che andrebbero linkate. Memorizzano un prezzo, lo ripetono in riunione sei mesi dopo e sbagliano. L'emivita della freschezza ti dice quale mossa fare.

## Le fasce

Un modello che troviamo utile è dividere i fatti sull'IA in quattro fasce di decadimento. I confini sono volutamente sfumati: conta il *gradiente*, non le soglie esatte.

| Fascia | Emivita | Esempi | Cosa fare |
| --- | --- | --- | --- |
| **Volatile** | Ore–giorni | Prezzi esatti, limiti di frequenza, stato di code e capacità, etichette e nomi dei pulsanti nell'interfaccia, "l'API è su in questo momento?" | **Linka, non memorizzare.** Mai citare a memoria. Prendi sempre il valore aggiornato dalla fonte ufficiale nel momento in cui ti serve. |
| **Veloce** | Settimane | Quale modello è il "migliore" o quello "predefinito" per un compito, impostazioni consigliate, quali funzioni sono in anteprima | **Ricontrolla prima di farci affidamento.** Puoi tenere un'ipotesi di lavoro; verifica prima di scommetterci qualcosa. |
| **Lento** | Mesi | Quali funzioni esistono, nomi di strumenti e prodotti, grandi categorie di capacità ("vede le immagini?") | **Tienilo in cache, ma datalo.** Tienilo in testa, con un "aggiornato circa a quando", e riverificalo quando la posta è alta. |
| **Durevole** | Anni | Come i transformer predicono i token, perché contano le finestre di contesto, i principi del prompting, la [scala della fiducia](/docs/frontiers/the-trust-ladder), questo stesso schema | **Tienilo in cache senza problemi.** Sono le basi che vale la pena imparare davvero. Investire qui rende nel tempo. |

<Flashcards cards={[
  {front: "Volatile (da ore a giorni)", back: "Prezzi esatti, limiti di frequenza, stato della capacità, etichette dell'interfaccia. Linka, non memorizzare: prendi il valore aggiornato dalla fonte ufficiale quando ti serve."},
  {front: "Veloce (settimane)", back: "Quale modello è il migliore o il predefinito per un compito, impostazioni consigliate, funzioni in anteprima. Ricontrolla prima di farci affidamento."},
  {front: "Lento (mesi)", back: "Quali funzioni esistono, nomi di strumenti e prodotti, grandi categorie di capacità. Tienilo in cache, ma con una data approssimativa."},
  {front: "Durevole (anni)", back: "Come i transformer predicono i token, perché contano le finestre di contesto, i principi del prompting. Tienilo in cache: impararli rende nel tempo."},
  {front: "Confusione di fascia", back: "Trattare un fatto volatile come se fosse durevole, per esempio citare a memoria un prezzo per token. Rimedio: gestiscilo una fascia più in basso e linka la fonte."}
]} />

### Come leggere le fasce

La trappola è la **confusione di fascia**: trattare un fatto volatile come se fosse durevole. "Claude costa $X per milione di token" *sembra* un fatto solido, e così la gente lo tiene in cache. Ma la sua emivita è di giorni, non di anni. La soluzione non è memorizzare meglio; è **spostarlo di una fascia più in basso** nel modo in cui lo gestisci: linka la fonte invece di citare un numero.

L'errore opposto è più raro ma reale: cercare ogni volta su Google cose durevoli ("come funziona un LLM?") invece di impararle una volta. Se l'emivita di un fatto si misura in anni, smetti di ricontrollarlo e fallo tuo.

Un test rapido quando ti accorgi di affermare un fatto sull'IA: **"Qual è l'emivita di ciò che ho appena detto?"** Se la risposta onesta è "giorni", dovresti indicare una fonte, non la tua memoria.

## Perché per l'IA conta più che per quasi tutto il resto

La maggior parte dei settori ha un comodo mix di fatti durevoli e volatili. L'IA è insolita: una grossa parte dei "fatti" che la gente ripete sta nelle fasce **Volatile** e **Veloce** — nomi di modelli, prezzi, limiti, quale cosa è la migliore questa settimana. Il rapporto tra volatile e durevole è alto. Ecco perché tanti consigli sull'IA invecchiano male, e perché l'abitudine di mettere la freschezza al primo posto qui rende più che in settori più lenti.

Spiega anche una regola controintuitiva: **più un consiglio suona sicuro su un numero specifico, più dovresti diffidarne.** Specificità e freschezza sono spesso in tensione. "Usa il modello più economico che ce la fa" è un consiglio durevole. "Usa il modello X a $Y" è la fotografia di un istante.

## Come AILmanac stesso si regge su questa idea

Non è solo teoria che ti passiamo: è il sistema operativo di tutto il sito.

- **I fatti volatili non vengono mai scritti nel testo.** Prezzi, limiti e nomi dei modelli attuali stanno in un solo posto — `data/models.json`, la nostra unica fonte di verità — e nella pagina [Modelli e prezzi](/docs/whats-new/models-and-pricing), che teniamo verificata. Altrove linkiamo lì invece di ripetere un numero che invecchierebbe.
- **Ogni pagina volatile porta un timbro `<VerifyNote>`** che registra quando una persona l'ha controllata l'ultima volta sulla fonte ufficiale, così:

<VerifyNote lastVerified="2026-08-21" source="https://platform.claude.com/docs" />

- **La [dashboard della freschezza](/docs/whats-new/freshness) valuta ogni pagina** confrontando la data dell'ultima verifica con il tuo orologio, così il sito non può invecchiare in silenzio senza mostrarlo. La dashboard è l'emivita della freschezza presa alla lettera: fa emergere le pagine che probabilmente hanno superato la loro emivita e richiedono una nuova verifica umana.
- **In caso di dubbio, rimandiamo alla [documentazione ufficiale](https://platform.claude.com/docs)** invece di copiare un valore. Un link a una fonte mantenuta ha un'emivita molto più lunga di un numero incollato in un paragrafo.

Se costruisci appunti, prompt o documentazione interna su Claude, copia direttamente questo metodo: tieni i fatti volatili in un unico posto datato e linkabile, e scrivi tutto il resto perché duri più di loro.

<Quiz title="Mettiti alla prova" questions={[
  {q: "Un collega cita a memoria in riunione un prezzo per token di Claude. Che errore è?", options: ["Ricontrollare troppo spesso un fatto durevole", "Confusione di fascia: tenere in cache un fatto volatile che andrebbe linkato alla fonte aggiornata", "Nessuno: i prezzi sono fatti di fascia lenta"], answer: 1, explain: "I prezzi esatti stanno nella fascia volatile (da ore a giorni). Il rimedio è linkare la fonte ufficiale invece di citare un numero."},
  {q: "A quale fascia appartiene 'perché contano le finestre di contesto', e cosa conviene farne?", options: ["Volatile: non memorizzarlo mai", "Veloce: ricontrollarlo ogni settimana", "Durevole: tienilo in cache, vale la pena impararlo davvero"], answer: 2, explain: "Idee di base come il modo in cui i transformer predicono i token e perché contano le finestre di contesto hanno un'emivita di anni."},
  {q: "Secondo questa pagina, come va letto un consiglio molto sicuro su un numero specifico?", options: ["Come più affidabile, perché è preciso", "Con più sospetto: specificità e freschezza sono spesso in tensione", "Come un consiglio durevole"], answer: 1, explain: "'Usa il modello più economico che ce la fa' è durevole. 'Usa il modello X a $Y' è la fotografia di un istante."}
]} />

<Callout type="takeaways" items={[
  "Dai a ogni fatto sull'IA un'emivita della freschezza e gestiscilo in base a quella, non a quanto ti sembra importante.",
  "Tre mosse: in cache i fatti durevoli, ricontrolla quelli veloci, linka (mai memorizzare) quelli volatili.",
  "Chiediti 'qual è l'emivita di ciò che ho appena detto?'. Se è di giorni, indica una fonte.",
  "Tieni i fatti volatili in un unico posto datato e linkabile, e scrivi tutto il resto perché duri più di loro."
]} />

## Correlati

- [Dashboard della freschezza](/docs/whats-new/freshness)
- [Modelli e prezzi](/docs/whats-new/models-and-pricing)
- [La scala della fiducia](/docs/frontiers/the-trust-ladder)


## Prossimo

- [La scala della fiducia](/docs/frontiers/the-trust-ladder)

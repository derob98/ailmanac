# Claude Sheets, Whiteboards e Meetings

> Source: https://derob98.github.io/ailmanac/it/docs/claude-app/sheets-whiteboards-and-meetings · AILmanac (CC BY 4.0) · last verified 2026-11-12

Il 10 novembre 2026 Claude ha ottenuto un foglio di calcolo, una lavagna, un partecipante alle riunioni e ha rinominato Dashboards in Claude Data. La stampa ha raccontato cosa sono; questa pagina racconta cosa non sanno fare — il tetto di 100.000 celle, le 144 funzioni, le tabelle pivot e il trova-e-sostituisci che non ci sono, il vuoto HIPAA/ZDR che esclude i team regolamentati e l'unico comportamento che fa uscire Claude dalla tua chiamata senza avvisare.

<LevelBadge level="beginner" />

# Claude Sheets, Whiteboards e Meetings

Il **10 novembre 2026** Claude ha smesso di essere una finestra di chat che *produce* file di lavoro ed è diventato un posto in cui il file di lavoro vive. Quattro novità sono arrivate insieme:

- **Claude Sheets** — un vero foglio di calcolo dentro Claude, in beta.
- **Claude Whiteboards** — una lavagna visiva condivisa, in beta.
- **Claude Meetings** — Claude come partecipante con nome in una chiamata Google Meet.
- **Claude Data** — la beta di Dashboards, rinominata e disponibile in via generale.

Ogni testata ha raccontato cosa *sono* nel giro di poche ore. Quasi nessuno ha messo per iscritto cosa **non sono** — eppure è nell'elenco delle lacune che si prendono le decisioni vere, perché stabilisce se puoi spostare un flusso di lavoro in Claude o devi tenerlo in Excel.

<Callout type="objectives" items={[
  "I limiti rigidi esatti di Claude Sheets: 100.000 celle, 144 funzioni e le undici funzionalità che non ci sono nella beta",
  "Perché Sheets e Claude Data hanno modelli di dati opposti — e quale dei due ti serve davvero",
  "Il vuoto di conformità che esclude le organizzazioni HIPAA-ready, CMEK e zero-data-retention",
  "Il valore predefinito di Enterprise che rende tutto invisibile ai tuoi utenti finché un owner non attiva un interruttore",
  "Cosa fa di distruttivo il ripristino della cronologia versioni su un foglio condiviso",
  "La condizione che fa uscire Claude da solo dalla tua riunione, a metà chiamata",
  "'Interactive connectors' contro i connettori che hai già — un meccanismo diverso, non un elenco più lungo",
]} />

<VerifyNote lastVerified="2026-11-12" source="https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets">
Sheets, Whiteboards e Meetings sono tutti **in beta** alla data di questa pagina e gli elenchi delle funzionalità cambiano ogni settimana — diverse delle voci "non supportato" qui sotto sono il genere di cose che arriva nel giro di un mese. I numeri vengono dagli articoli del Centro assistenza di Anthropic per [Sheets](https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets) e [Whiteboards](https://support.claude.com/en/articles/18324319-get-started-with-claude-whiteboards) e dall'annuncio di lancio, tutti letti il 12/11/2026. **Un conflitto di fonti ancora aperto:** l'articolo di lancio di Anthropic indica Claude Meetings come "in arrivo", mentre l'articolo di TechCrunch dello stesso giorno lo riporta come in lancio in beta su Team ed Enterprise. Considera la disponibilità di Meetings incerta e controlla il Centro assistenza prima di pianificare su di essa.
</VerifyNote>

## La matrice dei piani

| Superficie | Stato | Piani | Predefinito su Enterprise |
| --- | --- | --- | --- |
| **Claude Sheets** | Beta | Pro, Max, Ultra, Team, Enterprise | **Disattivato** finché un owner non lo abilita |
| **Claude Whiteboards** | Beta | Pro, Max, Ultra, Team, Enterprise | **Disattivato** finché un owner non lo abilita |
| **Claude Data** | **GA** (era la beta Dashboards) | Tutti i piani a pagamento | Attivo per impostazione predefinita dal **19 novembre 2026** |
| **Claude Meetings** | Beta / annunciato — vedi nota sopra | Team, Enterprise | Controllato dagli admin |

Due cose che colgono di sorpresa:

**I piani gratuiti non hanno nulla di tutto questo.** Sheets e Whiteboards partono da Pro. È una linea più netta di quella tracciata l'8 ottobre, quando Docs, Slides e Design *sono usciti* dalla beta e sono diventati disponibili su ogni piano, Free compreso.

**Su Enterprise sono disattivati finché qualcuno non li attiva.** I piani Team ricevono Sheets e Whiteboards abilitati per impostazione predefinita; Enterprise no. Se sei un utente Enterprise che legge la copertura del lancio e non vede nessun riquadro Sheets nella scheda Artifacts, non c'è nulla di rotto — un owner deve abilitarlo nelle impostazioni dell'organizzazione. Whiteboards, inoltre, **non è per niente disponibile in Claude for Teachers**.

## Claude Sheets: la forma reale

Ciò che distingue Sheets da "Claude ti genera un .xlsx" è che **Claude modifica le celle nello stesso foglio in cui sei tu**, descrivendo ogni modifica mentre la fa, e il foglio è un artifact condivisibile che il tuo team può aprire e modificare insieme. È una superficie viva, non un download.

Ci arrivi in due modi: chiedilo in qualsiasi chat ("costruiscimi un tracker di campagne") oppure apri la **scheda Artifacts** e scegli il riquadro Sheets — descrivendo ciò che vuoi o partendo da zero.

### Cosa c'è nella beta

- **144 funzioni.** Non "la libreria di funzioni di Excel". Centoquarantaquattro.
- Formule scritte da te, più la modifica diretta delle celle — è un foglio di calcolo, non una casella di prompt.
- **Formattazione condizionale**, menu a tendina, caselle di controllo.
- Grafici: a barre, a linee, a torta e una serie di altri tipi.
- Più schede.
- **Commenti alle celle** e modifica simultanea da parte di più utenti.
- **Importazione** da CSV, Google Sheets ed Excel. **Esportazione** in .xlsx o CSV, oppure "Invia a" un'app partner.
- Cronologia versioni con ripristino.

### Il tetto rigido

**Un foglio contiene fino a 100.000 celle.**

Questo numero merita una pausa, perché chi lavora con i fogli di calcolo legge "100.000" come "va bene" e spesso non lo è. 100.000 celle sono una **tabella da 20 colonne e 5.000 righe**. Un anno di dati giornalieri su 20 metriche sono 7.300 celle — comodo. Un mese di esportazioni per singola transazione di un negozio di medie dimensioni, no. E il limite riguarda le *celle*, quindi anche le colonne che sembrano vuote ma che hai formattato contano contro di te.

Prima di spostare un flusso di lavoro, fai il conto: colonne × righe, per scheda, sommate.

### Cosa non è supportato

Questo elenco è il vero criterio di decisione, quindi eccolo per intero. Mancano dalla beta:

| Categoria | Non disponibile |
| --- | --- |
| **Manipolazione dei dati** | Tabelle pivot, **trova e sostituisci**, ordinamento su più colonne, viste filtrate, menu a tendina a selezione multipla |
| **Governance** | Intervalli protetti |
| **Esportazione** | Esportazione in PDF |
| **Funzioni avanzate di Excel** | Macro, VBA, Power Query, DAX, layout di stampa |
| **Aggiornamento dei dati** | **Sheets non può leggere dati in tempo reale dalle app collegate** |
| **Mobile** | Solo accesso di base in **sola lettura** |

Tre di queste meritano una menzione specifica.

**Niente trova e sostituisci.** Non è una funzione avanzata, è `Ctrl+H`. La sua assenza dice onestamente a che punto è la beta: è un foglio che costruisci e su cui ragioni insieme a Claude, non uno in cui fai interventi meccanici in blocco. La risposta prevista è *chiedere a Claude* di fare la modifica — cosa che funziona, ed è più lenta e meno deterministica della scorciatoia da tastiera.

**Niente intervalli protetti.** Unito alla modifica multiutente e a un agente che scrive nelle celle, ottieni un documento condiviso in cui nulla si può bloccare. Per un tracker di pianificazione va bene. Per un foglio che alimenta una decisione, parti dal presupposto che qualsiasi cella possa cambiare.

**Niente dati in tempo reale dalle app collegate.** Vedi la sezione successiva — è il singolo fatto architetturale più importante su Sheets.

<Callout type="warning" items={[
  "Il ripristino della cronologia versioni è distruttivo. Ripristinare una versione precedente di un foglio rimuove anche tutte le modifiche fatte dopo quel punto — comprese quelle dei tuoi collaboratori. In un foglio che più persone modificano in tempo reale, 'faccio solo un passo indietro' è un'azione di gruppo, non un annulla personale.",
]} />

## Sheets e Claude Data hanno modelli di dati opposti

I due sono usciti lo stesso giorno e si confondono facilmente. Sono costruiti su presupposti opposti, e scegliere quello sbagliato è l'errore più costoso a disposizione qui.

| | **Claude Sheets** | **Claude Data** |
| --- | --- | --- |
| Dove vivono i numeri | **Nel foglio.** Digitati, importati o scritti da Claude | **Nel tuo data warehouse o CRM.** Claude lo interroga |
| Aggiornamento | Un'**istantanea**. Non può leggere dati in tempo reale dalle app collegate | **In tempo reale**, con cache e frequenza di aggiornamento configurabile |
| Di chi ci si può fidare | Di chi era nella stanza | Del tuo team dati, tramite **definizioni di query certificate** |
| Modello di modifica | Chiunque modifica qualsiasi cella | Definito dalle query; i visualizzatori possono essere limitati a query specifiche |
| Adatto a | Tracker, budget, piani, analisi una tantum, modelli di prova | Reportistica, metriche su cui tutti devono concordare, data storytelling |

L'indizio è la funzione delle **query certificate** in Claude Data: il tuo team dati può certificare le query che tutti dovrebbero usare, proprio perché due dashboard non siano in disaccordo sullo stesso numero. È un meccanismo di governance. Sheets non ha nulla di equivalente, per scelta — è un documento, e i documenti si disallineano.

Quindi: se il numero deve essere lo stesso domani e per tutti, appartiene a **Claude Data**. Se stai ancora capendo qualcosa, appartiene a **Sheets**. La nostra pagina [Claude Dashboards e Claude Motion](/docs/claude-app/dashboards-and-motion) tratta in profondità il lato warehouse — nota che il nome "Dashboards" in quella pagina ora è **Claude Data**, e le restrizioni di piano della beta descritte lì sono state tolte con la GA.

## Il vuoto di conformità

Per Sheets, Anthropic dichiara che **HIPAA, CMEK e ZDR non sono ancora supportati** — un limite della beta. Whiteboards ha la restrizione corrispondente: non disponibile per le organizzazioni HIPAA-ready e non coperto dalle configurazioni zero-data-retention.

Leggilo con chiarezza. Le organizzazioni con più problemi legati ai fogli di calcolo — ospedali, cliniche, assicurazioni, chiunque sia sotto un BAA — e le aziende attente alla sicurezza che hanno negoziato la zero data retention sono proprio quelle che **non possono ancora usare queste due superfici**. Se la tua organizzazione è HIPAA-ready o su ZDR, il riquadro potrebbe non comparire, e se compare, usarlo sarebbe fuori dall'accordo sotto cui credi di operare. Verifica con chi gestisce quel contratto prima di inserire dati reali.

## Claude Whiteboards: una superficie per pensare, volutamente isolata

Una lavagna è un artifact su cui lavorate insieme tu, i tuoi colleghi e Claude. **Detti uno sfogo di idee** al microfono, oppure scrivi, oppure disegni — e Claude raggruppa le idee affini, mette in ordine i passaggi, collega le dipendenze e lo disegna come forme e frecce. La dettatura supporta **25 lingue**, tra cui inglese, francese, tedesco, spagnolo, cinese, giapponese e coreano.

Quando la struttura si assesta, Claude trasforma la lavagna in un documento o in una presentazione.

<Steps
  items={[
    {title: "Avviala", body: "Chiedilo in qualsiasi chat ('avvia una lavagna per pianificare il lancio del nostro prodotto'), oppure apri la scheda Artifacts e scegli il riquadro Whiteboards."},
    {title: "Scarica, non organizzare", body: "Detta o incolla tutto in modo non strutturato. Il valore sta nel fatto che sia Claude a raggruppare e ordinare — arrivare con un elenco già ordinato spreca la funzione."},
    {title: "Lavoraci dal vivo", body: "Tutti quelli su una lavagna la modificano contemporaneamente e possono riorganizzare ciò che c'è. Puoi seguire un collega per vedere cosa sta guardando."},
    {title: "Condividila", body: "Invita via e-mail. Invitare persone esterne alla tua organizzazione richiede prima di abilitare un'impostazione dell'organizzazione (Team/Enterprise)."},
    {title: "Convertila", body: "Chiedi a Claude di trasformare la lavagna in un documento o in una presentazione, invia a Lucid, Miro o Zoho Vani, oppure esporta un PNG."},
  ]}
/>

I due limiti che determinano come la usi:

**Non puoi importare nulla in una lavagna.** Nessun diagramma esistente, nessun file. Parte vuota e cresce da ciò che viene detto su di essa. L'esportazione è un PNG o un passaggio a un partner; non c'è andata e ritorno.

**Claude non vede le tue app collegate da una lavagna.** Lavora solo sul contenuto della lavagna stessa. Quindi la lavagna è una stanza chiusa: niente warehouse, niente Jira, niente Drive. È un vincolo reale e, probabilmente, quello giusto per una superficie di brainstorming — ma significa che "porta sulla lavagna i numeri dell'ultimo trimestre" è una cosa che fai a mano.

Whiteboards funziona su **web, Claude Desktop e Claude Mobile** e consuma i normali limiti di utilizzo del tuo piano come qualsiasi altra funzione di Claude.

## Claude Meetings: la regola dell'uscita automatica

Claude entra in una chiamata **Google Meet** come partecipante visibile — il supporto ad altre piattaforme è descritto come successivo. Durante la chiamata può abbozzare il piano di cui si discute, disporre una timeline su una lavagna, rispondere alle domande nella chat della riunione e attingere alle app di lavoro collegate per recuperare, per esempio, le cifre dell'anno scorso.

Il dettaglio di progettazione da conoscere prima di usarlo:

<Callout type="key" items={[
  "Claude si identifica come partecipante e pubblica un avviso nella chat della riunione — non è mai un ascoltatore silenzioso.",
  "Non entra in chiamate con ospiti esterni a meno che un admin non l'abbia autorizzato.",
  "Se un ospite esterno entra in una chiamata in cui Claude è già presente, Claude esce automaticamente."
]} />

Quella terza regola è quella che nella pratica sorprenderà un team. Sei a 25 minuti da una chiamata interna di pianificazione con Claude che costruisce il piano dal vivo, entra un cliente o un collaboratore esterno e **Claude esce da solo.** Il comportamento predefinito tutela la privacy ed è difendibile — ma se conduci una chiamata a cui persone esterne potrebbero unirsi, non rendere la presenza di Claude determinante per il risultato. Salva l'artifact prima che la composizione della stanza possa cambiare.

## Interactive connectors: un meccanismo diverso, non un elenco più lungo

Sono arrivati insieme a quanto sopra e si archiviano facilmente nel posto sbagliato. I [connettori](/docs/claude-app/connectors) che hai già si basano sul Model Context Protocol: Claude **recupera contesto** da un'app. Gli **interactive connectors** incorporano l'applicazione del partner **dentro l'interfaccia di Claude**, così ci lavori senza cambiare scheda — e arrivano con competenze (skill) integrate, per cui un commerciale può prepararsi a una chiamata o un contabile può lavorare sui bilanci sul posto.

Citati al lancio: **Adobe, Atlassian, NetSuite**, più **Salesforce** e **Workday** in beta. **Claude auto-connect** è in beta sui piani Team ed Enterprise idonei.

La distinzione conta quando decidi dove vive un flusso di lavoro: un connettore di recupero significa che Claude legge la tua app; un interactive connector significa che la tua app ora è un pannello dentro Claude.

## Scegliere tra le cinque superfici degli artifact

<Steps
  items={[
    {title: "Numeri che devono concordare in tutta l'azienda", body: "Claude Data. Query certificate, aggiornamento in tempo reale, visualizzatori limitati. È l'unica delle cinque con una storia di governance."},
    {title: "Numeri che stai elaborando", body: "Claude Sheets — se il risultato sta in 100.000 celle, non richiede nessuna delle undici funzionalità non supportate e la tua organizzazione non è HIPAA-ready né su ZDR."},
    {title: "Una struttura che non hai ancora", body: "Claude Whiteboards. Non strutturato in ingresso, raggruppato e ordinato in uscita, poi convertito in documento o presentazione. Accetta che non possa vedere gli altri tuoi sistemi."},
    {title: "Una narrazione per altre persone", body: "Claude Docs o Slides — fuori dalla beta dall'8 ottobre 2026 e su ogni piano, Free compreso. Spesso la destinazione giusta per l'output di una lavagna."},
    {title: "Analisi vera su volumi veri", body: "Ancora Excel, Sheets o un notebook. Esporta .xlsx o CSV da Claude Sheets e finisci il lavoro dove esistono tabelle pivot e Power Query."},
  ]}
/>

<PromptCard title="Ottieni un foglio utilizzabile al primo colpo invece che al terzo">
{`Build me a <WHAT IT IS> in a sheet.

Purpose: <THE DECISION THIS SHEET HAS TO SUPPORT>
Tracked per row: <THE UNIT — one campaign, one candidate, one invoice>
Columns I need: <LIST, with the type of each: text / date / currency / dropdown / checkbox / formula>
Dropdowns: <FIELD> should be a single-select from <OPTIONS>
Calculations: <WHAT SHOULD BE A FORMULA RATHER THAN TYPED>
Conditional formatting: flag <CONDITION> so it's visible at a glance
Tabs: <ONE TAB PER…>, plus a summary tab that reads from the others
Size: roughly <N> rows to start

Constraints you must respect:
- Stay under 100,000 cells total across all tabs.
- Use only single-select dropdowns (multi-select isn't supported).
- Don't rely on pivot tables, filter views or multi-column sort — build any summary as
  formulas on a dedicated tab instead.
- Every number I'll type by hand goes in one clearly-labeled input area; everything
  derived is a formula referencing it.

Tell me the cell count when you're done.`}
</PromptCard>

Due motivi per cui quel prompt è fatto così. Nominare la decisione che il foglio deve supportare è ciò che trasforma una tabella generica nelle colonne giuste — l'indicazione di Anthropic stessa è dire a cosa *serve* il foglio e cosa vuoi tracciare. E dichiarare in anticipo i vincoli della beta impedisce a Claude di proporre un riepilogo a forma di tabella pivot che poi devi disfare.

<Flashcards
  cards={[
    {front: "Limite di celle di Claude Sheets", back: "100.000 celle per foglio — circa una tabella da 20 colonne e 5.000 righe. Il limite conta le celle, non le righe, e le colonne formattate ma vuote contano."},
    {front: "Funzioni nella beta di Sheets", back: "144. Un sottoinsieme deliberato, non la libreria di Excel."},
    {front: "Non presente nella beta di Sheets", back: "Tabelle pivot, trova e sostituisci, ordinamento su più colonne, viste filtrate, menu a tendina a selezione multipla, intervalli protetti, esportazione PDF, macro, VBA, Power Query, DAX, layout di stampa."},
    {front: "Sheets contro Claude Data", back: "Sheets contiene un'istantanea e non può leggere dati in tempo reale dalle app collegate. Claude Data interroga il tuo warehouse o CRM in tempo reale, con cache e definizioni di query certificate."},
    {front: "Query certificate", back: "Una funzione di Claude Data: il team dati certifica le query che tutti dovrebbero usare, così due dashboard non possono essere in disaccordo sullo stesso numero. Sheets non ha un equivalente."},
    {front: "Vuoto di conformità (beta)", back: "HIPAA, CMEK e ZDR non sono ancora supportati per Sheets; Whiteboards non è disponibile per le organizzazioni HIPAA-ready e non è coperto dalle configurazioni zero-data-retention."},
    {front: "Predefinito su Enterprise", back: "Sheets e Whiteboards sono DISATTIVATI su Enterprise finché un owner non li abilita nelle impostazioni dell'organizzazione. Sui piani Team sono attivi per impostazione predefinita."},
    {front: "Ripristino della cronologia versioni", back: "Ripristinare una versione precedente di un foglio rimuove anche tutte le modifiche fatte dopo quel punto — compreso il lavoro dei collaboratori."},
    {front: "Importazione in Whiteboard", back: "Non esiste. Le lavagne partono vuote e crescono da ciò che viene detto su di esse; Claude inoltre non può leggere il contesto delle app collegate da una lavagna. L'esportazione è PNG, oppure invio a Lucid / Miro / Zoho Vani."},
    {front: "Uscita automatica di Claude Meetings", back: "Claude non entra in chiamate con ospiti esterni a meno che un admin non lo autorizzi, ed esce automaticamente da una chiamata in cui è già presente se entra un ospite esterno."},
    {front: "Interactive connectors", back: "App di partner incorporate nell'interfaccia di Claude (Adobe, Atlassian, NetSuite; Salesforce e Workday in beta), con skill integrate — a differenza dei connettori MCP, che recuperano contesto da un'app."},
    {front: "Claude Data", back: "Il nome GA di quella che era Claude Dashboards. Rinominata perché le aziende usano i propri dati in modo più ampio delle dashboard. Tutti i piani a pagamento; predefinito su Enterprise dal 19 novembre 2026."},
  ]}
/>

<Quiz
  questions={[
    {
      q: "Qual è il limite rigido di capacità di un foglio Claude Sheets?",
      options: ["1 milione di celle, come Google Sheets", "100.000 celle", "10.000 righe", "Non c'è un limite documentato"],
      answer: 1,
      explain: "100.000 celle per foglio. È circa una tabella da 20 colonne e 5.000 righe — e il limite conta le celle su tutte le schede, quindi fai colonne × righe prima di migrare un flusso di lavoro.",
    },
    {
      q: "Il tuo team ha bisogno di un solo numero di ricavi su cui ogni dashboard concordi, aggiornato dal warehouse. Quale superficie?",
      options: [
        "Claude Sheets, con un CSV importato",
        "Claude Whiteboards",
        "Claude Data — interroga il warehouse in tempo reale e supporta definizioni di query certificate",
        "Claude Slides",
      ],
      answer: 2,
      explain: "Claude Data è l'unica di queste con una storia di governance: il team dati certifica le query che tutti dovrebbero usare, proprio perché due dashboard non siano in disaccordo. Sheets contiene un'istantanea e non può leggere dati in tempo reale dalle app collegate.",
    },
    {
      q: "Quale di queste NON è disponibile nella beta di Claude Sheets?",
      options: ["Formattazione condizionale", "Menu a tendina e caselle di controllo", "Trova e sostituisci", "Commenti alle celle"],
      answer: 2,
      explain: "Manca il trova e sostituisci, insieme a tabelle pivot, ordinamento su più colonne, viste filtrate, menu a tendina a selezione multipla, intervalli protetti ed esportazione PDF. Formattazione condizionale, menu a tendina, caselle di controllo e commenti ci sono tutti.",
    },
    {
      q: "Sei su Enterprise e non vedi nessun riquadro Sheets nella scheda Artifacts. Qual è il motivo più probabile?",
      options: [
        "Sheets non è disponibile su Enterprise",
        "Sheets e Whiteboards sono disattivati per impostazione predefinita su Enterprise finché un owner non li abilita nelle impostazioni dell'organizzazione",
        "Devi passare a Ultra",
        "La funzione richiede l'app desktop",
      ],
      answer: 1,
      explain: "Enterprise ha entrambe le beta disattivate per impostazione predefinita; i piani Team le hanno attive. Claude Data è l'eccezione — è andato in GA e si attiva per impostazione predefinita su Enterprise dal 19 novembre 2026.",
    },
    {
      q: "Claude è in una chiamata Google Meet e sta abbozzando un piano, poi entra un ospite esterno. Cosa succede?",
      options: [
        "Claude resta ma smette di scrivere",
        "Claude chiede all'organizzatore il permesso di continuare",
        "Claude esce automaticamente dalla chiamata",
        "Non cambia nulla",
      ],
      answer: 2,
      explain: "Claude non entra in chiamate con ospiti esterni a meno che un admin non lo autorizzi, ed esce da solo se uno entra in una chiamata in cui è già presente. Salva l'artifact prima che la composizione della stanza possa cambiare.",
    },
    {
      q: "La tua organizzazione è HIPAA-ready. Puoi usare Claude Sheets e Whiteboards?",
      options: [
        "Sì, entrambi sono coperti come qualsiasi altra funzione di Claude",
        "No — HIPAA, CMEK e ZDR non sono ancora supportati per Sheets, e Whiteboards non è disponibile per le organizzazioni HIPAA-ready",
        "Solo Sheets, non Whiteboards",
        "Solo con un addendum firmato per ogni foglio",
      ],
      answer: 1,
      explain: "È la lacuna più netta del lancio: le organizzazioni con più problemi legati ai fogli di calcolo sono quelle attualmente escluse. Verifica con chi gestisce il tuo accordo BAA o ZDR prima di inserire dati reali in una delle due superfici.",
    },
  ]}
/>

## Fonti e letture di approfondimento

- [Get started with Claude Sheets](https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets) — Centro assistenza di Anthropic. Fonte per le 144 funzioni, il limite di 100.000 celle, l'elenco delle funzionalità non supportate, la disponibilità per piano e le note di conformità.
- [Get started with Claude Whiteboards](https://support.claude.com/en/articles/18324319-get-started-with-claude-whiteboards) — Centro assistenza di Anthropic. Lingue di dettatura, collaborazione e condivisione, destinazioni di esportazione, restrizioni su importazione e app collegate.
- [Claude Whiteboards, Claude Sheets, and Claude Data](https://claude.com/resources/articles/sheets-whiteboards-data) — articolo di lancio di Anthropic. Il cambio di nome da Dashboards a Claude Data e le ragioni, le query certificate, le date della GA.
- [Working with Claude Sheets, Whiteboards, and Interactive Connectors](https://claude.com/resources/articles/more-ways-to-work-with-claude-sheets-whiteboards-and-interactive-connectors) — il meccanismo degli interactive connectors e l'elenco dei partner al lancio.
- [Anthropic launches Claude Meetings](https://techcrunch.com/2026/11/10/anthropic-launches-claude-meetings-to-turn-workplace-discussions-into-plans-and-tasks/) — TechCrunch, 10 novembre 2026. Google Meet, l'auto-identificazione e il comportamento di uscita automatica, e l'affermazione della beta Team/Enterprise che contrasta con il "in arrivo" di Anthropic.
- [What are artifacts and how do I use them?](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) — il framework degli artifact in cui rientrano tutte queste superfici.

## Prossimi passi

- [Claude Dashboards e Claude Motion](/docs/claude-app/dashboards-and-motion) — il lato warehouse in profondità, ora in distribuzione come **Claude Data**.
- [Artifacts: output dal vivo ed eseguibili](/docs/claude-app/artifacts) — il pannello in cui si visualizzano tutte queste superfici, e il resto dei modelli.
- [Connettori](/docs/claude-app/connectors) — i connettori di recupero basati su MCP che gli interactive connectors affiancano, non sostituiscono.

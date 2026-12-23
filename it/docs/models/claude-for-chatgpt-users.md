# Passare da ChatGPT a Claude

> Source: https://derob98.github.io/ailmanac/it/docs/models/claude-for-chatgpt-users · AILmanac (CC BY 4.0) · last verified 2026-12-23

Passare da ChatGPT a Claude senza ricominciare da zero: cosa si trasferisce (memoria, istruzioni, Projects, Custom GPTs, cronologia delle chat), cosa va ricostruito a mano, il flusso ufficiale di importazione della memoria e un piano di migrazione di un'ora.

<LevelBadge level="beginner" />

Usi ChatGPT da un anno o più. Conosce il tuo lavoro, il tuo tono, i progetti a cui torni di continuo. Cambiare sembra voler dire perdere tutto questo. Quasi sempre non è così. **Una parte** si sposta con un'importazione ufficiale, un'altra la ricostruisci in una decina di minuti, e una (la cronologia completa delle chat) non si sposta affatto. Sapere quale è quale è l'intera migrazione.

<Callout type="objectives" items={[
  "Sapere quali risorse di ChatGPT si trasferiscono in automatico, quali si ricostruiscono e quali restano indietro",
  "Eseguire il flusso ufficiale di importazione della memoria di Claude e controllare cosa ha davvero conservato",
  "Trasformare istruzioni personalizzate, Projects e Custom GPTs nei rispettivi equivalenti di Claude",
  "Fare il backup dell'intera cronologia di ChatGPT prima di disdire qualsiasi cosa",
]} />

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
Il centro assistenza di Anthropic elenca l'importazione della memoria per i piani Free, Pro, Max, Ultra, Team ed Enterprise sul web e in Claude Desktop, tranne le organizzazioni Enterprise che usano ancora la vecchia esperienza di memoria. Anthropic definisce l'importazione **sperimentale**: Claude "may not always successfully incorporate imported memories" (potrebbe non incorporare sempre con successo le memorie importate). I nomi dei menu differiscono tra il layout aggiornato delle Impostazioni (**Settings → Your Claude**) e quello precedente (**Settings → Memory**). Piani e menu cambiano: controlla la pagina collegata prima di fare affidamento su di essi.
</VerifyNote>

## La mappa della migrazione

Ogni risorsa di ChatGPT rientra in uno di tre gruppi:

| Cosa hai in ChatGPT | Dove finisce in Claude | Come si sposta |
| --- | --- | --- |
| **Memoria** (ciò che ChatGPT ha imparato su di te) | La [memoria](/docs/claude-app/memory) di Claude | **Importazione ufficiale**: prompt di esportazione in ChatGPT, incolla in Claude |
| **Istruzioni personalizzate** | **Instructions** in Settings → Your Claude ([istruzioni personalizzate](/docs/claude-app/custom-instructions)) | **Copia-incolla**: circa 2 minuti |
| **Projects** (file + istruzioni) | I [Projects](/docs/claude-app/projects) di Claude (conoscenza + istruzioni del progetto) | **Ricostruzione**: ricarica i file, incolla le istruzioni |
| **Custom GPTs** | Un **Project** di Claude (per una persona con file di riferimento) o una **Skill** (per una procedura ripetibile) | **Ricostruzione**: incolla le istruzioni del GPT, ricarica i suoi file di conoscenza |
| **GPT Actions** (chiamate ad API esterne) | [Connettori](/docs/claude-app/connectors) (MCP) | **Ricostruzione**: trova o configura un connettore per lo stesso servizio |
| **Canvas** | [Artifacts](/docs/claude-app/artifacts) | Niente da spostare: è la stessa idea |
| **Cronologia completa delle chat** | Non importata | **Resta indietro**: esportala come backup e conservala |

Quindi l'importazione copre la prima riga, e solo quella. Tutto il resto tocca a te, ed è per lo più copia-incolla.

```mermaid
flowchart LR
  A[ChatGPT] --> B[Memory]
  A --> C[Custom instructions]
  A --> D[Projects and Custom GPTs]
  A --> E[Chat history]
  B -->|official import| F[Claude memory]
  C -->|copy-paste| G[Instructions in Settings]
  D -->|rebuild| H[Claude Projects or Skills]
  E -->|data export| I[Local backup only]
```

## Passo 0: fai il backup di ChatGPT prima di toccare qualsiasi cosa

Fallo per primo, anche se pensi che non lo guarderai mai. Le tue vecchie chat sono l'unica risorsa che nessuna importazione porta con sé, e non si recuperano dopo aver eliminato l'account.

<Steps items={[
  {title: "Richiedi l'esportazione", body: "Sul web: menu del profilo → Settings → Data controls → sotto Export data, seleziona Export, poi Confirm export. Le app iOS e Android hanno la stessa opzione in Data controls."},
  {title: "Aspetta l'email (può richiedere giorni)", body: "OpenAI dice che le esportazioni possono impiegare fino a 7 giorni ad arrivare, e il link per il download scade 24 ore dopo la ricezione. Scaricala appena arriva, restando connesso con lo stesso account."},
  {title: "Controlla che lo ZIP si apra", body: "Le tue conversazioni sono salvate come JSON dentro lo ZIP, e le esportazioni più grandi le dividono in più file numerati. Se lo ZIP non si estrae, OpenAI suggerisce di richiedere i dati tramite il suo Privacy Portal."},
  {title: "Tienilo privato", body: "L'esportazione contiene tutto ciò che hai mai scritto in ChatGPT. Conservala come un file di password, non in una cartella condivisa."},
]} />

<VerifyNote lastVerified="2026-12-23" source="https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data">
Centro assistenza di OpenAI: l'esportazione in autonomia è disponibile su ChatGPT Free, Go, Plus, Pro e sugli workspace Edu idonei, ma **non** su ChatGPT Business, Enterprise o sugli workspace ChatGPT for Healthcare, dove devi chiedere al proprietario del workspace. Un'esportazione non può ripristinare chat che hai già eliminato.
</VerifyNote>

:::tip[La tua cronologia resta utile in Claude, ma in modo selettivo]
In Claude non esiste un pulsante "importa tutte le mie chat". Ma alcune vecchie conversazioni possono valere molto: il lungo thread in cui hai definito i prezzi, o quello con le tue regole di editing. Copiale in un file di testo e aggiungilo alla conoscenza del Project di Claude pertinente. Non caricare l'intera esportazione. Un enorme mucchio di vecchie chat dà a Claude molto rumore e pochissimo segnale.
:::

## Passo 1: importa la memoria (5 minuti)

Claude ha un flusso integrato per questo. Non devi scrivere tu il prompt di esportazione: lo fornisce Claude, e chiede all'altro assistente di elencare tutto ciò che ha memorizzato su di te in un unico blocco di codice.

<Steps items={[
  {title: "Apri il flusso di importazione in Claude", body: "Settings → Your Claude (o Settings → Memory nel layout precedente) → Import. Mostra il prompt di esportazione consigliato da Anthropic e una casella di testo."},
  {title: "Esegui quel prompt in ChatGPT", body: "Incollalo in una nuova chat di ChatGPT. Leggi l'output prima di copiarlo: è l'occasione per eliminare ciò che è sensibile o superato, come un vecchio lavoro o il tuo indirizzo di casa."},
  {title: "Incolla il risultato in Claude", body: "Incolla nella casella di testo e seleziona Add to memory. Claude estrae le informazioni chiave e le salva come singole voci di memoria che puoi rivedere nel pannello della memoria."},
  {title: "Controlla cosa ha davvero conservato", body: "Seleziona See what Claude learned about you, oppure chiedi in una nuova chat: \"I updated my memory. What did you learn about me?\" Confronta la risposta con ciò che hai incollato."},
]} />

Cosa aspettarsi dal controllo:

- **I dettagli di lavoro restano, le curiosità personali forse no.** Anthropic dice che la memoria di Claude si concentra su argomenti legati al lavoro, quindi Claude può scartare dettagli personali che non c'entrano col lavoro. È voluto, non un difetto.
- **Manca qualcosa che conta?** Aggiungilo a mano: in Settings → Your Claude, seleziona Open accanto alla memoria di Claude e usa la casella "Tell Claude what to change", oppure chiedilo direttamente a Claude in chat.
- **Anche le importazioni possono fallire.** La funzione è etichettata come sperimentale. Se una correzione da ChatGPT è importante ("non arrotondare mai i numeri nei riepiloghi finanziari"), non fidarti della memoria per portarla con sé. Mettila nelle istruzioni (Passo 2), dove vale per ogni chat.

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
Lo stesso articolo di assistenza copre la direzione inversa. Puoi chiedere a Claude di scrivere parola per parola le sue memorie su di te oppure, sul web e in Claude Desktop, scaricarle come .zip di file Markdown da Settings → Your Claude → Export memory. Sui piani Team ed Enterprise l'opzione compare solo se l'organizzazione consente ai membri di esportare i propri dati. Quindi non sei vincolato: il passaggio funziona in entrambe le direzioni.
</VerifyNote>

## Passo 2: sposta le istruzioni personalizzate (2 minuti)

Le istruzioni personalizzate di ChatGPT corrispondono alle **Instructions** di Claude valide per tutto l'account: Settings → Your Claude → Instructions (chiamate "Instructions for Claude" nel layout precedente). Anthropic dice che ciò che inserisci lì vale per tutte le tue conversazioni con Claude.

Non incollare alla cieca. Le istruzioni scritte per ChatGPT spesso includono espedienti per abitudini di ChatGPT che magari non ti servono più, e ogni regola superflua rende più difficile seguire le altre. Fai fare prima a Claude un passaggio di pulizia:

<PromptCard title="Clean up ChatGPT custom instructions for Claude">{`Below are the custom instructions I used in ChatGPT. I'm moving them into
Claude's account-wide Instructions.

1. Keep everything about who I am, what I work on, and how I want answers
   formatted.
2. Flag any rule that looks like a workaround for one specific assistant's
   quirks, and ask me whether I still want it.
3. Merge duplicates and resolve contradictions (ask me if unsure).
4. Return the final version as plain text, under 200 words.

<chatgpt_instructions>
[paste your ChatGPT custom instructions here]
</chatgpt_instructions>`}</PromptCard>

I tag `<chatgpt_instructions>` non hanno nulla di magico. Segnano soltanto con chiarezza dove inizia e dove finisce il testo incollato, un'abitudine che funziona bene con Claude ([tag XML](/docs/prompting/xml-tags)).

## Passo 3: ricostruisci Projects e Custom GPTs (10 minuti ciascuno)

### Un Project di ChatGPT → un Project di Claude

Sono quasi la stessa cosa: un workspace con file, istruzioni e chat propri. Crea un Project di Claude, carica gli stessi file nella sua conoscenza e incolla le istruzioni del Project in **Set project instructions**. Una differenza da conoscere: Anthropic precisa che il contesto **non è condiviso tra le chat** di un Project di Claude, a meno che non sia nella conoscenza del progetto, quindi tutto ciò che una chat scopre e serve alla successiva va messo in un file di conoscenza.

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/9517075-what-are-projects">
I Projects sono disponibili su tutti i piani, incluso Free, dove puoi crearne fino a cinque. Una versione ridisegnata (una conversazione che divide il lavoro in thread cloud paralleli) è in distribuzione in beta su Pro, Max e Ultra, con i proprietari Team ed Enterprise che controllano se è attiva. I passaggi di questa pagina descrivono i Projects classici. Vedi [Projects](/docs/claude-app/projects) per entrambe le versioni.
</VerifyNote>

### Un Custom GPT → un Project o una Skill

Un Custom GPT riunisce tre cose: istruzioni, file di conoscenza e talvolta Actions. In Claude si dividono a seconda di *a cosa serviva* il GPT:

- **Una persona con materiale di riferimento** ("il nostro editor di brand voice che conosce la nostra guida di stile") → un **Project**. Le istruzioni del GPT diventano le istruzioni del progetto; i suoi file di conoscenza diventano la conoscenza del progetto.
- **Una procedura ripetibile** ("trasforma gli appunti di una riunione nel nostro formato di riepilogo standard") → una **Skill**. Anthropic descrive le skill come cartelle di istruzioni, script e risorse che Claude carica quando sono pertinenti al compito. Non serve aprire una chat speciale: Claude la attiva da solo. Vedi [Skills e plugin](/docs/power-user/skills-and-plugins).
- **Actions che chiamano un'API esterna** → un [connettore](/docs/claude-app/connectors). Non esiste una conversione automatica. Se esiste un connettore per lo stesso servizio, usalo. Altrimenti è un compito da sviluppatore ([MCP](/docs/api/mcp)).

Se il GPT l'hai creato tu, le sue istruzioni sono nella scheda Configure dell'editor dei GPT. Copiale prima di disdire l'abbonamento. (OpenAI comunque sta ritirando i Custom GPTs a favore dei plugin, vedi [ChatGPT per utenti Claude](/docs/models/chatgpt-for-claude-users).)

<PromptCard title="Convert a Custom GPT's instructions into Claude project instructions">{`Here are the instructions from a Custom GPT I built in ChatGPT. Rewrite them
as Claude project instructions:

- Keep the role, the audience, the output format and every hard rule.
- Remove references to GPT-specific features (Actions, the GPT store,
  "conversation starters").
- If the instructions assume files I uploaded, list which files I should
  add to the project knowledge.
- If this is really a repeatable step-by-step procedure rather than a
  persona, tell me it would work better as a Skill, and why.

<gpt_instructions>
[paste the GPT's instructions here]
</gpt_instructions>`}</PromptCard>

## Passo 4: le abitudini che cambiano

Le tue competenze di prompting si trasferiscono quasi tutte: contesto chiaro, esempi e un formato di output dichiarato funzionano su ogni modello. La [guida al porting](/docs/models/porting-prompts-across-models) copre i dettagli. Alcune cose sembrano diverse nella prima settimana:

- **Scegli il modello in base al lavoro, non al nome.** L'app di Claude ha il proprio selettore di modello, e la gamma cambia. Guarda [Quale Claude dovrei usare?](/docs/start-here/which-claude) e [modelli e prezzi](/docs/whats-new/models-and-pricing) invece di associare "il modello che usavo in ChatGPT" a un nome di Claude.
- **Dagli il documento intero.** Se prima spezzavi i file lunghi per ChatGPT, prova prima a incollare o caricare tutto. Vedi [contesto lungo](/docs/prompting/long-context) per come strutturarlo.
- **Chiedi l'artifact.** Dove apriresti Canvas, chiedi a Claude un documento, una pagina o una piccola app e si apre come [artifact](/docs/claude-app/artifacts) su cui puoi iterare.
- **I limiti di utilizzo funzionano diversamente.** I piani di Claude misurano l'uso a modo loro, quindi una routine intensa di ChatGPT può raggiungere i limiti in momenti diversi. Vedi [piani e fatturazione](/docs/claude-app/plans-and-billing).

## La tua checklist di migrazione di un'ora

<Steps items={[
  {title: "Minuto 0: richiedi l'esportazione dei dati di ChatGPT", body: "Può impiegare giorni ad arrivare, quindi parti da qui e continua a lavorare."},
  {title: "Minuto 5: importa la memoria", body: "Settings → Your Claude → Import, esegui il prompt in ChatGPT, rivedi e oscura, incolla di nuovo, poi chiedi a Claude cosa ha imparato."},
  {title: "Minuto 15: sposta le istruzioni personalizzate", body: "Puliscile con il prompt qui sopra e incollale in Instructions."},
  {title: "Minuto 20: ricostruisci i due o tre Projects o GPT che usi di più", body: "Non tutti. Ricostruisci quelli che hai aperto la settimana scorsa. Gli altri possono aspettare finché non ti mancano davvero."},
  {title: "Settimana 1: usali affiancati", body: "Tieni ChatGPT per una settimana. Ogni volta che Claude sbaglia qualcosa che ChatGPT faceva bene, trova l'istruzione, il file o la memoria mancante e aggiungila."},
  {title: "Quando arriva l'esportazione: scaricala entro 24 ore", body: "Controlla che si apra e conservala in privato. Solo dopo disdici o elimina qualcosa lato ChatGPT."},
]} />

<Quiz questions={[
  {q: "Quale risorsa di ChatGPT porta con sé il flusso di importazione ufficiale di Claude?", options: ["La tua cronologia completa delle chat", "La tua memoria: ciò che l'assistente ha imparato su di te", "I tuoi Custom GPTs", "I tuoi Projects e i loro file"], answer: 1, explain: "L'importazione integrata copre solo la memoria. Istruzioni, Projects e Custom GPTs si ricostruiscono con il copia-incolla, e la cronologia delle chat resta nell'esportazione dei dati di ChatGPT."},
  {q: "Importi la memoria e Claude non menziona il tuo hobby di restaurare biciclette d'epoca. Qual è la ragione probabile?", options: ["L'importazione è fallita e va ripetuta", "La memoria di Claude si concentra su argomenti di lavoro, quindi può non conservare dettagli personali non correlati", "I piani gratuiti non possono importare la memoria", "La memoria si aggiorna solo dopo 30 giorni"], answer: 1, explain: "Anthropic dice che la memoria di Claude è pensata per concentrarsi su argomenti di lavoro e può non conservare dettagli personali importati che non c'entrano col lavoro. Aggiungilo a mano se è importante."},
  {q: "Un Custom GPT trasforma gli appunti di una riunione nel formato di riepilogo standard del tuo team. Qual è il suo miglior equivalente in Claude?", options: ["Una voce di memoria", "Una Skill, perché è una procedura ripetibile", "Uno stile", "Un connettore"], answer: 1, explain: "Una procedura ripetibile passo per passo si adatta a una Skill, che Claude carica quando il compito lo richiede. Una persona con file di riferimento si adatta meglio a un Project."},
]} />

<Callout type="takeaways" items={[
  "Inizia dall'esportazione dei dati di ChatGPT. È l'unica copia della tua cronologia, può impiegare giorni ad arrivare e il link scade dopo 24 ore.",
  "La memoria si sposta con l'importazione ufficiale. Rivedi e oscura l'esportazione prima di incollarla, poi chiedi a Claude cosa ha imparato.",
  "Istruzioni personalizzate, Projects e Custom GPTs si spostano con copia-incolla più un prompt di pulizia. Ricostruisci solo quelli che usi davvero.",
  "Ciò che deve valere sempre va nelle Instructions o nelle istruzioni del progetto, non nella memoria importata, che è sperimentale.",
]} />

## Fonti

- [Import and export your memory from Claude — Claude Help Center](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude): piani, passaggi di importazione, avvertenza sul focus lavorativo ed esportazione della memoria.
- [Use Claude's personalization features — Claude Help Center](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features): Instructions valide per l'account, istruzioni di progetto e skill.
- [What are projects? — Claude Help Center](https://support.claude.com/en/articles/9517075-what-are-projects): Projects su ogni piano, conoscenza del progetto e il redesign in beta.
- [What are skills? — Claude Help Center](https://support.claude.com/en/articles/12512176-what-are-skills): cos'è una skill e come Claude la carica.
- [Exporting your ChatGPT history and data — OpenAI Help Center](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data): passaggi di esportazione, tempi di 7 giorni e 24 ore, e quali piani possono esportare.

## Prossimi passi

- **Rendi stabile il passaggio** → [Istruzioni personalizzate](/docs/claude-app/custom-instructions) · [Projects](/docs/claude-app/projects) · [Memoria tra le chat](/docs/claude-app/memory)
- **Porta con te anche i prompt** → [Portare i prompt tra modelli](/docs/models/porting-prompts-across-models)
- **Usi ancora entrambi?** → [ChatGPT per utenti Claude](/docs/models/chatgpt-for-claude-users), la stessa mappa letta nella direzione opposta

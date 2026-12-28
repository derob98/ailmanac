# Risoluzione dei problemi di Claude Code

> Source: https://derob98.github.io/ailmanac/it/docs/claude-code/troubleshooting · AILmanac (CC BY 4.0) · last verified 2026-12-21

Dal sintomo alla soluzione: blocchi, memoria elevata, ricerca che non trova nulla, thrashing della compattazione e terminali illeggibili.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={["Indirizzare qualsiasi problema di Claude Code alla sua soluzione in un solo passaggio, usando una tabella dei sintomi", "Eseguire i due comandi diagnostici che risolvono la maggior parte dei problemi di configurazione, prima di mettersi a fare debug a mano", "Isolare se la causa reale è un plugin, un server MCP o un hook", "Risolvere i quattro classici guasti a runtime: memoria elevata, blocchi, thrashing della compattazione e ricerca che non trova nulla", "Raccogliere le prove giuste prima di aprire una segnalazione di bug"]} />

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
I comandi, i flag e le variabili d'ambiente di questa pagina sono verificati sulla documentazione ufficiale di troubleshooting di Claude Code. Le diagnostiche cambiano tra una release e l'altra — verifica lì prima di affidarti a un flag preciso.
</VerifyNote>

## L'idea di fondo

Quasi ogni problema di Claude Code appartiene a uno di due tipi, e le soluzioni sono completamente diverse:

- **La tua configurazione è sbagliata** — un plugin, un server MCP, un hook, un file di impostazioni, un binario mancante. La soluzione è la *configurazione*.
- **La sessione è sotto stress** — la finestra di contesto è piena, un file enorme ha fatto esplodere la memoria, il terminale non riesce a renderizzare. La soluzione è l'*igiene*.

Tirare a indovinare di quale tipo si tratti è il modo in cui si perde un pomeriggio. La tabella qui sotto evita le congetture.

:::tip[Un altro tipo di "stranezza"?]
Questa pagina riguarda lo **strumento** che non funziona — non si avvia, si blocca, la ricerca non trova nulla. Se a comportarsi male è il **modello** — ha inventato un fatto, ha dimenticato un'istruzione, ha rifiutato qualcosa di ragionevole — c'è un'altra pagina: [Perché Claude ha fatto così?](/docs/contribute/troubleshooting)
:::

## Parti da qui: sintomo → dove andare

Trova il tuo sintomo. Non leggere il resto della pagina.

| Sintomo | Dove andare |
|---|---|
| `command not found`, installazione fallita, `EACCES`, errori di PATH o TLS | [Ufficiale: installazione e login](https://code.claude.com/docs/en/troubleshoot-install) |
| Loop di login, errori OAuth, `403 Forbidden`, "organization disabled" | [Ufficiale: login e autenticazione](https://code.claude.com/docs/en/troubleshoot-install#login-and-authentication) |
| Impostazioni che non si applicano, hook che non scattano, server MCP che non si caricano | [Isola la tua configurazione](#isola-la-tua-configurazione) qui sotto |
| `API Error: 5xx`, `529 Overloaded`, `429`, errori di validazione | [Errori e rate limit](/docs/api/errors-and-rate-limits) |
| `model not found` / "you may not have access to it" | [Modelli attuali e prezzi](/docs/whats-new/models-and-pricing) |
| VS Code o JetBrains non rilevano Claude | [Integrazioni con gli IDE](/docs/claude-code/ide-integrations) |
| CPU o memoria elevate | [Memoria e CPU](#memoria-e-cpu) qui sotto |
| Blocchi, freeze, mancata risposta | [Blocchi e freeze](#blocchi-e-freeze) qui sotto |
| `Autocompact is thrashing` | [Thrashing della compattazione](#thrashing-della-compattazione) qui sotto |
| Ricerca, `@file`, agenti o skill che non trovano i file | [La ricerca non trova nulla](#la-ricerca-non-trova-nulla) qui sotto |
| Riquadri, sbavature o glifi sbagliati nel terminale di un IDE | [Testo del terminale illeggibile](#testo-del-terminale-illeggibile) qui sotto |

## I due comandi da eseguire per primi

Prima di fare debug a mano, esegui il controllo integrato. Diagnostica installazione, impostazioni, estensioni e uso del contesto — e propone correzioni che può applicare dopo la tua conferma.

<Steps items={[{title: "Esegui il controllo da dentro una sessione", body: "/doctor (alias /checkup) ispeziona installazione, impostazioni, estensioni e uso del contesto, poi si offre di applicare le correzioni possibili. Da solo risolve la maggior parte dei problemi di configurazione."}, {title: "Se Claude Code non parte nemmeno, eseguilo dalla shell", body: "claude doctor fa lo stesso controllo da fuori sessione, così una configurazione rotta non può bloccare lo strumento che dovrebbe diagnosticarla."}, {title: "Se il problema sembra legato a uno strumento o a un connettore, controlla MCP a parte", body: "/mcp mostra lo stato in tempo reale di ogni server MCP configurato — il modo più rapido per vedere se un server non si è caricato, invece di comportarsi male."}]} />

<PromptCard title="Diagnostica una configurazione rotta">{`# inside a session
/doctor

# if the session won't start at all
claude doctor

# check MCP server status
/mcp`}</PromptCard>

## Isola la tua configurazione

Se le impostazioni non si applicano, gli hook non scattano o qualcosa semplicemente *non va*, la domanda non è mai "cosa è rotto" — è **quale delle tue personalizzazioni è rotta**. Rispondi rimuovendole tutte insieme.

`--safe-mode` avvia Claude Code con ogni personalizzazione disattivata: niente plugin, niente server MCP, niente hook.

<PromptCard title="Prova con una configurazione pulita">{`claude --safe-mode`}</PromptCard>

Il risultato è un esito binario netto:

```mermaid
flowchart TD
  A[Problem appears in normal mode] --> B{Still there in --safe-mode?}
  B -->|Yes| C[Not your config.<br/>It's Claude Code, the model, or your environment]
  B -->|No| D[One of your customizations causes it.<br/>Re-enable them one at a time]
  D --> E[Plugin? MCP server? Hook?]
```

Una volta stabilito che è una personalizzazione, procedi per bisezione: riattivale a gruppi finché il problema non ricompare. I sospettati, in ordine approssimativo di frequenza, sono i [server MCP](/docs/claude-code/mcp), gli [hook](/docs/claude-code/hooks), i [plugin](/docs/claude-code/plugins-marketplaces) e le [impostazioni](/docs/claude-code/settings).

<Callout type="tip" items={["--safe-mode è anche la prima mossa giusta per una lentezza misteriosa, non solo per i guasti veri e propri. Un server MCP troppo loquace è una causa molto comune di entrambi."]} />

## Memoria e CPU

Claude Code funziona con la maggior parte degli ambienti, ma può consumare risorse reali su codebase grandi. Procedi in quest'ordine — dal meno costoso al più costoso.

<Steps items={[{title: "Compatta regolarmente", body: "Esegui /compact per ridurre il contesto. Una finestra di contesto gonfia è la causa più comune di una sessione pesante. Vedi /docs/claude-code/context-management."}, {title: "Riavvia tra un'attività importante e l'altra", body: "Chiudi e riavvia Claude Code quando passi a un lavoro non correlato, invece di lasciare che un unico processo accumuli il pomeriggio di stato."}, {title: "Nascondi le directory di build più grandi", body: "Aggiungi output di build, cache e dipendenze vendorizzate a .gitignore, così non entrano mai in una ricerca o in una lettura."}, {title: "Escludi le tue personalizzazioni", body: "Riavvia con claude --safe-mode. Se il consumo scende, la causa è un plugin, un server MCP o un hook — procedi per bisezione da lì."}, {title: "Se la memoria è ancora alta, raccogli le prove", body: "Esegui /heapdump per scrivere in ~/Desktop (o nella tua home su Linux senza cartella Desktop) uno snapshot dell'heap JavaScript più un dettaglio della memoria. È nascosto dal menu dei comandi, quindi digita il nome completo."}]} />

Se l'heap di una sessione supera i 2,5 GB, Claude Code mostra un avviso critico sull'uso della memoria. La soluzione è riavviare ed eseguire `claude --continue`, che riprende la conversazione in un processo nuovo; fuori dal rendering a schermo intero, anche `/compact` libera memoria. L'avviso scompare quando l'uso torna sotto i 2,5 GB.

Il dettaglio di `/heapdump` riporta resident set size, heap JS, array buffer e memoria nativa non contabilizzata. Questa suddivisione è la parte utile: ti dice se la crescita è negli oggetti JavaScript o più in basso, nel codice nativo. Per ispezionare cosa tiene in vita la memoria, apri il file `.heapsnapshot` in Chrome DevTools sotto **Memory → Load**.

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
`/heapdump` scrive `<session-id>.heapsnapshot` e `<session-id>-diagnostics.json` in `~/Desktop`, ripiegando sulla home directory sui sistemi Linux senza cartella Desktop. Quando segnali un problema di memoria, allega **solo** il file `-diagnostics.json`: il `.heapsnapshot` contiene ogni stringa del processo, compresa l'intera conversazione e le credenziali, quindi non pubblicarlo mai in una issue pubblica.
</VerifyNote>

## Blocchi e freeze

Se Claude Code smette di rispondere:

<Steps items={[{title: "Annulla l'operazione in corso", body: "Premi Ctrl+C. Interrompe ciò che è in esecuzione senza terminare la sessione."}, {title: "Se continua a non rispondere, chiudi il terminale", body: "Chiudi il terminale e riavvia. Sembra distruttivo, ma non lo è."}, {title: "Riprendi da dove eri rimasto", body: "Esegui claude --resume nella STESSA directory. Il riavvio non fa perdere la conversazione — la trascrizione sopravvive al processo."}]} />

<Callout type="tip" items={["La paura di perdere una lunga conversazione è il motivo per cui le persone aspettano che un blocco passi invece di chiudere. Non farlo — claude --resume nella stessa directory riporta indietro la sessione."]} />

## Thrashing della compattazione

Questo errore sembra allarmante ed è in realtà una *protezione*:

```
Autocompact is thrashing: the context refilled to the limit...
```

Significa che la compattazione automatica è **riuscita** — e poi un file o l'output di uno strumento ha riempito subito l'intera finestra di contesto, più volte di fila. Claude Code smette di riprovare, invece di bruciare chiamate API in un ciclo che non fa progressi.

La causa è quasi sempre una sola cosa sovradimensionata letta per intero. Scegli la soluzione adatta alla tua situazione:

| Situazione | Soluzione |
|---|---|
| Il problema è un unico file enorme | Chiedi a Claude di leggere un intervallo di righe o una sola funzione invece dell'intero file |
| Il contesto contiene un output grande che non ti serve più | `/compact` con un focus che lo scarti |
| La lettura grande è davvero necessaria | Spostala in un [subagente](/docs/claude-code/subagents), così consuma una finestra di contesto separata |
| `/autocompact` mostra `auto (400k tokens)` su un modello con contesto da 1M | Esegui `/autocompact 1M` per alzare la finestra di auto-compattazione, poi reinvia il prompt |
| La conversazione precedente non conta più | `/clear` |

<PromptCard title="Compatta con un focus che scarta il superfluo">{`/compact keep only the plan and the diff`}</PromptCard>

L'opzione del subagente è quella che si dimentica più spesso, ed è spesso la migliore: un subagente legge il file gigante nel *suo* contesto e restituisce al tuo solo la conclusione. Vedi [Gestione del contesto](/docs/claude-code/context-management) e [Subagenti](/docs/claude-code/subagents).

## La ricerca non trova nulla

Se lo strumento di ricerca, le menzioni `@file`, gli agenti personalizzati o le skill personalizzate non trovano file che sai esistere, probabilmente il binario `ripgrep` incluso non riesce a girare sul tuo sistema. La soluzione è installare il `ripgrep` della tua piattaforma e dire a Claude Code di usarlo.

<Steps items={[{title: "Installa ripgrep per la tua piattaforma", body: "macOS: brew install ripgrep — Ubuntu/Debian: sudo apt install ripgrep — Alpine: apk add ripgrep — Arch: pacman -S ripgrep — Windows: winget install BurntSushi.ripgrep.MSVC"}, {title: "Di' a Claude Code di smettere di usare il binario incluso", body: "Imposta USE_BUILTIN_RIPGREP=0 nel tuo ambiente. Senza questo passaggio, installare ripgrep non cambia nulla."}, {title: "Verifica", body: "Ripeti la ricerca o la menzione @file che falliva. Esegui /doctor se continua a non restituire nulla."}]} />

<PromptCard title="Correggi la ricerca su macOS">{`brew install ripgrep
export USE_BUILTIN_RIPGREP=0`}</PromptCard>

### L'eccezione WSL

Su WSL, i risultati di ricerca incompleti di solito **non** dipendono da un binario rotto. Leggere attraverso il confine tra filesystem Windows e Linux comporta una penalità di prestazioni del disco, per cui la ricerca restituisce meno corrispondenze del previsto. La ricerca funziona comunque — semplicemente rende meno.

<Callout type="warning" items={["Su WSL, claude doctor segnala la ricerca come OK anche quando i risultati sono incompleti. Un controllo tutto verde non esclude questo problema — ed è proprio questo che lo rende difficile da diagnosticare."]} />

Tre vie d'uscita, dalla migliore: sposta il progetto sul filesystem Linux (`/home/`) invece che su `/mnt/c/`; esegui Claude Code nativamente su Windows invece che tramite WSL; oppure restringi le ricerche perché vengano scansionati meno file — "Cerca la logica di validazione JWT nel pacchetto auth-service" funziona meglio di "trova il codice di autenticazione".

## Testo del terminale illeggibile

Caratteri che appaiono come riquadri, sbavature o glifi sbagliati nel terminale integrato di VS Code, Cursor o Devin Desktop sono un problema del **renderer GPU**, non di font o di codifica.

<PromptCard title="Correggi i glifi illeggibili in un terminale IDE">{`/terminal-setup`}</PromptCard>

Questo imposta `terminal.integrated.gpuAcceleration` su `"off"`. Puoi impostarlo a mano nelle impostazioni dell'editor e ricaricare la finestra — stesso risultato.

## Le tabelle grandi vengono troncate

Una tabella Markdown di oltre 200 righe viene mostrata con le prime 200 seguite da una riga `… N more rows not shown`. È **solo un limite di visualizzazione** — la tabella completa è ancora nella conversazione e `/copy` copia ogni riga. Per una tabella troppo grande da leggere in un terminale, chiedi a Claude di scriverla in un file.

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
Il limite di visualizzazione di 200 righe è arrivato in Claude Code v2.1.208. Prima, ogni riga veniva renderizzata, quindi riprendere una sessione con una tabella molto grande poteva bloccarsi durante il nuovo rendering.
</VerifyNote>

## Come scrivere una buona segnalazione di bug

Se nulla di quanto sopra corrisponde, segnala il problema — ma porta le prove. Una segnalazione che dice "è lento" non porta da nessuna parte; una con il dettaglio di `/heapdump` e il risultato di `--safe-mode` viene risolta.

<Steps items={[{title: "Esegui /doctor e /mcp", body: "Annota cosa dice il controllo e quali server MCP sono effettivamente caricati. Metà dei bug segnalati trova risposta qui."}, {title: "Registra se --safe-mode cambia qualcosa", body: "Questo singolo dato dice a chi manutiene se guardare Claude Code o le tue personalizzazioni. È la riga più preziosa della tua segnalazione."}, {title: "Allega gli artefatti per i problemi di risorse", body: "Per i problemi di memoria, allega solo il file -diagnostics.json scritto da /heapdump. Tieni privato il .heapsnapshot: contiene l'intera conversazione e qualsiasi credenziale presente in memoria."}, {title: "Invia", body: "Usa /feedback dentro Claude Code per segnalare direttamente ad Anthropic, oppure controlla prima github.com/anthropics/claude-code per un problema già noto."}]} />

<Callout type="takeaways" items={["Esegui prima /doctor (alias /checkup) — dalla shell come claude doctor se la sessione non parte. Diagnostica installazione, impostazioni, estensioni e uso del contesto, e può applicare correzioni.", "claude --safe-mode disattiva tutte le personalizzazioni in una volta. Se il problema sopravvive o no è il dato più informativo che puoi raccogliere.", "Memoria alta: /compact, riavvia tra un'attività e l'altra, .gitignore per le directory di build, poi --safe-mode, poi /heapdump per le prove.", "Un blocco non è una conversazione persa — Ctrl+C, poi riavvia il terminale, poi claude --resume nella stessa directory.", "Il thrashing dell'autocompact significa che una sola lettura sovradimensionata riempie di nuovo la finestra. Leggi a blocchi, usa /compact con un focus o delega la lettura a un subagente.", "Se la ricerca non trova nulla, di solito il ripgrep incluso non riesce a girare: installa il ripgrep della tua piattaforma E imposta USE_BUILTIN_RIPGREP=0. Su WSL è invece una penalità del confine tra filesystem — e claude doctor segnala comunque la ricerca come OK."]} />

<Quiz title="Verifica te stesso" questions={[{q: "Gli hook non scattano e le impostazioni sembrano ignorate. Qual è la cosa più informativa da provare?", options: ["Reinstallare Claude Code", "Eseguire claude --safe-mode e vedere se il problema sopravvive", "Eliminare il tuo CLAUDE.md"], answer: 1, explain: "--safe-mode disattiva tutte le personalizzazioni in una volta. Se il problema sparisce, la causa è un plugin, un server MCP o un hook e puoi procedere per bisezione. Se sopravvive, la causa non è la tua configurazione — ed è altrettanto utile saperlo."}, {q: "Claude Code si blocca a metà attività e Ctrl+C non serve. Chiudi il terminale. Che ne è della conversazione?", options: ["Va persa — per questo conviene aspettare che il blocco passi", "Sopravvive — esegui claude --resume nella stessa directory", "Viene salvata solo se hai eseguito prima /compact"], answer: 1, explain: "Il riavvio non fa perdere la conversazione. Esegui claude --resume nella STESSA directory per riprendere la sessione. La paura di perdere la trascrizione è proprio il motivo per cui si aspetta inutilmente che un blocco passi."}, {q: "Vedi 'Autocompact is thrashing: the context refilled to the limit...'. Cosa è successo davvero?", options: ["La compattazione è fallita e il contesto è corrotto", "La compattazione è riuscita, ma un file o l'output di uno strumento ha riempito subito la finestra più volte di fila", "Il tuo piano ha esaurito i token"], answer: 1, explain: "La compattazione è riuscita — poi qualcosa di sovradimensionato ha riempito di nuovo il contesto più volte. Claude Code smette di riprovare per non bruciare chiamate API in un ciclo che non progredisce. Correggi la lettura sovradimensionata: dividila a blocchi, usa /compact con un focus o spostala in un subagente."}, {q: "Hai installato ripgrep con brew perché le menzioni @file non trovavano nulla, ma la ricerca è ancora rotta. Cosa ti è sfuggito?", options: ["Devi riavviare il computer", "Devi anche impostare USE_BUILTIN_RIPGREP=0 perché Claude Code usi il tuo binario invece di quello incluso", "brew installa la versione sbagliata — usa apt"], answer: 1, explain: "Installare ripgrep da solo non cambia nulla. Devi impostare USE_BUILTIN_RIPGREP=0 nel tuo ambiente per dire a Claude Code di usare il binario della tua piattaforma invece di quello incluso che non riusciva a girare."}, {q: "Su WSL la ricerca restituisce meno corrispondenze del previsto ma claude doctor segnala la ricerca come OK. Cosa succede?", options: ["doctor mente — il binario ripgrep è rotto", "Leggere attraverso il confine tra filesystem Windows e Linux comporta una penalità del disco, quindi la ricerca rende meno pur funzionando", "Il tuo progetto è troppo grande per essere indicizzato"], answer: 1, explain: "Su WSL, le penalità di lettura tra filesystem fanno sì che la ricerca restituisca meno risultati che su un filesystem nativo. Funziona comunque, quindi doctor la segnala come OK — ed è proprio questo che la rende difficile da notare. Sposta il progetto in /home/, esegui nativamente su Windows o fai ricerche più mirate."}]} />

## Prossimi passi

- [La CLI claude: i flag che cambiano i risultati](/docs/claude-code/cli-flags) — in cosa differiscono `--safe-mode`, `--bare` e `--restricted`, e quale isola cosa
- [Perché Claude ha fatto così?](/docs/contribute/troubleshooting) — risolvere i problemi del comportamento del *modello* anziché dello strumento
- [Gestione del contesto](/docs/claude-code/context-management) — `/compact` contro `/clear`, e come tenere le sessioni leggere
- [Errori e rate limit](/docs/api/errors-and-rate-limits) — `429`, `529` e strategia di retry sull'API
- [Costo in token di MCP](/docs/claude-code/mcp-token-cost) — quando un server connesso è silenziosamente il problema

# Agenti Computer-Use a confronto

> Source: https://derob98.github.io/ailmanac/it/docs/models/computer-use-agents · AILmanac (CC BY 4.0) · last verified 2026-11-30

Claude, GPT e Gemini possono ormai tutti pilotare uno schermo — ma ciascuno espone uno spazio d'azione, un contratto sulle coordinate e un gate di sicurezza diversi. Cosa si rompe davvero, e come costruire un loop che sopravviva.

<LevelBadge level="advanced" />

Ogni grande laboratorio ora rilascia un modello capace di guardare uno schermo e cliccarci sopra. Il tool computer use di Anthropic, il tool `computer` di OpenAI e il tool `computer_use` di Google risolvono tutti lo stesso tipo di problema — cattura uno screenshot, decidi un'azione, eseguila, cattura di nuovo — e tutti e tre sono *incompatibili tra loro a livello di protocollo in modi che non risultano ovvi finché i tuoi click non iniziano ad atterrare 40 pixel più in là*.

Questa pagina è la guida a livello di harness, non la classifica. La classifica cambia ogni mese; le modalità di fallimento qui sotto sono le stesse fin dalla prima preview.

:::caution[Letture di sicurezza correlate]
Quando lo schermo che un agente pilota è un *browser*, l'agente finisce anche sopra un confine su cui il web fa affidamento da 30 anni — vedi [I browser agentici rompono la Same-Origin Policy](/docs/security/agentic-browsers-same-origin) per i risultati della UW su Atlas, Comet, Gemini in Chrome e Claude for Chrome.
:::

:::tip[Pattern correlato]
Per la variante a *login condiviso* — un agente che pilota una vera sessione Chromium ereditando i tuoi cookie, tramite [ego lite](/docs/models/browser-agents-shared-login) e la sua skill ego-browser — il loop qui sopra si riduce a un modello a JavaScript per turno e la postura di sicurezza si inverte (l'agente ha i tuoi privilegi per progettazione).
:::

<Callout type="objectives" items={[
  "Capire il loop dell'agente che tutti e tre i provider condividono — e i tre punti in cui divergono",
  "Risolvere il bug delle coordinate che rompe la maggior parte dei primi tentativi (Retina, downscaling e limiti di dimensione delle immagini)",
  "Conoscere il gate di sicurezza di ciascun provider, perché fa parte del protocollo, non è un componente opzionale",
  "Leggere OSWorld con onestà: cosa significa davvero la baseline umana",
  "Scegliere il livello di reasoning effort correttamente — l'impostazione più economica non è quella che immagineresti",
]} />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool">
Nomi dei modelli, header beta, limiti sui pixel e punteggi dei benchmark in questo ambito si muovono in fretta. `computer_toolset_20260801` di Anthropic non richiede header beta, mentre le versioni precedenti del tool `computer_2025…` sono ancora in beta. La *meccanica* descritta qui sotto è duratura; verifica di nuovo qualsiasi numero, header o id di modello specifico sulla documentazione del provider linkata in Fonti prima di andare in produzione.
</VerifyNote>

## Il loop che tutti condividono

Togli il branding e tutti e tre sono la stessa macchina a stati:

<Steps items={[
  {title: "Invia il task più uno screenshot", body: "Il modello riceve la tua istruzione e un'immagine dello schermo attuale. Alcuni provider vogliono anche l'URL corrente o una breve cronologia delle azioni recenti."},
  {title: "Il modello restituisce un'azione, non un risultato", body: "Clicca a (x, y). Scrivi questo. Scrolla qui. È una richiesta perché il tuo codice faccia qualcosa — il modello non può toccare la macchina da solo."},
  {title: "Il tuo harness la esegue", body: "Questo è compito tuo. Anthropic lo dice chiaramente: la tua applicazione deve eseguire il tool; Claude non può eseguirlo direttamente. Sei tu a implementare la cattura dello screenshot, il mouse, la tastiera."},
  {title: "Screenshot di nuovo, e rimandalo indietro", body: "La nuova schermata torna al modello come risultato del tool. Il modello vede la conseguenza della propria azione — questo è l'intero segnale di feedback."},
  {title: "Ripeti finché non arriva più nessuna azione", body: "La terminazione è l'assenza di un'ulteriore richiesta di azione, non un flag 'fatto'. Il tuo loop ha bisogno di un proprio limite di passi e di un rilevatore di stallo."},
]} />

La conseguenza che sfugge a molti: **l'unica percezione del mondo che il modello ha è l'immagine che gli invii.** Ogni fallimento descritto qui sotto è in realtà un fallimento di quell'immagine, o dello spazio di coordinate che implica.

## Dove i tre divergono

La divergenza non è "chi è più intelligente". È il *contratto*.

| | Anthropic (Claude) | OpenAI (GPT) | Google (Gemini) |
|---|---|---|---|
| **Spazio d'azione** | 17 primitive desktop, ciascuna un tool membro di `computer_toolset_20260801`: `screenshot`, `zoom`, `left_click`, `left_click_drag`, `type`, `key`, `scroll`, `hold_key`, `wait`… | Azioni UI strutturate: `click`, `double_click`, `scroll`, `type`, `keypress`, `drag`, `move`, `wait`, `screenshot` | Un set per ambiente: il browser aggiunge `navigate`, `go_back`, `go_forward`; il mobile aggiunge `open_app`, `list_apps`, `long_press`; il desktop usa comandi mouse e tastiera a livello di OS |
| **Coordinate** | Pixel dello screenshot che hai restituito. Il toolset non accetta dimensioni del display | Pixel; se ridimensioni lo screenshot, rimappi tu le coordinate | **Normalizzate su una griglia 1000×1000** (0–999 su ogni asse), qualunque sia la dimensione dello schermo. Ogni azione porta anche un campo `intent` |
| **Impianto del loop** | Spesso più blocchi `tool_use` per turno; eseguili in ordine, rispondi a **ognuno**, rimanda `toolset_name` | `computer_call` con un array ordinato `actions` → `computer_call_output` legato da `call_id`; `previous_response_id` porta la cronologia così non devi reinviarla | Function call → `function_result` con uno screenshot fresco |
| **Gate di sicurezza** | Classificatori anti-injection analizzano automaticamente ciò che il tool restituisce | `pending_safety_checks` che devi riconoscere esplicitamente | `safety_decision` con categorie di policy |
| **Punto di forza** | Controllo generale desktop / a livello di OS | Desktop e browser, più un percorso di esecuzione di codice | Browser, mobile Android e desktop, scelti a ogni richiesta |

La riga sullo spazio d'azione è quella che decide l'architettura. I set browser e mobile di Google sono **semantici** — `go_back` è un concetto che il modello può nominare. Il computer use di Anthropic è **meccanico** — tornare indietro significa che il modello deve trovare e cliccare il pulsante indietro, o premere la giusta combinazione di tasti. Le azioni semantiche esistono solo dove l'ambiente le definisce; le primitive meccaniche funzionano ovunque. (Per il lavoro che resta dentro le pagine web, Anthropic ora rimanda a un [browser use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool) separato, i cui membri agiscono sulla pagina stessa.)

Quindi: portare un agente computer-use da un provider all'altro **non** è uno scambio di modello. È riscrivere l'executor delle azioni dell'harness. Regolati di conseguenza. (Stessa lezione di [CLI per Coding Agent a confronto](/docs/models/coding-agent-clis-compared): l'harness, non il modello, è la cosa con cui sei davvero sposato.)

## Il bug delle coordinate che ti mangia la prima settimana

Questa è la cosa di maggior valore in questa pagina, perché quasi tutti ci sbattono contro e il sintomo sembra "il modello è scarso a cliccare".

**Non è scarso a cliccare. La tua immagine e il tuo spazio di coordinate non sono d'accordo.**

Tre cause indipendenti, che si sommano:

### 1. Retina / HiDPI raddoppia la tua immagine

I display Retina macOS catturano gli screenshot con un device pixel ratio di 2 — l'immagine ha il *doppio* della risoluzione delle coordinate logiche dello schermo. Inviala così com'è e il modello ragiona su un'immagine larga 2880 mentre il tuo executor dei click pensa in punti logici da 1440. Ogni click atterra a circa metà della posizione voluta, in modo costante, in una direzione.

Rimedio: fai il downscale per 2 prima di inviare, **oppure** dimezza le coordinate che il modello restituisce. Non entrambe le cose.

### 2. Immagini troppo grandi: rifiutate dal nuovo toolset, ridotte in silenzio altrove

I modelli hanno limiti di dimensione per le immagini — e differiscono *tra modelli dello stesso laboratorio*. Claude Opus 4.7 e successivi, compresi tutti i modelli che supportano `computer_toolset_20260801`, accettano fino a **2.576 pixel** sul lato lungo *e* **4.784 token visivi** in totale (`⌈width / 28⌉ × ⌈height / 28⌉`, circa 3,75 megapixel). I modelli Claude precedenti accettano **1.568 pixel** e circa 1,15 megapixel. Controlla entrambi i limiti: uno screenshot può superare il test sul lato lungo e comunque sforare il totale di token.

Cosa succede oltre il limite ora dipende dal tool:

- **`computer_toolset_20260801` fallisce in modo esplicito.** L'API non fa il downscale per te; uno screenshot o un'immagine di zoom troppo grandi vengono rifiutati con un errore di validazione.
- **Altrove la trappola è silenziosa.** I normali input immagine vengono **ridimensionati al posto tuo**, comportamento su cui facevano affidamento le vecchie integrazioni del computer tool. Il modello restituisce poi le coordinate nello spazio dell'immagine che *lui* ha visto, e tu non hai mai saputo il fattore di scala. OpenAI documenta lo stesso rischio: anche `detail: "original"` può ridimensionare immagini che superano i limiti del modello.

In entrambi i casi il rimedio è identico: **fai sempre il resize lato client**, ricorda il fattore e riscala tu stesso le coordinate restituite. Solo le vecchie versioni del tool di Claude vogliono anche `display_width_px`/`display_height_px` impostati alle dimensioni effettivamente inviate — il toolset **rifiuta** quei campi.

### 3. Impostazioni di dettaglio e aspect ratio

Sul tool di OpenAI, preferisci `detail: "original"` per gli screenshot: secondo OpenAI preserva la risoluzione e migliora la precisione dei click, al costo di più token di input. Su Gemini ricordati di convertire: `x / 1000 * screen_width`. E se fai il resize senza preservare l'aspect ratio, i click atterrano nella *regione* giusta e mancano il *bersaglio*.

<PromptCard title="Scalatura delle coordinate — la forma della soluzione">
{`# Before sending: shrink to fit the model's image limit, remember the factor.
# Claude Opus 4.7 and later. Older Claude models: 1568 px and ~1.15 MP.
import math
LONG_EDGE_LIMIT, MAX_VISUAL_TOKENS = 2576, 4784

scale = min(1.0, LONG_EDGE_LIMIT / max(width, height))
sent_w, sent_h = int(width * scale), int(height * scale)
while math.ceil(sent_w / 28) * math.ceil(sent_h / 28) > MAX_VISUAL_TOKENS:
    scale *= 0.99
    sent_w, sent_h = int(width * scale), int(height * scale)
# -> send the resized image. computer_toolset_20260801 takes no display dimensions.

# After the model replies: map its coordinates back to the real screen.
real_x, real_y = model_x / scale, model_y / scale
# On a Retina capture you did NOT pre-downscale, divide by the device pixel ratio too.`}
</PromptCard>

### Sintomo → causa, foglio riassuntivo

| Sintomo | Quasi certamente |
|---|---|
| I click sono costantemente sfasati in una direzione | Coordinate nello spazio pixel dello screenshot applicate senza scalatura a un display di dimensioni diverse |
| I click atterrano nell'area giusta ma mancano i bersagli piccoli | Dettaglio perso nel downscaling, o aspect ratio distorto nel resize |
| Precisione scarsa ovunque | Risoluzione troppo *bassa* — prova 1280x720 come minimo |
| Il modello legge male testo minuscolo (titoli di tab, nomi di file, numeri di riga) | Ha bisogno di zoomare, e tu hai disabilitato o non implementato `zoom` |

**Indicazioni sulla risoluzione, direttamente dai vendor:** Anthropic suggerisce 1024x768 o 1280x720 per il desktop generico, 1280x800 o 1366x768 per le web app, e dice esplicitamente di evitare di superare 1920x1080. Gli esempi attuali di OpenAI usano un viewport 1440x900. Più grande *non* è meglio — paghi token per i pixel e poi butti via il dettaglio nel downscale.

### La via d'uscita dello zoom

In `computer_toolset_20260801`, `zoom` è uno dei 17 membri ed è **attivo di default**: implementalo, oppure escludilo con `"configs": {"zoom": {"enabled": false}}`. (Nel vecchio `computer_20251124` restava spento finché non impostavi `enable_zoom: true`.) Con lo zoom attivo, Claude ingrandisce una regione quando ha bisogno di leggere testo piccolo non leggibile alla risoluzione base dello screenshot: nomi di file nella sidebar, titoli di tab, testo della barra di stato, numeri di riga, etichette dei pulsanti.

Nota operativa non ovvia: se Claude *non* sta zoomando quando te lo aspetteresti, il rimedio di solito è chiedere di **una regione o di un elemento specifico** invece che dello schermo nel suo complesso.

### Migrare da `computer_20251124`

Claude Fable 5.2, Mythos 5.2, Opus 5.5, Sonnet 5.5 e Haiku 5.5 usano il computer use tramite `{"type": "computer_toolset_20260801"}` e restituiscono un **400** per le versioni del tool che non accettano, come `computer_20251124` sulla Claude API. (Su Amazon Bedrock quei modelli lo accettano ancora.) Nella direzione opposta, Opus 4.7, Opus 4.6 e Sonnet 4.6 supportano *solo* `computer_20251124`, dietro l'header beta `computer-use-2025-11-24`. Cambiare la stringa del type non basta:

<Steps items={[
  {title: "Togli i vecchi campi", body: "Elimina l'header beta e cancella name, display_width_px, display_height_px, display_number ed enable_zoom dalla voce in tools. Il toolset rifiuta ciascuno di quei campi."},
  {title: "Smista in base a name più toolset_name", body: "Non esiste più input.action. L'azione è il name del blocco tool_use, e il blocco porta toolset_name: computer. Rimanda quel toolset_name su ogni tool_result."},
  {title: "Gestisci i batch", body: "Claude restituisce spesso più azioni in un solo turno. Eseguile in ordine e fermati al primo fallimento. Ogni blocco richiede un risultato: rispondi a quelli saltati con is_error true ed esattamente 'Not executed: an earlier computer action in this turn failed.' Lasciarne uno senza risposta fa fallire la richiesta. Se non sai ancora eseguire i batch, imposta disable_parallel_tool_use in tool_choice."},
  {title: "Conferma prima di ogni blocco, non di ogni turno", body: "Un batch può completare un'azione a più passi dentro un solo turno. Se un umano approva le azioni con conseguenze, controlla prima che ogni blocco venga eseguito."},
  {title: "Rispetta repeat su key", body: "Il membro key accetta un repeat opzionale da 1 a 100. Un handler che ignora i campi sconosciuti preme il tasto una volta sola."},
  {title: "Smetti di sfoltire i vecchi screenshot", body: "Su Fable 5.2, Fable 5.1, Mythos 5.2, Mythos 5.1, Opus 5.5, Sonnet 5.5 e Haiku 5.5, rimuovere uno screenshot precedente invalida tutti i blocchi di thinking successivi nella cronologia. Oltre le 20 immagini per richiesta si applica a tutte un limite di dimensione per immagine più severo, quindi riducile di più invece di sfoltire."},
]} />

## I gate di sicurezza fanno parte del protocollo

Non trattarli come un'aggiunta posticcia. In tutte e tre le API, il meccanismo di sicurezza cambia la forma del tuo loop.

**Anthropic** ha addestrato il modello a resistere alla prompt injection *e* fa girare automaticamente dei classificatori sui tuoi prompt quando i tool computer-use sono in gioco. Quando un classificatore individua una probabile injection **in ciò che il tool restituisce, per esempio uno screenshot**, spinge il modello a controllare se l'istruzione arriva davvero dall'utente prima di agire di conseguenza. Ottimo con un umano presente e poco adatto a una pipeline non presidiata — motivo per cui esiste un opt-out, subordinato al contatto con il supporto.

**OpenAI** espone `pending_safety_checks` che il tuo codice deve riconoscere esplicitamente (`acknowledged_safety_checks`) prima che il loop prosegua. Il gate è nelle tue mani, e saltarlo è una decisione che prendi nel codice.

**Google** restituisce una `safety_decision` — consentito, `require_confirmation`, o bloccato — guidata da categorie di policy tra cui `FINANCIAL_TRANSACTIONS`, `COMMUNICATION_TOOL`, `ACCOUNT_CREATION`, `SENSITIVE_DATA_MODIFICATION` e `LEGAL_TERMS_AND_AGREEMENTS`. Puoi sovrascrivere alcune categorie, ma Google avverte che il modello può comunque chiedere conferma, quindi gestisci sempre la decisione. Lo screening anti-prompt-injection degli screenshot è disponibile come opt-in.

La minaccia è reale e specifica: **uno screenshot è input non fidato.** Il testo renderizzato su una pagina web, in un'immagine, in un PDF che l'agente ha aperto — tutto arriva al modello attraverso lo stesso canale delle tue istruzioni. La documentazione di Anthropic nota che Claude, in alcune circostanze, seguirà istruzioni trovate nei contenuti anche quando sono in conflitto con le tue. La mitigazione di ogni provider converge sulle stesse tre regole: isola l'ambiente, tieni un umano sulle azioni ad alto impatto, e tratta tutto ciò che è sullo schermo come ostile.

Se l'agente deve fare login, il rischio sale bruscamente — credenziali più contenuto iniettabile è la peggiore combinazione in questo campo. Vedi [Mettere in sicurezza agenti locali e ibridi](/docs/models/securing-local-and-hybrid-agents) e [Prompt Injection](/docs/security/prompt-injection) per il playbook difensivo.

## Leggere OSWorld con onestà

**OSWorld** è il metro condiviso, ed è un buon metro perché è difficile da falsare: cala un agente dentro un OS reale con applicazioni reali, e valuta con verifica **basata sull'esecuzione** — uno script controlla se il file è stato davvero salvato, non se l'agente sostiene di averlo fatto. Il benchmark copre **369 task** (361 nel set di valutazione standard, dato che una manciata di task su Google Drive richiede setup manuale) e include **134 funzioni di valutazione basate sull'esecuzione**. OSWorld-Verified è la revisione ripulita, con gli esempi rotti segnalati dalla community corretti e il tempo di valutazione ridotto a circa un'ora su AWS.

Due numeri da tenere insieme:

- **La baseline umana è ~72,4%.** Non 100%. Questi task sono davvero pignoli, e anche gli umani ci inciampano.
- **Quando OSWorld è uscito, il modello migliore segnava 12,24%.**

Gli agenti di frontiera oggi riportano punteggi dai 70 in su — il che significa che il titolo "gli agenti hanno raggiunto il livello umano nel computer use" è *aritmeticamente difendibile e praticamente fuorviante*. Il punteggio di un benchmark è un risultato di **modello + harness + scaffold**, esattamente come per un benchmark di coding (vedi [Il divario capacità–affidabilità](/docs/frontiers/the-capability-reliability-gap)). Il tuo harness non è il loro harness. E un tasso di successo del 75% su singoli task si compone in modo brutale: un workflow di otto passi in cui ogni passo è affidabile al 95% riesce circa il 66% delle volte.

Considera OSWorld come prova che la *capacità* esiste, e il tuo set di eval come l'unica prova che il tuo *prodotto* funziona.

## Il risultato sul reasoning effort che nessuno si aspetta

Il benchmarking interno di Anthropic dà indicazioni che ribaltano l'intuizione abituale. Sono pubblicate solo per i modelli che usano il vecchio tool `computer_20251124`, quindi sui modelli più nuovi trattale come un'ipotesi da testare (diversi di questi, comunque, non permettono di spegnere il thinking):

- **Opus 4.7:** effort `high` come default; scendi a `low` per carichi ad alto throughput o sensibili al costo.
- **Sonnet 4.6 e Opus 4.6:** `medium` è il miglior rapporto accuratezza/costo. **Evita `max`** — sui task di UI aggiunge costo in token senza migliorare l'accuratezza.
- Il controintuitivo: su quei modelli, l'effort **`low` usa *meno* token di output rispetto a disabilitare del tutto il thinking.** Un po' di ragionamento previene gli errori, e gli errori ti costano retry — e i retry costano molti più token di quanti ne costasse il thinking.

Quindi, su quei modelli, "spegni il thinking per risparmiare" è spesso sbagliato per il computer use.

Un'ultima sfumatura nella scelta del modello, sempre tra i modelli `computer_20251124`: la precisione meccanica dei click non è lo stesso asse dell'intelligenza. Sonnet 4.6 è meccanicamente *più* preciso nei click di Opus 4.6, ed è più robusto quando gli screenshot sono stati fortemente ridimensionati. Opus 4.7 riduce quel divario e alza il limite sui pixel, quindi ha bisogno di meno downscaling in partenza.

<Flashcards cards={[
  {front: "Perché su un Mac i click atterrano a metà della posizione voluta?", back: "Retina cattura con device pixel ratio 2 — lo screenshot è 2x lo spazio di coordinate logico. Fai il downscale dell'immagine per 2, oppure dimezza le coordinate restituite. Non entrambe le cose."},
  {front: "Perché il downscaling lato server delle immagini è una trappola?", back: "Il modello restituisce coordinate nello spazio dell'immagine che ha visto lui, e tu non hai mai saputo il fattore di scala. computer_toolset_20260801 ora rifiuta gli screenshot troppo grandi con un errore di validazione. Fai sempre il resize lato client."},
  {front: "Limiti sulle immagini di Claude per il computer use", back: "Opus 4.7 e successivi: 2.576 px sul lato lungo e 4.784 token visivi. Modelli precedenti: 1.568 px e ~1,15 MP. Con computer_toolset_20260801 tutto ciò che supera il limite viene rifiutato."},
  {front: "Baseline umana di OSWorld", back: "~72,4% — non 100%. I task sono davvero difficili, e il punteggio del miglior modello iniziale era 12,24%."},
  {front: "Il reasoning effort più economico per il computer use di Claude", back: "Non 'spento'. Su Sonnet 4.6 / Opus 4.6, `low` usa meno token di output che disabilitare il thinking, perché meno errori significa meno retry. Evita `max` sui task di UI."},
  {front: "Spazio d'azione di Gemini vs quello di Anthropic", back: "Gemini sceglie un set per ambiente, con azioni semantiche nel browser (navigate, go_back) e sul mobile (open_app) e coordinate normalizzate 0–999. Il computer use di Claude è fatto di primitive desktop meccaniche in pixel dello screenshot."},
  {front: "safety_decision / pending_safety_checks", back: "Google restituisce una safety_decision (allowed / require_confirmation / blocked) per categoria di policy; OpenAI restituisce pending_safety_checks che il tuo codice deve riconoscere prima di continuare. Il gate è dentro il loop, non intorno."},
]} />

## Un harness che sopravvive al contatto

<Steps items={[
  {title: "Sandbox prima di tutto, sempre", body: "Un container o una VM senza niente di prezioso dentro. Ogni provider lo dice e tutti lo intendono sul serio: prima o poi l'agente cliccherà qualcosa che non volevi."},
  {title: "Fissa lo spazio di coordinate", body: "Cattura, ridimensiona lato client al limite del tuo modello e conserva il fattore di scala (oppure converti dalla griglia 0–999 di Gemini). Scrivilo una volta e non pensarci mai più."},
  {title: "Metti un tetto al loop", body: "La terminazione è 'nessuna ulteriore azione restituita' — che non scatta mai se l'agente è bloccato in una modale che non riesce a chiudere. Aggiungi un budget massimo di passi e un rilevatore di stallo (screenshot identici N volte di fila)."},
  {title: "Decidi esplicitamente la tua policy sul gate di sicurezza", body: "Umano nel loop, oppure non presidiato con un opt-out e un raggio d'azione più stretto. Non scoprirlo per caso quando un prompt di conferma manda in deadlock il tuo cron job."},
  {title: "Costruisci una eval da dieci task prima di costruire la seconda feature", body: "Verificata sull'esecuzione, come fa OSWorld: controlla che il mondo sia cambiato, non che l'agente lo abbia dichiarato. È l'unico numero sul tuo sistema che significhi qualcosa."},
  {title: "Preferisci l'API ai pixel dove puoi", body: "L'agente computer-use più affidabile è quello che non deve usare il computer. Se il bersaglio ha un'API, un server MCP o una CLI, quella strada è più veloce, più economica e di ordini di grandezza più affidabile. Gli schermi sono il ripiego, non l'obiettivo."},
]} />

Quest'ultimo passo è quello strategico. Il computer use è l'adattatore universale per il software senza API — app desktop legacy, portali di fornitori, qualsiasi cosa dietro un login senza una storia di integrazione. È un hack magnifico, e resta comunque un hack. Prima di tutto punta a [MCP e ai tool veri](/docs/models/claude-mcp-local-tools).

<Quiz questions={[
  {
    q: "I click del tuo agente computer-use sono costantemente sfasati in una direzione. Qual è la causa più probabile?",
    options: [
      "Il modello non è abbastanza intelligente per i task di UI",
      "Le coordinate nello spazio pixel dello screenshot vengono applicate senza scalatura a un display di dimensioni diverse",
      "La risoluzione dello schermo è troppo alta per l'applicazione",
      "Devi abilitare l'extended thinking"
    ],
    answer: 1,
    explain: "Uno sfasamento direzionale costante è la firma di un disallineamento nello spazio di coordinate — classicamente una cattura Retina 2x, o uno screenshot ridimensionato senza riscalare le coordinate restituite. Ridimensiona lato client e conserva il fattore."
  },
  {
    q: "Quando un'API riduce automaticamente gli screenshot troppo grandi, perché affidarcisi è un bug e non una comodità?",
    options: [
      "Rende la richiesta più lenta",
      "Elimina informazioni sul colore di cui il modello ha bisogno",
      "Il modello restituisce coordinate nello spazio dell'immagine ridimensionata, e tu non conosci il fattore di scala per riportarle indietro",
      "Fa sì che la richiesta venga rifiutata"
    ],
    answer: 2,
    explain: "Il resize avviene lato server, quindi il tuo codice non ha alcun fattore di scala. Le coordinate del modello sono corrette — per un'immagine che tu non hai mai visto. Ridimensiona lato client così il fattore è tuo. (computer_toolset_20260801 di Claude rifiuta invece gli screenshot troppo grandi.)"
  },
  {
    q: "Per il computer use di Claude su Sonnet 4.6, quale impostazione di reasoning effort costa tipicamente MENO token di output?",
    options: [
      "Thinking disabilitato del tutto",
      "low",
      "max",
      "Sono tutte identiche come costo"
    ],
    answer: 1,
    explain: "Controintuitivo ma documentato: `low` usa meno token di output che spegnere il thinking, perché un po' di ragionamento previene gli errori, e gli errori causano retry che costano molto più del thinking. `max` aggiunge costo senza guadagni di accuratezza sui task di UI."
  },
  {
    q: "La baseline umana di OSWorld è circa il 72%. Cosa implica questo su un agente che segna il 75%?",
    options: [
      "L'agente è sovrumano e pronto per la produzione su qualsiasi task di UI",
      "Il benchmark è rotto e andrebbe ignorato",
      "Ha superato un'asticella difficile su singoli task in media — ma il punteggio è un risultato di modello+harness, e l'affidabilità multi-step si compone verso il basso",
      "Significa che l'agente riuscirà nel 75% dei casi sul tuo workflow"
    ],
    answer: 2,
    explain: "Il numero è reale ma è un accoppiamento di modello, harness e scaffold — non un punteggio del modello trasferibile. E il successo per passo si compone: otto passi al 95% ciascuno danno solo ~66% end-to-end. Costruisci la tua eval verificata sull'esecuzione."
  },
  {
    q: "Perché uno screenshot è considerato input non fidato?",
    options: [
      "Gli screenshot possono trasportare malware nella codifica dell'immagine",
      "Il testo renderizzato sullo schermo raggiunge il modello attraverso lo stesso canale delle tue istruzioni, quindi il contenuto della pagina può agire come istruzione iniettata",
      "Gli screenshot sono sempre troppo grandi per l'API",
      "Il modello non sa leggere il testo nelle immagini in modo affidabile"
    ],
    answer: 1,
    explain: "Questa è prompt injection via pixel. La documentazione di Anthropic nota che Claude talvolta segue istruzioni trovate nei contenuti anche quando sono in conflitto con le tue. Da qui i classificatori automatici sugli screenshot, la safety_decision di Google e i pending_safety_checks di OpenAI — il gate è integrato nel protocollo."
  }
]} />

## Fonti e approfondimenti

- [Anthropic — Computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) — tool membri, azioni in batch, la migrazione da `computer_20251124`, limiti sulle immagini, scalatura delle coordinate, classificatori anti-injection.
- [OpenAI — Guida al computer use](https://developers.openai.com/api/docs/guides/tools-computer-use) e [ricette di integrazione](https://developers.openai.com/api/docs/guides/tools-computer-use-integration) — il loop `computer_call` / `computer_call_output`, i safety check, il dettaglio degli screenshot.
- [Google — Gemini computer use](https://aistudio.google.com/docs/computer-use) — i set di azioni e le coordinate normalizzate tra browser, mobile e desktop; le categorie di policy di `safety_decision`.
- [OSWorld](http://osworld-v1.xlang.ai/) e [xlang-ai/OSWorld](https://github.com/xlang-ai/OSWorld) — il benchmark, la sua verifica basata sull'esecuzione, e la baseline umana.
- [anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts) — l'implementazione di riferimento `computer-use-demo` (container, display virtuale, loop dell'agente).
- [openai/openai-cua-sample-app](https://github.com/openai/openai-cua-sample-app) — l'harness computer-use di riferimento di OpenAI.
- [browser-use/browser-use](https://github.com/browser-use/browser-use) — un harness per agenti browser molto usato e indipendente dal modello, se vuoi il caso browser senza costruirti il loop da solo.


## Prossimi passi

- [Browser a login condiviso per agenti AI: il pattern ego lite](/docs/models/browser-agents-shared-login)
- [Agenti desktop senza pixel](/docs/models/desktop-agents-accessibility-tree) — un'architettura completamente diversa: leggere l'albero di accessibilità dell'OS invece dello schermo, e i bug di coordinate qui sopra smettono di esistere. Copre il contratto dei ref, la risoluzione fail-closed e la regola di retry delivered-vs-not-delivered che serve anche a ogni loop di questa pagina

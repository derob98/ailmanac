# Gemini Helium per chi usa Claude: stesso prezzo di Hydrogen, meno token, cinque trappole di migrazione (dic 2026)

> Source: https://derob98.github.io/ailmanac/it/docs/models/gemini-helium-field-guide · AILmanac (CC BY 4.0) · last verified 2026-12-22

Google ha lanciato Gemini Helium il 18 dicembre 2026 come successore di Gemini 4 Hydrogen, con lo stesso listino di Hydrogen ($1,50 / $7,50 per 1M di token). Il risparmio sta nel numero di token: Google dice che eguaglia il punteggio massimo di Hydrogen con oltre il 40% di token di output in meno. Ciò che la copertura del lancio omette: l'ID del modello non ha versione né snapshot datato, il caching esplicito è sparito, i PDF arrivano solo come immagini di pagina, le scritture in cache si pagano dal 12 gennaio 2027 e il benchmark di coding di punta vale il 9,1%.

<LevelBadge level="intermediate" />

Google ha rilasciato **Gemini Helium** il **18 dicembre 2026**, circa cinque settimane dopo il modello che sostituisce, **Gemini 4 Hydrogen**. Costa esattamente quanto Hydrogen, è il nuovo default dell'agente Gemini ed è diventato disponibile in via generale sia sul piano gratuito sia su quello a pagamento dell'API lo stesso giorno.

La stampa l'ha riassunto con «più veloce e più economico». Solo la prima metà riguarda il listino. Il listino non si è mosso. Si è mosso il numero di token che il modello spende: Google dice che Helium **eguaglia il punteggio massimo di intelligenza di Hydrogen con oltre il 40% di token di output in meno** all'impostazione predefinita. È la stessa storia raccontata da Anthropic con [Sonnet 5.5](/docs/models/sonnet-5-5-field-guide): listino invariato, risparmio che viene dal conteggio dei token. Lo incassi solo se il tuo carico di lavoro si comporta come quello di Google.

Questa lezione è per chi usa Claude e deve decidere se instradare del lavoro su Helium, o sta portando un'integrazione Hydrogen. Copre i numeri che contano, le cinque modifiche che rompono o degradano in silenzio un'integrazione esistente, il cambio di prezzo del caching in arrivo tre settimane dopo il lancio e come leggere una tabella di benchmark che confronta Helium solo con il suo predecessore.

<Callout type="objectives" items={[
  "Sapere cosa è uscito: ID modello gemini-helium, $1,50 / $7,50 per 1M di token, una finestra da 1M condivisa tra input, thinking e output, livello di thinking predefinito high",
  "Spiegare perché «stesso prezzo, 40% di token di output in meno» è un'affermazione per singolo task da misurare, non uno sconto che ricevi",
  "Migrare una chiamata Hydrogen o Claude senza cadere nelle cinque trappole: caching esplicito, testo dei PDF, campionamento video, parametri di campionamento, blocchi di pensiero",
  "Pianificare il cambio del caching di Gemini 4 del 12 gennaio 2027 (scritture a 1,25x l'input, letture a 0,05x, TTL di 5 minuti)",
  "Leggere correttamente la tabella di Google: ogni riga è Helium contro Hydrogen, e il punteggio assoluto della riga di coding è 9,1%"
]} />

<VerifyNote lastVerified="2026-12-22" source="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">
La data di lancio, le affermazioni «oltre il 40% di token di output in meno» e «fino a due volte più veloce», la stima di costo del 20–30% per il live coding e tutti i valori di benchmark provengono dal post di lancio di Google. L'ID del modello, i limiti, le modalità e l'elenco delle funzioni provengono dalla [pagina del modello Gemini Helium](https://aistudio.google.com/docs/models/gemini-helium). I prezzi e il cambio del caching del 12 gennaio 2027 provengono dalla [pagina dei prezzi dell'API Gemini](https://aistudio.google.com/docs/pricing). I livelli di thinking e le note di migrazione provengono da [What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium) e dalla [guida al thinking](https://aistudio.google.com/docs/thinking). La successione a Hydrogen e le deprecazioni di dicembre provengono dal [changelog dell'API Gemini](https://aistudio.google.com/docs/changelog). **Non pubblicati, al momento di questa verifica:** una data di knowledge cutoff di Helium, un livello di prezzo per il contesto lungo e qualsiasi data di ritiro di Hydrogen. Le fonti di terze parti non concordano sul fatto che gli utenti gratuiti ottengano Helium direttamente o solo tramite la selezione automatica del modello. Il post di Google dice che gli utenti gratuiti lo raggiungono nell'app Gemini tramite selezione automatica, ed è la versione che usiamo.
</VerifyNote>

## La versione in una frase

Helium sostituisce Hydrogen allo stesso prezzo ed è da provare dove Gemini si inserisce già nel tuo stack. Cambia la tua fattura solo se spende davvero meno token sui *tuoi* task, e cambia la tua integrazione in cinque punti che tu l'abbia pianificato o no.

## La scheda del modello in breve

| | Gemini Helium |
|---|---|
| ID modello | `gemini-helium` (indicato come «Stable», senza varianti datate o preview) |
| Sostituisce | `gemini-4-hydrogen` (succeduto, non spento; nessuna data di ritiro pubblicata) |
| Finestra di contesto | 1.048.576 token, **condivisa** da input, thinking e output |
| Output massimo | 65.536 per richiesta di default, fino all'intera finestra da 1M |
| Input | Testo, immagini, video, audio, documenti (PDF, Office, OpenDocument) |
| Output | Solo testo (niente generazione di immagini, niente generazione audio, niente Live API) |
| Thinking | `thinking_level`: `minimal`, `low`, `medium`, `high` (default), `xhigh` |
| Strumenti | Function calling, output strutturati, esecuzione di codice, computer use, grounding con Google Search e Maps, URL context, file search, tool retrieval (preview) |
| Caching | **Solo implicito.** Il caching esplicito non è supportato |
| Prezzo, standard | $1,50 input / $7,50 output per 1M di token (l'output include il thinking); letture dalla cache $0,075 |
| Prezzo, Batch o Flex | $0,75 / $3,75; Priority $2,70 / $13,50 |
| Piano gratuito | Sì. I dati del piano gratuito sono usati per migliorare i prodotti di Google |

Due righe meritano una seconda occhiata prima di andare avanti.

**L'ID del modello non contiene una versione.** Le generazioni precedenti usavano ID come `gemini-3.8-flash` o `gemini-4-hydrogen`. Helium è semplicemente `gemini-helium`, e la pagina del modello non elenca alcuno snapshot datato a cui agganciarti. Google dice che Helium appartiene alla famiglia Gemini 4 nella sua documentazione per sviluppatori, ma il nome non lo dice più. Se ti serve un comportamento stabile per una traccia di audit o per una baseline di eval, leggi [Il modello è stato peggiorato?](/docs/models/is-the-model-nerfed) per capire perché il pinning conta. Poi decidi se un ID non fissabile è accettabile per quel carico di lavoro.

**L'output include il thinking.** `max_output_tokens` conta i token di thinking, e una risposta che raggiunge il limite arriva incompleta. Al livello `high` predefinito, un tetto piccolo scritto a mano in un'integrazione più vecchia è il modo più rapido per ottenere risposte troncate. La nota di migrazione di Google dice di alzarlo, fino a 65.536.

## «Stesso prezzo, meno token»: cosa risparmi davvero

Google avanza tre affermazioni sui costi, e ciascuna è misurata in condizioni diverse:

- **Oltre il 40% di token di output in meno** rispetto a Hydrogen, al livello di thinking *predefinito*, eguagliando il punteggio *massimo* di intelligenza di Hydrogen.
- **Fino a due volte più veloci** i turni di coding, misurato a `xhigh`.
- **Dal 20% al 30% in meno** di costi stimati per il live coding, misurato a `medium`.

Vengono da tre impostazioni diverse, quindi non si possono sommare. Inoltre la cifra del 40% riguarda solo i token di output, e l'input è spesso la parte maggiore della fattura di un agente. Ecco un esempio per un turno di agente con 30.000 token di input e 4.000 di output su Hydrogen:

| | Costo input | Costo output | Totale |
|---|---|---|---|
| Hydrogen (4.000 output) | 30.000 × $1,50/M = $0,045 | 4.000 × $7,50/M = $0,030 | **$0,075** |
| Helium, se l'output scende del 40% (2.400) | $0,045 | 2.400 × $7,50/M = $0,018 | **$0,063** |

Un taglio del 40% dei token di output diventa un **taglio del 16% della fattura** per questo turno ricco di input. Per un lavoro ricco di output, come la generazione di testi lunghi o un grosso refactoring, il risparmio si avvicina alla cifra di copertina. Per gli agenti basati sul recupero si riduce ancora. Misura il tuo rapporto prima di mettere la cifra di copertina in un budget.

La stessa aritmetica dà il confronto con il cavallo di battaglia di Claude. [Sonnet 5.5](/docs/models/sonnet-5-5-field-guide) è a listino $2 / $10, quindi sullo stesso turno con gli stessi conteggi di token costerebbe $0,10. Il listino di Helium è più basso del 25% sia sull'input sia sull'output. Ma «gli stessi conteggi di token» è l'ipotesi che non regge mai tra fornitori diversi: i tokenizer differiscono, e così la lunghezza dell'output. Per questo la [guida ai costi tra provider](/docs/models/what-ai-costs-across-providers) fa i prezzi per *task*, non per token. I prezzi attuali di Claude sono sempre su [Modelli e prezzi](/docs/whats-new/models-and-pricing).

## Migrare da Hydrogen (o da Claude)

Le note di migrazione di Google elencano i cambi di comportamento in cui incapperà un'integrazione Hydrogen funzionante. Due generano errori. Due restituiscono un 200 mentre il risultato cambia in silenzio, e sono queste le pericolose.

<Steps items={[
  {title: "Rimuovi il caching esplicito", body: "Helium supporta solo il caching implicito. Le chiamate che usano cachedContents, caches.create o un campo cached_content devono eliminarli. Se il tuo modello di costo presupponeva hit di cache esplicita su un prefisso condiviso lungo, rimisura: il caching implicito decide da solo cosa riutilizzare."},
  {title: "Decidi cosa devono inviare i tuoi PDF", body: "Di default Helium invia solo le immagini di pagina renderizzate di un PDF (page_image). Lo strato di testo estratto non è più incluso. La richiesta riesce comunque, ma la qualità di estrazione sui documenti ricchi di testo può cambiare. Per riavere il vecchio comportamento, imposta content_layers su [\"page_image\", \"page_text\"]."},
  {title: "Fissa il campionamento video se ne dipendi", body: "Se ometti processing, Helium ora usa \"auto\" (comprensione video agentica). Se la tua pipeline presuppone un campionamento fisso di fotogrammi a 1 FPS, per prevedibilità dei costi o eval riproducibili, imposta \"processing\": \"static\"."},
  {title: "Elimina i parametri di campionamento", body: "Le note di migrazione di Google dicono di rimuovere temperature, top_p e top_k. Una temperature o un top_p fuori intervallo restituisce un 400, e lo stesso vale per top_k sull'Interactions API. Un porting da Claude che si porta dietro temperature=0.2 per abitudine è il colpevole tipico."},
  {title: "Restituisci i blocchi di pensiero invariati", body: "In modalità stateless, rimanda i blocchi di pensiero esattamente come li hai ricevuti. Corrisponde alla regola che chi usa Claude già conosce per i thinking block."},
  {title: "Alza max_output_tokens e rilancia le eval", body: "Il thinking conta contro il tetto di output e la finestra è condivisa, quindi un vecchio tetto da 8K può troncare una risposta con molto thinking. Alzalo, poi rilancia il tuo set di eval a default, low e minimal per trovare il livello più economico che passa ancora."}
]} />

<PromptCard title="Chiamata Helium minima con livello di thinking esplicito (REST)">
{`curl "https://generativelanguage.googleapis.com/v1beta/models/gemini-helium:generateContent" \\
  -H "x-goog-api-key: $GEMINI_API_KEY" \\
  -H "Content-Type: application/json" \\
  -d '{
    "contents": [{"role": "user", "parts": [{"text": "Summarize the attached changelog in five bullets."}]}],
    "generationConfig": {
      "thinkingConfig": {"thinkingLevel": "low"},
      "maxOutputTokens": 65536
    }
  }'`}
</PromptCard>

Il nome `thinking_level` segue la forma snake_case della guida al thinking di Google. Il corpo REST qui sopra usa la forma JSON camelCase. Controlla la [guida al thinking](https://aistudio.google.com/docs/thinking) per il campo esatto che si aspetta la versione del tuo SDK.

Il nuovo livello `minimal` è l'unica vera aggiunta alla manopola del thinking. Hydrogen offriva da `low` a `xhigh`, entrambi i modelli usano `high` di default, e Helium aggiunge `minimal` in fondo. Per estrazione, classificazione e routing, dove il ragionamento aggiunge costo e poca accuratezza, `minimal` è la prima impostazione da provare. Il [confronto tra modelli di ragionamento](/docs/models/reasoning-models-compared) spiega perché il livello più basso che supera le tue eval è di solito quello giusto.

## Il cambio del caching tre settimane dopo il lancio

La pagina dei prezzi riporta un avviso valido per ogni modello Gemini 4, Helium compreso: **dal 12 gennaio 2027 le scritture in cache costano 1,25x la tariffa base dell'input, le letture sono fatturate a 0,05x e il TTL predefinito è di 5 minuti.**

Poiché Helium supporta solo il caching implicito, non decidi tu cosa viene scritto. Prima di quella data fai un esperimento: invia il traffico reale di una giornata e confronta i conteggi di token in cache con la tua fattura. Un prefisso riutilizzato una sola volta entro cinque minuti è la trappola del pareggio descritta in [Prompt caching tra provider](/docs/models/prompt-caching-across-providers): con un sovrapprezzo di scrittura, mettere in cache qualcosa che leggi una volta sola costa *più* che non metterlo.

<Callout type="warning" items={[
  "Il sovrapprezzo di scrittura di 1,25x corrisponde a quanto Anthropic addebita per le scritture in cache da 5 minuti, quindi un modello di costo Claude di cui ti fidi già si porta con due modifiche: inserisci la tariffa di lettura a 0,05x e ricorda che su Helium non puoi scegliere i breakpoint.",
  "Metti tra i preferiti la pagina dei prezzi e ricontrollala dopo il 12 gennaio 2027. Questa guida riporta l'avviso come pubblicato, non una fattura che abbiamo visto."
]} />

## Leggere la tabella di lancio

Ogni riga della tabella di Google confronta Helium con **Hydrogen e nient'altro**. Non c'è una colonna Claude, una colonna GPT, né una riga dall'harness di un altro fornitore. Non è un trucco. È l'aspetto di un lancio di successore. Ma significa che la tabella può dirti «passa da Hydrogen» e niente su «lascia Claude».

| Benchmark (cifre di Google) | Helium | Hydrogen |
|---|---|---|
| Artificial Analysis Intelligence Index v5.1 (xhigh) | 55 | 50 |
| HLE-Diamond (xhigh) | 64,7% | 58,8% |
| Agents' Last Exam | 74,3% | 67,3% |
| GraphWalks, 256K–1M token | 86,8% | 58,5% |
| SWE-sweep, harness mini-SWE | **9,1%** | 5,3% |
| SWE-sweep, harness Antigravity CLI | 18,9% | 13,5% |
| Prompt injection indiretta Gray Swan (successo dell'attacco, meno è meglio) | 1,3% | 3,7% |

Tre cose spiccano.

**La riga del coding è bassa in termini assoluti.** SWE-sweep è migliorato di circa il 70% in relativo, da 5,3% a 9,1%, un guadagno reale su un benchmark molto difficile. Eppure il nove per cento è il numero da ricordare, non la variazione percentuale. Lo stesso modello raddoppia il punteggio nella CLI di Google, ed è esattamente l'effetto harness di cui avverte [Come leggere un benchmark AI](/docs/models/reading-ai-benchmarks): lo scaffold sposta il punteggio quanto il modello.

**Il recupero a contesto lungo è il guadagno maggiore.** GraphWalks su 256K–1M token è passato da 58,5% a 86,8%. Se instradi Gemini per lavori su interi repository o documenti lunghi, è la riga che giustifica per prima un test. Abbinala a [Contesto lungo](/docs/prompting/long-context) per come strutturare quei prompt.

**Il numero dell'indice è specifico della versione.** Google cita l'Intelligence Index **v5.1**. I punteggi di altre versioni dell'indice, comprese le cifre su diverse nostre pagine di modelli più vecchie, non sono sulla stessa scala. Prima di confrontare il 55 di Helium con qualsiasi altro modello, assicurati che entrambi i numeri vengano dalla stessa versione dell'indice.

La riga sulla prompt injection è una buona notizia per chi dà al modello strumenti che leggono contenuti non attendibili: 1,3% di successo dell'attacco, contro il 3,7%. Non è comunque zero, e nulla in [Difesa dalla prompt injection](/docs/security/prompt-injection) cambia per questo.

## Due deprecazioni di dicembre da controllare lo stesso giorno

Lo stesso changelog che ha annunciato Helium registra anche reindirizzamenti silenziosi di modelli. Se chiami ID Gemini più vecchi, controllali prima di dare la colpa a Helium per qualsiasi cosa:

- **15 dicembre 2026:** `gemini-4-argon` è deprecato e le richieste ora vengono instradate a `gemini-4-carbon`. Se seguivi la nostra [guida a Argon](/docs/models/gemini-4-argon-field-guide), il modello che risponde a quelle chiamate è cambiato.
- **1 dicembre 2026:** `gemini-2.5-pro` viene instradato a `gemini-3.8-flash` e `gemini-2.5-flash` a `gemini-3.5-flash-lite`.

Un reindirizzamento mantiene il tuo codice in funzione e cambia il modello sotto di esso. È l'argomento più forte per registrare quale modello ha servito ogni richiesta e rilanciare le eval dopo ogni voce del changelog di un provider. [Il modello è stato peggiorato?](/docs/models/is-the-model-nerfed) contiene il protocollo.

## Quando scegliere Helium e quando restare su Claude

<Callout type="tip" items={[
  "Prova Helium per: lavoro Gemini ad alto volume che già esegui su Hydrogen (stesso prezzo, probabilmente meno token), recupero su documenti lunghi di centinaia di migliaia di token e input multimodali che includono audio o video, che Claude non accetta.",
  "Resta su Claude per: carichi di lavoro che richiedono uno snapshot datato e fissato del modello, prompt che dipendono da breakpoint di cache espliciti e coding agentico, dove la tabella di lancio di Helium si ferma al 9,1% sul benchmark di coding di punta.",
  "Instrada, non cambiare: i pattern di model routing permettono di mandare a Helium i lavori su documenti lunghi o audio e tenere il resto su Claude, dietro un'unica interfaccia."
]} />

Per lo strato di routing in sé, vedi [Pattern di model routing](/docs/models/model-routing-patterns) e [Gateway AI](/docs/models/ai-gateways-litellm-openrouter-portkey).

## Verifica rapida

<Quiz questions={[
  {
    q: "Helium costa lo stesso per token di Hydrogen e Google dice che usa oltre il 40% di token di output in meno. Per un turno di agente con 30.000 token di input e 4.000 di output, di quanto costa meno all'incirca?",
    options: [
      "Il 40% in meno",
      "Circa il 16% in meno, perché il taglio riguarda solo l'output e l'input domina questo turno",
      "Non costa meno affatto",
      "Circa il 60% in meno, perché i token di thinking sono gratuiti"
    ],
    answer: 1,
    explain: "L'input resta a $0,045. L'output scende da $0,030 a $0,018, quindi il totale passa da $0,075 a $0,063, circa il 16%. I token di thinking sono fatturati come output, non sono gratuiti."
  },
  {
    q: "La tua pipeline Hydrogen estrae tabelle dai PDF. Dopo aver cambiato l'ID modello in gemini-helium, le richieste riescono ancora ma l'accuratezza cala sulle pagine ricche di testo. Qual è la causa più probabile?",
    options: [
      "Helium non accetta PDF",
      "Helium invia di default solo le immagini di pagina renderizzate; aggiungi page_text a content_layers",
      "Il piano gratuito tronca i PDF",
      "Il caching esplicito è stato rimosso"
    ],
    answer: 1,
    explain: "Di default viene inviato solo page_image. Impostare content_layers su [\"page_image\", \"page_text\"] ripristina lo strato di testo estratto. È un cambio silenzioso: nessun errore, solo un input diverso."
  },
  {
    q: "Perché la tabella di lancio di Google non può dirti se spostare un carico di lavoro da Claude a Helium?",
    options: [
      "Usa benchmark privati",
      "Ogni riga confronta Helium solo con Hydrogen, quindi non c'è una colonna tra fornitori, e alcune righe cambiano con l'harness",
      "Riporta solo i costi",
      "I numeri sono arrotondati"
    ],
    answer: 1,
    explain: "Il lancio di un successore si confronta con il predecessore. SWE-sweep passa da 9,1% a 18,9% solo cambiando l'harness, quindi anche dentro la tabella di Google lo scaffold conta quanto il modello."
  }
]} />

<Flashcards cards={[
  { front: "Gemini Helium: data, ID, cosa sostituisce", back: "18 dicembre 2026. gemini-helium, Stable, senza snapshot datato. Succede a gemini-4-hydrogen, per cui non è pubblicata alcuna data di ritiro." },
  { front: "Prezzi di Helium", back: "$1,50 input / $7,50 output per 1M di token (l'output include il thinking), letture dalla cache $0,075. Batch e Flex a metà prezzo. Priority $2,70 / $13,50. Identici a Hydrogen." },
  { front: "Livelli di thinking", back: "minimal, low, medium, high (default), xhigh. minimal è nuovo rispetto a Hydrogen. max_output_tokens include il thinking." },
  { front: "I due cambi di migrazione silenziosi", back: "I PDF usano di default solo le immagini di pagina (aggiungi page_text a content_layers). L'elaborazione video usa di default auto (imposta static per 1 FPS fisso)." },
  { front: "12 gennaio 2027", back: "Cambio del caching di Gemini 4: scritture a 1,25x l'input base, letture a 0,05x, TTL predefinito di 5 minuti. Helium ha solo il caching implicito." },
  { front: "Reindirizzamenti di dicembre", back: "gemini-4-argon va a gemini-4-carbon (15 dic). gemini-2.5-pro va a gemini-3.8-flash e gemini-2.5-flash a gemini-3.5-flash-lite (1 dic)." }
]} />

<Callout type="takeaways" items={[
  "Helium mantiene il listino di Hydrogen a $1,50 / $7,50. Il risparmio viene dai token di output in meno, e sui turni di agente ricchi di input il 40% di output in meno vale più vicino a una fattura più piccola del 16%.",
  "L'ID non ha versione né snapshot datato. Decidi se è accettabile prima di costruirci sopra una baseline di eval.",
  "Cinque voci di migrazione: rimuovi il caching esplicito, scegli i content_layers dei PDF, fissa il processing video, elimina i parametri di campionamento, restituisci i blocchi di pensiero invariati. Poi alza max_output_tokens.",
  "Dal 12 gennaio 2027 le scritture in cache di Gemini 4 costano 1,25x l'input. Misura prima il tuo tasso di hit della cache implicita.",
  "La tabella di lancio è solo Helium contro Hydrogen. Il recupero a contesto lungo (GraphWalks 86,8%) è il punto forte. Il coding (SWE-sweep 9,1%) non è un motivo per lasciare Claude."
]} />

## Fonti e approfondimenti

- [Google: Gemini Helium, fast AI for high-volume workloads (blog ufficiale, 18 dicembre 2026)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/): affermazioni di lancio, disponibilità, tabella dei benchmark
- [Google AI Studio: pagina del modello Gemini Helium](https://aistudio.google.com/docs/models/gemini-helium): ID modello, limiti, modalità, funzioni
- [Google AI Studio: What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium): livelli di thinking e note di migrazione
- [Google AI Studio: prezzi dell'API Gemini](https://aistudio.google.com/docs/pricing): listino, Batch/Flex/Priority, l'avviso sul caching del 12 gennaio 2027
- [Google AI Studio: changelog dell'API Gemini](https://aistudio.google.com/docs/changelog): successione di Hydrogen, deprecazioni e reindirizzamenti di dicembre

## Prossimi passi

- [Gemini per chi usa Claude](/docs/models/gemini-for-claude-users): l'orientamento più ampio se Gemini è nuovo per te
- [Gemini 3.8 Flash per chi usa Claude](/docs/models/gemini-3-8-flash): il precedente cavallo di battaglia e le abitudini sul thinking che valgono ancora
- [Quanto costa l'AI tra provider](/docs/models/what-ai-costs-across-providers): trasforma i listini per token in budget per task

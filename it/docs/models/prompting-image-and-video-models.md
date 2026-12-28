# Prompting dei modelli di immagini e video: su cosa concordano le guide ufficiali (e dove divergono)

> Source: https://derob98.github.io/ailmanac/it/docs/models/prompting-image-and-video-models · AILmanac (CC BY 4.0) · last verified 2026-12-28

Una guida di prompting multi-fornitore per la generazione di immagini e video, costruita sulla documentazione di OpenAI, Google e Black Forest Labs: l'anatomia condivisa, i parametri che le parole non sostituiscono, i prompt negativi, il testo nelle immagini, le modifiche, i riferimenti e i tempi del video.

<LevelBadge level="intermediate" />

Sai già come scrivere prompt per un modello di chat. I modelli di immagini e video leggono i prompt in modo diverso: alcune impostazioni funzionano solo come parametri API, certi fornitori non hanno alcun campo per i prompt negativi, e un prompt di modifica troppo descrittivo cambia cose che volevi mantenere. Questa pagina mette a confronto le guide ufficiali di prompting di OpenAI, Google e Black Forest Labs (FLUX), tiene ciò su cui concordano e segnala dove sono in disaccordo.

<Callout type="objectives" items={[
  "Scrivere un prompt per media con l'anatomia che ogni guida dei fornitori raccomanda",
  "Sapere quali controlli sono parametri API e non parole (dimensione, durata, trasparenza, numero di output)",
  "Gestire correttamente il «non includere X» per ogni fornitore, dato che le guide non concordano",
  "Ottenere testo leggibile in un'immagine o in un video",
  "Modificare senza danni collaterali e usare le immagini di riferimento per numero e ruolo",
  "Controllare il video: inquadratura singola o tagli, tempi, audio, dialoghi",
]} />

<VerifyNote lastVerified="2026-12-28" source="https://developers.openai.com/api/docs/guides/image-generation">
Costruita sulle guide ufficiali elencate in Fonti, lette il 2026-12-28: la guida alla generazione di immagini di OpenAI e il cookbook di prompting di GPT-Image-2.6, la pagina di generazione di immagini Nano Banana di Google, la pagina video di Gemini Omni Flash e la guida ai prompt di Imagen (Vertex AI), e la guida al prompting di FLUX 3 Image di Black Forest Labs. **Nomi dei modelli e limiti cambiano ogni mese nell'AI per i media.** Due esempi del 2026: OpenAI ha chiuso la Videos API di Sora 2 il 2026-09-24 senza un sostituto uno a uno (secondo la [pagina delle deprecazioni di OpenAI](https://developers.openai.com/api/docs/deprecations)), e la Gemini API di Google ha sostituito Veo 3.1 Preview con Gemini Omni Flash (secondo la [pagina video della Gemini API](https://aistudio.google.com/docs/video)). Le tecniche qui sotto sono la parte duratura; controlla la pagina di ogni fornitore per gli ID dei modelli e i numeri attuali. I centri assistenza di Midjourney e Runway bloccano la lettura automatica, quindi non sono citati qui.
</VerifyNote>

## Parole, parametri o un'immagine di riferimento?

La prima decisione per qualsiasi controllo è *dove* va messo. Le guide sono coerenti su questo, e sbagliare è il motivo più comune per cui un prompt «buono» fallisce.

```mermaid
flowchart TD
    A[Something you want to control] --> B{Is it a setting?<br/>size, aspect ratio, duration,<br/>transparency, number of outputs}
    B -- yes --> P[Set the API parameter.<br/>Prose alone won't do it]
    B -- no --> C{Can you show it?<br/>a face, a product, a style}
    C -- yes --> R[Attach a reference image<br/>and name its role in the prompt]
    C -- no --> D{Is this an edit<br/>of an existing output?}
    D -- yes --> E[Short prompt: change only X,<br/>keep everything else the same]
    D -- no --> W[Describe it in words:<br/>subject, setting, style, light, camera]
```

Casi concreti dalle guide:

- **La durata è un parametro.** La guida di Sora di OpenAI (ora archiviata) lo diceva chiaramente: scrivere «make it longer» nel prompt non serve a nulla; la lunghezza era impostata dal parametro `seconds`. Anche Gemini Omni Flash riceve la durata in `response_format`.
- **La trasparenza è un parametro.** Sia OpenAI sia Google dicono di impostare il parametro `background` su transparent e di descrivere solo il soggetto. Chiedere a parole una «scacchiera» o uno «sfondo trasparente» ti dà una scacchiera *disegnata*, che non è un canale alfa. OpenAI consiglia anche di verificare l'alfa decodificato prima di pubblicare.
- **Il rapporto d'aspetto è un parametro, ma il prompt deve essere coerente con esso.** La guida di FLUX mostra perché: un formato ultra-largo richiede contenuto su tutta la larghezza («scogliere da un lato, mare dall'altro»). Lo stesso prompt compresso in 9:16 non ha spazio per entrambi i lati.
- **Il numero di output è un parametro.** Le limitazioni indicate da Google osservano che Nano Banana non produce sempre il numero di immagini richiesto a parole; usa l'impostazione di conteggio della richiesta, dove esiste (quella di OpenAI è `n`).

## L'anatomia che ogni guida raccomanda

Togli il marchio dei fornitori e la struttura raccomandata è la stessa: **cos'è, cosa contiene, che aspetto ha e a cosa serve.**

| Elemento | Cosa scrivere | Perché (dalle guide) |
| --- | --- | --- |
| Prima il mezzo | «fotografia in bianco e nero su pellicola», «illustrazione vettoriale piatta», «render 3D» | Le didascalie di lancio di FLUX mettono per primi mezzo e stile; OpenAI dice di indicare esplicitamente «photorealistic» o «real photograph» quando lo vuoi |
| Soggetto e posizione | chi o cosa, e *dove* si trova ciascun elemento | FLUX: usa frasi per le relazioni, come chi tiene cosa e cosa sta dietro cosa |
| Ambientazione | luogo, momento del giorno, sfondo | Guida Imagen di Google: parti da soggetto, contesto e sfondo, stile |
| Luce | sorgente, direzione, morbida o dura | Tutte e tre le guide trattano l'illuminazione come un controllo primario |
| Camera | tipo di inquadratura, angolo, obiettivo | Google e FLUX usano entrambi il linguaggio di inquadratura e obiettivo; OpenAI considera i dati di camera indizi di aspetto, non fisica esatta |
| Scopo | «un logo per un brand di cosmesi minimalista di fascia alta» | Best practice di Nano Banana di Google: spiega l'intento; cambia l'output |

Due regole che sembrano opposte ma non lo sono:

- **I prompt brevi funzionano.** FLUX 3 Image espande da sé un prompt breve in una didascalia dettagliata; la guida di Sora archiviata notava che i prompt brevi lasciano al modello più libertà creativa.
- **Il dettaglio dà controllo.** Le best practice di Google dicono di essere iper-specifici. La conciliazione, che FLUX dichiara apertamente: **scrivi di più solo per i dettagli che vuoi controllare.** Tutto ciò che ometti, lo decide il modello.

Salta le parole di elogio. La guida di FLUX fa notare che le sue didascalie dettagliate non contengono «beautiful», «iconic» o «masterpiece»: ogni espressione nomina qualcosa che potresti indicare nell'inquadratura.

<PromptCard title="Un prompt di immagine strutturato (funziona con tutti e tre i fornitori)">{`Medium: Photorealistic product photograph, studio lighting.
Subject: A matte black ceramic coffee mug on a pale oak table,
handle facing right, steam rising from the coffee.
Setting: Plain warm-gray backdrop in one color, morning window light from the left.
Camera: 45-degree angle, 85mm lens look, shallow depth of field.
Purpose: Hero image for an online shop product page.
Text: The mug's side reads "SLOW MORNING" in small white sans-serif capitals.
No other text anywhere in the image.

API settings (not prose): aspect ratio 4:5, one output per request, PNG.`}</PromptCard>

## Prompt negativi: le guide non concordano

Qui i consigli multi-fornitore di solito sbagliano. Ecco cosa dice davvero ogni fonte:

| Fonte | C'è un campo per il prompt negativo? | Cosa consiglia la guida |
| --- | --- | --- |
| FLUX 3 Image | No | Sostituisci ogni negazione con ciò che dovrebbe esserci: «una passeggiata vuota», non «niente folla» |
| Immagini Gemini (Nano Banana) | Nessun campo dedicato | «Prompt negativi semantici»: descrivi la scena in positivo, per esempio «una strada vuota e deserta» |
| Imagen (guida ai prompt di Vertex AI) | Sì | Nel campo negativo, elenca semplicemente le cose indesiderate («wall, frame»), senza «no» o «don't» |
| Gemini Omni Flash (video) | No; il parametro non è supportato | Funzionano brevi negazioni *nel prompt*: «No dialogue», «No extra sound effects» |
| OpenAI GPT Image | No | Usa esclusioni esplicite dove contano: «no extra text»; nelle modifiche, indica cosa non deve comparire, come loghi o filigrane |

**Regola che vale per tutti e cinque:** per il *contenuto della scena*, descrivi ciò che vuoi vedere invece di ciò che non vuoi (una stanza vuota, un cielo sgombro, capelli sciolti). Tieni il «no X» esplicito per gli *extra discreti* che il modello potrebbe aggiungere da solo: testo in più, dialoghi, effetti sonori, filigrane. E non inviare mai la parola «no» in un campo negativo dedicato.

## Ottenere il testo giusto

Il rendering del testo è migliorato molto, ma ogni guida lo considera ancora l'elemento più rischioso.

<Steps items={[
  {title: "Cita le parole esatte", body: "OpenAI e FLUX dicono entrambi: metti il testo da renderizzare tra virgolette, così il modello separa le parole da stampare dalla descrizione che le circonda."},
  {title: "Di' dove e come appare", body: "Posizione (in alto al centro, sul cartello, sulla tazza) più tipografia (sans-serif in grassetto, lettering a mano) e dimensione. La guida di Imagen aggiunge che il posizionamento non è esatto: descrivilo, non farci affidamento."},
  {title: "Vieta gli extra", body: "OpenAI consiglia di aggiungere «no extra text». Nel video, Google suggerisce di definire cosa devono riportare cartelli e targhe sullo sfondo, altrimenti il modello inventa il testo."},
  {title: "Sii breve, scandisci i nomi rari", body: "La guida di Imagen suggerisce 25 caratteri o meno e al massimo due o tre frasi. OpenAI suggerisce di scandire lettera per lettera i nomi di marca insoliti e di usare qualità media o alta per il testo piccolo."},
  {title: "Controlla ogni carattere", body: "La guida di OpenAI dice di verificare testo, etichette e numeri generati. Google osserva che Gemini dà il meglio se prima generi il testo e poi chiedi l'immagine che lo contiene."},
]} />

## Modificare senza danni collaterali

Tutti e tre i fornitori convergono sulla stessa disciplina di modifica:

- **Indica una modifica e proteggi il resto.** Esempio Nano Banana di Google: «Update this infographic to be in Spanish. Do not change any other elements of the image.» OpenAI: scrivi «change only X», poi elenca cosa preservare (identità, geometria, layout, illuminazione, etichette).
- **Tieni brevi i prompt di modifica.** La guida di Google su Omni Flash avverte che prompt di modifica troppo descrittivi causano cambiamenti indesiderati. Il suo esempio riscrive una lunga richiesta di rimuovere un telefono in «Make the phone invisible. Keep everything else the same.»
- **Itera a turni, non ricominciando da capo.** Google chiama la conversazione multi-turno «il modo raccomandato per iterare»; sia Google sia OpenAI permettono di concatenare dall'output precedente (`previous_interaction_id` nella Interactions API di Google, `previous_response_id` nella Responses API di OpenAI) invece di ricaricare.
- **Identico al pixel significa compositing.** Il cookbook di OpenAI è esplicito: un prompt non può garantire che le zone non toccate restino identiche. Se ti serve, ricomponi tu la modifica approvata nell'originale.

<PromptCard title="Schema di prompt di modifica">{`Change only: the jacket color, from navy to forest green.
Keep exactly the same: the person's face and pose, the background,
the lighting, the framing, and the text on the sign.`}</PromptCard>

## Immagini di riferimento: numerale e dai a ciascuna un ruolo

La guida di OpenAI dice di assegnare a ogni riferimento un numero e un ruolo (soggetto, stile, abbigliamento, sfondo). Quella di FLUX dice di riferirsi agli input per posizione, «image 1», «image 2». Stessa idea: il modello non può indovinare quale immagine sia il volto e quale la palette di colori.

<PromptCard title="Prompt con più riferimenti">{`Image 1 is the product: keep its shape, label and color exactly.
Image 2 is the style reference: match its soft pastel palette and paper texture.
Image 3 is the background location.
Create a flat-lay of the product from image 1, on a table in the setting
from image 3, rendered in the style of image 2.`}</PromptCard>

Quanti riferimenti accetta un modello varia molto e cambia a ogni versione (gli ultimi modelli Nano Banana di Google ne indicano fino a 14; Gemini Omni Flash fino a 6 per il video). Controlla la pagina aggiornata prima di progettare un flusso di lavoro attorno a un numero.

## Video: inquadrature, tempi, suono

Il video aggiunge tempo, movimento di camera e audio. L'attuale guida di Google e la guida di Sora archiviata di OpenAI concordano sul mestiere:

- **Decidi tra inquadratura singola e tagli.** Gemini Omni Flash per impostazione predefinita produce alcune inquadrature con una narrazione propria. Per una sola scena devi chiederlo: «single continuous shot», «no scene cuts».
- **Un'impostazione di camera, un'azione, una ricetta di luce per inquadratura.** È la regola della guida di Sora; i prompt multi-inquadratura vanno bene se ogni blocco resta distinto.
- **Cronometra i momenti.** Omni Flash accetta il linguaggio naturale («After 3 seconds, a woman enters») o uno script con timecode. La guida di Sora cronometrava il movimento a conteggi («four steps to the window, pauses»).
- **Descrivi l'audio, o lo sceglie il modello.** Omni Flash genera una colonna sonora per impostazione predefinita; descrivi la musica che vuoi, oppure scrivi «No dialogue». La guida di Sora teneva i dialoghi brevi in un blocco etichettato: una clip di 4 secondi sta in una o due battute brevi.
- **Riusa formulazioni identiche per i personaggi ricorrenti.** La guida di Sora avvertiva che piccole variazioni di formulazione possono alterare l'identità tra le inquadrature; un'immagine di riferimento è un ancoraggio più solido, dove supportata.
- **Le clip più brevi seguono meglio le istruzioni.** La guida di Sora suggeriva che due clip brevi montate insieme possono battere una lunga.

<PromptCard title="Prompt video con timecode (stile Gemini Omni Flash)">{`[0-4s] Continuous handheld shot: a cyclist rides through a rain-wet street
at dusk, neon signs reflecting in puddles.
[4-8s] Same shot, no cut: she brakes at a red light and looks up at the sky.
[8-10s] Camera slowly pushes in on her face as the light turns green.
Sound: rain hiss, distant traffic, a soft synth pad. No dialogue.
Single continuous shot, no scene cuts.`}</PromptCard>

## Lascia che Claude scriva il prompt

Claude non genera immagini né video, ma è un ottimo autore di prompt per i modelli che lo fanno (vedi [Generazione di media con l'AI](/docs/foundations/ai-media-generation)). Dagli il brief e le regole di questa pagina:

<PromptCard title="Incolla in Claude">{`Write a prompt for [image or video] generation on [tool name].
Brief: [what it's for, audience, the scene].

Rules:
- Start with the medium, then subject and placement, setting, light, camera, purpose.
- Describe only things visible in the frame. No praise words like "stunning".
- Describe absent things positively (empty, clear, plain) instead of "no X",
  except a final line forbidding extra text, dialogue or watermarks.
- Quote any text to render and say where it goes and how it looks.
- For video: say single shot or list cuts with [0-4s] timecodes, and describe the audio.
- After the prompt, list the API settings separately: aspect ratio or size,
  duration, transparency, number of outputs.`}</PromptCard>

## Errori comuni

<Callout type="warning" items={[
  "Mettere le impostazioni nella prosa: «fallo di 20 secondi», «sfondo trasparente», «dammi 4 versioni». Usa i parametri.",
  "Scrivere «no cars» in un prompt di immagine su un modello senza campo negativo. Descrivi invece la strada vuota.",
  "Prompt di modifica lunghi e descrittivi. Cambiano cose che volevi mantenere; indica una modifica e proteggi il resto.",
  "Immagini di riferimento senza etichetta. Numerale e dai a ciascuna un ruolo.",
  "Fidarsi di testo o numeri renderizzati senza controllare ogni carattere.",
  "Copiare l'ID di un modello da un post di blog. Solo nel 2026 sono state chiuse sia la API di Sora di OpenAI sia Veo 3.1 Preview nella Gemini API di Google.",
]} />

<Quiz title="Verifica te stesso" questions={[
  {
    q: "Vuoi una clip di 16 secondi e il tuo prompt dice «make the video 16 seconds long». Cosa dice la guida?",
    options: [
      "Funziona su ogni modello video",
      "La durata è un parametro API; dirla nella prosa non la imposta",
      "Aggiungi «please» e obbedirà",
      "Scrivi la lunghezza nel prompt negativo"
    ],
    answer: 1,
    explain: "La guida di Sora di OpenAI diceva che «make it longer» nel prompt non fa nulla, e Gemini Omni Flash riceve la durata in response_format. Le impostazioni vanno nei parametri."
  },
  {
    q: "Con FLUX 3 Image, quale prompt toglie meglio la folla da una scena di mare?",
    options: [
      "«A seaside promenade, no crowds»",
      "Metti «crowds» nel campo negative_prompt",
      "«An empty seaside promenade at dawn»",
      "«A seaside promenade, don't show people, avoid crowds»"
    ],
    answer: 2,
    explain: "FLUX 3 Image non ha un campo per il prompt negativo, e la sua guida dice di descrivere ciò che riempie lo spazio: una passeggiata vuota."
  },
  {
    q: "Ti serve un logo con sfondo trasparente. Cosa consigliano sia OpenAI sia Google?",
    options: [
      "Chiedere nel prompt uno sfondo a scacchiera",
      "Impostare il parametro background su transparent e descrivere solo il soggetto",
      "Chiedere uno sfondo bianco e rimuoverlo dopo",
      "Usare un prompt negativo che elenca «background»"
    ],
    answer: 1,
    explain: "Una scacchiera disegnata non è un canale alfa. Entrambi i fornitori usano un parametro background (con output PNG o WebP) e dicono di descrivere solo il soggetto."
  },
]} />

<Flashcards cards={[
  { front: "Dove va il rapporto d'aspetto?", back: "Nel parametro API, e il prompt deve essere coerente con esso: dai a un formato largo qualcosa che ne riempia la larghezza." },
  { front: "Prompt negativo semantico", back: "Il termine di Google per descrivere in positivo la scena desiderata («una strada vuota e deserta») invece di elencare cosa escludere." },
  { front: "Schema del prompt di modifica", back: "Cambia solo X. Mantieni tutto il resto uguale. Breve batte descrittivo: i prompt di modifica lunghi causano cambiamenti indesiderati." },
  { front: "Rendering del testo, in una riga", back: "Cita le parole esatte, indica posizione e tipografia, vieta il testo extra, sii breve, poi controlla ogni carattere." },
  { front: "Immagini di riferimento", back: "Numera ciascuna e dalle un ruolo: soggetto, stile, abbigliamento, sfondo." },
  { front: "Inquadratura singola su Gemini Omni Flash", back: "Per impostazione predefinita produce più inquadrature. Chiedi «single continuous shot, no scene cuts» se ne vuoi una sola." },
]} />

<Callout type="tip" items={[
  "Le impostazioni sono parametri. Gli aspetti che puoi mostrare sono riferimenti. Tutto il resto sono parole.",
  "Prima il mezzo, poi soggetto e posizione, ambientazione, luce, camera, scopo. Dettaglio solo dove vuoi controllo.",
  "Descrivi in positivo ciò che è assente; riserva il «no X» agli extra come testo, dialoghi e filigrane.",
  "Modifiche: un solo cambiamento, proteggi il resto, itera a turni.",
]} />

## Fonti

- OpenAI — Image generation guide: https://developers.openai.com/api/docs/guides/image-generation
- OpenAI Cookbook — GPT-Image-2.6 prompting guide: https://developers.openai.com/cookbook/examples/multimodal/image-gen-1.5-prompting_guide
- OpenAI Cookbook — Sora 2 prompting guide (archiviata): https://developers.openai.com/cookbook/examples/sora/sora2_prompting_guide
- OpenAI — Deprecations (chiusura della Videos API di Sora 2 il 2026-09-24): https://developers.openai.com/api/docs/deprecations
- Google — Nano Banana image generation (guida al prompting, best practice, limitazioni): https://aistudio.google.com/docs/image-generation
- Google — Gemini Omni Flash video generation and prompt guide: https://aistudio.google.com/docs/omni
- Google — Video generation in the Gemini API: https://aistudio.google.com/docs/video
- Google Cloud — Imagen prompt and image attribute guide: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/image/img-gen-prompt-guide
- Black Forest Labs — FLUX prompting guide: https://docs.bfl.ai/guides/prompting_summary
- Black Forest Labs — FLUX technical parameters (prompt negativi, rapporto d'aspetto): https://docs.bfl.ml/guides/prompting_unified_technical

## Prossimi passi

- [Media generativi: immagini, audio, video](/docs/models/generative-media-image-audio-video) — la mappa degli strumenti, aperti contro chiusi, e diritti e provenienza
- [Portare i prompt da un modello all'altro](/docs/models/porting-prompts-across-models) — la stessa disciplina per i modelli di testo
- [Video esplicativi con l'AI: la pipeline guidata dal codice](/docs/models/ai-explainer-videos-code-driven) — quando il video generato è lo strumento sbagliato e dovrebbe essere un programma a disegnare i fotogrammi

# Generazione di media con l'AI (immagini, audio, video)

> Source: https://derob98.github.io/ailmanac/it/docs/foundations/ai-media-generation · AILmanac (CC BY 4.0) · last verified 2026-08-02

Dove si colloca la generazione di immagini, audio e video — e dove Claude può e non può aiutarti.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Distinguere la comprensione dei media (input) dalla generazione di media (output)",
  "Conoscere le tre categorie di generazione: immagini, audio, video",
  "Usare Claude come regista: brief, prompt, shot list e revisione critica",
  "Ricordare le basi dell'uso responsabile: diritti, consenso, trasparenza",
]} />

<VerifyNote lastVerified="2026-08-02" source="https://platform.claude.com/docs">
Quali media un dato modello Claude può accettare come input o produrre cambia nel tempo — verifica le capacità multimodali attuali nella documentazione ufficiale.
</VerifyNote>

Gran parte di questo sito parla di lavoro con il **testo** (e di lettura di immagini/PDF). Ma "AI" significa anche **generare** immagini, audio e video. Ecco come si inserisce il tema — e una nota onesta su dove si colloca Claude.

## Due cose diverse: comprendere e generare

- **Comprendere i media (input).** Claude è **multimodale**: può *guardare* immagini e leggere PDF per analizzarli, estrarne informazioni e descriverli — vedi [Vision, PDF e file in input](/docs/api/vision-pdf-files).
- **Generare media (output).** Creare *nuove* immagini, audio o video è una **classe di modelli diversa** (modelli di diffusione/audio/video), spesso offerti da altri strumenti o fornitori. Considera "crea un'immagine" una capacità separata da "ragiona su questa immagine".

:::note[Dove si colloca Claude]
Il punto di forza di Claude è il linguaggio e il ragionamento (e la comprensione dell'input visivo). Per *produrre* immagini, audio o video userai in genere strumenti generativi dedicati. Claude è eccellente come **regista**: scrive i prompt dettagliati, i brief, le shot list e gli script che quegli strumenti usano — e ne critica i risultati.
:::

## Il panorama (categorie, non raccomandazioni)

- **Generazione di immagini** — modelli text-to-image per arte, mockup, visual di marketing.
- **Audio** — sintesi vocale (voci), generazione di musica, trascrizione (speech-to-text).
- **Video** — text-to-video e image-to-video, in rapida evoluzione.

Qui non classifichiamo prodotti specifici (cambiano ogni mese); valutali come qualsiasi modello — [Scegliere un modello e un fornitore](/docs/foundations/choosing-a-model-provider). Per una mappa neutrale rispetto ai fornitori degli strumenti reali, vedi [Media generativi: immagini, audio, video](/docs/models/generative-media-image-audio-video).

## Usare Claude per ottenere media migliori

Il ciclo del regista, in quattro mosse:

<Steps items={[
  {title: "Brief", body: "Spiega a Claude a cosa serve l'asset, chi lo vedrà, il formato (immagine, clip, voce fuori campo) e gli eventuali vincoli rigidi come il rapporto d'aspetto o i colori del brand."},
  {title: "Costruzione del prompt", body: "Chiedi a Claude di trasformare l'idea grezza in un prompt di generazione ricco e specifico: soggetto, stile, illuminazione, composizione. Per video o audio, chiedi invece uno script, una scomposizione in scene o una shot list."},
  {title: "Genera altrove", body: "Incolla il prompt nello strumento dedicato per immagini, audio o video e produci alcune varianti."},
  {title: "Critica e itera", body: "Descrivi cosa non va (oppure allega il risultato, perché Claude sa leggere le immagini) e fai raffinare il prompt a Claude, cambiando una cosa alla volta."},
]} />

<PromptCard title="Claude come regista (incollalo in Claude, poi usa l'output nel tuo strumento per immagini)">{`I need an image for [where it will be used, e.g. a blog header about remote work].
Audience: [who]. Format: [aspect ratio, e.g. 16:9]. Constraints: [brand colors, no text in image, etc.].

Write 3 alternative image-generation prompts. Each one should name:
the subject, the setting, the style or medium (photo, illustration, 3D),
lighting, camera framing, and mood. Keep each under 80 words.
Then tell me which one you'd pick and why.`}</PromptCard>

Vuoi il dettaglio fornitore per fornitore su come i modelli di immagini e video leggono i prompt (e sui parametri che fanno ciò che le parole non riescono a fare)? Vedi [Prompting dei modelli di immagini e video](/docs/models/prompting-image-and-video-models).

## Uso responsabile

I media generati sollevano questioni concrete: diritti e licenze degli output, deepfake e consenso, trasparenza. Usali in modo etico ed etichetta i media generati dall'AI dove conta — vedi [Uso responsabile](/docs/security/responsible-use).

<Quiz title="Verifica te stesso" questions={[
  {
    q: "Vuoi che Claude ti aiuti con una nuova immagine di marketing. Quale ruolo svolge meglio?",
    options: [
      "Genera lui stesso l'immagine finale",
      "Il regista: scrive il prompt, il brief o la shot list e critica i risultati",
      "Elimina la necessità di controllare le licenze",
      "Nessuno, perché non può lavorare con le immagini"
    ],
    answer: 1,
    explain: "Generare media è una classe di modelli diversa. Il punto di forza di Claude è il linguaggio e il ragionamento: scrive i prompt e i brief che quegli strumenti usano e critica ciò che ne esce."
  },
  {
    q: "Claude che analizza uno screenshot che hai caricato è un esempio di...",
    options: [
      "Generazione di media (output)",
      "Comprensione dei media (input)",
      "Text-to-video",
      "Speech-to-text"
    ],
    answer: 1,
    explain: "Claude è multimodale sul lato input: può guardare immagini e leggere PDF. Produrre nuove immagini è il lato separato della generazione."
  },
  {
    q: "Quale di queste fa parte dell'uso responsabile dei media generati?",
    options: [
      "Dare per scontato che ogni output sia libero per uso commerciale",
      "Clonare la voce di una persona reale senza chiederglielo",
      "Controllare i diritti dell'output ed etichettare i media generati dall'AI dove conta",
      "Rimuovere i metadati di provenienza prima di pubblicare"
    ],
    answer: 2,
    explain: "Diritti e licenze, consenso rispetto ai deepfake e trasparenza sono i tre temi segnalati dalla pagina."
  },
]} />

<Callout type="tip" items={[
  "Comprendere i media e generarli sono capacità diverse, di solito affidate a modelli diversi.",
  "Lascia dirigere Claude: brief, prompt, critica, poi itera cambiando una cosa alla volta.",
  "Controlla i diritti, ottieni il consenso per volti o voci reali e dichiara i media generati dall'AI.",
]} />

## Prossimi passi

- [Prompting dei modelli di immagini e video](/docs/models/prompting-image-and-video-models)
- [Vision, PDF e file in input](/docs/api/vision-pdf-files)
- [Uso responsabile, etica e verifica](/docs/security/responsible-use)

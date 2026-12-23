# Claude su mobile

> Source: https://derob98.github.io/ailmanac/it/docs/claude-app/mobile · AILmanac (CC BY 4.0) · last verified 2026-08-02

Le app per iOS e Android come superficie a pieno titolo.

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Decidere, compito per compito, se la superficie giusta sia il mobile o il desktop",
  "Usare gli input che ha solo un telefono: voce, fotocamera e menu di condivisione",
  "Eseguire il flusso \"cattura a voce, rifinisci sullo schermo\" su entrambi i dispositivi",
  "Sapere quale lavoro rimandare di proposito al desktop invece di forzare il telefono"
]} />

<VerifyNote lastVerified="2026-08-02" source="https://www.anthropic.com">
Le funzioni mobile e la disponibilità per piattaforma cambiano — verifica le funzionalità attuali negli store delle app o nella documentazione ufficiale.
</VerifyNote>

Claude non è solo una scheda del desktop. Le **app per iOS e Android** lo mettono in tasca — ideali per catturare idee, fare domande rapide e usare la [voce](/docs/claude-app/voice-mode) in movimento.

## In cosa il mobile eccelle

- **Catturare in movimento.** Un pensiero in ascensore, la foto di una lavagna, un rapido "riassumi questo" — il mobile dà il meglio con input che altrimenti perderesti.
- **Voce al primo posto.** Parlare è spesso più veloce che digitare su un telefono — vedi [Modalità vocale](/docs/claude-app/voice-mode).
- **Foto e screenshot.** Fotografa un menu, un modulo, un messaggio di errore, un cartello e fai domande (input multimodale).
- **Continuità.** Conversazioni e [Progetti](/docs/claude-app/projects) si sincronizzano, quindi puoi iniziare sul mobile e finire sul desktop.

## Cosa va meglio sul desktop

- **Scrittura e revisione** di testi lunghi.
- Lavorare con **documenti grandi** o molti file.
- Gli **[Artifact](/docs/claude-app/artifacts)** e tutto ciò che trae vantaggio dallo spazio sullo schermo.
- Il lavoro da **sviluppatore** ([Claude Code](/docs/claude-code/what-is-claude-code) è desktop/CLI).

## Un buon flusso di lavoro mobile

**Cattura a voce → rifinisci sullo schermo.** Butta giù un'idea confusa a [voce](/docs/claude-app/voice-mode) mentre cammini, poi chiedi a Claude di *"trasformare quella trascrizione in uno schema pulito."* Il telefono raccoglie la materia grezza; la rifinisci ovunque.

<Steps items={[
  {
    title: "Cattura sul telefono, senza correggere",
    body: "Usa la [voce](/docs/claude-app/voice-mode) o la fotocamera finché il pensiero è fresco. Non cercare di ordinarlo — lo scopo è non perderlo."
  },
  {
    title: "Di' cos'è, così il disordine è previsto",
    body: "Una riga come *\"questo è uno sfogo vocale grezzo, non ripulirlo ancora\"* impedisce a Claude di rifinire troppo presto un'idea ancora informe."
  },
  {
    title: "Passa al desktop e dagli forma",
    body: "La stessa conversazione è lì. Ora chiedi lo schema, la bozza o l'[Artifact](/docs/claude-app/artifacts) — su uno schermo dove puoi davvero modificare."
  },
  {
    title: "Tieni il contesto ricorrente in un Progetto",
    body: "Se catturi ripetutamente sullo stesso argomento, mettilo in un [Progetto](/docs/claude-app/projects) così ogni cattura arriva con il contesto già caricato."
  }
]} />

<PromptCard title="Cattura ora, dai forma dopo">
{`This is a raw voice dump from a walk — don't polish it yet. Just read it
back to me as a numbered list of the distinct ideas you can find, so I can
see what's actually in there. I'll tell you which ones to develop.`}
</PromptCard>

:::tip[Usa il menu di condivisione]
Su mobile spesso puoi condividere testo, link e immagini direttamente in Claude da altre app — un modo rapido per chiedere "riassumi questo" senza copia-incolla.
:::

<Quiz questions={[
  {
    q: "Devi riscrivere un rapporto di 4.000 parole con una revisione pesante. Quale superficie?",
    options: [
      "Mobile — le app si sincronizzano, quindi è indifferente",
      "Desktop — la scrittura lunga e i documenti grandi richiedono spazio sullo schermo",
      "Mobile a voce, perché parlare è più veloce che digitare",
      "Una qualsiasi; il fattore limitante è solo il modello"
    ],
    answer: 1,
    explain: "Il mobile vince sulla *cattura*; il desktop vince sulla *revisione*. Riscrivere pesantemente un documento lungo è proprio il caso da rimandare a uno schermo grande."
  },
  {
    q: "Cosa rende il telefono davvero migliore del desktop per alcuni compiti?",
    options: [
      "Ha una finestra di contesto più grande",
      "Esegue un modello più veloce",
      "Ha input che il desktop non ha: voce, fotocamera e menu di condivisione",
      "I Progetti sono solo per mobile"
    ],
    answer: 2,
    explain: "Il vantaggio del telefono è l'input, non l'intelligenza: una fotocamera per lavagne e messaggi di errore, la voce per catturare a mani libere e il menu di condivisione per inviare contenuti da qualsiasi app."
  },
  {
    q: "Perché dire a Claude \"questo è uno sfogo vocale grezzo, non ripulirlo ancora\"?",
    options: [
      "Disattiva la trascrizione",
      "Porta l'app in modalità vocale",
      "Impedisce a Claude di rifinire un'idea ancora informe prima che tu abbia scelto una direzione",
      "È necessario perché i Progetti si sincronizzino"
    ],
    answer: 2,
    explain: "Indicare il materiale come grezzo tiene Claude in modalità \"mostrami cosa c'è\" invece di impegnarsi in una bozza che potresti non volere."
  }
]} />

<Callout type="takeaways" items={[
  "Dividi per compito, non per abitudine: il telefono cattura, il desktop rivede",
  "Voce, fotocamera e menu di condivisione sono i veri vantaggi del telefono — sfruttali",
  "Etichetta una cattura come grezza così Claude la organizza invece di stenderla in bozza troppo presto",
  "Conversazioni e Progetti si sincronizzano, quindi iniziare sul mobile non ti costa nulla"
]} />

## Prossimi passi

- [Parlare con Claude (Modalità vocale)](/docs/claude-app/voice-mode)
- [Iniziare con Claude.ai](/docs/claude-app/getting-started)
- [Produttività quotidiana](/docs/playbooks/productivity)

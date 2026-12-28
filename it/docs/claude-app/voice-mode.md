# Parlare con Claude (Modalità vocale)

> Source: https://derob98.github.io/ailmanac/it/docs/claude-app/voice-mode · AILmanac (CC BY 4.0) · last verified 2026-08-02

Conversazioni vocali a mani libere e multilingue nelle app di Claude.

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Conoscere i tre compiti in cui la modalità vocale è davvero migliore della digitazione",
  "Avviare una conversazione vocale e capire cosa viene salvato nella chat",
  "Formulare una richiesta parlata in modo che la risposta non divaghi",
  "Usare il flusso \"voce in ingresso, testo in uscita\": cattura a voce, rifinisci sullo schermo"
]} />

<VerifyNote lastVerified="2026-08-02" source="https://platform.claude.com/docs">
Disponibilità della voce, lingue supportate e comandi esatti variano per app e piano e cambiano spesso — verifica il comportamento attuale nell'aiuto/documentazione ufficiale di Claude.
</VerifyNote>

A volte l'input più veloce è la tua voce. La modalità vocale ti permette di **parlare** con Claude e di ascoltare o leggere le sue risposte — ottima per catturare idee, pensare ad alta voce o usare Claude a mani libere.

## Per cosa è utile

- **Catturare idee in movimento** — racconta un pensiero confuso; chiedi a Claude di strutturarlo.
- **Momenti a mani libere** — camminare, andare al lavoro, cucinare.
- **Esercitarsi e fare brainstorming** — un botta e risposta viene naturale a voce.
- **Accessibilità** — per molte persone parlare può essere più semplice che digitare (vedi [Accessibilità](/docs/playbooks/accessibility)).

## Per iniziare

<Steps items={[
  {
    title: "Apri l'app di Claude",
    body: "In genere l'app mobile — la disponibilità varia per piattaforma e piano, quindi se non vedi il comando controlla la nota qui sopra."
  },
  {
    title: "Avvia una conversazione vocale dalla schermata della chat",
    body: "La voce è una modalità *dentro* una normale conversazione, non un posto separato. Tutto ciò che dici finisce nella stessa chat in cui altrimenti scriveresti."
  },
  {
    title: "Parla in modo naturale, poi fai una pausa",
    body: "Claude risponde e una **trascrizione** viene salvata nella chat — così puoi rivedere, copiare o continuare a lavorare con ciò che hai detto come testo."
  },
  {
    title: "Scegli lo stile di interazione adatto al momento",
    body: "Di solito puoi passare da **premi per parlare** a **mani libere**. È **multilingue**, quindi parla la lingua in cui pensi invece di tradurre nella tua testa."
  }
]} />

## Consigli per buoni risultati vocali

- **Metti la richiesta all'inizio.** "Aiutami a delineare un discorso di nozze — tre minuti, caloroso e divertente" funziona meglio che girarci intorno.
- **Di' il formato che vuoi.** "Dammi cinque punti elenco" — altrimenti le risposte parlate possono divagare.
- **Usa la voce per abbozzare, lo schermo per rifinire.** Cattura a voce, poi sistema il testo nella stessa chat.

<PromptCard title="Richiesta parlata con la richiesta in testa">
{`Help me outline a three-minute wedding speech — warm and funny, for my
sister. Give me five bullet points, then stop so I can react to them.`}
</PromptCard>

:::tip[Voce in ingresso, testo in uscita]
Un flusso potente: sfogati a voce, poi scrivi *"trasformalo in un'email pulita"* — la trascrizione diventa la tua materia prima.
:::

<PromptCard title="Trasforma uno sfogo vocale in qualcosa di utilizzabile">
{`Everything above is a raw voice transcript — I was thinking out loud, so
it's repetitive and out of order. Turn it into a clean outline with headings.
Keep my own phrasing where it's good; cut the filler. Don't add ideas I
didn't say.`}
</PromptCard>

<Quiz questions={[
  {
    q: "Racconti a voce un'idea confusa di cinque minuti e la risposta divaga. Qual è la causa più probabile?",
    options: [
      "La modalità vocale usa un modello più debole della chat testuale",
      "Non hai mai indicato all'inizio la richiesta o il formato dell'output",
      "Le trascrizioni non vengono salvate, quindi Claude ha perso l'inizio",
      "L'input multilingue peggiora la qualità della risposta"
    ],
    answer: 1,
    explain: "Le richieste parlate divagano quando girano intorno. Metti la richiesta in testa e indica il formato — \"dammi cinque punti elenco\" — e la risposta si stringe."
  },
  {
    q: "Dopo una conversazione vocale, cosa puoi fare con ciò che hai detto?",
    options: [
      "Niente — le sessioni vocali sono effimere e non lasciano traccia",
      "Solo riascoltare l'audio",
      "Lavorare con la trascrizione salvata come testo nella stessa chat",
      "Esportarlo, ma solo da desktop"
    ],
    answer: 2,
    explain: "Una trascrizione viene salvata nella chat. È ciò che rende possibile il flusso \"voce in ingresso, testo in uscita\": la trascrizione diventa materia prima che poi chiedi a Claude di rimodellare."
  },
  {
    q: "Quale lingua dovresti parlare usando la modalità vocale?",
    options: [
      "L'inglese, poi chiedere una traduzione",
      "La lingua in cui pensi — la modalità vocale è multilingue",
      "Qualunque lingua con cui è stato creato il tuo account",
      "Deve coincidere con la lingua dell'interfaccia dell'app"
    ],
    answer: 1,
    explain: "È multilingue, quindi tradurre nella tua testa prima di parlare aggiunge solo attrito e fa perdere sfumature."
  }
]} />

<Callout type="takeaways" items={[
  "La voce vince sull'*input* — catturare, momenti a mani libere e accessibilità — non sulla revisione di testi lunghi",
  "Metti la richiesta in testa e indica il formato dell'output, altrimenti le risposte parlate divagano",
  "La trascrizione è il vero risultato: cattura a voce, poi rimodellala come testo",
  "Disponibilità e comandi variano per app e piano — verifica sulla documentazione ufficiale"
]} />

## Prossimi passi

- [Claude Voice con Opus e Sonnet (aggiornamento di luglio 2026)](/docs/models/claude-voice-2026-opus-sonnet) — cosa è cambiato, selettore del modello durante la chiamata, app collegate in modalità vocale e in cosa differisce da GPT-Live
- [Claude su mobile](/docs/claude-app/mobile)
- [Iniziare con Claude.ai](/docs/claude-app/getting-started)
- [Accessibilità: Claude come strumento di assistenza](/docs/playbooks/accessibility)

# Accessibilità: Claude come strumento assistivo

> Source: https://derob98.github.io/ailmanac/it/docs/playbooks/accessibility · AILmanac (CC BY 4.0)

Usare Claude in caso di dislessia, ipovisione, neurodivergenza e per imparare le lingue.

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Nominare cinque modi in cui Claude può fare da strumento assistivo: carico di lettura, ipovisione, concentrazione, studio delle lingue e ansia da scrittura",
  "Copiare tre prompt pronti che adattano un testo al tuo ritmo, formato e lingua",
  "Conoscere i limiti: è un aiuto, non un medico, e decidi tu cosa condividere"
]} />

Uno degli usi più significativi dell'IA è anche quello che riceve meno attenzione: come **strumento assistivo**. Claude può adattare le informazioni a *te* — al tuo ritmo, al tuo formato, alla tua lingua — e questo può davvero mettere alla pari.

## In che modi aiuta

- **Dislessia / carico di lettura** — "riscrivi con frasi brevi e semplici", "riassumi i punti chiave", "spiegamelo in parole semplici".
- **Ipovisione** — abbinalo alla [modalità vocale](/docs/claude-app/voice-mode) per ascoltare e dettare; chiedi un testo pulito e ben strutturato, che gli screen reader gestiscono bene. Se usi la CLI, Claude Code ha [modalità screen reader e impostazioni di accessibilità](/docs/claude-code/accessibility) dedicate.
- **Neurodivergenza / concentrazione (ADHD, ecc.)** — "trasformalo in una checklist", "qual è il prossimo passo, uno solo?", trasforma un muro di testo in un piano chiaro, scrivi la bozza dell'email su cui sei bloccato.
- **Chi studia una lingua** — tradurre, semplificare, spiegare modi di dire, fare conversazione, o avere la stessa idea a livelli di difficoltà diversi.
- **Ansia da scrittura** — ottieni una prima bozza senza giudizi su cui reagire, abbassando la soglia per cominciare.

## Prompt da provare

Sostituisci la parte tra parentesi graffe con il tuo testo.

<PromptCard title="Rendilo facile da leggere">{`Rewrite this so it's easy to read: short sentences, simple words, one idea per
line. Keep all the meaning. Text: {paste}`}</PromptCard>

<PromptCard title="Trasformalo in una checklist">{`Turn this into a step-by-step checklist with the single most important step
marked. {paste}`}</PromptCard>

<PromptCard title="Imparalo nella tua lingua">{`Explain this in {your language}, then give me 3 phrases to practice.`}</PromptCard>

## Da tenere a mente

- **È un aiuto, non un medico.** Per decisioni su salute, medicina o diritto consulta un professionista e verifica tutto ciò che è importante ([Uso responsabile](/docs/security/responsible-use)).
- **Voce e mobile** lo rendono disponibile ovunque tu sia ([Modalità vocale](/docs/claude-app/voice-mode), [Mobile](/docs/claude-app/mobile)).
- **I dati sono tuoi** — condividi solo ciò con cui ti senti a tuo agio ([Privacy](/docs/foundations/privacy)).

:::tip[Il sito stesso]
Anche AILmanac punta a essere accessibile: linguaggio chiaro, badge di livello, navigazione da tastiera, buon contrasto. Hai trovato un problema di accessibilità? [Segnalacelo](/docs/contribute/contribute-in-10-minutes).
:::

<Quiz title="Mettiti alla prova" questions={[
  {q: "Sei ipovedente e usi soprattutto Claude Code nel terminale. A cosa ti rimanda questa pagina?", options: ["A niente: la CLI non è accessibile", "Alla modalità screen reader e alle impostazioni di accessibilità dedicate di Claude Code, più la modalità vocale per ascoltare e dettare", "Solo all'app mobile"], answer: 1, explain: "La pagina abbina la modalità vocale a testi puliti e adatti agli screen reader, e per chi usa la CLI linka la modalità screen reader e le impostazioni di accessibilità di Claude Code."},
  {q: "Un muro di testo ti blocca nell'iniziare un compito. Quale tipo di prompt di questa pagina si adatta meglio?", options: ["Chiedere una versione più lunga e dettagliata", "Chiedere a Claude di trasformarlo in una checklist e indicare il prossimo passo", "Chiedere a Claude di tradurlo in un'altra lingua"], answer: 1, explain: "Per concentrazione e neurodivergenza, la pagina suggerisce 'trasformalo in una checklist' e 'qual è il prossimo passo, uno solo?'"},
  {q: "Claude ti ha semplificato una lettera su una decisione medica. Cosa dovresti fare prima di agire?", options: ["Agire subito: la semplificazione conserva tutto il significato", "Verificare le cose importanti con un professionista: Claude è un aiuto, non un medico", "Chiedere a Claude di confermare la propria risposta"], answer: 1, explain: "La pagina è esplicita: per decisioni su salute, medicina o diritto, consulta un professionista e verifica tutto ciò che è importante."}
]} />

<Callout type="takeaways" items={[
  "Claude può adattare le informazioni al tuo ritmo, formato e lingua: questo ne fa uno strumento assistivo che mette davvero alla pari.",
  "Chiedi la forma che ti serve: frasi brevi, una checklist con un solo prossimo passo, o la stessa idea a un'altra difficoltà o in un'altra lingua.",
  "La modalità vocale e la modalità screen reader di Claude Code coprono l'ipovisione; il mobile lo rende disponibile ovunque.",
  "È un aiuto, non un medico: verifica le decisioni importanti e condividi solo ciò con cui ti senti a tuo agio."
]} />

## Prossimo

- [Parlare con Claude (modalità vocale)](/docs/claude-app/voice-mode)
- [Accessibilità di Claude Code (modalità screen reader)](/docs/claude-code/accessibility)
- [Imparare e studiare](/docs/playbooks/learning)
- [Produttività quotidiana](/docs/playbooks/productivity)

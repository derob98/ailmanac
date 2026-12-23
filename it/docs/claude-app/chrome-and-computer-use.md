# Claude in Chrome e Computer Use

> Source: https://derob98.github.io/ailmanac/it/docs/claude-app/chrome-and-computer-use · AILmanac (CC BY 4.0) · last verified 2026-08-02

L'agente del browser e il controllo del desktop — e il modello di sicurezza.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Distinguere l'agente del browser dal computer use generale e scegliere quello più circoscritto",
  "Capire perché agire su una pagina web rende la prompt injection una minaccia concreta, non una teoria",
  "Applicare quattro misure di protezione prima di lasciare che un agente clicchi e digiti per te",
  "Classificare un compito come \"adatto\" o \"da maneggiare con cautela\" prima di iniziarlo"
]} />

<VerifyNote lastVerified="2026-08-02" source="https://platform.claude.com/docs">
La disponibilità di browser e computer use (stato beta, piattaforme, piani) e il comportamento esatto cambiano spesso — verifica dettagli e limiti attuali nella documentazione ufficiale.
</VerifyNote>

Claude non si limita a conversare — può **usare il software**: leggere e agire su una pagina web nel browser, oppure controllare un computer (muovere il cursore, cliccare, digitare) per completare compiti tra più app. È potente, e vale la pena capirne le protezioni.

## Due capacità affini

- **Claude in Chrome** — un agente lato browser che può leggere la pagina corrente e compiere azioni al suo interno (navigare, cliccare, compilare moduli) per tuo conto.
- **Computer use** — un controllo più generale del desktop (screenshot + mouse/tastiera) per usare app native e flussi di lavoro che coinvolgono più app.

Usali per ciò che altrimenti è noioso: raccogliere informazioni da più pagine, compilare moduli ripetitivi, compiti web in più passaggi.

:::tip[Scegli la capacità più circoscritta]
Se il compito si svolge interamente in una pagina web, usa l'agente del browser invece del controllo completo del desktop. Meno portata significa meno cose che possono andare storte.
:::

## Il modello di sicurezza (leggi prima questo)

Lasciare che un'AI clicchi e digiti per te è esattamente il punto in cui la [prompt injection](/docs/security/prompt-injection) diventa pericolosa: una pagina web malevola può contenere istruzioni che tentano di dirottare l'agente.

Il motivo per cui qui conta più che in una normale chat è semplice: in una chat, un modello dirottato può solo *dire* qualcosa di sbagliato. Un agente con un mouse può *fare* qualcosa di sbagliato — ed è già autenticato nei tuoi account.

<Steps items={[
  {
    title: "Sii presente e supervisiona tutto ciò che ha conseguenze",
    body: "Non allontanarti a metà compito. La supervisione è il controllo che funziona ancora quando tutti gli altri falliscono."
  },
  {
    title: "Non puntarlo con leggerezza su account sensibili",
    body: "Banca, console cloud, pannelli di amministrazione, qualsiasi cosa che muova denaro o conceda accessi. La comodità non vale mai il raggio d'azione del danno."
  },
  {
    title: "Verifica le destinazioni",
    body: "Un agente non dovrebbe seguire un link sospetto né agire su istruzioni nascoste in una pagina. Il contenuto che legge è dato, non ordine — vedi [Prompt Injection](/docs/security/prompt-injection)."
  },
  {
    title: "Concedi il privilegio minimo",
    body: "Le modalità ristrette e con permessi esistono proprio perché l'agente possa guardare ma non agire dove non deve. Parti in sola lettura e amplia solo quando un compito lo richiede davvero — vedi [Proteggere agenti e strumenti](/docs/security/securing-agents)."
  }
]} />

:::warning[Tratta link e pagine come non affidabili]
Qualsiasi pagina visitata dall'agente può contenere testo scritto appositamente per reindirizzarlo. Questo vale anche per le pagine raggiunte seguendo un link da una pagina di cui ti *fidavi*.
:::

<PromptCard title="Delimita un compito nel browser prima di cedere il mouse">
{`Work only inside the tab that's already open. Don't navigate to any other
domain, don't log in anywhere, and don't submit any form. Collect the data
I asked for, then show me what you found and stop.`}
</PromptCard>

## Compiti adatti e compiti rischiosi

| Adatti | Da maneggiare con cautela |
|---|---|
| Ricerca tra più pagine, in sola lettura | Qualsiasi cosa che spenda denaro |
| Compilare un modulo noto e innocuo | Accedere ad account sensibili |
| Estrarre informazioni sotto la tua supervisione | Agire su email o pagine di sconosciuti |

<Quiz questions={[
  {
    q: "Perché la prompt injection è più pericolosa per un agente del browser che per una normale chat?",
    options: [
      "Gli agenti del browser usano un modello con meno addestramento alla sicurezza",
      "Una chat dirottata può solo dire qualcosa di sbagliato; un agente dirottato può agire, dentro le tue sessioni autenticate",
      "Le pagine web possono leggere i pesi del modello",
      "L'injection funziona solo su HTTP, che è ciò che usano i browser"
    ],
    answer: 1,
    explain: "A cambiare è la capacità, non il modello. Dare un mouse a un modello trasforma una *risposta* sbagliata in un'*azione* sbagliata in account in cui sei già autenticato."
  },
  {
    q: "Un compito si svolge interamente dentro una pagina web. Quale capacità conviene usare?",
    options: [
      "Il computer use completo, così l'agente ha margine per improvvisare",
      "L'agente del browser — la capacità più circoscritta per quel lavoro",
      "Una qualsiasi; il modello di sicurezza è identico",
      "Nessuna; le pagine web non si possono automatizzare"
    ],
    answer: 1,
    explain: "Preferisci la capacità più ristretta che svolga il lavoro. Il controllo del desktop aggiunge una portata che non ti serve, e ogni portata in più è un raggio di danno in più."
  },
  {
    q: "Quale di questi appartiene alla colonna \"da maneggiare con cautela\"?",
    options: [
      "Leggere più pagine di documentazione e riassumerle",
      "Estrarre una tabella da una pagina mentre guardi",
      "Agire su istruzioni trovate in un'email di uno sconosciuto",
      "Compilare un modulo che hai scritto tu"
    ],
    answer: 2,
    explain: "Contenuto non affidabile più capacità di agire è la combinazione pericolosa. Un'email di uno sconosciuto è esattamente il vettore di injection attorno a cui è costruito il modello di sicurezza."
  }
]} />

<Callout type="takeaways" items={[
  "Gli agenti che possono cliccare trasformano risposte sbagliate in azioni sbagliate — supervisiona di conseguenza",
  "Scegli la capacità più circoscritta: agente del browser invece del controllo completo del desktop, quando il compito lo permette",
  "Tutto ciò che l'agente legge è dato non affidabile, comprese le pagine a un solo link di distanza da una di cui ti fidi",
  "Parti in sola lettura, concedi il privilegio minimo e tieni fuori portata denaro e amministrazione"
]} />

## Prossimi passi

- [La prompt injection spiegata](/docs/security/prompt-injection)
- [Proteggere agenti e strumenti](/docs/security/securing-agents)
- [L'AI nei tuoi strumenti esistenti](/docs/claude-app/ai-in-your-tools)
- [Confronto tra agenti di computer use](/docs/models/computer-use-agents) — per costruire il tuo: le API di Claude/GPT/Gemini, il bug delle coordinate che fa fallire la maggior parte dei primi tentativi e come leggere OSWorld in modo onesto

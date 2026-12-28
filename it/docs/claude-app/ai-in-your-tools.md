# L'AI nei tuoi strumenti esistenti (M365 / Workspace / Slack)

> Source: https://derob98.github.io/ailmanac/it/docs/claude-app/ai-in-your-tools · AILmanac (CC BY 4.0) · last verified 2026-08-02

Dove incontri davvero Claude all'interno degli strumenti che già usi.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Riconoscere i quattro punti in cui l'AI compare negli strumenti che già usi",
  "Scegliere tra un'integrazione pronta all'uso e il collegamento dei tuoi sistemi tramite MCP",
  "Introdurre un'integrazione nell'ordine che mantiene basso il rischio: prima leggere, poi agire",
  "Individuare i due modi di fallire che colpiscono i team: permessi troppo ampi e prompt injection"
]} />

<VerifyNote lastVerified="2026-08-02" source="https://www.anthropic.com">
Le integrazioni e la disponibilità tra gli strumenti di terze parti cambiano spesso e variano per piano/regione — verifica le opzioni attuali con Anthropic e con il fornitore dello strumento.
</VerifyNote>

Non sempre vai *tu* verso un'AI — sempre più spesso è lei a comparire **all'interno delle app in cui già lavori**. Incontrare Claude dove ti trovi elimina la tassa del copia-incolla e inserisce l'AI nei flussi di lavoro reali.

## Dove compare di solito l'AI

- **Suite di produttività** — assistenti integrati in documenti, email, fogli di calcolo e presentazioni (Microsoft 365, Google Workspace). Scrivi bozze, riassumi e trasforma contenuti senza uscire dal file.
- **Chat e collaborazione** — assistenti e bot in strumenti come Slack per riassumere i thread, preparare risposte e rispondere attingendo alla tua base di conoscenza.
- **Browser** — leggono e agiscono sulla pagina corrente — vedi [Claude in Chrome e Computer Use](/docs/claude-app/chrome-and-computer-use).
- **Le tue app** — tramite i [Connettori (MCP)](/docs/claude-app/connectors) e l'[API](/docs/api/first-call).

## Due modi per "portare l'AI nei tuoi strumenti"

1. **Usare un'integrazione esistente** — installa l'app, il componente aggiuntivo o il bot ufficiale, dove esiste. È la via più rapida.
2. **Collegare tramite MCP** — i [Connettori](/docs/claude-app/connectors) permettono a Claude di raggiungere strumenti e dati esterni attraverso il [Model Context Protocol](/docs/claude-code/mcp) aperto, così può lavorare *con* i tuoi sistemi.

:::tip[Quale scegliere per prima?]
Se per lo strumento esiste un'integrazione ufficiale, parti da lì: funziona già oggi. Ricorri a [MCP](/docs/claude-code/mcp) quando il sistema è tuo, di nicchia o interno, oppure quando vuoi che Claude combini più sistemi in un unico compito.
:::

## Renderla utile (e sicura)

<Steps items={[
  {
    title: "Inizia con leggere e riassumere",
    body: "Riassumere un thread o un documento è a basso rischio e subito utile. Ti dice anche se l'integrazione ha davvero l'accesso che pensi."
  },
  {
    title: "Concedi il privilegio minimo, in modo deliberato",
    body: "Un'integrazione che può agire sui tuoi account eredita un potere reale. Limitala a ciò che serve al compito e non oltre — vedi [Proteggere agenti e strumenti](/docs/security/securing-agents)."
  },
  {
    title: "Presumi che tutto ciò che legge non sia affidabile",
    body: "Email, documenti condivisi e pagine web possono contenere testo rivolto all'assistente e non a te. Questa è la [prompt injection](/docs/security/prompt-injection), e un'integrazione con accesso in scrittura è esattamente il bersaglio."
  },
  {
    title: "Controlla i termini sui dati prima di inserire dati di lavoro",
    body: "Superfici e piani diversi trattano i tuoi contenuti in modo diverso. Verifica cosa viene conservato e cosa viene usato per l'addestramento — vedi [Privacy](/docs/foundations/privacy)."
  },
  {
    title: "Solo allora lasciale compiere azioni",
    body: "Inviare, pubblicare, archiviare o modificare per tuo conto è l'ultimo passo, non il primo — e merita un perimetro di permessi più stretto di quello usato per leggere."
  }
]} />

<PromptCard title="Primo compito a basso rischio per una nuova integrazione di chat">
{`Summarize this thread for someone who just joined: the decision made, who
owns what, and any open question. Quote the message each point came from.
Don't reply to anyone or post anything.`}
</PromptCard>

<Quiz questions={[
  {
    q: "Stai introducendo un assistente AI in uno strumento di chat di team. Qual è il primo compito giusto?",
    options: [
      "Lasciargli rispondere automaticamente ai messaggi in arrivo per dimostrarne il valore",
      "Fargli riassumere i thread — sola lettura e subito utile",
      "Dargli un ambito da amministratore così configuri i permessi una volta sola",
      "Collegare prima ogni sistema interno, poi testare"
    ],
    answer: 1,
    explain: "Leggere e riassumere è a basso rischio, mostra valore dal primo giorno e rivela quale accesso ha davvero l'integrazione prima che possa agire per tuo conto."
  },
  {
    q: "Quando conviene costruire un connettore MCP invece di installare un'integrazione ufficiale?",
    options: [
      "Sempre — MCP è più sicuro per definizione",
      "Quando il sistema è tuo, interno o di nicchia, oppure servono più sistemi in un unico compito",
      "Solo quando l'integrazione del fornitore è a pagamento",
      "Mai, se esiste un'app ufficiale per uno qualsiasi degli strumenti del tuo stack"
    ],
    answer: 1,
    explain: "Le integrazioni ufficiali sono la via rapida quando esistono. MCP si giustifica per i sistemi per cui nessuno distribuisce un componente aggiuntivo e per i compiti che ne attraversano diversi."
  },
  {
    q: "Perché un'integrazione con accesso in scrittura peggiora la prompt injection?",
    options: [
      "L'accesso in scrittura disattiva l'addestramento alla sicurezza del modello",
      "Il contenuto non affidabile che legge può orientare le azioni che è autorizzata a compiere",
      "L'injection riguarda solo gli strumenti con OAuth",
      "Non la peggiora — l'injection è un problema solo delle chat"
    ],
    answer: 1,
    explain: "L'injection nasce dalla combinazione di input non affidabile e capacità reali. Un assistente che può solo leggere può essere ingannato; uno che può inviare, pubblicare o modificare può essere *usato*."
  }
]} />

<Callout type="takeaways" items={[
  "Quattro superfici: suite di produttività, chat di team, browser e i tuoi sistemi tramite MCP",
  "Prima l'integrazione ufficiale per la velocità; MCP quando il sistema è tuo o il compito ne attraversa più d'uno",
  "Ordina l'introduzione: leggere → delimitare → agire; non partire mai con l'accesso in scrittura",
  "Contenuto non affidabile più permesso di scrittura è il vero rischio — delimita e verifica prima di ampliare"
]} />

## Prossimi passi

- [Connettori (MCP) nelle app](/docs/claude-app/connectors)
- [Claude in Chrome e Computer Use](/docs/claude-app/chrome-and-computer-use)
- [Proteggere agenti e strumenti](/docs/security/securing-agents)

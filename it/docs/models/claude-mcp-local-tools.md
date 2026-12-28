# Collegare Claude a strumenti e agent locali con MCP

> Source: https://derob98.github.io/ailmanac/it/docs/models/claude-mcp-local-tools · AILmanac (CC BY 4.0) · last verified 2026-12-08

Il Model Context Protocol permette a Claude di orchestrare strumenti, dati e agent che girano in privato sulla tua macchina — la sinergia Claude-come-cervello, capacità-locali. Aggiungi o costruisci un server MCP locale.

<LevelBadge level="intermediate" />

Vuoi che Claude sia il **cervello** e che la tua macchina fornisca le **mani** — leggere i tuoi file, interrogare il tuo database, eseguire il tuo script, persino chiamare un modello locale o un agent locale, il tutto senza che i tuoi dati lascino il laptop. Quella sinergia ha già uno standard: il **Model Context Protocol (MCP)**. In una frase: MCP è uno standard aperto che permette a un client AI di chiamare strumenti e dati esterni attraverso piccoli programmi chiamati **server MCP** — e quei server possono girare in privato, localmente, sulla tua macchina. Questa pagina mostra cos'è MCP, come si incastra l'architettura locale, come **aggiungere** un server locale a Claude e come **costruirne** uno piccolo tuo.

<Callout type="objectives" items={[
  "Spiegare MCP in una frase — uno standard aperto perché un client AI possa chiamare strumenti e dati esterni via server MCP",
  "Vedere l'architettura locale: un client MCP (Claude Code / Claude Desktop) che parla con un server MCP locale su stdio",
  "Capire perché QUESTA è la sinergia Claude-come-cervello + capacità-locali che vuoi",
  "Aggiungere un server MCP locale a Claude con un solo comando",
  "Costruire un piccolo server MCP che espone uno strumento",
  "Conoscere il confine di fiducia — i server MCP agiscono con i TUOI privilegi, quindi installa solo ciò di cui ti fidi",
]} />

## Cos'è MCP (in una frase)

**MCP è uno standard aperto per connettere applicazioni AI a sistemi esterni.** Un client AI (come Claude) parla un solo protocollo; qualsiasi **server MCP** che lo parla può innestarsi e offrire al client nuove abilità. L'analogia ufficiale è una **porta USB-C per l'AI**: invece di un'integrazione su misura per ogni strumento, costruisci verso un solo connettore e funziona ovunque.

Anthropic ha introdotto e reso open source MCP, e fin dal primo giorno è arrivato con il **supporto per server MCP locali** così che Claude potesse connettersi a sistemi interni e dataset che girano sulla tua macchina.

<VerifyNote lastVerified="2026-12-08" source="https://modelcontextprotocol.io/">
I numeri di adozione, la data di revisione della spec, la governance (la gestione di MCP) e l'elenco esatto dei client che supportano MCP cambiano di frequente. Tratta ogni cifra specifica come deperibile e conferma su <a href="https://modelcontextprotocol.io/">modelcontextprotocol.io</a> e nell'annuncio di Anthropic. I fatti duraturi — MCP è uno standard aperto, client ↔ server, i server possono girare localmente, ampiamente adottato tra i client — sono stabili.
</VerifyNote>

Un server MCP può esporre tre tipi di cose al client:

- **Tool** — azioni che il modello può chiamare (leggere un file, eseguire una query, colpire un'API). Ha la stessa forma del [tool use](/docs/api/tool-use) nativo del modello: una capacità con nome e input tipizzati.
- **Resource** — dati che il client può leggere (file, record, documenti).
- **Prompt** — template di prompt riutilizzabili e parametrizzati che il server offre.

Per questa pagina il titolo sono i **tool**: un server MCP locale è il modo in cui consegni a Claude una nuova capacità privata.

## Perché questa è la sinergia che vuoi

Ciò che la gente intende con "Claude come cervello, il mio computer come corpo" è esattamente la divisione client/server di MCP:

- **Claude è l'orchestratore.** Legge il tuo obiettivo, decide quale tool chiamare, lo chiama, legge il risultato e decide lo step successivo.
- **I server MCP locali sono le capacità.** Ciascuno è un piccolo programma che *tu* esegui sulla *tua* macchina: un server filesystem, un server database, un wrapper attorno a uno script locale, persino un server che chiama un [modello locale](/docs/models/local-ai-agents) o affida il lavoro a un agent locale.

Poiché il server gira localmente e Claude gli parla tramite lo standard input/output della tua macchina, **i tuoi dati e le tue azioni restano sul tuo hardware** — il modello orchestra, ma le letture di file, l'SQL, l'esecuzione degli script avvengono localmente. È la versione a tutela della privacy del lavoro agentico: cervello nel cloud (o anche locale), mani rigorosamente sulla tua macchina.

E poiché MCP è **un solo standard aperto adottato tra molti client**, un server che costruisci non è vincolato a una singola app. Lo stesso server locale che colleghi a [Claude Code](/docs/claude-code/what-is-claude-code) può essere usato da altri client che parlano MCP — costruisci una volta, riusa ovunque.

## L'architettura locale

Il quadro utile più piccolo ha due parti e un canale:

- **Client MCP (host).** L'app AI — per esempio [Claude Code](/docs/claude-code/what-is-claude-code) o Claude Desktop. Contiene il modello e decide quali tool chiamare.
- **Server MCP.** Un processo separato che pubblicizza tool/resource/prompt e li esegue quando richiesto.
- **Transport.** Per i server locali il client avvia il server come sottoprocesso e comunicano su **stdio** (standard input/output) usando messaggi JSON-RPC. Niente rete, niente porta — solo una pipe locale tra due processi sulla tua macchina. (Esistono anche server remoti, su HTTP; questa pagina riguarda il caso locale, stdio.)

```
┌─────────────────────────┐         stdio (JSON-RPC)        ┌──────────────────────────┐
│  MCP CLIENT / HOST       │ ──── launches as subprocess ──▶ │  LOCAL MCP SERVER         │
│  Claude Code / Desktop   │ ◀── tools/resources/prompts ─── │  filesystem · db · script │
│  (the model = the brain) │                                 │  · local model / agent    │
└─────────────────────────┘                                  └──────────────────────────┘
                                                              runs on YOUR machine, YOUR data
```

Il modello non tocca mai direttamente il tuo disco — chiede al server locale, e il server (eseguito con i tuoi permessi) fa il lavoro e restituisce un risultato.

## Aggiungere un server MCP locale a Claude

La via più rapida è il comando `claude mcp add` di Claude Code, che registra un server che il client avvierà su stdio. La forma generale è un nome, poi il comando che avvia il server.

<Steps items={[
  {title: "Scegli un server di cui ti fidi", body: "Parti da un server di riferimento ufficiale (es. il server filesystem) così il comportamento è noto. Il gruppo di guida (steering group) di MCP mantiene un piccolo insieme di server MCP di riferimento che puoi eseguire localmente — filesystem, git, memory, fetch, time e pochi altri."},
  {title: "Registralo con il client", body: "Usa `claude mcp add <name> -- <command...>`. La parte dopo `--` è esattamente il comando che Claude Code eseguirà per avviare il server come sottoprocesso locale; gli parla su stdio."},
  {title: "Conferma che si è caricato", body: "Esegui `claude mcp list` per vedere i server registrati, poi avvia una sessione e chiedi a Claude quali tool ha ora. I tool del server dovrebbero comparire come capacità chiamabili."},
  {title: "Usalo in un compito", body: "Dai a Claude un obiettivo che richiede la nuova capacità (\"leggi i file sotto ./notes e riassumili\"). Claude chiama i tool del server; il lavoro avviene localmente."},
]} />

Un `claude mcp add` minimale per un server filesystem locale (tutto ciò che segue `--` è il comando di avvio):

<PromptCard title="Aggiungere un server MCP filesystem locale a Claude Code">{`claude mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /path/to/allowed/dir`}</PromptCard>

Se preferisci modificare direttamente la config, un server stdio è dichiarato dal comando che lo avvia. La forma è questa:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/dir"]
    }
  }
}
```

<VerifyNote lastVerified="2026-12-08" source="https://modelcontextprotocol.io/">
Gli esatti sottocomandi `claude mcp`, gli scope di configurazione, la posizione del file di config e i nomi precisi dei pacchetti dei server di riferimento evolvono. Conferma la sintassi attuale nella <a href="/docs/claude-code/mcp">guida MCP di Claude Code</a> e nel repo dei server di riferimento prima di affidarti a un flag o nome di pacchetto specifico.
</VerifyNote>

## Costruire un piccolo server MCP

Un server è solo un programma che usa un SDK MCP, dichiara un tool e lo espone via stdio. Ecco l'idea intera in TypeScript con l'SDK v2 (`@modelcontextprotocol/server`) — un tool che somma due numeri (sostituisci il corpo con "esegui il mio script", "interroga il mio DB", "chiama il mio modello locale"):

```bash
npm install @modelcontextprotocol/server zod
```

```ts
import { McpServer } from "@modelcontextprotocol/server";
import { serveStdio } from "@modelcontextprotocol/server/stdio";
import { z } from "zod";

// serveStdio may build more than one instance, so return a fresh server each call.
function createServer() {
  const server = new McpServer({ name: "my-local-tools", version: "0.1.0" });

  // Declare ONE tool. Inputs are typed; the body runs locally with your privileges.
  server.registerTool(
    "add",
    {
      description: "Add two numbers",
      inputSchema: z.object({ a: z.number(), b: z.number() }),
    },
    async ({ a, b }) => ({
      content: [{ type: "text", text: String(a + b) }],
    }),
  );

  return server;
}

// Talk to the client over stdio — this is what makes it a LOCAL server.
serveStdio(createServer);
```

`serveStdio` negozia la revisione del protocollo con ogni client, così il server risponde sia ai client attuali (2026-07-28) sia a quelli più vecchi. Il pattern v1 `server.connect(new StdioServerTransport())` compila ancora, ma un server collegato in questo modo serve solo i client dell'era 2025. Compila prima in JavaScript (`npx tsc`), poi punta Claude al file generato.

Registralo con Claude esattamente come qualsiasi altro server stdio — punta il comando di avvio al tuo file:

<PromptCard title="Aggiungere il tuo server locale a Claude Code">{`claude mcp add my-local-tools -- node /abs/path/to/server.js`}</PromptCard>

Ecco il loop completo: Claude (cervello) vede un nuovo tool, lo chiama quando serve, e il tuo codice (mani) gira localmente e restituisce il risultato. Poiché parla lo stesso protocollo aperto, questo server funziona anche in altri client MCP senza modifiche.

<Callout type="warning" items={["I server MCP girano con i tuoi privilegi e possono compiere azioni reali — installa solo server di cui ti fidi, e sta' attento alla prompt-injection via risultati dei tool."]} />

## Verifica te stesso

<Quiz title="Verifica te stesso" questions={[{q: "In una frase, cos'è MCP?", options: ["Un nuovo modello Claude", "Uno standard aperto che permette a un client AI di chiamare strumenti e dati esterni via server MCP", "Un database solo-cloud per prompt"], answer: 1, explain: "MCP è uno standard aperto perché un'applicazione AI (il client) possa connettersi a sistemi esterni attraverso server MCP che espongono tool, resource e prompt."}, {q: "Per un server MCP LOCALE, come gli parla di solito il client?", options: ["Su un endpoint HTTPS pubblico", "Avviandolo come sottoprocesso e scambiando JSON-RPC su stdio", "Caricando i tuoi file su Anthropic"], answer: 1, explain: "Un server locale è avviato dal client come sottoprocesso; comunicano su stdio (standard input/output) — niente rete, i dati restano sulla tua macchina."}, {q: "Perché costruire un solo server MCP ripaga tra più strumenti?", options: ["Perché ogni client richiede il suo protocollo custom", "Perché MCP è un solo standard aperto adottato da molti client, quindi un server che costruisci funziona su tutti", "Perché i server girano solo dentro Claude Desktop"], answer: 1, explain: "MCP è ampiamente adottato tra i client. Costruisci un server una volta verso lo standard aperto e più client che parlano MCP possono usarlo."}, {q: "Qual è il motivo principale per esaminare un server prima di installarlo?", options: ["Potrebbe essere lento", "I server MCP girano con i tuoi privilegi e possono compiere azioni reali, e i risultati dei tool possono portare prompt-injection", "I server costano denaro per chiamata"], answer: 1, explain: "Un server MCP locale esegue con i tuoi permessi e può agire sulla tua macchina; server non fidati — o contenuti malevoli restituiti come risultato di un tool — sono un rischio reale."}]} />

<Flashcards cards={[{front: "MCP, in una frase?", back: "Uno standard aperto perché un client AI (Claude) possa chiamare strumenti e dati esterni attraverso server MCP."}, {front: "Cosa gira dove nel setup locale?", back: "Il modello/cervello è il client MCP; la capacità è un server MCP locale — un piccolo programma sulla TUA macchina che il client avvia e a cui parla su stdio."}, {front: "Cosa può esporre un server?", back: "Tool (azioni chiamabili), resource (dati leggibili) e prompt (template riutilizzabili). I tool sono il titolo per dare a Claude una nuova capacità locale."}, {front: "Perché è la sinergia 'Claude-come-cervello + mani-locali'?", back: "Claude orchestra; il server locale fa le letture di file / SQL / script / chiamate al modello locale sul tuo hardware, così i tuoi dati e le tue azioni restano sulla tua macchina."}, {front: "Aggiungere un server locale a Claude Code?", back: "claude mcp add <name> -- <comando per avviare il server> — il comando dopo -- è eseguito come sottoprocesso locale e gli si parla su stdio."}, {front: "Costruirne uno — i tre pezzi?", back: "Usa un SDK MCP, registerTool(...) con uno schema di input tipizzato, poi connetti uno StdioServerTransport. Il corpo del tool è il tuo codice locale."}, {front: "Costruisci una volta, riusi dove?", back: "Su qualsiasi client che parla MCP — MCP è ampiamente adottato, quindi un server non è vincolato a una sola app."}, {front: "La regola di fiducia?", back: "I server girano con i tuoi privilegi e possono compiere azioni reali; installa solo quelli di cui ti fidi e diffida della prompt-injection che arriva via risultati dei tool."}]} />

<Callout type="takeaways" items={["MCP è uno standard aperto perché un client AI possa chiamare strumenti e dati esterni via server MCP — Anthropic lo ha introdotto con il supporto ai server locali fin dall'inizio.", "L'architettura locale è semplice: un client MCP (Claude Code / Desktop) avvia un server MCP locale come sottoprocesso e gli parla su stdio — i tuoi dati restano sulla tua macchina.", "È la sinergia Claude-come-cervello + capacità-locali: Claude orchestra; i server locali (filesystem, DB, uno script, persino un modello o agent locale) forniscono le mani.", "Aggiungi un server con un comando (claude mcp add ... -- <comando di avvio>); costruiscine uno con un SDK MCP registrando un tool e connettendo un transport stdio.", "MCP è ampiamente adottato, quindi un server locale che costruisci funziona su molti client — costruisci una volta, riusa ovunque.", "I server agiscono con i tuoi privilegi: installa solo ciò di cui ti fidi e tratta i risultati dei tool come un possibile vettore di prompt-injection."]} />

## Prossimi passi

- Usa MCP dal terminale giorno per giorno → [Claude Code: MCP](/docs/claude-code/mcp)
- Cos'è l'orchestratore → [Cos'è Claude Code](/docs/claude-code/what-is-claude-code)
- La forma del tool-calling che i tool MCP seguono → [Tool use](/docs/api/tool-use)
- Esegui il modello o agent locale che un server può avvolgere → [Agent AI locali](/docs/models/local-ai-agents)

## Fonti e approfondimenti

- [Model Context Protocol — sito ufficiale](https://modelcontextprotocol.io/)
- [Architettura e concetti di MCP](https://modelcontextprotocol.io/docs/learn/architecture)
- [Costruire un server MCP (guida ufficiale)](https://modelcontextprotocol.io/docs/develop/build-server)
- [Introducing the Model Context Protocol — Anthropic](https://www.anthropic.com/news/model-context-protocol)
- [Server MCP di riferimento (filesystem, git, fetch, …)](https://github.com/modelcontextprotocol/servers)
- [Model Context Protocol — Wikipedia (panoramica e adozione)](https://en.wikipedia.org/wiki/Model_Context_Protocol)

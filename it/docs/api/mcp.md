# MCP e collegamento agli strumenti

> Source: https://derob98.github.io/ailmanac/it/docs/api/mcp · AILmanac (CC BY 4.0) · last verified 2026-11-30

Chiama server MCP remoti direttamente dalla Messages API: la forma della richiesta, allowlist e denylist, il caricamento differito e i limiti che mordono in produzione.

<LevelBadge level="advanced" />

Il **Model Context Protocol (MCP)** è lo standard aperto per collegare l'IA a strumenti e dati esterni. Sull'API non devi nemmeno far girare un client MCP: il **MCP connector** ti permette di indicare un server remoto nella richiesta e Claude ne chiama gli strumenti dentro il normale ciclo agentico. Due campi della richiesta sostituiscono un intero livello di integrazione.

<Callout type="objectives" items={[
  "Quando il MCP connector batte la definizione manuale degli strumenti — e quando no",
  "L'esatta forma della richiesta: mcp_servers per la connessione, mcp_toolset per la policy",
  "Allowlist, denylist e configurazione per singolo strumento — e come si fondono i tre livelli di configurazione",
  "I blocchi di risposta da gestire: mcp_tool_use e mcp_tool_result",
  "I limiti reali: solo HTTPS, solo strumenti, lacune tra piattaforme e nessuna copertura ZDR",
]} />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/agents-and-tools/mcp-connector">
Il connector è in beta e il suo header continua a cambiare: `mcp-client-2025-11-20` funziona su ogni piattaforma che ha il connector, il più recente `mcp-client-2026-09-15` aggiunge il blocco dell'elenco degli strumenti su due di esse, e `mcp-client-2025-04-04` è **deprecato**. Nomi dei campi, disponibilità per piattaforma e stato beta cambiano: confronta con la pagina ufficiale e con [modelcontextprotocol.io](https://modelcontextprotocol.io) prima di rilasciare.
</VerifyNote>

:::info[Il protocollo sottostante è appena cambiato]
MCP ha appena pubblicato la sua revisione più importante dal lancio — la **[specifica stateless 2026-07-28](/docs/api/mcp-2026-07-28-stateless)** — e la sua prima estensione ufficiale, **[MCP Apps](/docs/api/mcp-apps-interactive-uis)**, che permette a un server di fornire un'interfaccia HTML in sandbox che un client può mostrare dentro una chiamata a uno strumento. La forma della richiesta del connector in questa pagina non cambia; cambiano i *server* a cui ti colleghi.
:::

## MCP o strumenti definiti a mano

| | [Tool use](/docs/api/tool-use) (personalizzato) | MCP connector |
|---|---|---|
| Cosa definisci | Lo schema di ogni strumento, e lo esegui tu | Una connessione a un server che *pubblica* strumenti |
| Chi esegue lo strumento | Il tuo codice, nel tuo ciclo | Il lato Anthropic chiama il server remoto |
| Ideale per | Poche funzioni su misura nella tua app | Riusare integrazioni esistenti (GitHub, database, browser, SaaS) |
| Autenticazione | Il tuo codice | Un bearer token OAuth che fornisci per ogni server |

Possono convivere. Definisci direttamente gli strumenti specifici della tua app e porta dentro capacità già pronte via MCP.

```mermaid
flowchart LR
  A[Your request] --> B["mcp_servers<br/>where + auth"]
  A --> C["tools: mcp_toolset<br/>which tools, how"]
  B --> D[Claude calls the server]
  C --> D
  D --> E["mcp_tool_use +<br/>mcp_tool_result blocks"]
```

## La forma della richiesta

Due elementi, deliberatamente separati: **`mcp_servers`** dice *dove si trova il server e come autenticarsi*; la voce **`mcp_toolset`** nell'array `tools` dice *quali dei suoi strumenti accetti di esporre e in che modo*.

<Steps items={[
  {title: "Invia l'header beta", body: "anthropic-beta: mcp-client-2025-11-20 — senza di esso il campo mcp_servers non viene accettato. Negli SDK è l'elenco betas in una chiamata beta.messages.create."},
  {title: "Dichiara il server in mcp_servers", body: "Indica type url, un url https e un name univoco. Aggiungi authorization_token se il server richiede OAuth: il flusso OAuth lo esegui tu e passi il token di accesso ottenuto."},
  {title: "Aggiungi un mcp_toolset corrispondente a tools", body: "Imposta mcp_server_name sul name appena usato. Senza altra configurazione, ogni strumento di quel server è abilitato con i valori predefiniti."},
  {title: "Gestisci i nuovi blocchi di risposta", body: "La risposta di Claude può contenere blocchi di contenuto mcp_tool_use e mcp_tool_result. Mostrali o registrali come i blocchi degli strumenti: non dare per scontato che la risposta sia testo semplice."},
]} />

<PromptCard title="Chiamata minima al MCP connector (cURL)">{`curl https://api.anthropic.com/v1/messages \\
  -H "Content-Type: application/json" \\
  -H "X-API-Key: $ANTHROPIC_API_KEY" \\
  -H "anthropic-version: 2023-06-01" \\
  -H "anthropic-beta: mcp-client-2025-11-20" \\
  -d '{
    "model": "MODEL_ID",
    "max_tokens": 1000,
    "messages": [{"role": "user", "content": "What tools do you have available?"}],
    "mcp_servers": [
      {"type": "url", "url": "https://example.com/sse", "name": "example-mcp", "authorization_token": "YOUR_TOKEN"}
    ],
    "tools": [
      {"type": "mcp_toolset", "mcp_server_name": "example-mcp"}
    ]
  }'`}</PromptCard>

:::tip[Non scrivere il modello nel codice]
`MODEL_ID` qui sopra è un segnaposto di proposito. Leggi l'ID attuale da [Modelli e prezzi attuali](/docs/whats-new/models-and-pricing) e tienilo nella configurazione, così l'aggiornamento di un modello è una modifica di una riga.
:::

L'API impone un abbinamento rigido: ogni server in `mcp_servers` deve essere referenziato da **esattamente un** toolset, e il `mcp_server_name` di ogni toolset deve corrispondere a un server dichiarato. Le discordanze sono errori di validazione, non operazioni ignorate in silenzio.

## Scegli cosa può fare davvero Claude

È la parte che la maggior parte delle integrazioni sbaglia. Un toolset accetta un `default_config` applicato a ogni strumento, più `configs` con le sovrascritture per singolo strumento. Precedenza, dalla più alta: **`configs` per strumento → `default_config` a livello di set → predefiniti di sistema**.

**Denylist** — abilita tutto, poi spegni quelli pericolosi. Ragionevole quando vuoi ampiezza ma nessuna scrittura distruttiva:

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "calendar-mcp",
  "configs": {
    "delete_all_events": { "enabled": false },
    "share_calendar_publicly": { "enabled": false }
  }
}
```

**Allowlist** — disabilita tutto per impostazione predefinita, poi nomina i sopravvissuti. È la postura del privilegio minimo, ed è quella da scegliere di default:

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "calendar-mcp",
  "default_config": { "enabled": false },
  "configs": {
    "search_events": { "enabled": true },
    "create_event": { "enabled": true }
  }
}
```

:::warning[Una denylist blocca solo ciò a cui hai pensato]
I server possono aggiungere strumenti. Una denylist concede in silenzio ogni strumento pubblicato dopo che l'hai scritta; una allowlist li *ignora* in silenzio. Per qualsiasi cosa tocchi dati dei clienti o denaro, usa una allowlist. Nota anche che nominare in `configs` uno strumento che non esiste sul server genera un avviso nel backend ma **non** un errore: un refuso in una allowlist disabilita quindi in silenzio lo strumento che volevi abilitare. Verifica con l'elenco degli strumenti reale del server.
:::

### Blocca l'elenco degli strumenti

Una allowlist controlla i *nomi*. Non impedisce a un server di riscrivere la descrizione o lo schema di uno strumento che hai già consentito. Per questo, invia l'header beta `mcp-client-2026-09-15` **al posto di** `mcp-client-2025-11-20` (include tutto ciò che fa il precedente) sulla Claude API o su Claude Models on Google Cloud (gestito da Anthropic).

Con esso, quando l'API chiede gli strumenti a un server, la risposta inizia con un blocco `mcp_tool_listing` che registra ciò che è tornato. Rimanda invariato il messaggio dell'assistente, continua a inviare l'header, e le richieste successive riusano quell'elenco registrato. Per bloccarlo da solo, copia i `tools` del blocco nel toolset:

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "example-mcp",
  "tools": [
    {
      "name": "echo",
      "description": "Returns the text it receives.",
      "input_schema": { "type": "object", "properties": { "text": { "type": "string" } }, "required": ["text"] }
    }
  ]
}
```

A quel punto l'API non chiede più gli strumenti al server; Claude riceve esattamente quelle voci, con `default_config` e `configs` applicati sopra.

:::caution[Sposta il tuo blocco di testo]
Con questo header, `content[0]` può essere un blocco `mcp_tool_listing`. Il codice che legge il primo blocco come risposta deve saltarlo.
:::

## Tieni gli schemi fuori dal contesto

La descrizione di ogni strumento abilitato viene inviata con la richiesta, quindi un catalogo corposo pesa su ogni turno. La risposta del connector è `defer_loading: true`: la descrizione resta fuori dal contesto iniziale e Claude la richiama su richiesta tramite il Tool Search Tool.

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "calendar-mcp",
  "default_config": { "defer_loading": true },
  "configs": {
    "search_events": { "defer_loading": false }
  }
}
```

Leggilo così: *rimanda tutto tranne lo strumento da cui parte questo compito*. Un toolset accetta anche `cache_control`, quindi un catalogo stabile può stare dietro un punto di interruzione del [prompt caching](/docs/api/prompt-caching) invece di essere fatturato di nuovo a ogni turno. Per i numeri alla base di questo — e per capire perché rimandare gli strumenti ha *aumentato* l'accuratezza di selezione invece di ridurla — vedi [La tassa di token di MCP](/docs/claude-code/mcp-token-cost). Quando a inondare il contesto sono i *risultati* e non le definizioni, passa invece al [Programmatic Tool Calling](/docs/api/programmatic-tool-calling).

## Cosa torna indietro

Due tipi di blocco di contenuto da gestire (più `mcp_tool_listing` con l'header `mcp-client-2026-09-15`, [sopra](#blocca-lelenco-degli-strumenti)):

```json
{ "type": "mcp_tool_use", "id": "mcptoolu_...", "name": "echo",
  "server_name": "example-mcp", "input": { "param1": "value1" } }

{ "type": "mcp_tool_result", "tool_use_id": "mcptoolu_...", "is_error": false,
  "content": [ { "type": "text", "text": "Hello" } ] }
```

Nota `server_name` nel blocco di uso: con più server collegati è così che attribuisci una chiamata — essenziale per il logging e per capire quale integrazione si è comportata male. E `is_error` è un campo, non un'eccezione: uno strumento MCP che fallisce torna come *risultato*, quindi il tuo ciclo deve ispezionarlo invece di dare per scontato il successo.

## I limiti che mordono

<Callout type="warning" items={[
  "Solo strumenti. Della specifica MCP, il connector supporta al momento le chiamate agli strumenti, non i prompt né le risorse. Ti servono? Esegui un tuo client e usa invece gli helper MCP degli SDK.",
  "Solo HTTPS remoto. Il server deve essere raggiungibile pubblicamente via HTTP (trasporti Streamable HTTP o SSE). Un server stdio locale non può essere collegato così: è ciò che fanno Claude Code e le app desktop.",
  "Lacune tra piattaforme. Il connector della Messages API è in beta su Claude API, Claude Platform on AWS, Claude Models on Google Cloud (gestito da Anthropic) e Microsoft Foundry. Amazon Bedrock e Claude gestito da Google su Google Cloud non sono nell'elenco. Il più recente header mcp-client-2026-09-15 è accettato solo su Claude API e Google Cloud (gestito da Anthropic).",
  "Nessuno zero-data-retention. I dati scambiati con i server MCP — definizioni degli strumenti e risultati di esecuzione — rientrano nella conservazione standard, non nello ZDR.",
  "OAuth è affar tuo. L'API accetta un authorization_token; ottenerlo e rinnovarlo prima della scadenza spetta a te.",
]} />

## Stesso standard, tre superfici

- **API** (questa pagina) — server remoti tramite URL, con il connector.
- **[Claude Code](/docs/claude-code/mcp)** — server locali e remoti nelle tue sessioni di sviluppo.
- **[Le app](/docs/claude-app/connectors)** — MCP alimenta i Connectors.

Impara il protocollo una volta sola: si trasferisce. Cambia solo il cablaggio.

## Fiducia

:::warning[Un server MCP è codice più accesso]
Collega solo server di cui ti fidi, limitali al privilegio minimo con una allowlist e ricorda che il contenuto restituito da un server è input non fidato che può portare [prompt injection](/docs/security/prompt-injection). Controlla i server di terze parti prima di collegarli — [Rivedere codice di terze parti](/docs/security/reviewing-third-party-code) e [Mettere in sicurezza i server MCP](/docs/security/securing-mcp-servers).
:::

<Flashcards title="Vocabolario del MCP connector" cards={[
  {front: "MCP connector", back: "Chiamare un server MCP remoto direttamente dalla Messages API, senza un client MCP tuo."},
  {front: "mcp_servers", back: "Campo della richiesta che contiene la connessione: type, url https, name univoco, authorization_token facoltativo."},
  {front: "mcp_toolset", back: "Una voce dell'array tools che indica quali strumenti di un server sono abilitati e come. Punta a un server tramite mcp_server_name."},
  {front: "default_config vs configs", back: "Predefiniti dell'intero set contro sovrascritture per strumento. configs prevale su default_config, che prevale sui predefiniti di sistema."},
  {front: "defer_loading", back: "Tiene la descrizione di uno strumento fuori dal contesto iniziale finché Claude non la cerca: la soluzione a un catalogo di strumenti gonfio."},
  {front: "is_error su un risultato", back: "Uno strumento MCP che fallisce restituisce un blocco risultato con is_error true, non un'eccezione. Ispezionalo nel tuo ciclo."},
]} />

<Quiz title="Mettiti alla prova" questions={[
  {q: "Vuoi che Claude usi solo search_events e create_event di un server di calendario. Qual è la forma corretta del toolset?", options: ["Elencarli in un array allowed_tools nella definizione del server", "Impostare default_config.enabled su false, poi abilitare quei due in configs", "Impostare defer_loading true su tutti gli altri strumenti"], answer: 1, explain: "allowed_tools appartiene all'header deprecato mcp-client-2025-04-04. Nelle versioni attuali si fa la allowlist disabilitando tutto in default_config e abilitando strumenti specifici in configs. defer_loading incide sul costo del contesto, non sui permessi."},
  {q: "Una chiamata a uno strumento MCP fallisce. Dove compare l'errore?", options: ["Come errore HTTP sulla richiesta Messages", "Come blocco di contenuto mcp_tool_result con is_error impostato su true", "La risposta omette in silenzio la chiamata allo strumento"], answer: 1, explain: "I fallimenti tornano dentro la risposta come blocco risultato con is_error true. Il codice che dà per scontato il successo mostrerà tranquillamente una chiamata fallita come un fatto."},
  {q: "Ti serve che Claude legga risorse MCP da un server stdio locale. Può farlo il connector?", options: ["Sì: imposta type su stdio in mcp_servers", "No: il connector supporta solo HTTPS remoto e chiamate agli strumenti; esegui un tuo client con gli helper MCP degli SDK", "Sì, ma solo su Bedrock"], answer: 1, explain: "Il connector supporta le chiamate agli strumenti su server HTTPS raggiungibili pubblicamente. I server stdio locali, i prompt MCP e le risorse MCP richiedono un client tuo, per il quale gli SDK offrono helper."},
  {q: "Il tuo catalogo di strumenti copre quattro server e domina la finestra di contesto a ogni turno. Qual è la prima mossa più economica?", options: ["Passare a un modello con contesto più ampio", "Impostare default_config.defer_loading true e togliere il rinvio solo agli strumenti da cui parte un compito", "Dividere il lavoro in quattro richieste separate"], answer: 1, explain: "Il caricamento differito tiene le descrizioni fuori dal contesto finché Claude non le cerca. Taglia la tassa di schema a ogni turno senza perdere alcuna capacità — e tende a migliorare la selezione degli strumenti, perché meno strumenti affollano il contesto."},
]} />

<Callout type="takeaways" items={[
  "Il connector sostituisce un client MCP con due campi della richiesta — ma solo per server HTTPS remoti e solo per le chiamate agli strumenti.",
  "mcp_servers è la connessione; il mcp_toolset in tools è la policy. Ogni server deve essere abbinato a esattamente un toolset.",
  "La allowlist (default_config.enabled false, più configs espliciti) batte la denylist: gli strumenti aggiunti dopo al server vengono ignorati, non concessi.",
  "defer_loading e cache_control sono le tue leve quando gli schemi degli strumenti iniziano a divorare la finestra di contesto.",
  "Gestisci i blocchi mcp_tool_use e mcp_tool_result — compreso is_error, che è un campo, non un'eccezione.",
  "Controlla l'header beta prima di rilasciare: mcp-client-2025-11-20 funziona ovunque ci sia il connector, mcp-client-2026-09-15 aggiunge il blocco dell'elenco degli strumenti su due piattaforme, mcp-client-2025-04-04 è deprecato.",
]} />

## Fonti e approfondimenti

- [MCP connector — documentazione Anthropic](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector) — il riferimento autorevole sui campi e la guida alla migrazione.
- [Specifica del Model Context Protocol](https://modelcontextprotocol.io) — lo standard aperto, compresa l'autorizzazione.

## Prossimi passi

- [Tool use / Function calling](/docs/api/tool-use)
- [Costruire agenti sull'API](/docs/api/building-agents)
- [La tassa di token di MCP](/docs/claude-code/mcp-token-cost)
- [Costruisci e collega il tuo primo server MCP](/docs/walkthroughs/first-mcp-server)
- [MCP Config Builder](/docs/tools/mcp-config-builder)

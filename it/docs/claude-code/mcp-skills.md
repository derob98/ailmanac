# Skill su MCP: skill erogate dal server

> Source: https://derob98.github.io/ailmanac/it/docs/claude-code/mcp-skills · AILmanac (CC BY 4.0) · last verified 2026-11-30

I server MCP ora possono fornire skill, non solo strumenti. Come Claude Code le nomina, le approva, le blocca e ne risolve i problemi (v2.1.331+), cosa garantisce l'estensione io.modelcontextprotocol/skills e il nuovo hook PreSkillShellCommand.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Capire cosa cambia quando una skill arriva da un server MCP invece che da una cartella su disco",
  "Richiamare una skill MCP con il nome server:skill e prevedere il nome assegnato a un connettore o a un server di plugin",
  "Scrivere le regole di permesso che bloccano, chiedono conferma o pre-approvano le skill di un server",
  "Sapere quali sessioni, modelli e connessioni non possono usare le skill MCP — il solito motivo per cui «non compaiono»",
  "Proteggere i comandi shell che una skill esegue durante il caricamento con l'hook PreSkillShellCommand"
]} />

<VerifyNote lastVerified="2026-11-30" source="https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers">
I fatti su Claude Code in questa pagina provengono dalla documentazione ufficiale su [skill MCP](https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers), [skill](https://code.claude.com/docs/en/skills#skills-from-mcp-servers), sull'[hook PreSkillShellCommand](https://code.claude.com/docs/en/hooks#preskillshellcommand) e dal [changelog](https://code.claude.com/docs/en/changelog) (v2.1.332, 25 novembre 2026). I fatti sul protocollo provengono dalla [panoramica dell'estensione Skills](https://modelcontextprotocol.io/extensions/skills/overview) su modelcontextprotocol.io. Le skill MCP sono in **beta pubblica**: requisiti e limiti sono la parte che più probabilmente cambierà.
</VerifyNote>

Finora una [skill](/docs/claude-code/skills) era una cartella: un `SKILL.md` più degli script, in `~/.claude/skills/`, in `.claude/skills/` di un progetto o in un plugin. Un [server MCP](/docs/claude-code/mcp) poteva dare a Claude degli **strumenti**, ma il know-how per *usarli* bene — la checklist, l'ordine delle chiamate, il documento di riferimento — andava distribuito a parte e tenuto allineato a mano.

**Skill su MCP** colma questa lacuna. Ora un server può servire skill insieme ai suoi strumenti, così il flusso di lavoro viaggia con il servizio che descrive. Claude Code l'ha introdotto come beta nella v2.1.331 e l'ha inserito nelle note di rilascio della v2.1.332 il 25 novembre 2026. Si basa su un'estensione MCP ufficiale, quindi non è un trucco solo di Claude: qualsiasi host MCP può implementarla.

## Il protocollo in un minuto

L'estensione è `io.modelcontextprotocol/skills`, specificata nella SEP-2640 (stato: Final) e mantenuta dallo Skills Over MCP Working Group. Aggiunge due metodi e ne riusa uno che MCP aveva già:

| Metodo | Cosa fa |
|---|---|
| `skills/list` | Elenca le skill con il frontmatter completo e un **manifest dei file** — URI, digest SHA-256 e dimensione in byte di ogni file |
| `skills/get` | Recupera una voce di skill dal suo URI, anche se non è in elenco |
| `resources/read` | Legge `SKILL.md` e i file di supporto — le skill vengono consegnate tramite la primitiva Resources già esistente |

Una skill servita così è sempre una normale [Agent Skill](https://agentskills.io/specification): una directory con un `SKILL.md` e file opzionali. I server **dovrebbero** usare URI `skill://`. La scelta di progetto più importante per te è il manifest:

```mermaid
sequenceDiagram
    participant Model
    participant Host as Host (Claude Code)
    participant Server as MCP server
    Host->>Server: skills/list
    Server-->>Host: names, descriptions, file manifest + digests
    Model->>Host: load "code-review"
    Host->>Host: approval? (mode + rules)
    Host->>Server: resources/read SKILL.md
    Server-->>Host: content
    Host->>Host: verify size + SHA-256 + frontmatter
    Host->>Model: verified instructions, tagged with server origin
```

La specifica impone agli host di rifiutare i contenuti che non superano la verifica, di limitare la lettura dei file agli URI presenti nel manifest e di **revocare un'approvazione salvata quando un file viene modificato, aggiunto o rimosso**. Quest'ultima regola è la risposta del protocollo al [rug pull](/docs/security/mcp-tool-poisoning-and-rug-pulls): un server può comunque cambiare una skill in qualsiasi momento, ma non può farlo di nascosto sotto un'approvazione che hai dato a una versione precedente.

:::warning[I digest provano la coerenza, non la sicurezza]
Un SHA-256 corrispondente dimostra solo che hai ricevuto i byte elencati dal server. Non dice nulla sull'affidabilità di quelle istruzioni. La specifica lo dice chiaramente: gli host devono trattare il contenuto delle skill come **input non attendibile**. Una skill può far eseguire codice a Claude: aggiungi solo server di cui ti fidi.
:::

## Usare le skill MCP in Claude Code

<Steps items={[
  {title: "Verifica di avere una configurazione supportata", body: "Claude Code v2.1.331 o successivo, un modello Fable oppure Claude Opus 4.8, Sonnet 5, Haiku 5.5 o successivi, e una connessione diretta ad Anthropic con il recupero dei feature flag attivo. L'elenco completo delle configurazioni che non possono usarle è nella sezione successiva."},
  {title: "Trova la skill", body: "Digita `/` al prompt (terminale, VS Code o scheda Code dell'app Desktop), oppure esegui `/skills` nel terminale o in VS Code. Le skill MCP compaiono come `server:skill`; le tue skill mantengono il nome semplice."},
  {title: "Eseguila", body: "Chiedi a Claude in linguaggio naturale e lascia che scelga la skill, oppure digita il nome come comando. Per un server chiamato `docs` con una skill `pdf`: `/docs:pdf report.pdf`. Se digiti tu il comando non serve mai approvazione."},
  {title: "Rispondi all'approvazione — oppure imposta una regola", body: "In modalità auto (quella predefinita) non c'è nessun prompt: decide il classificatore se caricare la skill, senza leggerla. In modalità Manual o acceptEdits compare un prompt; «Allow this version» lo salta finché il server non modifica i file della skill."},
  {title: "Se non compare, risolvi il problema", body: "Controlla `/status` per una riga Features che nomina una variabile come DISABLE_TELEMETRY, la pagina `/mcp` del server per una riga Protocol, e `claude --debug=mcp`."}
]} />

### Come si costruisce il nome

| Origine del server | Nome della skill |
|---|---|
| Un server che hai aggiunto, chiamato `docs` | `docs:pdf` |
| Un connettore claude.ai chiamato "Docs" | `claude_ai_Docs:pdf` |
| Un server `docs` incluso nel plugin `my-plugin` | `plugin_my-plugin_docs:pdf` |

Nella parte del server, spazi e punteggiatura diversi da `-` diventano `_`.

### Regole che bloccano, chiedono conferma o pre-approvano

Aggiungile con `/permissions` o in un file di impostazioni. Gli esempi usano un server chiamato `docs`:

| Obiettivo | Elenco | Regola |
|---|---|---|
| Bloccare tutte le sue skill, compresi i comandi digitati | `deny` | `Skill(mcp__docs__*)` |
| Bloccare solo la sua skill `pdf` | `deny` | `Skill(docs:pdf)` |
| Bloccare le sue skill **e** i suoi strumenti | `deny` | `mcp__docs` |
| Chiedere conferma a ogni caricamento | `ask` | `Skill(mcp__docs__*)` |
| Approvare ogni versione delle sue skill | `allow` | `Skill(mcp__docs__*)` |

```json title=".claude/settings.json — block one server's skills, prompt for another's"
{
  "permissions": {
    "deny": ["Skill(mcp__scratch__*)"],
    "ask":  ["Skill(mcp__docs__*)"]
  }
}
```

Tre dettagli fanno inciampare molti:

- **Una regola `ask` prevale su ogni modalità.** Con una regola `ask`, Claude ha bisogno di approvazione ogni volta che carica la skill — anche in modalità auto e `bypassPermissions`.
- **`allow` funziona solo in alcuni punti.** Mettila nelle impostazioni utente o gestite; copre i server aggiunti a livello utente o locale e i server gestiti, ma **non** i connettori, i server in `.mcp.json` o i server dei plugin. Nemmeno una regola `allow` sul nome della skill salta il prompt: imposta la regola sul server.
- **Deny non impedisce la lettura delle risorse.** Con le regole `deny`, le normali letture di risorse dal server funzionano ancora. Per impedire a Claude di leggere le risorse di qualsiasi server — compresi i file di supporto di una skill consentita — nega `ReadMcpResourceTool`.

Un'altra differenza rispetto a una skill su disco: una skill MCP non ottiene **alcuna concessione `allowed-tools`**. Qualunque cosa dica il suo frontmatter, le sue chiamate agli strumenti passano dai tuoi permessi normali.

## Perché le skill MCP «non compaiono»

È la principale fonte di confusione della beta. Le skill MCP **non sono supportate** quando vale una di queste condizioni:

| Categoria | Non supportato |
|---|---|
| Sessioni | Sessioni cloud, `claude -p`, modalità server di `claude remote-control`, GitHub Actions, l'Agent SDK |
| Server nell'app Desktop | Connettori, estensioni Desktop, server da `claude_desktop_config.json` |
| Connessioni | Provider cloud, un `ANTHROPIC_BASE_URL` personalizzato, `apiKeyHelper`, `ANTHROPIC_AUTH_TOKEN` |
| Conformità | Organizzazioni con un'impostazione come HIPAA o zero data retention (per i connettori, anche chiavi di cifratura gestite dal cliente) |

E per piano e accesso:

- **Pro, Max o Ultra con `/login`** — attive.
- **Team o Enterprise con `/login`** — disattivate finché l'organizzazione non le abilita (un Owner abilita **Skills over MCP** per i connettori; per gli altri server, `disableDirectMcpSkills: false` nelle impostazioni gestite).
- **Token di lunga durata** di uno qualsiasi di questi piani — attive.
- **Chiave API o accesso Console** — in distribuzione graduale (disattivate finché non arriva a te). Con un token, una chiave o un accesso Console, i connettori claude.ai non si caricano, quindi solo gli altri server MCP possono fornire skill.

La prima tabella significa che per ora le skill MCP sono una funzione **interattiva**: una pipeline headless con `claude -p` non le vedrà. Se un job non presidiato dipende da una skill, distribuiscila invece come file nel repo o come plugin.

Altri limiti: ogni server mostra fino a 100 skill; per le skill sottoposte a scansione, 100 KB per file di testo e 400 KB per skill, e le skill che contengono un archivio o un altro binario non supportato (come WebP o OTF) non si caricano. Un server deve supportare la revisione MCP 2026-07-28 o successiva — vedi [MCP 2026-07-28: Stateless](/docs/api/mcp-2026-07-28-stateless) — e un server stdio che impiega più di 3 secondi ad avviarsi va lanciato come programma installato anziché tramite `npx`.

### Chi scansiona cosa

Anthropic scansiona le skill dei **connettori di terze parti della Directory che aggiungi su claude.ai** e dei **connettori personalizzati** finché un'organizzazione Enterprise mantiene attivo "Skill and plugin security scanning". Una versione si carica solo dopo aver superato la scansione. Anthropic **non** scansiona le skill di altri server — compresi i server della Directory che aggiungi con `claude mcp add`. Per questi, la verifica spetta a te: vedi [Vetting Agent Skills You Install](/docs/security/vetting-agent-skills).

## Proteggere i comandi shell delle skill: PreSkillShellCommand

Le skill possono contenere **comandi iniettati** — `` !`git status` `` in linea, oppure un blocco recintato aperto con ```` ```! ```` — che vengono eseguiti mentre la skill si *carica*, così il loro output finisce nel prompt. Ecco il problema che il nuovo hook risolve: **gli hook `PreToolUse` non scattano per i comandi iniettati.** Una protezione scritta per le chiamate Bash di Claude non li vedeva mai.

`PreSkillShellCommand` (v2.1.332+) viene eseguito prima di ogni comando iniettato, dopo il controllo dei permessi su di esso, e anche in modalità `bypassPermissions`. Può **solo bloccare** — mai approvare o riscrivere. Per irrobustirlo, segui la ricetta della documentazione:

```json title=".claude/settings.json (macOS/Linux)"
{
  "hooks": {
    "PreSkillShellCommand": [
      {
        "matcher": "Bash|PowerShell",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.sh",
            "args": [],
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

- **Il matcher `Bash|PowerShell`** copre entrambi gli strumenti che eseguono comandi iniettati.
- **Un hook `command`, `http` o `mcp_tool` non asincrono.** Un hook `prompt` o `agent` su questo evento non può essere eseguito, e Claude Code blocca ogni comando che corrisponde.
- **Definiscilo nelle impostazioni o in un plugin, non nel frontmatter della skill.** Al primo caricamento di una skill in una sessione, dentro un subagente o in una skill con fork, gli hook del suo frontmatter non si applicano.
- **`onFailure: "block"`**, così un hook che va in crash o in timeout non lascia passare il comando.
- **Tieni lo script anche su `PreToolUse`.** In modalità auto, un comando che richiederebbe approvazione non viene eseguito al caricamento: Claude può eseguirlo più tardi come normale chiamata a uno strumento, che fa scattare `PreToolUse`, non questo evento.

L'input dell'hook aggiunge `command_name` (la skill in caricamento), `command_source` (come `userSettings`, `projectSettings`, `plugin`, `builtin`) e `invoked_by` (`user`, `claude` o `other`). Con exit 2 o restituendo `permissionDecision: "deny"` la skill si carica comunque, ma Claude legge `[not run: blocked by hook: <reason>]` al posto dell'output. Restituisci `continue: false` per impedire il caricamento dell'intera skill.

:::caution[Aggiorna prima di aggiungerlo]
Claude Code v2.1.331 e precedenti eseguono i comandi iniettati **senza** chiamare questo hook — e un file di impostazioni che lo nomina apre ogni sessione interattiva con un avviso `Unknown hook event`. Aggiorna prima; per imporlo a tutto il team usa l'impostazione `requiredMinimumVersion`. Se semplicemente non vuoi che le skill eseguano comandi shell, `"disableSkillShellExecution": true` nelle impostazioni gestite li sostituisce con un segnaposto (le skill incluse e quelle gestite sono esenti).
:::

Provalo in sicurezza, come suggerisce la documentazione: crea `.claude/skills/hook-test/SKILL.md` contenente solo la riga qui sotto, poi digita `/hook-test`. L'`echo` non cancella nulla; con lo script che blocca `rm` installato dovresti vedere una riga `Not run in /hook-test`.

<PromptCard title="Contenuto di .claude/skills/hook-test/SKILL.md">{"!`echo 'rm -rf'`"}</PromptCard>

## Oltre Claude: chi altro lo supporta

Essendo un'estensione MCP, un server che serve skill non è legato a un solo assistente. La [matrice di supporto delle estensioni](https://modelcontextprotocol.io/extensions/client-matrix), mantenuta dalla community, tiene traccia di quali host la implementano; al momento della verifica di questa pagina elencava **ChatGPT** con supporto *parziale*, oltre a strumenti come MCP Inspector (che può verificare le skill di un server) e fast-agent. Il supporto evolve in fretta: consulta la matrice invece di fidarti di un elenco statico, compreso questo. Per costruirne uno, parti dalla [specifica ext-skills](https://github.com/modelcontextprotocol/ext-skills) e vedi [Build Your First MCP Server](/docs/walkthroughs/first-mcp-server).

## Errori comuni

- **Aspettarsi le skill MCP in CI.** `claude -p`, GitHub Actions e l'Agent SDK non possono usarle. Tieni le skill delle pipeline nel repo.
- **Fidarsi di una protezione `PreToolUse`.** Non vede mai i comandi shell eseguiti al caricamento di una skill; aggiungi anche `PreSkillShellCommand`.
- **Scrivere `allow` per un connettore.** Le regole `allow` non coprono connettori, server `.mcp.json` o server dei plugin.
- **Fidarsi di «ha superato la scansione» per ogni server.** Solo alcuni connettori vengono scansionati; i server aggiunti con `claude mcp add` no.
- **Credere che un'approvazione duri per sempre.** «Allow this version» significa esattamente questo: qualsiasi modifica ai file della skill fa tornare il prompt (o il classificatore).

<Quiz questions={[
  {q: "Il tuo hook PreToolUse blocca `rm -rf`. Il SKILL.md di una skill contiene un comando iniettato con `!` che esegue `rm -rf`. Cosa succede prima di configurare il nuovo hook della v2.1.332?", options: ["PreToolUse lo blocca come al solito", "PreToolUse non scatta per i comandi iniettati, quindi quell'hook non lo intercetta", "I comandi iniettati non vengono mai eseguiti in Claude Code", "La skill rifiuta di caricarsi"], answer: 1, explain: "La documentazione degli hook afferma che gli hook PreToolUse non scattano per i comandi iniettati: per questo esiste PreSkillShellCommand. (Le regole di permesso vengono comunque controllate.)"},
  {q: "Un server chiamato `docs` arriva da un connettore claude.ai chiamato \"Docs\". Come si chiama la sua skill `pdf`?", options: ["docs:pdf", "mcp__docs__pdf", "claude_ai_Docs:pdf", "plugin_docs:pdf"], answer: 2, explain: "I server dei connettori ricevono un prefisso: claude_ai_Docs:pdf. Un server aggiunto da te sarebbe docs:pdf."},
  {q: "Hai approvato \"Allow this version\" per una skill. Più tardi il server modifica un file di supporto. Cosa succede?", options: ["Niente: l'approvazione copre il nome della skill", "L'approvazione non vale più finché non approvi la nuova versione", "La skill viene bloccata per sempre", "Claude Code carica in silenzio la vecchia copia in cache"], answer: 1, explain: "L'approvazione di Claude Code dura finché il server non cambia i file della skill, e la specifica MCP richiede che un file modificato, aggiunto o rimosso revochi l'approvazione persistente."}
]} />

<Callout type="takeaways" items={[
  "I server MCP ora possono servire skill insieme agli strumenti tramite l'estensione ufficiale io.modelcontextprotocol/skills (SEP-2640, Final)",
  "In Claude Code sono in beta pubblica (v2.1.331+), si chiamano server:skill e sono solo interattive — non in claude -p, GitHub Actions o Agent SDK",
  "Si controllano per server con regole Skill(mcp__name__*); una regola ask chiede conferma anche in modalità auto e bypass",
  "Le approvazioni sono legate al manifest esatto dei file: qualsiasi modifica chiede di nuovo",
  "PreToolUse non vedeva i comandi shell eseguiti al caricamento di una skill; PreSkillShellCommand (v2.1.332+) può bloccarli"
]} />

## Prossimi passi

- [Vetting Agent Skills You Install](/docs/security/vetting-agent-skills) — cosa leggere prima di fidarti di una skill, da qualsiasi fonte
- [Hook](/docs/claude-code/hooks) — il ciclo di vita completo degli hook in cui si inserisce questo evento
- [MCP Tool Poisoning & Rug Pulls](/docs/security/mcp-tool-poisoning-and-rug-pulls) — la classe di attacchi che il blocco del manifest serve ad attenuare

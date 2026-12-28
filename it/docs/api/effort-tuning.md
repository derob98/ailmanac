# Regolare l'effort: 5 livelli, default per modello e la trappola della cache

> Source: https://derob98.github.io/ailmanac/it/docs/api/effort-tuning · AILmanac (CC BY 4.0) · last verified 2026-12-27

Il parametro effort di luglio 2026 ha cinque livelli — low, medium, high, xhigh, max — e vive dentro output_config, non al livello principale. Influisce sulle chiamate agli strumenti (non solo sul ragionamento), invalida la prompt cache se cambiato a metà conversazione, e ogni modello ha un punto di partenza consigliato diverso. La guida pratica alla regolazione.

<LevelBadge level="intermediate" />

Il **22 luglio 2026** Anthropic ha integrato `effort` nella configurazione del modello di Claude Managed Agents, chiudendo il cerchio su un controllo che la Messages API ha silenziosamente portato a cinque livelli. Se stai ancora copiando `effort="high"` al livello principale di `messages.create` da un post di inizio 2026, la richiesta sembra valida ma Claude potrebbe non rispettare il campo che pensi: il parametro ora vive dentro `output_config`, e l'API applica solo i livelli documentati nella scheda del modello.

Questa è la guida pratica alla regolazione: dove va davvero `effort` in una richiesta, cosa fanno realmente i cinque livelli (cambiano il numero di chiamate agli strumenti, non solo la profondità del ragionamento), i default per modello che sorprendono, e l'unica trappola che fa lievitare in silenzio la spesa: cambiare l'effort a metà conversazione invalida la prompt cache.

<Callout type="objectives" items={[
  "Posizionare correttamente il campo effort — dentro output_config sulla Messages API, nell'oggetto model su Managed Agents, tramite /effort o CLAUDE_CODE_EFFORT_LEVEL in Claude Code",
  "Scegliere un livello di partenza per modello — high è il default dell'API sulla maggior parte dei modelli ma NON su Opus 5.6, Opus 5.5, Sonnet 5.6 e Haiku 5.5, che usano medium, e il livello iniziale consigliato varia ancora (Sonnet 5.5 medium per il coding agentico, Sonnet 4.6 medium, Opus 4.7/4.8 xhigh, Fable 5.1 high)",
  "Capire che effort influisce su TUTTI i token — testo, chiamate agli strumenti e (quando attivo) ragionamento — quindi abbassarlo riduce il numero di chiamate agli strumenti, non solo la verbosità",
  "Evitare la trappola della cache — variare l'effort dentro una stessa conversazione invalida il prompt caching e può raddoppiare la fattura in silenzio",
  "Conoscere la superficie di effort in Claude Code — /effort, ultrathink (un solo turno), ultracode (xhigh + permesso permanente multiagente), override con la variabile d'ambiente CLAUDE_CODE_EFFORT_LEVEL",
]} />

<VerifyNote lastVerified="2026-12-27" source="https://platform.claude.com/docs/en/build-with-claude/effort">
Verificato sulla documentazione ufficiale di Anthropic sull'effort. I default per modello, gli elenchi di disponibilità di `xhigh`/`max`, e lo stato beta e la copertura dei modelli dell'effort per messaggio cambiano da una release all'altra: ricontrolla la fonte prima di fissare un comportamento in produzione.
</VerifyNote>

## I cinque livelli (e dove si colloca «ultracode»)

La scala dell'effort al 22 luglio 2026 ha **cinque** valori accettati dall'API:

| Livello | Cosa fa | Quando usarlo |
|---|---|---|
| `low` | Il più efficiente. Risparmio significativo di token con una certa riduzione di capacità. Meno chiamate agli strumenti, conferme concise, nessun preambolo. | Classificazione semplice, carichi ad alto volume, chat, UX sensibile alla latenza, subagenti con compiti circoscritti |
| `medium` | Bilanciato. Risparmio moderato di token rispetto a high. | Compiti agentici che richiedono equilibrio tra velocità, costo e qualità; passo indietro economico rispetto a high |
| `high` | Alta capacità. **Equivale a omettere il parametro — su ogni modello tranne Opus 5.6, Opus 5.5, Sonnet 5.6 e Haiku 5.5, che usano `medium` come default.** | Ragionamento complesso, coding difficile, compiti agentici in cui la qualità conta più della velocità |
| `xhigh` | Capacità estesa per il lavoro a lungo orizzonte. Aspettati un uso di token nettamente superiore a high. | Compiti agentici e di coding di lunga durata (30+ minuti), budget di token nell'ordine dei milioni, refactoring profondi su più file |
| `max` | Capacità massima assoluta, nessun vincolo sulla spesa di token. | Solo veri problemi di frontiera. Può ragionare troppo sui compiti con output strutturato. |

Né `max` né `xhigh` sono universali: verifica il livello sul modello prima di rilasciare. `xhigh` è supportato su **ogni modello da Claude 4.7 in poi** — Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Fable 5, Mythos 5, Opus 5.6, Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Sonnet 5.6, Sonnet 5.5, Sonnet 5 e Haiku 5.5. `max` copre tutti questi più **Mythos Preview, Opus 4.6 e Sonnet 4.6**. Opus 4.5 supporta effort ma nessuno dei due livelli più alti. Nelle parole di Anthropic: "Not every model that supports `max` supports `xhigh`."

<Callout type="tip" items={[
  "Impostare l'effort al default del modello produce esattamente lo stesso comportamento che omettere il parametro — cioè 'high' sulla maggior parte dei modelli, ma 'medium' su Opus 5.6, Opus 5.5, Sonnet 5.6 e Haiku 5.5. Non impostarlo «tanto per essere espliciti» in una conversazione con cache, perché scrivere il campo in alcune richieste e non in altre invalida la cache.",
  "'ultracode' non è un sesto livello. È xhigh + un permesso permanente per Claude Code di avviare workflow multiagente, concesso tramite messaggi di sistema a metà conversazione. L'API accetta cinque valori.",
]} />

## La struttura del campo che molti post sbagliano

I resoconti di inizio 2026 sul parametro effort mostrano un campo al livello principale:

```python
# WRONG on current models — silently ignored or 400
client.messages.create(
    model="claude-opus-4-8",
    effort="medium",
    ...
)
```

L'API attuale colloca `effort` dentro un oggetto `output_config`, e lo passa come fratello di `messages`/`model`:

<PromptCard title="Posizione corretta di effort — Messages API">
{`import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=4096,
    output_config={"effort": "medium"},
    messages=[{
        "role": "user",
        "content": "Analyse the trade-offs between microservices and monoliths."
    }],
)

print(response.content[0].text)`}
</PromptCard>

Su Claude Managed Agents (la novità del 22 luglio 2026), `effort` va dentro l'oggetto `model` dell'agente al momento della creazione. Non lo imposta la sessione: lo imposta la versione dell'agente.

<PromptCard title="Posizione corretta di effort — Managed Agents (POST /v1/agents)">
{`# Effort travels with the versioned agent config,
# not the per-run session. Every session pinned to
# this agent version runs at xhigh.

POST https://api.anthropic.com/v1/agents
{
  "name": "code-reviewer",
  "model": {
    "id": "claude-opus-4-8",
    "effort": "xhigh"
  },
  "system_prompt": "You review pull requests for security issues.",
  "tools": [...],
  "mcp_servers": [...]
}`}
</PromptCard>

## L'effort non è un controllo del ragionamento

Questo è il secondo grande equivoco. L'effort funziona **che il thinking sia attivo o no**, e modifica i token che Claude spende in parti della risposta che non sono ragionamento:

- **Chiamate agli strumenti.** Effort più basso → meno chiamate. Claude combina le operazioni in una sola chiamata, salta l'esplorazione facoltativa e passa all'azione senza preamboli.
- **Lunghezza del testo.** Effort più basso → output più compatto. Conferme concise dopo le chiamate agli strumenti invece di riepiloghi dettagliati. Meno commenti nel codice.
- **Profondità del ragionamento** (quando il thinking è attivo). Effort più basso → salta del tutto il ragionamento sui prompt facili; ragiona comunque su quelli davvero difficili, solo meno.

Quest'ultimo punto conta: con effort `low` Claude ragiona comunque su un problema di dimostrazione, perché il compito lo richiede. L'effort è un *segnale comportamentale*, non un budget di token rigido. Non aspettarti un tetto fisso.

Il parametro `thinking` e il parametro `effort` rispondono a domande diverse. `thinking` decide se Claude produce blocchi di ragionamento. `effort` decide quanto lavoro entra nell'intera risposta — compreso quanto spesso e quanto a fondo Claude ragiona quando l'adaptive thinking è attivo. Passare `effort="adaptive"` è un errore comune; `adaptive` è una *modalità di ragionamento*, non un livello di effort.

<Callout type="tip">
Su <strong>Opus 4.5</strong> — l'unico modello con solo extended thinking che supporta effort — si imposta effort <em>e</em> `budget_tokens` insieme. Scegli il livello di effort per il tuo compito, poi dimensiona il budget di token di ragionamento in base alla profondità desiderata. Ogni altro modello compatibile con effort usa l'adaptive thinking e non accetta `budget_tokens`.
</Callout>

## Punti di partenza per modello che sorprendono i team

Il default dell'API è `high` sulla maggior parte dei modelli che supportano effort — **ma non su tutti. Opus 5.6, Opus 5.5, Sonnet 5.6 e Haiku 5.5 usano `medium`.** In più, l'*effort iniziale consigliato* da Anthropic varia per modello, ed è nella discrepanza che i team spendono troppo o troppo poco.

<Steps items={[
  {title: "Opus 5.6 — parti da medium, il default", body: "Opus 5.6 supporta tutti e cinque i livelli e ha come default medium, come Opus 5.5 — ma un livello non produce la stessa quantità di ragionamento che su Opus 5.5, quindi imposta effort in modo esplicito e ripeti i test. L'adaptive thinking è sempre attivo, quindi l'effort è il tuo controllo principale. Il ragionamento conta nel limite di max_tokens: per il coding agentico impostalo a 128.000 (il massimo); per altro lavoro a xhigh o max parti da 64.000, e usa lo streaming."},
  {title: "Sonnet 5.6 — medium è ora il default", body: "Sonnet 5.6 ha come default medium, un livello sotto Sonnet 5.5 e ogni Sonnet precedente compatibile con effort, e i suoi livelli sono ricalibrati rispetto a Sonnet 5.5. Parti da medium; a low usa meno token ma controlla meno il proprio lavoro; se medium non basta prova high e xhigh prima di max, che può usare molti più token senza vantaggi. Il ragionamento non si può disattivare: thinking di tipo 'disabled' o 'between_tools' restituisce 400 a ogni livello — ometti il campo e parti da low."},
  {title: "Opus 5.5 — il default è medium, non high", body: "Opus 5.5 è stato il primo Opus con default medium, quindi una richiesta che omette effort gira un livello PIÙ BASSO rispetto allo stesso codice su Opus 5. Se dopo la migrazione la qualità è calata, controlla prima questo. L'adaptive thinking è sempre attivo e non si può disattivare (thinking: {type: 'disabled'} restituisce 400 a ogni livello), quindi l'effort è il tuo unico controllo su quanto ragiona e su quanto costa la richiesta. Fai una nuova scansione dei livelli invece di portarti dietro le impostazioni: a parità di livello ragiona di più per turno rispetto a Opus 5."},
  {title: "Haiku 5.5 — anche qui il default è medium, e low è il livello del risparmio", body: "Un altro modello con default medium, e il primo Haiku a supportare effort. Parti da medium per la maggior parte del lavoro, compreso il coding agentico. Usa low — il più economico e veloce — per chat, brevi compiti con strumenti e richieste semplici ad alto volume, ma sappi il compromesso: nei prompt agentici lunghi a low è più probabile che salti una ricerca, si fermi presto o salti un controllo. Passa a high per il lavoro di conoscenza, i compiti agentici più lunghi e il rispetto rigoroso delle istruzioni. Confronta xhigh/max con Sonnet 5.5 su costo e velocità prima di decidere."},
  {title: "Fable 5.1 e Sonnet 5.5 — high resta il default", body: "Entrambi usano high come default e supportano tutti e cinque i livelli. Su Fable 5.1 parti da high, sali a xhigh/max per il lavoro agentico e di coding più sensibile alla capacità, e scendi a medium/low quando le tue valutazioni mostrano che la qualità regge. I livelli di Sonnet 5.5 sono RICALIBRATI rispetto a Sonnet 5 — un livello non compra più la stessa quantità di ragionamento, quindi rifai la scansione. Per il coding agentico su Sonnet 5.5 parti da medium per i compiti ben specificati e passa a high per quelli più difficili; per il coding agentico imposta max_tokens a 128.000, il massimo del modello, e usa lo streaming."},
  {title: "Sonnet 5 — parti da high (il default)", body: "Sonnet 5 usa high come default sia sull'API sia in Claude Code, e la raccomandazione coincide. Sali a xhigh solo per i compiti di coding e agentici più difficili. Scendi a medium come mossa di risparmio — Sonnet 5 medium è paragonabile a Sonnet 4.6 high. Usa low per chat e carichi non di coding sensibili alla latenza."},
  {title: "Sonnet 4.6 — parti da medium, sovrascrivi il default", body: "Sonnet 4.6 ha come default high, ma la stessa guida di Anthropic raccomanda medium come default bilanciato per la maggior parte delle applicazioni, coding agentico incluso. Imposta esplicitamente effort='medium' — altrimenti erediti high e paghi una latenza che non hai chiesto."},
  {title: "Opus 4.7 e 4.8 — parti da xhigh per il coding, high per tutto il resto", body: "Il default è high, ma per il lavoro di coding e agentico la raccomandazione è xhigh. Usa high come minimo per i carichi sensibili all'intelligenza. Scendi a medium solo quando le tue valutazioni mostrano che la qualità regge. Riserva max ai veri problemi di frontiera — sulla maggior parte dei carichi max aggiunge costi significativi per piccoli guadagni di qualità, e sui compiti con output strutturato può ragionare troppo."},
  {title: "Opus 4.7 rispetta low/medium più rigidamente — chiedi profondità nel prompt se serve", body: "Opus 4.7 (e 4.8) delimitano il lavoro in modo più stretto a low/medium rispetto a Opus 4.6. Se osservi un ragionamento superficiale su un prompt complesso a low, alza l'effort invece di aggirarlo con il prompt. Se la latenza ti obbliga a restare a low, aggiungi una riga mirata come 'This task involves multistep reasoning. Think carefully before responding.'"},
  {title: "Fable 5 e Mythos 5 — high è il controllo principale", body: "L'effort è la leva principale tra intelligenza, latenza e costo su Fable 5. Parti da high (il default), usa xhigh per il lavoro più sensibile alla capacità e scendi a medium o low per i compiti di routine — i livelli più bassi su Fable 5 superano comunque i modelli precedenti a xhigh. Imposta un max_tokens ampio a high/xhigh, perché limita insieme ragionamento e testo della risposta."},
  {title: "Opus 4.7/4.8 a xhigh o max — porta max_tokens ad almeno 64k", body: "Entrambi i modelli possono spendere molto tra subagenti e chiamate agli strumenti a xhigh/max. Anthropic raccomanda di partire da max_tokens a 64k e di regolare da lì. Lascialo a 4096 e otterrai una risposta troncata con stop_reason='max_tokens' dopo un inizio promettente."},
]} />

## La trappola della cache — quella che raddoppia la fattura in silenzio

Il prompt caching offre letture dalla cache a una frazione del prezzo standard di input (un decimo sulla maggior parte dei modelli, meno sui più recenti — vedi [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)). Cambiare l'`output_config.effort` **di primo livello** tra richieste della stessa conversazione **invalida la cache**, esattamente come cambiare modello: l'effort di primo livello modella il prompt renderizzato, quindi un nuovo valore significa che nessun prefisso in cache corrisponde. Su un contesto lungo è una rilettura a prezzo pieno dell'intera cronologia, a ogni singolo turno successivo.

### La via di fuga: effort per messaggio (beta)

I modelli più recenti permettono di cambiare l'effort *senza* perdere la cache. Aggiungi un messaggio `role: "system"` con `content` vuoto che porta il nuovo livello in `output_config.effort`, e tutto ciò che lo precede resta identico byte per byte — quindi il prefisso in cache continua a corrispondere.

<PromptCard title="Cambiare effort a metà conversazione senza cache miss">
{`# Beta header required:
#   anthropic-beta: mid-conversation-output-config-2026-07-01

{
  "model": "claude-fable-5-1",
  "max_tokens": 4096,
  "output_config": {"effort": "high"},
  "messages": [
    {"role": "user", "content": "Plan a migration from SQLite to PostgreSQL."},
    {"role": "assistant", "content": "1. Export... 2. Create schema... 3. Import."},
    {"role": "system", "content": [], "output_config": {"effort": "low"}},
    {"role": "user", "content": "Summarize the plan in one sentence."}
  ]
}`}
</PromptCard>

Disponibilità al 27 dicembre 2026: sulla Claude API e su Google Cloud funziona su **Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Opus 5.6, Opus 5.5, Opus 5, Sonnet 5.6, Sonnet 5.5 e Haiku 5.5**. Le altre piattaforme supportano ciascuna un sottoinsieme più piccolo e diverso (la Messages API di Amazon Bedrock, per esempio, elenca solo **Fable 5.1, Mythos 5.1 e Opus 5.5**), quindi controlla la [tabella per piattaforma](https://platform.claude.com/docs/en/build-with-claude/effort-per-message#feature-availability) prima di farci affidamento. Richiede l'header beta `mid-conversation-output-config-2026-07-01` — senza, un `output_config` per messaggio restituisce `400 messages.N.output_config: Extra inputs are not permitted`. Con l'header ma con un modello non supportato (Fable 5 tra questi) ottieni `400 output_config.effort requires a model that supports per-turn effort; this model does not`.

Tre modelli rifiutano di cambiare effort per turno quando il thinking è disattivato: **Sonnet 5.5 con `thinking: {"type": "between_tools"}`** e **Opus 5 e Haiku 5.5 con `thinking: {"type": "disabled"}`** restituiscono 400 se un livello per messaggio differisce da quello in vigore. Usa l'adaptive thinking per variare l'effort in quei casi.

Su tutto il resto vale ancora la vecchia regola — scegli un livello e mantienilo:

<Callout type="tip" items={[
  "Sui modelli senza effort per messaggio, varia l'effort TRA carichi di lavoro diversi, non DENTRO una conversazione in cache. Scegli il livello all'inizio della conversazione e tienilo costante finché non fai /clear.",
  "Preferisci l'effort per messaggio a un cambio di primo livello anche quando funzionano entrambi: su Fable 5.1 un cambio di primo livello guida anche meno affidabilmente il modello, perché le sue risposte precedenti sono state scritte al vecchio livello e tende a restare coerente con quelle.",
  "In Claude Code, /effort a metà sessione equivale a cambiare modello — aspettati un grosso cache miss al turno successivo.",
  "Se ti serve aumentare la profondità per un solo turno, usa 'ultrathink' in Claude Code (un'impennata di ragionamento per un solo turno) invece di /effort xhigh — evita di cambiare la configurazione della sessione.",
  "Se devi aumentare per il resto della sessione, fallo presto. Un cambio al turno 3 costa poco; uno al turno 30 rilegge 30 turni di contesto a prezzo pieno.",
]} />

Il corollario: impostare `effort="high"` esplicitamente su alcune richieste in cache e ometterlo su altre invalida la cache allo stesso modo — perché i due casi sono *equivalenti nel comportamento* ma *diversi nel testo*. Scegli una convenzione (sempre impostato, o sempre omesso) e mantienila.

## Claude Code — la superficie da CLI

Claude Code espone l'effort come comando interattivo, flag di avvio e variabile d'ambiente (vince la priorità più alta, in ordine inverso):

```bash
# In-session (interactive slider, or direct)
/effort
/effort xhigh
/effort auto           # reset to model default

# At launch
claude --effort low

# Environment (overrides everything else)
CLAUDE_CODE_EFFORT_LEVEL=high claude
```

Due comandi correlati meritano attenzione perché non sono livelli di effort ma si comportano in modo affine:

- **`ultrathink`** — una spinta di ragionamento più profondo per un solo turno che *non* modifica l'effort della sessione. Usalo quando vuoi che il turno successivo ragioni di più senza invalidare la cache su tutti i turni seguenti.
- **`ultracode`** — imposta `xhigh` per tutta la sessione **e** concede a Claude Code il permesso permanente di avviare workflow multiagente (tramite messaggi di sistema a metà conversazione). L'API non ha un valore `ultracode` — è una comodità della CLI che compone `xhigh` con un permesso di orchestrazione.

Regole di persistenza da ricordare: `low`, `medium`, `high` e `xhigh` persistono tra le sessioni di Claude Code una volta impostati. `max` vale solo per la sessione corrente — va riapplicato ogni volta.

## Una prova pratica — un prompt, tre effort

Per calibrare l'intuito, esegui lo *stesso* prompt a tre livelli e confronta la forma dell'output:

<PromptCard title="Prompt di calibrazione (da eseguire a low, high, xhigh)">
{`Task: Review this pull request for security issues.

<pr_diff>
[paste a real diff — 300+ lines, multi-file, at least one auth-touching change]
</pr_diff>

Report: severity-tagged findings + a one-line fix per finding.
Do not restate what the diff does.`}
</PromptCard>

Aspettati più o meno:

- **low** — coglie i problemi ovvi di alta gravità (concatenazione di stringhe SQL, input utente non controllato in un header). Perde i bug logici sottili. 1-2 chiamate agli strumenti se disponibili. Output breve. Veloce.
- **high** — analisi completa. Coglie la maggior parte delle vulnerabilità, anche quelle sottili. Più chiamate mirate agli strumenti per leggere i file correlati. Risultati strutturati. È qui che si ferma la maggior parte dei team.
- **xhigh** — esaustivo. Considera vettori di attacco inediti e difesa in profondità. Legge file adiacenti che low/high non hanno toccato. Molte più chiamate agli strumenti. Uso di token nettamente superiore.

Se le tue valutazioni mostrano che `high` e `xhigh` producono gli stessi risultati sul tuo codice, rilascia a `high`. Il valore di xhigh emerge proprio quando il compito beneficia di chiamate ripetute agli strumenti e di un'esplorazione dettagliata — esattamente quando Anthropic lo raccomanda.

## Sonnet 5 ha spostato la calibrazione — non portare i livelli alla cieca

Se eseguivi Sonnet 4.6 a `high` e sei migrato a Sonnet 5, mantenere lo stesso livello fa spendere a Sonnet 5 qualcosa di vicino a ciò che Sonnet 4.6 spendeva a `max` — la scala di effort di Sonnet 5 è *spostata*. La guida di Anthropic: **Sonnet 5 medium ≈ Sonnet 4.6 high**. È uno scarto di costo per richiesta da controllare se hai riprodotto il traffico senza aggiustare l'effort. Vedi la [guida a Sonnet 5](/docs/models/sonnet-5-field-guide) per la storia completa della migrazione.

## Fissalo in mente

<Flashcards cards={[
  {front: "Dove va il campo effort sulla Messages API?", back: "Dentro un oggetto output_config al livello principale di messages.create — output_config: {effort: 'medium'}. Non come argomento effort di primo livello."},
  {front: "Quali sono i cinque livelli di effort?", back: "low, medium, high, xhigh, max. high è il default sulla maggior parte dei modelli — ma Opus 5.6, Opus 5.5, Sonnet 5.6 e Haiku 5.5 usano medium."},
  {front: "Quali modelli hanno come default effort medium invece di high?", back: "Opus 5.6, Opus 5.5, Sonnet 5.6 e Haiku 5.5. Il codice migrato da Opus 5 a Opus 5.5 o 5.6, o da Sonnet 5.5 a Sonnet 5.6, gira un livello PIÙ BASSO a meno che tu non imposti effort in modo esplicito."},
  {front: "L'effort influisce su qualcosa oltre al ragionamento?", back: "Sì — influisce su TUTTI i token della risposta: testo, chiamate agli strumenti (effort più basso → meno chiamate) e ragionamento quando attivo."},
  {front: "Cosa succede se cambi effort a metà conversazione?", back: "Una modifica a LIVELLO PRINCIPALE invalida il prompt caching, proprio come cambiare modello. La forma per messaggio — un messaggio role:'system' con content vuoto e il nuovo output_config.effort, dietro l'header beta mid-conversation-output-config-2026-07-01 — preserva la cache sui modelli supportati — sulla Claude API: Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Opus 5.6, Opus 5.5, Opus 5, Sonnet 5.6, Sonnet 5.5 e Haiku 5.5."},
  {front: "'ultracode' è un sesto livello di effort?", back: "No. Ultracode è una comodità della CLI di Claude Code che imposta xhigh E concede il permesso permanente di orchestrazione multiagente. L'API accetta solo i cinque livelli documentati."},
  {front: "Qual è l'effort consigliato per Opus 4.7/4.8 nei compiti di coding?", back: "xhigh — e porta max_tokens ad almeno 64k, così il modello ha spazio per ragionare e chiamare strumenti tra i subagenti."},
  {front: "Come si confronta la scala di effort di Sonnet 5 con quella di Sonnet 4.6?", back: "Spostata. Sonnet 5 medium equivale all'incirca a Sonnet 4.6 high. Non portare i livelli di effort 1:1 nella migrazione."},
  {front: "Dove va effort su Claude Managed Agents?", back: "Dentro l'oggetto model della configurazione versionata dell'agente alla creazione (POST /v1/agents) — non per sessione. Rilasciato il 22 luglio 2026."},
]} />

<Quiz title="Verifica te stesso" questions={[
  {q: "Quale di questi NON è un valore di effort valido sulla Messages API?", options: ["low", "medium", "adaptive", "xhigh"], answer: 2, explain: "'adaptive' è una modalità di ragionamento, non un livello di effort. I cinque valori validi sono low, medium, high, xhigh, max."},
  {q: "Stai eseguendo una conversazione di 20 turni in cache e al turno 21 cambi l'effort di PRIMO LIVELLO da high a xhigh. Cosa succede?", options: ["Niente — l'effort è un suggerimento a runtime che non tocca la cache", "La richiesta successiva costa un po' di più perché Claude ragiona di più", "La richiesta successiva invalida la cache e rilegge tutti i 20 turni precedenti al prezzo pieno di input", "L'API restituisce 400 perché l'effort non può cambiare a metà conversazione"], answer: 2, explain: "L'effort di primo livello modella il prompt renderizzato, quindi cambiarlo invalida il prompt caching come cambiare modello. Su una cronologia lunga può moltiplicare per 10 la fattura di input del turno successivo. La forma per messaggio (un messaggio role:'system' dietro la beta mid-conversation-output-config-2026-07-01) lo evita sui modelli più recenti."},
  {q: "Sei su Opus 5.5 e ometti del tutto il parametro effort. Quale livello viene eseguito?", options: ["high — il default dell'API su ogni modello", "medium — Opus 5.5 è uno dei modelli con default medium", "low — omettere effort minimizza la spesa", "xhigh — i modelli Opus usano xhigh come default per il coding"], answer: 1, explain: "Opus 5.6, Opus 5.5, Sonnet 5.6 e Haiku 5.5 hanno come default medium; ogni altro modello compatibile con effort ha come default high. Il codice passato da Opus 5 gira quindi un livello più basso di prima, a meno che tu non imposti effort in modo esplicito."},
  {q: "Sei in Claude Code e vuoi che solo il turno SUCCESSIVO ragioni di più senza toccare l'impostazione di effort della sessione. Mossa migliore?", options: ["/effort max, poi /effort auto dopo il turno", "Usare ultrathink per quel solo turno", "Riavviare Claude Code con --effort xhigh", "Impostare CLAUDE_CODE_EFFORT_LEVEL=max in una subshell"], answer: 1, explain: "ultrathink fa esattamente questo — una spinta di ragionamento più profondo per un solo turno che non cambia l'effort della sessione, quindi non invalida la cache nei turni successivi."},
  {q: "Su Opus 4.8 con effort='xhigh', le risposte continuano a troncarsi con stop_reason='max_tokens' dopo un lungo ragionamento. Correzione più probabile?", options: ["Abbassare effort a high", "Alzare max_tokens a 64k o più", "Disattivare il thinking", "Passare a Opus 4.7"], answer: 1, explain: "max_tokens limita insieme ragionamento e testo della risposta. A xhigh, Anthropic raccomanda di partire da max_tokens a 64k. Un limite dimensionato per «la sola risposta» tronca le risposte che comportano un ragionamento interno intenso."},
  {q: "Dove va effort quando crei un agente Claude Managed Agents (l'aggiornamento di luglio 2026)?", options: ["Su ogni sessione a POST /v1/sessions", "Come campo di primo livello su POST /v1/agents", "Dentro l'oggetto model su POST /v1/agents", "Nel messaggio di sistema a metà conversazione"], answer: 2, explain: "L'aggiornamento del 22 luglio 2026 permette di passare 'effort' dentro l'oggetto model alla creazione dell'agente. Le sessioni ereditano l'effort della versione dell'agente fissata — non lo imposti per esecuzione."},
  {q: "Quale cambiamento fa sì che Sonnet 5 'medium' si comporti in modo più simile a Sonnet 4.6 a 'high'?", options: ["Sonnet 5 usa una finestra di contesto più piccola", "La scala di effort è stata spostata tra i due modelli", "Sonnet 5 disattiva l'uso degli strumenti a medium", "medium è stato rinominato su Sonnet 5"], answer: 1, explain: "La guida di Anthropic: Sonnet 5 medium ≈ Sonnet 4.6 high. Non portare i livelli di effort 1:1 nella migrazione."}
]} />

## Fonti e approfondimenti

- [Anthropic — Effort (build-with-claude/effort)](https://platform.claude.com/docs/en/build-with-claude/effort) — riferimento autorevole per i cinque livelli, `output_config.effort` e le raccomandazioni per modello
- [Anthropic — Thinking (build-with-claude/thinking)](https://platform.claude.com/docs/en/build-with-claude/thinking) — come l'effort interagisce con l'adaptive thinking e quando scegliere l'uno o l'altro controllo
- [Note di rilascio della Anthropic Platform — voce del 22 luglio 2026](https://platform.claude.com/docs/en/release-notes/overview) — il rilascio di `effort` su Managed Agents e le modifiche a webhook e seeding delle sessioni uscite lo stesso giorno
- [Prompting Claude Sonnet 5 — calibrare effort e profondità di ragionamento](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5) — lo spostamento della scala di effort di Sonnet 5 e quando ricorrere a xhigh
- [Anthropic — Task budgets](https://platform.claude.com/docs/en/build-with-claude/task-budgets) — budget di token consultivi per interi cicli agentici, un complemento all'effort per le esecuzioni lunghe
- [AILmanac — Extended Thinking & Effort](/docs/api/thinking-and-effort) — l'inquadramento introduttivo che questa pagina presuppone
- [AILmanac — Claude Sonnet 5: la guida sul campo](/docs/models/sonnet-5-field-guide) — la storia di migrazione e ricalibrazione
- [AILmanac — Prompt caching](/docs/api/prompt-caching) — l'economia della cache che rende così costoso il cambio di effort a metà conversazione


## Avanti

- [Erosione del codice: cosa compra davvero un effort più alto nel coding a lungo orizzonte](/docs/frontiers/code-erosion-slopcodebench) — misurato, non presunto: ogni campagna a medium ha battuto ogni campagna a xhigh sul costo per checkpoint superato, e Opus 5.5 a xhigh ha scritto codice più pulito che ha superato meno test
- [Lo strumento advisor: Sonnet lavora, Fable pensa](/docs/api/advisor-tool)

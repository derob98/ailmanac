# Claude Code Review: revisioni delle PR, REVIEW.md e /code-review

> Source: https://derob98.github.io/ailmanac/it/docs/claude-code/code-review · AILmanac (CC BY 4.0) · last verified 2026-12-07

Come Claude revisiona le tue pull request: il servizio gestito Code Review, il comando locale /code-review o ultrareview, come scrivere un REVIEW.md che taglia i nit e viene davvero rispettato, i comandi nei commenti, il blocco del merge da CI e il controllo dei costi.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Scegliere il modo giusto per avere una revisione da Claude: il servizio gestito Code Review, /code-review in locale, ultrareview o la tua CI",
  "Scrivere un REVIEW.md che ricalibra la severità, limita i nit e salta i file generati — e sapere perché può essere ignorato in silenzio",
  "Guidare le revisioni da una pull request con i comandi @claude review nei commenti",
  "Bloccare un merge sui rilievi Important con uno script, senza scambiare \"nessun verdetto\" per \"nessun bug\"",
  "Stimare e limitare il costo delle revisioni automatiche prima di estenderle"
]} />

<VerifyNote lastVerified="2026-12-07" source="https://code.claude.com/docs/en/code-review">
I fatti di questa pagina vengono dalla documentazione ufficiale di Claude Code: [Code Review](https://code.claude.com/docs/en/code-review), [Customize Code Review](https://code.claude.com/docs/en/code-review-customize), [Read and request reviews on a pull request](https://code.claude.com/docs/en/code-review-pull-requests), [Code Review costs and usage](https://code.claude.com/docs/en/code-review-costs), [Review locally with /code-review](https://code.claude.com/docs/en/code-review-local) e il [changelog di Claude Code](https://code.claude.com/docs/en/changelog) (v2.1.334, 1 dicembre 2026). Piani, limiti e flag cambiano spesso: ricontrolla prima di estendere l'uso.
</VerifyNote>

In molti repository gli agenti scrivono ormai gran parte del codice, e il collo di bottiglia si è spostato sulla revisione ([perché conta](/docs/frontiers/the-verification-bottleneck)). Anthropic offre **due revisori diversi** con quasi lo stesso nome, e confonderli è la causa più frequente di "le mie regole vengono ignorate":

- **Code Review** (il servizio gestito) — revisiona le pull request di GitHub sull'infrastruttura di Anthropic e pubblica commenti in linea. Piani Team ed Enterprise; lo attiva un Owner.
- **`/code-review`** (il comando slash) — revisiona il tuo branch nella tua sessione di Claude Code, con qualsiasi piano. `/review` è un alias.

Leggono **file di istruzioni diversi**, si pagano in modo diverso e riportano i risultati in modo diverso. Questa pagina li mette fianco a fianco — insieme a ultrareview e alla tua CI — e poi approfondisce la parte che i team sbagliano: `REVIEW.md`.

## Quale revisore usare?

| Opzione | Parte quando | Gira su | Chi può usarlo | Legge |
|---|---|---|---|---|
| **Code Review** (gestito) | PR aperta o aggiornata (secondo l'impostazione del repo) o un commento `@claude review` | Infrastruttura Anthropic | Organizzazioni Team ed Enterprise su GitHub, dopo che un Owner l'ha attivato | `CLAUDE.md` + `REVIEW.md` |
| **`/code-review`** | Lo digiti (o chiedi a Claude di revisionare) | La tua sessione di Claude Code | Chiunque, con qualsiasi piano | `CLAUDE.md` (vedi la nota su REVIEW.md più sotto) |
| **Ultrareview** (`/code-review ultra`) | Lo avvii da Claude Code | Una sandbox nel cloud | Richiede l'accesso con claude.ai | Il tuo branch rispetto a quello predefinito |
| **Claude nella tua CI** | Gli eventi della tua pipeline | I tuoi runner | Chiunque abbia una chiave API o credenziali cloud | Ciò che passa il tuo workflow |
| **Il tuo revisore** | Tu o Claude invocate un [subagent](/docs/claude-code/subagents) o una [skill](/docs/claude-code/skills) | Ovunque giri Claude Code | Chiunque ne scriva uno | Ciò che gli dai |

Una regola pratica che esce dalla tabella: **usa `/code-review` prima del push e Code Review dopo.** Il comando locale trova i bug quando è ancora economico correggerli nel tuo contesto; il servizio gestito è il controllo condiviso e coerente da cui passa ogni PR.

:::caution[Non disponibile ovunque]
Il servizio gestito non è disponibile per le organizzazioni con Zero Data Retention o configurazione HIPAA, non è coperto dal BAA di Anthropic e non è ancora disponibile con chiavi di cifratura gestite dal cliente. Ultrareview non è disponibile su Amazon Bedrock, sulla Agent Platform di Google Cloud o su Microsoft Foundry: lì `/code-review ultra` ripiega su una revisione locale. Controlla le note ufficiali di disponibilità prima di farci piani sopra.
:::

## Come funziona una revisione gestita

```mermaid
flowchart LR
    PR["Pull request<br/>opened / pushed / @claude review"] --> F["Find<br/>several agents read the diff<br/>+ surrounding code in parallel"]
    F --> V["Verify<br/>candidate findings checked<br/>against the code"]
    V --> R["Rank<br/>deduplicate + sort<br/>by severity"]
    R --> P["Post<br/>inline comments, summary,<br/>'Claude Code Review' check run"]
    RM["REVIEW.md + CLAUDE.md<br/>(from the base/default branch)"] -.-> F
    RM -.-> V
    RM -.-> R
```

Quattro caratteristiche di questa pipeline determinano come conviene usarla:

- **Legge, non esegue.** Una revisione lavora sul diff e sul codice circostante senza compilare né eseguire nulla. La tua suite di test resta ciò che dimostra il comportamento — vedi [CI per codice scritto da agenti](/docs/playbooks/ci-for-agent-written-code).
- **Da sola non blocca.** Il check run si conclude come neutral (o skipped), che per GitHub vale come superato per un check obbligatorio. Se vuoi che i rilievi blocchino il merge, devi farlo tu (vedi [Bloccare il merge da CI](#bloccare-il-merge-da-ci)) o con una policy di Claude Approvals.
- **Il modello non lo scegli tu.** Code Review sceglie i modelli; tu controlli l'accuratezza con il **livello di revisione** — Quick, Standard (predefinito) o Deep — impostato per organizzazione e sovrascrivibile per repository.
- **Durante la revisione l'accesso è in sola lettura.** Non fa push di commit; sulla PR pubblica commenti e il check run e risolve i propri thread precedenti.

### Leggere i rilievi

| Simbolo | Severità | Significato |
|---|---|---|
| 🔴 | Important | Un bug da correggere prima del merge |
| 🟡 | Nit | Un problema minore che vale la pena correggere |
| 🟣 | Pre-existing | Un bug che era già nel codice prima di questa PR |

Per chiudere un rilievo, risolvi il suo thread o fai push di una correzione: la revisione successiva risolve il proprio thread precedente quando ritiene il problema sistemato. Se non sei d'accordo, **rispondi** al commento: la revisione successiva legge le risposte ai rilievi precedenti. Quando torna sempre lo stesso tipo di rilievo sbagliato, è il segnale che conviene aggiungere una regola a `REVIEW.md` invece di discutere a ogni PR.

## REVIEW.md: regola cosa viene segnalato

Due file guidano il revisore gestito:

- **`CLAUDE.md`** — le tue [istruzioni di progetto](/docs/claude-code/claude-md). Una revisione legge il file in radice più i `CLAUDE.md` nelle cartelle superiori di ogni file modificato, e può segnalare le modifiche che li violano.
- **`REVIEW.md`** — istruzioni solo per le revisioni: cosa segnalare, con quale severità, cosa saltare. Markdown libero nella radice del repository. Cambia *cosa* la revisione trova e riporta, non il formato della revisione.

Tieni il contesto generale del progetto in `CLAUDE.md` (lo legge ogni attività, compreso il `/code-review` locale) e le regole solo di revisione in `REVIEW.md`.

### Un REVIEW.md di partenza

Ogni sezione qui sotto risponde a un sintomo elencato nella documentazione ufficiale: cose sbagliate marcate Important, troppi nit, commenti su codice generato o su ciò che la CI controlla già, una regola del team non verificata e rilievi che si rivelano errati.

<PromptCard title="REVIEW.md — base per un servizio backend (adatta i percorsi)">{`# Review instructions

## What Important means here

Important is reserved for findings that would break behavior, leak data,
or block a rollback: incorrect logic, queries not scoped to the caller's
tenant, PII in logs or error messages, migrations that aren't backward
compatible. Style, naming and refactoring suggestions are Nit at most.

## Cap the nits

Report at most five Nits per review.

## Do not report

- Anything CI already enforces: lint, formatting, type errors, spelling
- Generated code under \`src/gen/\`, any \`*.lock\` file, vendored code
- In \`scripts/\`, only report if near-certain and severe

## Always check

- Every new API route has an integration test
- Log lines never include email addresses, user IDs or request bodies

## Evidence bar

Behavior claims need a file:line citation in the source,
not an inference from a function's name.`}</PromptCard>

### Perché il tuo REVIEW.md viene ignorato

È la parte che quasi nessuno documenta bene, ed è l'origine della maggior parte dei "Claude ha ignorato le mie regole".

**1. Viene letto dal branch di base, mai dalla PR.** Code Review legge `REVIEW.md` dal branch di base della pull request o da quello predefinito — mai dalle modifiche della pull request stessa. Una PR che *aggiunge* `REVIEW.md` non viene revisionata con quel file. Prima fai il merge del file. (È anche una proprietà di sicurezza: una PR non può riscrivere le regole con cui viene giudicata.)

**2. Le regole che ammorbidiscono richiedono un branch protetto.** Abbassare la severità di un rilievo, escludere percorsi o categorie di problemi e limitare i nit vale solo quando il file in radice viene letto da un branch predefinito **protetto**. Cosa conta come protezione: sul branch predefinito, una regola classica di branch protection o un ruleset; su qualsiasi altro branch, solo un ruleset. Un ruleset conta se limita gli aggiornamenti, oppure richiede pull request con almeno un'approvazione *e* annulla le approvazioni obsolete a ogni nuovo push (o richiede che l'approvazione arrivi dopo l'ultimo push).

| Configurazione dei branch | Copia letta | File letti |
|---|---|---|
| Branch predefinito protetto; la PR punta lì (o a un branch non protetto) | Branch predefinito | File in radice, suoi include, la maggior parte dei file nelle sottocartelle |
| La PR punta a un altro branch protetto da un ruleset | Quel branch di base | File in radice, suoi include, la maggior parte dei file nelle sottocartelle |
| Branch predefinito non protetto, branch di base senza protezione | Branch predefinito | Solo il file in radice |
| Code Review non riesce a confermare la protezione (es. predefinito non protetto + base con sola regola classica) | **Nessuna** | **Nessuno** |

L'ultima riga è la trappola: con quella configurazione non viene applicato alcun `REVIEW.md`.

**3. Gli include hanno regole rigide.** Puoi dividere le regole in più file e richiamarli con una riga che contiene solo `@file.md`:

```markdown
# Review instructions

Report at most five Nits per review.

@review-security.md
@review-api.md
@.claude/skills/api-review/SKILL.md
```

- I file inclusi devono stare **nella radice del repository**, accanto a `REVIEW.md`: `@docs/rules.md` non viene incluso. L'unica eccezione è una skill, scritta come `.claude/skills/<folder>/SKILL.md`.
- I nomi devono corrispondere esattamente (maiuscole comprese) e non contenere spazi. Un nome che non corrisponde resta testo semplice, e il check run **non** lo segnala come saltato.
- Gli include hanno un solo livello: una riga `@` dentro un file incluso resta testo semplice.
- Al massimo **otto** file inclusi; `REVIEW.md` più i suoi include sotto i **150.000 byte** (un file che supererebbe il limite viene saltato per intero); un file di skill al massimo **30.000 byte**.
- Più di **64** link Markdown a file del repository tra `REVIEW.md` e i suoi include fanno saltare alla revisione l'**intero** `REVIEW.md` in radice (i link http/https/mailto e le ancore `#` non contano).
- Gli include vengono espansi solo su un branch protetto. Su un branch predefinito non protetto, la riga `@` resta testo.

**4. Di una skill inclusa conta solo il corpo.** Code Review non ne legge il frontmatter, non esegue i comandi iniettati con `!`, lascia `$ARGUMENTS` com'è scritto e non accetta esclusioni o limiti ai nit dal testo di una skill: mettili in `REVIEW.md` o in un file accanto.

**5. Alcune sottocartelle vengono saltate.** Su un branch protetto puoi aggiungere un `REVIEW.md` in una sottocartella (per esempio `services/billing/REVIEW.md`) per aggiungere controlli alle modifiche al suo interno. Ma i file dentro o sotto cartelle chiamate come tests, fixtures, examples, `generated`, `vendor`, `node_modules` e simili vengono saltati: metti le regole per quelle nel file in radice. I file di sottocartella che si applicano a una PR devono restare sotto i 150.000 byte in totale.

:::tip[Fai il debug dal check run]
Quando qualcosa di `REVIEW.md` non è stato applicato, apri la scheda **Checks** della PR → **Claude Code Review**. Il check run riporta le righe di include saltate e dice quando le istruzioni non sono state applicate — ma, come detto sopra, non tutti i casi silenziosi compaiono lì.
:::

## Guidare le revisioni dalla pull request

Pubblica questi comandi come **nuovo commento principale sulla PR**, con il comando da solo sulla prima riga (può seguire altro testo). I commenti in linea sul diff, i corpi delle review e i commenti modificati non contano; ti serve il permesso write, maintain o admin; i commenti dei bot vengono ignorati; la PR deve essere aperta.

<PromptCard title="Comandi nei commenti">{`@claude review          # one review now
@claude review always   # review now + review every future push on this PR
@claude review stop     # end the push subscription (also: off, pause)`}</PromptCard>

Le draft e le PR da fork vengono saltate dalle revisioni automatiche: richiedile con un commento. Un `always` o `stop` scritto male viene letto come un semplice `@claude review`. E in un repository impostato su **After every push**, `stop` non ferma le revisioni sui push; convertire la PR in draft sì.

Dopo un push che non cambia quali righe la PR aggiunge e rimuove (un commit vuoto, un merge pulito della base, un rebase pulito), Code Review può conservare il risultato precedente invece di rifare la revisione. In quel caso il check run riporta **"Code review skipped — no new changes"** oppure **"Code review not repeated — earlier findings still open"**. Commenta `@claude review` o clicca **Re-run** per forzare una nuova revisione.

## Bloccare il merge da CI

Poiché il check run è neutral, bloccare un merge sui rilievi Important tocca a te. Il testo Details del check run termina con una riga leggibile da una macchina:

```text
<!-- bughunter-severity: {"nit":1,"normal":2,"pre_existing":0} -->
```

`normal` è il numero di rilievi **Important**. Uno script di blocco, nell'ordine prescritto dalla documentazione:

```bash
# CHECK_RUN_ID = id of the "Claude Code Review" run on the PR head commit:
#   gh api repos/OWNER/REPO/commits/<sha>/check-runs --jq '.check_runs[] | {id, name}'
TITLE=$(gh api repos/OWNER/REPO/check-runs/$CHECK_RUN_ID --jq .output.title)

case "$TITLE" in
  "Code review not repeated"*) echo "Earlier Important findings still open"; exit 1 ;;
  *"no new changes")           echo "No open Important findings";        exit 0 ;;
esac

IMPORTANT=$(gh api repos/OWNER/REPO/check-runs/$CHECK_RUN_ID --jq '
  (.output.text | split("\n") | last
    | scan("^<!-- bughunter-severity: (.*) -->$")[0] | fromjson)?
  // error("no severity line") | .normal') || { echo "No verdict"; exit 1; }

[ "$IMPORTANT" -eq 0 ] || { echo "$IMPORTANT Important finding(s)"; exit 1; }
```

Due dettagli sono decisivi:

- **Analizza solo l'ultima riga.** Le righe sopra possono contenere nomi di file della PR: testo controllato da un attaccante se la PR viene da un contributore non fidato.
- **Una riga mancante significa "nessun verdetto", non "zero rilievi".** Trattala come un fallimento (o come controllo manuale), mai come un superamento.

I conteggi includono i rilievi di revisioni precedenti i cui thread sono ancora aperti: è risolvendo o correggendo i thread che il blocco si libera.

## /code-review in locale in 60 secondi

<PromptCard title="/code-review — i comandi da ricordare">{`/code-review                      # your branch + uncommitted changes
/code-review main...my-feature    # one branch against another
/code-review 1234                 # a pull request by number
/code-review src/auth             # a path
/code-review low                  # fewer, higher-confidence findings
/code-review --fix                # apply findings to the working tree
/code-review --comment 1234       # post findings as inline PR comments
/code-review ultra --fix          # deeper cloud review, then apply fixes`}</PromptCard>

- In una sessione da terminale gira come **subagent in background** con un proprio contesto, quindi non riempie la tua conversazione.
- **Il livello di impegno resta memorizzato:** se non indichi un livello, riusa l'ultimo digitato (`low` = meno rilievi, più sicuri; `medium`–`max` allargano la copertura). `ultra` non usa né aggiorna quella memoria.
- **`--fix` e rewind:** le modifiche di `--fix` fatte da una revisione in background avvengono fuori dai [checkpoint](/docs/claude-code/checkpoints-and-rewind) della tua sessione, quindi `/rewind` non le annulla: usa git. Fai commit prima di eseguirlo.
- **Impedisci a Claude di lanciarlo di propria iniziativa** lasciandolo digitabile: imposta `"skillOverrides": { "code-review": "user-invocable-only" }` in un file di impostazioni.

:::note[REVIEW.md e il comando locale: le fonti non concordano]
La [pagina ufficiale di `/code-review`](https://code.claude.com/docs/en/code-review-local) dice che il comando locale segue il tuo `CLAUDE.md` e **non legge `REVIEW.md`**. Il [changelog della v2.1.334](https://code.claude.com/docs/en/changelog) (1 dicembre 2026) dice che ha "aggiunto il supporto ai REVIEW.md a livello di cartella in `/code-review`: anche le revisioni locali seguono i file REVIEW.md nelle cartelle sopra una modifica committata". Finché la documentazione non si aggiorna, metti in `CLAUDE.md` tutto ciò che deve essere applicato da **entrambi** i revisori e verifica il comportamento locale sulla tua versione (`claude --version`).
:::

## Tenere prevedibile il conto

Il servizio gestito **non ha un prezzo fisso per revisione**: si paga a consumo di token tramite crediti d'uso, separati dall'utilizzo incluso nel piano, e l'addebito va all'organizzazione. Il costo per revisione cresce con il livello di revisione, la dimensione della modifica, la complessità del codice circostante e il numero di problemi candidati da verificare. Il numero di revisioni dipende dall'impostazione **Review runs** di ogni repository — e un repository appena aggiunto parte su **After every push**, l'opzione più costosa.

<Steps items={[
  {title: "Imposta prima un limite di spesa", body: "Su claude.ai/admin-settings/usage imposta un limite mensile per il servizio Claude Code Review. Le revisioni vengono saltate (con un commento sulla PR che ne indica il motivo) quando si esaurisce quel limite, il limite dell'organizzazione o il credito — o quando il residuo è inferiore al costo previsto di una revisione."},
  {title: "Fai un pilota su pochi repository rappresentativi", body: "Attiva Code Review con Review runs su \"Once after PR creation\" o \"Manual (@claude review)\", non sul predefinito After every push."},
  {title: "Leggi la media reale", body: "Dopo alcune revisioni, apri Organization settings → Claude Ship, clicca Edit sulla riga di ogni repository e leggi il costo medio per revisione."},
  {title: "Fai i conti", body: "Costo medio × PR aperte al mese. Se prevedi di usare After every push, moltiplica ancora per il numero tipico di push per PR."},
  {title: "Regola prima di scalare", body: "Usa Quick per i repository di routine e Deep solo per quelli critici; usa @claude review always per abilitare le revisioni sui push di singole PR ad alto rischio invece che di un intero repository."}
]} />

Segui l'attività su `claude.ai/analytics/code-review`. I costi per repository mostrati lì sono stimati a prezzo di listino e coprono solo le revisioni pubblicate: la fonte di verità è la fattura di Anthropic.

## Errori comuni

- **Aggiungere `REVIEW.md` nella stessa PR che deve governare.** Viene letto dal branch di base: fai prima il merge.
- **Lasciare non protetto il branch predefinito** e chiedersi perché limiti ai nit ed esclusioni non funzionano.
- **Scrivere `@docs/review-rules.md` in `REVIEW.md`.** Vengono inclusi solo i file in radice (e `.claude/skills/<folder>/SKILL.md`).
- **Leggere un check verde come "nessun bug".** Il check è neutral per scelta progettuale; una revisione senza rilievi non significa che il codice sia corretto o sicuro.
- **Estendere After every push** senza un pilota né un limite di spesa.
- **Eseguire `/code-review --fix` su lavoro non committato** aspettandosi che `/rewind` lo annulli.

<Quiz questions={[
  {q: "La tua PR aggiunge un REVIEW.md che limita i nit a tre. La stessa PR riceve 11 nit. Perché?", options: ["REVIEW.md supporta solo limiti da cinque in su", "Code Review legge REVIEW.md dal branch di base o predefinito, mai dalle modifiche della PR", "I limiti ai nit vanno in CLAUDE.md", "Il livello di revisione era impostato su Deep"], answer: 1, explain: "REVIEW.md viene letto dal branch di base o predefinito. Prima fai il merge — e proteggi quel branch, perché i limiti ai nit valgono solo da un branch protetto."},
  {q: "Il tuo script di blocco in CI non trova la riga bughunter-severity nel check run. Cosa deve fare?", options: ["Passare: nessuna riga significa zero rilievi", "Trattarlo come nessun verdetto e fallire o chiedere un controllo manuale", "Rianalizzare tutto il testo Details cercando la parola Important", "Approvare la PR in automatico"], answer: 1, explain: "La documentazione dice che una riga mancante è nessun verdetto, non zero rilievi. E va analizzata solo l'ultima riga, perché quelle sopra possono contenere nomi di file della PR."},
  {q: "Vuoi che Claude revisioni ogni PR, con il piano Pro e senza configurazione da amministratore. Quale opzione fa al caso tuo?", options: ["Il servizio gestito Code Review", "/code-review in locale, eseguito prima del push", "Code Review con Review runs su Manual", "Con Pro non c'è nessuna opzione"], answer: 1, explain: "Il servizio gestito è per organizzazioni Team ed Enterprise e richiede un Owner per l'attivazione. /code-review funziona con qualsiasi piano nella tua sessione di Claude Code."}
]} />

<Callout type="takeaways" items={[
  "Due revisori, due file di regole: il servizio gestito legge CLAUDE.md + REVIEW.md; il /code-review locale è documentato come lettore di CLAUDE.md — metti lì le regole condivise",
  "REVIEW.md viene dal branch di base e le sue regole che ammorbidiscono richiedono la protezione del branch: fai il merge, poi proteggi il branch",
  "Il check run da solo non blocca mai: blocca il merge sul conteggio 'normal' dell'ultima riga e tratta una riga mancante come nessun verdetto",
  "Fai un pilota con limite di spesa e 'Once after PR creation' prima di scalare: i nuovi repository partono su After every push"
]} />

## Prossimo

- [CI per codice scritto da agenti](/docs/playbooks/ci-for-agent-written-code) — i test e i controlli che un revisore che si limita a leggere il codice non può sostituire
- [Open Code Review: il revisore IA ibrido](/docs/models/open-code-review-hybrid-ai-reviewer) — un revisore basato su un altro modello, che non condivide il contesto dell'autore
- [CLAUDE.md](/docs/claude-code/claude-md) — scrivi le regole di progetto che entrambi i revisori seguono

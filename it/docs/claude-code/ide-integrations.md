# Integrazioni IDE

> Source: https://derob98.github.io/ailmanac/it/docs/claude-code/ide-integrations · AILmanac (CC BY 4.0) · last verified 2026-07-16

Estensioni per VS Code e JetBrains, diff inline e impostazioni condivise.

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Cosa aggiunge l'integrazione con l'editor rispetto al terminale: diff inline e contesto dell'editor",
  "Quali editor sono supportati e da dove installare",
  "Perché CLAUDE.md, permessi, hook e impostazioni restano invariati",
  "Quando scegliere l'IDE e quando la CLI è più adatta"
]} />

<VerifyNote lastVerified="2026-07-16" source="https://code.claude.com/docs/en/vs-code">
Gli IDE supportati e i passaggi di configurazione cambiano: verifica nella documentazione ufficiale dell'integrazione IDE.
</VerifyNote>

Non devi vivere per forza nel terminale. Claude Code si integra con il tuo editor, così rivedi le modifiche **come diff, proprio dove scrivi il codice**.

## Cosa ottieni

- **Diff inline.** Le modifiche proposte compaiono come diff rivedibile nell'editor, non solo come testo in un terminale.
- **Contesto dell'editor.** I file aperti, la selezione e il progetto sono disponibili a Claude.
- **Lo stesso cervello.** È lo stesso Claude Code: [CLAUDE.md](/docs/claude-code/claude-md), [permessi](/docs/claude-code/permissions), [hook](/docs/claude-code/hooks) e [impostazioni](/docs/claude-code/settings) valgono allo stesso modo in CLI e IDE. Configuri una volta, usi ovunque.

## Editor supportati

- **VS Code** (e gli editor basati su VS Code) tramite l'estensione.
- **IDE JetBrains** (IntelliJ IDEA, PyCharm, WebStorm, PhpStorm, GoLand, Android Studio) tramite il [plugin](https://code.claude.com/docs/en/jetbrains).

Installa dal marketplace dell'editor e autenticati; per i passaggi aggiornati consulta la [documentazione ufficiale](https://code.claude.com/docs/en/vs-code).

<Steps items={[
  {title: "Installa dal marketplace del tuo editor", body: "VS Code (e gli editor basati su VS Code) usano l'estensione; gli IDE JetBrains usano il plugin."},
  {title: "Autenticati", body: "Accedi quando richiesto: la documentazione ufficiale elenca i passaggi aggiornati per ogni editor."},
  {title: "Rivedi le modifiche come diff", body: "Le modifiche proposte ora compaiono come diff rivedibili nell'editor, con i file aperti e la selezione disponibili a Claude come contesto."}
]} />

## CLI o IDE: quale scegliere?

Sono lo stesso strumento; scegli in base a preferenze e compito:

| Preferisci l'IDE quando… | Preferisci la CLI quando… |
|---|---|
| Vuoi rivedere i diff visivamente | Fai scripting o lavori in modalità [headless](/docs/claude-code/headless-and-agent-sdk) |
| Stai già programmando nell'editor | Sei su un server / SSH |
| Ti piace avere il contesto dell'editor integrato | Vuoi il massimo controllo e le pipe |

:::tip[Le impostazioni sono condivise]
Poiché CLI e IDE leggono la stessa configurazione, imposta una volta [CLAUDE.md](/docs/claude-code/claude-md) e [permessi](/docs/claude-code/permissions) e ti seguiranno dall'una all'altro.
:::

<Quiz questions={[
  {q: "Hai configurato permessi e un CLAUDE.md nella CLI. Cosa succede quando apri l'estensione IDE?", options: ["Devi configurarli di nuovo nell'IDE", "Valgono allo stesso modo: CLI e IDE leggono la stessa configurazione", "Solo CLAUDE.md viene mantenuto", "L'IDE ignora gli hook"], answer: 1, explain: "È lo stesso Claude Code: CLAUDE.md, permessi, hook e impostazioni valgono allo stesso modo in CLI e IDE."},
  {q: "Lavori su un server remoto via SSH e vuoi passare l'output a uno script con una pipe. Cosa è più adatto?", options: ["L'estensione IDE", "La CLI", "Nessuno dei due: Claude Code non funziona via SSH"], answer: 1, explain: "Preferisci la CLI su un server o via SSH, per scripting/uso headless e quando vuoi pipe e il massimo controllo."}
]} />

<Callout type="takeaways" items={[
  "L'integrazione IDE è lo stesso Claude Code, con in più diff inline e contesto dell'editor",
  "VS Code (e gli editor basati su VS Code) tramite l'estensione; gli IDE JetBrains tramite il plugin",
  "Configura una volta: CLAUDE.md, permessi, hook e impostazioni ti seguono tra CLI e IDE",
  "Scegli l'IDE per la revisione visiva dei diff, la CLI per lavoro headless, SSH e script"
]} />

## Prossimi passi

- [CLAUDE.md e file di memoria](/docs/claude-code/claude-md)
- [Plan Mode](/docs/claude-code/plan-mode)
- [settings.json](/docs/claude-code/settings)

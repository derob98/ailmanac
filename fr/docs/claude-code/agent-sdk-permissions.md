# Permissions de l'Agent SDK : l'ordre en six étapes

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-code/agent-sdk-permissions · AILmanac (CC BY 4.0) · last verified 2026-10-21

Tout bug de permission dans un agent sans interface est un bug d'ordre. Les six étapes que l'Agent SDK évalue — lesquelles ne peuvent que refuser, lesquelles ne peuvent qu'autoriser, et les cinq façons dont allowedTools ne fait silencieusement rien.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Les six étapes que l'Agent SDK parcourt pour chaque appel d'outil, dans l'ordre",
  "Quelles étapes ne peuvent que refuser, lesquelles ne peuvent qu'approuver, et lesquelles peuvent faire les deux — le modèle mental qui rend le reste évident",
  "Pourquoi un outil approuvé tôt n'atteint jamais votre callback canUseTool, et quoi utiliser à la place quand une vérification doit s'exécuter à chaque appel",
  "Les cinq configurations où allowedTools ressemble à un verrou et n'en est pas un",
  "En quoi les règles de refus diffèrent selon que vous nommez un outil ou que vous délimitez un motif à l'intérieur",
  "Ce qu'hérite un sous-agent — et l'unique mode qu'il refuse d'hériter",
  "Le coupe-circuit qu'aucune règle, aucun mode ni aucun hook ne peut contourner"
]} />

La plupart des gens configurent les permissions d'un agent comme ils configureraient un pare-feu : écrire les règles, supposer que la plus spécifique l'emporte. L'Agent SDK de Claude ne fonctionne pas ainsi. Il parcourt un **pipeline fixe en six étapes** pour chaque appel d'outil, et chaque étape a un *pouvoir* différent — certaines ne peuvent que bloquer, d'autres ne peuvent qu'approuver, et seulement deux peuvent faire l'un ou l'autre.

Si vous vous trompez d'ordre, vous livrez un agent qui a l'air verrouillé et ne l'est pas. C'est la classe de bug la plus courante dans un harnais, et ce n'est presque jamais une faute de frappe dans une règle.

<VerifyNote lastVerified="2026-10-21" source="https://code.claude.com/docs/en/agent-sdk/permissions">
L'ordre d'évaluation, le comportement des modes et les conditions de version ci-dessous proviennent de la référence des permissions de l'Agent SDK d'Anthropic et de la référence des modes de permission. Les surfaces de permission changent souvent et plusieurs comportements dépendent de versions précises de Claude Code (indiquées en ligne) — revérifiez les deux pages avant de vous appuyer sur une exception.
</VerifyNote>

## Les six étapes

<Steps items={[
  {title: "Hooks", body: <>Votre hook <code>PreToolUse</code> s'exécute <strong>en premier</strong>, avant tout autre contrôle. Un refus de hook est définitif — il bloque l'appel même en mode <code>bypassPermissions</code>. Un <code>allow</code> de hook, en revanche, n'est <em>pas</em> définitif : les étapes 2 et 3 s'exécutent encore.</>},
  {title: "Règles de refus", body: <>Issues de <code>disallowedTools</code> et de <code>settings.json</code>. Une correspondance bloque l'appel dans tous les modes, <code>bypassPermissions</code> compris.</>},
  {title: "Règles de demande", body: <>Issues de <code>settings.json</code>. Une correspondance n'approuve ni ne bloque — elle <em>aiguille</em> l'appel vers l'étape 6, votre callback, même en mode <code>bypassPermissions</code>.</>},
  {title: "Mode de permission", body: <>Le mode actif a ici son mot à dire. <code>bypassPermissions</code> approuve ce qui lui parvient ; <code>acceptEdits</code> approuve les opérations sur fichiers dans le périmètre ; <code>plan</code> force les outils de modification de fichiers et d'écriture shell vers votre callback quelles que soient les règles d'autorisation. Les autres modes laissent passer.</>},
  {title: "Règles d'autorisation", body: <>Issues de <code>allowedTools</code> et de <code>settings.json</code>. Une correspondance approuve l'appel. Les appels que l'outil approuve de lui-même se résolvent aussi ici, sans règle nécessaire — une lecture de fichier dans vos répertoires de travail, une commande Bash en lecture seule.</>},
  {title: "canUseTool", body: <>Tout ce qui reste non résolu arrive à votre callback pour décision. En mode <code>dontAsk</code>, cette étape est ignorée et l'appel est <strong>refusé</strong>.</>}
]} />

```mermaid
flowchart TB
  R[Tool call requested] --> H{"1. Hooks"}
  H -- deny --> X[Blocked]
  H -- allow / pass --> D{"2. Deny rules"}
  D -- match --> X
  D -- no match --> A{"3. Ask rules"}
  A -- match --> C
  A -- no match --> M{"4. Permission mode"}
  M -- bypass / acceptEdits --> E[Execute]
  M -- plan, writes --> C
  M -- fall through --> L{"5. Allow rules"}
  L -- match --> E
  L -- no match --> C{"6. canUseTool"}
  C -- approve --> E
  C -- deny / dontAsk --> X
```

## Le modèle qui donne du sens à tout

Oubliez la priorité. Demandez-vous plutôt : *qu'est-ce que cette étape a le droit de faire ?*

| Étape | Peut refuser | Peut approuver | Peut aiguiller vers votre callback |
|---|---|---|---|
| **1. Hooks** | Oui — définitif, survit à `bypassPermissions` | Oui, mais les étapes 2–3 s'exécutent encore | — |
| **2. Règles de refus** | Oui — définitif, survit à `bypassPermissions` | Non | — |
| **3. Règles de demande** | Non | Non | Oui — survit à `bypassPermissions` |
| **4. Mode de permission** | Non | Oui (`bypassPermissions`, `acceptEdits`) | Oui (`plan`, pour les écritures) |
| **5. Règles d'autorisation** | Non | Oui | Non |
| **6. canUseTool** | Oui | Oui | — |

Trois conséquences découlent directement de ce tableau, et elles expliquent presque toutes les surprises :

- **Le refus l'emporte sur tout.** Les règles de refus et les refus de hook sont en amont du mode : aucun mode ne les déverrouille. C'est le seul mécanisme sur lequel vous pouvez compter pour *retirer* une capacité.
- **L'autorisation n'emporte rien.** Les règles d'autorisation sont à l'étape 5, *en dessous* du mode. Elles ne peuvent pas restreindre un mode permissif — elles ne font que pré-approuver un travail qui aurait sinon déclenché une demande.
- **Votre callback est le dernier recours, pas la porte.** Il ne s'exécute que sur les appels que rien en amont n'a résolus. Chaque vérification que vous y placez est ignorée pour tout ce qui a été approuvé plus tôt.

<Callout type="warning">
Si vous écrivez des contrôles de sécurité dans `canUseTool`, vous les avez placés au mauvais endroit. Un appel approuvé par une règle d'autorisation, par `acceptEdits` ou par `bypassPermissions` n'atteint jamais le callback — votre contrôle n'échoue pas, il ne s'exécute simplement pas. Les contrôles qui doivent s'appliquer à **chaque** appel relèvent d'un hook `PreToolUse`, qui s'exécute à l'étape 1 et dont le refus survit même à `bypassPermissions`.
</Callout>

## Cinq façons dont `allowedTools` n'est pas un verrou

`allowedTools` se lit comme une liste d'autorisation. C'est une **liste de pré-approbation**. Tout ce que vous n'y mettez pas reste disponible pour Claude ; cela passe simplement au mode, puis à votre callback. Cinq pièges précis :

### 1. Il ne contraint pas `bypassPermissions`

C'est le plus important. Les outils non listés ne correspondent à aucune règle d'autorisation, ils passent donc à l'étape 4 — où `bypassPermissions` les approuve.

<PromptCard title="A l'air verrouillé. Approuve Bash, Write et Edit.">{`// WRONG — bypassPermissions approves everything unlisted
const options = {
  allowedTools: ["Read"],
  permissionMode: "bypassPermissions"
};`}</PromptCard>

Si vous avez besoin de `bypassPermissions` mais voulez retirer certains outils, le seul levier qui fonctionne est `disallowedTools` — il atterrit à l'étape 2, en amont du mode.

### 2. `dontAsk` est le mode qui rend une liste d'autorisation exacte

Pour obtenir « ces outils et rien d'autre », associez la pré-approbation à un mode qui refuse au lieu de demander.

<PromptCard title="Un agent en lecture seule, pour de vrai">{`const options = {
  allowedTools: ["Read", "Glob", "Grep"],
  permissionMode: "dontAsk"
};`}</PromptCard>

Les outils listés s'exécutent. Tout le reste qui aurait déclenché une demande est refusé, et `canUseTool` n'est jamais appelé. Notez ce qui s'exécute encore sans être listé : les commandes Bash en lecture seule, les lectures de fichiers dans vos répertoires de travail, et des outils comme `Agent` qui ne demandent pas avant de s'exécuter. Pour en retirer un de la requête, ajoutez son nom nu à `disallowedTools`.

### 3. Un nom nu approuve l'outil *entier*

La couverture dépend de la forme de l'entrée, et la différence est grande :

| Entrée | Ce qu'elle pré-approuve |
|---|---|
| `"Read"` | Chaque appel `Read` (sauf les lectures depuis des chemins réseau) |
| `"Bash(npm test *)"` | Seulement les appels `Bash` correspondants. Les autres appels `Bash` passent encore à votre callback |

Tout se joue dans la délimitation. `"Bash"` dans une liste d'autorisation est une posture de sécurité différente de `"Bash(npm test *)"`, et le système de types ne vous le dira pas.

### 4. Les globs non ancrés sont ignorés silencieusement

Les règles d'autorisation n'acceptent des globs de noms d'outils **qu'**après un préfixe littéral `mcp__<server>__`, et le segment du serveur ne doit contenir aucun glob.

| Entrée | Effet |
|---|---|
| `"mcp__puppeteer__*"` | Fonctionne — tous les outils du serveur `puppeteer` |
| `"mcp__github__get_*"` | Fonctionne — les outils `get_` de ce serveur |
| `"*"` ou `"mcp__*"` | **Ignoré.** Ne pré-approuve rien |

La dernière ligne échoue dans le sens discret — vous obtenez plus de demandes, pas moins de permissions — mais si vous l'avez écrite en attendant une approbation générale, vous y passerez un après-midi.

### 5. TypeScript vous avertit, sur un canal que vous n'écoutez pas

Si vous passez un callback `canUseTool` dans une configuration où le SDK sait qu'il sera masqué, il émet un avertissement de processus Node unique avec le code `CLAUDE_SDK_CAN_USE_TOOL_SHADOWED`. Deux configurations le déclenchent : `permissionMode: "bypassPermissions"`, et chaque entrée **nue** de `allowedTools` comme `"Read"`.

<PromptCard title="Faire remonter l'avertissement de masquage dans vos propres journaux">{`process.on("warning", (w) => {
  if (w.code === "CLAUDE_SDK_CAN_USE_TOOL_SHADOWED") {
    console.error("[harness] canUseTool will be skipped:", w.message);
  }
});`}</PromptCard>

Les entrées délimitées comme `Bash(ls *)` et le mode `acceptEdits` ne le déclenchent pas, et les règles d'autorisation venant des fichiers de réglages sont invisibles pour la vérification — une exécution sans avertissement ne prouve donc pas que votre callback est atteignable.

## Règles de refus : nommer un outil ou délimiter à l'intérieur

Les entrées de refus se comportent différemment selon leur forme, et la différence tient à *ce que Claude peut voir*, pas seulement à ce qu'il peut faire.

| Entrée | Effet |
|---|---|
| `disallowedTools: ["Bash"]` | La définition de l'outil `Bash` est **retirée de la requête**. Claude ne voit jamais l'outil et ne peut pas le tenter |
| `disallowedTools: ["Bash(rm *)"]` | `Bash` reste disponible. Les appels correspondant à `rm *` *tel qu'écrit* sont refusés dans tous les modes. Les autres appels `Bash` — y compris `/bin/rm` — passent |
| `disallowedTools: ["*"]` | Toutes les définitions d'outils sont retirées. Les globs de noms d'outils **sont** pris en charge dans les règles de refus : `"mcp__*"` correspond à tous les outils MCP de tous les serveurs |

Deux choses à retenir. D'abord, la forme nue est strictement plus forte : retirer l'outil du contexte vaut mieux que refuser ses appels, car un outil que Claude ne voit pas ne génère ni tentative échouée ni nouvelle tentative par un autre chemin. Ensuite, `Bash(rm *)` correspond à **la chaîne telle qu'écrite** — la brèche `/bin/rm` n'est pas un bug, c'est la portée documentée d'une règle textuelle. Considérez les refus Bash délimités comme des garde-fous contre l'évident, jamais comme une frontière de sécurité.

### Règles de chemin : quatre ancrages et une lettre morte

Les règles `Read` et `Edit` délimitées acceptent un motif de chemin, et deux détails piègent tout le monde :

- **`Edit(path)` régit tous les outils intégrés qui écrivent des fichiers** — y compris `Write` et `NotebookEdit`. Une règle `Write(path)` n'est **jamais appliquée** par les contrôles de permission de fichiers. Si vous avez écrit `Write(//secrets/**)`, vous n'avez rien écrit.
- **Une double barre oblique désigne le système de fichiers.** `Edit(//secrets/**)` bloque les écritures n'importe où sous `/secrets` sur le disque. Une seule barre oblique initiale ancre plutôt à la *source* de la règle — pour une règle passée via `allowedTools` ou `disallowedTools`, c'est le répertoire de travail de la session ; `Edit(/secrets/**)` ne protège donc **pas** `/secrets` sur le disque.

<PromptCard title="Bloquer les écritures vers un vrai chemin du système de fichiers">{`// // = absolute filesystem path. One slash anchors at the rule's source.
const options = {
  disallowedTools: ["Edit(//etc/**)", "Edit(//secrets/**)", "Read(//secrets/**)"]
};`}</PromptCard>

## Les modes, et ce que chacun apporte vraiment

<Flashcards cards={[
  {front: "default", back: "Aucune approbation automatique par le mode. Les appels nécessitant une approbation et ne correspondant à aucune règle d'autorisation vont à canUseTool. Depuis Claude Code v2.1.302, c'est là que démarre votre application sauf si vous définissez un mode ou si un fichier de réglages fournit permissions.defaultMode."},
  {front: "dontAsk", back: "Tout appel qui déclencherait une demande est refusé — canUseTool n'est jamais appelé. Les outils pré-approuvés et les appels sans approbation requise s'exécutent encore. Le mode qui transforme une liste de pré-approbation en liste d'autorisation exacte."},
  {front: "acceptEdits", back: "Approuve automatiquement les modifications de fichiers plus mkdir, touch, rm, rmdir, mv, cp, sed — mais seulement dans le répertoire de travail ou additionalDirectories. Le Bash hors système de fichiers exige toujours les permissions normales."},
  {front: "plan", back: "Les outils en lecture seule se comportent comme en default. Les modifications de fichiers ne sont jamais approuvées automatiquement — ni par une règle d'autorisation, ni par un allow de PreToolUse. Elles atteignent canUseTool. Depuis la v2.1.212, les commandes shell qui modifient des fichiers aussi."},
  {front: "bypassPermissions", back: "Approuve ce qui atteint l'étape 4. Les hooks, règles de refus et règles de demande s'exécutent encore en amont. Sous Linux et macOS, il refuse de démarrer en root ou sous sudo hors d'un bac à sable reconnu."},
  {front: "auto", back: "Un modèle classifieur examine des actions comme les commandes shell et les requêtes réseau et autorise ou bloque chacune. Exige un modèle pris en charge ; passer à un modèle non pris en charge ramène la session en mode default."}
]} />

Deux comportements à bien fixer parce qu'ils mordent en production :

**Le mode `auto` se dégrade presque silencieusement.** Si vous passez via `setModel()` ou `applyFlagSettings()` à un modèle que `auto` ne prend pas en charge, la session passe en mode `default`. Vous recevez un message `system` de sous-type `status` avec `permissionMode: "default"` — typé `SDKStatusMessage` en TypeScript — et dès lors les appels atteignent votre callback. Revenir au modèle précédent ne rétablit **pas** `auto` ; vous devez rappeler `setPermissionMode("auto")`. (v2.1.299 ou ultérieure.)

**Les sous-agents héritent, avec un refus.** Un sous-agent s'exécute dans le mode de permission du parent, sauf si vous définissez `permissionMode` sur son `AgentDefinition` *et* que le parent est en `default`, `dontAsk` ou `plan`. Même alors, Claude Code n'applique jamais une valeur `"bypassPermissions"` provenant d'un `AgentDefinition` — un sous-agent ne s'exécute en `bypassPermissions` que si la session parente l'est elle-même (v2.1.267+). Cette exception existe parce que les sous-agents ont souvent des prompts système différents et un comportement plus lâche que votre agent principal ; hériter du contournement donnerait un accès système autonome total à la partie la moins supervisée de votre harnais. Voir [Subagents](/docs/claude-code/subagents).

## Le coupe-circuit que rien ne contourne

Les suppressions `rm` et `rmdir` ciblant un **chemin critique** ne sont jamais approuvées par une règle d'autorisation ni par un hook `PreToolUse` renvoyant `allow`. Les chemins critiques sont la racine du système de fichiers, tout enfant direct de la racine (`/usr`, `/etc`, `/data`), votre répertoire personnel, les racines de lecteurs Windows et leurs répertoires de premier niveau, ainsi que votre répertoire de travail et ses parents. Une règle de refus correspondante bloque toujours la commande purement et simplement ; le point est qu'aucun chemin d'*approbation* ne peut la débloquer.

Ce qui se passe à la place dépend du mode :

| Mode | Résultat pour une suppression de chemin critique |
|---|---|
| `default`, `acceptEdits`, `bypassPermissions` | Demande une approbation |
| `auto` | Demande dans le terminal, avec une limite de temps. **Ailleurs — y compris dans toute session de l'Agent SDK — la refuse** |
| `dontAsk` | La refuse |

La ligne du milieu est celle qui compte pour un harnais : une session de l'Agent SDK en mode `auto` refuse les suppressions de chemins critiques **sans appeler votre callback**, et dit à Claude de signaler ce qu'il voulait supprimer à la place. Si votre agent se met soudain à raconter des suppressions qu'il n'a pas effectuées, c'est pour cela — pas à cause d'une régression du modèle.

Le contrôle va aussi à l'intérieur des constructions où une variable non définie se développerait en suppression de la racine : `rm -rf "$DIR"/*`, `rm -rf "$1"/*` sans rien qui lie `$1`, `D=$(pwd); rm -rf "$D"`, et les suppressions imbriquées dans des sous-shells, des substitutions de commandes ou des scripts `bash -c`. La correction documentée consiste à protéger l'expansion pour que le shell échoue sur une valeur vide plutôt que de supprimer la racine.

<PromptCard title="Faire passer une suppression par glob le contrôle de chemin critique">{`# Flagged: expands to a removal from / when DIR is unset
rm -rf "$DIR"/*

# Passes: :? makes the shell exit with an error instead
rm -rf "\${DIR:?}"/*`}</PromptCard>

## Autres choses qu'aucun mode n'approuve automatiquement

Au-delà des suppressions de chemins critiques, celles-ci échappent toujours à un mode permissif — elles atteignent votre callback dans la plupart des modes, et sont **refusées** en `dontAsk` parce que ce mode ne demande jamais :

- Les outils couverts par une **règle de demande** explicite
- **`AskUserQuestion`**, et les outils MCP dont le serveur définit `_meta["anthropic/requiresUserInteraction"]` (v2.1.199+)
- **Les outils de connecteurs que votre organisation a réglés sur `ask`** — le callback reçoit la raison `Your organization requires approval for this tool`
- Les lectures depuis des **chemins réseau**, qu'aucune règle d'autorisation n'approuve

« J'ai défini `bypassPermissions`, pourquoi me demande-t-on encore ? » a donc quatre réponses avant de songer à un rapport de bug. Et dans le SDK TypeScript il existe un cinquième levier : `permissionPrompts: "none"` (v2.1.259+) empêche complètement l'appel de votre callback à l'étape 6 — un hook `PermissionRequest` a encore sa chance, et s'il renonce à décider, l'appel est refusé.

## Deux recettes

### Un garde-fou qui s'exécute vraiment à chaque appel

Quand un contrôle doit être inconditionnel — journal d'audit, détecteur de chemins secrets, plafond de coût — placez-le à l'étape 1.

Un hook `PreToolUse` a deux façons de bloquer, et les deux sont disponibles pour un hook de commande que vous pouvez aussi exécuter hors du SDK : le **code de sortie 2**, où ce que vous écrivez sur stderr devient la raison que Claude voit, ou du **JSON sur stdout** avec un `permissionDecision` valant `"deny"` plus un `permissionDecisionReason`.

<PromptCard title="Hook PreToolUse : le seul garde-fou inconditionnel">{`# Runs before deny rules, ask rules, the mode, and allow rules.
# A deny here survives bypassPermissions.
# Wire it to hooks.PreToolUse in settings.json, or pass it in the SDK's hooks option.
jq -e '.tool_input | tostring | test("AKIA|BEGIN PRIVATE KEY|ghp_")' >/dev/null \\
  && { echo "secret material in tool input" >&2; exit 2; } || exit 0`}</PromptCard>

La forme de callback en processus acceptée par les SDK TypeScript et Python renvoie les mêmes champs de décision plutôt qu'un code de sortie. Confirmez la forme de l'enveloppe dans la [référence des hooks](/docs/claude-code/hooks) pour votre version du SDK avant de livrer — la *position* d'évaluation est la partie stable, la signature du gestionnaire l'est moins.

### Resserrer à mesure que la confiance s'installe

Le mode de permission n'est pas une décision définitive. Dans une session en streaming, vous pouvez commencer restrictif et le relâcher après avoir examiné les premiers pas de l'agent, avec `set_permission_mode()` en Python ou `setPermissionMode()` en TypeScript. Le nouveau mode s'applique immédiatement à toutes les requêtes d'outils suivantes.

<PromptCard title="Démarrer en default, relâcher après examen de l'approche">{`const q = query({
  prompt: "Refactor the auth module",
  options: {permissionMode: "default"}
});

// ...review the first turns, then:
await q.setPermissionMode("acceptEdits");`}</PromptCard>

L'inverse est le geste le plus intéressant pour une longue exécution : resserrer vers `dontAsk` dès que l'agent entre dans une phase qui ne devrait plus avoir besoin de nouvelle capacité.

## D'où peuvent venir les règles

Les règles d'autorisation, de refus et de demande peuvent aussi résider de façon déclarative dans `.claude/settings.json`. Le SDK les lit quand la source de réglages `project` est activée, ce qui est le cas avec les options par défaut de `query()` — **mais si vous définissez explicitement `settingSources`, vous devez y inclure `"project"` sinon vos règles de fichiers de réglages cessent silencieusement de s'appliquer.** C'est un incident classique : quelqu'un ajoute `settingSources: ["user"]` par souci de reproductibilité et supprime discrètement toute la liste de refus du projet. Voir [Settings](/docs/claude-code/settings) pour la priorité des fichiers, et rappelez-vous que les règles d'autorisation des fichiers de réglages sont aussi invisibles pour la vérification `CLAUDE_SDK_CAN_USE_TOOL_SHADOWED`.

<Quiz questions={[
  {
    q: "Vous définissez allowedTools: [\"Read\"] et permissionMode: \"bypassPermissions\". L'agent peut-il exécuter Bash ?",
    options: [
      "Non — seul Read figure dans la liste d'autorisation",
      "Oui — Bash ne correspond à aucune règle d'autorisation, il passe donc au mode, qui l'approuve",
      "Seulement les commandes Bash en lecture seule",
      "Oui, mais canUseTool est appelé d'abord"
    ],
    answer: 1,
    explain: "Les règles d'autorisation sont l'étape 5, sous le mode de l'étape 4. allowedTools pré-approuve ; il ne restreint jamais. Pour bloquer un outil sous bypassPermissions, utilisez disallowedTools, qui atterrit à l'étape 2 — en amont du mode."
  },
  {
    q: "Un contrôle de sécurité doit s'exécuter à chaque appel d'outil, sans exception. Où doit-il se trouver ?",
    options: [
      "Dans le callback canUseTool",
      "Dans une règle de demande de settings.json",
      "Dans un hook PreToolUse",
      "Dans permissionMode: \"dontAsk\""
    ],
    answer: 2,
    explain: "Les hooks sont l'étape 1 — avant les règles de refus, le mode et les règles d'autorisation — et un refus de hook survit même à bypassPermissions. canUseTool est l'étape 6 et est entièrement ignoré pour tout ce qui a été approuvé plus tôt ; les contrôles qui y sont placés ne s'exécutent donc silencieusement pas pour les outils approuvés automatiquement."
  },
  {
    q: "Quelle entrée de refus empêche Claude de seulement voir l'outil Bash ?",
    options: [
      "disallowedTools: [\"Bash(*)\"]",
      "disallowedTools: [\"Bash\"]",
      "allowedTools: [] avec permissionMode: \"dontAsk\"",
      "Une règle de refus dans settings.json pour Bash(rm *)"
    ],
    answer: 1,
    explain: "Une règle de refus à nom nu retire la définition de l'outil de la requête avant le début de l'évaluation, donc Claude ne le voit jamais. Une règle délimitée comme Bash(rm *) laisse Bash disponible et ne refuse que les appels correspondant à ce motif tel qu'écrit — /bin/rm passe."
  }
]} />

<Callout type="takeaways" items={[
  "Six étapes, ordre fixe : hooks, règles de refus, règles de demande, mode de permission, règles d'autorisation, canUseTool.",
  "Le refus est en amont du mode et donc absolu. L'autorisation est en aval et ne peut jamais que pré-approuver.",
  "allowedTools est une liste de pré-approbation, pas une liste d'autorisation — associez-le à dontAsk pour la rendre exacte.",
  "Les contrôles dans canUseTool ne s'exécutent pas pour les appels approuvés automatiquement. Les contrôles inconditionnels vont dans un hook PreToolUse.",
  "Edit(path) couvre Write et NotebookEdit ; une règle Write(path) ne correspond à rien. // ancre au système de fichiers, un seul / à la source de la règle.",
  "Un sous-agent hérite du mode du parent mais n'hérite jamais d'une valeur bypassPermissions issue de sa propre définition.",
  "Les suppressions rm de chemins critiques sont un coupe-circuit qu'aucune règle d'autorisation ni allow de hook ne peut lever — et une session de l'Agent SDK en mode auto les refuse sans vous appeler.",
  "Définir settingSources sans \"project\" abandonne silencieusement toutes les règles de .claude/settings.json."
]} />

## Ensuite

- [Permissions & Permission Modes](/docs/claude-code/permissions) — le côté interactif du même système, y compris pourquoi `auto` est devenu le mode de départ
- [Hooks](/docs/claude-code/hooks) — l'étape 1, le seul garde-fou inconditionnel du pipeline
- [Hardening Autonomous Runs](/docs/security/hardening-autonomous-runs) — la liste de contrôle que les primitives de cette page mettent en œuvre
- [Headless Mode & the Agent SDK](/docs/claude-code/headless-and-agent-sdk) — faire tourner la boucle en premier lieu

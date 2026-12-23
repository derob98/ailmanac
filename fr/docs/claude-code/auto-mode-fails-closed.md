# Quand l'auto mode échoue en mode fermé

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-code/auto-mode-fails-closed · AILmanac (CC BY 4.0) · last verified 2026-12-07

Claude Code v2.1.319 a supprimé le repli sur le classifieur local — et inversé le code de sortie de claude -p. Ce qui casse, et les cinq autres changements d'oct.–nov. 2026 qui modifient discrètement le comportement.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Comprendre pourquoi l'auto mode a cessé de se replier sur son classifieur intégré, et où cela pose problème",
  "Reconnaître les trois environnements qui le déclenchent : télémétrie désactivée, feature flags désactivés et passerelles LLM",
  "Réparer une exécution sans surveillance qui s'est mise à échouer — et savoir quelle correction est la mauvaise",
  "Repérer les cinq autres changements de comportement d'octobre–novembre 2026 qu'aucune note de version ne met en avant"
]} />

<VerifyNote lastVerified="2026-12-07" source="https://code.claude.com/docs/en/changelog">
Chaque version, date et nom de réglage de cette page provient du journal des modifications officiel de Claude Code d'Anthropic. Claude Code publie plusieurs versions par semaine — revérifiez le journal pour tout ce qui est plus récent que la v2.1.337 (4 décembre 2026).
</VerifyNote>

L'[auto mode](/docs/claude-code/permissions) est le mode dans lequel la plupart des gens travaillent désormais : au lieu de vous demander confirmation pour chaque action, un **classifieur de sécurité** examine chacune d'elles. Dans la **v2.1.319** (6 novembre 2026), Anthropic a changé ce qui se passe quand ce classifieur est injoignable — et ce changement ne figure dans aucune liste de « nouveautés », car ce n'est pas une fonctionnalité. C'est une décision d'application des règles qui transforme une dégradation jusque-là silencieuse en arrêt net.

Si vous exécutez Claude Code sans surveillance — cron, CI, tâche planifiée, runner auto-hébergé — lisez les deux sections suivantes avant votre prochaine exécution de pipeline.

## Ce qui a changé

La vérification de l'auto mode s'exécute **côté serveur**. Avant la v2.1.319, une session qui ne pouvait pas l'atteindre se repliait sur un **classifieur local intégré** et poursuivait. Ce n'est plus le cas : les appels que le serveur ne peut pas vérifier sont **soumis à confirmation, ou refusés**, sans repli.

| | Avant la v2.1.319 | À partir de la v2.1.319 |
|---|---|---|
| Vérification serveur joignable | Le classifieur serveur examine l'appel | Inchangé |
| Vérification serveur injoignable | Repli sur le classifieur local intégré | **Vous demande, ou refuse** |
| Session sans surveillance (`-p`, cron, CI) | Continuait avec le classifieur local | **Le tour s'arrête** |
| Code de sortie de `claude -p` dans ce cas | `0` | **`1`** |

Cette dernière ligne est celle qui atteint la production. Le changement de code de sortie est classé comme une *correction* — `claude -p` sortait avec `0` alors que ses actions avaient été refusées faute de vérification de sécurité disponible, et les sorties texte et JSON sortent désormais avec `1`. C'est bien une correction : un pipeline qui annonçait un succès en ne faisant rien vous mentait. Mais le symptôme que vous verrez est un job vert qui passe au rouge après une mise à jour, avec la vraie cause située une couche plus loin que le message d'erreur.

:::warning[Trois environnements le déclenchent, et deux n'ont rien en commun]
- **Télémétrie désactivée** — la vérification serveur emprunte le même chemin.
- **Feature flags non récupérés** — idem.
- **Derrière une passerelle LLM** — la passerelle laisse tomber la vérification.

**Bedrock, Vertex et Foundry sont explicitement inchangés.** Une organisation sur Bedrock ne voit donc rien, alors que l'équipe voisine, derrière une passerelle, perd toutes ses exécutions sans surveillance sur la même version.
:::

Deux correctifs liés sont arrivés dans la même version, et tous deux montrent que ce mode de défaillance était resté caché :

- `/status` affichait **« Auto mode server: Enabled »** alors que la revue côté serveur n'atteignait pas réellement la session — par exemple derrière une passerelle qui la bloque. Le diagnostic auquel vous pensiez en premier confirmait donc, jusqu'à la v2.1.319, le contraire de la vérité.
- L'auto mode **échouait à chaque tour** quand une passerelle répondait `403` ou `422` à la vérification de sécurité. (Un `403` avec un `apiKeyHelper` est inchangé.)

### Mise à jour de décembre : la v2.1.337 l'étend à l'Agent SDK

Dans la **v2.1.337** (4 décembre 2026), le journal des modifications mentionne un autre changement : `claude -p` **et les exécutions de l'Agent SDK** se terminent désormais avec **`is_error: true`** et le code de sortie **1** quand l'auto mode n'a pas pu vérifier une action. Deux conséquences :

- Si vous pilotez Claude Code depuis l'[Agent SDK](/docs/claude-code/headless-and-agent-sdk) et ne regardiez que le texte final, consultez le champ `is_error` du résultat — une action non vérifiée marque désormais toute l'exécution comme une erreur au lieu de passer discrètement.
- Il existe maintenant une désactivation nommée : `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1`. Comme `CLAUDE_CODE_AUTO_MODE_SERVER=0`, elle masque le symptôme au lieu de rétablir le contrôle — n'y recourez que lorsqu'une action refusée est réellement acceptable pour ce job.

## Réparer une exécution qui vient de se mettre à échouer

<Steps items={[
  {
    title: "Confirmez que c'est bien cela et pas autre chose",
    body: "Exécutez `/status` dans une session interactive sur la même machine et le même réseau. Dès la v2.1.319, il signale honnêtement la vérification du serveur de l'auto mode. Si la vérification ne vous atteint pas, vous avez trouvé."
  },
  {
    title: "Décidez si vous voulez vraiment l'ancien comportement",
    body: "`CLAUDE_CODE_AUTO_MODE_SERVER=0` rétablit l'usage du classifieur local intégré. C'est la porte de sortie documentée — mais vous choisissez un filtre plus faible, faites-en donc une décision plutôt qu'un réflexe."
  },
  {
    title: "Derrière une passerelle, essayez plutôt d'ACTIVER la vérification serveur",
    body: "`CLAUDE_CODE_AUTO_MODE_SERVER=1` active la vérification côté serveur même quand `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` est défini. Si vos réglages gérés définissent cette variable, ils doivent aussi définir le `1` — sinon la surcharge ne s'applique jamais."
  },
  {
    title: "Gardez les feature flags sans réactiver la télémétrie",
    body: "La v2.1.319 a ajouté `CLAUDE_CODE_DISABLE_FEATURE_FLAGS`, qui arrête la récupération des feature flags *sans* désactiver la télémétrie (chaque flag utilise alors sa valeur intégrée par défaut). Les deux étaient auparavant soudés ; si vous aviez désactivé la télémétrie uniquement pour arrêter cette récupération, vous pouvez désormais les dissocier."
  },
  {
    title: "Pour les exécutions vraiment sans surveillance, refusez au lieu de bloquer",
    body: "La même version a ajouté le réglage `permissions.denyInsteadOfPrompting` : un appel d'outil qui attendrait une demande de permission est refusé et le tour continue — dans les sessions en terminal, les sous-agents et les coéquipiers. C'est la bonne forme pour une exécution que personne ne surveille, où une demande de confirmation est un blocage infini."
  },
  {
    title: "Définissez-le dans l'environnement du processus, pas dans un fichier de réglages",
    body: "Piège connexe dans la même version : `CLAUDE_CODE_PROXY_RESOLVES_HOSTS` ne peut plus être défini depuis les fichiers de réglages quand l'hôte gère le réseau. Plusieurs de ces paramètres ne peuvent désormais être définis que par l'environnement, volontairement."
  }
]} />

<PromptCard title="Posture pour exécution sans surveillance (environnement)">
{`# Behind an LLM gateway: keep the server-side safety check
export CLAUDE_CODE_AUTO_MODE_SERVER=1

# Stop feature-flag fetching WITHOUT disabling telemetry
export CLAUDE_CODE_DISABLE_FEATURE_FLAGS=1`}
</PromptCard>

<PromptCard title="Ne jamais rester bloqué sur une demande à laquelle personne ne peut répondre (settings.json)">
{`{
  "permissions": {
    "denyInsteadOfPrompting": true
  }
}`}
</PromptCard>

La mauvaise correction consiste à recourir à `bypassPermissions` parce que le pipeline est passé au rouge. Cela échange un tour arrêté contre l'absence totale de filtre — voir [Hardening Autonomous Runs](/docs/security/hardening-autonomous-runs) pour ce que « sans surveillance » exige réellement.

## Cinq autres changements qui modifient discrètement le comportement

Vingt-cinq versions ont été publiées entre le **7 octobre et le 10 novembre 2026** (v2.1.293 → v2.1.322). Voici celles qui changent ce que fait votre configuration existante, sans s'annoncer comme incompatibles.

### 1. Le fast mode d'Opus 4.8 est supprimé le 30 novembre 2026

Déprécié depuis le **30 octobre 2026** (publié dans la v2.1.316). Après la suppression, les requêtes en fast mode sur Opus 4.8 **renvoient une erreur et ne se replient pas** sur Opus 4.8 standard. Migrer vers Opus 5.5 conserve le gain de vitesse. Une date ferme sans dégradation progressive est le type de changement le plus rare de ce journal — voir [Models & Pricing](/docs/whats-new/models-and-pricing).

### 2. Le chargement des skills s'est restreint deux fois, de deux façons différentes

- **v2.1.319 :** avec le bac à sable Bash activé, les skills des dossiers `.claude/skills` situés *sous* votre dossier de départ ne se chargent que si vous lancez Claude Code là ou y faites `/cd`.
- **v2.1.321** (9 novembre) : les dossiers `.claude/skills` à l'intérieur de `~/.claude/plugins` **ne se chargent plus** quand Claude travaille sur des fichiers qui s'y trouvent.

Si une [skill](/docs/claude-code/skills) a cessé silencieusement d'être disponible, c'est la première chose à vérifier — le symptôme est une absence, qui ne produit aucune erreur.

### 3. Les appels d'outils MCP passent désormais d'eux-mêmes en arrière-plan

La **v2.1.319** a ajouté la prise en charge des tâches MCP dans le terminal : quand un serveur MCP exécute un appel d'outil comme une tâche, Claude Code le met en arrière-plan **immédiatement** et indique le résultat à Claude à la fin. Définissez `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` pour qu'il attende plutôt dans l'appel d'outil.

Les tâches MCP fonctionnent aussi désormais **sans récupération de feature flags** (Bedrock, Vertex, Foundry, passerelles LLM, `DISABLE_TELEMETRY`) ; `CLAUDE_CODE_DISABLE_MCP_TASKS=1` les désactive entièrement. Voir [MCP Servers](/docs/claude-code/mcp) et [Background Tasks](/docs/claude-code/background-tasks).

### 4. Relire un fichier inchangé renvoie de nouveau son contenu

La **v2.1.317** (3 novembre) a supprimé le message de substitution `"file unchanged since your last Read"` de l'outil Read. Lire deux fois le même fichier renvoie désormais le fichier, pas un message de remplacement. C'est mieux pour l'exactitude — Claude ne peut plus agir sur une hypothèse périmée — et c'est un vrai changement dans la vitesse à laquelle une longue session remplit son [budget de contexte](/docs/claude-code/context-budget-audit).

### 5. `sed -i` est maintenant une vraie commande Bash

La **v2.1.309** (22 octobre) a fait en sorte que `sed -i` reçoive la demande de confirmation Bash standard et s'exécute tel qu'écrit, au lieu d'un aperçu simulé de modification de fichier. Comme les autres modifications faites par Bash, **elle n'est plus restaurée par `/rewind`**. Si votre flux de travail comptait sur `/rewind` pour annuler des modifications de flux sur place, ce filet de sécurité a disparu — voir [Checkpoints & Rewind](/docs/claude-code/checkpoints-and-rewind).

Un sixième, plus mineur, à connaître si vous automatisez : le `/loop` à rythme autonome **s'arrête** désormais quand un tour se termine, au lieu de programmer un réveil de secours (v2.1.319). `CLAUDE_CODE_LOOP_KEEPALIVE=1` rétablit l'ancien comportement.

<Quiz questions={[
  {
    q: "Après la mise à jour vers la v2.1.319, votre job CI qui exécute `claude -p` derrière une passerelle LLM passe au rouge. Quelle est la cause la plus probable ?",
    options: [
      "La passerelle s'est mise à rejeter votre clé d'API",
      "L'auto mode ne peut pas atteindre sa vérification côté serveur, donc le tour s'arrête — et `-p` sort maintenant avec 1 au lieu de 0",
      "Les feature flags sont nécessaires pour que `claude -p` s'exécute",
      "`claude -p` a été supprimé au profit des sessions cloud"
    ],
    answer: 1,
    explain: "La v2.1.319 a supprimé le repli sur le classifieur local et corrigé `claude -p` pour qu'il sorte avec 1 quand des actions étaient refusées faute de vérification de sécurité. Le job ne faisait probablement déjà rien — il sortait simplement avec 0 en le faisant."
  },
  {
    q: "Quelles plateformes n'ont explicitement PAS été touchées par la suppression du repli ?",
    options: [
      "Toutes les plateformes ont été touchées de la même façon",
      "Seulement le terminal ; VS Code n'a pas été touché",
      "Bedrock, Vertex et Foundry",
      "Seulement les sessions sur les formules Pro et Max"
    ],
    answer: 2,
    explain: "Le journal des modifications cite Bedrock, Vertex et Foundry comme inchangés. Cette asymétrie explique pourquoi deux équipes sur la même version peuvent constater des comportements totalement différents."
  },
  {
    q: "Une longue exécution sans surveillance reste bloquée parce qu'un appel d'outil attend une demande de permission à laquelle personne ne répondra. Quel réglage de la v2.1.319 est conçu pour cela ?",
    options: [
      "`permissions.denyInsteadOfPrompting`",
      "`bypassPermissions`",
      "`CLAUDE_CODE_DISABLE_FEATURE_FLAGS`",
      "`CLAUDE_CODE_LOOP_KEEPALIVE`"
    ],
    answer: 0,
    explain: "`permissions.denyInsteadOfPrompting` refuse l'appel et laisse le tour continuer. `bypassPermissions` mettrait aussi fin au blocage — en supprimant entièrement le filtre, ce qui est le mauvais compromis pour une exécution sans surveillance."
  },
  {
    q: "Pourquoi `/status` était-il un diagnostic peu fiable pour ce problème avant la v2.1.319 ?",
    options: [
      "`/status` ne signalait pas du tout l'auto mode",
      "Il affichait « Auto mode server: Enabled » même quand la vérification n'atteignait pas la session",
      "Il ne fonctionnait que dans VS Code",
      "Il exigeait que la télémétrie soit activée pour afficher quoi que ce soit"
    ],
    answer: 1,
    explain: "Le `/status` d'avant la v2.1.319 indiquait la vérification serveur comme activée alors qu'une passerelle la bloquait — de sorte que le premier diagnostic tenté confirmait activement la mauvaise conclusion."
  }
]} />

<Callout type="takeaways" items={[
  "La v2.1.319 (6 nov. 2026) a supprimé le repli de l'auto mode sur le classifieur local : une vérification injoignable signifie désormais demander ou refuser, jamais continuer en silence",
  "`claude -p` sort avec 1 là où il sortait avec 0 — un pipeline qui ne faisait discrètement rien échoue maintenant bruyamment",
  "Les déclencheurs sont la télémétrie désactivée, les feature flags désactivés ou une passerelle LLM ; Bedrock, Vertex et Foundry sont inchangés",
  "`permissions.denyInsteadOfPrompting` est la réponse pour les exécutions sans surveillance ; `bypassPermissions` ne l'est pas",
  "Le fast mode d'Opus 4.8 renvoie une erreur — sans repli — après le 30 novembre 2026"
]} />

## Ensuite

- [Permissions & Allowlists](/docs/claude-code/permissions) — comment fonctionnent, au départ, l'auto mode et les six modes de permission
- [Hardening Autonomous Runs](/docs/security/hardening-autonomous-runs) — ce qu'une exécution sans surveillance exige réellement
- [Feature-Flag Gating in Claude Code](/docs/claude-code/feature-flag-gating) — pourquoi deux machines sur la même version se comportent différemment
- [Troubleshooting Claude Code](/docs/claude-code/troubleshooting) — la démarche de diagnostic plus large

# Skills via MCP : les skills fournies par un serveur

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-code/mcp-skills · AILmanac (CC BY 4.0) · last verified 2026-11-30

Les serveurs MCP peuvent désormais fournir des skills, pas seulement des outils. Comment Claude Code les nomme, les approuve, les bloque et les dépanne (v2.1.331+), ce que garantit l'extension io.modelcontextprotocol/skills, et le nouveau hook PreSkillShellCommand.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Comprendre ce qui change quand une skill arrive d'un serveur MCP plutôt que d'un dossier sur le disque",
  "Appeler une skill MCP par son nom serveur:skill, et prévoir le nom que reçoit un serveur de connecteur ou de plugin",
  "Écrire les règles de permission qui bloquent, demandent confirmation ou pré-approuvent les skills d'un serveur",
  "Savoir quelles sessions, modèles et connexions ne peuvent pas utiliser les skills MCP — la raison habituelle pour laquelle elles « n'apparaissent pas »",
  "Protéger les commandes shell qu'une skill exécute au chargement avec le hook PreSkillShellCommand"
]} />

<VerifyNote lastVerified="2026-11-30" source="https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers">
Les faits sur Claude Code de cette page proviennent de la documentation officielle sur les [skills MCP](https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers), les [skills](https://code.claude.com/docs/en/skills#skills-from-mcp-servers), le [hook PreSkillShellCommand](https://code.claude.com/docs/en/hooks#preskillshellcommand) et le [journal des modifications](https://code.claude.com/docs/en/changelog) (v2.1.332, 25 novembre 2026). Les faits sur le protocole viennent de la [vue d'ensemble de l'extension Skills](https://modelcontextprotocol.io/extensions/skills/overview) sur modelcontextprotocol.io. Les skills MCP sont en **bêta publique** — les prérequis et les limites sont ce qui risque le plus de bouger.
</VerifyNote>

Jusqu'ici, une [skill](/docs/claude-code/skills) était un dossier : un `SKILL.md` plus des scripts, placé dans `~/.claude/skills/`, dans le `.claude/skills/` d'un projet ou dans un plugin. Un [serveur MCP](/docs/claude-code/mcp) pouvait donner à Claude des **outils**, mais le savoir-faire pour *bien utiliser* ces outils — la checklist, l'ordre des appels, le document de référence — devait être livré séparément et maintenu à la main.

**Les skills via MCP** comblent cet écart. Un serveur peut désormais servir des skills à côté de ses outils, de sorte que le workflow voyage avec le service qu'il décrit. Claude Code l'a ajouté en bêta dans la v2.1.331 et l'a listé dans les notes de version de la v2.1.332 le 25 novembre 2026. C'est bâti sur une extension MCP officielle : ce n'est donc pas une astuce propre à Claude, n'importe quel hôte MCP peut l'implémenter.

## Le protocole en une minute

L'extension est `io.modelcontextprotocol/skills`, spécifiée dans la SEP-2640 (statut : Final) et maintenue par le groupe de travail Skills Over MCP. Elle ajoute deux méthodes et en réutilise une que MCP avait déjà :

| Méthode | Ce qu'elle fait |
|---|---|
| `skills/list` | Liste les skills avec leur frontmatter complet et un **manifeste de fichiers** — l'URI, l'empreinte SHA-256 et la taille en octets de chaque fichier |
| `skills/get` | Récupère une entrée de skill par URI, même si elle n'est pas listée |
| `resources/read` | Lit `SKILL.md` et les fichiers associés — les skills sont livrées via la primitive Resources existante |

Une skill servie ainsi reste une [Agent Skill](https://agentskills.io/specification) ordinaire : un répertoire avec un `SKILL.md` et des fichiers facultatifs. Les serveurs **devraient** utiliser des URI `skill://`. Le choix de conception qui compte le plus pour vous est le manifeste :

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

La spécification exige que les hôtes refusent le contenu qui échoue à la vérification, limitent les lectures de fichiers aux URI du manifeste et **révoquent une approbation enregistrée dès qu'un fichier est modifié, ajouté ou supprimé**. Cette dernière règle est la réponse du protocole au [rug pull](/docs/security/mcp-tool-poisoning-and-rug-pulls) : un serveur peut toujours modifier une skill à tout moment, mais pas en silence sous une approbation que vous avez donnée à une version antérieure.

:::warning[Les empreintes prouvent la cohérence, pas la sûreté]
Un SHA-256 qui correspond prouve seulement que vous avez reçu les octets listés par le serveur. Cela ne dit rien sur la fiabilité de ces instructions. La spécification le dit clairement : les hôtes doivent traiter le contenu d'une skill comme une **entrée non fiable**. Une skill peut demander à Claude d'exécuter du code — n'ajoutez que des serveurs de confiance.
:::

## Utiliser les skills MCP dans Claude Code

<Steps items={[
  {title: "Vérifier que votre configuration est prise en charge", body: "Claude Code v2.1.331 ou ultérieur, un modèle Fable ou Claude Opus 4.8, Sonnet 5, Haiku 5.5 ou ultérieur, et une connexion directe à Anthropic avec la récupération des feature flags activée. La liste complète des configurations qui ne peuvent pas les utiliser se trouve dans la section suivante."},
  {title: "Trouver la skill", body: "Tapez `/` à l'invite (terminal, VS Code ou onglet Code de l'application Desktop), ou lancez `/skills` dans le terminal ou VS Code. Les skills MCP apparaissent sous la forme `serveur:skill` ; vos propres skills gardent leur nom simple."},
  {title: "La lancer", body: "Demandez à Claude en langage naturel et laissez-le choisir la skill, ou tapez le nom comme une commande. Pour un serveur nommé `docs` avec une skill `pdf` : `/docs:pdf report.pdf`. Taper la commande vous-même n'exige jamais d'approbation."},
  {title: "Répondre à l'approbation — ou définir une règle", body: "En mode auto (le défaut), il n'y a pas d'invite : le classifieur décide si la skill se charge, sans la lire. En mode Manual ou acceptEdits, vous recevez une invite ; « Allow this version » l'évite jusqu'à ce que le serveur modifie les fichiers de la skill."},
  {title: "Si elle n'apparaît pas, dépanner", body: "Vérifiez `/status` pour une ligne Features nommant une variable comme DISABLE_TELEMETRY, la page `/mcp` du serveur pour une ligne Protocol, et `claude --debug=mcp`."}
]} />

### Comment le nom est construit

| D'où vient le serveur | Nom de la skill |
|---|---|
| Un serveur que vous avez ajouté, nommé `docs` | `docs:pdf` |
| Un connecteur claude.ai nommé « Docs » | `claude_ai_Docs:pdf` |
| Un serveur `docs` fourni dans le plugin `my-plugin` | `plugin_my-plugin_docs:pdf` |

Dans la partie serveur, les espaces et la ponctuation autres que `-` deviennent `_`.

### Règles qui bloquent, demandent ou pré-approuvent

Ajoutez-les avec `/permissions`, ou dans un fichier de réglages. Les exemples utilisent un serveur nommé `docs` :

| Objectif | Liste | Règle |
|---|---|---|
| Bloquer toutes ses skills, y compris les commandes tapées | `deny` | `Skill(mcp__docs__*)` |
| Bloquer seulement sa skill `pdf` | `deny` | `Skill(docs:pdf)` |
| Bloquer ses skills **et** ses outils | `deny` | `mcp__docs` |
| Demander à chaque fois que Claude en charge une | `ask` | `Skill(mcp__docs__*)` |
| Approuver chaque version de ses skills | `allow` | `Skill(mcp__docs__*)` |

```json title=".claude/settings.json — block one server's skills, prompt for another's"
{
  "permissions": {
    "deny": ["Skill(mcp__scratch__*)"],
    "ask":  ["Skill(mcp__docs__*)"]
  }
}
```

Trois détails font trébucher :

- **Une règle `ask` l'emporte sur tous les modes.** Avec une règle `ask`, Claude a besoin d'une approbation à chaque chargement de la skill — même en modes auto et `bypassPermissions`.
- **`allow` ne fonctionne que dans certains endroits.** Placez-la dans les réglages utilisateur ou gérés ; elle couvre les serveurs ajoutés en portée utilisateur ou locale et les serveurs gérés, mais **pas** les connecteurs, les serveurs `.mcp.json` ni les serveurs de plugin. Une règle `allow` sur un nom de skill ne peut pas non plus éviter l'invite — définissez la règle sur le serveur.
- **Deny n'empêche pas les lectures de ressources.** Avec des règles `deny`, les lectures de ressources normales depuis le serveur fonctionnent toujours. Pour empêcher Claude de lire les ressources d'un serveur — y compris les fichiers associés d'une skill autorisée — refusez `ReadMcpResourceTool`.

Une autre différence avec une skill sur disque : une skill MCP n'obtient **aucune autorisation `allowed-tools`**. Quoi que dise son frontmatter, ses appels d'outils passent par vos permissions normales.

## Pourquoi les skills MCP « n'apparaissent pas »

C'est la plus grande source de confusion de la bêta. Les skills MCP **ne sont pas prises en charge** quand l'un de ces cas s'applique :

| Catégorie | Non pris en charge |
|---|---|
| Sessions | Sessions cloud, `claude -p`, le mode serveur `claude remote-control`, GitHub Actions, l'Agent SDK |
| Serveurs dans l'application Desktop | Connecteurs, extensions Desktop, serveurs de `claude_desktop_config.json` |
| Connexions | Fournisseurs cloud, un `ANTHROPIC_BASE_URL` personnalisé, `apiKeyHelper`, `ANTHROPIC_AUTH_TOKEN` |
| Conformité | Organisations avec un réglage tel que HIPAA ou zero data retention (pour les connecteurs, aussi les clés de chiffrement gérées par le client) |

Et selon l'offre et la connexion :

- **Pro, Max ou Ultra avec `/login`** — activé.
- **Team ou Enterprise avec `/login`** — désactivé tant que l'organisation ne les active pas (un Owner active **Skills over MCP** pour les connecteurs ; pour les autres serveurs, `disableDirectMcpSkills: false` dans les réglages gérés).
- **Jeton longue durée** de l'une de ces offres — activé.
- **Clé d'API ou connexion Console** — déploiement en cours (désactivé jusqu'à ce que le déploiement vous atteigne). Avec un jeton, une clé ou une connexion Console, les connecteurs claude.ai ne se chargent pas : seuls vos autres serveurs MCP peuvent donc fournir des skills.

Ce premier tableau signifie que les skills MCP sont pour l'instant une fonctionnalité **interactive** : un pipeline `claude -p` headless ne les verra pas. Si un job sans surveillance dépend d'une skill, livrez-la plutôt comme fichier dans le dépôt ou dans un plugin.

Autres limites : chaque serveur affiche jusqu'à 100 skills ; pour les skills analysées, 100 Ko par fichier texte et 400 Ko par skill, et les skills contenant une archive ou un autre binaire non pris en charge (comme WebP ou OTF) ne se chargent pas. Un serveur doit prendre en charge la révision MCP 2026-07-28 ou ultérieure — voir [MCP 2026-07-28 : sans état](/docs/api/mcp-2026-07-28-stateless) — et un serveur stdio qui met plus de 3 secondes à démarrer doit être lancé comme programme installé plutôt que via `npx`.

### Qui analyse quoi

Anthropic analyse les skills des **connecteurs tiers du Directory que vous ajoutez sur claude.ai**, et des **connecteurs personnalisés** tant qu'une organisation Enterprise garde activée l'option « Skill and plugin security scanning ». Une version ne se charge qu'après l'avoir réussie. Anthropic n'analyse **pas** les skills des autres serveurs — y compris les serveurs du Directory que vous ajoutez avec `claude mcp add`. Pour ceux-là, la vérification vous incombe : voir [Vérifier les Agent Skills que vous installez](/docs/security/vetting-agent-skills).

## Protéger les commandes shell des skills : PreSkillShellCommand

Les skills peuvent contenir des **commandes injectées** — `` !`git status` `` en ligne, ou un bloc délimité ouvert par ```` ```! ```` — qui s'exécutent pendant que la skill *se charge*, si bien que leur sortie atterrit dans le prompt. Voici le piège que le nouveau hook corrige : **les hooks `PreToolUse` ne se déclenchent pas pour les commandes injectées.** Une protection que vous aviez écrite pour les propres appels Bash de Claude ne les a jamais vues.

`PreSkillShellCommand` (v2.1.332+) s'exécute avant chaque commande injectée, après la vérification de permission la concernant, et aussi en mode `bypassPermissions`. Il peut **seulement bloquer** — jamais approuver ni réécrire. Pour le durcir, suivez la recette de la documentation :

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

- **Le matcher `Bash|PowerShell`** couvre les deux outils qui exécutent des commandes injectées.
- **Un hook `command`, `http` ou `mcp_tool` non asynchrone.** Un hook `prompt` ou `agent` sur cet événement ne peut pas s'exécuter, et Claude Code bloque toutes les commandes qu'il cible.
- **Définissez-le dans les réglages ou un plugin, pas dans le frontmatter de la skill elle-même.** Au premier chargement d'une skill dans une session, dans un sous-agent ou dans une skill forkée, les hooks de son propre frontmatter ne s'appliquent pas.
- **`onFailure: "block"`**, pour qu'un hook qui plante ou expire ne laisse pas passer la commande.
- **Gardez aussi le script sur `PreToolUse`.** En mode auto, une commande qui exigerait une approbation ne s'exécute pas au chargement — Claude peut l'exécuter plus tard comme un appel d'outil normal, ce qui déclenche `PreToolUse`, pas cet événement.

L'entrée du hook ajoute `command_name` (la skill qui se charge), `command_source` (comme `userSettings`, `projectSettings`, `plugin`, `builtin`) et `invoked_by` (`user`, `claude` ou `other`). Sortez avec le code 2 ou renvoyez `permissionDecision: "deny"` : la skill se charge quand même, mais Claude lit `[not run: blocked by hook: <reason>]` au lieu de la sortie. Renvoyez `continue: false` pour empêcher tout le chargement de la skill.

:::caution[Mettez à jour avant de l'ajouter]
Claude Code v2.1.331 et antérieures exécutent les commandes injectées **sans** appeler ce hook — et un fichier de réglages qui le nomme ouvre chaque session interactive avec un avertissement `Unknown hook event`. Mettez à jour d'abord ; pour l'imposer à toute une équipe, utilisez le réglage `requiredMinimumVersion`. Si vous ne voulez tout simplement pas que les skills exécutent des commandes shell, `"disableSkillShellExecution": true` dans les réglages gérés les remplace par un texte de substitution (les skills intégrées et gérées en sont exemptées).
:::

Testez-le sans risque, comme le suggère la documentation : créez `.claude/skills/hook-test/SKILL.md` contenant uniquement la ligne ci-dessous, puis tapez `/hook-test`. L'`echo` ne supprime rien ; avec le script bloquant `rm` installé, vous devriez voir une ligne `Not run in /hook-test`.

<PromptCard title="Contenu de .claude/skills/hook-test/SKILL.md">{"!`echo 'rm -rf'`"}</PromptCard>

## Au-delà de Claude : qui d'autre le parle

Comme c'est une extension MCP, un serveur qui sert des skills n'est pas lié à un seul assistant. La [matrice de prise en charge des extensions](https://modelcontextprotocol.io/extensions/client-matrix), maintenue par la communauté, suit quels hôtes l'implémentent ; au moment de la vérification de cette page, elle listait **ChatGPT** avec une prise en charge *partielle*, ainsi que des outils comme le MCP Inspector (qui peut vérifier les skills d'un serveur) et fast-agent. La prise en charge évolue vite — consultez la matrice plutôt que de vous fier à une liste statique, y compris celle-ci. Pour en construire un, partez de la [spécification ext-skills](https://github.com/modelcontextprotocol/ext-skills) et consultez [Construire votre premier serveur MCP](/docs/walkthroughs/first-mcp-server).

## Erreurs courantes

- **Attendre des skills MCP en CI.** `claude -p`, GitHub Actions et l'Agent SDK ne peuvent pas les utiliser. Gardez les skills de pipeline dans le dépôt.
- **S'appuyer sur une protection `PreToolUse`.** Elle ne voit jamais les commandes shell d'une skill au chargement ; ajoutez aussi `PreSkillShellCommand`.
- **Écrire `allow` pour un connecteur.** Les règles `allow` ne couvrent pas les connecteurs, les serveurs `.mcp.json` ni les serveurs de plugin.
- **Se fier à « il a passé l'analyse » pour tous les serveurs.** Seuls certains connecteurs sont analysés ; les serveurs ajoutés par `claude mcp add` ne le sont pas.
- **Supposer qu'une approbation dure toujours.** « Allow this version » veut dire exactement cela — tout changement des fichiers de la skill ramène l'invite (ou le classifieur).

<Quiz questions={[
  {q: "Votre hook PreToolUse bloque `rm -rf`. Le SKILL.md d'une skill contient une commande injectée `!` qui exécute `rm -rf`. Que se passe-t-il avant que le nouveau hook de la v2.1.332 soit configuré ?", options: ["PreToolUse la bloque comme d'habitude", "PreToolUse ne se déclenche pas pour les commandes injectées, donc ce hook ne l'attrape pas", "Les commandes injectées ne s'exécutent jamais dans Claude Code", "La skill refuse de se charger"], answer: 1, explain: "La documentation des hooks indique que les hooks PreToolUse ne se déclenchent pas pour les commandes injectées — c'est pourquoi PreSkillShellCommand existe. (Les règles de permission sont toujours vérifiées.)"},
  {q: "Un serveur nommé `docs` vient d'un connecteur claude.ai appelé « Docs ». Comment s'appelle sa skill `pdf` ?", options: ["docs:pdf", "mcp__docs__pdf", "claude_ai_Docs:pdf", "plugin_docs:pdf"], answer: 2, explain: "Les serveurs de connecteur reçoivent un préfixe : claude_ai_Docs:pdf. Un serveur que vous avez ajouté vous-même serait docs:pdf."},
  {q: "Vous avez approuvé « Allow this version » pour une skill. Le serveur modifie ensuite un fichier associé. Que se passe-t-il ?", options: ["Rien — l'approbation couvre le nom de la skill", "L'approbation ne s'applique plus tant que vous n'approuvez pas la nouvelle version", "La skill est bloquée définitivement", "Claude Code charge silencieusement l'ancienne copie en cache"], answer: 1, explain: "L'approbation de Claude Code dure jusqu'à ce que le serveur modifie les fichiers de la skill, et la spécification MCP exige qu'un fichier modifié, ajouté ou supprimé révoque l'approbation persistante."}
]} />

<Callout type="takeaways" items={[
  "Les serveurs MCP peuvent désormais servir des skills à côté des outils via l'extension officielle io.modelcontextprotocol/skills (SEP-2640, Final)",
  "Dans Claude Code, c'est une bêta publique (v2.1.331+), nommée serveur:skill, uniquement interactive — pas dans claude -p, GitHub Actions ni l'Agent SDK",
  "Contrôlez-les serveur par serveur avec des règles Skill(mcp__nom__*) ; une règle ask demande confirmation même en modes auto et bypass",
  "Les approbations sont liées au manifeste exact des fichiers — tout changement redemande",
  "PreToolUse n'a jamais vu les commandes shell d'une skill au chargement ; PreSkillShellCommand (v2.1.332+) peut les bloquer"
]} />

## Suite

- [Vérifier les Agent Skills que vous installez](/docs/security/vetting-agent-skills) — ce qu'il faut lire avant de faire confiance à une skill, quelle qu'en soit la source
- [Hooks](/docs/claude-code/hooks) — le cycle de vie complet des hooks auquel cet événement se rattache
- [Empoisonnement d'outils MCP et rug pulls](/docs/security/mcp-tool-poisoning-and-rug-pulls) — la classe d'attaque que l'épinglage du manifeste vise à atténuer

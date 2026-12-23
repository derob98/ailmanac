# Plugins et marketplaces

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-code/plugins-marketplaces · AILmanac (CC BY 4.0) · last verified 2026-10-26

Regroupez skills, agents, commandes, hooks et MCP en une seule unité installable — et installez ceux des autres. Les trois portées d'installation et leur priorité, les trois niveaux de confiance des marketplaces, le coût de contexte permanent que facture chaque plugin activé, et les huit commandes qui couvrent tout le cycle de vie.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Décider si vous avez vraiment besoin d'un plugin, ou si un skill, un hook ou un serveur MCP autonome suffit",
  "Installer votre premier plugin et savoir, grâce au résumé d'installation, s'il est utilisable dans cette session ou s'il faut recharger",
  "Choisir la bonne portée parmi les trois — utilisateur, projet, local — et savoir laquelle l'emporte sur l'autre",
  "Lire le niveau de confiance d'un marketplace avant de lui faire confiance, et comprendre pourquoi les noms officiel et communautaire ne peuvent pas être usurpés",
  "Budgétiser le coût de contexte permanent que facture chaque plugin activé à chaque tour, et repérer les plugins que vous n'utilisez plus",
  "Parcourir tout le cycle de vie depuis votre shell : ajouter un marketplace, installer, activer, désactiver, mettre à jour, désinstaller, nettoyer",
  "Développer votre propre plugin sans rien publier, avec --plugin-dir",
]} />

<VerifyNote lastVerified="2026-10-26" source="https://code.claude.com/docs/en/plugins">
Vérifié d'après les pages officielles [Plugins overview](https://code.claude.com/docs/en/plugins) et [Install and manage plugins](https://code.claude.com/docs/en/plugins/install). Deux des commandes présentées ici ont une version minimale : `/plugin install <plugin> --marketplace <source>` exige Claude Code v2.1.275+, et l'équivalent en shell exige v2.1.292+. La structure des plugins et le fonctionnement des marketplaces évoluent encore vite — confirmez les détails dans la documentation officielle avant de bâtir une distribution dessus.
</VerifyNote>

Un **plugin** regroupe plusieurs personnalisations — [skills](/docs/claude-code/skills), [sous-agents](/docs/claude-code/subagents), [commandes slash](/docs/claude-code/slash-commands), [hooks](/docs/claude-code/hooks), [serveurs MCP](/docs/claude-code/mcp) et un [**mod**](/docs/claude-code/mods) (des hooks écrits en JavaScript, qui peuvent aussi dessiner des volets et ajouter des commandes) — en une seule unité versionnée et installable. Un **marketplace** est un catalogue qui liste des plugins et l'endroit où récupérer chacun. C'est un catalogue, pas une boutique hébergée : les plugins résident là où leurs auteurs les ont mis.

## Avez-vous vraiment besoin d'un plugin ?

Commencez ici, car la réponse est souvent non. Les skills, sous-agents, hooks et serveurs MCP fonctionnent très bien seuls — un `SKILL.md` dans `~/.claude/skills/` est disponible dans tous les projets de votre machine sans aucun conditionnement.

Optez pour un plugin quand **l'un de ces trois cas est vrai** :

- Vous voulez plusieurs composants conditionnés en **une seule unité**, avec une étape d'installation et un numéro de version.
- Vous voulez la configuration **de quelqu'un d'autre**, avec les mises à jour de son marketplace.
- Vous voulez **donner** votre configuration à vos collègues, l'installer dans de nombreux projets ou publier des versions.

Tout le reste est un skill ou un hook, et doit le rester.

```mermaid
flowchart LR
  MK["Marketplace<br/>.claude-plugin/marketplace.json"] -->|lists| P[Plugin]
  P --> S["skills/ → /plugin:skill"]
  P --> A["agents/ → subagents"]
  P --> H["hooks/ → lifecycle events"]
  P --> M[".mcp.json → tools"]
  P --> MO["hooks module → a mod"]
  P -->|installed at a scope| CC[Claude Code session]
```

## Ce dont personne ne vous prévient : un plugin activé est toujours actif

C'est la chose la plus importante à intégrer avant d'installer cinq plugins parce qu'ils avaient l'air utiles.

**Un plugin activé fait partie de chaque session, pas seulement de celles où vous l'utilisez.** Pour chaque skill, agent et commande que Claude peut invoquer de lui-même, le *nom et la description* restent dans le contexte de Claude **à chaque tour**, pour qu'il sache que la chose existe. Ces tokens comptent dans votre consommation et réduisent la [fenêtre de contexte](/docs/claude-code/context-management), même dans les sessions où rien du plugin ne se déclenche. Le texte complet ne se charge qu'à l'usage.

Ses serveurs MCP tournent aussi dans chaque session où il est activé, et ses hooks se déclenchent à leurs événements. Et tout ce qu'il exécute, il l'exécute **en votre nom**.

Budgétisez donc. Il y a trois moments pour vérifier l'empreinte :

<Steps items={[
  {title: "Avant d'installer", body: "Ouvrez le plugin en nommant son marketplace — /plugin install <plugin>@<marketplace>, ou l'onglet Marketplaces. Les plugins du marketplace officiel d'Anthropic y affichent une estimation du Context cost, répartie entre Every turn et When invoked. Le volet de détails auquel on accède depuis la liste Discover n'affiche pas ces chiffres."},
  {title: "Après l'installation", body: "Lancez claude plugin details <name> dans votre shell. La ligne Always-on est le nombre de tokens que le plugin ajoute à chaque session où il est activé, et les lignes par composant montrent quel skill ou agent est le plus coûteux."},
  {title: "Périodiquement, pour élaguer", body: "L'onglet Installed de /plugin regroupe les plugins que vous n'avez pas utilisés récemment sous un en-tête Not used recently, et les détails de chaque plugin comportent une ligne Last used. Ceux-là vous facturent encore du contexte à chaque tour. Désactivez-les ou désinstallez-les."},
]} />

Gardez chaque plugin **cohérent** pour la même raison — un plugin « conventions d'équipe », un plugin « boîte à outils Python » — plutôt qu'un fourre-tout dont vous payez en permanence la liste de descriptions. La lecture complémentaire est [le coût en tokens de MCP](/docs/claude-code/mcp-token-cost), qui applique la même arithmétique aux définitions d'outils.

## En installer un

Le marketplace officiel d'Anthropic, `claude-plugins-official`, est ajouté pour vous la première fois que vous démarrez une session de terminal interactive (sauf si une politique gérée le bloque). Installer depuis celui-ci évite donc entièrement l'étape d'ajout d'un marketplace.

<PromptCard title="Ouvrir les détails d'un plugin pour l'examiner">{`/plugin install commit-commands@claude-plugins-official`}</PromptCard>

Dans une session, cette commande **n'installe pas tout de suite** — elle ouvre le panneau `/plugin` sur les détails de ce plugin afin que vous lisiez ce qu'il ajoute et choisissiez d'abord une portée. Lancer `/plugin` seul ouvre plutôt l'onglet **Discover**, qui liste les plugins de tous vos marketplaces et permet de taper pour chercher.

Le volet de détails est l'étape de revue. Lisez la liste **Will install** — les commandes, agents, skills, hooks et serveurs MCP et LSP que vous allez activer. Les plugins d'un marketplace local ou personnalisé peuvent afficher `Components will be discovered at installation`, ce qui signifie que vous acceptez le contenu sans le voir.

Choisissez ensuite une portée et lisez la dernière phrase du résumé d'installation, car c'est elle qui dit s'il s'est passé quelque chose :

| Le résumé se termine par | Ce que cela signifie |
| :--- | :--- |
| `Plugin is now active.` | Utilisable tout de suite. Pas de rechargement. |
| `Plugin is now active.` + `Its bundled MCP server needs configuration before it can start` | Sélectionnez le plugin dans l'onglet **Installed** et choisissez **Configure** pour définir les options du serveur. |
| `Run /reload-plugins to apply.` | Claude Code lance le rechargement pour vous — sauf s'il invalidait le cache de prompt, auquel cas il vous avertit et laisse le plugin en attente. `/reload-plugins --force` l'active quand même, au prix d'une requête sans cache. |
| `The plugin couldn't be loaded` | Ouvrez l'onglet **Errors** de `/plugin` pour en connaître la raison. |

Confirmez que ça a marché en tapant `/` et en cherchant les skills du plugin préfixés de son nom : `/commit-commands:commit`. Ou lancez `claude plugin list` dans votre shell, qui affiche chaque plugin avec `Version`, `Scope` et `Status`.

### Les trois portées, et laquelle l'emporte

La portée décide **qui** reçoit le plugin et **quel fichier de paramètres** l'enregistre comme activé. Se tromper ici, c'est ainsi qu'un plugin se retrouve activé pour toute votre équipe par accident.

| Portée | Qui le reçoit | Écrit dans |
| :--- | :--- | :--- |
| **User** | Vous, dans tous les projets de cette machine | `enabledPlugins` dans `~/.claude/settings.json` |
| **Project** | Toutes les personnes qui travaillent dans ce dépôt | `.claude/settings.json` — que vous commitez |
| **Local** | Vous, dans ce dépôt uniquement | `.claude/settings.local.json` |

**Priorité quand le même plugin est défini à plusieurs portées : local l'emporte sur project, project l'emporte sur user.**

Le piège de la portée project mérite d'être dit clairement : **commiter l'entrée active le plugin pour vos collaborateurs mais ne le télécharge pas sur leur machine.** Chaque collaborateur doit encore lancer l'installation une fois lui-même :

<PromptCard title="Un collaborateur qui récupère un plugin de portée projet">{`claude plugin install formatter@your-org --scope project`}</PromptCard>

Deux comportements connexes : certains plugins sont livrés avec `defaultEnabled` désactivé par leur auteur, ils s'installent donc mais restent inertes jusqu'à ce que vous lanciez `claude plugin enable <name>`. Et quand vous **désinstallez** un plugin que le `.claude/settings.json` du dépôt active, Claude Code demande ce que vous voulez — **y** écrit `false` pour vous dans `.claude/settings.local.json` et le laisse installé pour tous les autres ; **u** le retire des paramètres partagés pour toute l'équipe.

Le terminal, les sessions locales de l'application de bureau et l'extension VS Code d'une même machine lisent les mêmes fichiers de paramètres : une installation de portée user dans l'un d'eux apparaît donc dans les deux autres.

### Là où les plugins ne vont pas

Deux angles morts qui causent une vraie confusion :

- **Les [sessions cloud](/docs/claude-code/cloud-sessions) ne chargent rien de tout cela.** Une session cloud, y compris claude.ai/code, n'a pas de navigateur de plugins et ne charge ni les plugins de votre machine ni ceux que le `.claude/settings.json` de votre dépôt active. Seuls arrivent les plugins que votre organisation distribue via des paramètres gérés. Si un flux de travail dépend de commandes fournies par un plugin, il se comporte différemment dans le cloud.
- **`claude -p` et les autres exécutions non interactives** ne peuvent pas ouvrir `/plugin` — Claude répond `/plugin isn't available in this environment.` Les plugins déjà installés se chargent bien. Gérez-les plutôt depuis votre shell.

## Confiance : les trois niveaux de marketplace

Un marketplace est un dépôt ou un répertoire contenant un fichier `.claude-plugin/marketplace.json`. N'importe qui peut en publier un. Un plugin que vous installez peut exécuter du code avec vos privilèges, quelle que soit sa source.

Le **nom** d'un marketplace le place dans l'un des trois niveaux, et les deux premiers ne peuvent pas être usurpés : **Claude Code n'accepte les noms officiel et communautaire d'Anthropic que pour les marketplaces issus de dépôts `github.com/anthropics/`.**

| Niveau | Exemples | Ce que cela vous apprend |
| :--- | :--- | :--- |
| **Officiel** | `claude-plugins-official`, le marketplace de démonstration `claude-code-plugins` | Nom réservé aux dépôts issus d'Anthropic. Mise à jour automatique activée par défaut (avec deux exceptions). |
| **Communautaire** | `claude-community` et les autres noms communautaires d'Anthropic | Nom également réservé aux dépôts issus d'Anthropic, mais contenu contribué par la communauté. Mise à jour automatique **désactivée** par défaut. |
| **Tiers** | Tout le reste — y compris celui de votre collègue et celui de votre propre organisation | Aucune garantie sur le nom. Mise à jour automatique désactivée par défaut. |

:::warning[Les plugins peuvent embarquer du code exécutable]
Les hooks et serveurs MCP d'un plugin s'exécutent avec vos privilèges, dans chaque session où le plugin est activé. Installez depuis des sources de confiance et lisez le volet **Will install** avant d'accepter. Voir [Reviewing Third-Party Code](/docs/security/reviewing-third-party-code) et [Vetting Agent Skills](/docs/security/vetting-agent-skills).
:::

Notez aussi ce qu'un marketplace de plugins *n'est pas* : [claude.com/marketplace](https://claude.com/marketplace) est un site web pour parcourir plugins, connecteurs et partenaires. Ce n'est pas quelque chose qu'on ajoute avec `/plugin marketplace add`.

### Ajouter un marketplace

On ajoute un marketplace une seule fois ; ensuite ses plugins apparaissent dans **Discover** et s'installent par leur nom. Quatre formes de source :

| Source | Ce que vous saisissez |
| :--- | :--- |
| Dépôt GitHub | `owner/repo`, éventuellement `owner/repo#ref` pour épingler une branche ou un tag |
| N'importe quel hébergeur git | L'URL de clonage complète, éventuellement avec `#ref` |
| Répertoire ou fichier local | Un chemin vers un répertoire contenant `.claude-plugin/marketplace.json`, ou vers le JSON lui-même — **commencez les chemins relatifs par `./`** |
| JSON hébergé | Une URL `https://` vers un `marketplace.json` |

<PromptCard title="Ajouter un marketplace, de quatre façons">{`/plugin marketplace add anthropics/claude-code
/plugin marketplace add your-org/plugins#v1.2.0
/plugin marketplace add ./my-marketplace
/plugin marketplace add https://example.com/marketplace.json`}</PromptCard>

Deux pièges d'analyse se cachent dans ce tableau. Un chemin nu comme `name/name` est lu comme le **raccourci GitHub `owner/repo`**, donc un chemin local doit commencer par `./` ou `../`. Et un `gitlab.example.com/group/repo.git` nu est lu de la même façon et rejeté — incluez le préfixe `https://`, ou utilisez la forme SSH `git@host:path`. (`/plugin market` est un raccourci valide de `/plugin marketplace`.)

Pour un plugin d'un marketplace que vous n'avez pas encore ajouté, faites les deux en une commande — notez que le nom du plugin s'écrit **sans** suffixe `@marketplace` :

<PromptCard title="Ajouter le marketplace et installer en une seule étape">{`# in a session (v2.1.275+); asks you to confirm the resolved source
/plugin install deploy-helper --marketplace your-org/plugins

# from your shell (v2.1.292+); no confirmation step
claude plugin install deploy-helper --marketplace your-org/plugins`}</PromptCard>

Les **marketplaces privés** fonctionnent avec la même commande, clonés avec les identifiants git déjà présents sur votre machine — et Claude Code **ne demande jamais rien**. Les exigences sont donc strictes : en HTTPS, vos assistants d'identifiants doivent déjà fonctionner (`gh auth login`, le Trousseau macOS, `git-credential-store`), car les invites de git et les programmes askpass sont désactivés ; en SSH, l'hôte doit déjà figurer dans `known_hosts` et la clé ne doit pas exiger de phrase secrète. Définissez `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` pour sauter la sonde SSH sur le raccourci GitHub et toujours cloner en HTTPS.

Un comportement de suppression à connaître avant de le lancer : **supprimer un marketplace désinstalle tous les plugins que vous en avez installés** et retire leurs entrées `enabledPlugins` de vos paramètres. L'onglet **Marketplaces** les nomme avant de vous demander confirmation.

## Tout le cycle de vie depuis votre shell

Tout ce que fait le panneau `/plugin`, `claude plugin` le fait de façon non interactive — ce qu'on veut dans un script d'installation ou un dépôt de dotfiles. Les portées par défaut diffèrent selon le verbe : `enable` et `disable` agissent sur la **portée la plus spécifique qui liste déjà le plugin**, tandis que `install` et `uninstall` prennent par défaut la portée **user**.

<PromptCard title="Les huit commandes qui couvrent tout">{`claude plugin marketplace add anthropics/claude-plugins-official
claude plugin install formatter@your-org --scope project
claude plugin list
claude plugin details formatter@your-org     # always-on token cost
claude plugin disable formatter@your-org
claude plugin enable formatter@your-org
claude plugin update formatter@your-org
claude plugin uninstall formatter@your-org --scope project`}</PromptCard>

Quatre remarques qui évitent une séance de débogage :

- **Sur une machine neuve, le marketplace officiel n'est pas encore enregistré**, car personne n'a ouvert de session interactive. Un script de provisionnement doit lancer `claude plugin marketplace add anthropics/claude-plugins-official` avant d'installer depuis celui-ci.
- **Certains plugins s'installent en exécutant une commande** que nomme leur marketplace. Claude Code l'affiche et vous demande d'accepter — un script n'a personne pour répondre, donc passez `--yes`.
- **Les plugins installés depuis le shell se chargent au prochain démarrage**, ou quand vous lancez `/reload-plugins` dans une session ouverte.
- **Il n'existe pas de commande « tout mettre à jour ».** `claude plugin update` prend un seul plugin. Pour traiter en lot, utilisez **Update marketplace** dans l'onglet **Marketplaces**, qui actualise la liste et met à jour les plugins que vous en avez installés. `claude plugin marketplace update` sans nom actualise toutes les listes mais laisse les plugins installés à leur version actuelle.

### Dépendances

Un plugin peut déclarer d'autres plugins dont il dépend, et Claude Code agit en conséquence avec vous :

- **Install** installe et active aussi les dépendances déclarées à la même portée ; le message de réussite les liste.
- **Enable** active aussi les dépendances installées mais désactivées. Si l'une n'est pas installée du tout, l'activation échoue et vous dit de l'installer d'abord.
- **Disable** est refusé quand un autre plugin activé a encore besoin de celui que vous avez nommé — et affiche une commande enchaînée qui désactive les deux dans le bon ordre.
- **Uninstall** laisse les dépendances installées automatiquement. C'est `claude plugin prune` qui les supprime.

## Développer le vôtre, sans rien publier

Vous n'avez pas besoin d'un marketplace pour travailler sur un plugin. Pointez Claude Code vers le dossier :

<PromptCard title="Charger un plugin depuis le disque pour une session">{`claude --plugin-dir ./my-plugin`}</PromptCard>

Le manifeste `.claude-plugin/plugin.json` est **facultatif** : sans lui, Claude Code charge tout ce qu'il trouve dans la disposition standard, donc un dossier ne contenant qu'un `SKILL.md` se charge déjà comme un plugin. Écrivez un manifeste quand vous voulez un nom, une version, des métadonnées, un composant hors de son répertoire par défaut, ou des options `userConfig` configurables par l'utilisateur.

Au-delà des composants de base, un plugin peut embarquer des [serveurs LSP](https://code.claude.com/docs/en/plugins/components) pour l'intelligence du code, des moniteurs en arrière-plan, des workflows, un dossier `bin/` d'exécutables et des paramètres par défaut.

La progression naturelle — et celle qui vaut la peine d'être suivie délibérément — est : un `CLAUDE.md` → quelques [skills](/docs/claude-code/skills) et [commandes](/docs/claude-code/slash-commands) → les regrouper en plugin → prouver qu'il aide avec [`claude plugin eval`](/docs/claude-code/plugin-evals) → publier dans un marketplace pour votre équipe ou la communauté.

## Quand un plugin n'apparaît pas

Trois couches doivent s'aligner, et l'erreur se trouve presque toujours dans l'une d'elles :

<Steps items={[
  {title: "Paramètres", body: "Vos paramètres listent les marketplaces que vous avez ajoutés et les plugins activés. Vérifiez les trois portées — rappelez-vous que local l'emporte sur project, qui l'emporte sur user, donc un false dans .claude/settings.local.json gagne silencieusement."},
  {title: "Disque", body: "~/.claude/plugins/ contient ce que Claude Code a réellement récupéré et installé. Des paramètres de projet qui activent un plugin que personne n'a téléchargé sont le décalage classique : l'entrée est commitée, les fichiers n'y sont pas."},
  {title: "Session", body: "Les plugins se chargent au démarrage. Un plugin installé en cours de session demande /reload-plugins — et si cela invalidait le cache de prompt, Claude Code le laisse en attente jusqu'à ce que vous lanciez /reload-plugins --force."},
]} />

<Quiz title="Vérifiez votre compréhension" questions={[
  {q: "Vous installez six plugins parce que chacun avait l'air utile. Vous n'en utilisez qu'un. Quel est le coût des cinq autres ?", options: ["Aucun — ils ne coûtent des tokens que lorsqu'ils sont invoqués", "Chaque plugin activé place dans le contexte, à chaque tour, les noms et descriptions de ses skills et agents invocables, et exécute ses serveurs MCP et hooks dans chaque session", "Seulement de l'espace disque"], answer: 1, explain: "Un plugin activé fait partie de chaque session, pas seulement de celles où vous l'utilisez. Les noms et descriptions sont dans le contexte à chaque tour pour que Claude sache qu'ils existent ; les serveurs MCP tournent et les hooks se déclenchent dans chaque session. Utilisez claude plugin details <name> pour lire le coût permanent, et le groupe Not used recently dans /plugin pour repérer ceux à retirer."},
  {q: "Vous commitez une entrée de plugin de portée project dans .claude/settings.json. Que doit faire un collègue ?", options: ["Rien — il s'installe automatiquement à son prochain pull", "Lancer l'installation une fois lui-même : claude plugin install <name>@<marketplace> --scope project", "Ajouter le marketplace, ce qui installe tout ce qu'il contient"], answer: 1, explain: "Commiter l'entrée enabledPlugins active le plugin pour les collaborateurs mais ne le télécharge pas sur leur machine. Chacun doit encore l'installer une fois. Claude Code signale l'écart quand les paramètres activent un plugin qui n'est pas installé."},
  {q: "Un plugin est activé à la portée user, désactivé dans .claude/settings.local.json et activé dans le .claude/settings.json commité. Est-il actif ?", options: ["Oui — les paramètres de projet font foi", "Oui — la portée user est venue en premier", "Non — local l'emporte sur project, qui l'emporte sur user"], answer: 2, explain: "La priorité est local > project > user. Un false dans .claude/settings.local.json l'emporte sur les deux autres couches, et c'est exactement ainsi que fonctionne l'option « désactiver pour moi » quand vous désinstallez un plugin activé par le projet."},
  {q: "Quelqu'un vous envoie un marketplace à ./shared/plugins. Vous lancez /plugin marketplace add shared/plugins et cela échoue. Pourquoi ?", options: ["Les marketplaces locaux ne sont pas pris en charge", "Un name/name nu est lu comme le raccourci GitHub owner/repo — un chemin local doit commencer par ./ ou ../", "Il faut ajouter directement le fichier marketplace.json"], answer: 1, explain: "Claude Code lit un name/name nu comme owner/repo GitHub. Commencez un chemin relatif par ./ ou ../. Le même piège d'analyse rejette un gitlab.example.com/group/repo.git nu, qui exige son préfixe https:// ou la forme SSH git@host:path."},
  {q: "Votre flux de travail dépend d'une commande slash fournie par un plugin. Vous exécutez la même tâche dans une session cloud sur claude.ai/code. Que se passe-t-il ?", options: ["Ça marche — les plugins se synchronisent avec votre compte", "La commande n'est pas là : les sessions cloud ne chargent ni vos plugins locaux ni ceux qu'active le .claude/settings.json du dépôt", "Ça ne marche que si le plugin est de portée project"], answer: 1, explain: "Une session cloud n'a pas de navigateur de plugins et ne charge ni les plugins de votre machine ni les enabledPlugins d'un dépôt. Seuls arrivent les plugins distribués via les paramètres gérés de l'organisation. Commitez les skills et commandes équivalents dans .claude/ si le flux doit s'exécuter dans le cloud."},
]} />

<Callout type="takeaways" items={[
  "N'utilisez un plugin que pour conditionner plusieurs composants en une unité versionnée, consommer la configuration de quelqu'un d'autre ou distribuer la vôtre. Un skill ou un hook isolé n'a pas besoin de plugin.",
  "Un plugin activé est toujours actif : les noms et descriptions des skills et agents invocables sont dans le contexte à chaque tour, ses serveurs MCP tournent et ses hooks se déclenchent — dans chaque session, utilisé ou non. Mesurez avec claude plugin details, élaguez avec le groupe Not used recently.",
  "Trois portées, avec la priorité local > project > user. User écrit ~/.claude/settings.json, project écrit le .claude/settings.json commité, local écrit .claude/settings.local.json. La portée project active pour l'équipe mais chaque collègue doit encore installer une fois.",
  "Trois niveaux de confiance selon le nom. Les noms officiel et communautaire d'Anthropic ne sont acceptés que pour les marketplaces issus de dépôts github.com/anthropics/ ; tout le reste est tiers. N'importe quel plugin peut exécuter du code en votre nom — lisez d'abord le volet Will install.",
  "Deux pièges d'analyse en ajoutant un marketplace : un chemin local doit commencer par ./, et un hébergeur git non GitHub exige son préfixe https://. Un name/name nu est toujours lu comme un raccourci GitHub.",
  "Supprimer un marketplace désinstalle tous les plugins qui en viennent et retire leurs entrées de paramètres. Désinstaller un plugin activé par le projet demande si vous vouliez dire « juste moi » ou « tout le monde ».",
  "Les sessions cloud ne chargent aucun plugin local ou activé par le dépôt — seulement ceux gérés par l'organisation. Commitez les équivalents dans .claude/ si un flux cloud en dépend.",
  "Développez avec claude --plugin-dir ./my-plugin ; ni marketplace ni manifeste requis. Prouvez qu'il mérite son coût de contexte avec claude plugin eval avant de publier.",
]} />

## Suite

- [Mods: In-Process Extensions](/docs/claude-code/mods) — le seul composant de plugin qui s'exécute *à l'intérieur* de Claude Code et peut remplacer son comportement intégré
- [Plugin Evals](/docs/claude-code/plugin-evals) — prouvez que le plugin aide avec `claude plugin eval` avant de le publier
- [MCP Token Cost](/docs/claude-code/mcp-token-cost) — la même arithmétique de contexte, appliquée aux définitions d'outils
- [Skills](/docs/claude-code/skills) · [Subagents](/docs/claude-code/subagents) · [MCP](/docs/claude-code/mcp)
- [Reviewing Third-Party Code](/docs/security/reviewing-third-party-code) · les [packs de skills](/docs/templates/skills) d'AILmanac

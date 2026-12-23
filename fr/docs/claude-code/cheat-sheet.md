# Aide-mémoire Claude Code

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-code/cheat-sheet · AILmanac (CC BY 4.0) · last verified 2026-10-13

Une page imprimable avec les options, commandes, raccourcis, modes de permission et emplacements de fichiers de Claude Code — chaque ligne vérifiée dans la documentation officielle le 2026-10-13.

<LevelBadge level="all" />

<VerifyNote lastVerified="2026-10-13" source="https://code.claude.com/docs/en/cli-reference">
Chaque ligne de l'aide-mémoire a été vérifiée le 2026-10-13 dans la documentation officielle de Claude Code citée dans Sources à la fin de cette page ; tout ce qui n'a pas pu être confirmé ce jour-là a été laissé de côté. Les options, commandes et raccourcis changent d'une version à l'autre, et les raccourcis varient aussi selon la plateforme et le terminal — en cas de désaccord entre l'aide-mémoire et la documentation officielle, c'est la documentation officielle qui prime.
</VerifyNote>

Une page avec les options, commandes, raccourcis et emplacements de fichiers de Claude Code que vous utilisez le plus souvent. Imprimez-la, épinglez-la près de votre terminal ou partagez la version sombre. Tout ce qui figure sur l'image est repris ci-dessous en texte, pour que vous puissiez le rechercher, le copier et le lire avec un lecteur d'écran.

<Callout type="objectives" items={["Trouver l'option, la commande ou le raccourci voulu sans ouvrir la référence", "Voir ce que chaque mode de permission exécute sans demander, et ce que le Plan Mode bloque ou non", "Savoir dans quel fichier un réglage, une instruction ou un hook doit aller"]} />

![Aide-mémoire Claude Code : une page A4 paysage en trois colonnes couvrant le démarrage et la reprise de sessions, les scripts sans interface, les fichiers de réglages, les commandes en session, les raccourcis clavier, les points de contrôle, les modes de permission, le Plan Mode, les hooks et les fichiers de mémoire. Le même contenu suit en texte.](/cheatsheets/claude-code-cheat-sheet.png)

## Téléchargement

- [Télécharger le PDF](pathname:///ailmanac/cheatsheets/claude-code-cheat-sheet.pdf) — A4 paysage, une page, texte sélectionnable. Imprimez à 100 % sur A4, ou « ajuster à la page » sur US Letter.
- [Télécharger le PNG, clair](pathname:///ailmanac/cheatsheets/claude-code-cheat-sheet.png) — 2400 px de large.
- [Télécharger le PNG, sombre](pathname:///ailmanac/cheatsheets/claude-code-cheat-sheet-dark.png) — 2400 px de large, pour les écrans et les captures.
- [Ouvrir la source HTML](pathname:///ailmanac/cheatsheets/claude-code-cheat-sheet.html) — autonome ; ajoutez `?theme=dark` à l'adresse pour la version sombre.

L'aide-mémoire est sous licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) : partagez-le, imprimez-le et adaptez-le, avec mention d'AILmanac.

## L'aide-mémoire en texte

### Démarrer et reprendre des sessions

| Commande ou option | Ce qu'elle fait |
| --- | --- |
| `claude` | Démarrer une session interactive |
| `claude "query"` | Démarrer avec un prompt initial |
| `claude -c` | Poursuivre la conversation la plus récente dans ce répertoire |
| `claude -r "<session>"` | Reprendre par ID ou nom, ou en choisir une |
| `claude -n "<name>"` | Nommer la session pour une reprise ultérieure |
| `--fork-session` | Avec `-c` ou `-r` : nouvel ID de session |
| `claude -w <name>` | Travailler dans un git worktree isolé |
| `--model <alias\|name>` | Définir le modèle, par exemple `sonnet` |
| `--permission-mode <mode>` | Démarrer dans un mode de permission donné |
| `claude --bg "<task>"` | Démarrer une session d'arrière-plan ; la suivre avec `claude agents` |

Pour aller plus loin : [The claude CLI: Flags That Change Outcomes](/docs/claude-code/cli-flags) et [Git Worktrees & Parallel Workstreams](/docs/claude-code/worktrees).

### Mode sans interface et scripts

| Commande ou option | Ce qu'elle fait |
| --- | --- |
| `claude -p "query"` | Exécuter une fois, afficher la réponse, quitter |
| `cat file \| claude -p "…"` | Passer du contenu sur l'entrée standard (plafond de 10 Mo) |
| `--output-format <format>` | `text` (par défaut), `json`, `stream-json` |
| `--json-schema '<schema>'` | JSON validé par rapport à votre schéma |
| `--allowedTools "<rule>" …` | Outils exécutés sans demande, par exemple `"Bash(git diff *)"` |
| `--max-turns <n>` | Limiter le nombre de tours agentiques |
| `--max-budget-usd <n>` | S'arrêter à une dépense estimée |
| `--bare` | Ignorer les hooks, skills, plugins, serveurs MCP, la mémoire automatique et CLAUDE.md |
| `claude -c -p "query"` | Poursuivre la dernière conversation |

La sortie JSON contient `result`, `session_id` et `total_cost_usd`. Le code de sortie 0 signifie le succès.

Pour aller plus loin : [Headless Mode & the Agent SDK](/docs/claude-code/headless-and-agent-sdk).

### Fichiers de réglages

Classés par priorité décroissante : quand deux d'entre eux définissent la même clé, celui qui est plus haut dans le tableau l'emporte.

| Fichier ou option | Portée |
| --- | --- |
| `managed-settings.json` | Géré : défini par votre organisation |
| `--settings <file-or-json>` | Ligne de commande : cette session uniquement |
| `.claude/settings.local.json` | Local au projet : vous seul, hors de git |
| `.claude/settings.json` | Projet partagé : à valider pour l'équipe |
| `~/.claude/settings.json` | Utilisateur : vous, dans tous les projets |

Les clés de type liste comme `permissions.allow` fusionnent d'un fichier à l'autre. `/status` indique quels fichiers ont été chargés ; `claude doctor` signale les entrées invalides.

| Fichier | Ce qu'il contient |
| --- | --- |
| `.mcp.json` | Serveurs MCP propres au projet ; gérez-les avec `/mcp` |

Pour aller plus loin : [settings.json: The Config System](/docs/claude-code/settings) et [MCP Servers in Claude Code](/docs/claude-code/mcp).

### Commandes en session

| Commande | Ce qu'elle fait |
| --- | --- |
| `/init` | Générer un CLAUDE.md de départ |
| `/clear` | Nouvelle conversation avec un contexte vide |
| `/compact` | Résumer la conversation pour libérer du contexte |
| `/context` | Visualiser l'utilisation actuelle du contexte |
| `/resume` | Reprendre une conversation ou ouvrir le sélecteur |
| `/branch` | Créer une branche de la conversation à ce point |
| `/rewind` | Revenir en arrière sur le code, la conversation ou les deux |
| `/model` | Changer de modèle ; enregistré comme valeur par défaut |
| `/plan` | Passer en plan mode depuis le prompt |
| `/permissions` | Gérer les règles d'autorisation, de demande et de refus |
| `/memory` | Modifier les fichiers CLAUDE.md, activer ou désactiver la mémoire automatique |
| `/config` | Ouvrir les réglages, ou définir `key=value` directement |
| `/usage` | Coût de la session et limites d'usage de la formule |
| `/diff` | Examiner les modifications de votre arbre de travail |
| `/btw` | Question annexe qui reste hors de l'historique |
| `/code-review` | Examiner le diff actuel à la recherche de bugs ([guide](/docs/claude-code/code-review)) |

Pour aller plus loin : [Context Management](/docs/claude-code/context-management).

### Clavier et saisie

| Touche | Ce qu'elle fait |
| --- | --- |
| `Esc` | Interrompre Claude ; le travail déjà fait est conservé |
| `Esc Esc` | Ouvrir le menu de retour en arrière (sur un prompt vide) |
| `Shift+Tab` | Parcourir les modes de permission |
| `Ctrl+C` | Interrompre, ou effacer la saisie au repos |
| `Ctrl+O` | Afficher ou masquer la visionneuse de transcription |
| `Ctrl+R` | Recherche inversée dans l'historique des commandes |
| `Ctrl+B` | Mettre la commande en cours en arrière-plan |
| `Ctrl+G` | Modifier le prompt dans votre éditeur de texte |
| `Ctrl+V` | Coller une image depuis le presse-papiers |
| `Ctrl+J` | Nouvelle ligne, dans n'importe quel terminal |
| `!` | Mode shell : exécuter une commande directement |
| `@` | Mentionner un chemin de fichier, avec autocomplétion |

### Points de contrôle et retour en arrière

| Aspect | Détail |
| --- | --- |
| Création | À chaque prompt qui démarre un tour ; les 100 plus récents sont conservés |
| Restauration | Code et conversation, ou l'un des deux seulement |
| Résumé | À partir d'ici ou jusqu'ici ; fichiers inchangés |
| Non suivi | Modifications de fichiers par Bash, la plupart des modifications de sous-agents, modifications faites hors de la session |

Pour aller plus loin : [Checkpoints & Rewind](/docs/claude-code/checkpoints-and-rewind).

### Modes de permission

| Mode | Ce qui s'exécute sans demander |
| --- | --- |
| `default` | Lectures uniquement. Affiché comme Manual |
| `acceptEdits` | Lectures, modifications de fichiers, commandes courantes du système de fichiers |
| `plan` | Lectures, plus les commandes approuvées par le classifieur |
| `auto` | Tout, avec des contrôles de sécurité en arrière-plan |
| `dontAsk` | Lectures et outils pré-approuvés ; le reste est refusé |
| `bypassPermissions` | Tout. Conteneurs et VM isolés uniquement |

`Shift+Tab` parcourt `default`, `acceptEdits` et `plan`, puis `bypassPermissions` et `auto` s'ils sont activés. Les règles de refus bloquent dans tous les modes. À partir de la v2.1.283, le mode de départ intégré des sessions interactives en terminal est `auto` ; définissez `permissions.defaultMode` pour le changer.

Pour aller plus loin : [Permissions & Permission Modes](/docs/claude-code/permissions).

### Plan mode

| Aspect | Détail |
| --- | --- |
| Autorise | Lectures, commandes shell d'exploration, un plan écrit |
| Bloque | Modifications de votre code source jusqu'à ce que vous approuviez le plan |
| Commandes | Examinées par le classifieur, ou soumises à confirmation si elles sortent de l'ensemble en lecture seule |
| Non appliqué | Dans une session interactive en terminal où bypass permissions est disponible |

Pour aller plus loin : [Plan Mode](/docs/claude-code/plan-mode).

### Hooks

| Événement ou aspect | Détail |
| --- | --- |
| À configurer dans | `hooks` dans un fichier de réglages ; `/hooks` les liste |
| `SessionStart` | Une session démarre ou reprend |
| `UserPromptSubmit` | Un prompt est soumis, avant traitement |
| `PreToolUse` | Avant l'exécution d'un appel d'outil ; peut le bloquer |
| `PostToolUse` | Après la réussite d'un appel d'outil |
| `Stop` | Claude termine sa réponse |
| Entrée | Données de l'événement en JSON sur l'entrée standard |
| Codes de sortie | 0 : aucune objection. 2 : bloquer l'action quand l'événement le permet ; stderr donne la raison |

Pour aller plus loin : [Hooks: Deterministic Automation](/docs/claude-code/hooks).

### Mémoire et CLAUDE.md

| Fichier ou syntaxe | Ce qu'il fait |
| --- | --- |
| `./CLAUDE.md` | Instructions du projet, partagées via git |
| `./CLAUDE.local.md` | Notes personnelles du projet ; à ajouter à `.gitignore` |
| `~/.claude/CLAUDE.md` | Vos préférences, dans tous les projets |
| `.claude/rules/*.md` | Règles par thème, éventuellement limitées par `paths:` |
| `@path/to/file` | Importer dans CLAUDE.md, jusqu'à quatre niveaux de profondeur |
| `MEMORY.md` | Index de la mémoire automatique écrit par Claude ; les 200 premières lignes ou 25 Ko sont chargés |

Pour aller plus loin : [CLAUDE.md & Memory Files](/docs/claude-code/claude-md).

## Sources et lectures complémentaires

Chaque section a été vérifiée dans ces pages officielles le 2026-10-13 :

- [CLI reference](https://code.claude.com/docs/en/cli-reference) — démarrer et reprendre des sessions, options sans interface
- [Run Claude Code programmatically](https://code.claude.com/docs/en/headless) — `-p`, formats de sortie, `--bare`, champs du résultat JSON et codes de sortie
- [Settings files and precedence](https://code.claude.com/docs/en/settings) — les cinq sources de réglages, leur ordre, la fusion des listes
- [Explore the .claude directory](https://code.claude.com/docs/en/claude-directory) — `.mcp.json` et les autres emplacements de fichiers
- [Commands](https://code.claude.com/docs/en/commands) — commandes en session
- [Interactive mode](https://code.claude.com/docs/en/interactive-mode) — raccourcis clavier et préfixes de saisie
- [Checkpointing](https://code.claude.com/docs/en/checkpointing) — ce que capture un point de contrôle, le menu de retour en arrière, les limites
- [Choose a permission mode](https://code.claude.com/docs/en/permission-modes) — les six modes, le cycle `Shift+Tab`, le Plan Mode
- [Hooks reference](https://code.claude.com/docs/en/hooks) et [Automate actions with hooks](https://code.claude.com/docs/en/hooks-guide) — événements, emplacements, codes de sortie
- [How Claude remembers your project](https://code.claude.com/docs/en/memory) — emplacements de CLAUDE.md, règles, imports, mémoire automatique

## Ensuite

- [The claude CLI: Flags That Change Outcomes](/docs/claude-code/cli-flags) — le raisonnement derrière les options de l'aide-mémoire
- [Permissions & Permission Modes](/docs/claude-code/permissions) — choisir un mode en connaissance de cause
- [Hooks: Deterministic Automation](/docs/claude-code/hooks) — transformer une habitude en garantie

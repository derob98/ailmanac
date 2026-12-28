# Dépanner Claude Code

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-code/troubleshooting · AILmanac (CC BY 4.0) · last verified 2026-12-21

Du symptôme à la solution : blocages, mémoire élevée, recherche en panne, thrashing de la compaction et terminaux illisibles.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={["Orienter n'importe quel problème de Claude Code vers sa solution en une étape, grâce à un tableau de symptômes", "Exécuter les deux commandes de diagnostic qui règlent la plupart des problèmes d'installation avant de déboguer à la main", "Isoler si la vraie cause est un plugin, un serveur MCP ou un hook", "Corriger les quatre pannes classiques à l'exécution : mémoire élevée, blocages, thrashing de la compaction et recherche qui ne trouve rien", "Rassembler les bonnes preuves avant de signaler un bug"]} />

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
Les commandes, options et variables d'environnement de cette page sont vérifiées par rapport à la documentation officielle de dépannage de Claude Code. Les diagnostics évoluent d'une version à l'autre — vérifiez-y une option précise avant de vous y fier.
</VerifyNote>

## L'idée essentielle

Presque tous les problèmes de Claude Code sont de deux sortes, et leurs solutions n'ont rien à voir :

- **Votre configuration est mauvaise** — un plugin, un serveur MCP, un hook, un fichier de réglages, un binaire manquant. La solution relève de la *configuration*.
- **La session est sous tension** — la fenêtre de contexte est pleine, un fichier énorme a fait exploser la mémoire, le terminal n'arrive pas à afficher. La solution relève de l'*hygiène*.

C'est en devinant de quel cas il s'agit qu'on perd un après-midi. Le tableau ci-dessous évite de deviner.

:::tip[Un autre genre de « bizarre » ?]
Cette page traite de l'**outil** qui se comporte mal — il ne démarre pas, il se bloque, la recherche ne trouve rien. Si c'est le **modèle** qui se comporte mal — il a inventé un fait, oublié une consigne, refusé quelque chose de raisonnable —, c'est une autre page : [Pourquoi Claude a-t-il fait ça ?](/docs/contribute/troubleshooting)
:::

## Commencez ici : symptôme → où aller

Trouvez votre symptôme. Ne lisez pas le reste de la page.

| Symptôme | Où aller |
|---|---|
| `command not found`, échec d'installation, `EACCES`, erreurs de PATH ou de TLS | [Officiel : installation et connexion](https://code.claude.com/docs/en/troubleshoot-install) |
| Boucles de connexion, erreurs OAuth, `403 Forbidden`, « organization disabled » | [Officiel : connexion et authentification](https://code.claude.com/docs/en/troubleshoot-install#login-and-authentication) |
| Réglages non appliqués, hooks qui ne se déclenchent pas, serveurs MCP qui ne se chargent pas | [Isoler votre configuration](#isoler-votre-configuration) ci-dessous |
| `API Error: 5xx`, `529 Overloaded`, `429`, erreurs de validation | [Erreurs et limites de débit](/docs/api/errors-and-rate-limits) |
| `model not found` / « you may not have access to it » | [Modèles actuels et tarifs](/docs/whats-new/models-and-pricing) |
| VS Code ou JetBrains ne détecte pas Claude | [Intégrations IDE](/docs/claude-code/ide-integrations) |
| CPU ou mémoire élevés | [Mémoire et CPU](#mémoire-et-cpu) ci-dessous |
| Blocages, gels, absence de réponse | [Blocages et gels](#blocages-et-gels) ci-dessous |
| `Autocompact is thrashing` | [Thrashing de la compaction](#thrashing-de-la-compaction) ci-dessous |
| Recherche, `@file`, agents ou skills qui ne trouvent pas les fichiers | [La recherche ne trouve rien](#la-recherche-ne-trouve-rien) ci-dessous |
| Carrés, traînées ou mauvais glyphes dans un terminal d'IDE | [Texte du terminal illisible](#texte-du-terminal-illisible) ci-dessous |

## Les deux commandes à lancer d'abord

Avant de déboguer à la main, lancez le bilan intégré. Il diagnostique votre installation, vos réglages, vos extensions et l'usage du contexte — et propose des correctifs qu'il peut appliquer après votre confirmation.

<Steps items={[{title: "Lancer le bilan depuis une session", body: "/doctor (son alias est /checkup) inspecte votre installation, vos réglages, vos extensions et l'usage du contexte, puis propose d'appliquer les correctifs possibles. Cela suffit à résoudre la plupart des problèmes d'installation."}, {title: "Si Claude Code ne démarre même pas, le lancer depuis le shell", body: "claude doctor fait le même bilan hors session, de sorte qu'une configuration cassée ne peut pas bloquer l'outil censé la diagnostiquer."}, {title: "Si le problème sent l'outil ou le connecteur, vérifier MCP à part", body: "/mcp affiche l'état en direct de chaque serveur MCP configuré — le moyen le plus rapide de voir si un serveur a échoué au chargement plutôt que mal fonctionné."}]} />

<PromptCard title="Diagnostiquer une installation cassée">{`# inside a session
/doctor

# if the session won't start at all
claude doctor

# check MCP server status
/mcp`}</PromptCard>

## Isoler votre configuration

Si des réglages ne s'appliquent pas, si des hooks ne se déclenchent pas ou si quelque chose est simplement *de travers*, la question n'est jamais « qu'est-ce qui est cassé », mais **laquelle de vos personnalisations est cassée**. On y répond en les retirant toutes d'un coup.

`--safe-mode` démarre Claude Code avec toutes les personnalisations désactivées : aucun plugin, aucun serveur MCP, aucun hook.

<PromptCard title="Tester avec une configuration propre">{`claude --safe-mode`}</PromptCard>

On obtient ainsi un résultat binaire net :

```mermaid
flowchart TD
  A[Problem appears in normal mode] --> B{Still there in --safe-mode?}
  B -->|Yes| C[Not your config.<br/>It's Claude Code, the model, or your environment]
  B -->|No| D[One of your customizations causes it.<br/>Re-enable them one at a time]
  D --> E[Plugin? MCP server? Hook?]
```

Une fois établi qu'il s'agit d'une personnalisation, procédez par dichotomie : réactivez-les par groupes jusqu'au retour du problème. Les suspects, à peu près par ordre de fréquence, sont les [serveurs MCP](/docs/claude-code/mcp), les [hooks](/docs/claude-code/hooks), les [plugins](/docs/claude-code/plugins-marketplaces) et les [réglages](/docs/claude-code/settings).

<Callout type="tip" items={["--safe-mode est aussi le bon premier réflexe face à une lenteur mystérieuse, pas seulement face à une vraie panne. Un serveur MCP bavard est une cause très fréquente des deux."]} />

## Mémoire et CPU

Claude Code fonctionne avec la plupart des environnements mais peut consommer de vraies ressources sur de gros dépôts. Suivez ces étapes dans l'ordre — elles sont classées de la moins coûteuse à la plus coûteuse.

<Steps items={[{title: "Compacter régulièrement", body: "Lancez /compact pour réduire le contexte. Une fenêtre de contexte gonflée est la cause la plus courante d'une session lourde. Voir /docs/claude-code/context-management."}, {title: "Redémarrer entre deux grosses tâches", body: "Fermez et relancez Claude Code quand vous passez à un travail sans rapport, plutôt que de laisser un seul processus accumuler l'état d'un après-midi entier."}, {title: "Masquer les gros répertoires de build", body: "Ajoutez les sorties de build, les caches et les dépendances embarquées à .gitignore pour qu'elles n'entrent jamais dans une recherche ou une lecture."}, {title: "Écarter vos personnalisations", body: "Redémarrez avec claude --safe-mode. Si l'utilisation baisse, un plugin, un serveur MCP ou un hook en est la source — procédez par dichotomie à partir de là."}, {title: "Si la mémoire reste élevée, capturer des preuves", body: "Lancez /heapdump pour écrire un instantané du tas JavaScript et une ventilation de la mémoire dans ~/Desktop (ou votre répertoire personnel sous Linux sans dossier Desktop). La commande est masquée du menu des commandes, tapez donc son nom complet."}]} />

Si le tas d'une session dépasse 2,5 Go, Claude Code affiche un avertissement critique d'utilisation mémoire. Le remède est de redémarrer et de lancer `claude --continue`, qui reprend la conversation dans un processus neuf ; hors rendu plein écran, `/compact` libère aussi de la mémoire. L'avertissement disparaît quand l'utilisation repasse sous 2,5 Go.

La ventilation de `/heapdump` indique la taille résidente (resident set size), le tas JS, les tampons de tableaux et la mémoire native non attribuée. Ce découpage est la partie utile : il vous dit si la croissance est dans les objets JavaScript ou plus bas, dans le code natif. Pour inspecter ce qui retient la mémoire, ouvrez le fichier `.heapsnapshot` dans Chrome DevTools sous **Memory → Load**.

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
`/heapdump` écrit `<session-id>.heapsnapshot` et `<session-id>-diagnostics.json` dans `~/Desktop`, avec repli sur le répertoire personnel sur les systèmes Linux sans dossier Desktop. Pour signaler un problème de mémoire, joignez **uniquement** le fichier `-diagnostics.json` : le `.heapsnapshot` contient toutes les chaînes du processus, dont l'intégralité de votre conversation et vos identifiants, ne le publiez donc jamais dans une issue publique.
</VerifyNote>

## Blocages et gels

Si Claude Code cesse de répondre :

<Steps items={[{title: "Annuler l'opération en cours", body: "Appuyez sur Ctrl+C. Cela interrompt ce qui s'exécute sans tuer la session."}, {title: "Si rien ne répond, fermer le terminal", body: "Fermez le terminal et relancez. Cela paraît brutal, mais ça ne l'est pas."}, {title: "Reprendre là où vous en étiez", body: "Lancez claude --resume dans le MÊME répertoire. Le redémarrage ne fait pas perdre votre conversation — la transcription survit au processus."}]} />

<Callout type="tip" items={["La peur de perdre une longue conversation est la raison pour laquelle on attend la fin d'un blocage au lieu de tuer le processus. Ne le faites pas — claude --resume dans le même répertoire ramène la session."]} />

## Thrashing de la compaction

Cette erreur semble alarmante et constitue en réalité une *protection* :

```
Autocompact is thrashing: the context refilled to the limit...
```

Elle signifie que la compaction automatique a **réussi** — puis qu'un fichier ou une sortie d'outil a aussitôt rempli toute la fenêtre de contexte, plusieurs fois de suite. Claude Code cesse de réessayer plutôt que de brûler des appels d'API dans une boucle qui n'avance pas.

La cause est presque toujours un seul élément surdimensionné lu en entier. Choisissez la solution qui correspond à votre situation :

| Situation | Solution |
|---|---|
| Un seul fichier énorme est en cause | Demandez à Claude de lire une plage de lignes ou une seule fonction plutôt que le fichier entier |
| Le contexte contient une grosse sortie dont vous n'avez plus besoin | `/compact` avec un point de focalisation qui l'écarte |
| La grosse lecture est vraiment nécessaire | Déplacez-la dans un [sous-agent](/docs/claude-code/subagents) pour qu'elle consomme une fenêtre de contexte séparée |
| `/autocompact` affiche `auto (400k tokens)` sur un modèle à contexte 1M | Lancez `/autocompact 1M` pour élargir la fenêtre d'auto-compaction, puis renvoyez votre prompt |
| La conversation précédente n'a plus d'importance | `/clear` |

<PromptCard title="Compacter avec un focus qui écarte le superflu">{`/compact keep only the plan and the diff`}</PromptCard>

L'option du sous-agent est celle qu'on oublie, et c'est souvent la meilleure : un sous-agent lit le fichier géant dans *son* contexte et ne renvoie que la conclusion au vôtre. Voir [Gestion du contexte](/docs/claude-code/context-management) et [Sous-agents](/docs/claude-code/subagents).

## La recherche ne trouve rien

Si l'outil de recherche, les mentions `@file`, les agents personnalisés ou les skills personnalisés ne trouvent pas des fichiers que vous savez présents, c'est probablement que le binaire `ripgrep` fourni ne peut pas s'exécuter sur votre système. La solution est d'installer le `ripgrep` de votre plateforme et d'indiquer à Claude Code de l'utiliser.

<Steps items={[{title: "Installer ripgrep pour votre plateforme", body: "macOS : brew install ripgrep — Ubuntu/Debian : sudo apt install ripgrep — Alpine : apk add ripgrep — Arch : pacman -S ripgrep — Windows : winget install BurntSushi.ripgrep.MSVC"}, {title: "Dire à Claude Code de cesser d'utiliser le binaire fourni", body: "Définissez USE_BUILTIN_RIPGREP=0 dans votre environnement. Sans cette étape, installer ripgrep ne change rien."}, {title: "Vérifier", body: "Relancez la recherche ou la mention @file qui échouait. Lancez /doctor si le résultat reste vide."}]} />

<PromptCard title="Réparer la recherche sur macOS">{`brew install ripgrep
export USE_BUILTIN_RIPGREP=0`}</PromptCard>

### L'exception WSL

Sous WSL, des résultats de recherche incomplets ne viennent généralement **pas** d'un binaire cassé. Lire à travers la frontière entre systèmes de fichiers Windows et Linux entraîne une pénalité de performance disque, si bien que la recherche renvoie moins de correspondances que prévu. La recherche fonctionne toujours — elle livre simplement moins.

<Callout type="warning" items={["Sous WSL, claude doctor indique que la recherche est OK même quand les résultats sont incomplets. Un bilan au vert n'exclut pas ce cas — c'est précisément ce qui le rend difficile à diagnostiquer."]} />

Trois issues, de la meilleure à la moins bonne : déplacer le projet sur le système de fichiers Linux (`/home/`) plutôt que sur `/mnt/c/` ; exécuter Claude Code nativement sous Windows plutôt que via WSL ; ou restreindre vos recherches pour que moins de fichiers soient parcourus — « Cherche la logique de validation JWT dans le paquet auth-service » vaut mieux que « trouve le code d'authentification ».

## Texte du terminal illisible

Des caractères affichés sous forme de carrés, de traînées ou de mauvais glyphes dans le terminal intégré de VS Code, Cursor ou Devin Desktop relèvent d'un problème de **rendu GPU**, pas de police ni d'encodage.

<PromptCard title="Corriger les glyphes illisibles dans un terminal d'IDE">{`/terminal-setup`}</PromptCard>

Cela règle `terminal.integrated.gpuAcceleration` sur `"off"`. Vous pouvez le définir à la main dans les réglages de votre éditeur et recharger la fenêtre — même résultat.

## Les grands tableaux sont tronqués

Un tableau Markdown de plus de 200 lignes s'affiche avec ses 200 premières lignes suivies d'une ligne `… N more rows not shown`. C'est **uniquement une limite d'affichage** — le tableau complet reste dans la conversation, et `/copy` copie chaque ligne. Pour un tableau trop grand pour être lu dans un terminal, demandez à Claude de l'écrire dans un fichier.

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
La limite d'affichage de 200 lignes est apparue dans Claude Code v2.1.208. Auparavant, toutes les lignes étaient affichées, si bien que reprendre une session contenant un très grand tableau pouvait se figer pendant le nouveau rendu.
</VerifyNote>

## Rédiger un bon rapport de bug

Si rien ici ne correspond, signalez le problème — mais apportez des preuves. Un rapport qui dit « c'est lent » n'aboutit à rien ; celui qui contient une ventilation `/heapdump` et un résultat `--safe-mode` se fait corriger.

<Steps items={[{title: "Lancer /doctor et /mcp", body: "Notez ce que dit le bilan et quels serveurs MCP sont réellement chargés. La moitié des bugs signalés trouvent leur réponse ici."}, {title: "Noter si --safe-mode change quelque chose", body: "Ce seul fait indique à un mainteneur s'il doit regarder Claude Code ou vos personnalisations. C'est la ligne la plus précieuse de votre rapport."}, {title: "Joindre les artefacts pour les problèmes de ressources", body: "Pour les problèmes de mémoire, joignez uniquement le fichier -diagnostics.json écrit par /heapdump. Gardez le .heapsnapshot privé : il contient toute votre conversation et tous les identifiants présents en mémoire."}, {title: "Envoyer", body: "Utilisez /feedback dans Claude Code pour signaler directement à Anthropic, ou consultez d'abord github.com/anthropics/claude-code pour un problème connu."}]} />

<Callout type="takeaways" items={["Lancez d'abord /doctor (alias /checkup) — depuis le shell avec claude doctor si la session ne démarre pas. Il diagnostique l'installation, les réglages, les extensions et l'usage du contexte, et peut appliquer des correctifs.", "claude --safe-mode désactive toutes les personnalisations d'un coup. Savoir si le problème y survit est l'information la plus instructive que vous puissiez réunir.", "Mémoire élevée : /compact, redémarrer entre deux tâches, mettre les répertoires de build dans .gitignore, puis --safe-mode, puis /heapdump comme preuve.", "Un blocage n'est pas une conversation perdue — Ctrl+C, puis redémarrer le terminal, puis claude --resume dans le même répertoire.", "Le thrashing de l'autocompact signifie qu'une seule lecture surdimensionnée remplit de nouveau la fenêtre. Lisez par morceaux, faites /compact avec un focus ou déléguez la lecture à un sous-agent.", "Une recherche qui ne trouve rien signifie généralement que le ripgrep fourni ne peut pas s'exécuter : installez le ripgrep de votre plateforme ET définissez USE_BUILTIN_RIPGREP=0. Sous WSL, c'est plutôt une pénalité de frontière entre systèmes de fichiers — et claude doctor indique quand même que la recherche est OK."]} />

<Quiz title="Testez-vous" questions={[{q: "Les hooks ne se déclenchent pas et les réglages semblent ignorés. Quelle est la chose la plus instructive à essayer ?", options: ["Réinstaller Claude Code", "Lancer claude --safe-mode et voir si le problème survit", "Supprimer votre CLAUDE.md"], answer: 1, explain: "--safe-mode désactive toutes les personnalisations d'un coup. Si le problème disparaît, un de vos plugins, serveurs MCP ou hooks en est la cause et vous pouvez procéder par dichotomie. S'il survit, votre configuration n'est pas en cause — ce qui est tout aussi utile à savoir."}, {q: "Claude Code se bloque en pleine tâche et Ctrl+C ne sert à rien. Vous fermez le terminal. Que devient votre conversation ?", options: ["Elle est perdue — c'est pourquoi il vaut mieux attendre la fin des blocages", "Elle survit — lancez claude --resume dans le même répertoire", "Elle n'est sauvegardée que si vous avez lancé /compact avant"], answer: 1, explain: "Le redémarrage ne fait pas perdre votre conversation. Lancez claude --resume dans le MÊME répertoire pour reprendre la session. La peur de perdre la transcription est précisément la raison pour laquelle on attend inutilement la fin des blocages."}, {q: "Vous voyez 'Autocompact is thrashing: the context refilled to the limit...'. Que s'est-il réellement passé ?", options: ["La compaction a échoué et le contexte est corrompu", "La compaction a réussi, mais un fichier ou une sortie d'outil a aussitôt rempli la fenêtre plusieurs fois de suite", "Votre forfait n'a plus de tokens"], answer: 1, explain: "La compaction a réussi — puis quelque chose de surdimensionné a rempli le contexte à plusieurs reprises. Claude Code cesse de réessayer pour ne pas brûler des appels d'API dans une boucle qui n'avance pas. Corrigez la lecture surdimensionnée : découpez-la, faites /compact avec un focus ou déplacez-la dans un sous-agent."}, {q: "Vous avez installé ripgrep avec brew parce que les mentions @file ne trouvaient rien, mais la recherche reste en panne. Qu'avez-vous oublié ?", options: ["Vous devez redémarrer votre machine", "Vous devez aussi définir USE_BUILTIN_RIPGREP=0 pour que Claude Code utilise votre binaire plutôt que celui qui est fourni", "brew installe la mauvaise version — utilisez apt"], answer: 1, explain: "Installer ripgrep seul ne change rien. Vous devez définir USE_BUILTIN_RIPGREP=0 dans votre environnement pour dire à Claude Code d'utiliser le binaire de votre plateforme plutôt que celui fourni, qui ne pouvait pas s'exécuter."}, {q: "Sous WSL, la recherche renvoie moins de correspondances que prévu mais claude doctor indique que la recherche est OK. Que se passe-t-il ?", options: ["doctor ment — le binaire ripgrep est cassé", "Lire à travers la frontière entre systèmes de fichiers Windows et Linux entraîne une pénalité disque, si bien que la recherche livre moins tout en fonctionnant", "Votre projet est trop gros pour être indexé"], answer: 1, explain: "Sous WSL, les pénalités de lecture entre systèmes de fichiers font que la recherche renvoie moins de résultats que sur un système de fichiers natif. Elle fonctionne quand même, donc doctor la signale comme OK — ce qui la rend difficile à repérer. Déplacez le projet dans /home/, exécutez-le nativement sous Windows ou lancez des recherches plus ciblées."}]} />

## Pour aller plus loin

- [La CLI claude : les options qui changent le résultat](/docs/claude-code/cli-flags) — en quoi `--safe-mode`, `--bare` et `--restricted` diffèrent, et lequel isole quoi
- [Pourquoi Claude a-t-il fait ça ?](/docs/contribute/troubleshooting) — dépanner le comportement du *modèle* plutôt que celui de l'outil
- [Gestion du contexte](/docs/claude-code/context-management) — `/compact` contre `/clear`, et garder les sessions légères
- [Erreurs et limites de débit](/docs/api/errors-and-rate-limits) — `429`, `529` et stratégie de nouvelle tentative côté API
- [Coût en tokens de MCP](/docs/claude-code/mcp-token-cost) — quand un serveur connecté est discrètement le problème

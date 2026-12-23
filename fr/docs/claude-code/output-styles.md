# Styles de sortie

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-code/output-styles · AILmanac (CC BY 4.0) · last verified 2026-08-31

Modifiez le ton, la verbosité et le comportement pédagogique de Claude Code.

<LevelBadge level="intermediate" />

<VerifyNote lastVerified="2026-08-31" source="https://code.claude.com/docs/en/output-styles">
Les styles intégrés, le mécanisme exact de changement et le format de fichier des styles personnalisés peuvent évoluer d'une version à l'autre. Vérifiez dans la documentation officielle (la documentation de Claude Code est passée de `docs.anthropic.com` à `code.claude.com`). **Concise** a rejoint la liste des styles intégrés dans la v2.1.237 (semaine 34, 17–21 août 2026) ; le champ de frontmatter `force-for-plugin` et la règle du « répertoire le plus proche » pour les styles de projet imbriqués sont arrivés dans la même période.
</VerifyNote>

<Callout type="objectives" items={[
  "Ce qu'est un style de sortie — et en quoi il diffère d'un changement de ce que Claude sait",
  "Les cinq styles intégrés : Default, Proactive, Concise, Explanatory, Learning",
  "Comment changer de style avec /config — et pourquoi il faut une nouvelle session",
  "Comment écrire votre propre style sous forme de fichier Markdown (y compris le champ force-for-plugin réservé aux plugins)",
  "Pourquoi les styles de sortie s'appliquent à la conversation principale mais PAS aux sous-agents — avec fork comme seule exception",
  "Quand choisir un style de sortie plutôt que CLAUDE.md, --append-system-prompt ou les instructions personnalisées de Claude.ai"
]} />

Les **styles de sortie** changent *la façon dont* Claude Code communique — son rôle, son ton, sa verbosité et le fait qu'il explique ou non son raisonnement — en modifiant directement le prompt système. Ils changent *la façon dont* Claude répond, pas *ce qu'il sait*. Utilisez-en un quand vous redemandez la même voix ou le même format à chaque tour.

## Pourquoi les utiliser

- **S'adapter à votre workflow.** Concis et orienté action quand vous allez vite ; explicatif quand vous apprenez.
- **Mode pédagogique.** Certains styles ajoutent des commentaires éducatifs — idéal pour découvrir une base de code ou une technique.
- **Cohérence.** Choisissez un style une fois, et chaque session se lit comme vous l'aimez.

## Les styles intégrés

Claude Code en propose cinq :

| Style | Ce qu'il fait | Longueur des réponses vs Default |
|---|---|---|
| **Default** | Le prompt système standard d'ingénierie logicielle — efficace, orienté action. | — |
| **Proactive** | Exécute immédiatement et fait des hypothèses raisonnables au lieu de s'arrêter pour les décisions courantes. Consigne d'exécution autonome plus forte que le mode auto, mais vous voyez toujours les demandes d'autorisation avant l'exécution des outils. | À peu près identique |
| **Concise** | Commence par le résultat, supprime préambule et narration, garde les réponses courtes par défaut tout en menant le travail d'ingénierie aussi rigoureusement que Default. Demandez une explication et Claude répond en détail. Les rapports d'erreur, les avertissements de sécurité et les confirmations d'actions destructrices restent complets dans tous les cas. Nécessite la **v2.1.237+**. | Plus courtes |
| **Explanatory** | Ajoute des « Insights » pédagogiques entre les étapes, expliquant les choix d'implémentation et les motifs de la base de code. | Plus longues |
| **Learning** | Collaboratif, apprentissage par la pratique : partage des Insights *et* vous demande d'écrire vous-même de petits morceaux, en laissant des marqueurs `[TODO(human)]` dans votre code. | Les plus longues |

<Callout type="warning" items={[
  "Explanatory et Learning produisent par conception des réponses plus longues et coûtent plus de tokens de sortie que Default.",
  "Concise fait l'inverse — des réponses plus courtes par défaut — mais ne raccourcit jamais les rapports d'erreur, les avertissements de sécurité ni les confirmations d'actions destructrices."
]} />

<Flashcards cards={[
  { front: "Default", back: "Le prompt système standard d'ingénierie logicielle — efficace, orienté action." },
  { front: "Proactive", back: "Exécute immédiatement et fait des hypothèses raisonnables au lieu de s'arrêter pour les décisions courantes. Consigne autonome plus forte que le mode auto, mais vous voyez toujours les demandes d'autorisation avant l'exécution des outils." },
  { front: "Concise (v2.1.237+)", back: "Commence par le résultat, supprime préambule et narration, garde les réponses courtes par défaut — mais mène le travail d'ingénierie aussi rigoureusement que Default, et ne raccourcit jamais les rapports d'erreur, les avertissements de sécurité ni les confirmations d'actions destructrices." },
  { front: "Explanatory", back: "Ajoute des « Insights » pédagogiques entre les étapes, expliquant les choix d'implémentation et les motifs de la base de code." },
  { front: "Learning", back: "Collaboratif, apprentissage par la pratique : partage des Insights ET vous demande d'écrire vous-même de petits morceaux, en laissant des marqueurs [TODO(human)] dans votre code." }
]} />

## Comment changer de style

Lancez `/config` et choisissez un style sous **Output style**. Votre choix est enregistré dans `.claude/settings.local.json` au niveau du projet. Pour le définir sans passer par le menu, modifiez le champ `outputStyle` dans n'importe quel fichier de paramètres.

<Steps items={[
  { title: "Ouvrir le menu de configuration", body: "Lancez /config dans votre session et repérez l'option Output style." },
  { title: "Choisir un style", body: "Sélectionnez Default, Proactive, Concise, Explanatory ou Learning. Votre choix est enregistré dans .claude/settings.local.json au niveau du projet." },
  { title: "Ou le définir directement", body: "Évitez le menu en modifiant le champ outputStyle dans n'importe quel fichier de paramètres (voir le JSON ci-dessous)." },
  { title: "Démarrer une nouvelle session", body: "Le style fait partie du prompt système, lu une seule fois au démarrage de la session — lancez /clear ou ouvrez une nouvelle session pour qu'il prenne effet." }
]} />

```json
{
  "outputStyle": "Explanatory"
}
```

:::warning[Un changement exige une nouvelle session]
Le style de sortie fait partie du prompt système, que Claude Code lit **une seule fois au démarrage de la session**. Un changement ne prend effet qu'après `/clear` ou dans une nouvelle session. (La commande autonome `/output-style` a été supprimée dans la v2.1.91 — utilisez `/config` ou le paramètre ci-dessus.)
:::

## Où les styles de sortie s'appliquent — et où non

Les styles de sortie modifient le prompt système de la conversation **principale**. Cela a une portée précise :

- **Les sous-agents ont leur propre prompt système**, ils n'héritent donc pas de votre style de sortie. Si vous lancez un agent Explainer au style Concise, le *sous-agent* utilise toujours ses propres instructions.
- **`/fork` est la seule exception.** Une conversation parallèle dérivée copie l'intégralité du prompt système du parent et conserve donc *bien* votre style.
- Les styles personnalisés **abandonnent les instructions de codage intégrées**, sauf si vous définissez `keep-coding-instructions: true`. C'est pourquoi un style « pur assistant d'écriture » cesse de se comporter en ingénieur — et pourquoi un style « diagrammes d'abord » a besoin de ce drapeau pour continuer à coder.

## Créer un style personnalisé

Un style personnalisé est un fichier Markdown : un frontmatter, puis les instructions à ajouter au prompt système. Enregistrez-le à l'un des trois niveaux ; le nom du fichier devient le nom du style, sauf si vous définissez `name` :

- **Utilisateur** — `~/.claude/output-styles/`
- **Projet** — `.claude/output-styles/` (charge depuis *chaque* `.claude/output-styles/` entre votre répertoire de travail et la racine du dépôt ; quand deux niveaux définissent le même nom de style, **celui qui est le plus proche de votre répertoire de travail l'emporte** — idéal pour les monorepos où un paquet remplace la valeur par défaut de l'espace de travail)
- **Politique gérée** — `.claude/output-styles/` dans le répertoire des paramètres gérés

Les [plugins](/docs/claude-code/plugins-marketplaces) peuvent aussi livrer des styles dans un répertoire `output-styles/`.

<PromptCard title="Exemple de style personnalisé — Diagrammes d'abord">{`---
name: Diagrams first
description: Lead every explanation with a diagram
keep-coding-instructions: true
---

When explaining code, architecture, or data flow, start with a Mermaid
diagram showing the structure, then explain in prose.`}</PromptCard>

<Callout type="tip" items={[
  "Définissez keep-coding-instructions: true quand vous ne changez que la FAÇON dont Claude communique mais voulez qu'il continue à coder normalement.",
  "Omettez-le (valeur par défaut) quand Claude ne fait pas du tout d'ingénierie logicielle — par exemple un assistant d'écriture ou d'analyse de données — pour que les instructions de codage intégrées soient supprimées."
]} />

### Champs de frontmatter

| Champ | Rôle | Valeur par défaut |
|---|---|---|
| `name` | Nom du style si vous ne voulez pas reprendre celui du fichier. | Nom du fichier |
| `description` | Affiché dans le sélecteur de `/config`. | Aucune |
| `keep-coding-instructions` | Conserver les instructions d'ingénierie logicielle intégrées de Claude Code. Mettez `true` quand vous ne changez que la présentation. | `false` |
| `force-for-plugin` | **Styles de plugin uniquement.** Applique automatiquement ce style dès que le plugin est activé, en remplaçant le paramètre `outputStyle` de l'utilisateur. Si plusieurs plugins activés le définissent, le premier chargé l'emporte. | `false` |

<Callout type="warning" items={[
  "force-for-plugin est puissant et facile à mal utiliser — il remplace silencieusement le style choisi par l'utilisateur. Ne l'utilisez que si le plugin ne peut vraiment pas fonctionner avec Default (par exemple un changement de rôle complet comme « agis comme un agent de support client ») et documentez-le clairement dans le README du plugin."
]} />

## Styles de sortie vs CLAUDE.md vs autres leviers

Plusieurs fonctionnalités personnalisent le comportement de Claude Code. Les styles de sortie modifient directement le prompt système et s'appliquent à *chaque* réponse ; les autres ajoutent des instructions ailleurs ou les limitent à une tâche.

| Levier | Fonctionnement | À utiliser quand |
|---|---|---|
| **Style de sortie** | Modifie le prompt système | Vous voulez un autre rôle, ton ou format de réponse par défaut à chaque tour |
| **[CLAUDE.md](/docs/claude-code/claude-md)** | Ajoute un message utilisateur après le prompt système | Claude doit toujours connaître les conventions de votre projet et le contexte de la base de code |
| **`--append-system-prompt`** | Ajoute au prompt système sans rien retirer | Ajout ponctuel pour une seule invocation non interactive |
| **[Sous-agents](/docs/claude-code/subagents)** | Exécute un assistant avec son propre prompt système, modèle et outils | Vous voulez un assistant au périmètre séparé pour une tâche ciblée |
| **[Skills](/docs/claude-code/skills)** | Charge des instructions propres à une tâche quand on l'invoque ou quand c'est pertinent | Vous avez un workflow réutilisable |
| **[Instructions personnalisées](/docs/claude-app/custom-instructions)** | Le cousin de l'application grand public Claude.ai | Vous personnalisez l'application de chat, pas la CLI |

:::tip[Utilisez le bon levier]
Vous voulez que Claude « exécute toujours les tests avant de terminer » ? C'est un **garde-fou CLAUDE.md**, pas un style. Qu'il « explique chaque étape au fil de l'eau » ? C'est un **style de sortie**. Vous voulez ajouter une instruction système ponctuelle pour une seule exécution `-p` ? C'est **`--append-system-prompt`**. Gardez les règles de comportement dans CLAUDE.md et la présentation dans les styles.
:::

<Quiz title="Testez-vous" questions={[
  {
    q: "Que change réellement un style de sortie ?",
    options: [
      "Ce que Claude sait de votre projet",
      "La façon dont Claude communique — rôle, ton, verbosité — en modifiant le prompt système",
      "Le modèle qu'exécute Claude Code",
      "Les demandes d'autorisation avant l'exécution des outils"
    ],
    answer: 1,
    explain: "Les styles de sortie modifient le prompt système pour changer COMMENT Claude répond, pas CE QU'IL sait."
  },
  {
    q: "Quel style intégré laisse des marqueurs [TODO(human)] et vous demande d'écrire de petits morceaux vous-même ?",
    options: ["Default", "Proactive", "Explanatory", "Learning"],
    answer: 3,
    explain: "Learning est le style collaboratif d'apprentissage par la pratique : il partage des Insights et vous demande d'écrire de petits morceaux, en laissant des marqueurs [TODO(human)] dans votre code."
  },
  {
    q: "Vous voulez que Claude commence par le résultat et saute le préambule habituel, tout en prenant au sérieux les erreurs et les confirmations d'actions destructrices. Quel style intégré ?",
    options: ["Default", "Proactive", "Concise", "Explanatory"],
    answer: 2,
    explain: "Concise (v2.1.237+) réduit la narration et le préambule mais préserve explicitement les rapports d'erreur, les avertissements de sécurité et les confirmations d'actions destructrices. Proactive change la façon dont Claude décide, pas la quantité de ce qu'il dit."
  },
  {
    q: "Vous activez Concise, puis lancez un sous-agent. Quel style utilise le sous-agent ?",
    options: [
      "Concise — le sous-agent hérite du style de la session principale",
      "Son propre prompt système — les styles de sortie ne traversent pas vers les sous-agents",
      "Default — chaque sous-agent impose Default",
      "Le dernier style utilisé dans ce projet"
    ],
    answer: 1,
    explain: "Les sous-agents exécutent leur propre prompt système, donc les styles ne s'appliquent qu'à la conversation principale. La seule exception est /fork, qui copie l'intégralité du prompt système du parent et conserve donc le style."
  },
  {
    q: "Après avoir changé le style de sortie, quand prend-il effet ?",
    options: [
      "Immédiatement, au message suivant",
      "Seulement après /clear ou dans une nouvelle session, car le prompt système est lu une seule fois au démarrage",
      "Après le redémarrage de votre ordinateur",
      "Après avoir lancé /output-style"
    ],
    answer: 1,
    explain: "Le style fait partie du prompt système, que Claude Code lit une seule fois au démarrage de la session — un changement ne s'applique donc qu'après /clear ou dans une nouvelle session. La commande autonome /output-style a été supprimée dans la v2.1.91."
  },
  {
    q: "Vous voulez que Claude « exécute toujours les tests avant de terminer ». De quel levier s'agit-il ?",
    options: [
      "Un style de sortie",
      "Un garde-fou CLAUDE.md",
      "Une instruction personnalisée de Claude.ai",
      "Le style intégré Proactive"
    ],
    answer: 1,
    explain: "Les règles de comportement relèvent de CLAUDE.md ; la présentation relève des styles de sortie. « Toujours exécuter les tests » est un garde-fou."
  },
  {
    q: "Quand l'auteur d'un plugin doit-il définir force-for-plugin: true sur un style de sortie fourni ?",
    options: [
      "Toujours — c'est la valeur par défaut polie",
      "Seulement quand le plugin ne peut vraiment pas fonctionner sans le style (par ex. un changement de rôle complet) et que le README le dit",
      "Seulement pour les styles au niveau utilisateur",
      "Jamais — c'est obsolète"
    ],
    answer: 1,
    explain: "force-for-plugin remplace silencieusement le style choisi par l'utilisateur dès que le plugin est activé. Réservez-le aux cas où le plugin ne peut littéralement pas fonctionner avec Default, et documentez-le clairement."
  },
  {
    q: "Vous avez deux styles de niveau projet portant le même nom — l'un dans .claude/output-styles/ à la racine du dépôt, l'autre dans .claude/output-styles/ d'un paquet imbriqué. Vous lancez Claude Code depuis le paquet imbriqué. Lequel l'emporte ?",
    options: [
      "Celui de la racine du dépôt — la portée la plus externe l'emporte toujours",
      "Celui du paquet imbriqué — le répertoire le plus proche de votre répertoire de travail l'emporte",
      "Celui qui a été créé en premier",
      "Aucun — Claude Code refuse en cas de collision de noms"
    ],
    answer: 1,
    explain: "Les styles de projet se chargent depuis chaque .claude/output-styles/ entre votre répertoire de travail et la racine du dépôt, et le répertoire le plus proche du répertoire de travail l'emporte. Pratique pour les monorepos où un paquet remplace la valeur par défaut de l'espace de travail."
  }
]} />

<Callout type="takeaways" items={[
  "Les styles de sortie changent COMMENT Claude communique (rôle, ton, verbosité), pas CE QU'IL sait — ils modifient le prompt système.",
  "Cinq styles intégrés : Default (orienté action), Proactive (exécute avec des hypothèses), Concise (court par défaut, v2.1.237+), Explanatory (Insights), Learning (Insights + marqueurs [TODO(human)]).",
  "Concise raccourcit les réponses mais ne coupe jamais les rapports d'erreur, avertissements de sécurité ni confirmations d'actions destructrices ; Explanatory et Learning coûtent plus de tokens de sortie car leurs réponses sont plus longues.",
  "Les styles s'appliquent à la conversation principale uniquement — les sous-agents utilisent leur propre prompt système. /fork est la seule exception car il copie l'intégralité du prompt du parent.",
  "Changez via /config (enregistré dans .claude/settings.local.json) ou le paramètre outputStyle — un changement exige /clear ou une nouvelle session.",
  "Les styles personnalisés sont des fichiers Markdown avec frontmatter (name, description, keep-coding-instructions et force-for-plugin, réservé aux plugins). Pour les styles de projet imbriqués, le .claude/output-styles/ le plus proche de votre répertoire de travail l'emporte.",
  "Le bon levier pour le bon travail : CLAUDE.md pour les règles de comportement, les styles de sortie pour la présentation, --append-system-prompt pour les invocations ponctuelles."
]} />

## Suite

- [CLAUDE.md et fichiers de mémoire](/docs/claude-code/claude-md)
- [Paramètres et configuration](/docs/claude-code/settings)
- [Sous-agents](/docs/claude-code/subagents)
- [Instructions personnalisées et styles (Claude.ai)](/docs/claude-app/custom-instructions)

# Concevoir un workflow multi-sous-agents

> Source: https://derob98.github.io/ailmanac/fr/docs/walkthroughs/multi-subagent-workflow · AILmanac (CC BY 4.0)

Orchestrez des agents de recherche/implémentation/revue avec des passages de relais et des portes de revue.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Concevoir un pipeline recherche → implémentation → revue où chaque étape a son propre contexte et son propre jeu d'outils",
  "Rédiger des descriptions assez précises pour que l'agent principal délègue au bon sous-agent sans qu'on le lui dise",
  "Ajouter une porte de revue qui reboucle au lieu de se terminer par un tampon automatique",
  "Reconnaître les trois cas où la coordination multi-agents coûte plus qu'elle ne rapporte",
  "Vérifier une exécution terminée à l'aide de quatre signaux qui montrent que le découpage a vraiment fonctionné"
]} />

Les grandes tâches se déroulent mieux quand on les répartit entre des [sous-agents](/docs/claude-code/subagents) spécialisés plutôt que de tout entasser dans un seul contexte. Concevons un pipeline recherche → implémentation → revue.

## La forme

```mermaid
flowchart TD
  G[Goal] --> R[Research subagent
  read-only, explores codebase]
  R --> P[Plan/Implement subagent
  scoped write access]
  P --> V[Review subagent
  read-only, adversarial]
  V -->|issues| P
  V -->|clean| D[Done]
```

Chaque sous-agent a son **propre contexte** et un **jeu d'outils sur mesure** — et seul le *résultat* remonte vers la session principale, qui reste ainsi propre.

## Étape 1 — Définir les agents

Via l'interface `/agents`, définissez-en trois, chacun avec une `description` précise (pour que l'agent principal délègue correctement) et des outils limités :

<Steps items={[
  {title: "researcher — lecture et recherche uniquement", body: "Cartographie le code concerné et renvoie ses constats. Aucun outil d'écriture, ce qui permet de le laisser lire largement en toute sécurité. L'exploration lourde se fait ici, si bien qu'elle n'arrive jamais dans votre contexte principal."},
  {title: "implementer — peut modifier des fichiers et lancer des tests", body: "Reçoit les constats du researcher en entrée : il part donc d'une carte au lieu de relire lui-même la base de code. Accès en écriture limité : moins il peut toucher de fichiers, moins il peut vous surprendre."},
  {title: "reviewer — lecture seule, adversarial", body: "Cherche les bugs, les cas oubliés et les entorses aux conventions. En lecture seule volontairement : un relecteur qui peut corriger ce qu'il trouve cesse de signaler et se met à rapiécer, et vous perdez le signal."}
]} />

Le champ `description` n'est pas de la documentation — c'est la clé de routage que l'agent principal lit pour décider s'il délègue. Des descriptions vagues sont la raison la plus courante pour laquelle un sous-agent que vous avez défini n'est jamais utilisé.

<PromptCard title="Une description de reviewer à laquelle on délègue vraiment">{`Use this agent to review a completed code change adversarially before it ships.
Invoke it after the implementer reports done, and before telling the user the
task is finished. It reads the diff and the surrounding code and reports
problems; it does not fix them.`}</PromptCard>

## Étape 2 — Orchestrer avec des passages de relais

La session principale transmet la sortie de chaque étape à la suivante : recherche → implémentation (à partir de la recherche) → revue (de l'implémentation). Ajoutez une **porte de revue** : si le relecteur trouve des problèmes, on reboucle vers l'implementer avant de conclure.

<PromptCard title="L'instruction de passage de relais qui crée la porte">{`Run this as three stages, and do not skip the gate:

1. Delegate the exploration to the researcher. Wait for its findings.
2. Give those findings to the implementer as its starting context.
   Do not ask it to re-explore.
3. Give the implementer's result to the reviewer. If the reviewer reports
   any issue, hand the issues back to the implementer and review again.
   Only report the task complete after a review that found nothing.`}</PromptCard>

## Étape 3 — Savoir quand NE PAS le faire

:::warning[Le parallèle/multi-agents n'est pas gratuit]
- Les **dépendances séquentielles** (l'implémentation a besoin de la recherche) restent séquentielles — ne dispersez pas là où l'ordre compte.
- Les **écritures sur des fichiers partagés** peuvent entrer en conflit — isolez-les avec des [git worktrees](/docs/claude-code/worktrees) ou sérialisez-les.
- Pour les petites tâches, le surcoût de coordination dépasse le bénéfice. Réservez ce schéma au travail **conséquent et décomposable**.
:::

## Étape 4 — Vérifier

Une bonne exécution multi-agents montre : un contexte principal resté concentré (la lecture lourde s'est faite chez le researcher), une implémentation qui reflète la recherche, et une revue qui a réellement relevé quelque chose (ou validé de façon crédible). Si le relecteur est un tampon automatique, rendez son prompt **adversarial** (« essaie de trouver ce qui ne va pas »).

<Quiz questions={[
  {
    q: "Vous avez défini un sous-agent reviewer, mais sur plusieurs exécutions l'agent principal ne lui délègue jamais. Quelle est la cause la plus probable ?",
    options: [
      "Le reviewer a besoin d'outils d'écriture avant de pouvoir être invoqué",
      "Sa description est trop vague pour servir de clé de routage — l'agent principal lit la description pour décider quand déléguer",
      "Les sous-agents ne peuvent être invoqués que par l'utilisateur avec une commande explicite",
      "Trois sous-agents, c'est plus que ce que le pipeline supporte"
    ],
    answer: 1,
    explain: "La description est ce que l'agent principal lit pour décider s'il délègue : c'est donc une description précise qui fait utiliser un sous-agent. Un reviewer doit rester en lecture seule et adversarial — lui donner des outils d'écriture le pousse à rapiécer au lieu de signaler, et vous perdez le signal."
  },
  {
    q: "Votre tâche est petite : renommer une fonction et mettre à jour ses trois sites d'appel. Faut-il lancer le pipeline recherche/implémentation/revue ?",
    options: [
      "Oui — la porte de revue attrape les erreurs quelle que soit la taille de la tâche",
      "Oui, mais en supprimant l'étape de recherche",
      "Non — pour les petites tâches, le surcoût de coordination dépasse le bénéfice ; ce schéma est fait pour le travail conséquent et décomposable",
      "Non, car les sous-agents ne peuvent pas modifier de fichiers"
    ],
    answer: 2,
    explain: "La coordination multi-agents n'est pas gratuite. La page cite trois cas où l'éviter : les dépendances séquentielles qu'on ne peut pas disperser, les écritures partagées qui peuvent entrer en conflit, et les petites tâches où le surcoût dépasse le gain."
  },
  {
    q: "Deux sous-agents doivent écrire dans les mêmes fichiers en même temps. Quelle est la solution ?",
    options: [
      "Leur donner à tous deux le jeu d'outils complet pour qu'ils résolvent eux-mêmes les conflits",
      "Les isoler avec des git worktrees, ou sérialiser les écritures",
      "Déplacer les écritures dans la session principale",
      "Ajouter un second reviewer pour repérer le conflit après coup"
    ],
    answer: 1,
    explain: "Les écritures sur des fichiers partagés peuvent entrer en conflit. Les remèdes sont l'isolation — un git worktree par agent — ou la sérialisation, pour qu'un seul écrive à la fois. L'erreur, c'est de disperser là où l'ordre compte, pas quelque chose à contourner."
  }
]} />

<Callout type="takeaways" items={[
  "Découpez par contexte et par jeu d'outils, pas seulement par nom de tâche : researcher en lecture seule, implementer en écriture limitée, reviewer en lecture seule et adversarial.",
  "Seul le résultat remonte vers la session principale, et c'est tout l'intérêt — la lecture lourde reste dans le contexte du researcher.",
  "La description est une clé de routage. Une description vague signifie que le sous-agent que vous avez soigneusement défini n'est jamais appelé.",
  "Une porte de revue ne fonctionne que si elle peut reboucler : les problèmes retournent à l'implementer, et la tâche n'est terminée qu'après une revue qui n'a rien trouvé.",
  "Gardez le reviewer en lecture seule. Donnez-lui l'écriture et il corrige au lieu de signaler : vous perdez le signal pour lequel vous l'avez créé.",
  "Évitez ce schéma pour le travail purement séquentiel, pour les écritures partagées en conflit que vous n'avez pas isolées, et pour tout ce qui est petit."
]} />

## Pour aller plus loin

Le même schéma, par programmation, c'est [Créer des agents avec l'API](/docs/api/building-agents) et des surfaces produit comme [Cowork et Agent Teams](/docs/api/cowork-and-agent-teams).

## Suite

- [Sous-agents et agents parallèles](/docs/claude-code/subagents)
- [Git Worktrees](/docs/claude-code/worktrees)
- [Créer des agents avec l'API](/docs/api/building-agents)

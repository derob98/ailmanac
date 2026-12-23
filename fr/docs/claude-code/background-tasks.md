# Tâches d'arrière-plan, /loop et planification

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-code/background-tasks · AILmanac (CC BY 4.0) · last verified 2026-07-15

Commandes de longue durée, boucles récurrentes et agents cloud planifiés.

<LevelBadge level="advanced" />

<VerifyNote lastVerified="2026-07-15" source="https://code.claude.com/docs/en">
Les commandes exactes et la disponibilité des tâches d'arrière-plan, de /loop et de la planification changent d'une version à l'autre — confirmez dans la documentation officielle.
</VerifyNote>

Tout n'est pas une retouche rapide. Claude Code peut exécuter du travail qui **survit à un seul prompt** : des commandes longues en arrière-plan, des boucles récurrentes et des exécutions planifiées.

<Callout type="objectives" items={[
  "Distinguer les trois mécanismes : tâches d'arrière-plan, /loop et routines planifiées",
  "Lancer une longue commande sans bloquer la session — et savoir pourquoi l'interroger dans une boucle serrée est une erreur",
  "Choisir le bon mécanisme avec une seule question : le travail survit-il au prompt, à la session, ou à aucun des deux ?",
  "Rédiger pour une exécution planifiée des instructions autonomes, car chaque exécution repart de zéro",
  "Mettre des garde-fous sous tout ce qui agit sans surveillance"
]} />

## Tâches d'arrière-plan

Lancez une commande de longue durée (un serveur de développement, un observateur de tests, un build) **sans bloquer** la session. Claude continue de travailler et est notifié quand la tâche produit une sortie ou se termine. Utilisez-le pour tout ce que vous mettriez normalement en arrière-plan avec `&` — mais de façon gérée, pour que Claude puisse lire la sortie plus tard.

:::tip[Pas d'attente active]
Démarrez la tâche en arrière-plan et poursuivez ; laissez la notification de fin vous ramener, plutôt que d'interroger dans une boucle serrée.
:::

## Boucles récurrentes (`/loop`)

`/loop` exécute un prompt ou une commande à **intervalle récurrent** au sein d'une session — par exemple « toutes les 5 minutes, vérifie l'état du déploiement ». Donnez-lui un intervalle, ou laissez Claude régler son propre rythme. Parfait pour surveiller une exécution de CI ou interroger une tâche externe dont l'environnement ne peut pas vous notifier autrement.

<PromptCard title="Interroger un déploiement toutes les cinq minutes, dans la session">
{`/loop 5m check the deploy status and tell me the moment it goes green or fails`}
</PromptCard>

Omettez l'intervalle et Claude règle son propre rythme au lieu de suivre votre horloge.

## Agents cloud planifiés

Pour le travail qui doit se faire **à heure fixe, de façon continue** — « chaque matin, résume les nouveaux tickets », « toutes les heures, cherche des actualités et mets à jour la documentation » — utilisez les **tâches planifiées / routines** (style cron). Chaque exécution repart de zéro ; ses instructions doivent donc être **autonomes**.

```mermaid
flowchart LR
  A[Background task] -->|outlives one prompt, same session| A
  B[/loop/] -->|recurring within a session| B
  C[Scheduled routine] -->|cron, fresh run each time| C
```

## Choisir entre elles

| Besoin | Utiliser |
|---|---|
| Lancer une longue commande, continuer à travailler | Tâche d'arrière-plan |
| Interroger quelque chose toutes les N minutes pendant cette session | `/loop` |
| Faire quelque chose selon un calendrier, indéfiniment | Routine planifiée |

<Steps items={[
  {
    "title": "Demandez-vous ce que le travail doit survivre",
    "body": "Un prompt, mais pas la session ? Tâche d'arrière-plan. Le prompt, répété, dans cette session ? /loop. La session elle-même, à heure fixe, indéfiniment ? Routine planifiée."
  },
  {
    "title": "Lancez-la sans bloquer",
    "body": "Démarrez la longue commande en arrière-plan et continuez à travailler. Claude est notifié quand la tâche produit une sortie ou se termine — ne l'interrogez pas dans une boucle serrée."
  },
  {
    "title": "Rendez une exécution planifiée autonome",
    "body": "Chaque exécution planifiée repart de zéro ; ses instructions portent donc tout le contexte dont elle a besoin. Rien de la session où vous l'avez configurée ne l'accompagne."
  },
  {
    "title": "Délimitez et bornez tout ce qui est sans surveillance",
    "body": "Uniquement du travail strictement délimité et réversible, associé à des permissions strictes. L'autonomie sans garde-fous est le mode de défaillance que cette fonctionnalité rend facile à atteindre."
  }
]} />

:::warning[L'autonomie exige des garde-fous]
Tout ce qui agit sans surveillance selon un calendrier doit être strictement délimité et réversible. Associez-le à des [permissions](/docs/claude-code/permissions) strictes et lisez [Hardening Autonomous Runs](/docs/security/hardening-autonomous-runs).
:::

<Quiz questions={[
  {
    "q": "Vous voulez un résumé des nouveaux tickets chaque matin, de façon continue. Quel mécanisme convient ?",
    "options": [
      "Une tâche d'arrière-plan",
      "/loop avec un intervalle de 24 h",
      "Une routine planifiée",
      "Une commande de longue durée lancée avec &"
    ],
    "answer": 2,
    "explain": "Le travail qui doit se faire à heure fixe, indéfiniment, est précisément ce pour quoi existent les tâches planifiées / routines — elles s'exécutent façon cron et survivent à toute session. /loop ne se répète qu'au sein d'une session, donc il s'arrête avec elle."
  },
  {
    "q": "Pourquoi les instructions d'une routine planifiée doivent-elles être autonomes ?",
    "options": [
      "Parce que les exécutions planifiées ont une fenêtre de contexte plus petite",
      "Parce que chaque exécution repart de zéro, sans rien du contexte de la session de configuration",
      "Parce que la syntaxe cron ne peut pas exprimer de longs prompts",
      "Parce que les permissions sont réinitialisées en lecture seule à chaque exécution"
    ],
    "answer": 1,
    "explain": "Chaque exécution repart de zéro : tout ce dont elle a besoin doit figurer dans ses propres instructions. Le contexte de la session où vous avez créé la routine n'est pas transmis."
  },
  {
    "q": "Vous avez lancé un long observateur de tests en arrière-plan. Que ne faut-il PAS faire ensuite ?",
    "options": [
      "Continuer à travailler sur autre chose dans la même session",
      "Attendre que la notification de fin vous ramène",
      "Interroger la tâche dans une boucle serrée jusqu'à ce qu'elle se termine",
      "Lire la sortie de la tâche plus tard, quand elle en a produit"
    ],
    "answer": 2,
    "explain": "L'attente active va à l'encontre de l'objectif. La tâche est gérée : Claude est notifié quand elle produit une sortie ou se termine — lancez-la, continuez à travailler et laissez la notification vous ramener."
  }
]} />

<Callout type="takeaways" items={[
  "Trois mécanismes, une question : le travail survit-il au prompt (tâche d'arrière-plan), se répète-t-il dans la session (/loop), ou survit-il entièrement à la session (routine planifiée) ?",
  "Les tâches d'arrière-plan sont gérées, pas simplement mises en arrière-plan avec & — Claude peut lire la sortie plus tard et est notifié à leur fin.",
  "Pas d'attente active. Lancez, continuez, laissez la notification de fin vous y ramener.",
  "/loop accepte un intervalle, ou règle son propre rythme si vous l'omettez.",
  "Chaque exécution planifiée repart de zéro ; ses instructions doivent donc se suffire à elles-mêmes.",
  "L'autonomie sans surveillance exige des permissions strictes et un périmètre réversible — ce duo n'est pas optionnel."
]} />

## Ensuite

- [Cloud Sessions and Cloud Environments](/docs/claude-code/cloud-sessions) — la quatrième option : un travail qui survit entièrement à votre machine
- [Auto-Commit Background Agents: Draft-PR Handoff](/docs/claude-code/auto-commit-background-agents) — ce qui se passe quand une session d'arrière-plan se termine
- [Headless Mode & the Agent SDK](/docs/claude-code/headless-and-agent-sdk)
- [Permissions & Modes](/docs/claude-code/permissions)
- [Hardening Autonomous Runs](/docs/security/hardening-autonomous-runs)

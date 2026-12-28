# Mode headless & l'Agent SDK

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-code/headless-and-agent-sdk · AILmanac (CC BY 4.0) · last verified 2026-11-11

Exécutez Claude Code en CI, et construisez des agents de production sur le même harnais.

<LevelBadge level="advanced" />

<VerifyNote lastVerified="2026-11-11" source="https://code.claude.com/docs/en/agent-sdk/overview">
Les noms du SDK, des packages et les options headless évoluent — vérifiez dans la documentation officielle du Claude Agent SDK / de Claude Code.
</VerifyNote>

Claude Code n'est pas seulement interactif. Vous pouvez l'exécuter en mode **headless** (non interactif, scriptable) et construire vos **propres agents** sur le même harnais sous-jacent avec l'**Agent SDK**.

<Callout type="objectives" items={["Comment exécuter un seul prompt de façon non interactive et récupérer sa sortie","Pourquoi une exécution sans surveillance exige une posture de permissions délibérée, et non la valeur interactive par défaut","Quand vous avez dépassé l'appel ponctuel et devez passer à l'Agent SDK","Les trois modes côte à côte, pour choisir délibérément plutôt que par habitude"]} />

## Mode headless

Exécutez un seul prompt de façon non interactive et récupérez la sortie — idéal pour les scripts, les hooks pre-commit et la CI :

<PromptCard title="Examiner le diff indexé depuis un script">
{`claude -p "Review the staged diff and list any bugs as a Markdown checklist"`}
</PromptCard>

Envoyez l'entrée par pipe, obtenez un résultat en sortie. Combinez avec des [permissions](/docs/claude-code/permissions) réglées sur une posture sûre et non interactive pour que l'exécution ne reste jamais bloquée en attente d'approbation — et **verrouillez-la** pour qu'une exécution automatisée ne puisse pas toucher aux secrets (voir [Durcir les exécutions autonomes](/docs/security/hardening-autonomous-runs)).

<Steps items={[
  {title: "Commencer par -p et un prompt ciblé", body: "Un prompt, une réponse, fin. Tout ce dont une exécution headless a besoin passe par un flag, car il n'y a pas d'interface pour vous poser des questions."},
  {title: "Décider d'emblée de la posture de permissions", body: "Une session interactive vous interroge ; un job de CI n'a personne à qui demander. Définissez des règles d'autorisation explicites pour les outils dont la tâche a réellement besoin, et faites en sorte qu'une demande sans réponse termine l'exécution au lieu de la bloquer."},
  {title: "Borner l'exécution", body: "Plafonnez les tours et les dépenses pour qu'une boucle qui dérape coûte des minutes et des centimes plutôt que des heures et des dollars."},
  {title: "Demander une sortie structurée", body: "Un script qui analyse de la prose est un script qui casse. Demandez du JSON — ou un schéma — pour que le résultat soit lisible par une machine dès la conception."},
  {title: "Durcir ce qu'elle peut atteindre", body: "Secrets, réseau et accès en écriture sont les trois choses dont une exécution sans surveillance doit disposer le moins possible. Voir Durcir les exécutions autonomes."}
]} />

Les flags exacts de chaque étape — et leurs pièges — se trouvent dans [La CLI claude : les flags qui changent les résultats](/docs/claude-code/cli-flags). Un usage classique de l'ensemble : un job de CI où Claude examine chaque pull request — voir le [pas-à-pas de revue de PR](/docs/walkthroughs/pr-review-action).

## L'Agent SDK

Le **Claude Agent SDK** (Python et TypeScript) vous permet de construire des agents de production sur la même boucle que Claude Code — usage d'outils, accès aux fichiers et au shell, permissions, gestion du contexte — mais branchée dans *votre* application.

```mermaid
flowchart LR
  A[Your app / CI] --> H[Agent harness]
  H --> T[Tools: files, shell, MCP, custom]
  H --> L[Claude model]
  L --> H --> A
```

Utilisez-le quand vous avez dépassé l'appel d'API unique ou la boucle faite maison et que vous voulez un runtime d'agent clé en main. Pour l'éventail des options — appel unique → workflow → agent personnalisé → géré — voir [Construire des agents sur l'API](/docs/api/building-agents).

## Headless/SDK vs interactif

| Mode | Pour |
|---|---|
| Claude Code interactif | Le développement au quotidien avec un humain dans la boucle |
| Headless (`claude -p`) | Scripts, pre-commit, tâches ponctuelles de CI |
| Agent SDK | Agents de production intégrés à votre logiciel |

## Vérifiez vos acquis

<Quiz questions={[
  {
    q: "Quelle est la différence déterminante entre une exécution headless et une session interactive ?",
    options: [
      "Le headless utilise un modèle plus petit",
      "Le headless ne peut pas utiliser d'outils",
      "Personne ne peut répondre à une demande, donc la posture de permissions doit être décidée à l'avance",
      "Le headless ignore CLAUDE.md"
    ],
    answer: 2,
    explain: "Le harnais est le même. Ce qui change, c'est que chaque décision qu'une session interactive vous confierait doit être réglée par la configuration avant le début de l'exécution — c'est pourquoi une exécution sans surveillance exige des réglages explicites de permissions, de tours et de dépenses."
  },
  {
    q: "Vous avez un appel ponctuel `claude -p` en CI, et vous voulez maintenant la même logique intégrée à votre propre produit, avec des outils personnalisés et votre propre gestion des permissions. Que choisissez-vous ?",
    options: [
      "Un prompt -p plus long",
      "L'Agent SDK, qui expose la même boucle — usage d'outils, accès aux fichiers et au shell, permissions, gestion du contexte — au sein de votre application",
      "Un second appel -p qui envoie par pipe dans le premier",
      "L'API Messages sans boucle d'agent"
    ],
    answer: 1,
    explain: "C'est exactement la frontière entre les deux. Un appel -p ponctuel est un script qui appelle une CLI ; l'Agent SDK vous donne le même harnais comme runtime que vous intégrez et contrôlez. Construire des agents sur l'API présente tout l'éventail."
  }
]} />

<Callout type="takeaways" items={["Le headless, c'est le même harnais sans l'humain — tout ce que l'humain aurait décidé devient de la configuration.","Restreignez les permissions, bornez les tours et les dépenses, et demandez une sortie structurée. Ce sont quatre flags, pas des conventions.","Passez à l'Agent SDK quand vous voulez la boucle dans votre propre application plutôt qu'un appel de CLI depuis un script.","Une exécution sans surveillance est autant une posture de sécurité qu'une fonctionnalité : durcissez ce qu'elle peut atteindre avant de la planifier."]} />

## Suite

- [Permissions de l'Agent SDK : l'ordre en six étapes](/docs/claude-code/agent-sdk-permissions) — la première chose à régler une fois la boucle dans votre propre application
- [La CLI claude : les flags qui changent les résultats](/docs/claude-code/cli-flags) — le contrat à cinq flags pour une exécution sans surveillance
- [Une GitHub Action qui examine chaque PR (pas-à-pas)](/docs/walkthroughs/pr-review-action)
- [Construire des agents sur l'API](/docs/api/building-agents)
- [Durcir les exécutions autonomes](/docs/security/hardening-autonomous-runs)

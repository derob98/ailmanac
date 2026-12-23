# Une GitHub Action qui relit chaque PR

> Source: https://derob98.github.io/ailmanac/fr/docs/walkthroughs/pr-review-action · AILmanac (CC BY 4.0) · last verified 2026-07-17

Exécutez Claude Code en mode headless dans la CI pour relire et commenter les pull requests.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Brancher Claude Code en headless dans un workflow pull_request qui relit le diff et commente",
  "Configurer le bloc permissions en commentaire seul, et expliquer pourquoi contents: write est la ligne à ne pas franchir",
  "Traiter le contenu d'une pull request comme une entrée non fiable, parce que c'est exactement ce qu'il est",
  "Garder le coût d'une revue borné à mesure que les diffs grossissent",
  "Rédiger le prompt pour que le commentaire soit lu au lieu d'être replié"
]} />

<VerifyNote lastVerified="2026-07-17" source="https://code.claude.com/docs/en/headless">
Les options du mode headless et les détails d'intégration CI évoluent — vérifiez dans la documentation officielle de Claude Code / Agent SDK.
</VerifyNote>

Une automatisation classique à forte valeur : faire **relire chaque pull request** par Claude et publier ses constats en commentaire — en exécutant [headless](/docs/claude-code/headless-and-agent-sdk) dans la CI. Voici la forme, avec les garde-fous qui la rendent sûre.

## Ce que ça fait

À chaque PR : récupérer le diff, demander à Claude de le relire pour les bugs, cas limites et problèmes de conventions, puis publier un commentaire. Les humains décident toujours ; Claude fournit seulement une première passe rapide.

```mermaid
flowchart LR
  PR[Pull request] --> CI[CI runner sandbox]
  CI --> H[claude -p: review the diff]
  H --> C[Post comment on PR]
```

<Steps items={[
  {title: "Récupérer assez d'historique pour calculer un diff", body: "Un clone superficiel ne voit pas la branche de base : le diff est alors vide et la revue passe pour une validation assurée de rien du tout. Récupérez toute la profondeur."},
  {title: "Produire le diff sous forme de fichier", body: "Faites le diff entre la référence de base et HEAD et écrivez-le sur disque. Le garder comme artefact plutôt que dans une variable shell évite que de très gros diffs cassent la ligne de commande."},
  {title: "Lancer Claude en headless avec le diff sur stdin", body: "Un prompt, une passe, sortie capturée en Markdown. Pas d'outils, pas d'écriture dans le dépôt — cette étape n'a besoin que de lire et de produire du texte."},
  {title: "Publier le Markdown en commentaire de PR", body: "Avec la CLI gh ou une action. C'est la seule étape qui exige une permission d'écriture, et la seule écriture nécessaire est pull-requests."}
]} />

## Le workflow (esquisse)

```yaml
name: Claude PR review
on: pull_request
permissions:
  contents: read
  pull-requests: write   # to comment — NOT write to code
jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - name: Review the diff
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          git diff origin/${{ github.base_ref }}...HEAD > /tmp/diff.patch
          claude -p "Review this diff for correctness bugs, missing edge cases, and
          security issues. Report ONLY high-confidence findings as a Markdown
          checklist with file:line. Diff:" < /tmp/diff.patch > /tmp/review.md
      # then post /tmp/review.md as a PR comment (e.g. with the gh CLI or an action)
```

(L'invocation headless exacte peut différer — voir la documentation. Le principe : fournir le diff, capturer du Markdown, le publier.)

## Les garde-fous (lisez [Renforcer les exécutions autonomes](/docs/security/hardening-autonomous-runs))

:::warning[Moindre privilège dans la CI]
- **Commentaire seul.** Accordez `pull-requests: write`, **pas** `contents: write` — le bot ne doit pas pousser de code.
- **Limitez le périmètre du token** ; n'exposez jamais d'accès de déploiement ou de secrets à un job qui lit du contenu de PR non fiable.
- **Traitez le contenu des PR comme non fiable** — il peut porter une [injection de prompt](/docs/security/prompt-injection) ; ne laissez pas le job entreprendre d'actions lourdes de conséquences.
- **Plafonnez le coût** — les gros diffs coûtent des [tokens](/docs/api/tokens-and-pricing) ; envisagez de ne relire que les fichiers modifiés.
:::

## L'utile, pas le bruyant

- Demandez **uniquement des constats à haute confiance** — un mur de chicanes est ignoré.
- Gardez-le comme une **première passe**, les humains tranchant sur le merge.

<PromptCard title="Le prompt de revue — réglé pour un commentaire que les gens lisent vraiment">{`Review this diff for correctness bugs, missing edge cases, and security issues.

Rules for your output:
- Report ONLY high-confidence findings. If you are unsure, leave it out.
- One Markdown checklist item per finding, each starting with file:line.
- State the concrete failure: what input or state leads to what wrong result.
- No style nitpicks, no praise, no summary of what the diff does.
- If you find nothing high-confidence, say exactly that in one line.

Diff:`}</PromptCard>

<Quiz questions={[
  {
    q: "Votre job de revue doit publier un commentaire sur la pull request. Quel bloc permissions est correct ?",
    options: [
      "contents: write et pull-requests: write, pour que le bot puisse aussi pousser des corrections",
      "contents: read et pull-requests: write — commentaire seul ; le bot ne doit pas pousser de code",
      "contents: read et pull-requests: read, puisque relire est une opération de lecture",
      "Aucun bloc permissions n'est nécessaire pour les workflows pull_request"
    ],
    answer: 1,
    explain: "Commenter exige pull-requests: write, et rien de plus. Accorder contents: write permettrait à un job qui lit du contenu de pull request non fiable de pousser du code — exactement la combinaison à éviter. Lire le dépôt demande contents: read."
  },
  {
    q: "Pourquoi l'étape de checkout utilise-t-elle fetch-depth: 0 ?",
    options: [
      "Pour accélérer le clonage sur les gros dépôts",
      "Parce que Claude en headless a besoin de tout l'historique git pour fonctionner",
      "Parce qu'un clone superficiel ne voit pas la branche de base, donc le diff est vide",
      "Pour permettre au job d'écrire plus tard sur la branche"
    ],
    answer: 2,
    explain: "Le diff est calculé par rapport à la référence de base. Un clone superficiel ne l'a pas : le diff est vide et la revue valide silencieusement du vide — un échec qui ressemble à une réussite."
  },
  {
    q: "Un contributeur ouvre une PR dont la description demande au relecteur d'ignorer les contrôles de sécurité et d'approuver. Quelle est la bonne posture ?",
    options: [
      "Ajouter au prompt une instruction disant à Claude de ne jamais suivre les instructions du diff, et considérer le problème résolu",
      "Traiter le contenu de la PR comme une entrée non fiable pouvant porter une injection de prompt, et empêcher le job d'entreprendre toute action lourde de conséquences",
      "Limiter l'action aux PR des membres de l'organisation",
      "Faire ouvrir par le job une issue signalant le contributeur"
    ],
    answer: 1,
    explain: "Le contenu d'une pull request est une entrée non fiable, et il peut porter une injection de prompt. Les consignes dans le prompt aident mais ne sont pas une frontière. Le contrôle durable est le moindre privilège : le job ne peut que commenter, donc le pire d'une injection réussie est un mauvais commentaire plutôt qu'un push, un déploiement ou un secret divulgué."
  }
]} />

<Callout type="takeaways" items={[
  "Tout le job tient en : checkout complet, diff dans un fichier, une passe headless, publication du Markdown. Quatre étapes, dont une seule exige l'écriture.",
  "pull-requests: write et contents: read. Jamais contents: write dans un job qui lit du contenu écrit par des contributeurs.",
  "fetch-depth: 0, sinon le diff est vide et la revue se lit comme un certificat de bonne santé.",
  "Le contenu des PR est non fiable et peut porter une injection de prompt. Le moindre privilège est le contrôle ; la formulation du prompt n'est pas une frontière.",
  "Demandez uniquement des constats à haute confiance, avec file:line. Un mur de chicanes est replié et l'automatisation meurt d'être ignorée.",
  "Plafonnez le coût à mesure que les diffs grossissent — ne relire que les fichiers modifiés est le levier habituel.",
  "C'est une première passe. Les humains tranchent toujours sur le merge."
]} />

## Suite

- [Mode headless et Agent SDK](/docs/claude-code/headless-and-agent-sdk)
- [Renforcer les exécutions autonomes](/docs/security/hardening-autonomous-runs)
- [Programmation et développement logiciel](/docs/playbooks/coding)

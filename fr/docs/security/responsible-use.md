# Usage responsable, éthique et vérification

> Source: https://derob98.github.io/ailmanac/fr/docs/security/responsible-use · AILmanac (CC BY 4.0)

L'échelle d'autonomie, l'état d'esprit de vérification, les biais et le maintien de l'humain dans la boucle.

<LevelBadge level="all" />

<Callout type="objectives" items={[
  "Calibrer la vérification selon les enjeux, au lieu de tout vérifier ou de ne rien vérifier",
  "Gravir l'échelle d'autonomie de façon délibérée : quatre barreaux, chacun mérité",
  "Savoir quelles données n'ont jamais leur place dans un outil que vous n'avez pas évalué",
  "Garder un humain responsable là où le résultat touche des personnes, et rester engagé dans le travail"
]} />

Tirer le meilleur de l'IA, c'est aussi l'utiliser *de façon responsable*. Cette page est courte, pratique, et s'applique à tout le monde, du débutant au concepteur.

## L'état d'esprit de vérification

L'habitude la plus importante : **adapter votre vérification aux enjeux.**

| Enjeux | Exemple | Combien vérifier |
|---|---|---|
| Faibles | Remue-méninges, premiers jets | Faire confiance librement, survoler |
| Moyens | Un e-mail professionnel, un résumé | Le relire, contrôler la cohérence des faits |
| Élevés | Statistiques publiées, code que vous exécuterez, juridique/médical/financier | Vérifier chaque affirmation auprès d'une source fiable |

L'IA est un premier brouillon rapide, jamais une autorité finale : voir [Les hallucinations](/docs/foundations/hallucinations).

## L'échelle d'autonomie

Ne donnez à l'IA plus d'indépendance qu'à mesure que la confiance se mérite :

```mermaid
flowchart LR
  A[Suggest] --> B[Draft, you approve] --> C[Act with permission] --> D[Act autonomously in a sandbox]
```

Commencez par « il propose, j'approuve » ([mode Plan](/docs/claude-code/plan-mode)) ; réservez l'autonomie complète aux travaux à faible risque, en bac à sable et réversibles ([Durcir les exécutions autonomes](/docs/security/hardening-autonomous-runs)).

<Steps items={[
  {
    title: "Suggérer",
    body: "Le modèle propose ; vous faites le travail. Utile bien plus longtemps qu'on ne le croit, parce que vous restez à l'aise dans ce que vous déléguez."
  },
  {
    title: "Rédiger, vous approuvez",
    body: "Il produit l'artefact et vous relisez avant que quoi que ce soit n'arrive. C'est le bon choix par défaut pour la plupart des vrais travaux : voir le [mode Plan](/docs/claude-code/plan-mode)."
  },
  {
    title: "Agir avec permission",
    body: "Il effectue des actions en s'arrêtant à chacune de celles qui comptent. Ne promouvez une tâche à ce barreau qu'après l'avoir vue réussir plusieurs fois au barreau précédent."
  },
  {
    title: "Agir en autonomie dans un bac à sable",
    body: "Réservé aux travaux à faible risque, réversibles et contenus. Si vous ne pouvez pas l'annuler à peu de frais, cela n'a pas sa place ici : voir [Durcir les exécutions autonomes](/docs/security/hardening-autonomous-runs)."
  }
]} />

:::tip[Promouvez des tâches, pas des outils]
L'autonomie se mérite par *tâche*, elle ne s'accorde pas par *outil*. Le même agent peut être entièrement autonome sur « reformate ces fichiers » et rester à « rédige, j'approuve » sur « réponds à ce client » — et c'est la bonne configuration, pas une incohérence.
:::

## Confidentialité et données

- Ne collez pas de secrets, d'identifiants ou de données personnelles de tiers dans un outil que vous n'avez pas évalué.
- Connaissez la politique de traitement des données et d'entraînement de votre fournisseur avant de partager des documents sensibles : voir [Confidentialité et traitement des données](/docs/foundations/privacy).
- Pour les données réglementées ou confidentielles, utilisez les paramètres entreprise ou contrôlés appropriés.

## Biais, équité et limites

Les modèles reflètent les motifs de leurs données d'entraînement, qui peuvent porter des **biais**. Soyez particulièrement prudent quand le résultat de l'IA influence des décisions concernant des personnes (recrutement, crédit, modération). Gardez un humain responsable des décisions lourdes de conséquences, et traitez l'IA comme une aide au jugement, pas comme un remplacement.

## N'externalisez pas votre réflexion

:::tip[Utilisez l'IA pour mieux penser, pas pour moins penser]
Les meilleurs utilisateurs restent engagés : ils questionnent les résultats, en tirent des leçons et assument le résultat. Pour étudier, cela signifie la [boucle d'enseignement inversé](/docs/playbooks/learning), pas le copier-coller. Vous êtes responsable de ce que vous livrez avec l'aide de l'IA.
:::

## La sécurité, en bref

Dès que l'IA lit du contenu non fiable (pages web, e-mails, documents) ou effectue des actions, vous héritez d'un modèle de sécurité. Lisez [L'injection de prompt](/docs/security/prompt-injection) et [Sécuriser les agents](/docs/security/securing-agents).

<Quiz questions={[
  {
    q: "Vous utilisez l'IA pour faire un remue-méninges sur des noms de projet interne. Combien devez-vous vérifier ?",
    options: [
      "Chaque suggestion, dans une base de données de marques",
      "Faire confiance librement et survoler : les enjeux sont faibles et le travail est réversible",
      "Ne jamais rien vérifier, puisque la vérification est le travail du modèle",
      "Autant que pour des statistiques publiées"
    ],
    answer: 1,
    explain: "La vérification doit être proportionnée aux enjeux. Dépenser un effort de haut niveau sur un remue-méninges, c'est ainsi que les gens s'épuisent à vérifier puis sautent la vérification là où elle compte vraiment."
  },
  {
    q: "Une tâche se déroule sans accroc en mode « agir avec permission » depuis des semaines. Qu'est-ce qui justifie de la promouvoir en autonome ?",
    options: [
      "Son historique seul : elle l'a mérité",
      "Qu'elle soit aussi à faible risque, réversible et contenue dans un bac à sable",
      "Rien ; l'autonomie n'est jamais appropriée",
      "L'approbation du modèle lui-même"
    ],
    answer: 1,
    explain: "Un bon historique est nécessaire mais pas suffisant. Le barreau exige aussi que le pire cas soit peu coûteux : faible risque, réversible, en bac à sable. Une tâche irréversible reste sous contrôle quelle que soit sa fiabilité."
  },
  {
    q: "Où faut-il être le plus prudent face aux biais du modèle ?",
    options: [
      "Pour résumer vos propres notes de réunion",
      "Pour générer du code passe-partout",
      "Partout où le résultat influence une décision concernant une personne : recrutement, crédit, modération",
      "Pour traduire de la documentation"
    ],
    answer: 2,
    explain: "Les modèles reflètent les motifs de leurs données d'entraînement. Le risque devient lourd de conséquences précisément là où le résultat façonne le sort de personnes, c'est-à-dire là où un humain doit rester responsable."
  }
]} />

<Callout type="takeaways" items={[
  "Adaptez la vérification aux enjeux : la paranoïa uniforme comme la confiance uniforme échouent",
  "Gravissez l'échelle d'autonomie tâche par tâche, et seulement là où le pire cas est peu coûteux et réversible",
  "Ne collez pas de secrets ni de données personnelles de tiers dans un outil que vous n'avez pas évalué",
  "Gardez un humain responsable partout où le résultat touche des personnes ; l'IA aide le jugement, elle ne le remplace pas"
]} />

## Suite

- [L'injection de prompt expliquée](/docs/security/prompt-injection)
- [Les hallucinations et comment les réduire](/docs/foundations/hallucinations)
- [Confidentialité et traitement des données](/docs/foundations/privacy)

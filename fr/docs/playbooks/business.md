# Entreprise, marketing et stratégie

> Source: https://derob98.github.io/ailmanac/fr/docs/playbooks/business · AILmanac (CC BY 4.0)

Recherche, rédaction, brouillons de support et planification pour les dirigeants non techniques, avec les réserves nécessaires.

<LevelBadge level="all" />

Pour les fondateurs et les petites équipes, l'IA est un levier : elle fait à la fois le travail d'un marketeur junior, d'un analyste et d'un assistant. Dirigez-la bien et gardez le jugement pour ce qui compte.

<Callout type="objectives" items={[
  "Choisir les six tâches métier où l'IA offre le plus de levier par minute passée",
  "Écrire d'abord la phrase de positionnement, et en dériver chaque texte",
  "Repérer les quatre affirmations qu'un modèle ne doit jamais générer pour vous",
  "Transformer vos meilleurs prompts en ressources réutilisables au lieu de les retaper"
]} />

## Usages à fort levier

- **Positionnement et messages** : cerner la proposition de valeur, puis en dériver les textes.
- **Contenus marketing** : pages d'atterrissage, e-mails, publicités, réseaux sociaux, FAQ (voir [Écrire](/docs/playbooks/writing)).
- **Communication client** : rédiger des réponses, gérer des réclamations, écrire des annonces.
- **Recherche** : veille marché et concurrents (à vérifier !), jeux de questions pour des entretiens clients.
- **Planification** : transformer des objectifs en plans priorisés et bornés dans le temps.
- **Documentation et exploitation** : procédures opératoires, offres d'emploi, comptes rendus de réunion.

## Commencer par le positionnement

Avant tout texte, soignez la phrase unique.

<PromptCard title="Trois propositions de valeur, chacune critiquée en une ligne">
{`Write 3 versions of a value proposition using: for [audience] who [need],
[product] is a [category] that [key benefit], unlike [alternative].
Then critique each in one line.`}
</PromptCard>

Tout ce qui en découle (publicités, e-mails, pages d'atterrissage) devient plus facile une fois cette phrase affûtée. La raison est mécanique, pas stylistique : une page d'atterrissage écrite à partir d'une phrase vague n'a rien à quoi rester cohérente, et chaque section dérive. Fixez la phrase, et le titre, le sous-titre et les trois blocs de fonctionnalités ont tous la même chose à dire.

## Réserves pour un usage professionnel

<Steps items={[
  {
    "title": "N'inventez jamais de preuves",
    "body": "Témoignages, indicateurs, études de cas et récompenses sont les quatre choses qu'un modèle générera volontiers et que vous ne pouvez jamais publier. Demandez plutôt des espaces réservés : écrivez [insérer le vrai chiffre] et remplissez-le avec vos propres données. Un indicateur fabriqué dans une présentation survit pendant des années."
  },
  {
    "title": "Surveillez les affirmations réglementées ou non étayées",
    "body": "Santé, finance, « n° 1 » et garanties sont les catégories où un texte n'est pas seulement faux mais exploitable en justice. Un modèle ne sait pas quelles affirmations votre juridiction vous oblige à justifier."
  },
  {
    "title": "Vérifiez les faits et chiffres de marché avant d'agir",
    "body": "Une veille concurrentielle ressemble à de la recherche et relève en partie du rappel de mémoire. Tailles de marché, montants levés, tarifs et effectifs sont précisément les chiffres qui reviennent assurés et périmés."
  },
  {
    "title": "Protégez vos données",
    "body": "Ne collez pas de données personnelles de clients ni de chiffres confidentiels dans des outils non évalués. La question à poser à tout outil n'est pas de savoir s'il est digne de confiance en général, mais ce qu'il conserve et qui, dans cette entreprise, peut le lire."
  }
]} />

:::warning[La version courte]
**N'inventez jamais** de témoignages, d'indicateurs, d'études de cas ou de récompenses : utilisez des espaces réservés `[insérer le vrai chiffre]` et remplissez-les avec de vraies données. **Surveillez** les affirmations réglementées ou non étayées (santé, finance, « n° 1 », garanties). **Vérifiez** les faits et chiffres de marché avant d'agir ([Les hallucinations](/docs/foundations/hallucinations)). **Protégez les données** : ne collez pas de données personnelles de clients ni de chiffres confidentiels dans des outils non évalués ([Confidentialité](/docs/foundations/privacy)).
:::

## Le rendre reproductible

Transformez vos meilleurs prompts en ressources réutilisables : un [Projet](/docs/claude-app/projects) avec la voix de votre marque et vos documents, ou le [pack de skills Entreprise et marketing](/docs/templates/skills) pour que vos standards s'appliquent automatiquement.

La différence compte dès qu'il y a plus d'une personne qui écrit. Un bon prompt dans vos notes, c'est quelque chose dont vous devez penser à vous servir ; le même prompt en instruction de Projet ou en skill s'applique que quelqu'un y pense ou non, y compris la règle « n'inventez jamais d'indicateur » ci-dessus.

<Quiz questions={[
  {
    "q": "Vous avez besoin d'une étude de cas pour une page d'atterrissage et n'avez pas encore de résultats clients publiés. Que vous dit cette page de faire ?",
    "options": [
      "Demander un exemple réaliste, clairement illustratif",
      "Demander des espaces réservés comme [insérer le vrai chiffre] et les remplir avec vos propres données",
      "Utiliser une moyenne du secteur à la place",
      "Décrire un composite de plusieurs clients"
    ],
    "answer": 1,
    "explain": "Témoignages, indicateurs, études de cas et récompenses sont les quatre choses à ne jamais laisser générer par un modèle. Les espaces réservés gardent la structure de la page tout en rendant visible la preuve manquante : un chiffre inventé et plausible est celui qui part discrètement en production."
  },
  {
    "q": "Pourquoi cette page insiste-t-elle pour soigner la proposition de valeur avant d'écrire le moindre texte ?",
    "options": [
      "Parce que les propositions de valeur sont plus difficiles à écrire que les textes",
      "Parce que les moteurs de recherche classent surtout la phrase unique",
      "Parce que chaque ressource en aval en dérive, donc une phrase vague laisse chaque section dériver",
      "Parce que c'est la seule partie qu'un modèle ne peut pas rédiger pour vous"
    ],
    "answer": 2,
    "explain": "Publicités, e-mails et pages d'atterrissage sont toutes des dérivations de la même affirmation. Avec une phrase affûtée, elles sont cohérentes par construction ; avec une phrase vague, chaque section invente son propre angle."
  },
  {
    "q": "Quel est l'avantage d'un Projet ou d'un pack de skills par rapport à un prompt sauvegardé dans vos notes ?",
    "options": [
      "Il produit des résultats plus longs",
      "Il applique vos standards automatiquement, que quelqu'un pense ou non à le coller",
      "Il supprime le besoin de vérifier les faits",
      "Il fonctionne sans abonnement"
    ],
    "answer": 1,
    "explain": "Un prompt sauvegardé dépend d'une personne qui s'en souvient. Les instructions attachées à un Projet ou à un pack de skills s'appliquent par défaut, ce que vous voulez pour des règles permanentes comme « n'inventez jamais d'indicateur »."
  }
]} />

<Callout type="takeaways" items={[
  "Le positionnement d'abord. Toutes les autres ressources dérivent de cette seule phrase.",
  "Quatre choses qu'un modèle ne doit jamais produire pour vous : témoignages, indicateurs, études de cas, récompenses.",
  "Santé, finance, « n° 1 » et garanties sont des catégories d'affirmations où un mauvais texte est exploitable en justice, pas seulement mauvais.",
  "La veille concurrentielle ressemble à de la recherche et relève en partie du rappel de mémoire : vérifiez les chiffres avant d'agir.",
  "Encodez vos standards dans un Projet ou un pack de skills pour qu'ils s'appliquent sans que personne ait à y penser."
]} />

## Suite

- [Écrire et créer du contenu](/docs/playbooks/writing)
- [Pack de skills Entreprise et marketing](/docs/templates/skills)
- [Productivité au quotidien](/docs/playbooks/productivity)

# La mémoire entre les conversations

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-app/memory · AILmanac (CC BY 4.0) · last verified 2026-08-02

Comment fonctionne la mémoire inter-conversations et sa disponibilité selon la formule.

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Distinguer les quatre choses différentes que l'on appelle « mémoire » — une seule est le sujet de cette page",
  "Savoir ce que la mémoire inter-conversations peut faire pour vous, et pourquoi sa disponibilité dépend de votre formule",
  "Garder le contrôle : consulter, modifier, effacer ou désactiver ce que Claude conserve",
  "Savoir quand utiliser plutôt un mécanisme explicite, parce qu'un fait *doit* être appliqué"
]} />

<VerifyNote lastVerified="2026-08-02" source="https://www.anthropic.com">
Le comportement et la disponibilité de la mémoire inter-conversations varient selon la formule et évoluent — confirmez les détails actuels dans l'application ou le centre d'aide.
</VerifyNote>

Par défaut, chaque conversation repart d'une [page blanche](/docs/foundations/tokens-and-context). Les fonctions de **mémoire** permettent à Claude de transporter des faits utiles sur vous d'une conversation à l'autre — pour que vous n'ayez pas à vous présenter de nouveau à chaque fois.

## Ce que « mémoire » signifie ici

Plusieurs choses distinctes sont appelées « mémoire » — ne les confondez pas :

| Type | De quoi il s'agit |
|---|---|
| **Fenêtre de contexte** | Mémoire de travail *au sein* d'une conversation (oubliée quand elle se termine) — voir [Tokens & Context](/docs/foundations/tokens-and-context) |
| **Mémoire inter-conversations** | Claude retient des faits sur vous *d'une* conversation *à l'autre* (le sujet de cette page) |
| **[Instructions personnalisées](/docs/claude-app/custom-instructions)** | Faits permanents que *vous* définissez explicitement |
| **[Projets](/docs/claude-app/projects)** | Connaissances limitées à un espace de travail |

## En quoi la mémoire inter-conversations aide

Lorsqu'elle est activée, Claude peut se rappeler vos préférences, vos projets en cours ou les détails que vous avez partagés — ce qui le rend plus proche d'un assistant continu que d'un inconnu à chaque session. La disponibilité et les réglages dépendent de votre formule.

## Gardez le contrôle

<Steps items={[
  {
    title: "Consultez et modifiez ce qui est retenu",
    body: "Là où l'application propose des réglages, ouvrez-les et lisez ce que Claude a réellement conservé. On est régulièrement surpris — autant par ce qui a été enregistré que par ce qui ne l'a pas été."
  },
  {
    title: "Effacez ou désactivez-la quand vous voulez repartir de zéro",
    body: "Désactiver la mémoire ou l'effacer est le bon geste quand vous voulez un nouveau départ ou simplement plus de confidentialité."
  },
  {
    title: "Ne vous y fiez pas pour l'exactitude de faits importants",
    body: "Confirmez les détails critiques plutôt que de vous fier au rappel. La mémoire donne à Claude une impression de continuité ; elle ne le rend pas fiable sur votre vie."
  },
  {
    title: "Soyez attentif à la confidentialité",
    body: "La mémoire conserve des informations. Ne stockez pas de données sensibles que vous ne voudriez pas voir conservées. Voir [Confidentialité](/docs/foundations/privacy)."
  }
]} />

:::tip[L'explicite l'emporte sur l'implicite]
Pour les faits qui *doivent* être appliqués (votre rôle, les unités, les règles strictes), définissez des [instructions personnalisées](/docs/claude-app/custom-instructions) ou utilisez un [Projet](/docs/claude-app/projects) — c'est plus fiable que d'espérer que la mémoire s'en souvienne.
:::

<Quiz questions={[
  {
    q: "Vous avez une règle stricte : chaque réponse doit utiliser les unités métriques. Où doit-elle se trouver ?",
    options: [
      "La mentionner une fois dans une conversation et laisser la mémoire inter-conversations la retenir",
      "Dans les instructions personnalisées ou un Projet, parce qu'elle doit être appliquée à chaque fois",
      "Nulle part — Claude déduit les unités du contexte",
      "Dans la fenêtre de contexte de chaque nouvelle conversation, retapée à la main"
    ],
    answer: 1,
    explain: "La mémoire inter-conversations peut la rappeler ; les instructions personnalisées et les Projets l'appliquent. Pour tout ce qui doit être appliqué et pas seulement mémorisé, utilisez le mécanisme explicite."
  },
  {
    q: "Quel type de mémoire est oublié quand une conversation se termine ?",
    options: [
      "La mémoire inter-conversations",
      "Les instructions personnalisées",
      "La fenêtre de contexte",
      "Les connaissances d'un Projet"
    ],
    answer: 2,
    explain: "La fenêtre de contexte est la mémoire de travail d'une seule conversation. La mémoire inter-conversations, les instructions personnalisées et les Projets persistent tous au-delà d'une conversation."
  },
  {
    q: "Quelle est la bonne attitude face à un fait critique que Claude rappelle d'une conversation précédente ?",
    options: [
      "Lui faire confiance — le rappel, c'est le but de la mémoire",
      "Le confirmer, car la mémoire est un confort et non une garantie d'exactitude",
      "Supprimer la mémoire et ressaisir le fait à chaque session",
      "Ne lui faire confiance que sur les formules payantes"
    ],
    answer: 1,
    explain: "La mémoire donne à Claude une impression de continuité d'une session à l'autre. Ce n'est pas un système de référence — confirmez les détails critiques plutôt que de vous fier au rappel."
  }
]} />

<Flashcards cards={[
  { front: "Fenêtre de contexte", back: "Mémoire de travail au sein d'une conversation. Oubliée quand la conversation se termine. Voir Tokens & Context." },
  { front: "Mémoire inter-conversations", back: "Claude qui transporte des faits sur vous d'une conversation à l'autre — préférences, projets en cours, détails partagés. La disponibilité et les réglages dépendent de votre formule." },
  { front: "Instructions personnalisées", back: "Faits permanents que vous définissez explicitement, appliqués à chaque fois. L'endroit fiable pour les règles strictes — rôle, unités, contraintes." },
  { front: "Projets", back: "Connaissances limitées à un espace de travail, plutôt qu'à vous personnellement ou à une seule conversation." },
  { front: "L'explicite l'emporte sur l'implicite", back: "Si un fait DOIT être appliqué, n'espérez pas que la mémoire s'en souvienne. Mettez-le dans les instructions personnalisées ou dans un Projet." },
  { front: "La règle de confidentialité pour la mémoire", back: "La mémoire conserve des informations. Ne stockez pas de données sensibles que vous ne voudriez pas voir conservées — et consultez, effacez ou désactivez-la là où l'application propose des réglages." }
]} />

<Callout type="takeaways" items={[
  "Quatre choses différentes sont appelées « mémoire » — fenêtre de contexte, mémoire inter-conversations, instructions personnalisées, Projets. Seule la deuxième est le sujet de cette page.",
  "La mémoire inter-conversations est un confort de continuité, pas un système de référence. Confirmez tout ce qui est critique.",
  "Tout ce qui doit être appliqué à chaque fois relève des instructions personnalisées ou d'un Projet, pas de la mémoire.",
  "La mémoire persiste. Consultez ce qui est stocké et n'y mettez pas de données sensibles."
]} />

## Ensuite

- [Memory 2026 — Categorized Entries, from App to API](/docs/power-user/memory-2026-categorized-entries) — la refonte de juillet 2026 en détail
- [Reflect & Focus](/docs/claude-app/reflect-and-focus) — le bilan mensuel construit sur la mémoire
- [Tokens, Context & Memory](/docs/foundations/tokens-and-context)
- [Custom Instructions & Styles](/docs/claude-app/custom-instructions)
- [Privacy & Data Handling](/docs/foundations/privacy)

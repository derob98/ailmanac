# L'IA dans vos outils existants (M365 / Workspace / Slack)

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-app/ai-in-your-tools · AILmanac (CC BY 4.0) · last verified 2026-08-02

Là où vous rencontrez réellement Claude, dans les outils que vous utilisez déjà.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Reconnaître les quatre endroits où l'IA apparaît dans les outils que vous utilisez déjà",
  "Choisir entre une intégration prête à l'emploi et une connexion maison via MCP",
  "Déployer une intégration dans l'ordre qui limite les risques : lire d'abord, agir ensuite",
  "Repérer les deux modes de défaillance qui piègent les équipes : permissions trop larges et injection de prompt"
]} />

<VerifyNote lastVerified="2026-08-02" source="https://www.anthropic.com">
Les intégrations et leur disponibilité dans les outils tiers changent souvent et varient selon l'offre et la région : confirmez les options actuelles auprès d'Anthropic et de l'éditeur de l'outil.
</VerifyNote>

On ne va pas toujours *vers* une IA : de plus en plus, elle apparaît **dans les applications où vous travaillez déjà**. Retrouver Claude là où vous êtes supprime la corvée du copier-coller et intègre l'IA aux flux de travail réels.

## Où l'IA apparaît le plus souvent

- **Suites bureautiques** : des assistants intégrés aux documents, e-mails, tableurs et présentations (Microsoft 365, Google Workspace). Rédigez, résumez et transformez du contenu sans quitter le fichier.
- **Messagerie et collaboration** : des assistants et des bots dans des outils comme Slack pour résumer des fils, rédiger des réponses et répondre à partir de votre base de connaissances.
- **Navigateurs** : lire la page en cours et agir dessus, voir [Claude dans Chrome et computer use](/docs/claude-app/chrome-and-computer-use).
- **Vos propres applications** : via les [connecteurs (MCP)](/docs/claude-app/connectors) et l'[API](/docs/api/first-call).

## Deux façons d'« amener l'IA dans vos outils »

1. **Utiliser une intégration existante** : installez l'application, le module ou le bot officiel là où il existe. C'est le chemin le plus rapide.
2. **Se connecter via MCP** : les [connecteurs](/docs/claude-app/connectors) permettent à Claude d'atteindre des outils et des données externes grâce au [Model Context Protocol](/docs/claude-code/mcp) ouvert, pour travailler *avec* vos systèmes.

:::tip[Par lequel commencer ?]
S'il existe une intégration officielle pour l'outil, commencez par là : elle fonctionne dès aujourd'hui. Tournez-vous vers [MCP](/docs/claude-code/mcp) quand le système est le vôtre, de niche ou interne, ou quand Claude doit combiner plusieurs systèmes dans une même tâche.
:::

## La rendre utile (et sûre)

<Steps items={[
  {
    title: "Commencer par lire et résumer",
    body: "Résumer un fil ou un document est peu risqué et utile immédiatement. Cela montre aussi si l'intégration a réellement l'accès que vous lui prêtez."
  },
  {
    title: "Accorder le moindre privilège, délibérément",
    body: "Une intégration capable d'agir sur vos comptes hérite d'un vrai pouvoir. Limitez-la à ce que la tâche exige, pas plus : voir [Sécuriser les agents et les outils](/docs/security/securing-agents)."
  },
  {
    title: "Considérer tout ce qu'elle lit comme non fiable",
    body: "E-mails, documents partagés et pages web peuvent contenir du texte adressé à l'assistant plutôt qu'à vous. C'est l'[injection de prompt](/docs/security/prompt-injection), et une intégration avec droit d'écriture est précisément la cible."
  },
  {
    title: "Vérifier les conditions sur les données avant d'y mettre des données de travail",
    body: "Les surfaces et les offres ne traitent pas votre contenu de la même façon. Confirmez ce qui est conservé et ce qui sert à l'entraînement : voir [Confidentialité](/docs/foundations/privacy)."
  },
  {
    title: "Alors seulement, la laisser agir",
    body: "Envoyer, publier, classer ou modifier en votre nom est la dernière étape, pas la première, et mérite un périmètre de permissions plus étroit que la lecture."
  }
]} />

<PromptCard title="Première tâche à faible risque pour une nouvelle intégration de messagerie">
{`Summarize this thread for someone who just joined: the decision made, who
owns what, and any open question. Quote the message each point came from.
Don't reply to anyone or post anything.`}
</PromptCard>

<Quiz questions={[
  {
    q: "Vous déployez un assistant IA dans la messagerie d'équipe. Quelle est la bonne première tâche ?",
    options: [
      "Le laisser répondre automatiquement aux messages pour prouver sa valeur",
      "Lui faire résumer des fils : lecture seule et utile immédiatement",
      "Lui donner des droits d'administrateur pour ne configurer les permissions qu'une fois",
      "Connecter d'abord tous les systèmes internes, puis tester"
    ],
    answer: 1,
    explain: "Lire et résumer est peu risqué, apporte de la valeur dès le premier jour et révèle l'accès réel de l'intégration avant que quoi que ce soit n'agisse en votre nom."
  },
  {
    q: "Quand faut-il construire un connecteur MCP au lieu d'installer une intégration officielle ?",
    options: [
      "Toujours : MCP est plus sûr par définition",
      "Quand le système est le vôtre, interne ou de niche, ou qu'une tâche demande plusieurs systèmes",
      "Seulement quand l'intégration de l'éditeur est payante",
      "Jamais, s'il existe une application officielle pour un outil de votre stack"
    ],
    answer: 1,
    explain: "Les intégrations officielles sont la voie rapide quand elles existent. MCP se justifie pour les systèmes pour lesquels personne ne livre de module, et pour les tâches qui en couvrent plusieurs."
  },
  {
    q: "Pourquoi une intégration avec droit d'écriture aggrave-t-elle l'injection de prompt ?",
    options: [
      "Le droit d'écriture désactive l'entraînement à la sécurité du modèle",
      "Du contenu non fiable qu'elle lit peut orienter des actions qu'elle est autorisée à faire",
      "L'injection ne touche que les outils avec OAuth",
      "Elle ne l'aggrave pas : l'injection ne concerne que le chat"
    ],
    answer: 1,
    explain: "L'injection, c'est la combinaison d'une entrée non fiable et d'une capacité réelle. Un assistant en lecture seule peut être trompé ; un assistant qui peut envoyer, publier ou modifier peut être *utilisé*."
  }
]} />

<Callout type="takeaways" items={[
  "Quatre surfaces : suites bureautiques, messagerie d'équipe, navigateur et vos propres systèmes via MCP",
  "Intégration officielle d'abord pour la rapidité ; MCP quand le système est le vôtre ou que la tâche en couvre plusieurs",
  "Déployez dans l'ordre lire → délimiter → agir ; ne commencez jamais avec un droit d'écriture",
  "Le vrai risque, c'est du contenu non fiable plus un droit d'écriture : délimitez et vérifiez avant d'élargir"
]} />

## Ensuite

- [Connecteurs (MCP) dans les applications](/docs/claude-app/connectors)
- [Claude dans Chrome et computer use](/docs/claude-app/chrome-and-computer-use)
- [Sécuriser les agents et les outils](/docs/security/securing-agents)

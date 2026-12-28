# Claude Dashboards et Claude Motion

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-app/dashboards-and-motion · AILmanac (CC BY 4.0) · last verified 2026-10-20

Le 8 octobre 2026, Claude a gagné deux nouveaux modèles d'artefacts : Dashboards, qui écrit une requête SQL par graphique sur votre entrepôt de données, et Motion, qui anime sous forme de code modifiable plutôt que de vidéo générée. Ce qu'ils sont vraiment, la matrice des offres, le modèle de partage qui piège tout le monde et quand ne pas les utiliser.

<LevelBadge level="beginner" />

<VerifyNote lastVerified="2026-10-20" source="https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them">
Annoncé le **8 octobre 2026**. **Claude Dashboards** est en bêta sur **Pro, Max, Team et Enterprise** ; **Claude Motion** est en bêta sur **Team et Enterprise** seulement. Le même jour, **Docs, Slides et Design sont sortis de bêta et sont devenus disponibles sur toutes les offres, y compris Free** ; sur Enterprise, ils se sont activés par défaut le **15 octobre 2026**. Les deux bêtas sont désactivées par défaut sur Enterprise tant qu'un propriétaire ne les active pas. La disponibilité et les listes de connecteurs évoluent vite : vérifiez dans le Centre d'aide avant de construire quoi que ce soit dessus.
</VerifyNote>

Deux nouveaux **modèles** sont arrivés dans le panneau des artefacts le 8 octobre 2026, et ce ne sont pas des variantes de ceux qui existaient déjà. **Claude Dashboards** sort de la conversation pour aller dans votre entrepôt de données. **Claude Motion** produit ce que les autres modèles ne peuvent pas : une image animée, et il la produit sous forme de code, pas de vidéo.

La même annonce a discrètement mis fin à la bêta de **Docs, Slides et Design**, désormais disponibles sur toutes les offres, Free comprise. Si vous lisez une page AILmanac (ou un autre guide) écrite avant le 8 octobre affirmant que ces trois-là sont « payants, en bêta », cette phrase est désormais fausse.

<Callout type="objectives" items={[
  "Distinguer Dashboards et Motion des modèles que vous avez déjà, et d'un artefact ordinaire",
  "Savoir exactement quelle offre a quoi, et ce qu'un propriétaire Enterprise doit activer",
  "Comprendre l'unique mécanisme derrière chacun : une requête SQL par graphique et une animation compilée à partir de code modifiable",
  "Éviter le piège du partage : qui voit quoi quand vous partagez un dashboard, et pourquoi un artefact adossé à un connecteur ne peut jamais avoir de lien public",
  "Reconnaître les trois tâches pour lesquelles ce sont les mauvais outils",
  "Agir avant l'échéance Claude Design du 14 décembre 2026"
]} />

## Les cinq modèles en un coup d'œil

```mermaid
flowchart TD
  A[Artifact panel] --> B[Docs]
  A --> C[Slides]
  A --> D[Design]
  A --> E[Dashboards]
  A --> F[Motion]
  B --> B1[All plans - GA]
  C --> C1[All plans - GA]
  D --> D1[All plans - GA]
  E --> E1[Pro, Max, Team, Enterprise - beta]
  F --> F1[Team, Enterprise - beta]
```

| Modèle | Ce qu'il produit | Offres | Statut |
| --- | --- | --- | --- |
| **Docs** | Un document vivant à plusieurs onglets | Toutes, Free comprise | GA |
| **Slides** | Une présentation prête à projeter | Toutes, Free comprise | GA |
| **Design** | Visuels, maquettes, prototypes | Toutes, Free comprise | GA |
| **Dashboards** | Des graphiques alimentés par des requêtes en direct sur vos données | Pro, Max, Team, Enterprise | Bêta |
| **Motion** | Une courte animation, exportée en MP4 | Team, Enterprise | Bêta |

Sur **Enterprise**, les deux nouveaux modèles sont **désactivés tant qu'un propriétaire ne les active pas** dans les réglages de l'organisation, sous Artifacts ; il peut aussi limiter l'accès à des groupes précis avec des rôles personnalisés. Sur **Team**, Motion est **activé par défaut**.

## Claude Dashboards

### Le mécanisme, en une phrase

Vous posez une question en langage courant ; **Claude écrit une requête SQL pour chaque graphique et l'exécute sur votre source de données.** C'est tout le produit, et le comprendre explique chacune des forces et des limites qui suivent.

Entrepôts de données pris en charge : **Amazon Redshift, BigQuery, ClickHouse, Databricks et Snowflake**. Il peut aussi lire des applications déjà connectées à Claude, **Salesforce** en tête.

### Pourquoi la requête par graphique compte

Comme chaque graphique repose sur une requête nommée plutôt que sur le souvenir d'un modèle, un dashboard est **auditable comme une réponse de chat ne l'est pas**. Chaque graphique affiche **sa propre requête** et **la date du dernier rafraîchissement de ses données**. Le problème habituel de confiance s'inverse : au lieu de vous demander « Claude a-t-il halluciné ce chiffre ? », vous cliquez sur le graphique et lisez le SQL qui l'a produit.

C'est la seule habitude à prendre dès le premier jour.

<Steps items={[
  {title: "Demandez la décision, pas le graphique", body: "« Construis un dashboard du pipeline de ce trimestre par région » vous donne un graphique. « Je dois décider où déplacer deux commerciaux le trimestre prochain : montre-moi ce qui me le dirait » vous donne le graphique plus la comparaison qui le rend exploitable. Le conseil d'Anthropic est de dire ce que vous voulez savoir, pas seulement quoi tracer."},
  {title: "Nommez les tables ou l'application", body: "Dites où vivent les données. Désigner une table précise de l'entrepôt ou une application connectée fait la différence entre une requête et trois suppositions."},
  {title: "Ouvrez la requête de chaque graphique avant de vous fier au chiffre", body: "C'est l'étape que l'on saute. Lisez le SQL : vérifiez la plage de dates, le filtre, la jointure, et s'il compte des lignes ou additionne une colonne. Le vrai mode de défaillance ici n'est pas l'invention, c'est un chiffre qui a l'air juste mais vient du mauvais filtre."},
  {title: "Affinez par la conversation", body: "« Ajoute un filtre par région », « sépare nouveaux et renouvellements », « utilise les trimestres fiscaux ». Claude réécrit la requête au lieu de redessiner une image figée."},
  {title: "Passez le relais quand ça devient profond", body: "La formulation d'Anthropic est explicite : les dashboards sont faits pour des questions rapides et exploratoires. Quand une question demande une vraie analyse, envoyez le dashboard vers un outil conçu pour cela."}
]} />

<PromptCard title="Un brief de dashboard qui produit quelque chose d'exploitable">{`Build me a dashboard from our Snowflake warehouse (schema: SALES_PROD).

The decision I'm making: which two regions get the next headcount.

Show me:
  1. Closed-won revenue by region, last 4 fiscal quarters, as a trend
  2. Win rate by region over the same period
  3. Average deal cycle in days by region
  4. Open pipeline by region, split new business vs renewal

Rules:
- Use fiscal quarters, not calendar.
- Exclude deals marked is_test = true.
- For every chart, label the exact table you queried.
- If a field I named doesn't exist, say so and ask — do not substitute
  a similar-sounding column.`}</PromptCard>

Cette dernière règle mérite sa place. La pire erreur de dashboard n'est pas un graphique cassé : c'est un graphique plausible construit sur `amount` alors que vous vouliez `amount_arr`.

### Envoyer un dashboard ailleurs

Un dashboard est un point de départ, pas un domicile. Anthropic cite comme destinations **Amplitude, Grafana, Hex, Mixpanel, Omni, Perplexity, PostHog et Sigma**, avec **Databricks Genie, Looker, monday.com et Tableau** annoncés.

Lisez cette liste comme une déclaration d'intention : Dashboards se positionne comme le **moyen le plus rapide de poser une question**, et explicitement pas comme le remplaçant de l'outil BI où vivent vos métriques gouvernées.

### Le modèle de partage : à lire avant de partager quoi que ce soit

Les dashboards sont d'abord **privés**. En partager un en fait un artefact qui appelle un connecteur, et ces artefacts suivent des règles qui surprennent presque tout le monde :

<Callout type="warning" items={[
  "Les requêtes s'exécutent avec les droits du lecteur, pas les vôtres. Selon Anthropic : « When someone opens your artifact, it connects to their connectors and data sources. » Deux collègues peuvent ouvrir le même dashboard et voir légitimement des chiffres différents.",
  "Un lecteur sans accès voit une erreur, pas vos données : « If they don't have access to an underlying data source, that part of the artifact shows an error instead of your data. » C'est le bon fonctionnement, et c'est aussi pourquoi votre dashboard paraît cassé à la personne à qui vous l'avez envoyé.",
  "Il n'y a pas de lien public. « There are no external or public links and no per-person recipient selection. Anyone in your organization who has the link can open the artifact. » Données en direct et accès externe sans connexion sont incompatibles sur une même page.",
  "Connecter des applications à un artefact est une capacité web et bureau sur Pro, Max, Team et Enterprise. Ne bâtissez pas un circuit de relecture pensé pour le mobile autour de cela."
]} />

Conséquence pratique : **un dashboard est un instrument interne, pas un livrable client.** Si un destinataire externe a besoin des chiffres, exportez-les dans un Doc, une présentation ou un fichier généré et envoyez cela.

## Claude Motion

### Pas un modèle vidéo

C'est le fait que la plupart des articles se trompent à rapporter, autant le dire clairement : **Motion ne génère pas de vidéo.** Claude écrit du **code modifiable** qui anime texte, chiffres, formes, images et graphiques, et l'artefact se joue comme une courte vidéo. Conséquence directe, selon les mots d'Anthropic : il **ne peut pas créer de séquences réalistes ni de personnes**.

Cette restriction est aussi tout l'avantage. Parce que l'animation *est* un programme :

- Vous pouvez changer **un mot, un chiffre ou une valeur de minutage** et tout le reste reste identique.
- Le même brief, relancé après une correction de données, donne toujours la même animation, pas un nouveau tirage au sort.
- Vous pouvez la diriger en langage courant (« ralentis la deuxième scène ») ou la modifier directement dans l'éditeur.

Si ce mécanisme vous semble familier, c'est la même idée que la [chaîne de vidéos explicatives pilotées par code](/docs/models/ai-explainer-videos-code-driven) : Motion en est la version native, sans installation.

### Bien l'utiliser

<Steps items={[
  {title: "Préférez-le à une présentation seulement quand le mouvement porte du sens", body: "Une séquence, un processus, une valeur qui évolue dans le temps, un parcours d'étapes. Si le contenu est une liste, faites plutôt des Slides : animer une liste est plus lent à produire et à lire."},
  {title: "Annoncez d'emblée le public, le lieu et la durée", body: "« 30 secondes, pour une réunion générale, sur un grand écran derrière moi » et « 90 secondes, pour l'e-mail d'accueil des nouveaux clients » donnent des animations légitimement différentes. Joignez le rapport ou les données sources au lieu de les retaper."},
  {title: "Créez-la depuis le chat, ou choisissez le modèle", body: "Demandez dans n'importe quelle conversation, choisissez Output puis Motion dans la zone de saisie, ou partez d'un modèle Motion dans l'onglet Artifacts. Choisissez explicitement quand Claude s'obstine à produire une présentation."},
  {title: "Itérez sur une seule chose à la fois", body: "« Ralentis la deuxième scène », « fais apparaître le chiffre d'affaires après la fin du tracé du graphique ». Les changements uniques passent de façon fiable ; une liste de cinq rarement."},
  {title: "Exportez en MP4 et finissez ailleurs si besoin", body: "Anthropic cite Adobe, Descript, HeyGen, Higgsfield, invideo, Luma AI et Runway comme outils où ouvrir le résultat, avec Canva et Captions annoncés. Voix off, sous-titres et musique ne sont pas documentés comme fonctions de Motion : prévoyez de les ajouter en aval."}
]} />

<PromptCard title="Briefer une animation qui ne demande pas de second essai">{`Turn the attached Q3 report into a 30-second animated explainer.

Audience: the whole company at an all-hands, on a projector behind
a speaker. It plays once, with no narration from the file itself.

Structure, four scenes:
  1. The one number that matters (revenue, with last quarter for contrast)
  2. Where the growth came from — animate the regional chart drawing in
  3. The one thing that got worse, stated plainly
  4. What we're doing about it next quarter, three short lines

Constraints:
- Readable from the back of a room: large type, high contrast,
  no more than seven words on screen at once.
- No decorative motion. Every movement should mean something changed.
- Use only figures from the attached report. If a number I asked for
  isn't in it, leave the slot empty and tell me.`}</PromptCard>

## Quand ce sont les mauvais outils

Une référence honnête dit ce qu'une fonction fait mal. Trois cas :

| Vous voulez… | N'utilisez pas | Utilisez plutôt |
| --- | --- | --- |
| Une métrique gouvernée suivie par toute l'entreprise | Dashboards : il répond à des questions, il ne définit pas de métriques | Votre couche BI ; envoyez-y le dashboard |
| Une page de données en direct qu'un client ouvre sans se connecter | Dashboards : les artefacts à connecteur n'ont pas de lien public | Exportez les chiffres dans un [Doc ou une présentation](/docs/claude-app/one-claude-docs-and-slides), ou un [fichier généré](/docs/claude-app/generating-files) |
| Des séquences filmées, un présentateur, un visage qui parle | Motion : aucun modèle vidéo derrière | Un outil vidéo ; le MP4 de Motion peut y être un élément |

Et une remarque de coût valable pour les deux : **il n'y a pas de prix séparé.** Dashboards et Motion comptent dans les limites d'usage de votre offre comme le reste, et Anthropic signale que les animations longues ou complexes consomment davantage de votre quota. La page [Offres et facturation](/docs/claude-app/plans-and-billing) donne le principe général.

## Une échéance à noter dans votre agenda

Les changements du 8 octobre s'accompagnent d'un arrêt. **Le site autonome Claude Design ferme le 14 décembre 2026**, après quoi `claude.ai/design` vous mène simplement à Claude.

Si votre équipe l'a utilisé, c'est une vraie tâche datée :

<Steps items={[
  {title: "Migrer les design systems depuis la page Artifacts", body: "Ouvrez Artifacts dans Claude et cliquez sur « Migrate team design systems », depuis la bannière ou le menu Claude Design. Chaque design system migré conserve son propriétaire et les personnes avec qui il était partagé. Toute personne pouvant utiliser Claude Design peut lancer la migration : ce n'est pas réservé au propriétaire."},
  {title: "Savoir ce qui ne suivra pas", body: "Les design systems vides et ceux construits à partir d'un thème de départ intégré ne sont pas migrés. Ni vos conversations avec Claude, ni les commentaires sur les projets et design systems : ils restent dans la version autonome et sont supprimés à sa fermeture."},
  {title: "Sauvegarder ce dont vous avez besoin dans les conversations et commentaires", body: "C'est la partie irréversible. Les liens publics vers les projets de la version autonome cessent aussi de fonctionner après sa fermeture."},
  {title: "Vérifier un effet de bord de visibilité", body: "Un design system publié et non privé devient visible par toute l'organisation après la migration. Vérifiez lesquels sont concernés avant de cliquer."},
  {title: "Enterprise : confirmer d'abord les réglages", body: "Les artefacts doivent être activés et, sur Enterprise, les design systems sont désactivés par défaut tant qu'un administrateur ne les active pas. Faites-le avant la migration, pas après."}
]} />

## Termes à connaître

<Flashcards cards={[
  {front: "Modèle (template)", back: "Une forme de départ pour un artefact, pas une application à part. Il y en a désormais cinq : Docs, Slides, Design (tous GA, toutes les offres) plus Dashboards et Motion (bêta)."},
  {front: "Claude Dashboards", back: "Un modèle en bêta sur Pro, Max, Team et Enterprise. Vous demandez en langage courant ; Claude écrit une requête SQL par graphique et l'exécute sur Redshift, BigQuery, ClickHouse, Databricks, Snowflake ou une application connectée comme Salesforce."},
  {front: "Requête par graphique", back: "Chaque graphique expose le SQL qui l'a produit et la date du dernier rafraîchissement des données. La lire, c'est vérifier un chiffre au lieu de lui faire confiance."},
  {front: "Claude Motion", back: "Un modèle en bêta sur Team et Enterprise qui produit une courte animation sous forme de code modifiable (pas de vidéo générée), exportable en MP4. Il ne peut pas créer de séquences réalistes ni de personnes."},
  {front: "Artefact à connecteur", back: "Un artefact qui appelle un connecteur quand on le consulte. Ses requêtes utilisent les connexions du lecteur, et il ne peut jamais recevoir de lien externe ou public."},
  {front: "Questions rapides et exploratoires", back: "Le périmètre fixé par Anthropic pour Dashboards. C'est une façon rapide de demander, pas un remplacement de la couche BI où vivent les métriques gouvernées."},
  {front: "14 décembre 2026", back: "La date de fermeture du site autonome Claude Design. Migrez les design systems depuis la page Artifacts avant ; les conversations, commentaires et liens publics de projets de la version autonome sont supprimés."}
]} />

## Quiz

<Quiz questions={[
  {q: "Vous construisez un dashboard à partir de votre entrepôt Snowflake et le partagez avec un collègue aux permissions plus étroites que les vôtres. Que voit-il ?", options: ["Vos chiffres, car le dashboard met en cache les résultats du créateur", "Ses propres chiffres là où il a accès, et une erreur sur les parties auxquelles il n'a pas accès", "Rien : le partage d'un artefact à connecteur n'est pas pris en charge", "Une demande d'accès envoyée vers vous pour approbation"], answer: 1, explain: "Un artefact partagé se connecte aux connecteurs et sources de données du lecteur : deux personnes peuvent légitimement voir des résultats différents. Sans accès à une source, cette partie affiche une erreur au lieu de vos données."},
  {q: "Un client veut un lien vers votre dashboard en direct, à ouvrir sans compte Claude. Quelle est la voie prise en charge ?", options: ["Générer un lien public depuis la fenêtre de partage", "Le publier comme artefact externe en lecture seule", "Il n'existe pas de lien public pour un artefact à connecteur : exportez les chiffres dans un doc, une présentation ou un fichier et envoyez-le", "Convertir le dashboard en instantané puis le partager publiquement"], answer: 2, explain: "Les artefacts à connecteur n'ont ni liens externes ou publics ni sélection de destinataires : toute personne de votre organisation ayant le lien peut l'ouvrir, personne à l'extérieur. Données en direct et accès externe sans connexion sont incompatibles."},
  {q: "Quelle affirmation sur Claude Motion est vraie ?", options: ["Il génère de la vidéo avec un modèle vidéo et peut donc produire des présentateurs réalistes", "Il écrit du code modifiable qui anime texte, graphiques et formes, et ne peut donc pas produire de séquences réalistes ni de personnes", "Il transforme automatiquement les Slides en vidéo", "Il est disponible sur toutes les offres, Free comprise"], answer: 1, explain: "Motion écrit du code au lieu d'appeler un modèle de génération vidéo. C'est pourquoi il ne peut pas créer de séquences réalistes ni de personnes, et pourquoi on peut changer un mot, un chiffre ou un minutage sans toucher au reste. Il est en bêta sur Team et Enterprise seulement."},
  {q: "Vous êtes sur l'offre Free. Qu'est-ce que vous pouvez utiliser aujourd'hui ?", options: ["Dashboards, car il est sorti de bêta le 8 octobre", "Motion, car il est activé par défaut", "Docs, Slides et Design : les trois sont sortis de bêta le 8 octobre et sont sur toutes les offres, Free comprise", "Aucun des modèles"], answer: 2, explain: "Le 8 octobre 2026, Docs, Slides et Design sont passés hors bêta sur toutes les offres, Free comprise (sur Enterprise, activés par défaut le 15 octobre). Dashboards est resté en bêta sur les offres payantes, et Motion en bêta sur Team et Enterprise seulement."}
]} />

<Callout type="takeaways" items={[
  "8 octobre 2026 : Dashboards et Motion arrivent en bêta ; Docs, Slides et Design sortent de bêta et atteignent toutes les offres, Free comprise. Tout guide qui les dit encore « payants, en bêta » est périmé.",
  "Dashboards écrit une requête SQL par graphique. Ouvrez la requête avant de vous fier au chiffre : le vrai risque est une valeur d'apparence juste issue du mauvais filtre ou de la mauvaise colonne.",
  "Les dashboards partagés s'exécutent avec les droits du lecteur. Chacun voit des données différentes, et un lecteur sans accès voit une erreur : c'est voulu.",
  "Aucun artefact à connecteur ne peut avoir de lien public. Un dashboard est un instrument interne ; pour l'extérieur, exportez.",
  "Motion, c'est du code, pas de la vidéo : modifiable à l'infini et parfaitement reproductible, mais jamais de séquences ni de personnes. Voix off et sous-titres non documentés : ajoutez-les en aval.",
  "Anthropic réserve Dashboards aux questions rapides et exploratoires et cite des destinations comme Grafana, Hex et Sigma. Voyez-y le moyen le plus rapide de demander, pas votre couche BI.",
  "À noter : le site autonome Claude Design ferme le 14 décembre 2026. Migrez les design systems depuis la page Artifacts et sauvegardez d'abord conversations et commentaires, qui seront supprimés."
]} />

## Sources et pour aller plus loin

- Anthropic : [Build live dashboards and animate explainers with Claude](https://claude.com/resources/articles/dashboards-and-motion) (annonce du 8 octobre 2026 ; listes des connecteurs et des destinations)
- Centre d'aide Anthropic : [What are artifacts and how do I use them?](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) (les cinq modèles et leur disponibilité exacte par offre)
- Centre d'aide Anthropic : [Get started with Claude Dashboards](https://support.claude.com/en/articles/17454700-get-started-with-claude-dashboards) (création, requêtes par graphique, partage, périmètre et limites d'usage)
- Centre d'aide Anthropic : [Get started with Claude Motion](https://support.claude.com/en/articles/17454997-get-started-with-claude-motion) (création, édition, export MP4, offres et réglages d'organisation)
- Centre d'aide Anthropic : [Use live artifacts](https://support.claude.com/en/articles/14729249-use-live-artifacts-in-claude-cowork) (quelles connexions s'exécutent à la consultation et pourquoi il n'y a pas de lien public)
- Centre d'aide Anthropic : [Migrate from standalone Claude Design to Claude](https://support.claude.com/en/articles/17440474-migrate-from-standalone-claude-design-to-claude) (la fermeture du 14 décembre 2026 et ce qui n'est pas migré)

## Ensuite

- [Claude Sheets, Whiteboards et Meetings](/docs/claude-app/sheets-whiteboards-and-meetings) : le lancement du 10 novembre 2026, où **Dashboards est passé en GA sous le nom de Claude Data**, avec les limites des nouvelles surfaces tableur et tableau blanc
- [Artifacts : des résultats vivants et exécutables](/docs/claude-app/artifacts) : le panneau où s'affichent les cinq modèles
- [Un seul Claude : la fusion, Claude Docs et Claude Slides](/docs/claude-app/one-claude-docs-and-slides) : les trois modèles GA en détail, et leurs limites
- [Connecteurs](/docs/claude-app/connectors) : brancher les sources de données qu'interroge Dashboards
- [Playbook d'analyse de données](/docs/playbooks/data-analysis) : le travail d'analyse auquel un dashboard passe le relais

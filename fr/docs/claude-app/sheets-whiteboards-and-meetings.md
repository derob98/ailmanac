# Claude Sheets, Whiteboards et Meetings

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-app/sheets-whiteboards-and-meetings · AILmanac (CC BY 4.0) · last verified 2026-11-12

Le 10 novembre 2026, Claude s'est doté d'un tableur, d'un tableau blanc, d'un participant de réunion, et Dashboards a été rebaptisé Claude Data. La presse a dit ce que c'est ; cette page dit ce qu'ils ne savent pas faire — le plafond de 100 000 cellules, les 144 fonctions, les tableaux croisés dynamiques et le rechercher-remplacer absents, l'écart HIPAA/ZDR qui exclut les équipes réglementées, et le comportement qui fait quitter silencieusement votre appel à Claude.

<LevelBadge level="beginner" />

# Claude Sheets, Whiteboards et Meetings

Le **10 novembre 2026**, Claude a cessé d'être une fenêtre de discussion qui *produit* des fichiers de travail pour devenir un lieu où vit le fichier de travail. Quatre choses sont arrivées en même temps :

- **Claude Sheets** — un vrai tableur dans Claude, en bêta.
- **Claude Whiteboards** — un tableau visuel partagé, en bêta.
- **Claude Meetings** — Claude comme participant nommé d'un appel Google Meet.
- **Claude Data** — la bêta Dashboards, rebaptisée et disponible pour tous.

Tous les médias ont couvert ce que ces outils *sont* en quelques heures. Presque personne n'a noté ce qu'ils **ne sont pas** — et la liste des lacunes est là où se joue chaque vraie décision, car elle détermine si vous pouvez déplacer un flux de travail dans Claude ou si vous devez le garder dans Excel.

<Callout type="objectives" items={[
  "Les limites strictes exactes de Claude Sheets : 100 000 cellules, 144 fonctions, et les onze fonctionnalités absentes de la bêta",
  "Pourquoi Sheets et Claude Data ont des modèles de données opposés — et lequel vous voulez réellement",
  "L'écart de conformité qui exclut les organisations HIPAA-ready, CMEK et à rétention de données zéro",
  "Le réglage par défaut d'Enterprise qui rend tout cela invisible à vos utilisateurs tant qu'un propriétaire n'a pas actionné un interrupteur",
  "Ce que la restauration de l'historique des versions détruit dans une feuille partagée",
  "La condition qui fait quitter votre réunion à Claude de lui-même, en pleine conversation",
  "« Connecteurs interactifs » contre les connecteurs que vous avez déjà — un mécanisme différent, pas une liste plus longue",
]} />

<VerifyNote lastVerified="2026-11-12" source="https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets">
Sheets, Whiteboards et Meetings sont tous **en bêta** à la date de cette page et leurs listes de fonctionnalités bougent chaque semaine — plusieurs des éléments « non pris en charge » ci-dessous sont du genre à arriver dans un mois. Les chiffres proviennent des articles du Centre d'aide d'Anthropic pour [Sheets](https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets) et [Whiteboards](https://support.claude.com/en/articles/18324319-get-started-with-claude-whiteboards) et de l'annonce de lancement, tous lus le 2026-11-12. **Un conflit de sources en cours :** l'article de lancement d'Anthropic présente Claude Meetings comme « coming soon », alors que l'article de TechCrunch du même jour le décrit comme lancé en bêta sur Team et Enterprise. Considérez la disponibilité de Meetings comme incertaine et consultez le Centre d'aide avant de bâtir un plan dessus.
</VerifyNote>

## La matrice des formules

| Surface | Statut | Formules | Valeur par défaut Enterprise |
| --- | --- | --- | --- |
| **Claude Sheets** | Bêta | Pro, Max, Ultra, Team, Enterprise | **Désactivé** jusqu'à ce qu'un propriétaire l'active |
| **Claude Whiteboards** | Bêta | Pro, Max, Ultra, Team, Enterprise | **Désactivé** jusqu'à ce qu'un propriétaire l'active |
| **Claude Data** | **GA** (était la bêta Dashboards) | Toutes les formules payantes | Activé par défaut à partir du **19 novembre 2026** |
| **Claude Meetings** | Bêta / annoncé — voir la note ci-dessus | Team, Enterprise | Soumis à l'administrateur |

Deux choses qui surprennent :

**Les formules gratuites n'en ont aucune.** Sheets et Whiteboards commencent à Pro. La ligne est plus nette que celle tracée le 8 octobre, quand Docs, Slides et Design *sont sortis* de la bêta et sont devenus disponibles sur toutes les formules, Free compris.

**Sur Enterprise, tout est désactivé tant que quelqu'un ne l'active pas.** Les formules Team ont Sheets et Whiteboards activés par défaut ; pas Enterprise. Si vous êtes un utilisateur Enterprise qui lit la couverture du lancement et ne voit aucune vignette Sheets dans votre onglet Artifacts, rien n'est cassé — un propriétaire doit l'activer dans les paramètres de l'organisation. Whiteboards n'est en outre **pas du tout disponible dans Claude for Teachers**.

## Claude Sheets : sa vraie forme

Ce qui distingue Sheets de « Claude vous génère un .xlsx », c'est que **Claude modifie les cellules dans la même feuille que vous**, en décrivant chaque changement à mesure qu'il le fait, et que la feuille est un artifact partageable que votre équipe peut ouvrir et co-éditer. C'est une surface vivante, pas un téléchargement.

Vous y accédez de deux façons : demandez dans n'importe quelle conversation (« construis-moi un suivi de campagne »), ou ouvrez l'**onglet Artifacts** et choisissez la vignette Sheets — en décrivant ce que vous voulez ou en partant d'une feuille vierge.

### Ce que contient la bêta

- **144 fonctions.** Pas « la bibliothèque de fonctions d'Excel ». Cent quarante-quatre.
- Des formules que vous écrivez vous-même, plus l'édition directe des cellules — c'est un tableur, pas une zone de prompt.
- **Mise en forme conditionnelle**, listes déroulantes, cases à cocher.
- Graphiques : barres, courbes, secteurs et toute une gamme d'autres types.
- Plusieurs onglets.
- **Commentaires de cellule** et édition simultanée multi-utilisateur.
- **Import** depuis CSV, Google Sheets et Excel. **Export** vers .xlsx ou CSV, ou « Send to » une application partenaire.
- Historique des versions avec restauration.

### Le plafond strict

**Une feuille contient jusqu'à 100 000 cellules.**

Ce chiffre mérite qu'on s'y arrête, car les gens de tableur lisent « 100 000 » comme « largement suffisant » et ce n'est souvent pas le cas. 100 000 cellules, c'est **un tableau de 20 colonnes sur 5 000 lignes**. Un an de données quotidiennes sur 20 indicateurs fait 7 300 cellules — confortable. Un mois d'exports par transaction d'un magasin de taille moyenne, non. Et le plafond porte sur les *cellules* : les colonnes d'apparence vide que vous avez mises en forme comptent aussi.

Avant de déplacer un flux de travail, faites le calcul : colonnes × lignes, par onglet, additionnés.

### Ce qui n'est pas pris en charge

Cette liste est le véritable critère de décision, la voici en entier. Absent de la bêta :

| Catégorie | Non disponible |
| --- | --- |
| **Manipulation de données** | Tableaux croisés dynamiques, **rechercher-remplacer**, tri multi-colonnes, vues filtrées, listes déroulantes à choix multiple |
| **Gouvernance** | Plages protégées |
| **Export** | Export PDF |
| **Fonctions avancées d'Excel** | Macros, VBA, Power Query, DAX, mise en page d'impression |
| **Fraîcheur des données** | **Sheets ne peut pas récupérer de données en direct depuis les applications connectées** |
| **Mobile** | Accès basique en **lecture seule** uniquement |

Trois de ces points méritent d'être soulignés.

**Pas de rechercher-remplacer.** Ce n'est pas une fonction avancée, c'est `Ctrl+H`. Son absence dit honnêtement où en est la bêta : c'est un tableur que vous construisez et sur lequel vous raisonnez avec Claude, pas un où l'on fait de la chirurgie mécanique en masse. La réponse prévue est de *demander à Claude* d'effectuer le changement — ce qui marche, et reste plus lent et moins déterministe que le raccourci clavier.

**Pas de plages protégées.** Combiné à l'édition multi-utilisateur et à un agent qui écrit dans les cellules, cela donne un document partagé où rien ne peut être verrouillé. Pour un suivi de planification, ça va. Pour une feuille qui alimente une décision, partez du principe que n'importe quelle cellule peut changer.

**Pas de données en direct depuis les applications connectées.** Voir la section suivante — c'est le fait d'architecture le plus important de Sheets.

<Callout type="warning" items={[
  "La restauration de l'historique des versions est destructrice. Restaurer une version antérieure d'une feuille supprime aussi toutes les modifications faites après ce point — y compris celles de vos collaborateurs. Dans une feuille que plusieurs personnes modifient en direct, « je reviens juste en arrière » est une action collective, pas un simple annuler personnel.",
]} />

## Sheets et Claude Data ont des modèles de données opposés

Ces deux outils sont sortis le même jour et il est facile de les confondre. Ils reposent sur des hypothèses opposées, et choisir le mauvais est l'erreur la plus coûteuse possible ici.

| | **Claude Sheets** | **Claude Data** |
| --- | --- | --- |
| Où vivent les chiffres | **Dans la feuille.** Saisis, importés ou écrits par Claude | **Dans votre entrepôt de données ou votre CRM.** Claude l'interroge |
| Fraîcheur | Un **instantané**. Ne peut pas récupérer de données en direct depuis les applications connectées | **En direct**, avec mise en cache et fréquence d'actualisation configurable |
| Qui peut s'y fier | Toute personne présente dans la pièce | Votre équipe data, via des **définitions de requêtes certifiées** |
| Modèle d'édition | Chacun modifie n'importe quelle cellule | Défini par requête ; les lecteurs peuvent être limités à certaines requêtes |
| Bon pour | Suivis, budgets, plans, analyses ponctuelles, modèles brouillons | Reporting, indicateurs sur lesquels tout le monde doit s'accorder, récit de données |

L'indice, c'est la fonction des **requêtes certifiées** de Claude Data : votre équipe data peut certifier les requêtes que tout le monde devrait utiliser, précisément pour que deux tableaux de bord ne se contredisent pas sur le même chiffre. C'est un mécanisme de gouvernance. Sheets n'a pas d'équivalent, par conception — c'est un document, et les documents dérivent.

Donc : si le chiffre doit rester le même demain et pour tout le monde, il relève de **Claude Data**. Si vous êtes en train de chercher quelque chose, il relève de **Sheets**. Notre page [Claude Dashboards & Claude Motion](/docs/claude-app/dashboards-and-motion) couvre le côté entrepôt en profondeur — notez que le nom « Dashboards » y est désormais **Claude Data**, et que les restrictions de formule de la bêta qui y sont décrites ont été levées à la disponibilité générale.

## L'écart de conformité

Pour Sheets, Anthropic indique que **HIPAA, CMEK et ZDR ne sont pas encore pris en charge** — une limite de la bêta. Whiteboards porte la restriction correspondante : indisponible pour les organisations HIPAA-ready, et non couvert par les configurations à rétention de données zéro.

Lisez cela clairement. Les organisations qui souffrent le plus de problèmes en forme de tableur — hôpitaux, cliniques, assureurs, quiconque est sous BAA — et les entreprises soucieuses de sécurité qui ont négocié une rétention de données zéro sont précisément celles qui **ne peuvent pas encore utiliser ces deux surfaces**. Si votre organisation est HIPAA-ready ou sous ZDR, la vignette peut ne pas apparaître, et si elle apparaît, l'utiliser serait en dehors de l'accord dans lequel vous pensez opérer. Confirmez auprès de la personne qui détient ce contrat avant d'y mettre de vraies données.

## Claude Whiteboards : une surface de réflexion, volontairement cloisonnée

Un tableau blanc est un artifact sur lequel vous, vos coéquipiers et Claude travaillez ensemble. Vous **dictez un vidage d'idées** au micro, ou vous tapez, ou vous esquissez — et Claude regroupe les idées liées, ordonne les étapes, relie les dépendances et le dessine sous forme de formes et de flèches. La dictée prend en charge **25 langues**, dont l'anglais, le français, l'allemand, l'espagnol, le chinois, le japonais et le coréen.

Quand la structure se stabilise, Claude transforme le tableau en document ou en présentation.

<Steps
  items={[
    {title: "Lancez-le", body: "Demandez dans n'importe quelle conversation (« lance un tableau blanc pour planifier notre lancement produit »), ou ouvrez l'onglet Artifacts et choisissez la vignette Whiteboards."},
    {title: "Déversez, n'organisez pas", body: "Dictez ou collez tout en vrac. La valeur est dans le regroupement et le séquencement que fait Claude — arriver avec une liste bien rangée gâche la fonction."},
    {title: "Travaillez en direct", body: "Tous ceux qui sont sur un tableau le modifient simultanément et peuvent réorganiser ce qui s'y trouve. Vous pouvez suivre un coéquipier pour voir ce qu'il regarde."},
    {title: "Partagez-le", body: "Invitez par e-mail. Inviter des personnes extérieures à votre organisation exige d'abord l'activation d'un paramètre d'organisation (Team/Enterprise)."},
    {title: "Convertissez-le", body: "Demandez à Claude de transformer le tableau en document ou en présentation, envoyez-le vers Lucid, Miro ou Zoho Vani, ou exportez un PNG."},
  ]}
/>

Les deux limites qui déterminent l'usage :

**Vous ne pouvez rien importer dans un tableau blanc.** Ni diagramme existant, ni fichier. Il démarre vide et grandit à partir de ce qui y est dit. L'export se fait en PNG ou par envoi à un partenaire ; il n'y a pas d'aller-retour.

**Claude ne peut pas voir vos applications connectées depuis un tableau blanc.** Il ne travaille qu'à partir du contenu du tableau. Le tableau blanc est donc une pièce fermée : pas d'entrepôt, pas de Jira, pas de Drive. C'est une vraie contrainte et sans doute la bonne pour une surface de brainstorming — mais « ramène les chiffres du trimestre dernier sur le tableau » se fait à la main.

Whiteboards fonctionne sur **le web, Claude Desktop et Claude Mobile**, et consomme vos limites d'usage de formule habituelles comme toute autre fonction de Claude.

## Claude Meetings : la règle de départ automatique

Claude rejoint un appel **Google Meet** comme participant visible — la prise en charge d'autres plateformes est décrite comme venant plus tard. Pendant l'appel, il peut rédiger le plan en discussion, poser une chronologie sur un tableau blanc, répondre aux questions dans le chat de la réunion et aller chercher dans les applications de travail connectées des éléments comme les chiffres de l'an dernier.

Le détail de conception à connaître avant même de l'utiliser :

<Callout type="key" items={[
  "Claude s'identifie comme participant et publie un avis dans le chat de la réunion — ce n'est jamais un auditeur silencieux.",
  "Il ne rejoindra pas d'appels avec des invités externes sauf si un administrateur l'a autorisé.",
  "Si un invité externe rejoint un appel où Claude est déjà présent, Claude part automatiquement."
]} />

Cette troisième règle est celle qui surprendra une équipe en pratique. Vous êtes à 25 minutes d'un appel de planification interne où Claude construit le plan en direct, un client ou un prestataire se connecte, et **Claude sort de lui-même.** Le comportement par défaut protège la confidentialité et se défend — mais si vous animez un appel où des personnes externes peuvent arriver, ne faites pas dépendre le résultat de la présence de Claude. Faites enregistrer l'artifact avant que la composition de la salle puisse changer.

## Connecteurs interactifs : un mécanisme différent, pas une liste plus longue

Lancés en même temps que ce qui précède et faciles à mal classer. Les [connecteurs](/docs/claude-app/connectors) que vous avez déjà reposent sur le Model Context Protocol : Claude **récupère du contexte** depuis une application. Les **connecteurs interactifs** intègrent l'application partenaire **dans l'interface de Claude**, pour que vous y travailliez sans changer d'onglet — et ils sont livrés avec des skills intégrées, de sorte qu'un commercial peut préparer un appel ou un comptable travailler sur des états financiers sur place.

Nommés au lancement : **Adobe, Atlassian, NetSuite**, plus **Salesforce** et **Workday** en bêta. **Claude auto-connect** est en bêta sur les formules Team et Enterprise éligibles.

La distinction compte quand vous décidez où vit un flux de travail : un connecteur de récupération signifie que Claude lit votre application ; un connecteur interactif signifie que votre application est désormais un panneau dans Claude.

## Choisir entre les cinq surfaces d'artifacts

<Steps
  items={[
    {title: "Des chiffres sur lesquels toute l'entreprise doit s'accorder", body: "Claude Data. Requêtes certifiées, actualisation en direct, lecteurs limités. C'est la seule des cinq qui offre une histoire de gouvernance."},
    {title: "Des chiffres que vous êtes en train d'établir", body: "Claude Sheets — si le résultat tient dans 100 000 cellules, n'a besoin d'aucune des onze fonctionnalités non prises en charge et si votre organisation n'est ni HIPAA-ready ni sous ZDR."},
    {title: "Une structure que vous n'avez pas encore", body: "Claude Whiteboards. Du non structuré en entrée, du regroupé et séquencé en sortie, puis converti en document ou en présentation. Acceptez qu'il ne voie pas vos autres systèmes."},
    {title: "Un récit pour d'autres personnes", body: "Claude Docs ou Slides — sortis de la bêta depuis le 8 octobre 2026 et sur toutes les formules, Free compris. Souvent la bonne destination pour le résultat d'un tableau blanc."},
    {title: "Une vraie analyse sur un vrai volume", body: "Toujours Excel, Sheets ou un notebook. Exportez en .xlsx ou CSV depuis Claude Sheets et finissez le travail là où existent les tableaux croisés dynamiques et Power Query."},
  ]}
/>

<PromptCard title="Obtenir une feuille utilisable du premier coup plutôt qu'au troisième essai">
{`Build me a <WHAT IT IS> in a sheet.

Purpose: <THE DECISION THIS SHEET HAS TO SUPPORT>
Tracked per row: <THE UNIT — one campaign, one candidate, one invoice>
Columns I need: <LIST, with the type of each: text / date / currency / dropdown / checkbox / formula>
Dropdowns: <FIELD> should be a single-select from <OPTIONS>
Calculations: <WHAT SHOULD BE A FORMULA RATHER THAN TYPED>
Conditional formatting: flag <CONDITION> so it's visible at a glance
Tabs: <ONE TAB PER…>, plus a summary tab that reads from the others
Size: roughly <N> rows to start

Constraints you must respect:
- Stay under 100,000 cells total across all tabs.
- Use only single-select dropdowns (multi-select isn't supported).
- Don't rely on pivot tables, filter views or multi-column sort — build any summary as
  formulas on a dedicated tab instead.
- Every number I'll type by hand goes in one clearly-labeled input area; everything
  derived is a formula referencing it.

Tell me the cell count when you're done.`}
</PromptCard>

Ce prompt a cette forme pour deux raisons. Nommer la décision que la feuille soutient transforme un tableau générique en bonnes colonnes — la consigne d'Anthropic est de dire à quoi sert la feuille et ce que vous voulez suivre. Et énoncer d'emblée les contraintes de la bêta évite que Claude propose un récapitulatif en forme de tableau croisé dynamique que vous devrez ensuite défaire.

<Flashcards
  cards={[
    {front: "Limite de cellules de Claude Sheets", back: "100 000 cellules par feuille — environ un tableau de 20 colonnes sur 5 000 lignes. Le plafond compte les cellules, pas les lignes, et les colonnes mises en forme mais vides comptent."},
    {front: "Fonctions dans la bêta de Sheets", back: "144. Un sous-ensemble délibéré, pas la bibliothèque d'Excel."},
    {front: "Absent de la bêta de Sheets", back: "Tableaux croisés dynamiques, rechercher-remplacer, tri multi-colonnes, vues filtrées, listes déroulantes à choix multiple, plages protégées, export PDF, macros, VBA, Power Query, DAX, mise en page d'impression."},
    {front: "Sheets contre Claude Data", back: "Sheets contient un instantané et ne peut pas récupérer de données en direct depuis les applications connectées. Claude Data interroge votre entrepôt ou votre CRM en direct, avec mise en cache et définitions de requêtes certifiées."},
    {front: "Requêtes certifiées", back: "Une fonction de Claude Data : l'équipe data certifie les requêtes que tout le monde devrait utiliser, pour que deux tableaux de bord ne se contredisent pas sur le même chiffre. Sheets n'a pas d'équivalent."},
    {front: "Écart de conformité (bêta)", back: "HIPAA, CMEK et ZDR ne sont pas encore pris en charge pour Sheets ; Whiteboards est indisponible pour les organisations HIPAA-ready et non couvert par les configurations à rétention de données zéro."},
    {front: "Valeur par défaut Enterprise", back: "Sheets et Whiteboards sont DÉSACTIVÉS sur Enterprise tant qu'un propriétaire ne les active pas dans les paramètres de l'organisation. Sur les formules Team, ils sont activés par défaut."},
    {front: "Restauration de l'historique des versions", back: "Restaurer une version antérieure d'une feuille supprime aussi toutes les modifications faites après ce point — y compris le travail des collaborateurs."},
    {front: "Import dans Whiteboards", back: "Il n'y en a pas. Les tableaux démarrent vides et grandissent à partir de ce qui y est dit ; Claude ne peut pas non plus lire le contexte des applications connectées depuis un tableau. L'export se fait en PNG, ou par envoi vers Lucid / Miro / Zoho Vani."},
    {front: "Départ automatique de Claude Meetings", back: "Claude ne rejoint pas les appels avec des invités externes sauf autorisation d'un administrateur, et quitte automatiquement un appel où il est déjà si un invité externe le rejoint."},
    {front: "Connecteurs interactifs", back: "Applications partenaires intégrées dans l'interface de Claude (Adobe, Atlassian, NetSuite ; Salesforce et Workday en bêta), avec des skills intégrées — à la différence des connecteurs MCP, qui récupèrent du contexte depuis une application."},
    {front: "Claude Data", back: "Le nom en disponibilité générale de ce qui était Claude Dashboards. Rebaptisé parce que les entreprises utilisent leurs données plus largement que des tableaux de bord. Toutes les formules payantes ; valeur par défaut Enterprise à partir du 19 novembre 2026."},
  ]}
/>

<Quiz
  questions={[
    {
      q: "Quelle est la limite stricte de capacité d'une feuille Claude Sheets ?",
      options: ["1 million de cellules, comme Google Sheets", "100 000 cellules", "10 000 lignes", "Il n'y a aucune limite documentée"],
      answer: 1,
      explain: "100 000 cellules par feuille. C'est environ un tableau de 20 colonnes sur 5 000 lignes — et le plafond compte les cellules sur l'ensemble des onglets, faites donc colonnes × lignes avant de migrer un flux de travail.",
    },
    {
      q: "Votre équipe a besoin d'un chiffre d'affaires unique sur lequel tous les tableaux de bord s'accordent, actualisé depuis l'entrepôt de données. Quelle surface ?",
      options: [
        "Claude Sheets, avec un CSV importé",
        "Claude Whiteboards",
        "Claude Data — il interroge l'entrepôt en direct et prend en charge les définitions de requêtes certifiées",
        "Claude Slides",
      ],
      answer: 2,
      explain: "Claude Data est le seul de ces outils à offrir une histoire de gouvernance : l'équipe data certifie les requêtes que tout le monde devrait utiliser, précisément pour que deux tableaux de bord ne se contredisent pas. Sheets contient un instantané et ne peut pas récupérer de données en direct depuis les applications connectées.",
    },
    {
      q: "Lequel de ces éléments n'est PAS disponible dans la bêta de Claude Sheets ?",
      options: ["La mise en forme conditionnelle", "Les listes déroulantes et cases à cocher", "Le rechercher-remplacer", "Les commentaires de cellule"],
      answer: 2,
      explain: "Le rechercher-remplacer est absent, avec les tableaux croisés dynamiques, le tri multi-colonnes, les vues filtrées, les listes déroulantes à choix multiple, les plages protégées et l'export PDF. La mise en forme conditionnelle, les listes déroulantes, les cases à cocher et les commentaires sont tous présents.",
    },
    {
      q: "Vous êtes sur Enterprise et ne voyez aucune vignette Sheets dans l'onglet Artifacts. Quelle est la raison la plus probable ?",
      options: [
        "Sheets n'est pas disponible sur Enterprise",
        "Sheets et Whiteboards sont désactivés par défaut sur Enterprise tant qu'un propriétaire ne les active pas dans les paramètres de l'organisation",
        "Vous devez passer à Ultra",
        "La fonction exige l'application de bureau",
      ],
      answer: 1,
      explain: "Enterprise est désactivé par défaut pour les deux bêtas ; les formules Team sont activées par défaut. Claude Data fait exception — il est passé en disponibilité générale et s'active par défaut pour Enterprise à partir du 19 novembre 2026.",
    },
    {
      q: "Claude est dans un appel Google Meet en train de rédiger un plan, et un invité externe se connecte. Que se passe-t-il ?",
      options: [
        "Claude reste mais arrête d'écrire",
        "Claude demande à l'hôte la permission de continuer",
        "Claude quitte automatiquement l'appel",
        "Rien ne change",
      ],
      answer: 2,
      explain: "Claude ne rejoint pas les appels avec des invités externes sauf autorisation d'un administrateur, et il part de lui-même si l'un d'eux rejoint un appel où il est déjà. Enregistrez l'artifact avant que la composition de la salle puisse changer.",
    },
    {
      q: "Votre organisation est HIPAA-ready. Pouvez-vous utiliser Claude Sheets et Whiteboards ?",
      options: [
        "Oui, les deux sont couverts comme toute autre fonction de Claude",
        "Non — HIPAA, CMEK et ZDR ne sont pas encore pris en charge pour Sheets, et Whiteboards est indisponible pour les organisations HIPAA-ready",
        "Seulement Sheets, pas Whiteboards",
        "Seulement avec un avenant signé pour chaque feuille",
      ],
      answer: 1,
      explain: "C'est la lacune la plus nette du lancement : les organisations qui souffrent le plus de problèmes de tableur sont celles qui en sont actuellement exclues. Confirmez auprès de la personne qui détient votre contrat BAA ou ZDR avant de placer de vraies données dans l'une ou l'autre surface.",
    },
  ]}
/>

## Sources et lectures complémentaires

- [Get started with Claude Sheets](https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets) — Centre d'aide d'Anthropic. Source des 144 fonctions, du plafond de 100 000 cellules, de la liste des fonctions non prises en charge, de la disponibilité par formule et des notes de conformité.
- [Get started with Claude Whiteboards](https://support.claude.com/en/articles/18324319-get-started-with-claude-whiteboards) — Centre d'aide d'Anthropic. Langues de dictée, collaboration et partage, cibles d'export, restrictions d'import et d'applications connectées.
- [Claude Whiteboards, Claude Sheets, and Claude Data](https://claude.com/resources/articles/sheets-whiteboards-data) — article de lancement d'Anthropic. Le renommage Dashboards → Claude Data et sa justification, les requêtes certifiées, les dates de disponibilité générale.
- [Working with Claude Sheets, Whiteboards, and Interactive Connectors](https://claude.com/resources/articles/more-ways-to-work-with-claude-sheets-whiteboards-and-interactive-connectors) — le mécanisme des connecteurs interactifs et la liste des partenaires de lancement.
- [Anthropic launches Claude Meetings](https://techcrunch.com/2026/11/10/anthropic-launches-claude-meetings-to-turn-workplace-discussions-into-plans-and-tasks/) — TechCrunch, 10 novembre 2026. Google Meet, l'auto-identification et le départ automatique, et l'affirmation de bêta Team/Enterprise qui contredit le « coming soon » d'Anthropic.
- [What are artifacts and how do I use them?](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) — le cadre des artifacts dans lequel tout cela s'inscrit.

## Ensuite

- [Claude Dashboards & Claude Motion](/docs/claude-app/dashboards-and-motion) — le côté entrepôt en profondeur, désormais livré sous le nom **Claude Data**.
- [Artifacts: Live, Runnable Outputs](/docs/claude-app/artifacts) — le panneau dans lequel tout cela s'affiche, et le reste de l'ensemble de modèles.
- [Connectors](/docs/claude-app/connectors) — les connecteurs de récupération basés sur MCP, aux côtés desquels se placent les connecteurs interactifs, sans les remplacer.

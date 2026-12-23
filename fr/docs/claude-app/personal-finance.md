# Personal Finance dans Claude : ce qu'il lit, et les trois limites de confidentialité

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-app/personal-finance · AILmanac (CC BY 4.0) · last verified 2026-11-09

Le guide de terrain de Personal Finance dans Claude (bêta, 5 nov. 2026) — les données exactes que Plaid transmet, la frontière d'entraînement entre le hub et l'extérieur, l'artifact qui peut lire les comptes du LECTEUR, où les chiffres se trompent, et ce que la déconnexion n'annule pas.

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Exactement quels champs Plaid transmet à Claude — et les trois catégories qu'il ne transmet PAS, même sur un compte d'investissement lié",
  "La frontière d'entraînement que personne ne lit attentivement : les conversations dans le hub Personal Finance sont exclues, celles à l'extérieur ne le sont pas",
  "La limite de partage qui devrait changer votre façon d'utiliser cette fonction : un artifact publié peut lire les comptes liés de quiconque l'ouvre",
  "Quatre raisons précises pour lesquelles un chiffre de Claude ne concordera pas avec votre application bancaire — et laquelle peut vous faire croire que vous avez plus d'argent que vous n'en avez",
  "Ce que la déconnexion supprime réellement, ce qu'elle laisse derrière elle pour toujours, et la seule action explicitement irréversible",
]} />

<VerifyNote lastVerified="2026-11-09" source="https://support.claude.com/en/articles/18185620-use-personal-finance-with-claude">
Personal Finance a été annoncé le **5 novembre 2026** et est **en bêta**, sur les formules **Pro, Max et Ultra**, **aux États-Unis uniquement**, avec des **banques américaines uniquement**. Il n'est explicitement *pas* disponible sur Free, Team ni Enterprise, et Anthropic indique que le déploiement est progressif — vous ne le verrez peut-être pas encore. Tout ce que contient cette page provient de l'[annonce](https://claude.com/resources/articles/introducing-personal-finance-in-claude) d'Anthropic et de son [article du centre d'aide](https://support.claude.com/en/articles/18185620-use-personal-finance-with-claude) ; le périmètre et les limites d'une bêta évoluent, confirmez donc les deux avant de vous appuyer sur un chiffre précis.
</VerifyNote>

Le **5 novembre 2026**, Anthropic a lancé la première fonction de Claude qui lit votre argent réel : **Personal Finance**, un hub dédié à `claude.ai/personal-finance` où vous liez vos comptes bancaires, cartes de crédit, prêts et investissements via Plaid, puis posez à Claude des questions sur vos propres dépenses.

La couverture de presse s'est arrêtée sur deux mêmes faits — *il utilise Plaid* et *il est en lecture seule* — et les deux sont vrais. Ce sont aussi les deux faits les moins intéressants. Ce qui changera réellement votre façon d'utiliser cette fonction est enfoui dans l'article d'aide : une frontière d'entraînement qui dépend de **la partie de l'application dans laquelle vous vous trouvez**, un comportement de partage d'artifacts réellement surprenant, et quatre façons distinctes dont le chiffre que Claude vous montre peut être faux en votre faveur.

Cette page couvre ce que la presse a passé sous silence.

## La version en un paragraphe

Vous ouvrez le hub Personal Finance, vous liez une banque via Plaid (vous vous connectez **chez votre banque**, Claude ne reçoit donc jamais votre mot de passe), et Claude obtient un accès en lecture seule aux soldes, aux plafonds de crédit et à jusqu'à 24 mois de transactions sur jusqu'à 16 banques. Les conversations **dans le hub** ne servent pas à entraîner les modèles d'Anthropic et sont exclues de la mémoire et de votre bilan mensuel ; les conversations **à l'extérieur** du hub relèvent de vos paramètres de confidentialité habituels. Claude ne peut ni déplacer, ni gérer, ni investir de l'argent, et Anthropic indique clairement que la fonction « n'est pas conçue pour donner des conseils en investissement ». Elle ne fonctionne pas dans Claude Code, les tâches Cowork, les tâches planifiées ni Claude Duet. La déconnexion arrête les lectures futures mais **n'annule pas** ce que Claude a déjà dit.

## La mise en place

<Steps items={[
  {title: "Ouvrez Personal Finance sur une surface prise en charge", body: "Claude sur le web, Claude Desktop, Claude pour iOS ou Claude pour Android — le point d'entrée est claude.ai/personal-finance. Anthropic cite l'absence d'accès depuis Claude Code parmi les limites actuelles ; lisez-la comme le périmètre d'aujourd'hui plutôt que comme un choix de conception définitif."},
  {title: "Lancez le parcours Plaid et connectez-vous CHEZ VOTRE BANQUE", body: "Plaid s'ouvre dans une nouvelle fenêtre sur le web, dans votre navigateur par défaut sur Desktop, dans l'application sur iOS, dans un onglet de navigateur sur Android. Vous vous authentifiez directement auprès de votre banque dans Plaid. Anthropic est explicite : Claude ne demande pas et ne voit pas votre mot de passe bancaire."},
  {title: "Terminez en moins de 10 minutes", body: "L'article d'aide donne une fenêtre stricte pour le passage à Plaid. Si vous bloquez sur une demande d'authentification à deux facteurs et revenez plus tard, relancez le parcours plutôt que d'attendre."},
  {title: "Lisez l'écran de consentement de Plaid plus attentivement que vous ne le voudriez", body: "Plaid peut vous demander de consentir au partage de données d'investissement, de crédit et de prêt. C'est le périmètre de Plaid, pas celui de Claude. Claude lit un ensemble plus étroit — voir la section suivante. Consentir à davantage au niveau de Plaid ne signifie pas que Claude en utilise davantage aujourd'hui, mais cela signifie que vous l'avez autorisé auprès de l'agrégateur."},
  {title: "Liez jusqu'à 16 banques — et réfléchissez aux seconds identifiants", body: "Vous pouvez garder deux identifiants à la même banque (un compte joint et un compte professionnel, par exemple). Faites-le délibérément : deux identifiants auprès d'un même établissement sont la cause la plus fréquente de soldes comptés deux fois."}
]} />

Plaid apparaît aussi comme un [connecteur](/docs/claude-app/connectors) ordinaire que vous pouvez gérer conversation par conversation : **+** → **Connectors** → **Plaid**, réglé sur *Blocked*, *Always allow* ou *Needs approval*. Si vous voulez que les données financières ne soient disponibles que lorsque vous les demandez délibérément, *Needs approval* est le réglage qu'il vous faut.

## Ce que Claude peut voir exactement

C'est le tableau à capturer avant de décider. Anthropic l'énumère champ par champ.

| Catégorie | Claude lit | Claude ne lit **pas** |
| --- | --- | --- |
| Établissement | Nom de la banque | — |
| Identité du compte | Nom du compte, type et **quatre derniers chiffres** | Le numéro de compte complet |
| Soldes | Soldes actuels et **plafonds de crédit** | — |
| Transactions | **Jusqu'à 24 mois**, avec montant, date, commerçant, catégorie et la description propre à votre banque | — |
| Comptes d'investissement | Soldes et plafonds de crédit uniquement | **Positions, transactions, taux ou conditions** |
| Identifiants | Rien | Votre nom d'utilisateur ou mot de passe bancaire |

Deux nuances sur ce tableau :

- **« Jusqu'à deux ans »** dans l'annonce et **« jusqu'à 24 mois »** dans l'article d'aide, c'est la même chose. L'article d'aide est celui qui énumère les champs par transaction, citez donc celui-là.
- **La garantie des quatre derniers chiffres est une garantie de Plaid, pas une garantie de contenu.** Anthropic signale lui-même la voie de fuite : si votre banque écrit un numéro de compte complet dans un *nom de compte* ou une *description de transaction*, Claude peut l'y voir. Plaid transmet quatre chiffres ; les champs de texte libre de votre banque ne sont pas soumis à cette règle.

<Callout type="warning" items={[
  "Vous pouvez lier un compte d'investissement, et Claude lira son solde — mais il ne voit ni positions, ni transactions, ni taux, ni conditions. Toute réponse sur la composition d'un portefeuille, le rendement ou les frais n'est donc pas du tout fondée sur votre compte. Considérez-la comme une réponse de culture générale qui apparaît simplement à côté de votre vrai solde."
]} />

## Ce qu'il ne peut structurellement pas faire

- **Aucun mouvement d'argent.** « Personal Finance can only read your accounts. It can't move, manage, or invest your money. » L'accès est en lecture seule au niveau de l'autorisation Plaid, et non simplement déconseillé par un prompt.
- **Aucune posture de conseil.** La phrase d'Anthropic, identique sur les deux pages : *« Personal Finance helps you understand your money, and it isn't designed to give investment advice. »* Pour les décisions plus importantes, Anthropic renvoie à des professionnels agréés travaillant avec Claude plutôt qu'à Claude seul.
- **Aucune surface de monétisation.** Pas de publicités, pas de recommandations sponsorisées, et pas de cartes de crédit, prêts ou comptes d'épargne de marque Anthropic.
- **Outils réduits dans les conversations financières.** Dans une conversation qui utilise des comptes liés, Claude peut ne pas être en mesure d'exécuter du code ni de travailler avec des fichiers Word, Excel, PowerPoint ou PDF. Il peut toujours produire du texte, des tableaux et des fichiers texte brut comme `.csv` — prévoyez donc vos exports en CSV, pas en XLSX. (À comparer avec la [génération de vrais fichiers](/docs/claude-app/generating-files) dans une conversation ordinaire.)

## Les trois limites de confidentialité

### 1. La frontière d'entraînement est un *lieu*, pas un réglage

C'est la phrase à intégrer, car il est facile de l'inverser :

> Les conversations **dans le hub Personal Finance** ne servent pas à entraîner les modèles d'Anthropic. Pour tout ce que vous partagez avec Claude **à l'extérieur** du hub, vos [paramètres de confidentialité](/docs/foundations/privacy) s'appliquent.

Coller un relevé bancaire dans une conversation ordinaire relève donc de vos paramètres de compte habituels — l'exclusion suit le hub, pas le sujet. Si l'amélioration des modèles est activée sur votre compte, « je parlais d'argent » n'est pas une exemption.

Le hub bénéficie aussi de deux exclusions plus discrètes : dès qu'une conversation utilise vos comptes liés, elle est conçue pour **ne rien enregistrer dans la [mémoire](/docs/claude-app/memory)**, ne pas pouvoir être recherchée plus tard, et être **exclue de votre bilan mensuel — titre compris**.

### 2. Les artifacts survivent à la conversation, et peuvent lire les comptes du lecteur

Voici le point réellement surprenant, tiré directement de l'article d'aide :

> **Les artifacts peuvent lire les comptes liés de la personne qui les ouvre, si cette personne a Personal Finance et autorise Plaid.**

Relisez-le deux fois. Un tableau de bord budgétaire que vous construisez dans votre hub Personal Finance puis publiez n'est pas une image statique de *vos* chiffres — ouvert par quelqu'un d'autre qui a aussi Personal Finance et autorise Plaid, il peut récupérer *ses* comptes. C'est un comportement raisonnable pour un outil réutilisable et une mauvaise surprise si vous le preniez pour une capture d'écran.

Deux autres faits sur les artifacts, de la même famille :

- Claude **demande avant de publier** un artifact issu d'une conversation financière — cette demande est le point de contrôle, pas une interruption à passer en cliquant.
- Un artifact **reste jusqu'à ce que vous le supprimiez, même si vous supprimez la conversation.** Supprimer la conversation n'est pas un nettoyage.
- Un **lien de conversation partagée** expose les chiffres de vos comptes à quiconque possède le lien, comme n'importe quelle autre [conversation Claude partagée](/docs/claude-app/artifacts).

### 3. La conservation relève de la politique grand public ordinaire, pas d'une politique spéciale

Les données « apparaissent dans votre conversation et restent dans votre historique jusqu'à ce que vous supprimiez la conversation », sous réserve des pratiques générales de conservation d'Anthropic. Il n'existe pas d'article de conservation propre à Personal Finance — c'est la page grand public du [Privacy Center](https://privacy.claude.com/en/articles/10023548-how-long-do-you-store-my-data) d'Anthropic qui s'applique, et elle indique que les conversations supprimées quittent immédiatement votre historique et le stockage back-end sous 30 jours. Plaid traite les données bancaires selon **ses propres** conditions et sa propre politique de confidentialité, et les hébergeurs d'Anthropic y ont aussi accès.

<VerifyNote lastVerified="2026-11-09" source="https://privacy.claude.com/en/articles/10023548-how-long-do-you-store-my-data">
Le délai de suppression de 30 jours, le chiffre de jusqu'à 5 ans pour la filière d'entraînement de modèles sur données dépersonnalisées et le chiffre de jusqu'à 2 ans de conservation pour la Usage Policy proviennent de la page **générale** de conservation grand public d'Anthropic (datée du 1er juillet 2026), qui ne mentionne ni Personal Finance ni les données financières en particulier. Ne les citez pas comme des engagements propres à la finance.
</VerifyNote>

## Où les chiffres seront faux

Anthropic le documente au lieu de le cacher, ce qui est à son crédit — et le quatrième cas échoue dans le sens dangereux.

<Steps items={[
  {title: "Les soldes peuvent avoir un jour ou deux de retard", body: "Plaid synchronise ; il ne diffuse pas en continu. Un solde qui paraît actuel peut précéder les transactions d'hier. Toute décision le jour même exige l'application de la banque, pas Claude."},
  {title: "Une banque liée via deux identifiants peut être comptée deux fois", body: "C'est pourquoi le choix « garder les deux identifiants » lors de la configuration compte. Le même compte atteint par deux chemins gonfle tous les totaux qui s'en servent."},
  {title: "Une banque illisible est omise silencieusement", body: "Si un établissement ne peut pas être lu, ses dépenses ne figurent simplement pas dans le chiffre — et un widget de budget affiche alors PLUS d'argent restant que vous n'en avez réellement. C'est le seul mode d'erreur qui vous flatte, ce qui en fait celui à vérifier."},
  {title: "Claude reste un modèle de langage", body: "La consigne d'Anthropic est la bonne habitude : demandez quelles transactions se trouvent derrière un chiffre, et vérifiez les chiffres importants dans l'application ou les relevés de votre banque."}
]} />

<PromptCard title="Le prompt de vérification à prendre pour habitude">
{`Before I act on this: list the individual transactions that make up that number,
with date, merchant and amount, and give me the subtotal per linked account.
Flag any account you could not read for this period, and tell me the date of
the most recent transaction you can see per account.`}
</PromptCard>

Ce prompt transforme chaque réponse en quelque chose que vous pouvez rapprocher, et il fait apparaître les défaillances de synchronisation obsolète et de banque omise ci-dessus sans que vous ayez besoin de les soupçonner d'abord.

## Des prompts qui jouent sur ses points forts

La fonction est efficace pour la *description* de 24 mois de transactions réelles, et faible dès qu'il faut des données qu'elle n'a pas. Visez en conséquence.

<PromptCard title="Audit de catégorisation — retrouver les prélèvements récurrents mal classés">
{`Group every recurring charge over the last 12 months by merchant. For each,
show the typical amount, the cadence, whether the amount changed and when, and
the category my bank assigned. List separately any subscription that charged me
in the last 12 months but not in the last 2 months.`}
</PromptCard>

<PromptCard title="D'une année sur l'autre, avec la comparaison rendue explicite">
{`Compare the last 6 months to the same 6 months a year earlier, by category.
Show absolute change and percent change, sort by absolute change, and exclude
transfers between my own linked accounts so they do not double-count.
Name any category where the earlier period has incomplete data.`}
</PromptCard>

<PromptCard title="Un CSV que vous pouvez emporter ailleurs (l'exécution de code est limitée ici)">
{`Produce a plain-text CSV of every transaction over $200 in the last 90 days
with columns: date, account_name, merchant, bank_description, category, amount.
Do not summarize — I want the rows.`}
</PromptCard>

## Se déconnecter : ce qui disparaît, et ce qui ne disparaît jamais

<Steps items={[
  {title: "Délier une banque", body: "Personal Finance → menu à trois points → « Manage linked accounts » sur le web et Desktop, ou l'icône d'engrenage sur iOS et Android → Unlink → confirmer. Vous pouvez aussi déconnecter Claude sur my.plaid.com."},
  {title: "Acceptez que ce soit par IDENTIFIANT, pas par compte", body: "Tous les comptes que vous avez liés avec cet identifiant bancaire sont déliés ensemble. Anthropic le dit sans détour : on ne peut pas délier un seul compte."},
  {title: "Sachez ce qui subsiste", body: "Claude cesse de lire cette banque à l'avenir. Ce que Claude a déjà DIT reste dans vos conversations, et dans tous les artifacts ou liens partagés, jusqu'à ce que vous les supprimiez vous-même. Délier n'est pas une rétractation."},
  {title: "Réfléchissez à deux fois avant de retirer la DERNIÈRE banque", body: "Retirer votre dernière banque liée réinitialise le tableau de bord : vos widgets, leurs réglages (budgets compris) et vos réponses de configuration sont supprimés, et Anthropic précise que cela ne peut pas être annulé."}
]} />

Trois règles de cycle de vie voisines à connaître avant qu'elles ne vous surprennent :

- **Votre formule payante prend fin.** Vous ne pouvez plus ouvrir Personal Finance et Claude ne peut plus lire vos comptes dans les conversations — mais **vos banques restent liées** jusqu'à ce que vous les déliiez. Nettoyez via Customize/Plugins → Connectors → Plaid → Unlink, ou sur `my.plaid.com`.
- **Vous passez à une formule Team ou Enterprise.** Claude délie vos banques quand le passage *commence*. Prévoyez l'intervalle.
- **Vous supprimez votre compte Claude.** Les banques sont déliées automatiquement, une fois la suppression traitée.
- **Les exports de données n'incluent pas encore votre tableau de bord Personal Finance enregistré.** Si la configuration des widgets compte pour vous, notez-la.

## Où il fonctionne et où il ne fonctionne pas

| Surface | Personal Finance ? |
| --- | --- |
| Claude sur le web (`claude.ai/personal-finance`) | ✅ Oui |
| Claude Desktop | ✅ Oui |
| Claude pour iOS / Android | ✅ Oui |
| Claude Code | ❌ Non |
| [Tâches Cowork et tâches planifiées](/docs/claude-app/cowork-scheduled-tasks) | ❌ Non |
| Claude Duet | ❌ Non |
| Projets | ⚠️ « May not » fonctionner — à considérer comme non pris en charge |
| Formules Free, Team, Enterprise | ❌ Non |
| Hors des États-Unis, ou avec un VPN sortant dans un autre pays | ❌ Le hub disparaît jusqu'à votre retour ; les banques restent liées |

Les exclusions de Claude Code et des tâches planifiées sont celles qui piègent les développeurs : il n'y a aucun moyen de construire un agent sans surveillance là-dessus, ce qui explique aussi pourquoi la surface d'[injection de prompt](/docs/security/prompt-injection) est ici bien plus petite qu'elle ne le serait — un humain est dans chaque boucle.

## Le seul contrôle qui traverse tous les assistants

Claude n'est pas le premier assistant à lire un compte bancaire. OpenAI a lancé une expérience de finances personnelles comparable dans ChatGPT plus tôt en 2026, également construite sur Plaid, et cette plomberie partagée a une conséquence pratique à connaître :

**C'est chez Plaid, et non chez l'assistant, que vivent réellement vos autorisations.** Quel que soit le produit d'IA que vous avez connecté, l'autorisation est une connexion Plaid, et vous pouvez la voir et la révoquer sur **`my.plaid.com`** — indépendamment du fait que vous ayez encore l'abonnement, que l'application soit encore installée ou que vous puissiez encore accéder à la fonction. Pour Claude en particulier, cela compte parce qu'une formule expirée laisse vos banques liées ; le portail Plaid est le filet de sécurité.

<VerifyNote lastVerified="2026-11-09" source="https://plaid.com/blog/chatgpt-personal-finance-plaid/">
Plaid confirme que les **utilisateurs de ChatGPT Pro aux États-Unis peuvent connecter des comptes financiers via Plaid**, et décrit le lancement comme un aperçu ; la presse spécialisée le date du **15 mai 2026** et cite la publication d'OpenAI pour **plus de 12 000 établissements pris en charge** (ce qui correspond à la taille du réseau de Plaid, pas à un chiffre propre à l'intégration). Nous n'avons **pas** vérifié de façon indépendante la documentation d'OpenAI elle-même : `openai.com` et `help.openai.com` bloquent la récupération automatisée ; la liste de données champ par champ comparable, le statut de lecture seule, la profondeur d'historique et la politique d'entraînement des modèles pour ChatGPT **ne sont donc pas** établis par les sources citées sur cette page. Lisez l'annonce et le centre d'aide d'OpenAI avant de tirer toute conclusion en comparaison directe. Google n'a fait aucune annonce équivalente de connexion bancaire directe que nous ayons pu sourcer.
</VerifyNote>

L'habitude transposable, quel que soit l'assistant : accorder chez l'agrégateur, vérifier chez l'agrégateur, révoquer chez l'agrégateur — et considérer l'interrupteur de l'assistant lui-même comme un confort, pas comme la frontière. Voir [what AI costs across providers](/docs/models/what-ai-costs-across-providers) pour la même discipline du « vérifiez vous-même chez chaque fournisseur » appliquée à la facturation.

## Erreurs courantes

<Callout type="warning" items={[
  "Traiter un artifact publié comme une capture d'écran de vos chiffres. C'est un outil vivant : ouvert par quelqu'un qui a aussi Personal Finance et autorise Plaid, il peut lire SES comptes. Décidez-le en connaissance de cause.",
  "Supprimer la conversation pour nettoyer. Les artifacts survivent à la suppression de la conversation. Supprimez l'artifact.",
  "Supposer que la promesse de non-entraînement suit le sujet. Elle suit le HUB. Coller un relevé dans une conversation ordinaire relève de vos paramètres de confidentialité habituels.",
  "Faire confiance à un budget qui indique qu'il vous reste de l'argent. Une banque illisible est omise silencieusement, ce qui gonfle le « restant » au lieu de le réduire. Vérifiez quels comptes étaient lisibles pour la période.",
  "Garder deux identifiants à une même banque sans s'en apercevoir. Les totaux sont comptés deux fois. Si vous avez besoin des deux, dites-le à Claude dans le prompt et excluez les virements internes.",
  "Attendre des réponses sur un portefeuille depuis un compte d'investissement lié. Soldes uniquement — ni positions, ni transactions, ni taux, ni conditions. La réponse assurée sur votre allocation d'actifs ne lit pas votre compte.",
  "Demander un .xlsx. L'exécution de code et la gestion des fichiers Office sont limitées dans les conversations financières. Demandez du CSV ou un tableau.",
  "Consentir par réflexe au périmètre le plus large de Plaid. Plaid peut demander des autorisations d'investissement, de crédit et de prêt plus larges que ce que Claude lit aujourd'hui."
]} />

## Cartes mémoire

<Flashcards cards={[
  {front: "Jusqu'où Claude peut-il lire les transactions ?", back: "Jusqu'à 24 mois (« up to two years »), avec montant, date, commerçant, catégorie et la description propre à la banque."},
  {front: "Combien de banques peut-on lier ?", back: "Jusqu'à 16. Vous pouvez aussi garder deux identifiants distincts à la même banque — au risque d'un double comptage."},
  {front: "Quelles conversations sont exclues de l'entraînement des modèles ?", back: "Celles du hub Personal Finance. À l'extérieur du hub, vos paramètres de confidentialité habituels s'appliquent."},
  {front: "Que peut voir Claude sur un compte d'investissement lié ?", back: "Soldes et plafonds de crédit uniquement — pas de positions, de transactions, de taux ni de conditions."},
  {front: "Que se passe-t-il quand on délie une banque ?", back: "Claude cesse de la lire, et tous les comptes sous cet identifiant disparaissent d'un coup. Tout ce que Claude a déjà dit reste dans vos conversations, artifacts et liens partagés."},
  {front: "Quelle action est explicitement irréversible ?", back: "Retirer votre dernière banque liée — le tableau de bord est réinitialisé et les widgets, réglages de budget et réponses de configuration sont supprimés."},
  {front: "Claude voit-il jamais votre mot de passe bancaire ?", back: "Non. Vous vous authentifiez auprès de votre banque dans Plaid ; Anthropic indique que Claude ne le demande ni ne le voit."},
  {front: "Quel mode d'erreur vous flatte ?", back: "Une banque qui ne peut pas être lue est omise silencieusement, si bien qu'un budget peut afficher plus d'argent restant que vous n'en avez réellement."}
]} />

## Quiz

<Quiz questions={[
  {
    q: "Vous construisez un tableau de bord de dépenses sous forme d'artifact dans votre hub Personal Finance et envoyez le lien publié à un ami qui est aussi sur Claude Pro avec Personal Finance configuré. Que peut faire cet artifact ?",
    options: [
      "Afficher un instantané statique de vos seuls soldes",
      "Rien — les artifacts sont bloqués dans les conversations financières",
      "Lire les comptes liés de votre ami, s'il a Personal Finance et autorise Plaid",
      "Inviter votre ami à lier des comptes, puis vous envoyer les données par e-mail"
    ],
    answer: 2,
    explain: "Anthropic le documente directement : les artifacts peuvent lire les comptes liés de la personne qui les ouvre, si cette personne a Personal Finance et autorise Plaid. Un artifact publié est un outil réutilisable, pas une image. Il survit aussi à la suppression de la conversation d'où il provient — il faut supprimer l'artifact lui-même."
  },
  {
    q: "Votre widget de budget indique qu'il vous reste 600 $ ce mois-ci, mais vous vous sentez sans le sou. Quel mode de défaillance documenté devez-vous vérifier EN PREMIER ?",
    options: [
      "Claude a compté deux fois une banque liée avec deux identifiants",
      "L'une de vos banques n'a pas pu être lue, ses dépenses ont donc été omises entièrement",
      "Les soldes ont un jour ou deux de retard",
      "Claude ne peut pas lire les plafonds de crédit, donc la carte est absente"
    ],
    answer: 1,
    explain: "Les trois premières options sont réelles, mais seul le cas de la banque omise fait monter le chiffre. Formulation d'Anthropic : si une banque ne peut pas être lue, ses dépenses sont laissées de côté, de sorte qu'un budget « peut afficher plus d'argent restant que vous n'en avez ». Le double comptage et le retard faussent dans les deux sens ; les plafonds de crédit SONT lus."
  },
  {
    q: "Vous collez un relevé bancaire en PDF dans une conversation Claude ordinaire — pas dans le hub Personal Finance — sur un compte Pro avec l'amélioration des modèles activée. Qu'est-ce qui régit ce contenu ?",
    options: [
      "L'exclusion de Personal Finance — les données financières ne servent jamais à l'entraînement",
      "Rien ; les PDF sont exclus de l'entraînement par défaut",
      "Vos paramètres de confidentialité de compte habituels, donc l'amélioration des modèles s'applique",
      "La politique de confidentialité de Plaid, parce que ce sont des données bancaires"
    ],
    answer: 2,
    explain: "L'engagement de non-entraînement s'attache au hub, pas au sujet. La phrase d'Anthropic est explicite : pour tout ce que vous partagez à l'extérieur du hub, vos paramètres de confidentialité s'appliquent. Le hub garde aussi les conversations hors de la mémoire et de votre bilan mensuel — une autre protection que vous perdez en travaillant en dehors."
  },
  {
    q: "Votre abonnement Claude Pro expire. Quel est l'état de vos banques liées ?",
    options: [
      "Déliées automatiquement quand le paiement échoue",
      "Toujours liées — Claude ne peut simplement plus ouvrir Personal Finance ni les lire dans les conversations",
      "Déliées au bout de 30 jours",
      "Converties en accès en lecture seule chez Plaid"
    ],
    answer: 1,
    explain: "L'accès s'arrête, le lien non. Anthropic est explicite : vos banques restent liées jusqu'à ce que vous les déliiez — via Customize/Plugins → Connectors → Plaid, sur my.plaid.com ou par le support. Supprimer votre compte Claude les délie automatiquement, mais une simple expiration, non."
  }
]} />

<Callout type="takeaways" items={[
  "Lecture seule via Plaid, bêta, Pro/Max/Ultra, États-Unis uniquement, banques américaines uniquement, jusqu'à 16 banques, jusqu'à 24 mois de transactions.",
  "La garantie de non-entraînement est limitée au HUB Personal Finance — pas aux sujets financiers où que ce soit dans Claude.",
  "Un artifact publié peut lire les comptes de celui qui l'ouvre et survit à la suppression de sa conversation. C'est le fait à dire aux autres.",
  "Quatre écarts de précision documentés ; celui de la banque illisible omise gonfle ce qu'il vous reste. Demandez toujours quelles transactions se trouvent derrière un chiffre.",
  "Délier se fait par identifiant bancaire, pas par compte, n'est pas rétroactif, et retirer la dernière banque efface votre tableau de bord de façon irréversible.",
  "Pas de Claude Code, pas de Cowork, pas de tâches planifiées, pas de Duet — Anthropic les liste comme limites actuelles ; il n'existe donc aucune voie sans surveillance aujourd'hui."
]} />

## Sources et lectures complémentaires

- Anthropic — [Introducing Personal Finance in Claude](https://claude.com/resources/articles/introducing-personal-finance-in-claude) (annonce, 5 novembre 2026)
- Anthropic Help Center — [Use Personal Finance in Claude](https://support.claude.com/en/articles/18185620-use-personal-finance-with-claude) (la référence faisant autorité, champ par champ, pour tout ce que contient cette page)
- Anthropic — [Claude release notes](https://support.claude.com/en/articles/12138966-release-notes) (l'entrée du 5 novembre 2026 : Pro, Max, Ultra, États-Unis uniquement)
- Anthropic Privacy Center — [How long do you store my data](https://privacy.claude.com/en/articles/10023548-how-long-do-you-store-my-data) (conservation générale grand public, 1er juillet 2026 — non spécifique à la finance)
- Voir aussi sur AILmanac : [Privacy & Data Handling](/docs/foundations/privacy) · [Connectors (MCP) in the Apps](/docs/claude-app/connectors) · [Artifacts](/docs/claude-app/artifacts) · [Memory Across Chats](/docs/claude-app/memory) · [Plans, Limits & Billing](/docs/claude-app/plans-and-billing)

## Ensuite

- [Privacy & Data Handling](/docs/foundations/privacy) — la version générale de la frontière que cette page rend concrète
- [Connectors (MCP) in the Apps](/docs/claude-app/connectors) — Plaid est un connecteur parmi d'autres ; la même gouvernance par conversation s'applique à tous
- [Who Reads Your AI Chats](/docs/security/who-reads-your-ai-chats-safety-review-escalation) — ce qu'il advient d'une conversation une fois que vous en avez terminé

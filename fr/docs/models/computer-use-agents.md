# Comparatif des agents computer-use

> Source: https://derob98.github.io/ailmanac/fr/docs/models/computer-use-agents · AILmanac (CC BY 4.0) · last verified 2026-11-30

Claude, GPT et Gemini savent tous piloter un écran désormais — mais chacun expose un espace d'actions, un contrat de coordonnées et une barrière de sécurité différents. Ce qui casse réellement, et comment construire une boucle qui y survit.

<LevelBadge level="advanced" />

Chaque grand laboratoire propose aujourd'hui un modèle capable de regarder un écran et de cliquer dessus. L'outil computer use d'Anthropic, l'outil `computer` d'OpenAI et l'outil `computer_use` de Google résolvent tous le même type de problème — prendre une capture d'écran, décider d'une action, l'exécuter, reprendre une capture — et tous les trois sont *incompatibles entre eux au niveau du protocole, d'une manière qui ne saute pas aux yeux tant que les clics n'atterrissent pas 40 pixels à côté*.

Cette page est le guide au niveau du harnais, pas le classement. Le classement change tous les mois ; les modes de défaillance ci-dessous sont les mêmes depuis la toute première préversion.

:::caution[Lecture sécurité associée]
Quand l'écran qu'un agent pilote est un *navigateur*, l'agent se retrouve aussi au-dessus d'une frontière sur laquelle le web s'appuie depuis 30 ans : voir [Les navigateurs agentiques cassent la politique de même origine](/docs/security/agentic-browsers-same-origin) pour les résultats de l'UW sur Atlas, Comet, Gemini in Chrome et Claude for Chrome.
:::

:::tip[Motif associé]
Pour la variante à *connexion partagée* — un agent qui pilote une vraie session Chromium héritant de vos cookies, via [ego lite](/docs/models/browser-agents-shared-login) et sa skill ego-browser —, la boucle ci-dessus se réduit à un modèle d'un JavaScript par tour et la posture de sécurité s'inverse (l'agent dispose de vos privilèges par conception).
:::

<Callout type="objectives" items={[
  "Comprendre la boucle d'agent commune aux trois fournisseurs — et les trois points où ils divergent",
  "Corriger le bug de coordonnées qui fait échouer la plupart des premiers essais (Retina, sous-échantillonnage et limites de taille d'image)",
  "Connaître la barrière de sécurité de chaque fournisseur, car elle fait partie du protocole et n'est pas un ajout facultatif",
  "Lire OSWorld honnêtement : ce que signifie réellement la référence humaine",
  "Choisir correctement l'effort de raisonnement — le réglage le moins cher n'est pas celui qu'on croit",
]} />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool">
Noms de modèles, en-têtes bêta, limites en pixels et scores de benchmarks évoluent vite dans ce domaine. Le `computer_toolset_20260801` d'Anthropic ne nécessite aucun en-tête bêta, alors que ses anciennes versions d'outil `computer_2025…` sont toujours en bêta. La *mécanique* ci-dessous est durable ; revérifiez tout chiffre, en-tête ou identifiant de modèle dans la documentation fournisseur liée dans les Sources avant de livrer.
</VerifyNote>

## La boucle commune à tous

Une fois la marque mise de côté, les trois sont la même machine à états :

<Steps items={[
  {title: "Envoyer la tâche accompagnée d'une capture d'écran", body: "Le modèle reçoit votre instruction et une image de l'écran courant. Certains fournisseurs veulent aussi l'URL courante ou un bref historique des actions récentes."},
  {title: "Le modèle renvoie une action, pas un résultat", body: "Clique en (x, y). Tape ceci. Fais défiler ici. C'est une demande adressée à votre code — le modèle ne peut pas toucher la machine lui-même."},
  {title: "Votre harnais l'exécute", body: "Cette partie vous appartient. Anthropic le dit clairement : votre application doit exécuter l'outil ; Claude ne peut pas l'exécuter directement. C'est vous qui implémentez la capture d'écran, la souris et le clavier."},
  {title: "Reprendre une capture et la renvoyer", body: "Le nouvel écran repart comme résultat d'outil. Le modèle voit la conséquence de sa propre action — c'est tout le signal de retour dont il dispose."},
  {title: "Répéter jusqu'à ce qu'aucune action ne revienne", body: "La terminaison, c'est l'absence de nouvelle demande d'action, pas un indicateur « terminé ». Votre boucle a besoin de son propre plafond d'étapes et d'une détection de blocage."},
]} />

La conséquence qu'on néglige : **la seule perception du monde qu'a le modèle est l'image que vous lui envoyez.** Chaque défaillance ci-dessous est en réalité une défaillance de cette image, ou de l'espace de coordonnées qu'elle implique.

## Là où les trois divergent

La divergence n'est pas « lequel est le plus intelligent ». C'est le *contrat*.

| | Anthropic (Claude) | OpenAI (GPT) | Google (Gemini) |
|---|---|---|---|
| **Espace d'actions** | 17 primitives de bureau, chacune étant un outil membre distinct de `computer_toolset_20260801` : `screenshot`, `zoom`, `left_click`, `left_click_drag`, `type`, `key`, `scroll`, `hold_key`, `wait`… | Actions d'interface structurées : `click`, `double_click`, `scroll`, `type`, `keypress`, `drag`, `move`, `wait`, `screenshot` | Un jeu par environnement : le navigateur ajoute `navigate`, `go_back`, `go_forward` ; le mobile ajoute `open_app`, `list_apps`, `long_press` ; le bureau, ce sont des commandes souris et clavier au niveau du système |
| **Coordonnées** | Pixels de la capture que vous avez renvoyée. Le toolset n'accepte aucune dimension d'affichage | Pixels ; si vous réduisez la capture, c'est à vous de reprojeter les coordonnées | **Normalisées sur une grille 1000×1000** (0–999 sur chaque axe), quelle que soit la taille de l'écran. Chaque action porte aussi un champ `intent` |
| **Plomberie de la boucle** | Souvent plusieurs blocs `tool_use` par tour ; exécutez-les dans l'ordre, répondez à **chacun**, renvoyez `toolset_name` | `computer_call` avec un tableau `actions` ordonné → `computer_call_output` indexé par `call_id` ; `previous_response_id` porte l'historique, inutile de le renvoyer | Appel de fonction → `function_result` avec une capture fraîche |
| **Garde-fou** | Des classifieurs d'injection analysent automatiquement ce que renvoie l'outil | Des `pending_safety_checks` que vous devez acquitter explicitement | Une `safety_decision` avec des catégories de politique |
| **Point fort** | Contrôle général du bureau / au niveau du système | Bureau et navigateur, plus une voie par exécution de code | Navigateur, mobile Android et bureau, choisis à chaque requête |

C'est la ligne de l'espace d'actions qui décide de l'architecture. Les jeux navigateur et mobile de Google sont **sémantiques** : `go_back` est un concept que le modèle peut nommer. Le computer use d'Anthropic est **mécanique** : revenir en arrière signifie que le modèle doit trouver le bouton retour et cliquer dessus, ou taper la bonne combinaison de touches. Les actions sémantiques n'existent que là où l'environnement les définit ; les primitives mécaniques fonctionnent partout. (Pour un travail qui reste à l'intérieur de pages web, Anthropic renvoie désormais vers un [outil browser use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool) distinct, dont les membres agissent sur la page elle-même.)

Donc : porter un agent computer-use d'un fournisseur à un autre n'est **pas** un simple changement de modèle. C'est réécrire l'exécuteur d'actions du harnais. Budgétisez en conséquence. (Même leçon que dans [Comparatif des CLI d'agents de codage](/docs/models/coding-agent-clis-compared) : c'est au harnais, pas au modèle, que vous êtes réellement marié.)

## Le bug de coordonnées qui dévore votre première semaine

C'est l'élément à plus forte valeur de cette page, parce que presque tout le monde le rencontre et que le symptôme ressemble à « le modèle est mauvais pour cliquer ».

**Il n'est pas mauvais pour cliquer. Votre image et votre espace de coordonnées sont en désaccord.**

Trois causes indépendantes, qui se cumulent :

### 1. Retina / HiDPI double votre image

Les écrans Retina de macOS capturent des captures d'écran avec un ratio de pixels de l'appareil de 2 — l'image fait *deux fois* la résolution des coordonnées logiques de l'écran. Envoyez-la telle quelle et le modèle raisonne sur une image de 2880 de large tandis que votre exécuteur de clics pense en points logiques de 1440 de large. Chaque clic atterrit à peu près à la moitié de la position visée, de manière constante, dans une seule direction.

Correctif : réduire l'échelle par 2 avant l'envoi, **ou** diviser par deux les coordonnées renvoyées par le modèle. Pas les deux.

### 2. Images trop grandes : rejetées par le nouveau toolset, réduites en silence ailleurs

Les modèles ont des limites de taille d'image — et elles diffèrent *même entre modèles d'un même laboratoire*. Claude Opus 4.7 et les modèles ultérieurs, y compris tous ceux qui prennent en charge `computer_toolset_20260801`, acceptent jusqu'à **2 576 pixels** sur le grand côté *et* **4 784 tokens visuels** au total (`⌈width / 28⌉ × ⌈height / 28⌉`, soit environ 3,75 mégapixels). Les modèles Claude antérieurs acceptent **1 568 pixels** et environ 1,15 mégapixel. Vérifiez les deux limites : une capture peut passer le test du grand côté et dépasser quand même le total de tokens.

Ce qui se passe au-delà de la limite dépend désormais de l'outil :

- **`computer_toolset_20260801` échoue bruyamment.** L'API ne réduit pas à votre place ; une capture ou une image de zoom trop grande est rejetée avec une erreur de validation.
- **Ailleurs, le piège est silencieux.** Les entrées image ordinaires sont **réduites pour vous**, ce sur quoi s'appuyaient les anciennes intégrations de l'outil computer. Le modèle renvoie alors des coordonnées dans l'espace de l'image qu'*il* a vue, et vous n'apprenez jamais le facteur d'échelle. OpenAI documente le même danger : même `detail: "original"` peut redimensionner des images qui dépassent les limites du modèle.

Dans les deux cas, le correctif est identique : **redimensionnez toujours côté client**, mémorisez le facteur et remettez vous-même à l'échelle les coordonnées renvoyées. Seules les anciennes versions de l'outil Claude veulent en plus `display_width_px`/`display_height_px` réglés sur les dimensions réellement envoyées — le toolset **rejette** ces champs.

### 3. Réglages de détail et rapport d'aspect

Avec l'outil d'OpenAI, préférez `detail: "original"` pour les captures : selon OpenAI, cela préserve la résolution et améliore la précision des clics, au prix de davantage de tokens d'entrée. Avec Gemini, pensez à convertir : `x / 1000 * screen_width`. Et si vous redimensionnez sans conserver le rapport d'aspect, les clics tombent dans la bonne *zone* et manquent la *cible*.

<PromptCard title="Mise à l'échelle des coordonnées — la forme du correctif">
{`# Before sending: shrink to fit the model's image limit, remember the factor.
# Claude Opus 4.7 and later. Older Claude models: 1568 px and ~1.15 MP.
import math
LONG_EDGE_LIMIT, MAX_VISUAL_TOKENS = 2576, 4784

scale = min(1.0, LONG_EDGE_LIMIT / max(width, height))
sent_w, sent_h = int(width * scale), int(height * scale)
while math.ceil(sent_w / 28) * math.ceil(sent_h / 28) > MAX_VISUAL_TOKENS:
    scale *= 0.99
    sent_w, sent_h = int(width * scale), int(height * scale)
# -> send the resized image. computer_toolset_20260801 takes no display dimensions.

# After the model replies: map its coordinates back to the real screen.
real_x, real_y = model_x / scale, model_y / scale
# On a Retina capture you did NOT pre-downscale, divide by the device pixel ratio too.`}
</PromptCard>

### Aide-mémoire symptôme → cause

| Symptôme | Presque certainement |
|---|---|
| Clics décalés systématiquement dans une direction | Des coordonnées de l'espace pixel de la capture sont appliquées sans mise à l'échelle à un affichage d'une autre taille |
| Les clics atterrissent dans la bonne zone mais ratent les petites cibles | Détail perdu à la réduction d'échelle, ou rapport d'aspect déformé au redimensionnement |
| Précision mauvaise partout | Résolution trop *basse* — essayez 1280x720 comme plancher |
| Le modèle lit mal le petit texte (titres d'onglets, noms de fichiers, numéros de ligne) | Il a besoin de zoomer, et vous avez désactivé ou pas implémenté `zoom` |

**Conseils de résolution, par les éditeurs eux-mêmes :** Anthropic suggère 1024x768 ou 1280x720 pour le bureau en général, 1280x800 ou 1366x768 pour les applications web, et dit explicitement d'éviter de dépasser 1920x1080. Les exemples actuels d'OpenAI utilisent un viewport de 1440x900. Plus grand n'est *pas* mieux : vous payez des tokens pour des pixels, puis vous jetez le détail à la réduction.

### La soupape de secours du zoom

Dans `computer_toolset_20260801`, `zoom` est l'un des 17 membres et il est **activé par défaut** : implémentez-le, ou retirez-le avec `"configs": {"zoom": {"enabled": false}}`. (Dans l'ancien `computer_20251124`, il restait désactivé tant que vous ne mettiez pas `enable_zoom: true`.) Activé, il permet à Claude de zoomer sur une zone quand il doit lire un petit texte illisible à la résolution de base de la capture : noms de fichiers de la barre latérale, titres d'onglets, texte de la barre d'état, numéros de ligne, libellés de boutons.

Note opérationnelle non évidente : si Claude *ne zoome pas* alors que vous vous y attendez, le correctif consiste généralement à poser la question sur **une région ou un élément précis** plutôt que sur l'écran dans son ensemble.

### Quitter `computer_20251124`

Claude Fable 5.2, Mythos 5.2, Opus 5.5, Sonnet 5.5 et Haiku 5.5 reçoivent le computer use via `{"type": "computer_toolset_20260801"}` et renvoient une **400** pour les versions d'outil qu'ils n'acceptent pas, comme `computer_20251124` sur la Claude API. (Sur Amazon Bedrock, ces modèles l'acceptent encore.) Dans l'autre sens, Opus 4.7, Opus 4.6 et Sonnet 4.6 prennent en charge *uniquement* `computer_20251124`, derrière l'en-tête bêta `computer-use-2025-11-24`. Changer la chaîne de type ne suffit pas :

<Steps items={[
  {title: "Retirer les anciens champs", body: "Supprimez l'en-tête bêta, et effacez name, display_width_px, display_height_px, display_number et enable_zoom de l'entrée tools. Le toolset rejette chacun de ces champs."},
  {title: "Aiguiller sur name plus toolset_name", body: "Il n'y a plus de input.action. L'action est le name du bloc tool_use, et le bloc porte toolset_name: computer. Renvoyez ce toolset_name sur chaque tool_result."},
  {title: "Gérer les lots", body: "Claude renvoie souvent plusieurs actions en un tour. Exécutez-les dans l'ordre et arrêtez-vous au premier échec. Chaque bloc exige un résultat : répondez aux blocs sautés avec is_error true et exactement 'Not executed: an earlier computer action in this turn failed.' En laisser un sans réponse fait échouer la requête. Si vous ne savez pas encore exécuter des lots, activez disable_parallel_tool_use dans tool_choice."},
  {title: "Confirmer avant chaque bloc, pas chaque tour", body: "Un lot peut accomplir une action en plusieurs étapes au sein d'un seul tour. Si un humain approuve les actions lourdes de conséquences, vérifiez avant l'exécution de chaque bloc."},
  {title: "Respecter repeat sur key", body: "Le membre key accepte un repeat facultatif de 1 à 100. Un gestionnaire qui ignore les champs inconnus n'appuie qu'une fois sur la touche."},
  {title: "Cesser d'élaguer les anciennes captures", body: "Sur Fable 5.2, Fable 5.1, Mythos 5.2, Mythos 5.1, Opus 5.5, Sonnet 5.5 et Haiku 5.5, retirer une capture antérieure invalide tous les blocs de réflexion ultérieurs de l'historique. Au-delà de 20 images par requête, une limite plus stricte par image s'applique à toutes : réduisez davantage au lieu d'élaguer."},
]} />

## Les barrières de sécurité font partie du protocole

Ne les traitez pas comme un rajout. Dans les trois API, le mécanisme de sécurité modifie la forme de votre boucle.

**Anthropic** a entraîné le modèle à résister à l'injection de prompt *et* exécute automatiquement des classifieurs sur vos prompts dès que les outils computer use sont en jeu. Quand un classifieur repère une injection probable **dans ce que renvoie l'outil, par exemple une capture d'écran**, il oriente le modèle pour qu'il vérifie que l'instruction vient réellement de l'utilisateur avant d'agir. C'est excellent avec un humain présent et mal adapté à un pipeline sans surveillance — d'où l'existence d'une option de retrait, accessible en contactant le support.

**OpenAI** expose des `pending_safety_checks` que votre code doit explicitement acquitter (`acknowledged_safety_checks`) avant que la boucle ne se poursuive. La barrière est entre vos mains, et la contourner est une décision que vous prenez dans le code.

**Google** renvoie une `safety_decision` — autorisé, `require_confirmation` ou bloqué — fondée sur des catégories de politique dont `FINANCIAL_TRANSACTIONS`, `COMMUNICATION_TOOL`, `ACCOUNT_CREATION`, `SENSITIVE_DATA_MODIFICATION` et `LEGAL_TERMS_AND_AGREEMENTS`. Vous pouvez outrepasser certaines catégories, mais Google prévient que le modèle peut quand même demander : traitez donc toujours la décision. Le filtrage des captures contre l'injection de prompt est disponible en option.

La menace est réelle et précise : **une capture d'écran est une entrée non fiable.** Du texte affiché sur une page web, dans une image, dans un PDF ouvert par l'agent — tout cela atteint le modèle par le même canal que vos instructions. La documentation d'Anthropic note elle-même que Claude suivra, dans certaines circonstances, des instructions trouvées dans le contenu même lorsqu'elles entrent en conflit avec les vôtres. Les mesures d'atténuation de chaque fournisseur convergent vers les trois mêmes règles : isolez l'environnement, gardez un humain sur les actions à fort impact, et considérez tout ce qui est à l'écran comme hostile.

Si l'agent doit se connecter, ce risque grimpe fortement — des identifiants plus du contenu injectable, c'est la pire combinaison dans ce domaine. Voir [Sécuriser les agents locaux et hybrides](/docs/models/securing-local-and-hybrid-agents) et [Injection de prompt](/docs/security/prompt-injection) pour le manuel défensif.

## Lire OSWorld honnêtement

**OSWorld** est l'étalon partagé, et c'en est un bon parce qu'il est difficile à truquer : il place un agent dans un vrai OS avec de vraies applications, et note avec une vérification **basée sur l'exécution** — un script contrôle si le fichier a réellement été enregistré, pas si l'agent affirme l'avoir fait. Le benchmark couvre **369 tâches** (361 dans le jeu d'évaluation standard, puisqu'une poignée de tâches Google Drive nécessitent une configuration manuelle) et fournit **134 fonctions d'évaluation basées sur l'exécution**. OSWorld-Verified en est la révision nettoyée, avec les exemples cassés signalés par la communauté corrigés et le temps d'évaluation ramené à environ une heure sur AWS.

Deux chiffres qu'il faut tenir ensemble :

- **La référence humaine est d'environ 72,4 %.** Pas 100 %. Ces tâches sont réellement tatillonnes, et les humains s'y trompent aussi.
- **Au lancement d'OSWorld, le meilleur modèle obtenait 12,24 %.**

Les agents de pointe rapportent aujourd'hui des scores dans les 70 % et au-delà — ce qui signifie que le titre « les agents ont atteint le niveau humain sur l'usage de l'ordinateur » est *arithmétiquement défendable et pratiquement trompeur*. Un score de benchmark est un résultat **modèle + harnais + échafaudage**, exactement comme un benchmark de codage (voir [L'écart capacité–fiabilité](/docs/frontiers/the-capability-reliability-gap)). Votre harnais n'est pas le leur. Et un taux de réussite de 75 % sur des tâches isolées se compose brutalement : un flux de huit étapes où chaque étape est fiable à 95 % réussit environ 66 % du temps.

Traitez OSWorld comme la preuve que la *capacité* existe, et votre propre jeu d'évaluation comme la seule preuve que votre *produit* fonctionne.

## Le résultat sur l'effort de raisonnement auquel personne ne s'attend

Les mesures internes d'Anthropic donnent une recommandation qui renverse l'intuition habituelle. Elle n'est publiée que pour les modèles qui utilisent l'ancien outil `computer_20251124` : traitez-la donc comme une hypothèse à tester sur les plus récents (dont plusieurs ne permettent de toute façon pas de désactiver la réflexion) :

- **Opus 4.7 :** effort `high` par défaut ; descendez à `low` pour les charges à fort débit ou sensibles au coût.
- **Sonnet 4.6 et Opus 4.6 :** `medium` offre le meilleur rapport précision/coût. **Évitez `max`** — sur les tâches d'interface, il ajoute du coût en tokens sans améliorer la précision.
- Le contre-intuitif : sur ces modèles, **l'effort `low` consomme *moins* de tokens de sortie que la désactivation complète du raisonnement.** Un peu de réflexion évite les erreurs, et les erreurs vous coûtent des reprises — et les reprises coûtent bien plus de tokens que la réflexion.

Sur ces modèles, « désactiver la réflexion pour économiser » est donc souvent une erreur en computer use.

Une autre subtilité de choix de modèle, toujours parmi les modèles `computer_20251124` : la précision mécanique du clic n'est pas le même axe que l'intelligence. Sonnet 4.6 est mécaniquement *plus* précis au clic qu'Opus 4.6, et plus robuste quand les captures ont été fortement réduites. Opus 4.7 resserre cet écart et relève la limite en pixels, ce qui demande d'emblée moins de réduction.

<Flashcards cards={[
  {front: "Pourquoi les clics atterrissent-ils à la moitié de la position visée sur un Mac ?", back: "Retina capture avec un ratio de pixels de l'appareil de 2 — la capture fait 2x l'espace de coordonnées logique. Réduisez l'image par 2, ou divisez par deux les coordonnées renvoyées. Pas les deux."},
  {front: "Pourquoi la réduction d'image côté serveur est-elle un piège ?", back: "Le modèle renvoie des coordonnées dans l'espace de l'image qu'il a vue, et vous n'apprenez jamais le facteur d'échelle. computer_toolset_20260801 rejette désormais les captures trop grandes avec une erreur de validation. Redimensionnez toujours côté client."},
  {front: "Limites d'image de Claude pour le computer use", back: "Opus 4.7 et ultérieurs : 2 576 px sur le grand côté et 4 784 tokens visuels. Modèles antérieurs : 1 568 px et ~1,15 MP. Avec computer_toolset_20260801, tout ce qui dépasse la limite est rejeté."},
  {front: "Référence humaine d'OSWorld", back: "~72,4 % — pas 100 %. Les tâches sont réellement difficiles, et le meilleur score d'origine était de 12,24 %."},
  {front: "L'effort de raisonnement le moins cher pour le computer use de Claude", back: "Pas « désactivé ». Sur Sonnet 4.6 / Opus 4.6, `low` consomme moins de tokens de sortie que la désactivation de la réflexion, car moins d'erreurs signifie moins de reprises. Évitez `max` sur les tâches d'interface."},
  {front: "Espace d'actions de Gemini face à celui d'Anthropic", back: "Gemini choisit un jeu par environnement, avec des actions sémantiques dans le navigateur (navigate, go_back) et sur mobile (open_app), et des coordonnées normalisées de 0 à 999. Le computer use de Claude, ce sont des primitives mécaniques de bureau en pixels de capture."},
  {front: "safety_decision / pending_safety_checks", back: "Google renvoie une safety_decision (allowed / require_confirmation / blocked) par catégorie de politique ; OpenAI renvoie des pending_safety_checks que votre code doit acquitter avant de continuer. La barrière est dans la boucle, pas autour."},
]} />

## Un harnais qui survit au contact

<Steps items={[
  {title: "Bac à sable d'abord, toujours", body: "Un conteneur ou une VM sans rien de précieux dedans. Chaque fournisseur le dit et tous le pensent vraiment : l'agent finira par cliquer quelque chose que vous n'aviez pas prévu."},
  {title: "Figer l'espace de coordonnées", body: "Capturez, redimensionnez côté client à la limite de votre modèle et conservez le facteur d'échelle (ou convertissez depuis la grille 0–999 de Gemini). Écrivez ça une fois et n'y pensez plus jamais."},
  {title: "Plafonner la boucle", body: "La terminaison, c'est « aucune action supplémentaire renvoyée » — ce qui ne se produit jamais si l'agent est coincé dans une fenêtre modale qu'il ne sait pas fermer. Ajoutez un budget d'étapes maximal et un détecteur de blocage (N captures d'écran identiques d'affilée)."},
  {title: "Décider explicitement de votre politique de barrière de sécurité", body: "Humain dans la boucle, ou fonctionnement non surveillé avec désactivation et rayon d'impact réduit. Ne découvrez pas cela par accident quand une demande de confirmation bloquera votre tâche cron."},
  {title: "Construire une évaluation de dix tâches avant de construire la deuxième fonctionnalité", body: "Vérifiée par l'exécution, comme le fait OSWorld : contrôlez que le monde a changé, pas que l'agent l'a dit. C'est le seul chiffre sur votre système qui ait un sens."},
  {title: "Préférer l'API aux pixels quand c'est possible", body: "L'agent computer-use le plus fiable est celui qui n'a pas besoin d'utiliser l'ordinateur. Si la cible a une API, un serveur MCP ou une CLI, ce chemin est plus rapide, moins cher et infiniment plus fiable. Les écrans sont le repli, pas l'objectif."},
]} />

Cette dernière étape est celle qui est stratégique. Le computer use est l'adaptateur universel pour les logiciels sans API — applications de bureau héritées, portails de fournisseurs, tout ce qui se cache derrière une connexion sans histoire d'intégration. C'est un magnifique bricolage, et cela reste un bricolage. Tournez-vous d'abord vers [MCP et les vrais outils](/docs/models/claude-mcp-local-tools).

<Quiz questions={[
  {
    q: "Les clics de votre agent computer-use sont systématiquement décalés dans une direction. Quelle en est la cause la plus probable ?",
    options: [
      "Le modèle n'est pas assez intelligent pour les tâches d'interface",
      "Des coordonnées de l'espace pixel de la capture sont appliquées sans mise à l'échelle à un affichage d'une autre taille",
      "La résolution de l'écran est trop élevée pour l'application",
      "Vous devez activer la réflexion étendue"
    ],
    answer: 1,
    explain: "Un décalage constant dans une direction est la signature d'un désaccord d'espaces de coordonnées — classiquement une capture Retina 2x, ou une capture que vous avez redimensionnée sans remettre à l'échelle les coordonnées renvoyées. Redimensionnez côté client et conservez le facteur."
  },
  {
    q: "Là où une API réduit automatiquement les captures trop grandes, pourquoi s'y fier est-il un bug et non un confort ?",
    options: [
      "Cela rend la requête plus lente",
      "Cela supprime des informations de couleur dont le modèle a besoin",
      "Le modèle renvoie des coordonnées dans l'espace de l'image redimensionnée, et vous ne connaissez jamais le facteur d'échelle pour les reconvertir",
      "Cela provoque le rejet de la requête"
    ],
    answer: 2,
    explain: "Le redimensionnement a lieu côté serveur, votre code n'a donc aucun facteur d'échelle. Les coordonnées du modèle sont justes — pour une image que vous n'avez jamais vue. Redimensionnez côté client pour maîtriser le facteur. (Le computer_toolset_20260801 de Claude, lui, rejette les captures trop grandes.)"
  },
  {
    q: "Pour le computer use de Claude sur Sonnet 4.6, quel réglage d'effort de raisonnement coûte typiquement le MOINS de tokens de sortie ?",
    options: [
      "Réflexion complètement désactivée",
      "low",
      "max",
      "Ils ont tous un coût identique"
    ],
    answer: 1,
    explain: "Contre-intuitif mais documenté : `low` consomme moins de tokens de sortie que la désactivation de la réflexion, car un peu de raisonnement évite les erreurs, et les erreurs provoquent des reprises qui coûtent bien plus que la réflexion. `max` ajoute du coût sans gain de précision sur les tâches d'interface."
  },
  {
    q: "La référence humaine d'OSWorld est d'environ 72 %. Qu'est-ce que cela implique pour un agent qui obtient 75 % ?",
    options: [
      "L'agent est surhumain et prêt pour la production sur n'importe quelle tâche d'interface",
      "Le benchmark est cassé et devrait être ignoré",
      "Il a franchi une barre difficile en moyenne sur des tâches isolées — mais le score est un résultat modèle+harnais, et la fiabilité multi-étapes se compose vers le bas",
      "Cela signifie que l'agent réussira 75 % du temps sur votre flux de travail"
    ],
    answer: 2,
    explain: "Le chiffre est réel mais c'est un appariement de modèle, de harnais et d'échafaudage — pas un score de modèle transposable. Et la réussite par étape se compose : huit étapes à 95 % chacune ne font que ~66 % de bout en bout. Construisez votre propre évaluation vérifiée par l'exécution."
  },
  {
    q: "Pourquoi une capture d'écran est-elle considérée comme une entrée non fiable ?",
    options: [
      "Les captures d'écran peuvent transporter des logiciels malveillants dans l'encodage de l'image",
      "Le texte affiché à l'écran atteint le modèle par le même canal que vos instructions, si bien que le contenu d'une page peut agir comme une instruction injectée",
      "Les captures d'écran sont toujours trop grandes pour l'API",
      "Le modèle ne sait pas lire le texte dans les images de façon fiable"
    ],
    answer: 1,
    explain: "C'est de l'injection de prompt par les pixels. La documentation d'Anthropic note que Claude suivra parfois des instructions trouvées dans le contenu même lorsqu'elles entrent en conflit avec les vôtres. D'où les classificateurs automatiques sur les captures, la safety_decision de Google et les pending_safety_checks d'OpenAI — la barrière est intégrée au protocole."
  }
]} />

## Sources et lectures complémentaires

- [Anthropic — Computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) — outils membres, actions par lots, la migration depuis `computer_20251124`, limites d'image, mise à l'échelle des coordonnées, classifieurs d'injection.
- [OpenAI — Computer use guide](https://developers.openai.com/api/docs/guides/tools-computer-use) et [recettes d'intégration](https://developers.openai.com/api/docs/guides/tools-computer-use-integration) — la boucle `computer_call` / `computer_call_output`, les contrôles de sécurité, le niveau de détail des captures.
- [Google — Gemini computer use](https://aistudio.google.com/docs/computer-use) — les jeux d'actions et les coordonnées normalisées pour navigateur, mobile et bureau ; les catégories de politique de `safety_decision`.
- [OSWorld](http://osworld-v1.xlang.ai/) et [xlang-ai/OSWorld](https://github.com/xlang-ai/OSWorld) — le benchmark, sa vérification basée sur l'exécution, et la référence humaine.
- [anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts) — l'implémentation de référence `computer-use-demo` (conteneur, écran virtuel, boucle d'agent).
- [openai/openai-cua-sample-app](https://github.com/openai/openai-cua-sample-app) — le harnais computer-use de référence d'OpenAI.
- [browser-use/browser-use](https://github.com/browser-use/browser-use) — un harnais d'agent navigateur largement utilisé et agnostique du modèle, si vous voulez le cas navigateur sans construire la boucle vous-même.


## Pour continuer

- [Navigateurs à connexion partagée pour agents IA : le motif ego lite](/docs/models/browser-agents-shared-login)
- [Des agents de bureau sans pixels](/docs/models/desktop-agents-accessibility-tree) — une tout autre architecture : lire l'arbre d'accessibilité du système au lieu de l'écran, et les bugs de coordonnées ci-dessus disparaissent. Couvre le contrat de refs, la résolution fermée par défaut et la règle de reprise « livré ou non livré » dont toutes les boucles de cette page ont aussi besoin

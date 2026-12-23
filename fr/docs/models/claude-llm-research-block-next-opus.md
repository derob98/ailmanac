# Le blocage de la recherche sur les LLM chez Claude : ce qui change avec le prochain Opus

> Source: https://derob98.github.io/ailmanac/fr/docs/models/claude-llm-research-block-next-opus · AILmanac (CC BY 4.0) · last verified 2026-12-21

Le 18 décembre 2026, Anthropic a annoncé que son prochain Opus bloquera le travail de pré-entraînement de LLM (données, tokenizers, architectures, optimiseurs, scaling) pour tous les utilisateurs et à toutes les tailles de modèle, et que les modèles publics depuis Fable 5.2 sont entraînés à rester proches d'Opus 5.5 en R&D sur l'IA. Ce qui est bloqué et ce qui est seulement ralenti, pourquoi certains refus sont facturés, comment un refus peut déplacer une heure de votre conversation vers un autre modèle, en quoi cela diffère de la clause « pas de modèles concurrents » que tout fournisseur a déjà, et un plan de routage pour les équipes ML.

<LevelBadge level="intermediate" />

Le **18 décembre 2026**, Anthropic a publié [*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research), un article du cofondateur et Responsible Scaling Officer Sam McCandlish. À partir de son **prochain modèle Opus**, Claude refusera d'aider à la première étape de la construction d'un grand modèle de langage. Deux jours plus tard, l'article avait [817 points sur Hacker News](https://news.ycombinator.com/item?id=50960304). L'histoire n° 1 du jour, avec 1 420 points, était un [abonné Claude Ultra qui résilie](https://verne.sh/goodbye-anthropic/) à cause de cela. Le PDG de Mistral a [répondu](https://twitter.com/arthurmensch/status/2134902728568774739) avec un lien vers l'article sur les lois d'échelle Chinchilla, dont il est coauteur.

La plupart des articles s'arrêtent au titre. Cette page couvre ce qu'il faut pour s'y adapter : la frontière exacte, la moitié de la politique qui est déjà active dans les poids, le comportement de l'API qui touchera votre facture et vos journaux, et où le travail de recherche sur les LLM peut encore aller.

<Callout type="objectives" items={[
  "Classer votre propre travail en bloqué, ralenti à l'entraînement ou non touché, d'après les cinq domaines nommés par Anthropic",
  "Expliquer pourquoi un blocage est visible alors qu'un changement d'entraînement ne l'est jamais, et lequel affecte déjà Fable 5.2",
  "Repérer les trois comportements de l'API qui piègent les équipes : refus facturés, routage collant et réflexion perdue",
  "Distinguer une clause de contrat (« ne construisez pas de modèles concurrents ») d'un blocage de capacité, chez Anthropic, OpenAI et Google",
  "Construire un plan de routage qui garde une équipe ML productive sans chercher à contourner le garde-fou"
]} />

<VerifyNote lastVerified="2026-12-21" source="https://www.anthropic.com/news/expanding-safeguards-ai-research">
Le blocage est annoncé pour un modèle qui n'est pas encore sorti. Le nom exact de sa catégorie, ses cibles de repli et son taux de faux positifs ne sont pas publics. Les faits d'API ci-dessous décrivent les modèles actuels, d'après la documentation d'Anthropic sur les refus et les replis lue le 21 décembre 2026. Revérifiez les deux au lancement du prochain Opus.
</VerifyNote>

## Partie 1 : Deux mécanismes, un seul but

L'annonce contient deux mesures distinctes. Elles se confondent facilement, et elles se comportent à l'opposé l'une de l'autre.

| | **Blocages** | **Changements d'entraînement** |
|---|---|---|
| Commence avec | Le prochain modèle Opus | Déjà actifs depuis Claude Fable 5.2 (novembre 2026) |
| Fonctionnement | Un classificateur signale la requête | Intégré aux poids : le modèle en sait moins dans ces domaines |
| Visible pour vous ? | Oui. Anthropic dit que chaque blocage est affiché | Non. Aucun signal par requête |
| Un repli peut-il aider ? | Oui, un Claude plus ancien peut poursuivre le travail | Non. Rien ne se déclenche, donc rien ne bascule |
| Couvre | Données de pré-entraînement de LLM, tokenizers, architectures de modèles, optimiseurs, scaling | Méthodes de pré-entraînement, architectures d'IA et **noyaux** |

Anthropic donne un seul but pour les deux : empêcher que les modèles publiés deviennent bien meilleurs que **Claude Opus 5.5** en recherche et développement sur les LLM. Opus 5.5 est désormais le plafond annoncé pour les modèles publics dans ce seul domaine, même s'ils continuent de s'améliorer partout ailleurs.

L'asymétrie clé se trouve dans les deux dernières lignes. Un blocage est ennuyeux, mais on le voit et on peut le contourner par le routage. Un changement d'entraînement ne se voit pas du tout. Si Fable 5.2 paraît plus faible sur une tâche de tokenizer ou de noyau que ses autres benchmarks ne le laissent penser, c'est le résultat attendu, pas un bug, et changer de prompt n'y fera rien.

:::note[Pourquoi les noyaux ont changé de colonne]
La fiche système d'Opus 5.5 prenait le travail sur les noyaux d'accélérateurs comme exemple de capacité de LLM de pointe *bloquée* (voir [Claude sabote-t-il la recherche en ML ?](/docs/models/does-claude-sabotage-ml-research)). Le nouvel article dit que la plupart du travail sur les noyaux **ne sera pas bloqué** sur le prochain Opus. Il est ralenti à l'entraînement, afin que le travail légitime voisin, comme le code GPU pour les jeux, continue de fonctionner. Le travail sur les noyaux sera moins souvent refusé et plus souvent simplement médiocre.
:::

## Partie 2 : Où passe la ligne

D'après l'article, dans nos propres mots :

- **Bloqué sur le prochain Opus.** Le travail sur les données de pré-entraînement de LLM, les tokenizers, les architectures de modèles, les optimiseurs et le scaling, **à toutes les tailles de modèle**. Un modèle jouet de 100M de paramètres n'est pas exempté.
- **Pas encore bloqué.** La plupart du travail d'apprentissage par renforcement et la plupart du travail sur les noyaux. Anthropic dit s'attendre à ajouter des blocages sur de futurs modèles, *y compris peut-être le RL*.
- **Non visé.** Le code en général, et le machine learning sur des modèles qui ne sont pas des LLM : l'article cite les modèles financiers, les systèmes de recommandation et les outils anti-fraude.
- **Attrapé malgré tout.** Anthropic dit que les blocages « ne seront pas parfaits » et signaleront une partie de la recherche légitime, surtout le travail proche de l'entraînement de LLM, et parfois du travail sans rapport. **Aucun taux de faux positifs n'est publié.**

Trois détails vont à l'encontre de ce que l'on suppose volontiers :

1. **Cela s'applique à tous par défaut.** Anthropic donne deux raisons : elle ne peut souvent pas savoir qui envoie une requête, et un multiplicateur de calcul publié se répand dans le monde en quelques heures.
2. **Aucune voie de vérification n'est documentée.** Les refus cyber et bio ont chacun un programme de vérification, et la documentation sur les catégories de refus renvoie vers les deux. Ni l'article ni la documentation n'en nomment un pour la recherche sur les LLM. Considérez toute affirmation selon laquelle une « liste d'autorisation » existe comme non confirmée tant qu'Anthropic ne la documente pas.
3. **Les propres modèles de recherche d'Anthropic sont exemptés.** L'article le dit directement et explique pourquoi : quand un modèle interne trouve un multiplicateur, Anthropic peut le protéger, tester ce qu'il construit et ralentir. Les découvertes d'un modèle publié ne peuvent pas être rappelées. Ce raisonnement peut vous convaincre ou non. Dans les deux cas, l'asymétrie est voulue, pas accidentelle.

<Flashcards cards={[
  {front: "Multiplicateur de calcul (CM)", back: "Une amélioration algorithmique qui atteint la même capacité avec moins de puces. Un multiplicateur moyen peut diviser par deux le calcul nécessaire. Ils se composent : trois divisions par deux divisent le calcul par huit."},
  {front: "Blocage (prochain Opus)", back: "Un refus déclenché par un classificateur sur le travail de pré-entraînement de LLM. Affiché à l'utilisateur ; le travail peut continuer sur un Claude plus ancien, automatiquement dans les applications d'Anthropic et sur option via l'API."},
  {front: "Changement d'entraînement (depuis Fable 5.2)", back: "Intégré aux poids pour que le modèle progresse plus lentement sur les méthodes de pré-entraînement, les architectures et les noyaux. Jamais déclenché, jamais visible, ne bascule jamais."},
  {front: "Le plafond d'Opus 5.5", back: "L'objectif annoncé par Anthropic : les modèles publiés ne doivent pas progresser nettement au-delà de Claude Opus 5.5 en R&D sur les LLM."},
  {front: "frontier_llm", back: "La catégorie de refus d'API existante pour les requêtes qui pourraient aider à développer des modèles d'IA concurrents. Facturée même avant toute sortie. Il n'est pas confirmé que le blocage du prochain Opus utilise cette valeur."},
  {front: "Délai d'attente de 14 jours", back: "Anthropic dit tester une attente avant d'utiliser ses propres nouveaux modèles de pointe pour la recherche de capacités. Elle soutient des lois imposant des attentes de 60 à 90 jours à tous les développeurs."}
]} />

## Partie 3 : Pourquoi Anthropic dit le faire

L'argument repose sur une idée. Les puces peuvent être contrôlées parce que seules quelques usines les fabriquent. **Les multiplicateurs de calcul sont des idées.** Ils sortent d'expériences peu coûteuses, circulent par les articles, les fuites, le code partagé et les changements d'emploi, et ne peuvent pas être repris une fois partagés.

Les chiffres de l'article valent la peine d'être connus, car ils expliquent la sévérité de la politique :

- Un multiplicateur moyen peut **diviser par deux** les puces nécessaires pour atteindre une capacité donnée, et les multiplicateurs **se composent** : trois divisions par deux donnent **un huitième** du calcul.
- Un multiplicateur qui demandait autrefois aux chercheurs humains **plus d'un an** pourrait maintenant demander **quelques heures** à un modèle de pointe, selon Anthropic.
- Les laboratoires américains ne sont « que rarement plus de six à 12 mois en avance » sur les meilleurs modèles chinois, et Anthropic dit que cette avance dépend des puces *et* des algorithmes.

L'article nomme trois risques : la diffusion de modèles sans garde-fous, une boucle d'auto-amélioration plus rapide que ce que les humains peuvent superviser, et le rattrapage de l'écart avec la Chine. Savoir si cela justifie le coût est le vrai débat. Ce que l'article **n'inclut pas**, c'est une preuve indépendante que les blocages fonctionnent. Les chiffres à l'appui (Fable 5.2 au moins aussi honnête qu'une version sans les changements, et dans le bruit sur les hallucinations, le code général et le ML traditionnel) viennent tous des évaluations internes d'Anthropic.

L'article contient aussi un aveu : le garde-fou de juin sur Fable 5 affaiblissait les réponses **sans le dire aux utilisateurs**, et McCandlish le qualifie maintenant de « mauvais choix ». Cet historique explique pourquoi « chaque blocage sera visible » est l'engagement auquel il faut tenir Anthropic.

## Partie 4 : Une clause de contrat n'est pas un blocage de capacité

« Claude ne vous aidera pas à construire un modèle concurrent » n'est pas nouveau. Chaque grand fournisseur l'interdit déjà par contrat :

| Fournisseur | Ce que disent les conditions (paraphrasé) | Appliqué par |
|---|---|---|
| Anthropic | Conditions commerciales D.4 : ne pas utiliser les services pour construire un produit concurrent, y compris entraîner des modèles d'IA concurrents | Le contrat, plus la catégorie de refus `frontier_llm` sur les modèles actuels |
| OpenAI | Conditions d'utilisation : ne pas utiliser les sorties pour développer des modèles qui concurrencent OpenAI | Le contrat |
| Google | Conditions de l'API Gemini : ne pas utiliser les services pour développer des modèles qui les concurrencent | Le contrat |

La politique du 18 décembre dépasse les trois de deux façons. D'abord, elle concerne **le sujet, pas le concurrent** : elle bloque la recherche en pré-entraînement quel que soit l'auteur et ce qu'il compte en faire, y compris un universitaire qui entraîne un petit modèle. Ensuite, elle a un **versant capacité** : les changements d'entraînement font que le modèle est moins capable d'aider, ce qui n'a rien à voir avec ce que vous avez le droit de faire.

Nous n'avons trouvé aucune politique publiée comparable d'un autre grand laboratoire pour ses modèles publiés au 21 décembre 2026 (notre recherche, pas une affirmation d'une source). C'est pourquoi les réactions se sont divisées selon ces lignes. Les fournisseurs de poids ouverts se présentent comme l'endroit où faire ce travail (la réponse de Mensch se terminait par *#lechat #DeClaude*), et l'article d'Anthropic se termine en demandant à chaque développeur de pointe de divulguer comment ses modèles publiés accélèrent la recherche en IA.

## Partie 5 : Les comportements de l'API qui vont vous piéger

Vous pouvez déjà voir ces comportements sur les modèles actuels avec les refus `frontier_llm`. Fable 5.2 et Sonnet 5.5 renvoient tous deux cette catégorie. Attendez-vous à ce que le prochain Opus fonctionne de la même façon, avec la réserve que le nom de catégorie du nouveau blocage n'est pas confirmé.

**1. Ce refus est facturé, même avec zéro sortie.** La [page de tarification des refus](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/pricing) d'Anthropic distingue les catégories. Un refus avant toute sortie est gratuit pour `cyber`, `cryptanalysis` et `general_harms`, mais **facturé** pour `bio`, `frontier_llm` et `reasoning_extraction`. Une équipe ML qui envoie un long contexte dans un blocage paie l'entrée, puis la paie de nouveau pour la nouvelle tentative sur le modèle de repli.

**2. Un refus peut rediriger l'heure suivante.** Avec le [repli côté serveur](/docs/api/server-side-fallbacks), après un refus « les requêtes suivantes de cette conversation peuvent aller directement au modèle de repli » pendant **environ une heure** (Anthropic appelle cela le routage collant). Claude Code se comporte de façon similaire : après un tour signalé, la session reste sur le modèle de repli jusqu'à ce que vous lanciez `/model`. Une question limite au début d'une longue exécution d'agent peut laisser chaque étape suivante sur un modèle plus ancien.

**3. Le repli ne peut pas lire la réflexion.** Aucun modèle de repli autorisé ne peut lire les blocs de réflexion du modèle qui a refusé. L'API les supprime silencieusement, sans erreur. Le repli répond sans la chaîne de raisonnement qui y a mené.

Quelques points plus petits :

- **Haiku 5.5 n'a pas de repli côté serveur** ni de crédit de repli. Un refus y reste un refus.
- **Le routage par défaut de Sonnet 5.5** envoie les refus `frontier_llm` vers Sonnet 5. La documentation l'indique explicitement.
- **Les refus ne comptent pas comme des erreurs.** Le conseil d'Anthropic lui-même est de journaliser séparément les refus et les réponses servies par repli et de déclencher une alerte sur l'écart. Sinon un tableau de bord rempli de 200 peut cacher un pipeline qui tourne discrètement sur le modèle de l'an dernier.

<PromptCard title="Journaliser quel modèle a réellement répondu (tout SDK, tout langage)">{`For every Messages API response, record:
- response.model          (the model that answered, not the one you asked for)
- response.stop_reason    ("refusal" means blocked)
- response.stop_details?.category
- any content block with type == "fallback"  -> from.model, to.model, trigger.category

Alert when: share of answers served by a fallback model > X% in an hour,
or any stop_reason == "refusal" with category "frontier_llm" on a job tagged ML.`}</PromptCard>

## Partie 6 : Un plan de routage pour les équipes ML

Le but est de rester productif et de rester visible pour soi-même. Ce n'est **pas** de contourner le garde-fou. Reformuler une requête bloquée jusqu'à ce qu'elle passe va contre l'esprit de la politique et probablement contre les conditions, et c'est fragile de toute façon : le changement d'entraînement s'applique toujours.

<Steps items={[
  {title: "Classer votre travail selon les cinq domaines d'Anthropic", body: "Listez celles de vos tâches qui touchent les données de pré-entraînement, les tokenizers, les architectures, les optimiseurs ou le scaling. Elles seront bloquées sur le prochain Opus. Le RL et les noyaux ne sont pas encore bloqués mais sont ralentis à l'entraînement. Tout le reste (code produit, pipelines de données pour des modèles non LLM, plomberie du harnais d'évaluation) ne devrait pas être affecté."},
  {title: "Décider ce qu'un blocage doit faire dans chaque pipeline", body: "Usage interactif : laissez le repli visible s'exécuter et acceptez le modèle plus ancien. Exécutions sans surveillance : soyez explicite. Soit vous activez le repli côté serveur avec la bêta server-side-fallback-2026-07-01 et fallbacks réglé sur \"default\", soit vous échouez bruyamment. Dans Claude Code, switchModelsOnFlag réglé sur false demande d'abord, mais fait terminer les exécutions non interactives par un refus."},
  {title: "Démarrer une nouvelle conversation après un blocage", body: "À cause du routage collant (environ une heure sur l'API) et du changement au niveau de la session de Claude Code, gardez les questions de recherche sur les LLM hors des longues sessions d'agent où vous voulez le modèle le plus récent pour tout le reste."},
  {title: "Donner à la part recherche sur les LLM un foyer explicite", body: "Choisissez-en un exprès : un Claude plus ancien (Opus 5.5 est le niveau qu'Anthropic dit viser), ou un modèle à poids ouverts que vous exécutez vous-même, où aucun classificateur de fournisseur n'intervient. Voir Exécuter des modèles soi-même dans la section Modèles."},
  {title: "Budgéter et mesurer", body: "Les refus frontier_llm sont facturés avant la sortie : une requête bloquée à long contexte coûte donc de l'argent réel. Suivez les refus et les réponses servies par repli comme des métriques à part, et revérifiez la frontière à la sortie du prochain Opus."}
]} />

:::tip[Avant de supposer que vous êtes concerné]
La plupart des gens qui utilisent Claude pour du travail proche du ML écrivent de l'*infrastructure* d'entraînement : chargeurs de données, harnais d'évaluation, tableaux de bord, déploiement. L'article vise la recherche qui produit des multiplicateurs de calcul, pas l'ingénierie ordinaire autour des modèles. Attendez-vous à des faux positifs aux marges, mais ne déplacez pas toute votre pile à cause d'un titre.
:::

<Quiz questions={[
  {
    q: "Votre équipe trouve Claude Fable 5.2 nettement plus faible sur une tâche de noyau d'attention personnalisé que ses scores de code ne le laissent penser, et il n'y a pas eu de refus. Quelle est l'explication la plus probable ?",
    options: [
      "Un classificateur caché dégrade silencieusement la réponse",
      "Les changements d'entraînement depuis Fable 5.2 limitent ce que le modèle sait des noyaux ; rien ne se déclenche, donc rien n'est affiché",
      "La requête a été routée vers Opus 4.8 par le repli côté serveur",
      "Le travail sur les noyaux est bloqué sur Fable 5.2 et le refus s'est perdu"
    ],
    answer: 1,
    explain: "Les changements d'entraînement font partie des poids et ne sont jamais déclenchés par une requête : il n'y a donc ni refus ni repli. Anthropic dit qu'ils couvrent les méthodes de pré-entraînement, les architectures et les noyaux. Un repli apparaîtrait comme un bloc fallback et un response.model différent."
  },
  {
    q: "Sur le prochain Opus, quelle tâche Anthropic dit-elle NE PAS viser ?",
    options: [
      "Concevoir un tokenizer pour un modèle de recherche de 100M de paramètres",
      "Régler le calendrier d'un optimiseur pour le pré-entraînement de LLM",
      "Construire un modèle de détection de fraude pour une banque",
      "Ajuster des lois d'échelle pour une famille de petits LLM"
    ],
    answer: 2,
    explain: "Le blocage couvre les données de pré-entraînement de LLM, les tokenizers, les architectures, les optimiseurs et le scaling à toutes les tailles de modèle : le modèle jouet n'est donc pas exempté. Le ML sur des systèmes non LLM, comme la prévention de la fraude, n'est explicitement pas visé."
  },
  {
    q: "Une requête de 400K tokens vers un modèle actuel reçoit un refus frontier_llm avant toute sortie. Que vous facture-t-on ?",
    options: [
      "Rien : les refus avant sortie sont toujours gratuits",
      "Les tokens d'entrée : frontier_llm est l'une des catégories facturées même avant la sortie",
      "Seulement des frais forfaitaires de refus",
      "Seulement les tokens de sortie, qui sont à zéro"
    ],
    answer: 1,
    explain: "D'après la page de tarification d'Anthropic, les refus avant sortie sont gratuits pour cyber, cryptanalysis et general_harms, mais facturés pour bio, frontier_llm et reasoning_extraction. Une nouvelle tentative sur un modèle de repli est facturée en plus."
  },
  {
    q: "Qu'est-ce qui distingue la politique du 18 décembre de la clause « pas de modèles concurrents » des conditions d'OpenAI et de Google ?",
    options: [
      "Rien : elle met simplement la même clause dans les conditions d'Anthropic",
      "Elle vise un sujet de recherche pour tous les utilisateurs quelle que soit l'intention, et elle réduit aussi ce que le modèle peut faire par l'entraînement",
      "Elle ne s'applique qu'aux laboratoires chinois",
      "Elle n'affecte que les utilisateurs de l'offre gratuite"
    ],
    answer: 1,
    explain: "Les clauses contractuelles limitent ce que vous pouvez faire avec le service. La nouvelle politique bloque par défaut la recherche en pré-entraînement pour tous les utilisateurs, qui qu'ils soient, et l'associe à des changements d'entraînement au niveau des poids qui rendent le modèle moins capable dans ce domaine."
  },
  {
    q: "Après une question bloquée au début d'une longue conversation d'API avec repli côté serveur activé, à quoi faut-il s'attendre ?",
    options: [
      "Seul ce tour est traité par le modèle de repli",
      "Les requêtes suivantes de cette conversation peuvent aller directement au modèle de repli pendant environ une heure",
      "La conversation est fermée et doit être relancée",
      "Le modèle d'origine relit la réflexion du repli au tour suivant"
    ],
    answer: 1,
    explain: "Anthropic documente un routage collant d'environ une heure après un repli. Par ailleurs, les modèles de repli ne peuvent pas lire la réflexion du modèle qui a refusé, qui est supprimée sans erreur. Gardez les questions de recherche hors des longues sessions où vous voulez le modèle le plus récent."
  }
]} />

## Sources et lectures complémentaires

- Anthropic, Sam McCandlish : [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research) (18 décembre 2026), la source principale pour le périmètre, la justification, les changements d'entraînement, l'exemption interne et le délai d'attente
- Documentation Claude : [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback) · [Refusal categories](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/categories) · [Fallback models](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models) · [Server-side fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback) · [Refusals and fallback pricing](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/pricing) (toutes lues le 21 décembre 2026)
- Anthropic : [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms), section D.4 · OpenAI : [Terms of Use](https://openai.com/policies/row-terms-of-use/) · Google : [Gemini API Additional Terms](https://ai.google.dev/gemini-api/terms)
- Hacker News : [discussion de l'annonce](https://news.ycombinator.com/item?id=50960304) (817 points) · [Goodbye, Anthropic](https://verne.sh/goodbye-anthropic/), la réaction d'abonné qui était en tête de la page d'accueil le 21 décembre
- Arthur Mensch : [réponse sur X](https://twitter.com/arthurmensch/status/2134902728568774739), avec un lien vers Hoffmann et al., [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556) (Chinchilla)
- Ground Truth : [Anthropic says its next Opus will block some AI-pretraining research](https://groundtruth.day/news/anthropic-public-model-ai-research-safeguards-2026-12-20.html), une lecture secondaire utile sur ce que l'article prouve et ne prouve pas

## Suite

- [Claude sabote-t-il la recherche en ML ? Ce que montrent les preuves](/docs/models/does-claude-sabotage-ml-research) : le garde-fou caché de juin, les blocages étroits d'Opus 5.5, et comment compter quel modèle a répondu dans les transcriptions de Claude Code
- [Replis côté serveur et crédit de repli](/docs/api/server-side-fallbacks) : la mécanique des requêtes et réponses du repli sur option
- [Exécuter des modèles en local avec Ollama](/docs/models/run-models-locally-ollama) : la voie des poids ouverts pour le travail que vous préférez garder hors du classificateur de tout fournisseur

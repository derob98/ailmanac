# L'état de conversation côté serveur chez les différents fournisseurs

> Source: https://derob98.github.io/ailmanac/fr/docs/models/server-side-conversation-state · AILmanac (CC BY 4.0) · last verified 2026-11-03

Anthropic, OpenAI et Google conservent désormais votre conversation sur leurs serveurs — et ont livré trois contrats incompatibles. L'un est une astuce de latence éphémère pour laquelle vous devez coder un chemin de rejeu ; deux sont du stockage durable ACTIVÉ par défaut, pour 30 et 55 jours. L'axe qui décide vraiment de votre conception.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Nommer les trois API et leurs paramètres de continuation sans les confondre",
  "Séparer les deux produits cachés derrière une même expression : une optimisation de latence éphémère et un stockage durable de conversations",
  "Lire la ligne sur la rétention avant de livrer — chez deux fournisseurs sur trois, stocker les conversations est le choix PAR DÉFAUT, pas un choix que vous avez fait",
  "Cesser d'attendre de l'un d'eux qu'il réduise votre facture de tokens, et savoir quelle fonctionnalité le fait vraiment",
  "Appliquer la seule règle de conception qui tient chez les trois : votre journal est la source de vérité, l'état du fournisseur est un cache",
  "Repérer les trois endroits où une abstraction au-dessus des trois fournisseurs fuit"
]} />

<VerifyNote lastVerified="2026-11-03" source="https://platform.claude.com/docs/en/build-with-claude/message-threads">
Chaque nom de paramètre, valeur par défaut et durée de rétention de cette page est cité d'après la documentation du fournisseur à la date ci-dessus. Deux des trois fonctionnalités sont récentes — celle d'Anthropic est entrée en bêta publique le 2026-11-02 — et les politiques de rétention en particulier sont le genre de chose que les fournisseurs révisent. Revérifiez chacune avant d'avancer une affirmation de conformité : [Anthropic](https://platform.claude.com/docs/en/build-with-claude/message-threads) · [OpenAI](https://developers.openai.com/api/docs/guides/conversation-state) · [Google](https://aistudio.google.com/docs/interactions-overview).
</VerifyNote>

Pendant des années, toute API de chat était sans état par conception. Vous teniez la conversation, vous la renvoyiez à chaque tour, et c'était tout le contrat. En 2026, les trois grands fournisseurs l'ont rompu — et ils n'ont pas convergé.

Anthropic a livré les [fils de messages](/docs/api/message-threads). OpenAI a livré `previous_response_id` sur l'API Responses et une API Conversations par-dessus. Google a livré l'API Interactions. Toutes trois permettent de n'envoyer que le nouveau tour et de pointer vers ce qui précède. L'argumentaire est identique sur les trois sites.

En dessous, deux d'entre eux ont construit du **stockage** et un a construit un **cache**. Cette seule différence décide si votre application doit garder sa propre copie de la conversation, combien de temps les messages de vos utilisateurs restent sur le disque de quelqu'un d'autre, et à quoi ressemble votre chemin d'échec à 3 h du matin.

## Les trois API en un coup d'œil

```mermaid
flowchart TB
  subgraph A["Anthropic — message threads"]
    A1["POST /v1/messages<br/>thread: create / continue"] --> A2["previous_message_id"]
    A2 --> A3["In memory, encrypted<br/>Expires 5 min idle<br/>Deleted ≤ 1 hour"]
    A3 --> A4["No list / read / delete API"]
  end
  subgraph B["OpenAI — Responses + Conversations"]
    B1["POST /responses<br/>store: true by default"] --> B2["previous_response_id"]
    B2 --> B3["Responses kept 30 days"]
    B1 --> B5["POST /conversations<br/>durable container"]
    B5 --> B6["Not subject to the 30-day TTL"]
  end
  subgraph C["Google — Interactions API"]
    C1["POST /v1beta/interactions<br/>store: true by default"] --> C2["previous_interaction_id"]
    C2 --> C3["Paid: 55 days<br/>Free: 1 day"]
    C3 --> C4["delete method<br/>7 / 14 / 28 / 55 day options"]
  end
```

## Le tableau comparatif

| | **Anthropic** (message threads) | **OpenAI** (Responses / Conversations) | **Google** (Interactions API) |
|---|---|---|---|
| **Statut** | Bêta publique depuis le 2026-11-02, en-tête `message-threads-2026-08-12` | Disponibilité générale | Présentée comme le nouveau standard pour construire avec Gemini |
| **Point d'accès** | `POST /v1/messages` avec un champ `thread` | `POST /responses` ; `POST /conversations` pour les conteneurs | `POST /v1beta/interactions` (`interactions.create`) |
| **Paramètre de continuation** | `thread: {"type": "continue", "previous_message_id": …}` | `previous_response_id` | `previous_interaction_id` |
| **Sur option ou désactivable ?** | **Sur option.** Pas de champ `thread`, pas d'état. | **Désactivable.** `store` vaut `true` par défaut. | **Désactivable.** `store` vaut `true` par défaut. |
| **Durabilité** | Au mieux. Gardé en mémoire, chiffré par une clé gérée par le serveur, **jamais écrit sur un stockage durable**. | Durable. Réponses récupérables par `id`. | Durable. Interactions récupérables par `id`. |
| **Rétention** | Expire **5 minutes** après sa dernière requête ; supprimé **au plus 1 heure** après la dernière utilisation. Chaque réponse stockée relance les 5 minutes. | Objets de réponse conservés **30 jours** par défaut. Les objets de conversation et leurs éléments ne sont **pas** soumis au TTL de 30 jours. | **Offre payante : 55 jours. Offre gratuite : 1 jour.** L'offre payante peut configurer 7 / 14 / 28 / 55 jours dans AI Studio. |
| **Peut-on le supprimer ?** | Pas d'API pour lister, lire ou supprimer un fil. | `store: false` pour ne jamais persister. | Méthode `delete`, à tout moment. |
| **Ce qui est stocké** | La conversation envoyée au modèle, le `system` et les `tools` de la requête de création, et une empreinte des champs fixes. Fichiers **par référence**. | Les objets de réponse de la chaîne ; les éléments de conversation dans un conteneur. | L'historique d'exécution complet : **réflexions** du modèle, appels et résultats d'outils côté serveur et côté client (`function_call`, `function_result`) et `model_output`. |
| **Facturation des tokens** | Inchangée. Claude relit toujours toute la conversation à chaque tour. | Inchangée, et documentée explicitement : tous les tokens d'entrée précédents de la chaîne sont facturés comme tokens d'entrée. | Inchangée comme règle de facturation ; Google présente le chemin avec état comme celui qui permet au serveur d'optimiser le cache. |
| **Brancher / éditer / résumer sur place** | **Non.** En ajout seul, et chaque `id` de réponse ne peut être poursuivi qu'**une seule fois**. | Non vérifié — voir la note ci-dessous. | Non vérifié — voir la note ci-dessous. |
| **ZDR / HIPAA** | **Non éligible ZDR, non éligible HIPAA.** Indisponible pour les organisations avec la préparation HIPAA activée. | Vérifiez votre propre contrat. | Vérifiez votre propre contrat. |
| **Chemin d'échec à coder** | 404 → rejouer la conversation complète dans une nouvelle requête de création. Obligatoire. | Expiration de la rétention ; `store: false` rend `previous_response_id` inutilisable. | Expiration de la rétention ; `store=false` désactive à la fois `previous_interaction_id` et l'exécution en arrière-plan. |

:::warning[Ce que je n'ai pas pu vérifier, et que je n'affirmerai pas]
Anthropic documente explicitement la restriction d'ajout seul, une seule poursuite par `id` : l'affirmation « pas de branchement » pour les fils est donc solide. Les documentations d'OpenAI et de Google, à la date de vérification ci-dessus, n'énoncent **pas** de restriction comparable dans les pages citées — ce qui n'équivaut pas à accorder la capacité. Si votre conception dépend du fait de bifurquer une conversation à partir d'un point antérieur chez OpenAI ou Google, testez-le sur l'API réelle plutôt que de le déduire de ce tableau.
:::

## L'axe qui compte vraiment

Oubliez un instant les noms de paramètres. Une seule question réorganise toute cette comparaison :

> **Si le fournisseur perd l'état, votre application est-elle cassée ?**

**Chez Anthropic, la réponse est « non, par conception ».** Un fil est explicitement au mieux. La documentation d'Anthropic elle-même dit que votre application reste la source de vérité, qu'aucune réponse — création ou poursuite — ne vous dit jamais si un tour a été stocké, et que vous le découvrez à la requête *suivante*, quand elle fonctionne ou renvoie 404. Cinq minutes d'inactivité suffisent à le perdre. Ce n'est pas un défaut ; c'est le produit. Anthropic a construit un **cache de préremplissage avec une clé en forme de conversation**, et l'a facturé zéro parce qu'il lui économise aussi du travail.

**Chez OpenAI et Google, la réponse est « cela dépend de combien vous leur avez fait confiance ».** Les deux vous donnent un objet durable, récupérable, supprimable, avec une horloge de rétention mesurée en semaines. Vous *pouvez* faire du fournisseur votre source de vérité. Beaucoup d'équipes le feront, car cela demande moins de code. La facture de cette commodité arrive de trois façons : vous avez désormais une copie de 30 ou 55 jours des conversations des utilisateurs dans un système tiers, votre histoire de suppression de données passe par leur API, et changer de fournisseur signifie exporter des conversations plutôt que changer une URL de base.

Aucun n'a tort. Ce sont des réponses à des questions différentes — *« rendre ma boucle d'agent plus rapide »* contre *« garder mes conversations pour moi »*. L'erreur est de lire la documentation d'un fournisseur, de se faire un modèle mental et de le transporter chez le suivant.

## Le défaut que personne n'a choisi

C'est la conclusion sur laquelle agir dès aujourd'hui, et elle est absente de tous les articles comparatifs que nous avons parcourus.

<Callout type="warning" items={[
  "Chez OpenAI, store vaut true par défaut. Dans l'API Interactions de Google, store vaut true par défaut.",
  "Si vous appelez l'une ou l'autre API sans y penser, les conversations sont conservées côté serveur — 30 jours par défaut chez OpenAI, 55 jours sur l'offre payante de Google, 1 jour sur l'offre gratuite de Google.",
  "Personne dans votre équipe n'a décidé cela. C'est le défaut, et le comportement sans état que vous croyez avoir est la désactivation : store: false.",
  "Chez Google, store=false désactive aussi previous_interaction_id et l'exécution en arrière-plan — le réglage respectueux de la vie privée vous coûte donc deux fonctionnalités, pas zéro.",
  "Le défaut d'Anthropic est l'inverse : pas de champ thread, pas d'état. Vous l'activez."
]} />

Si vous avez une politique de confidentialité, un DPA ou un engagement de conservation des enregistrements qui décrit votre trafic LLM comme transitoire, allez vérifier sous lequel de ces trois défauts tourne votre code. Cet audit prend dix minutes et c'est ce que cette page offre de plus précieux.

<PromptCard title="Prompt d'audit — pointer un agent vers votre propre dépôt">{`Search this repository for every call to an LLM provider's chat or response API.
For each call site, report:

1. Provider and endpoint (Anthropic /v1/messages, OpenAI /responses, Google /interactions, other).
2. Whether server-side conversation state is in use: a "thread" field,
   "previous_response_id", "previous_interaction_id", or a conversation/thread id.
3. The value of any "store" parameter — and flag it when the parameter is ABSENT,
   because OpenAI and Google both default store to true.
4. Whether we keep our own durable copy of the conversation independent of the provider.

Output a table. Mark as HIGH RISK any call site that relies on provider-held state
with no local copy, and any call site that omits "store" on OpenAI or Google.
Do not change any code.`}</PromptCard>

## Aucun d'eux ne réduit votre facture de tokens

Les trois fournisseurs sont inhabituellement clairs là-dessus, et les trois sont mal rapportés.

- **Anthropic :** l'usage de tokens reste le même, car Claude relit toujours toute la conversation à chaque tour. Les tarifs et les limites de débit sont inchangés. Le gain publié est la latence — temps médian jusqu'au premier token en baisse d'environ 35 % sur les requêtes de 500k–1M tokens.
- **OpenAI :** même avec `previous_response_id`, tous les tokens d'entrée précédents de la chaîne sont facturés comme tokens d'entrée.
- **Google :** le chemin avec état est recommandé en partie parce qu'il permet au serveur d'optimiser le cache — ce qui est une affirmation sur le cache, pas une remise sur les tokens de conversation.

Ce que ces fonctionnalités suppriment, c'est le **téléversement** : les octets sur le fil, et le travail de validation et de tokenisation qui doit se terminer avant la sortie du premier token. C'est un vrai gain de latence, parfois important. Ce n'est pas une ligne de facture.

Ce qui réduit la facture, c'est la mise en cache des prompts, chez chacun de ces fournisseurs — et chez Anthropic un fil ne l'active pas pour vous. Voir [La mise en cache des prompts chez les différents fournisseurs](/docs/models/prompt-caching-across-providers) pour le mécanisme, les TTL et l'arithmétique du seuil de rentabilité, et [Ce que coûte vraiment l'IA chez les différents fournisseurs](/docs/models/what-ai-costs-across-providers) pour les chiffres absolus.

:::tip[Les deux fonctionnalités se composent, et on les confond souvent]
L'état de conversation côté serveur répond à *« que dois-je envoyer ? »* La mise en cache des prompts répond à *« que dois-je payer ? »* Vous voulez les deux, et activer la première n'active nulle part la seconde.
:::

## La règle de conception portable

Une règle fonctionne chez les trois fournisseurs, aujourd'hui et après la prochaine série de changements :

<Steps items={[
  {title: "Gardez votre propre journal de conversation en ajout seul, sans condition", body: "Chaque message, chaque appel d'outil, chaque résultat d'outil, dans votre propre stockage, avant d'envoyer quoi que ce soit. Chez Anthropic c'est obligatoire — le chemin de rejeu n'a pas d'autre source. Chez OpenAI et Google, c'est ce qui vous garde portable et garde votre histoire de suppression entre vos mains."},
  {title: "Traitez l'état détenu par le fournisseur comme un cache, jamais comme du stockage", body: "Un cache est quelque chose que vous pouvez perdre à tout moment et reconstruire à partir de la source. Écrivez le code qui reconstruit. Si perdre la copie du fournisseur est un incident plutôt qu'une nouvelle tentative, vous en avez fait du stockage."},
  {title: "Réglez explicitement le paramètre store, chez chaque fournisseur, à chaque fois", body: "Ne vous fiez jamais à un défaut que vous n'avez pas choisi. Chez OpenAI et Google, cela veut dire écrire store: false sauf raison de persister, et documenter la raison quand c'est le cas. Chez Anthropic, cela veut dire décider par charge de travail si le champ thread entre en jeu, puisque les fils ne sont pas éligibles ZDR."},
  {title: "Codez d'abord le chemin de récupération, pas en dernier", body: "Chez Anthropic : un gestionnaire de 404 qui rejoue la conversation complète dans une nouvelle requête de création avec system et tools restaurés. Chez OpenAI et Google : ce qui se passe quand l'id sort de la fenêtre de rétention. Les deux tiennent en une fonction. Aucune ne s'écrit si on la remet à plus tard."},
  {title: "Gardez coût et état comme deux décisions séparées", body: "Ajoutez la mise en cache des prompts délibérément, avec ses propres points d'arrêt et sa propre mesure, et vérifiez le taux de réussite à partir des champs d'usage de la réponse. Ne laissez pas une migration de latence passer discrètement pour un projet de coût."}
]} />

## Où une abstraction au-dessus des trois fuit

Si vous construisez une couche agnostique au fournisseur — ou utilisez une [passerelle](/docs/models/ai-gateways-litellm-openrouter-portkey) — voici les trois jointures à prévoir plutôt qu'à découvrir.

**1. La durabilité n'est pas un détail d'implémentation.** Une seule interface `continueConversation(id, messages)` au-dessus d'Anthropic et d'OpenAI est un mensonge : sur l'un, l'id peut s'évaporer en cinq minutes d'inactivité et sur l'autre il survit 30 jours. Soit votre interface expose « ceci peut avoir disparu » à chaque appelant, soit votre adaptateur Anthropic porte discrètement un chemin de rejeu complet et une copie locale de la conversation que votre adaptateur OpenAI n'a pas. Rendez-le explicite.

**2. L'immutabilité diffère.** Les fils d'Anthropic sont en ajout seul avec une poursuite par `id` de réponse — réessayer une poursuite n'est *pas* idempotent et renvoie une erreur distincte. Tout enrobage générique de nouvelle tentative qui traite « même requête, renvoyons-la » comme sûr corrompra un fil Anthropic tout en fonctionnant bien ailleurs.

**3. Ce qui est stocké diffère, et cela compte pour la revue.** L'API Interactions de Google stocke les **réflexions** du modèle à côté des appels d'outils et des sorties. Le fil d'Anthropic contient la conversation plus le `system` et les `tools` de la requête de création, avec les fichiers par référence. « La conversation » n'est pas le même objet chez chaque fournisseur : une revue de confidentialité qui en a validé un n'a pas validé les autres.

Pour un tableau plus large de la portabilité, voir [Porter des prompts d'un modèle à l'autre](/docs/models/porting-prompts-across-models) et [Les API multi-agents natives](/docs/models/native-multi-agent-apis).

<Quiz questions={[
  {
    q: "Vous portez un agent de l'API Responses d'OpenAI vers les fils de messages d'Anthropic. Votre code actuel ne persiste jamais la conversation en local — il passe simplement previous_response_id. Qu'est-ce qui casse ?",
    options: [
      "Rien — previous_message_id est un équivalent direct de previous_response_id",
      "Seulement le modèle de coût, puisqu'Anthropic facture les tokens de conversation différemment",
      "La récupération. Un fil Anthropic est au mieux et expire 5 minutes après sa dernière requête, et la seule récupération documentée est de rejouer la conversation complète à partir de votre propre copie — que vous n'avez pas",
      "Le streaming, que les fils de messages ne prennent pas en charge"
    ],
    answer: 2,
    explain: "Les fils d'Anthropic sont gardés en mémoire, jamais écrits sur un stockage durable, expirent après 5 minutes d'inactivité et sont supprimés dans l'heure. Aucune réponse ne confirme le stockage, et il n'existe pas d'API pour relire un fil. Le rejeu à partir de votre propre copie est le seul chemin de récupération : une application sans journal local de conversation ne peut donc pas être portée telle quelle. La facturation des tokens est inchangée chez les deux fournisseurs, et les fils fonctionnent bien avec le streaming."
  },
  {
    q: "Votre équipe croit que votre trafic LLM est sans état parce que personne n'a écrit de code pour stocker les conversations. Vous appelez l'API Responses d'OpenAI et l'API Interactions de Google. Cette croyance est-elle correcte ?",
    options: [
      "Oui — l'état côté serveur demande une activation explicite chez les deux",
      "Non — store vaut true par défaut chez les deux, donc les conversations sont conservées : 30 jours par défaut chez OpenAI, et 55 jours sur l'offre payante de Google ou 1 jour sur la gratuite",
      "Seulement chez Google, où le stockage est le défaut",
      "Seulement chez OpenAI, où les réponses sont conservées 30 jours"
    ],
    answer: 1,
    explain: "Chez OpenAI comme chez Google, store vaut true par défaut — l'absence d'état est la désactivation, pas le défaut. OpenAI conserve les objets de réponse 30 jours par défaut (les objets de conversation ne sont pas du tout soumis à ce TTL) ; Google conserve les interactions 55 jours sur l'offre payante et 1 jour sur la gratuite, configurable à 7/14/28/55 jours. Anthropic est l'inverse : pas de champ thread, pas d'état."
  },
  {
    q: "Quelle affirmation sur la facturation des tokens est vraie pour les fonctionnalités d'état côté serveur des trois fournisseurs ?",
    options: [
      "Les trois ne facturent que les nouveaux messages que vous envoyez, ce qui est la principale raison de les adopter",
      "Aucune ne réduit la facturation des tokens d'entrée — le modèle traite toujours toute la conversation à chaque tour ; la mise en cache des prompts est la fonctionnalité distincte qui réduit le coût",
      "Anthropic facture la conversation complète, tandis qu'OpenAI et Google ne facturent que le delta",
      "La facturation dépend de la fenêtre de rétention que vous choisissez"
    ],
    answer: 1,
    explain: "Anthropic indique que l'usage de tokens reste le même parce que Claude relit toute la conversation à chaque tour, et que les tarifs et limites de débit sont inchangés. OpenAI documente que tous les tokens d'entrée précédents de la chaîne sont facturés comme tokens d'entrée même avec previous_response_id. Ces fonctionnalités suppriment le téléversement — octets, validation et latence de tokenisation — pas les tokens. La mise en cache des prompts est le levier de coût, et elle doit être configurée séparément."
  }
]} />

<Callout type="takeaways" items={[
  "Trois API, trois paramètres : thread + previous_message_id chez Anthropic, previous_response_id chez OpenAI, previous_interaction_id chez Google. L'argumentaire est identique ; les contrats ne le sont pas.",
  "Anthropic a construit un cache éphémère — en mémoire, expiration après 5 minutes d'inactivité, supprimé dans l'heure, pas d'API de lecture ni de suppression, non éligible ZDR, et un chemin de rejeu obligatoire.",
  "OpenAI et Google ont construit du stockage durable — récupérable et supprimable par id, conservé 30 jours par défaut chez OpenAI et 55 jours (payant) ou 1 jour (gratuit) chez Google.",
  "store vaut true par défaut chez OpenAI et Google. Si vous n'y avez jamais pensé, vous conservez des conversations. Auditez cela aujourd'hui ; cela prend dix minutes.",
  "Chez Google, store=false désactive aussi previous_interaction_id et l'exécution en arrière-plan — le réglage privé vous coûte des fonctionnalités.",
  "Aucun des trois ne réduit la facturation des tokens. Les trois réduisent la taille du téléversement et le temps jusqu'au premier token. La mise en cache des prompts est le levier de coût, configuré séparément, chez chaque fournisseur.",
  "La seule règle portable : gardez votre propre journal de conversation en ajout seul, traitez l'état du fournisseur comme un cache que vous pouvez perdre, réglez store explicitement et écrivez d'abord le chemin de récupération.",
  "Une abstraction au-dessus des trois fuit précisément en trois endroits : les garanties de durabilité, l'idempotence des nouvelles tentatives (les fils Anthropic sont en ajout seul, une poursuite par id) et ce que « la conversation » contient même."
]} />

## Sources et lectures complémentaires

- [Anthropic : Message threads](https://platform.claude.com/docs/en/build-with-claude/message-threads) — le paramètre `thread`, `previous_message_id`, l'expiration à 5 minutes et la suppression à 1 heure, les règles d'ajout seul et d'une poursuite par `id`, l'inéligibilité ZDR et HIPAA, et l'indication que les tarifs et limites de débit sont inchangés.
- [Anthropic : Make long-running agents faster with message threads](https://claude.com/resources/articles/message-threads) — le chiffre de TTFT médian d'environ 35 % pour les requêtes de 500k–1M tokens, et la note explicite que l'usage de tokens reste le même.
- [OpenAI : Conversation state](https://developers.openai.com/api/docs/guides/conversation-state) — `previous_response_id`, le paramètre `store` et son défaut `true`, la rétention de 30 jours des objets de réponse, l'API Conversations comme conteneur durable exempté de ce TTL, et l'indication que tous les tokens d'entrée précédents d'une chaîne sont facturés comme tokens d'entrée.
- [Google : Interactions API overview](https://aistudio.google.com/docs/interactions-overview) — le point d'accès `/v1beta/interactions`, `previous_interaction_id`, `store` valant `true` par défaut, ce que `store=false` désactive, la rétention de 55 jours (payant) et 1 jour (gratuit) avec options de 7/14/28/55 jours, la méthode `delete`, et le fait que les interactions stockées incluent les réflexions du modèle et les résultats d'outils.
- Pages associées d'AILmanac : [Fils de messages](/docs/api/message-threads) · [La mise en cache des prompts chez les différents fournisseurs](/docs/models/prompt-caching-across-providers) · [Ce que coûte vraiment l'IA chez les différents fournisseurs](/docs/models/what-ai-costs-across-providers) · [Confidentialité](/docs/foundations/privacy)

## Suite

- [Fils de messages](/docs/api/message-threads) — le côté Anthropic en profondeur : les trois groupes de champs, les cinq codes d'erreur, le budget de 4 points d'arrêt du cache et le chemin de rejeu
- [La mise en cache des prompts chez les différents fournisseurs](/docs/models/prompt-caching-across-providers) — la fonctionnalité qui réduit bien la facture, et les cinq pièges quand une charge en cache change de fournisseur
- [Les API multi-agents natives](/docs/models/native-multi-agent-apis) — la couche suivante, où les fournisseurs ont aussi cessé de s'accorder sur ce qu'est une « session »

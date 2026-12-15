# Veille sur les dépréciations et migrations

> Source: https://derob98.github.io/ailmanac/fr/docs/whats-new/deprecations · AILmanac (CC BY 4.0) · last verified 2026-11-30

Modèles retirés, indicateurs renommés et changements cassants, avec notes de migration.

<LevelBadge level="intermediate" />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/about-claude/model-deprecations">
Les calendriers de dépréciation et les détails de migration viennent d'Anthropic et évoluent : confirmez toujours les dates et les remplaçants dans la documentation officielle avant de migrer.
</VerifyNote>

Les modèles sont retirés, les paramètres renommés, les comportements changent. Cette page suit les **changements cassants** pour que les mises à jour ne vous prennent pas au dépourvu. Si vous développez sur l'API, parcourez-la de temps en temps.

## Pourquoi c'est important

Un identifiant de modèle épinglé sera un jour **déprécié**, puis **supprimé**. Le code qui l'écrit en dur casse. Un peu d'hygiène évite les mauvaises surprises à 2 h du matin.

## Règles de survie

- **Lisez les identifiants de modèle depuis la configuration**, ne dispersez jamais de valeurs littérales dans le code : migrer devient alors un changement d'une ligne.
- **Surveillez les annonces** pour les dates de dépréciation et les remplaçants recommandés.
- **Relancez vos [évaluations](/docs/foundations/evals)** quand vous changez de modèle : le comportement peut évoluer même avec un modèle « plus récent et meilleur ».
- **Testez avant l'échéance**, pas après le retrait.

## Types de changement courants

| Changement | Exemple | Que faire |
|---|---|---|
| Modèle retiré | Un ancien identifiant de modèle cesse de fonctionner | Passer au successeur recommandé ; refaire les évaluations |
| Paramètre remplacé | Un réglage de raisonnement/budget remplacé par `effort` | Mettre à jour les appels ; voir [Thinking et Effort](/docs/api/thinking-and-effort) |
| Changement de valeur par défaut | Un nouveau modèle/comportement par défaut | Épingler volontairement ; vérifier que vos prompts fonctionnent toujours |
| Mise à jour de point d'accès/SDK | Nouvelle version majeure du SDK | Lire le guide de migration ; mettre à jour délibérément |

## Veille actuelle

Le calendrier de référence se trouve sur la [page officielle des dépréciations de modèles](https://platform.claude.com/docs/en/about-claude/model-deprecations) : confirmez-y les dates avant de migrer. Anthropic prévient au moins 60 jours avant de retirer un modèle publié publiquement.

### Modèles dépréciés

Deux modèles Claude publiés publiquement ont une date de retrait au calendrier (vérifié le 30 novembre 2026) :

| Identifiant du modèle | Déprécié | Retiré | Remplaçant recommandé par Anthropic |
|---|---|---|---|
| `claude-sonnet-4-5-20250929` | 30 septembre 2026 | **30 novembre 2026** | `claude-sonnet-5-5` |
| `claude-opus-4-5-20251101` | 23 novembre 2026 | **22 janvier 2027** | `claude-opus-5-5` |

Deux détails faciles à manquer :

- **Les noms courts disparaissent aussi.** Les avis d'Anthropic précisent que chaque retrait inclut l'identifiant sans date du même modèle : `claude-sonnet-4-5` et `claude-opus-4-5` ne sont donc pas une échappatoire.
- **La date de Sonnet 4.5 est le 30 novembre 2026 lui-même.** Quand cette page a été vérifiée ce jour-là, le tableau d'état indiquait encore *Deprecated*. Considérez tout épinglage restant comme cassé, sans attendre que l'étiquette change. Ces dates concernent les plateformes exploitées par Anthropic ; [les plateformes gérées par des partenaires fixent les leurs](https://platform.claude.com/docs/en/about-claude/model-deprecations#overview).

Aucun des deux passages n'est un simple échange d'identifiant : les remplaçants rejettent plusieurs choses que les modèles 4.5 acceptaient. Suivez les guides officiels [Opus 4.5 → Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide#migrating-from-claude-opus-45) et [Sonnet 4.5 → Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide#migrating-from-sonnet-45).

Également déprécié : `claude-mythos-preview`, accessible sur invitation uniquement (déprécié le 9 juin 2026, date de retrait à annoncer) : passez au modèle actuel soumis à vérification, qui est `claude-mythos-5-2` depuis le 9 novembre 2026. (`claude-mythos-5` et `claude-mythos-5-1` sont tous deux encore Active, mais chacun a son propre guide de migration qui pointe plus haut dans la chaîne ; migrer deux fois serait donc du travail inutile.)

### Récemment remplacés : Fable 5.1 et Mythos 5.1

**Le 9 novembre 2026, `claude-fable-5-2` et `claude-mythos-5-2` sont sortis**, et les deux pages officielles décrivent désormais leurs prédécesseurs différemment. L'[aperçu des modèles](https://platform.claude.com/docs/en/models/overview) classe `claude-fable-5-1` parmi les **« Legacy models (still available) »** ; le [tableau d'état](https://platform.claude.com/docs/en/about-claude/model-deprecations#model-status) le liste toujours **Active**, sans dépréciation annoncée et avec un plancher de retrait au plus tôt le 1er septembre 2027. Les deux lectures sont cohérentes avec le vocabulaire d'Anthropic — *Legacy* signifie « ne reçoit plus de mises à jour et pourrait être déprécié à l'avenir », un cran avant *Deprecated* —, mais les pages ne disent pas la même chose : citez donc le tableau d'état quand une date compte.

Fait inhabituel, aucun argument de coût ne justifie d'attendre : **Fable 5.2 est moins cher que Fable 5.1** (8 $/40 $ contre 10 $/50 $), la première version intermédiaire d'un modèle phare de Claude où c'est le cas. Ce n'est pas non plus un simple échange d'identifiant : la vérification du préfixe des blocs de thinking, qui ne produisait une erreur que sur les comptes créés à partir du 31 août 2026 sous Fable 5.1, renvoie désormais un **400 sur tous les comptes**. Un harnais qui modifie l'historique de conversation peut donc fonctionner sans problème aujourd'hui et échouer juste après le changement. Voir [Claude Fable 5.2 : le guide de migration](/docs/models/fable-5-2-field-guide) pour les quatre changements cassants et l'ordre de migration.

`claude-haiku-4-5-20251001` est le prochain identifiant à surveiller, et le seul modèle encore **Active** **après** sa première date de retrait possible : ce plancher était le **15 octobre 2026**, et il est passé. Haiku 4.5 figure aussi parmi les **modèles legacy** de l'aperçu des modèles, avec un successeur direct dans `claude-haiku-5-5` (publié le 7 octobre 2026). Au 30 novembre 2026, le tableau d'état officiel le liste toujours **Active**, sans dépréciation annoncée ; les deux lectures ne s'opposent donc pas : dans le vocabulaire du cycle de vie d'Anthropic, « legacy » signifie *ne reçoit plus de mises à jour et peut être déprécié à l'avenir*, un cran avant « deprecated ». Une date « pas avant » qui arrive est un signal pour planifier, pas une panne : Anthropic s'engage à un préavis d'au moins 60 jours, et ce délai court à partir de l'envoi de l'avis, pas du passage de la date plancher. Les deux modèles 4.5 en sont les exemples : le plancher de Sonnet 4.5 était le 29 septembre 2026, l'avis est sorti le 30 septembre et le retrait a suivi deux mois plus tard ; l'avis d'Opus 4.5 est sorti le 23 novembre, un jour *avant* son plancher du 24 novembre, avec un retrait 60 jours après l'avis. Si vous épinglez cet identifiant, la migration mérite maintenant d'être planifiée plutôt que surveillée, et ce n'est pas un simple échange d'identifiant : voir [Claude Haiku 5.5 : le seuil de prix des 100K](/docs/models/haiku-5-5-the-100k-price-cliff) pour les cinq changements qui renvoient 400 et les six qui renvoient 200. Confirmez avec le [tableau d'état officiel des modèles](https://platform.claude.com/docs/en/about-claude/model-deprecations#model-status) avant de migrer.

### Récemment retirés

- `claude-opus-4-1-20250805` (Opus 4.1) a été **retiré le 5 août 2026** : passez à `claude-opus-4-8` (ou directement à `claude-opus-5`).
- `claude-opus-4-20250514` (Opus 4) et `claude-sonnet-4-20250514` (Sonnet 4) ont été **retirés le 15 juin 2026** : les remplaçants indiqués par Anthropic sont désormais `claude-opus-4-8` et `claude-sonnet-5-5` respectivement. La colonne des remplaçants de la page officielle est mise à jour à chaque nouveau modèle ; relisez-la donc plutôt que de vous fier à un remplaçant noté il y a des mois.

Les appels à un identifiant retiré renvoient maintenant une erreur d'API. Si votre code en épingle encore un, c'est la première chose à corriger.

### Dépréciations de paramètres

Les paramètres d'échantillonnage `temperature`, `top_p` et `top_k` sont en voie de disparition, et **il existe maintenant deux règles différentes selon la version d'API que vous envoyez.**

- **Avec `anthropic-version: 2023-06-01`** (ce qu'envoie toute version majeure de SDK publiée avant le 21 octobre 2026) : sur les **modèles de la génération Claude 4.7 et ultérieurs** — Opus 4.7, Opus 4.8, Opus 5, Opus 5.5, Sonnet 5, Sonnet 5.5, Haiku 5.5, Fable 5, Fable 5.1, Fable 5.2, Mythos 5, Mythos 5.1, Mythos 5.2 — **et sur Claude Mythos Preview**, définir l'un d'eux à une valeur **non par défaut** renvoie une **erreur 400**. Les valeurs par défaut sont acceptées, et les modèles plus anciens acceptent encore les valeurs non par défaut. Regardez les numéros de version plutôt que les noms : **Haiku 5.5 rejette** les valeurs d'échantillonnage non par défaut, alors que le plus ancien **Haiku 4.5 les accepte encore**, comme Opus 4.6 et Sonnet 4.6.
- **Avec `anthropic-version: 2026-10-21`** : les trois paramètres sont **supprimés**. En envoyer un renvoie un **400 sur tous les modèles, même à la valeur par défaut du paramètre**. Les dernières versions majeures des SDK et la CLI `ant` les ont retirés de leurs types de requête et de leurs options.

Dans les deux cas, la solution est la même : omettez les trois et orientez le comportement avec le [prompting](/docs/prompting/prompting-claude) et [Thinking et Effort](/docs/api/thinking-and-effort). Le seul cas sans remplacement est une température *volontairement abaissée* sur un modèle plus ancien qui la prend encore en compte : les options documentées par Anthropic sont d'arrêter d'envoyer le paramètre ou de laisser cette requête sur `2023-06-01`. Le détail complet de la version que vous utilisez et de ce qui change avec elle : [API Version 2026-10-21](/docs/api/api-version-2026-10-21).

Confirmez toujours vos identifiants de modèle avec le tableau [Modèles et tarifs actuels](/docs/whats-new/models-and-pricing) ; si vous utilisez un identifiant plus ancien, prévoyez une migration.

## Suite

- [Erreurs, limites de débit et fiabilité](/docs/api/errors-and-rate-limits)
- [Modèles et tarifs actuels](/docs/whats-new/models-and-pricing)
- [Évaluer la qualité de l'IA (Evals)](/docs/foundations/evals)

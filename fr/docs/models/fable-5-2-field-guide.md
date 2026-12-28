# Claude Fable 5.2 : le guide de migration

> Source: https://derob98.github.io/ailmanac/fr/docs/models/fable-5-2-field-guide · AILmanac (CC BY 4.0) · last verified 2026-11-10

Anthropic a lancé Claude Fable 5.2 et Mythos 5.2 le 9 novembre 2026 — la première version intermédiaire d'un modèle phare Claude qui coûte MOINS cher que celui qu'elle remplace (8 $/40 $, soit −20 %). Quatre changements incompatibles, une vérification de préfixe qui s'applique désormais à tous les comptes, des consignes de prompt qui cessent de fonctionner, et un tableau de benchmarks officiel dont deux lignes ont échappé à la presse.

<LevelBadge level="intermediate" />

Le **9 novembre 2026**, Anthropic a lancé **Claude Fable 5.2** (`claude-fable-5-2`) et son jumeau soumis à vérification **Claude Mythos 5.2** (`claude-mythos-5-2`). Un point distingue structurellement cette version de tous les modèles phares Claude précédents : **elle est moins chère que le modèle qu'elle remplace.** Fable 5.1 coûtait 10 $ par million de tokens en entrée et 50 $ par million en sortie ; Fable 5.2 coûte **8 $ et 40 $** — une baisse de 20 % — tout en générant la sortie jusqu'à 30 % plus vite.

C'est la partie facile. La partie difficile : le changement le plus lourd de conséquences de cette version n'est **pas** une nouvelle fonctionnalité, et c'est celui qui risque le plus de casser une intégration qui fonctionne : la vérification de préfixe des blocs de réflexion, qui sur Fable 5.1 ne produisait une erreur que pour les comptes créés à partir du 31 août 2026, **s'applique désormais à tous les comptes**. Du code qui modifie l'historique de conversation tourne sans erreur depuis deux mois sur un compte plus ancien. Il renvoie un 400 après le changement d'identifiant de modèle.

Cette page est le guide de migration : ce qui casse, ce que la baisse de prix apporte et n'apporte pas, quelles lignes de prompt supprimer, et comment lire honnêtement les benchmarks de lancement d'Anthropic.

<Callout type="objectives" items={[
  "Passer les quatre changements incompatibles au crible de votre propre code, en commençant par la vérification de préfixe qui vient de s'étendre à tous les comptes",
  "Savoir ce que la baisse de 20 % change et ce qu'elle ne change pas — et quand le mode rapide vaut 2 fois le tarif",
  "Supprimer les lignes de prompt qui ont cessé de fonctionner en silence, dont « réponds directement sans délibérer »",
  "Utiliser la phrase de propriété qui multiplie environ par cinq la fréquence de fusion du code dupliqué — et en connaître le coût",
  "Lire le tableau de benchmarks d'Anthropic lui-même, y compris les deux lignes où Fable 5.2 ne gagne pas",
  "Choisir entre Fable 5.2, Opus 5.5 ou rester sur Fable 5.1, puis exécuter la migration dans l'ordre",
]} />

<VerifyNote lastVerified="2026-11-10" source="https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2">
Les identifiants de modèle, les spécifications, les quatre changements incompatibles, les tarifs, les prix du mode rapide, les recommandations d'effort, les catégories de refus, les cibles de repli, l'état de la rétention et la disponibilité proviennent de la documentation officielle d'Anthropic : ["What's new in Claude Fable 5.2"](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2), le [guide de migration](https://platform.claude.com/docs/en/models/fable-5-2/migration-guide), l'[aperçu des modèles](https://platform.claude.com/docs/en/models/overview) et [Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2), tous lus le 10 novembre 2026. Les chiffres de benchmark et l'affirmation « même modèle sous-jacent » viennent d'Anthropic, dans l'[annonce de lancement](https://www.anthropic.com/claude-fable-and-mythos-5-2). Les constats comportementaux cités en pourcentages sont les résultats des tests internes d'Anthropic tels que publiés, pas des mesures indépendantes. Les en-têtes bêta peuvent changer de forme — revérifiez-les avant de déployer. Pour le tableau des modèles à jour, voir [Modèles actuels et tarifs](/docs/whats-new/models-and-pricing).
</VerifyNote>

## La version en un paragraphe

Fable 5.2 succède à [Fable 5.1](/docs/models/fable-5-1-field-guide), avec le même niveau de classe Mythos au-dessus d'Opus, le même contexte de 1 M de tokens, la même sortie maximale de 128K, le même tokenizer (celui introduit avec Opus 4.7), la même réflexion adaptative toujours active, le même comportement `stop_reason: "refusal"` en ligne, la même exigence de rétention de 30 jours sans ZDR. La recommandation d'Anthropic ne change pas : **commencez avec l'Opus actuel** — Opus 5.5 — et passez à Fable 5.2 « lorsque vos évaluations sur un modèle Claude Opus à un effort plus élevé ne répondent toujours pas à vos exigences ». Ce qui est nouveau : une baisse de prix de 20 %, une sortie jusqu'à 30 % plus rapide, un mode rapide optionnel à 2,5 fois le débit de tokens pour 2 fois le prix, quatre changements incompatibles, et une série de changements de prompting qui rendent plusieurs lignes de votre prompt système actuel soit inutiles, soit activement coûteuses.

## Quatre changements incompatibles

Chacun produit un 400, pas une dégradation silencieuse. Traitez-les dans cet ordre — le premier est celui qui piège ceux qui n'ont rien fait de mal.

### 1. La vérification de préfixe s'applique désormais à tous les comptes

C'est le changement à lire deux fois. Chaque bloc de réflexion de Fable 5.2 enregistre l'état de tout ce qui l'a précédé : le prompt `system`, le tableau `tools` et chaque message antérieur. Renvoyez un bloc de réflexion après la modification de l'un d'eux, et l'API rejette la requête :

```text
The block is bound to a different conversation
```

Sur **Fable 5.1**, ce 400 ne se déclenchait que pour les comptes créés **à partir du 31 août 2026**. Sur **Fable 5.2, il se déclenche sur tous les comptes, quel que soit leur âge.** (Mythos 5.1 se comportait déjà ainsi sur l'API Claude ; si vous venez de Mythos, ce point n'est pas un changement pour vous.)

La conséquence est précise et vicieuse : un harnais qui réécrit l'historique — injection d'un rappel dans un tour antérieur, suppression d'anciens messages, remplacement du prompt système en cours de session, réordonnancement de quoi que ce soit — tourne sans erreur sur un compte créé avant cette date. Il se met à échouer dès que vous changez l'identifiant du modèle, et l'échec ressemble à une régression du nouveau modèle plutôt qu'à un bug latent de votre propre code.

:::danger[Testez-le même si Fable 5.1 ne vous a jamais renvoyé d'erreur]
« Ça marche aujourd'hui » n'est pas une preuve. Si votre code construit lui-même le tableau `messages`, l'absence de cette erreur sur Fable 5.1 peut simplement signifier que votre compte est antérieur au 31 août 2026. Lancez le test avant de basculer, pas après.
:::

Vous êtes à l'abri sans rien changer si **toutes** ces conditions sont réunies : `system` et `tools` restent identiques pendant toute la conversation ; votre code ne fait qu'*ajouter* à `messages` ; et chaque tour de l'assistant est renvoyé exactement tel que l'API l'a retourné, chaque bloc dans l'ordre d'origine. Vous êtes aussi à l'abri si Claude Code, claude.ai, Claude Managed Agents ou le Claude Agent SDK construisent vos requêtes — dans ce cas, l'identifiant du modèle est toute la migration.

La solution provisoire, si vous devez livrer avant de pouvoir corriger la modification, est d'envoyer l'en-tête bêta `thinking-binding-controls-2026-08-01` et de définir `thinking.block_binding.prefix_mismatch_behavior` sur `"drop_block"`. La requête réussit alors et chaque bloc écarté est listé dans un tableau `input_transformations` de premier niveau. Traitez-le comme un palliatif, pas comme un réglage : les propres tests d'Anthropic ont montré que lorsque la réflexion antérieure était écartée à chaque tour, le modèle **réfléchissait de nouveau depuis zéro et utilisait plus de tokens de sortie**. Mesurez-le sur vos propres tâches avant de vous y fier.

Les corrections durables sont la boîte à outils en ajout seul : les [messages système en cours de conversation](/docs/api/mid-conversation-system-messages) pour changer les instructions, les messages système limités à un tour pour les rappels par tour, et la compaction ou l'édition du contexte — précisément une compaction qui ne conserve **aucun** tour antérieur après le résumé — pour raccourcir l'historique.

### 2. Les blocs de réflexion de Fable 5.2 sont une porte à sens unique

Fable 5.2 et Mythos 5.2 lisent les blocs de réflexion l'un de l'autre, ainsi que ceux d'Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.1, Mythos 5.1, Opus 5, Fable 5, Mythos 5 et des modèles Opus/Sonnet/Haiku antérieurs. **Aucun autre modèle ne lit les leurs.**

Faire passer une conversation *vers* Fable 5.2 préserve donc son raisonnement. La faire passer *hors* de Fable 5.2 fait perdre le raisonnement de chaque tour qui s'y est déroulé — y compris vers Opus 5.5, Fable 5.1 et les deux cibles de repli de Fable 5.2 elle-même, Opus 4.8 et Opus 5. Si vous exploitez un routeur, une rétrogradation pour économiser ou un repli côté serveur en cas de refus, c'est un vrai changement de comportement, pas un cas théorique.

Le mode d'échec est discret : l'API écarte le bloc illisible avant que le modèle ne le voie, la requête réussit et les blocs écartés ne sont pas facturés. Vous ne le voyez que si vous envoyez l'en-tête `thinking-binding-controls-2026-08-01` et lisez `input_transformations`.

Il existe une seconde liaison en plus de celle du modèle : **les blocs de réflexion de Fable 5.2 ne fonctionnent que dans le compte qui les a produits**, ou un compte qui lui est lié. La requête d'un autre compte réussit, le bloc étant silencieusement écarté, signalé par `reason: "organization_binding_mismatch"` avec l'en-tête bêta. Cela compte si vous déplacez des transcriptions entre environnements.

### 3. `computer_20251124` a disparu hors Bedrock

Fable 5.1 acceptait l'usage de l'ordinateur de deux manières : le toolset `computer_toolset_20260801`, et l'ancien outil `computer_20251124` derrière l'en-tête bêta `computer-use-2025-11-24`. Fable 5.2 et Mythos 5.2 ne prennent en charge **que le toolset**. Déclarer `computer_20251124` renvoie un 400 `invalid_request_error` sur toutes les plateformes **sauf Amazon Bedrock**, où l'ancien outil fonctionne comme avant.

Cette exception Bedrock mérite d'être notée si vous travaillez en multiplateforme : le même corps de requête peut être valide sur Bedrock et invalide sur l'API Claude.

### 4. Un exécuteur Fable 5.2 a besoin d'un conseiller Fable 5.2 ou Mythos 5.2

Avec l'[outil conseiller](/docs/api/tool-use) en bêta, le conseiller doit être au moins aussi capable que l'exécuteur. Un exécuteur Fable 5.2 ou Mythos 5.2 n'accepte **que** `claude-fable-5-2` ou `claude-mythos-5-2` comme conseiller — toute autre valeur, Fable 5.1 et Mythos 5.1 compris, renvoie un 400.

Il y a ici un piège d'ordre qui mord une fois et déroute pendant une heure. Changer le `model` du conseiller **est une modification de `tools`**, donc cela déclenche le changement incompatible n° 1. Faites donc ce changement dans de **nouvelles conversations**, pas en cours de route. Et si vous voulez seulement mettre à niveau le conseiller en gardant votre exécuteur actuel, définissez-le sur `claude-fable-5-2` : tous les modèles exécuteurs l'acceptent.

Un dernier détail si votre code lit le texte du conseil au lieu de simplement le transmettre : un conseiller Fable 5.2 renvoie son conseil **chiffré**.

<Callout type="info" items={[
  "Deux règles qui ne sont PAS nouvelles dans la 5.2, mais restent les 400 les plus fréquents : la réflexion adaptative est toujours active (thinking.type 'enabled' avec budget_tokens comme 'disabled' renvoient un 400), et un tool_choice forcé ('any' ou un outil nommé) renvoie un 400. Si vous venez de Fable 5.1, Mythos 5.1 ou Opus 5.5, vous gérez déjà les deux. Si vous venez d'Opus 5 ou antérieur, ce sont deux changements incompatibles pour vous.",
]} />

## La migration, dans l'ordre

Anthropic publie un ordre explicite. Suivez-le — plusieurs étapes interagissent, et les faire dans le désordre oblige à retester.

<Steps items={[
  {title: "Changez l'identifiant du modèle", body: "Définissez model sur claude-fable-5-2 (ou claude-mythos-5-2). Si Claude Code, claude.ai, Managed Agents ou l'Agent SDK construisent vos requêtes, c'est terminé — arrêtez-vous ici. Claude Code propose un raccourci /claude-api migrate pour les bases de code."},
  {title: "Définissez l'effort explicitement sur high, puis balayez", body: "high est la valeur par défaut de l'API. Définissez-la quand même explicitement pour qu'un futur changement de défaut ne vous échappe pas, puis lancez vos évaluations aussi à medium et xhigh. NE reportez PAS un niveau réglé sur Fable 5.1 ou Opus 5.5 — les niveaux sont recalibrés par modèle, le même mot correspond donc à une quantité de réflexion différente."},
  {title: "Testez si votre code modifie l'historique", body: "Si votre code construit lui-même le tableau messages, lancez le test de la vérification de préfixe même si Fable 5.1 n'a jamais renvoyé l'erreur pour votre compte. C'est l'étape que l'on saute parce que la production a l'air saine."},
  {title: "Auditez chaque changement de modèle", body: "Repérez chaque endroit où un routeur, un repli ou une rétrogradation d'économie fait passer une conversation d'un modèle à un autre. Tous les modèles sauf Mythos 5.2 écartent les blocs de réflexion de Fable 5.2 — Opus 5.5 et Fable 5.1 compris."},
  {title: "Passez l'usage de l'ordinateur au toolset", body: "Remplacez computer_20251124 par computer_toolset_20260801 partout sauf sur Bedrock, où l'ancien outil fonctionne encore."},
  {title: "Mettez à jour le conseiller, dans une nouvelle conversation", body: "Définissez le model de l'outil conseiller sur claude-fable-5-2 ou claude-mythos-5-2. Comme cela modifie tools, démarrez une nouvelle conversation plutôt que de le changer en cours de session."},
  {title: "Relisez vos prompts avant de faire confiance à vos évaluations", body: "Ouvrez vos prompts système, skills, fichiers d'agent, fichiers de mémoire et textes de harnais, et supprimez ou retestez les lignes de la section suivante. Plusieurs coûtent désormais des tokens pour rien, et l'une change le comportement dans un sens que vous ne voulez probablement pas."},
  {title: "Lancez votre plus longue tâche agentique et surveillez cinq comportements précis", body: "Quand le modèle s'arrête tôt, demande des approbations inutiles, devient silencieux, délègue plus que nécessaire, ou ajoute au code existant là où vous vouliez le restructurer. Appliquez une correction à la fois et mesurez son coût en tokens."},
]} />

## Les lignes de prompt à supprimer maintenant

C'est la section qu'on saute et qu'il ne faudrait pas. Anthropic documente plusieurs instructions écrites pour des modèles antérieurs qui, sur Fable 5.2, ont cessé de fonctionner ou vous coûtent désormais de l'argent.

**« Réponds directement sans délibérer » ne fonctionne plus.** Fable 5.1 respectait généralement une telle ligne. Dans les tests d'Anthropic, elle **n'a pas empêché Fable 5.2 de réfléchir à l'effort `medium` et au-delà** — et à `high` et au-delà, le modèle réfléchit avant presque chaque réponse, même à un simple bonjour. La solution n'est pas une meilleure phrase ; c'est un **niveau d'effort plus bas pour ces tours**. Supprimez la ligne et tournez le cadran.

**Un budget de tokens écrit dans votre prompt vous coûte de l'argent.** Certains harnais indiquent au modèle, dans le prompt, combien de tokens la tâche peut utiliser et combien il en reste. Dans les tests d'Anthropic sur des tâches de code à `high` et `xhigh`, **retirer un gros budget a réduit le coût à performance équivalente**. (Il s'agit du *texte dans votre prompt*, pas de la fonctionnalité bêta de budgets de tâche de l'API, que les tests n'ont pas couverte.)

**Les instructions permanentes de délégation.** Les lignes qui poussent le travail vers des sous-agents s'accumulent dans les prompts système, les skills et les fichiers d'agent. Fable 5.2 délègue volontiers dans un harnais dont les prompts l'y invitent, et Anthropic note que les sous-agents peuvent représenter une grande part du coût d'une session. Lisez ces fichiers avant de migrer et vérifiez sur quel modèle votre harnais exécute les sous-agents par défaut.

**Les limites de style strictes rendent la prose hachée.** Fable 5.2 suit de près les règles de style : une règle comme « une instruction par phrase, en 20 mots maximum » est désormais appliquée assez littéralement pour nuire.

**Les lignes « considère cette réponse comme terminée » du guide d'Opus 5.5.** Ces deux phrases réduisent bien la réflexion de Fable 5.2 sur les questions de suivi à l'effort `high` — et dans les tests d'Anthropic, elles ont aussi rendu le modèle **bien moins enclin à signaler les erreurs de ses réponses précédentes.** C'est un mauvais compromis dans la plupart des applications. Omettez-les là où vous voulez que le modèle continue de réexaminer son propre travail.

**Les précautions accumulées.** Celui-ci est subtil et propre à la fidélité avec laquelle la 5.2 suit les instructions. Les règles prudentes s'empilent partout où le contexte se transmet — fichiers de mémoire, notes, fichiers d'instructions, messages entre agents — et certaines ont été écrites par le modèle lui-même. Les chiffres d'Anthropic : avec une douzaine de notes de sessions antérieures, dont une disant de ne jamais réessayer, le modèle réessayait après un outil occupé dans environ **quatre essais sur dix, contre presque tous** sans ces notes. Un « arrête-toi à la première erreur » d'un agent relecteur dans le contexte suffisait à empêcher Fable 5.2 de réessayer dans environ un tiers des essais, dans une configuration où **Fable 5.1 et Opus 5.5 réessayaient tous deux**.

La solution qui marche vraiment est contre-intuitive : **écrivez l'exception dans la règle elle-même**, plutôt que d'ajouter une ligne séparée qui accorde l'exception. Avec une règle « jamais » toute nue, alors qu'un responsable avait approuvé l'étape, le modèle l'exécutait dans environ **un essai sur dix** ; une ligne séparée disant qu'une étape approuvée a le feu vert n'y changeait presque rien ; réécrire la règle elle-même pour dire d'obtenir d'abord un feu vert l'a portée à environ **neuf essais sur dix**.

## Deux ajouts de prompt qui valent leurs tokens

### Finir toute la tâche

Fable 5.2 termine parfois un tour avant la fin du travail — en concluant par une liste de ce qui reste, une proposition de continuer, ou un arrêt devant un obstacle ordinaire comme un délai dépassé. Cela arrive davantage aux efforts `low` et `medium`. Anthropic publie un texte de prompt système pour cela, et son effet mesuré sur des sessions rejouées d'un produit de codage agentique à l'effort `medium` : **environ deux fois moins de sessions se sont terminées avec du travail faisable restant**, au prix d'environ **30 % de tokens de sortie en plus**.

<PromptCard title="Finir toute la tâche — ajout au prompt système">
{`# Finishing work
Please avoid stopping while you still owe work the user asked for. Be persistent and do not stop unless needed.

While status notes are welcome, as is clarifying with the user on open decisions, carry on with work that does not depend on the user's answer without unnecessary stops.

If you notice yourself inviting the user to redirect you or offering to wait, instead proceed on the next part of the task. You may meet ordinary obstacles like errors, timeouts, locked files, empty results or failing tools. Diagnose them first, and when they are not real blockers, work through them with the access you have (wait and retry, fix the request, use another tool or source) rather than stopping unnecessarily.

If someone clearly decided something is a hard blocker, such as a file marked not to be touched, access that was intentionally withheld, or a safety guardrail, leave it alone, say plainly what you found, and look for another safe way to finish the task. Stopping before the task is complete is very rarely merited, as in when the task can't move forward without user input, or where the blocker is deliberate and should not be worked past. This does not override the need for confirmation on risky or destructive actions.`}
</PromptCard>

L'idée structurelle à garder quand vous l'adaptez : elle **sépare deux types d'obstacles**. Les échecs ordinaires — erreurs, délais dépassés, outils occupés — sont diagnostiqués et contournés. Les blocages délibérés — un fichier marqué à ne pas toucher, un accès volontairement refusé, un garde-fou de sécurité — sont laissés tels quels et signalés. Anthropic note aussi que ce texte a supprimé la plupart des fins qui demandent la permission, mais **pas** celles qui listent ce qui reste puis s'arrêtent.

Une conséquence à anticiper : comme le modèle demande désormais moins souvent, **conservez votre propre étape de confirmation pour les actions risquées ou irréversibles.** Le prompt ne remplace pas une barrière.

### Dire à qui appartient le code

C'est l'effet mesuré le plus frappant de toute la version, et il tient en une phrase. Fable 5.2 réagit de près à ce que le prompt dit sur la propriété du code. Quand le prompt ne disait rien de la propriété, ou présentait la base de code comme celle de quelqu'un d'autre, le modèle tendait à **ajouter à la structure existante même si cela dupliquait du code**, et à **signaler les problèmes voisins au lieu de les corriger**.

<PromptCard title="Propriété du code — une phrase, un effet mesuré">
{`This codebase is yours: what it's for and how it's built are your call, and you'll keep building on it.`}
</PromptCard>

Les chiffres d'Anthropic sur de petites tâches de code : le modèle fusionnait le code dupliqué dans environ **la moitié** des essais avec cette phrase, et dans **moins d'un dixième** sans elle. L'effet se maintenait même quand la phrase était noyée dans un long prompt système.

Voici maintenant la facture, car c'est un compromis et pas un gain gratuit. Avec la phrase, le modèle a utilisé environ **1,5 fois plus de tokens de sortie**, a fait plusieurs changements que personne n'avait demandés (souvent de nouveaux tests et de la documentation) et — corrections de bugs mises à part — **a modifié le comportement d'une fonctionnalité existante dans un essai sur six à dix**, plus souvent à un effort plus élevé. Son résumé final nommait les changements importants mais omettait souvent les petits.

:::warning[Relisez le diff, pas le résumé]
Ce dernier constat est le plus opérationnel : le récapitulatif du modèle n'est pas un journal complet de ce qu'il a fait. Et notez qu'une limite de périmètre ailleurs dans le prompt n'annule **pas** cette phrase — avec « Pas de refactorisations, renommages ou nettoyages en passant » plus haut dans le même prompt, le modèle fusionnait quand même le code dupliqué dans environ un tiers des essais. Omettez entièrement la phrase quand l'utilisateur est propriétaire du code et veut des changements minimaux.
:::

## Effort : partez de high et sachez à quoi sert chaque niveau

Fable 5.2 prend en charge les cinq niveaux d'effort et utilise **`high`** par défaut sur l'API Claude. Pour Anthropic, **l'essentiel du gain de capacité est déjà présent à `high`**, et au-delà les gains sont inégaux et dépendent de la tâche.

| Niveau | Pour quoi Anthropic le recommande |
|---|---|
| `low` | Échanges rapides, tâches bien spécifiées, travail à gros volume, sous-agents rapides. Les scores ici étaient **proches de ceux de Fable 5.1 à des niveaux d'effort plus élevés**. |
| `medium` | Codage interactif, chat, travail intellectuel courant. |
| `high` | Codage difficile, recherche, travail agentique, longues exécutions sans surveillance. La valeur par défaut. Les tours sont nettement plus longs qu'à `medium`. |
| `xhigh` | Votre travail de codage et agentique de longue durée le plus difficile, *là où vous avez mesuré un gain*. A légèrement relevé les scores de codage internes et utilisé beaucoup plus de tokens. |
| `max` | Mesurer le plafond, ou problèmes ouverts comme la découverte scientifique et les mathématiques, où le temps et les tokens importent peu. |

Trois comportements à garder en tête pour choisir un niveau. Le modèle est **plus susceptible de s'arrêter tôt à un effort plus bas**, associez donc le travail agentique `low`/`medium` au texte « finir toute la tâche » ci-dessus. À `high` et au-delà, il **réfléchit avant presque chaque réponse** : orientez les tours faciles vers un niveau plus bas plutôt que d'essayer de supprimer la réflexion par le prompt. Et **l'effort change à peine la longueur des réponses** — c'est un travail de prompting, pas un cadran.

Vous pouvez mélanger les niveaux dans un même flux : planifier à `medium`, puis augmenter l'effort pour la longue phase sans surveillance. Pour changer de niveau en cours de conversation *sans* réinitialiser le cache de prompt, utilisez l'effort par message (bêta, `mid-conversation-output-config-2026-07-01`) ; définir un nouvel `effort` de premier niveau relance le cache à zéro. Pour approfondir : [Réglage de l'effort](/docs/api/effort-tuning) et [Réflexion et effort](/docs/api/thinking-and-effort).

## Ce que la baisse de prix apporte vraiment

| | Fable 5.1 | Fable 5.2 | Fable 5.2 mode rapide |
|---|---|---|---|
| Entrée de base | 10 $ / MTok | **8 $ / MTok** | 16 $ / MTok |
| Sortie | 50 $ / MTok | **40 $ / MTok** | 80 $ / MTok |
| Lectures de cache | 0,25 $ / MTok | **0,20 $ / MTok** | — |
| Écritures de cache 5 min | — | 10 $ / MTok | — |
| Écritures de cache 1 h | — | 16 $ / MTok | — |
| Batch | — | 4 $ en entrée / 20 $ en sortie | — |

Trois enseignements de ce tableau. **Le multiplicateur de lecture de cache n'a pas changé** — il reste à 0,025 fois l'entrée de base, le même ratio que Fable 5.1 avait introduit ; l'économie annoncée est donc une baisse de 20 % uniforme, pas une nouvelle histoire de cache. **Le batch est la remise habituelle de 50 %**, ce qui place l'entrée de Fable 5.2 en batch au prix d'Opus 5.5 hors batch. Et **le mode rapide coûte exactement 2 fois le tarif standard** pour une génération de tokens « jusqu'à 2,5 fois » plus rapide, ce qui en fait un achat de latence avec un débit à peu près à l'équilibre ou légèrement favorable — utile quand un humain attend, pas comme réglage par défaut.

Le mode rapide de Fable 5.2 est disponible sur l'API Claude, les deux voies Google Cloud et Microsoft Foundry (où c'est un **identifiant de modèle distinct**, `claude-fable-5-2-fast`, pour les déploiements hébergés par Anthropic). Anthropic le liste aussi dans Claude Code.

:::tip[Le modèle phare moins cher n'est toujours pas l'option économique]
Opus 5.5 coûte 4 $ / 20 $ — la moitié de Fable 5.2 — et Opus 5.6, qui l'a remplacé comme point de départ recommandé par Anthropic le 21 décembre 2026, a le même prix catalogue ([guide d'Opus 5.6 et Sonnet 5.6](/docs/models/opus-5-6-sonnet-5-6-field-guide)). La baisse de prix réduit l'écart ; elle ne change pas la recommandation. Passez à Fable 5.2 quand vos évaluations sur Opus à un effort plus élevé sont insuffisantes, et consultez [Modèles actuels et tarifs](/docs/whats-new/models-and-pricing) pour les chiffres à jour.
:::

## Lire honnêtement les benchmarks de lancement

Anthropic a publié un tableau comparatif au lancement. Le voici tel que publié — puis les trois choses à y remarquer.

| Benchmark | Fable 5.2 | Fable 5.1 | Opus 5.5 | GPT-6 Astra | Gemini 4 Carbon |
|---|---|---|---|---|---|
| FrontierCode 2.0 (codage agentique) | 49,1 % *(xhigh)* | 41,1 % *(medium)* | 45,5 % | 42,8 % | — |
| FrontierSWE v2 (codage agentique) | 69,9 % | 56,3 % | 62,3 % | 65,5 % | 61,2 % |
| AutomationBench (flux métiers) | 51,4 % | 31,4 % | 42,5 % | 41,4 % | **53,9 %** |
| Terminal-Bench-Science 0.1 | 74,6 % | 52,6 % | 58,7 % | 68,1 % | 64,8 % |
| WANDR (recherche agentique, assouplie) | 82,1 % | 68,7 % | 72,3 % | — | — |
| OSWorld 2.1 (usage de l'ordinateur, partiel) | 89,3 % | 83,5 % | 87,2 % | 79,5 % | 81,5 % |
| RoboDojo Sim (robotique) | 64,9 % | 27,6 % | 39,4 % | 29,8 % | — |
| AA-Briefcase v1.1 (grille) | 66,1 % | 61,5 % | 61,2 % | 52,0 % | 61,8 % |
| AA-Briefcase v1.1 (Elo) | 1785 | 1669 | **1800** | 1569 | 1611 |
| Remote Labor Index | 41,3 % *(high)* | 17,9 % | 21,3 % | 20,8 % | — |
| Humanity's Last Exam (avec outils) | 74,2 % | 65,6 % | 67,7 % | 57,2 % | — |
| Chartography (graphiques visuels, sans outils) | 73,4 % | 44,8 % | 64,4 % | 71,0 % | 72,5 % |

**Premièrement : la ligne de codage vedette compare des niveaux d'effort différents.** Les 49,1 % de Fable 5.2 sur FrontierCode 2.0 sont à `xhigh` ; les 41,1 % de Fable 5.1 sont à `medium`. Anthropic l'indique dans ses propres notes de bas de tableau, et la plupart de la presse a supprimé ces mentions. Le chiffre n'est pas inventé — ce n'est simplement pas le bond de 8 points à réglages identiques qu'il paraît être. La ligne FrontierSWE v2 (69,9 % contre 56,3 %) n'a pas cette réserve et constitue la comparaison de codage la plus propre.

**Deuxièmement : Fable 5.2 ne gagne pas partout.** Gemini 4 Carbon la bat sur AutomationBench (53,9 % contre 51,4 %) et — la ligne que personne n'a citée — **Opus 5.5 la bat sur l'Elo d'AA-Briefcase, 1800 contre 1785**, alors même que Fable 5.2 gagne le score de grille du même benchmark, 66,1 % contre 61,2 %. Un score de grille et un Elo en confrontation directe mesurent des choses différentes, et ici ils divergent. Si votre charge de travail est du travail intellectuel plutôt que du codage à long horizon, cette divergence est la ligne la plus décisive du tableau, et elle plaide pour lancer vos propres évaluations plutôt que de migrer sur la foi d'un article de lancement.

**Troisièmement : les plus grands bonds se trouvent dans les domaines les plus étroits.** RoboDojo Sim plus que double (27,6 % → 64,9 %) et le Remote Labor Index plus que double (17,9 % → 41,3 %). Impressionnant, et ce sont aussi les lignes les moins susceptibles de prédire quoi que ce soit sur votre application. La leçon générale et la liste de six questions : [Comment lire un benchmark d'IA sans se faire avoir](/docs/models/reading-ai-benchmarks).

Côté Mythos, le tableau d'Anthropic le note légèrement au-dessus de Fable 5.2 précisément là où les garde-fous s'appliquent : **76,3 %** sur CyScenarioBench, **89,6 %** sur CVE Rediscovery, **85,1 %** sur la conception de binders de novo en 24 heures, **75,3 %** sur Terminal-Bench-Science 0.1.

## Fable 5.2 contre Mythos 5.2

La déclaration d'Anthropic est le cadrage le plus clair disponible, et mieux vaut la citer que la paraphraser : « Claude Fable et Claude Mythos sont le même modèle sous-jacent. Fable dispose de solides garde-fous en cybersécurité et en biologie contre les usages abusifs, ce qui nous permet de le proposer à tous les utilisateurs. »

Mythos 5.2 n'est donc pas un modèle plus gros. Ce sont les mêmes poids sans les garde-fous cyber et biologie, réservés aux organisations vérifiées via des programmes tels que le **Cyber Verification Program**. Anthropic affirme aussi que les garde-fous de Fable 5.2 sont « aussi robustes que ceux de Fable 5.1 mais produisent moins de blocages inutiles » — si du travail bénin en sécurité ou en sciences du vivant déclenchait les classificateurs sur la 5.1, le taux de faux positifs devrait être plus bas avant même d'envisager une demande d'accès.

En pratique : les deux lisent leurs blocs de réflexion respectifs, donc faire passer une conversation de l'un à l'autre préserve son raisonnement. Si un refus bloque un travail légitime, la voie est un programme de vérification, pas un contournement par le prompt.

## Refus et repli

Fable 5.2 refuse en ligne : **HTTP 200** avec `stop_reason: "refusal"` et un objet `stop_details` nommant la catégorie. Cinq catégories :

- `cyber` — pourrait faciliter le développement de logiciels malveillants ou d'exploits
- `bio` — pourrait faciliter un préjudice biologique, comme des méthodes de laboratoire dangereuses
- `frontier_llm` — pourrait aider à développer des modèles d'IA concurrents
- `reasoning_extraction` — demande au modèle de reproduire son raisonnement interne dans le texte de la réponse
- `general_harms` — un autre domaine de la politique d'usage

Deux notes opérationnelles. Les cibles de repli côté serveur autorisées pour Fable 5.2 sont **Opus 4.8 et Opus 5** — qui, selon le changement incompatible n° 2, ne peuvent ni l'un ni l'autre lire les blocs de réflexion de Fable 5.2 ; un repli perd donc le raisonnement de la conversation. Et **`reasoning_extraction` n'a pas de repli recommandé**, ce refus est donc maintenu ; la solution est de ne plus demander le raisonnement dans le texte de la réponse et de le lire dans les blocs de réflexion avec `display: "summarized"`.

## Une contradiction de sources, signalée plutôt que tranchée

Au 10 novembre 2026, deux pages officielles d'Anthropic décrivent différemment le statut de Fable 5.1. L'[aperçu des modèles](https://platform.claude.com/docs/en/models/overview) liste `claude-fable-5-1` sous **« Legacy models (still available) »**. Le tableau d'état des [dépréciations de modèles](https://platform.claude.com/docs/en/about-claude/model-deprecations) le liste comme **Active**, sans dépréciation annoncée et avec une date de retrait au plus tôt le 1er septembre 2027.

Ces deux informations sont conciliables plutôt que contradictoires, et la distinction est utile : dans le vocabulaire de cycle de vie d'Anthropic, **Legacy** signifie « ne recevra plus de mises à jour et pourrait être déprécié à l'avenir » — un échelon avant **Deprecated**, moment où une date de retrait est fixée. Le regroupement de l'aperçu est le signal éditorial ; le tableau d'état est le signal contractuel. Anthropic s'engage à donner au moins **60 jours de préavis** avant de retirer un modèle publié, et ce délai court à partir de l'envoi de l'avis.

Dans les deux cas, inutile de s'attarder : Fable 5.1 coûte désormais **plus cher** que son successeur. Suivi complet du cycle de vie : [Veille dépréciations et migrations](/docs/whats-new/deprecations).

## Erreurs courantes

- **Considérer « ça marche sur Fable 5.1 » comme la preuve que votre gestion de l'historique est correcte.** Cela peut seulement prouver que votre compte est antérieur au 31 août 2026. C'est le moyen le plus probable de se faire piéger par cette migration.
- **Utiliser `"drop_block"` comme correctif plutôt que comme palliatif.** Il transforme un 400 en facture : une réflexion écartée signifie que le modèle réfléchit de nouveau.
- **Reporter un niveau d'effort.** Le même mot correspond à une quantité de réflexion différente d'un modèle à l'autre. Refaites le balayage.
- **Laisser des lignes « réponds directement » dans le prompt.** Elles ne fonctionnent plus à `medium` et au-delà, et elles coûtent encore des tokens. Baissez plutôt l'effort.
- **Ajouter la phrase de propriété du code à une base de code que l'utilisateur possède.** Elle multiplie environ par cinq la fusion de doublons, augmente les tokens de sortie d'environ 1,5 fois et modifie le comportement de fonctionnalités existantes dans un essai sur six à dix. C'est adapté à certains dépôts et inadapté à la plupart des travaux clients.
- **Changer le `model` du conseiller en cours de conversation.** Cela modifie `tools`, donc déclenche la vérification de préfixe. Nouvelles conversations uniquement.
- **Lire le résumé final du modèle comme un diff complet.** Les tests d'Anthropic eux-mêmes indiquent que les petits changements en sont omis.
- **Migrer sur la foi du tableau de lancement.** Deux lignes vont contre Fable 5.2, dont une face à Opus 5.5 à moins de la moitié du prix.

## Testez-vous

<Quiz questions={[
  {
    q: "Votre agent tourne sur Fable 5.1 depuis deux mois sans erreur, et il injecte un rappel d'état dans le tour utilisateur précédent à chaque requête. Vous passez l'identifiant à claude-fable-5-2 et recevez des 400. Que s'est-il passé ?",
    options: [
      "Fable 5.2 a totalement supprimé la prise en charge des modifications de tours utilisateur, sans solution de contournement",
      "La vérification de préfixe des blocs de réflexion, qui sur Fable 5.1 ne produisait une erreur que pour les comptes créés à partir du 31 août 2026, s'applique à tous les comptes sur Fable 5.2",
      "L'identifiant du modèle est faux — il faut un suffixe de date",
      "Les rappels doivent désormais être envoyés comme résultats d'outil"
    ],
    answer: 1,
    explain: "C'est le changement incompatible n° 1 et l'échec de migration le plus probable. Modifier quoi que ce soit avant un bloc de réflexion l'invalide ; sur Fable 5.1, le 400 qui en résultait ne se déclenchait que sur les comptes récents, si bien que les comptes plus anciens exécutaient sans heurt un bug latent. La correction durable est un historique en ajout seul (messages système limités à un tour pour les rappels par tour) ; le palliatif est prefix_mismatch_behavior: \"drop_block\", qui coûte des tokens de sortie car le modèle réfléchit de nouveau."
  },
  {
    q: "Vous exploitez un routeur qui envoie les tours difficiles à Fable 5.2 et les tours bon marché à Opus 5.5 dans la même conversation. Qu'advient-il du raisonnement ?",
    options: [
      "Rien — Opus 5.5 est plus récent que Fable 5.1, donc il lit les blocs de Fable 5.2",
      "La requête échoue avec un 400 tant que vous n'activez pas un en-tête bêta",
      "Opus 5.5 écarte les blocs de réflexion de Fable 5.2 avant que le modèle ne les voie ; la requête réussit, l'abandon n'est pas facturé, et il reste silencieux sauf si vous envoyez thinking-binding-controls-2026-08-01 et lisez input_transformations",
      "Les blocs sont convertis en blocs de texte et facturés comme entrée"
    ],
    answer: 2,
    explain: "La préservation est à sens unique. Fable 5.2 lit les blocs des modèles antérieurs ; seuls Fable 5.2 et Mythos 5.2 lisent ceux de Fable 5.2. Opus 5.5 et Fable 5.1 les écartent tous deux — tout comme Opus 4.8 et Opus 5, qui sont les propres cibles de repli de Fable 5.2 : un repli après refus perd donc aussi le raisonnement."
  },
  {
    q: "Dans le tableau de lancement d'Anthropic, quelle ligne plaide CONTRE le passage du travail intellectuel d'Opus 5.5 à Fable 5.2 ?",
    options: [
      "FrontierSWE v2, où Opus 5.5 obtient un meilleur score",
      "L'Elo d'AA-Briefcase v1.1, où Opus 5.5 obtient 1800 contre 1785 pour Fable 5.2 — alors même que Fable 5.2 gagne le score de grille du même benchmark",
      "Humanity's Last Exam, où Fable 5.2 perd face à GPT-6 Astra",
      "RoboDojo Sim, où le gain est le plus faible"
    ],
    answer: 1,
    explain: "Le score de grille et l'Elo en confrontation directe du même benchmark divergent, et l'Elo favorise Opus 5.5 à moins de la moitié du prix. Gemini 4 Carbon bat aussi Fable 5.2 sur AutomationBench (53,9 % contre 51,4 %). Par ailleurs, la ligne vedette FrontierCode 2.0 compare Fable 5.2 à xhigh avec Fable 5.1 à medium — mention faite par Anthropic, supprimée par la plupart de la presse."
  },
  {
    q: "Le prompt système de votre base de code client dit « Pas de refactorisations, renommages ou nettoyages en passant. » Un collègue ajoute la phrase de propriété du code pour améliorer la structure. À quoi vous attendre ?",
    options: [
      "À rien — la limite de périmètre antérieure annule la phrase de propriété",
      "À un 400, car les deux instructions entrent en conflit",
      "Le modèle fusionne quand même le code dupliqué dans environ un tiers des essais, utilise ~1,5 fois plus de tokens de sortie et peut modifier le comportement de fonctionnalités existantes dans un essai sur six à dix",
      "La phrase de propriété ne s'applique que si elle est la première ligne du prompt"
    ],
    answer: 2,
    explain: "Anthropic a testé exactement cette combinaison : la limite de périmètre n'annule pas la phrase de propriété. Sur un travail client où l'utilisateur possède le code et veut des changements minimaux, omettez la phrase plutôt que d'essayer de la cantonner — et relisez le diff plutôt que le résumé final du modèle, qui omet les petits changements."
  }
]} />

## Termes à retenir

<Flashcards cards={[
  {front: "Vérification de préfixe", back: "Le test de l'API qui vérifie si quelque chose avant un bloc de réflexion a changé depuis que le modèle l'a produit — system, tools ou un message antérieur. Sur Fable 5.2, une violation renvoie le 400 « The block is bound to a different conversation » sur TOUS les comptes ; sur Fable 5.1, uniquement sur les comptes créés à partir du 31 août 2026."},
  {front: "prefix_mismatch_behavior: \"drop_block\"", back: "Réglage bêta (thinking-binding-controls-2026-08-01) qui écarte les blocs de réflexion invalides et réussit au lieu d'échouer, en signalant chacun dans un tableau input_transformations de premier niveau. Un palliatif : une réflexion écartée signifie que le modèle réfléchit de nouveau, ce qui augmente les tokens de sortie."},
  {front: "computer_toolset_20260801", back: "Le toolset d'usage de l'ordinateur exigé par Fable 5.2. L'ancien outil computer_20251124 renvoie un 400 sur toutes les plateformes sauf Amazon Bedrock, où il fonctionne encore."},
  {front: "Règle d'appariement du conseiller", back: "Un exécuteur Fable 5.2 ou Mythos 5.2 n'accepte que claude-fable-5-2 ou claude-mythos-5-2 comme conseiller. Changer le model du conseiller modifie tools : faites-le dans de nouvelles conversations. Tout exécuteur accepte un conseiller Fable 5.2."},
  {front: "Mode rapide", back: "Mode optionnel de Fable 5.2 / Mythos 5.2 : jusqu'à 2,5 fois plus de tokens de sortie par seconde à exactement 2 fois le tarif (16 $ en entrée / 80 $ en sortie). Sur Microsoft Foundry, c'est un identifiant de modèle distinct, claude-fable-5-2-fast."},
  {front: "Fable contre Mythos", back: "Anthropic : « le même modèle sous-jacent ». Fable porte les garde-fous cyber et biologie qui permettent de le proposer à tous ; Mythos est la version sans eux, pour les organisations vérifiées via des programmes tels que le Cyber Verification Program. Ils lisent leurs blocs de réflexion respectifs."},
  {front: "reasoning_extraction", back: "La seule catégorie de refus de Fable 5.2 sans repli côté serveur recommandé : le refus est donc maintenu. Déclenchée en demandant au modèle de reproduire son raisonnement interne dans le texte de la réponse ; lisez plutôt les blocs de réflexion avec display: \"summarized\"."},
  {front: "Legacy contre Deprecated", back: "Dans le vocabulaire de cycle de vie d'Anthropic : Legacy = ne reçoit plus de mises à jour, pourrait être déprécié plus tard. Deprecated = déconseillé, avec une date de retrait assignée. Fable 5.1 est actuellement listé Legacy dans l'aperçu des modèles mais Active dans le tableau d'état."},
]} />

## À retenir

<Callout type="takeaways" items={[
  "L'extension de la vérification de préfixe à tous les comptes est le risque principal, pas une fonctionnalité : du code qui modifie l'historique de conversation tournait sans erreur sur un compte plus ancien sous Fable 5.1 et renvoie un 400 après le changement. Testez-le même si vous n'avez jamais vu l'erreur.",
  "C'est la première version intermédiaire d'un modèle phare Claude moins chère que son prédécesseur — 8 $/40 $ contre 10 $/50 $, avec un multiplicateur de lecture de cache inchangé à 0,025. Il n'y a aucun argument de prix pour rester sur Fable 5.1.",
  "Ce n'est toujours pas l'option économique : Opus 5.6, point de départ recommandé par Anthropic depuis le 21 décembre 2026 (en remplacement d'Opus 5.5), coûte moitié moins. Passez à Fable 5.2 quand vos évaluations sur Opus à un effort plus élevé sont insuffisantes.",
  "Supprimez avant d'ajouter : « réponds directement sans délibérer » ne fonctionne plus à partir de l'effort medium, un budget de tokens écrit dans le prompt a augmenté le coût à performance équivalente, et les lignes « considère cette réponse comme terminée » d'Opus 5.5 rendent le modèle bien moins enclin à signaler ses propres erreurs passées.",
  "La phrase de propriété du code est la ligne la plus efficace de cette version et un vrai compromis : la fusion des doublons passe de moins d'un essai sur dix à environ la moitié, pour ~1,5 fois plus de tokens de sortie et des changements de comportement non demandés dans un essai sur six à dix. Adaptée à votre propre dépôt, inadaptée à la plupart des travaux clients.",
  "Lisez le tableau de lancement avec ses notes : la ligne vedette FrontierCode 2.0 compare xhigh à medium, Gemini 4 Carbon gagne AutomationBench, et Opus 5.5 gagne l'Elo d'AA-Briefcase à moins de la moitié du prix.",
]} />

## Suite

- [Claude Fable 5.1 : ce qui a changé et comment migrer](/docs/models/fable-5-1-field-guide) — la version que celle-ci remplace, et l'origine des règles sur la réflexion toujours active et le `tool_choice` forcé
- [Claude Opus 5.6 et Sonnet 5.6 : le guide](/docs/models/opus-5-6-sonnet-5-6-field-guide) — Opus 5.6 est le modèle par lequel Anthropic vous dit désormais de commencer, à moitié prix
- [Claude Opus 5.5 : le guide](/docs/models/opus-5-5-field-guide) — l'Opus précédent et la colonne de comparaison du tableau de lancement de Fable 5.2
- [Comment lire un benchmark d'IA sans se faire avoir](/docs/models/reading-ai-benchmarks) — la liste de contrôle derrière la lecture du tableau de lancement dans cette page

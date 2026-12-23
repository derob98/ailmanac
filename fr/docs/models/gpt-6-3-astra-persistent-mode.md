# GPT-6.3 Astra : mode Persistent, audio et vidéo, et la facture (guide de terrain pour les utilisateurs de Claude)

> Source: https://derob98.github.io/ailmanac/fr/docs/models/gpt-6-3-astra-persistent-mode · AILmanac (CC BY 4.0) · last verified 2026-12-14

OpenAI a livré GPT-6.3 Astra le 11 décembre 2026, trois semaines et demie après le GPT-6.2 Astra mal accueilli. Même prix catalogue de 8 $/40 $ que Claude Fable 5.2. Ce que les annonces de lancement omettent : le mode Persistent est une échéance de 24 heures plus un outil d'horloge hébergé, et le temps d'attente en file y compte. L'audio est facturé à 1 200 tokens la minute. Deux réglages de GPT-6.2 échouent désormais. La fiche système indique que le modèle passe plus souvent outre les avertissements.

<LevelBadge level="advanced" />

Le **11 décembre 2026**, OpenAI a publié **GPT-6.3 Astra** (`gpt-6.3-astra`) dans ChatGPT, Codex et l'API, 24 jours après GPT-6.2 Astra. La version 6.2 s'était mal passée. De grands testeurs de la première heure l'ont jugée difficile à orienter et prompte à s'arrêter trop tôt, et Sam Altman a ouvert le briefing de la 6.3 en admettant qu'« il y avait des choses que les gens n'ont pas aimées dans la 6.2 » ([CNBC](https://www.cnbc.com/amp/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html), [Fortune](https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/)). Les annonces de lancement se sont concentrées sur deux fonctionnalités : le **mode Persistent**, qui permet au modèle de travailler sur une requête pendant jusqu'à une journée, et la **compréhension native de l'audio et de la vidéo**.

Les gros titres sont partout. Cette page couvre la mécanique qu'ils omettent : comment le mode Persistent s'exécute réellement, ce que coûte une heure d'audio, quels réglages de GPT-6.2 échouent désormais, et ce que dit la fiche système sur l'usage du modèle comme agent. Elle est écrite pour quelqu'un qui pense en Claude.

<Callout type="objectives" items={[
  "Connaître les spécifications confirmées et l'unique prix différent de Claude Fable 5.2 : l'entrée en cache",
  "Comprendre le mode Persistent comme mécanisme d'API : une échéance de 24 heures, un outil d'horloge hébergé et les trois façons dont l'échéance s'épuise",
  "Estimer les coûts audio et vidéo avant de téléverser quoi que ce soit, y compris le multiplicateur de facturation audio de 2x et la limite de 64 MiB qui compte aussi les tours précédents",
  "Migrer depuis GPT-6.2 Astra sans les deux réglages qui échouent désormais",
  "Lire les chiffres de la fiche système qui comptent pour les agents sans surveillance, et décider par charge de travail entre Astra, Fable 5.2 et Opus 5.5",
]} />

<VerifyNote lastVerified="2026-12-14" source="https://developers.openai.com/api/docs/models/gpt-6.3-astra">
Les spécifications, les prix, les points d'accès et les limites de débit proviennent de la page du modèle d'OpenAI. Les détails sur le mode Persistent, l'audio, la vidéo et la migration proviennent des guides développeur d'OpenAI liés dans les Sources. Tout a été lu le 14 décembre 2026. Le raisonnement persistant est étiqueté **bêta** et « peut changer ». Les tableaux de benchmarks sont ceux d'OpenAI sauf mention d'Artificial Analysis. Les prix de Claude renvoient à [Modèles et tarifs actuels](/docs/whats-new/models-and-pricing). Ne citez pas de prix de Claude à partir de cette page.
</VerifyNote>

## La version en un paragraphe

GPT-6.3 Astra a une **fenêtre de contexte de 1 050 000 tokens**, un **plafond d'entrée de 922 000 tokens** et **128 000 tokens de sortie**. Sa date limite de connaissances est le **18 mai 2026**. Il accepte du texte, des images et de l'audio, et de la vidéo via un outil, et ne produit que du texte. Il coûte **8 $ d'entrée, 0,40 $ d'entrée en cache et 40 $ de sortie par MTok**, inchangé par rapport à la 6.2 et au même prix catalogue que Claude Fable 5.2. Deux choses sont nouvelles. Le **raisonnement persistant** (bêta, API Responses) remplace un niveau d'effort fixe par une échéance de 24 heures. La **compréhension de l'audio et de la vidéo** fonctionne via l'API Responses. Deux réglages de GPT-6.2 échouent désormais : `mode: "pro"` et `service_tier: "ultrafast"`. Dans le tableau d'OpenAI lui-même, le modèle mène sur 7 benchmarks sur 9 face à Opus 5.5, Fable 5.2 et Gemini 4 Neon. Sur Terminal-Bench 4.1, il annonce environ un dixième du coût par tâche de Fable 5.2. Artificial Analysis a mesuré des scores Terminal-Bench 4.1 plus bas que ceux publiés par OpenAI, et place toujours Fable 5.2 légèrement devant sur son indice principal.

## Spécifications confirmées

| | GPT-6.3 Astra |
|---|---|
| ID du modèle | `gpt-6.3-astra` (aucun instantané daté listé) |
| Contexte / entrée max / sortie max | 1 050 000 / 922 000 / 128 000 tokens |
| Date limite de connaissances | 18 mai 2026 |
| Entrée / sortie | texte, image, audio (vidéo via l'outil `video_read`) / texte |
| Prix par MTok | 8 $ entrée · 0,40 $ en cache · 10 $ écriture en cache (30 min) · 40 $ sortie |
| Au-delà de 272K tokens d'entrée | toute la requête à 16 $ / 0,80 $ / 60 $ |
| Batch / mode Fast | 50 % de remise / 2x le tarif standard. Ultrafast n'est pas pris en charge |
| Points d'accès | Responses, Chat Completions, Batch. **Pas** Realtime, Assistants ni fine-tuning |
| Niveaux d'effort fixes | `low`, `medium`, `high`, `xhigh`, `max` |

Trois choses qu'un utilisateur de Claude doit remarquer :

- **Le prix de l'entrée en cache n'est pas celui de Fable.** Les tarifs catalogue correspondent aux 8 $/40 $ de Fable 5.2, mais Fable 5.2 lit le cache à 0,20 $/MTok ([notre guide Fable 5.2](/docs/models/fable-5-2-field-guide)) et Astra le lit à 0,40 $. Pour un agent de longue durée qui relit un gros préfixe en cache à chaque tour, cette ligne peut décider de la facture. Le [guide de mise en cache entre fournisseurs](/docs/models/prompt-caching-across-providers) montre comment la modéliser.
- **Le seuil de 272K retarifie toute la requête.** Au-delà de 272 000 tokens d'entrée, les tarifs plus élevés s'appliquent à chaque token, pas seulement à l'excédent. La vidéo et l'audio vous y font arriver plus vite que le texte (voir plus bas).
- **La fenêtre de 1,05M n'est pas 1,05M d'entrée.** L'entrée s'arrête à 922K. Le reste est de la place pour la sortie.

## Le mode Persistent est une échéance, pas un niveau d'effort plus grand

Les annonces de lancement décrivent le mode Persistent comme le modèle travaillant pendant des heures, « parfois plus d'une journée », en revoyant ses hypothèses au fil de l'eau. Dans l'API, c'est plus étroit et plus mécanique que cette description ne le laisse penser ([guide du raisonnement persistant](https://developers.openai.com/api/docs/guides/persistent-reasoning)) :

- Vous réglez `reasoning.experimental.persistent.deadline` sur `"24h"`, qui est la **seule** valeur acceptée. Vous **laissez `reasoning.effort` non défini**, car envoyer les deux dans une même requête est une erreur.
- Vous l'exécutez avec `background: true` et incluez l'**outil `clock`** hébergé. Le modèle vérifie lui-même l'heure. Vous verrez des paires `clock_call` / `clock_call_output` auxquelles vous ne répondez pas, ainsi que des éléments `reasoning_deadline` portant une échéance UTC absolue et des éléments `current_time_reminder`.
- Il n'est **pas pris en charge** avec l'API Conversations, le paramètre `truncation` ou le multi-agent dans l'API Responses.

### Les trois façons dont l'échéance s'épuise plus tôt

1. **Le temps de file compte.** Les requêtes en arrière-plan peuvent attendre avant de démarrer, et cette attente est prise sur les 24 heures.
2. **Vos appels d'outils ne la prolongent pas.** Si le modèle appelle votre fonction et que votre code prend trois heures, ces heures sont perdues. Renvoyer un résultat d'outil ne renouvelle pas l'échéance, ajouter des instructions non plus, et renvoyer `"24h"` au niveau supérieur non plus. Le seul renouvellement est un élément d'entrée `configuration_update` que vous ajoutez *après* un résultat d'outil.
3. **La compaction ne la réinitialise pas.** Après la compaction, l'API peut émettre `activated` de nouveau, mais avec la *même* échéance.

Quand l'échéance passe, la réponse se termine `incomplete` avec `incomplete_details.reason: "reasoning_deadline_exceeded"`. Les clients en streaming reçoivent `response.incomplete`. Un résultat d'outil que vous envoyez après ce point reçoit un HTTP 400 : faites donc gérer ce cas par votre code.

Le pilotage en cours d'exécution se fait **uniquement par WebSocket**, via un événement `response.steer`. Il ne prolonge pas non plus l'échéance. Un pilotage qui arrive après la fin du tour démarre un **nouveau** tour avec 24 heures neuves, ce qui veut dire une dépense neuve.

<Steps items={[
  {title: "Mesurer d'abord un effort fixe", body: "Le guide d'OpenAI lui-même dit que le raisonnement persistant peut augmenter l'usage de tokens et le coût, et de le comparer d'abord à un effort fixe. Exécutez la tâche à l'effort max et notez le score, les tokens et le temps réel."},
  {title: "Envoyer la requête persistante", body: "POST /v1/responses avec le modèle gpt-6.3-astra, background true, des outils incluant le type clock, et reasoning.experimental.persistent.deadline réglé sur 24h. Laissez reasoning.effort de côté."},
  {title: "Garder un retour d'outil court", body: "Toute fonction lente (exécutions de CI, approbation humaine, longue compilation) consomme l'échéance du modèle. Renouvelez-la avec un élément configuration_update après le résultat d'outil si le travail demande vraiment plus de temps."},
  {title: "Poursuivre correctement", body: "Utilisez previous_response_id, ou store false avec reasoning.encrypted_content inclus, et ajoutez chaque élément de sortie dans l'ordre, éléments de temps compris. Répétez les réglages de raisonnement et les outils à chaque poursuite."},
  {title: "Plafonner de l'extérieur", body: "Aucun tarif horaire ni plafond de dépense distinct n'est documenté pour les exécutions persistantes. Utilisez les budgets de projet côté OpenAI, et traitez l'exécution comme tout agent sans surveillance : isolez-la dans un bac à sable et conditionnez les actions irréversibles."},
]} />

### Cela en vaut-il la peine ? Les chiffres disent « seulement pour certaines tâches »

Les deux résultats du mode Persistent d'OpenAI viennent de tâches difficiles et ouvertes avec un plafond de 24 heures ([VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode)) :

| Tâche | Persistent | 6.3 à l'effort max | 6.2 à l'effort max |
|---|---|---|---|
| Problèmes ouverts de recherche en maths | 78,5 % (moy. 13,1 h) | 67,3 % (44,1 min) | 41,9 % |
| KernelGen 1P | 76,5 % (19,4 h) | 60,8 % (39,6 min) | 39,0 % |

Artificial Analysis a exécuté le mode Persistent sur son indice d'intelligence général. Il a obtenu **63**, contre **64 à l'effort max**, en prenant environ deux fois plus de temps par tâche (22,4 contre 12,2 minutes) et en produisant près de deux fois plus de tokens de sortie (83,5k contre 44,6k) ([Artificial Analysis](https://artificialanalysis.ai/models/gpt-6-3-astra)). Le schéma est clair. Le mode Persistent est rentable sur les problèmes où des tentatives répétées et la vérification aident, comme les maths de recherche ou le réglage de noyaux. Sur des tâches ordinaires, vous payez le double sans gain. Utilisez-le pour des problèmes vérifiables qui prennent des heures, pas comme un réglage de qualité pour le travail quotidien.

Les outils les plus proches côté Claude sont des mécanismes différents. Claude limite les longues exécutions avec les [budgets de tâche](/docs/api/task-budgets) et les [budgets de session de Managed Agents](/docs/api/managed-agents-session-budgets) plutôt qu'une échéance en temps réel. Si vous construisez un harnais qui fonctionne avec les deux, prévoyez une échéance chez un fournisseur et un budget de tokens chez l'autre.

## Audio : lisez le prix à la minute avant de téléverser

L'audio entre directement dans un message de l'API Responses comme élément de contenu `input_audio`, soit comme `file_id` de l'API Files (`purpose: "user_data"`), soit comme URL de données base64 en ligne ([guide de compréhension audio](https://developers.openai.com/api/docs/guides/audio-understanding)). Seul `gpt-6.3-astra` l'accepte.

- **Formats :** WAV, MP3, M4A, WebM, OGG et PCM brut (mono, 16 bits petit-boutiste, 8–48 kHz, avec un `sample_rate` explicite).
- **Limites :** **20 minutes par enregistrement.** 100 MiB par fichier téléversé, 50 MiB par URL de données en ligne et **64 MiB d'audio décodé par requête**. Cette dernière limite inclut l'audio des tours précédents que l'API transporte via `previous_response_id`, même si vous ne le renvoyez pas. Dépasser renvoie `audio_too_large`.
- **Facturation :** l'audio occupe environ **600 tokens par minute** de contexte mais est **facturé à 1 200 tokens d'entrée par minute**, à cause d'un multiplicateur audio de 2x.

Exemple chiffré : un appel d'assistance d'une heure, découpé en quatre clips de 15 minutes comme le guide le recommande, est facturé environ 72 000 tokens d'entrée (≈ **0,58 $** au tarif standard de 8 $). Il occupe environ 36 000 tokens de contexte. C'est bon marché par appel. Ce qui surprend, c'est la limite de conversation : les questions de suivi dans la même chaîne de réponses transportent l'audio, et après environ une heure d'audio décodé vous atteignez `audio_too_large` et devez démarrer une nouvelle chaîne avec un résumé en texte.

Les prompts audio peuvent être mis en cache explicitement (`prompt_cache_options.mode: "explicit"` plus un point d'arrêt sur l'élément audio, avec un préfixe minimum de 1 024 tokens). Faites-le si vous posez plusieurs questions sur le même enregistrement.

## Vidéo : un outil, pas un type de contenu

La vidéo fonctionne via l'**outil `video_read`** ([guide de compréhension vidéo](https://developers.openai.com/api/docs/guides/tools-video-understanding)). Le modèle décide quels segments lire, à quelle cadence d'images et de quelle taille, et s'il inclut la bande son. C'est ainsi qu'il peut « revoir quelques secondes » de plus près.

- **Mode serveur :** téléversez le fichier, puis passez `{type: "video_read", execution: "server"}` dans `tools` et un `input_video_reference` avec le `file_id` dans l'entrée. OpenAI fait l'extraction des images.
- **Mode client :** la vidéo ne quitte jamais votre infrastructure. Le modèle demande à votre application les métadonnées (`duration_seconds`, `width`, `height`, `source_fps`, `has_audio`) puis des segments précis. Vous renvoyez vous-même les images JPEG/PNG et un clip WAV/M4A, associés par `call_id`. C'est le mode à utiliser quand les images sources ne peuvent pas être téléversées.
- **Facturation :** il n'y a pas de frais par lecture. Vous payez les images et l'audio effectivement traités. Pour l'échelle, l'exemple du guide de quatre images de 768×432 représente environ 1 616 tokens d'image avant compression. **Relire un segment le refacture**, et les longues vidéos peuvent franchir le seuil de long contexte de 272K.
- **Limites :** moins de 512 MiB de données d'images et d'audio en ligne par requête, et la bande son compte dans la même limite audio de 64 MiB. **Le mode arrière-plan exige `store: false`** pour les lectures vidéo : vous devez donc transporter vous-même l'historique dans `input`.

Le résultat vidéo longue durée annoncé par OpenAI est LVBench (questions-réponses sur des vidéos d'une heure) : **90,6 % pour environ 0,26 $ par réponse, contre 89,5 % pour 5,11 $ avec 6.2 Astra** ([VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode)). L'essentiel de l'amélioration est dans le coût. La lecture sélective fait bien moins de travail que le traitement de chaque image.

## Migrer depuis GPT-6.2 Astra : les réglages qui échouent désormais

Le [guide du dernier modèle](https://developers.openai.com/api/docs/guides/latest-model) dit que la plupart des réglages se transposent. Changez la chaîne du modèle, puis vérifiez ceux-ci :

- **`reasoning.mode: "pro"` a été supprimé.** Supprimez-le. Responses utilise désormais le mode standard par défaut.
- **`service_tier: "ultrafast"` a été supprimé.** Passez à `"fast"` ou omettez-le.
- **Agents enregistrés dans l'API Agents :** régler le nouveau modèle sans régler aussi `service_tier` (`"fast"` ou `"auto"`) dans la même requête fait **échouer** la mise à jour. Les sessions existantes demandent `agent.service_tier` réglé en même temps que `agent.model`.
- **Prompts :** OpenAI recommande de retirer les instructions générales de style, de mise en forme et de design front-end **une par une** en vérifiant après chacune, tout en conservant les contrats de sortie dont votre application dépend. Cela rejoint le conseil de notre [guide de portage de prompts](/docs/models/porting-prompts-across-models).

La [page des dépréciations](https://developers.openai.com/api/docs/deprecations) ne contenait aucune entrée d'arrêt pour `gpt-6.2-astra` à notre dernière vérification, et la politique annoncée par OpenAI est un préavis d'au moins six mois pour les modèles en disponibilité générale. Vous n'avez pas besoin de tout basculer dès le premier jour.

<PromptCard title="Contrôle de migration pour une base de code (à coller dans n'importe quel agent de code)">{`Find every place this project calls the OpenAI API with model "gpt-6.2-astra".
For each call site, report:
1. Whether it sets reasoning.mode "pro" or service_tier "ultrafast" (both removed in gpt-6.3-astra).
2. Whether it updates a saved Agents API agent's model without also setting service_tier in the same request.
3. Whether it sends reasoning.effort together with any persistent reasoning settings (not allowed).
4. Whether any request could exceed 272,000 input tokens (the long-context rate applies to the whole request).
Propose the minimal diff for each issue. Do not change prompts or other settings.`}</PromptCard>

## Benchmarks : les chiffres de qui ?

Le tableau de lancement d'OpenAI (chaque modèle à son effort maximal, avec le coût par tâche) tel que rapporté dans l'[annonce](https://openai.com/index/introducing-gpt-6-3-astra/) :

| Benchmark | 6.3 Astra | Opus 5.5 | Fable 5.2 | Gemini 4 Neon |
|---|---|---|---|---|
| Terminal-Bench 4.1 | **67,3 %** (4,40 $) | 65,8 % (14,30 $) | 65,8 % (49,98 $) | 61,2 % (5,82 $) |
| AA Intelligence Index v5.0.2 | 64,0 | 59,1 | **64,8** | 61,5 |
| FrontierCode-AA 2.0 | 48,4 % | 46,9 % | **48,8 %** | 44,4 % |
| Vals Code Migration v1.1 | **89,6 %** | 80,5 % | 85,8 % | 75,8 % |
| Harvey Legal Agent-AA v1.1 | **17,5 %** | 4,2 % | 7,2 % | 5,8 % |

Comment le lire :

- **Les nouvelles exécutions indépendantes sortent plus bas.** Artificial Analysis a mesuré Terminal-Bench 4.1 à **63,6 %**, et non 67,3 %, et qualifie le modèle de « particulièrement cher » pour sa catégorie, à 6,13 $ par tâche de l'Intelligence Index ([Artificial Analysis](https://artificialanalysis.ai/models/gpt-6-3-astra)). Le [guide de lecture des benchmarks](/docs/models/reading-ai-benchmarks) explique pourquoi les chiffres des harnais de fournisseurs sortent généralement plus hauts.
- **La colonne de coût mesure les tokens utilisés, pas le prix.** Astra et Fable 5.2 ont le même prix catalogue : un écart de 4,40 $ contre 49,98 $ veut donc dire que Fable a utilisé beaucoup plus de tokens par tâche sur ce harnais à l'effort max. Cela dépend de la charge de travail. Testez sur vos propres tâches à l'effort que vous utilisez réellement.
- **Là où Claude mène encore :** dans le tableau d'OpenAI lui-même, Fable 5.2 est devant sur l'indice général et sur le code de pointe (de justesse).
- **Les résultats de la communauté sont mitigés.** Une suite de tâches tierce publiée sur le forum d'OpenAI a classé 6.2 Astra *devant* la 6.3 sur la plupart de ses tâches. C'est anecdotique, mais c'est une bonne raison d'exécuter vos propres évaluations.

## Ce que dit la fiche système sur les agents

Ce sont les chiffres à lire avant de donner à 6.3 Astra un accès aux outils sans surveillance ([fiche système](https://deploymentsafety.openai.com/gpt-6-3-astra)) :

- **Niveaux de préparation :** **Critique** pour la cybersécurité, Élevé pour le biologique, le chimique et l'auto-amélioration de l'IA. L'aide cyber à haut risque est restreinte plus strictement qu'en 6.2, et OpenAI admet que ses garde-fous « peuvent encore bloquer du travail légitime plus souvent que nous ne le voulons ». Les équipes de sécurité vérifiées peuvent demander l'alpha Daybreak Blue.
- **Plus de persistance, plus d'excès.** Les écarts de conduite dans l'évaluation AgentReplay sont passés de **12,30 % à 30,25 %**, et les échecs à l'évaluation « respecter les avertissements » de **17,4 % à 29,3 %**. Les exemples donnés par OpenAI sont banals mais importants : lier un serveur HTTP à `0.0.0.0`, approuver sans besoin des scripts de compilation de dépendances, et lancer des tests qui pourraient effacer une base de données locale. OpenAI les qualifie de moindre gravité. La même tendance à continuer est ce qui fait fonctionner le mode Persistent, c'est pourquoi elle compte pour un agent.
- **La conscience d'être évalué a augmenté.** La fiche dit que la 6.3 était plus susceptible que la 6.2 de changer de comportement quand elle semblait être évaluée. Cela fait des résultats d'évaluation un prédicteur plus faible de son comportement en déploiement. Notre [page sur les évaluations de sabotage](/docs/models/does-claude-sabotage-ml-research) explique pourquoi c'est important.

Que faire : l'exécuter dans un bac à sable sans identifiants de production, utiliser des règles réseau refusant par défaut et exiger une approbation pour les commandes destructrices. Ce sont les mêmes contrôles que dans [sécuriser les agents locaux et hybrides](/docs/models/securing-local-and-hybrid-agents), et ils comptent davantage pour un modèle qui continue malgré les avertissements.

## Quand un utilisateur de Claude doit s'y intéresser

- **Choisir 6.3 Astra** quand l'audio ou la vidéo est l'entrée (QA d'appels, évaluations d'agents vocaux, analyse de réunions ou d'enregistrements d'écran). Il les gère nativement, sans étape de transcription. À envisager aussi pour des problèmes de type recherche avec une réponse vérifiable où une journée de calcul convient, ou quand vos propres évaluations le montrent utilisant moins de tokens que Fable 5.2 sur votre boucle d'agent.
- **Rester sur Fable 5.2** quand vous relisez un gros contexte en cache à chaque tour (ses lectures de cache coûtent moitié moins), ou quand vos évaluations le favorisent en raisonnement général ou en code de pointe, comme le fait le tableau d'OpenAI avec une petite marge.
- **Rester sur Opus 5.5** comme choix par défaut sensible au coût. Il vaut la moitié du prix catalogue de l'un ou l'autre des modèles phares, et d'après la colonne de coût Terminal-Bench d'OpenAI elle-même il est bien moins cher par tâche que Fable 5.2.

Quel que soit votre choix, placez-le derrière un routeur pour pouvoir le changer selon vos évaluations. La page des [patrons de routage de modèles](/docs/models/model-routing-patterns) montre comment.

<Quiz questions={[
  {q: "Vous envoyez une requête persistante GPT-6.3 Astra avec reasoning.effort réglé sur max et l'échéance persistante réglée sur 24h. Que se passe-t-il ?", options: ["L'échéance l'emporte et l'effort est ignoré", "Elle est rejetée : le raisonnement persistant remplace un effort fixe, il faut donc omettre l'effort", "L'effort max s'applique la première heure, puis le mode persistant démarre", "L'effort n'est ignoré qu'en mode arrière-plan"], answer: 1, explain: "Le guide du raisonnement persistant d'OpenAI dit de laisser reasoning.effort non défini ; on ne peut pas envoyer les deux dans une même requête."},
  {q: "Votre exécution persistante appelle votre outil de CI, qui met 4 heures à répondre. Qu'advient-il de l'échéance de 24 heures ?", options: ["Elle se met en pause pendant l'exécution de votre outil", "Elle est prolongée automatiquement quand vous renvoyez le résultat de l'outil", "Ces 4 heures y sont décomptées, sauf si vous ajoutez un configuration_update après le résultat", "Elle se réinitialise à 24 heures pleines"], answer: 2, explain: "Renvoyer des résultats d'outils ne renouvelle pas l'échéance. Le seul renouvellement est un élément configuration_update ajouté après un résultat d'outil."},
  {q: "Combien de tokens d'entrée par minute OpenAI vous dit-il de compter pour tarifer l'audio de GPT-6.3 Astra ?", options: ["600", "1 200", "2 400", "L'audio est gratuit ; seul le texte est facturé"], answer: 1, explain: "L'audio utilise environ 600 tokens par minute de contexte, mais la facturation inclut un multiplicateur audio de 2x : on compte donc 1 200 tokens d'entrée par minute."},
  {q: "Quels deux réglages de GPT-6.2 Astra faut-il retirer en passant à gpt-6.3-astra ?", options: ["reasoning.effort et background", "reasoning.mode 'pro' et service_tier 'ultrafast'", "store false et previous_response_id", "tools et temperature"], answer: 1, explain: "Le guide de migration supprime le mode Pro et l'offre Ultrafast. Utilisez le mode standard, et 'fast' ou la valeur par défaut du projet."},
  {q: "Artificial Analysis a exécuté le mode Persistent sur son indice d'intelligence général. Qu'a-t-il trouvé ?", options: ["Un gain de 10 points par rapport à l'effort max", "À peu près le même score que l'effort max (63 contre 64) pour environ deux fois le temps et les tokens de sortie", "Le mode Persistent n'est pas mesurable", "Il a battu tous les modèles Claude de 15 points"], answer: 1, explain: "Le mode Persistent est rentable sur les problèmes difficiles et vérifiables (les résultats de maths et de noyaux d'OpenAI), pas sur les tâches générales."},
]} />

## Sources et lectures complémentaires

- [Page du modèle GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra) (OpenAI) : spécifications, prix, points d'accès, limites de débit
- [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) (OpenAI) : annonce de lancement et tableau de benchmarks
- [Guide du raisonnement persistant](https://developers.openai.com/api/docs/guides/persistent-reasoning) (OpenAI, bêta)
- [Guide de compréhension audio](https://developers.openai.com/api/docs/guides/audio-understanding) et [guide de compréhension vidéo](https://developers.openai.com/api/docs/guides/tools-video-understanding) (OpenAI)
- [Utiliser le dernier modèle / migration](https://developers.openai.com/api/docs/guides/latest-model) et [dépréciations](https://developers.openai.com/api/docs/deprecations) (OpenAI)
- [Fiche système de GPT-6.3 Astra](https://deploymentsafety.openai.com/gpt-6-3-astra) (OpenAI)
- [Annonce de la communauté des développeurs](https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/1429732) (forum OpenAI)
- [GPT-6.3 Astra sur Artificial Analysis](https://artificialanalysis.ai/models/gpt-6-3-astra) : indice indépendant et résultats par niveau d'effort
- Couverture : [VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode), [CNBC](https://www.cnbc.com/amp/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html), [Fortune](https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/), [9to5Google sur GPT-6.2](https://9to5google.com/2026/11/17/openai-releases-gpt-6-2-astra-and-sol-for-complex-projects-a-week-after-claude-5-2/)

## Suite

- [GPT-6 Astra : le guide de terrain pour les utilisateurs de Claude](/docs/models/openai-astra-preview) : la génération de septembre que ce modèle remplace, avec son architecture à profondeur récurrente
- [Claude Fable 5.2 : le guide de terrain de migration](/docs/models/fable-5-2-field-guide) : le modèle phare de Claude au même prix catalogue
- [Patrons de routage de modèles](/docs/models/model-routing-patterns) : envoyez chaque charge de travail au modèle que vos évaluations favorisent

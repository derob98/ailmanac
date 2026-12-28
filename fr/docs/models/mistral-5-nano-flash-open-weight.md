# Mistral 5 Nano et Flash : des poids ouverts avec une licence qu'il faut lire (déc. 2026)

> Source: https://derob98.github.io/ailmanac/fr/docs/models/mistral-5-nano-flash-open-weight · AILmanac (CC BY 4.0) · last verified 2026-12-22

Le 17 décembre 2026, Mistral a mis en préversion publique Mistral 5 Nano (95B au total, 6,7B actifs) et Mistral 5 Flash (422B au total, 24B actifs) : poids ouverts, contexte de 1M, sortie de 256K, texte et image en entrée, à 0,105 $ / 0,30 $ et 0,21 $ / 0,60 $ par million de tokens. Ce qui compte avant de bâtir dessus : la licence « MIT modifiée » exige un accord commercial distinct, pour tout usage, si tu sers le modèle à des tiers ou si ton entreprise dépasse 1 Md$ de chiffre d'affaires par an ; Flash égale DeepSeek V4.1 Flash sur l'indice mais coûte moitié moins par token de sortie ; et « préversion » signifie que le red teaming est toujours en cours.

<LevelBadge level="intermediate" />

Mistral a ouvert sa génération **Mistral 5** le **17 décembre 2026** avec deux modèles en **préversion publique** : **Mistral 5 Nano** et **Mistral 5 Flash**. Ce sont deux modèles à mélange d'experts construits avec NVIDIA via la Nemotron Coalition. Tous deux ont des poids téléchargeables sur Hugging Face, une **fenêtre de contexte de 1M de tokens**, **256K de sortie maximale** et une entrée texte et image. Tous deux sont sur l'API de Mistral, à des prix bien inférieurs aux paliers « cheval de trait » actuels de Claude, GPT et Gemini.

Ils viennent aussi avec une licence facile à mal lire. Les poids sont sous une licence « MIT modifiée », et la modification pèse lourd. Cette leçon couvre ce que sont les deux modèles, ce qu'ils coûtent hébergés et auto-hébergés, le test de licence à faire avant d'écrire du code, et leur place à côté de Claude.

<Callout type="objectives" items={[
  "Distinguer les deux modèles : Nano (95B au total, 6,7B actifs, un GPU) contre Flash (422B au total, 24B actifs, un nœud multi-GPU)",
  "Appliquer le test de licence : la clause Model-as-a-Service ou la clause de 1 Md$ de chiffre d'affaires te placent-elles hors de « ouvert » ?",
  "Chiffrer honnêtement leurs prix face à Claude Haiku 5.5 et DeepSeek V4.1 Flash, y compris le seuil de 100K tokens où la comparaison avec Haiku s'inverse",
  "Servir les poids avec les réglages publiés par Mistral : son fork de vLLM, les parseurs de raisonnement et d'appels d'outils, reasoning_effort et l'échantillonnage recommandé",
  "Lire correctement « préversion publique » : ce qui manque encore et lesquels des avertissements de Mistral elle-même prendre au sérieux"
]} />

<VerifyNote lastVerified="2026-12-22" source="https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview">
La date de sortie, le statut de préversion et les limites de contexte et de sortie proviennent de la note de version de Mistral. Les ID de modèles, alias et fonctions proviennent des pages de modèles [Mistral 5 Nano](https://docs.mistral.ai/models/mistral-5-nano) et [Mistral 5 Flash](https://docs.mistral.ai/models/mistral-5-flash). Les prix proviennent de la [page de tarifs de Mistral](https://docs.mistral.ai/inference/pricing). Les nombres exacts de paramètres, la précision, le matériel requis, les niveaux de raisonnement, l'échantillonnage recommandé, les options de service, les limites connues et les tableaux de benchmarks proviennent des fiches de modèle Hugging Face de [Nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) et de [Flash](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview). Les termes de la licence proviennent du [LICENSE.md de Nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md). La fiche de Flash indique le même nom de licence et les mêmes termes, mais nous n'avons pas lu le fichier de licence de Flash lui-même. **Non résolu :** les pages de modèles de la documentation montrent plusieurs icônes de modalité de sortie, tandis que les fiches Hugging Face disent « text out ». Nous traitons la sortie comme du texte uniquement. Les prix Batch n'apparaissaient pas sur la page de tarifs lors de notre vérification. Les benchmarks sont les tableaux de Mistral elle-même, qui citent des indices d'Artificial Analysis ; aucune exécution indépendante n'avait été publiée à la date de cette vérification.
</VerifyNote>

## La version en une phrase

Nano est un modèle bon marché à contexte long que tu peux faire tourner sur un seul GPU de centre de données, et Flash est un modèle ouvert de classe DeepSeek à moitié du prix de pointe de DeepSeek en sortie. Aucun des deux n'est « ouvert » au sens MIT si tu vends de l'inférence ou travailles dans une grande entreprise : lis donc la licence d'abord.

## Les deux modèles en un coup d'œil

| | Mistral 5 Nano | Mistral 5 Flash |
|---|---|---|
| ID d'API (alias) | `mistral-5-nano` (`mistral-5-0-nano`) | `mistral-5-flash` (`mistral-5-0-flash`) |
| Dépôt Hugging Face | `mistralai/NemoChonk-Nano-95B-A7B-Preview` | `mistralai/NemoChonk-Flash-422B-A24B-Preview` |
| Paramètres, total / actifs | 95,2B / 6,7B | 422,1B / 24,1B |
| Contexte / sortie max. | 1M / 256K | 1M / 256K |
| Entrée / sortie | Texte + image / texte | Texte + image / texte |
| Objectif de Mistral | Travail à fort volume, sensible à la latence et au coût | Travail agentique et de code |
| Prix d'API par million de tokens (entrée / en cache / sortie) | 0,105 $ / 0,0125 $ / 0,30 $ | 0,21 $ / 0,025 $ / 0,60 $ |
| Matériel requis (fiche du modèle) | 1× H100 ou 1× H200 | 8× H100, 4× H200, 2× B200 ou 2× B300 |
| Effort de raisonnement | `low`, `high` (défaut), `max` | `low`, `high` (défaut), `max` |
| Statut | Préversion publique | Préversion publique |

Mistral indique aussi l'**inférence régionale à +10 %** sur la page de tarifs. Si tes données doivent rester dans une région, utilise cette colonne dans ton estimation, pas celle d'affichage.

Une remarque sur les noms qui fait trébucher : le dépôt Hugging Face appelle Nano « A7B », mais la fiche du modèle indique **6,7B** paramètres actifs. Le nom du dépôt est arrondi ; la fiche du modèle donne le chiffre exact.

## Le test de licence : fais-le avant tout le reste

Les poids sont publiés sous la **Mistral 5 Ecosystem Open-Weight License**. Le fichier de licence se décrit lui-même comme « une version modifiée de la licence MIT », et la modification est un portail devant tout le reste. En termes simples (c'est notre lecture, pas un avis juridique) :

- Si tu exploites une activité **Model-as-a-Service**, c'est-à-dire que tu donnes à un tiers accès au modèle ou à un dérivé pour l'inférence ou le post-entraînement, via une API, un point d'accès hébergé ou tout autre moyen, **ou**
- si le chiffre d'affaires de ton organisation dépasse **1 milliard de dollars américains sur 12 mois consécutifs quelconques**,

alors il te faut une **licence commerciale distincte de Mistral avant d'utiliser le modèle ou ses dérivés à quelque fin que ce soit**.

La licence prévoit aussi des exceptions. Intégrer le modèle dans un produit destiné aux utilisateurs finaux, ou simplement relayer des requêtes, ne compte pas comme Model-as-a-Service. Les tests et benchmarks internes et temporaires sont exemptés, de même que tout usage via les propres produits de Mistral.

<Steps items={[
  {title: "Vérifier d'abord le chiffre d'affaires", body: "Si ton entreprise dépasse 1 Md$ de chiffre d'affaires sur n'importe quelle fenêtre de 12 mois, arrête-toi : il te faut un accord commercial avant tout usage, y compris l'usage interne en production. L'exemption pour tests internes couvre l'évaluation temporaire, pas le déploiement."},
  {title: "Puis vérifier ce que tu livres", body: "Exposes-tu le modèle, ou un fine-tune de celui-ci, de sorte que quelqu'un en dehors de ton organisation puisse lui envoyer des prompts et obtenir des complétions ? C'est le cas Model-as-a-Service, et il nécessite aussi la licence distincte."},
  {title: "Puis vérifier l'exception", body: "Un produit où le modèle est un composant intégré, comme une fonction dans ton application dont les utilisateurs ne s'adressent jamais directement au modèle, est exclu de la définition de Model-as-a-Service. Si cela te décrit et que tu es sous le seuil de chiffre d'affaires, les termes de type MIT s'appliquent."},
  {title: "Conserver la mention", body: "Comme MIT, la licence exige la mention de copyright dans les copies. Garde le fichier LICENSE avec tous les poids ou fine-tunes redistribués."},
  {title: "En cas de doute, utiliser l'API", body: "Appeler l'API hébergée de Mistral compte comme un usage via les produits de Mistral, ce qui est exempté. Si la question de licence n'est pas claire et que tu n'as pas besoin d'auto-hébergement, l'API la contourne."}
]} />

Compare avec [DeepSeek-V4.1-Flash](/docs/models/deepseek-v4-1-flash-open-weight-1m), qui est en MIT pur, et [Qwen4-35B-A3B](/docs/models/qwen4-35b-a3b-open-weight-local), qui est en Apache 2.0. « Poids ouverts » ne dit rien de la licence. Notre page sur la [suppression de capacités dans les poids ouverts](/docs/security/capability-redaction-open-weights) couvre les autres façons dont un checkpoint téléchargeable peut différer de ce que son nom suggère.

## Ce que ça coûte, face à Claude et DeepSeek

**Nano face à Claude Haiku 5.5.** [Haiku 5.5](/docs/models/haiku-5-5-the-100k-price-cliff) est listé à 0,10 $ / 0,50 $ par million de tokens pour les prompts jusqu'à 100 000 tokens, et à 0,50 $ / 2,50 $ au-delà, ce qui retarifie toute la requête. Sous la falaise, les deux modèles ont à peu près le même prix d'entrée, et la sortie de Nano est 40 % moins chère. Au-dessus, le tarif unique de Nano le rend environ **5 fois moins cher en entrée et 8 fois moins cher en sortie**. Pour les tâches de longs documents entre 100K et 1M de tokens, cet écart est la principale raison de tester Nano. Seule une évaluation peut dire s'il tient sur ta tâche ; voir [Évaluer les agents](/docs/playbooks/evaluating-agents).

**Flash face à DeepSeek V4.1 Flash.** Sur l'Artificial Analysis Intelligence Index v5.0.2, tel que cité dans le tableau de Mistral elle-même, Flash obtient **40,4** contre **40,6** pour DeepSeek V4.1 Flash 1214, soit une égalité effective. Aux tarifs de pointe de notre [page V4.1-Flash](/docs/models/deepseek-v4-1-flash-open-weight-1m) (0,30 $ / 1,20 $), Flash est 30 % moins cher en entrée et **moitié prix en sortie**. En heures creuses, DeepSeek divise ses prix par deux à 0,15 $ / 0,60 $, ce qui le rend moins cher en entrée et égal en sortie : si tes tâches peuvent tourner en heures creuses, l'avantage de prix disparaît. Revérifie le tarif actuel de DeepSeek pour la mise à jour 1214 avant de décider. Les deux sont des poids ouverts à contexte de 1M ; la vraie différence est la licence.

Aucune des deux comparaisons ne fait de ces modèles un remplaçant de Claude. Les scores d'indice de Mistral sont sur la v5.0.2. Les scores cités sur d'autres versions de l'indice, y compris le chiffre v5.1 de Google pour [Gemini Helium](/docs/models/gemini-helium-field-guide), ne sont pas directement comparables. Les prix actuels de Claude sont sur [Modèles et tarifs](/docs/whats-new/models-and-pricing).

## Les tableaux de benchmarks de Mistral, lus avec prudence

| Chiffres de Mistral (Artificial Analysis, effort Max) | Nano | Flash |
|---|---|---|
| Intelligence Index v5.0.2 | 35,6 | 40,4 |
| Coding Agent Index v2.1 | 31,1 | 43,1 |
| Terminal-Bench 4.1 | 32,8 | 44,4 |
| HLE-Diamond | 24,6 | 32,7 |
| Cyber Index v1 (préliminaire) | 64,4 | 65,0 |

Deux remarques de lecture. D'abord, ces chiffres sont à l'effort de raisonnement **Max**, pas au `high` par défaut : attends-toi à des scores plus bas, et à moins de tokens, au réglage par défaut. Ensuite, chaque modèle est comparé à un groupe de pairs choisi à la main : Nano à de petits modèles ouverts (Inkling 2 Small, Qwen4 35B A3B, Qwen3.8-Flash-Next), Flash à DeepSeek V4.1 Flash 1214 et GLM-5.3. C'est un choix raisonnable, mais ce n'est pas une comparaison avec Claude, GPT ou Gemini. [Comment lire un benchmark d'IA](/docs/models/reading-ai-benchmarks) explique pourquoi l'ensemble de comparaison fait partie de l'affirmation.

## Faire tourner les poids

Les fiches de modèle de Mistral renvoient à un **fork de vLLM maintenu par Mistral** qui inclut le tokenizer de Mistral ainsi que des parseurs pour le raisonnement et les appels d'outils. Si tu sers avec vLLM standard, ou mets un modèle de conversation générique devant les poids, le raisonnement et les appels d'outils risquent de ne pas être analysés correctement. Utilise le fork tant que la prise en charge en amont n'est pas confirmée.

<PromptCard title="Servir Mistral 5 Nano avec les parseurs publiés (fork de vLLM)">
{`# From Mistral's vLLM fork (linked from the Hugging Face model card)
vllm serve mistralai/NemoChonk-Nano-95B-A7B-Preview \\
  --reasoning-parser mistral \\
  --tool-call-parser mistral

# Per request: reasoning_effort = low | high (default) | max
# Recommended sampling from the model card:
#   temperature=1.0, top_p=1.0, min_p=0.005`}
</PromptCard>

Avant de planifier le matériel, garde ces points en tête :

- **La quantification est détectée automatiquement à partir du checkpoint.** Tu n'as pas besoin de l'option `--quantization`. La fiche de Nano indique la précision MXFP4 mais donne aussi « 1× H100 ou 1× H200 (FP8) » comme exigence, la fiche mélange donc deux formats. Dimensionne ton matériel sur l'exigence indiquée, pas sur le format le plus petit.
- **Arithmétique approximative de la mémoire (notre estimation, pas celle de Mistral) :** MXFP4 stocke environ 4,25 bits par paramètre, donc les 95,2B paramètres de Nano représentent environ 50 Go de poids avant le cache KV et les activations. C'est pourquoi une H100 de 80 Go suffit. Cela montre aussi qu'une machine grand public de 64 Go serait, au mieux, juste. Flash, à environ 224 Go de poids MXFP4 selon le même calcul, est un travail multi-GPU.
- **Les deux checkpoints incluent le décodage spéculatif MTP à 3 tokens.** Les chiffres de débit d'autres modèles ne se transposent pas ; mesure les tiens.
- **Il existe des quantifications tierces** (des centaines pour Nano). Elles ne sont pas de Mistral. Traite tout GGUF communautaire comme le dit [malware dans les GGUF](/docs/security/gguf-chat-template-malware) : vérifie le modèle de conversation avant de l'exécuter.

Pour le flux local général, commence par [Exécuter des modèles en local avec Ollama](/docs/models/run-models-locally-ollama). Pour décider si l'auto-hébergement vaut le coup, voir [Modèle local ou Claude ?](/docs/models/local-or-claude-agent).

## Ce que « préversion publique » signifie ici

Mistral est franche sur les lacunes. La fiche du modèle dit que le **red teaming externe est en cours**, avec des résultats à publier quand ils seront disponibles. Elle liste aussi les limites connues de Nano : il n'est « pas le meilleur de sa catégorie en capacités cyber offensives » et il « peut être sensible à la mise en forme du prompt ». Le second point compte le plus en pratique. Un prompt réglé sur Claude peut demander plus de travail que d'habitude ici, et [Porter des prompts d'un modèle à l'autre](/docs/models/porting-prompts-across-models) est la liste de contrôle à utiliser.

Mistral n'a pas publié ce qui peut changer avant la disponibilité générale, ni quand elle arrivera. Les ID et poids de la préversion peuvent changer sous tes pieds : verrouille donc la révision exacte de Hugging Face si tu auto-héberges, et relance les évaluations quand Mistral met à jour les notes de version.

<Callout type="tip" items={[
  "Essaie Nano pour : l'extraction et la classification à fort volume et le travail sur de longs documents au-delà de 100K tokens, où s'applique le tarif long prompt de Haiku 5.5 et où le tarif unique de Nano est plusieurs fois moins cher.",
  "Essaie Flash pour : les charges agentiques et de code à poids ouverts pour lesquelles tu utiliserais autrement DeepSeek V4.1 Flash et dont les termes de licence te conviennent.",
  "Reste sur Claude pour : le code agentique difficile, tout ce qui exige dès aujourd'hui une évaluation de sécurité achevée, et les prompts que tu ne peux pas te permettre de réajuster pour la sensibilité au format."
]} />

## Vérification rapide

<Quiz questions={[
  {
    q: "Une startup sous 1 Md$ de chiffre d'affaires veut proposer un point d'accès d'API public servant un fine-tune de Mistral 5 Flash. Que exige la licence ?",
    options: [
      "Rien, parce qu'elle est sous licence MIT",
      "Une licence commerciale distincte de Mistral, parce que donner à des tiers un accès à l'inférence est le cas Model-as-a-Service",
      "Seulement une attribution dans la documentation de l'API",
      "Une licence seulement une fois le chiffre d'affaires au-dessus de 1 Md$"
    ],
    answer: 1,
    explain: "La clause Model-as-a-Service s'applique quel que soit le chiffre d'affaires : donner à un tiers un accès à l'inférence du modèle ou d'un dérivé, par exemple via une API, exige un accord distinct avant tout usage."
  },
  {
    q: "Pour un prompt de 300 000 tokens, comment le prix catalogue de Mistral 5 Nano se compare-t-il à celui de Claude Haiku 5.5 ?",
    options: [
      "À peu près pareil",
      "Nano est environ 5 fois moins cher en entrée et 8 fois moins cher en sortie, parce que Haiku 5.5 retarifie les requêtes au-delà de 100K tokens",
      "Haiku 5.5 est moins cher",
      "Nano ne peut pas prendre un prompt de 300 000 tokens"
    ],
    answer: 1,
    explain: "Au-delà de 100K tokens, Haiku 5.5 facture 0,50 $ / 2,50 $. Nano est listé à 0,105 $ / 0,30 $ avec une fenêtre de 1M. Sous 100K, les prix d'entrée sont presque identiques."
  },
  {
    q: "Pourquoi faut-il se méfier en comparant le score d'indice de 40,4 de Mistral 5 Flash à celui publié d'un autre modèle ?",
    options: [
      "Parce que Mistral arrondit ses chiffres",
      "Parce qu'il est mesuré à l'effort Max sur l'indice v5.0.2, et qu'un chiffre d'une autre version d'indice ou d'un autre niveau d'effort n'est pas sur la même échelle",
      "Parce qu'Artificial Analysis ne teste pas les modèles ouverts",
      "Parce que Flash n'a pas de mode de raisonnement"
    ],
    answer: 1,
    explain: "Le tableau de Mistral utilise l'effort Max et l'Intelligence Index v5.0.2. Google, par exemple, cite Gemini Helium sur la v5.1. Ne compare que des choses comparables."
  }
]} />

<Flashcards cards={[
  { front: "Mistral 5 Nano", back: "mistral-5-nano. MoE de 95,2B au total / 6,7B actifs. Contexte 1M, sortie 256K, texte + image en entrée. 0,105 $ / 0,30 $ par million (entrée en cache 0,0125 $). Une H100 ou H200." },
  { front: "Mistral 5 Flash", back: "mistral-5-flash. MoE de 422,1B au total / 24,1B actifs. 1M / 256K. 0,21 $ / 0,60 $ par million (entrée en cache 0,025 $). 8× H100, 4× H200, 2× B200 ou 2× B300." },
  { front: "Le portail de licence", back: "Mistral 5 Ecosystem Open-Weight License, un MIT modifié. Une activité Model-as-a-Service ou plus de 1 Md$ de chiffre d'affaires sur 12 mois quelconques exige une licence commerciale distincte pour tout usage. Les tests internes temporaires et l'usage via les produits de Mistral sont exemptés." },
  { front: "Réglages de service", back: "Fork de vLLM de Mistral avec --reasoning-parser mistral et --tool-call-parser mistral. reasoning_effort low / high (défaut) / max. temperature 1.0, top_p 1.0, min_p 0.005." },
  { front: "Réserves de la préversion", back: "Red teaming externe toujours en cours. Nano est sensible à la mise en forme du prompt. Aucune date de disponibilité générale ni liste de changements publiée." }
]} />

<Callout type="takeaways" items={[
  "Deux MoE à poids ouverts, tous deux à contexte de 1M : Nano tourne sur un seul GPU de centre de données, Flash demande un nœud multi-GPU.",
  "« MIT modifié » a un vrai portail : Model-as-a-Service ou plus de 1 Md$ de chiffre d'affaires signifie une licence commerciale distincte pour tout usage. Fais le test de licence avant d'écrire du code.",
  "Le plus grand avantage de Nano sur Haiku 5.5 se situe au-dessus de 100K tokens. Flash égale DeepSeek V4.1 Flash sur l'indice à moitié du prix de pointe en sortie, même si le tarif en heures creuses de DeepSeek efface cet avantage.",
  "Utilise le fork de vLLM de Mistral et ses parseurs. Les modèles de conversation génériques peuvent casser l'analyse du raisonnement et des appels d'outils.",
  "C'est une préversion : verrouille la révision, relance les évaluations à chaque mise à jour et prévois de réajuster les prompts pour la sensibilité au format."
]} />

## Sources et lectures complémentaires

- [Mistral : Mistral 5 Nano et Mistral 5 Flash en préversion publique (note de version, 17 décembre 2026)](https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview)
- [Documentation Mistral : Mistral 5 Nano](https://docs.mistral.ai/models/mistral-5-nano) et [Mistral 5 Flash](https://docs.mistral.ai/models/mistral-5-flash), pages de modèles
- [Documentation Mistral : Tarifs](https://docs.mistral.ai/inference/pricing)
- [Hugging Face : fiche du modèle NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) et [licence](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md)
- [Hugging Face : fiche du modèle NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)

## Suite

- [Mistral Large 4 (Le Chonk)](/docs/models/mistral-large-4-le-chonk) : le modèle phare de 1,05T de Mistral et sa sortie échelonnée
- [DeepSeek-V4.1-Flash](/docs/models/deepseek-v4-1-flash-open-weight-1m) : les poids ouverts sous licence MIT que Flash égale sur l'indice
- [Modèle local ou Claude ?](/docs/models/local-or-claude-agent) : quand l'auto-hébergement vaut le coup

# Gemini Helium pour les utilisateurs de Claude : même prix qu'Hydrogen, moins de tokens, cinq pièges de migration (déc. 2026)

> Source: https://derob98.github.io/ailmanac/fr/docs/models/gemini-helium-field-guide · AILmanac (CC BY 4.0) · last verified 2026-12-22

Google a lancé Gemini Helium le 18 décembre 2026 comme successeur de Gemini 4 Hydrogen, à la grille tarifaire exacte d'Hydrogen (1,50 $ / 7,50 $ par million de tokens). L'économie se trouve dans le nombre de tokens : selon Google, il égale le meilleur score d'Hydrogen avec plus de 40 % de tokens de sortie en moins. Ce que la couverture du lancement passe sous silence : l'ID du modèle n'a ni version ni snapshot daté, le cache explicite a disparu, les PDF n'arrivent plus que sous forme d'images de pages, les écritures en cache sont facturées à partir du 12 janvier 2027 et le benchmark de code mis en avant affiche 9,1 %.

<LevelBadge level="intermediate" />

Google a publié **Gemini Helium** le **18 décembre 2026**, environ cinq semaines après le modèle qu'il remplace, **Gemini 4 Hydrogen**. Il coûte exactement le même prix qu'Hydrogen, il devient le nouveau défaut de l'agent Gemini et il est passé en disponibilité générale le jour même, sur les niveaux d'API gratuit et payant.

La presse l'a résumé par « plus rapide et moins cher ». Seule la première moitié concerne la grille tarifaire, et celle-ci n'a pas bougé. Ce qui a bougé, c'est le nombre de tokens que le modèle dépense : Google affirme que Helium **égale le meilleur score d'intelligence d'Hydrogen avec plus de 40 % de tokens de sortie en moins** au réglage par défaut. C'est la même histoire qu'Anthropic a racontée avec [Sonnet 5.5](/docs/models/sonnet-5-5-field-guide) : une grille inchangée, l'économie venant du nombre de tokens. Tu ne l'encaisses que si ta propre charge se comporte comme celle de Google.

Cette leçon s'adresse à un utilisateur de Claude qui se demande s'il doit router du travail vers Helium, ou qui porte une intégration Hydrogen. Elle couvre les chiffres qui comptent, les cinq changements qui cassent ou dégradent en silence une intégration existante, le changement de prix du cache qui arrive trois semaines après le lancement, et la façon de lire un tableau de benchmarks qui ne compare Helium qu'à son prédécesseur.

<Callout type="objectives" items={[
  "Savoir ce qui est sorti : ID de modèle gemini-helium, 1,50 $ / 7,50 $ par million de tokens, une fenêtre de 1M partagée entre entrée, réflexion et sortie, niveau de réflexion par défaut high",
  "Expliquer pourquoi « même prix, 40 % de tokens de sortie en moins » est une affirmation par tâche à mesurer, et non une remise que tu reçois",
  "Migrer un appel Hydrogen ou Claude sans tomber dans les cinq pièges : cache explicite, texte des PDF, échantillonnage vidéo, paramètres d'échantillonnage, blocs de réflexion",
  "Anticiper le changement de cache de Gemini 4 du 12 janvier 2027 (écritures à 1,25x l'entrée, lectures à 0,05x, TTL de 5 minutes)",
  "Lire correctement le tableau de lancement de Google : chaque ligne oppose Helium à Hydrogen, et le score absolu de la ligne de code est de 9,1 %"
]} />

<VerifyNote lastVerified="2026-12-22" source="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">
La date de lancement, les affirmations « plus de 40 % de tokens de sortie en moins » et « jusqu'à deux fois plus rapide », l'estimation de 20 à 30 % de coût en moins pour le live coding et tous les chiffres de benchmark proviennent de l'article de lancement de Google. L'ID du modèle, les limites, les modalités et la liste des fonctions proviennent de la [page du modèle Gemini Helium](https://aistudio.google.com/docs/models/gemini-helium). Les tarifs et le changement de cache du 12 janvier 2027 proviennent de la [page de tarifs de l'API Gemini](https://aistudio.google.com/docs/pricing). Les niveaux de réflexion et les notes de migration proviennent de [What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium) et du [guide de la réflexion](https://aistudio.google.com/docs/thinking). La succession d'Hydrogen et les dépréciations de décembre proviennent du [journal des modifications de l'API Gemini](https://aistudio.google.com/docs/changelog). **Non publiés à la date de cette vérification :** une date de coupure des connaissances pour Helium, un palier de prix pour le contexte long et toute date de retrait d'Hydrogen. Les sources tierces divergent sur le fait que les utilisateurs gratuits obtiennent Helium directement ou seulement via la sélection automatique du modèle. L'article de Google dit que les utilisateurs gratuits y accèdent dans l'application Gemini par sélection automatique, c'est donc la version que nous retenons.
</VerifyNote>

## La version en une phrase

Helium remplace Hydrogen au prix d'Hydrogen, et il vaut l'essai là où Gemini s'intègre déjà à ta pile. Il ne change ta facture que s'il dépense réellement moins de tokens sur *tes* tâches, et il change ton intégration à cinq endroits, que tu l'aies prévu ou non.

## La fiche du modèle en un coup d'œil

| | Gemini Helium |
|---|---|
| ID du modèle | `gemini-helium` (listé comme « Stable », sans variante datée ni préversion) |
| Remplace | `gemini-4-hydrogen` (succédé, non arrêté ; aucune date de retrait publiée) |
| Fenêtre de contexte | 1 048 576 tokens, **partagés** entre entrée, réflexion et sortie |
| Sortie max. | 65 536 par requête par défaut, jusqu'à toute la fenêtre de 1M |
| Entrée | Texte, image, vidéo, audio, documents (PDF, Office, OpenDocument) |
| Sortie | Texte uniquement (pas de génération d'images, pas de génération audio, pas de Live API) |
| Réflexion | `thinking_level` : `minimal`, `low`, `medium`, `high` (défaut), `xhigh` |
| Outils | Appel de fonctions, sorties structurées, exécution de code, computer use, ancrage Google Search et Maps, contexte d'URL, recherche de fichiers, récupération d'outils (préversion) |
| Cache | **Implicite uniquement.** Le cache explicite n'est pas pris en charge |
| Prix, standard | 1,50 $ en entrée / 7,50 $ en sortie par million de tokens (la sortie inclut la réflexion) ; lectures en cache 0,075 $ |
| Prix, Batch ou Flex | 0,75 $ / 3,75 $ ; Priority 2,70 $ / 13,50 $ |
| Niveau gratuit | Oui. Les données du niveau gratuit servent à améliorer les produits de Google |

Deux lignes méritent un second regard avant d'aller plus loin.

**L'ID du modèle ne contient aucune version.** Les générations précédentes utilisaient des ID comme `gemini-3.8-flash` ou `gemini-4-hydrogen`. Helium s'appelle simplement `gemini-helium`, et la page du modèle ne liste aucun snapshot daté que tu pourrais figer. Google dit que Helium appartient à la famille Gemini 4 dans sa documentation développeur, mais le nom ne le dit plus. Si tu as besoin d'un comportement stable pour une piste d'audit ou une référence d'évaluation, lis [Le modèle a-t-il été dégradé ?](/docs/models/is-the-model-nerfed) pour comprendre pourquoi le verrouillage compte. Décide ensuite si un ID non verrouillable est acceptable pour cette charge.

**La sortie inclut la réflexion.** `max_output_tokens` compte les tokens de réflexion, et une réponse qui atteint le plafond revient incomplète. Au niveau `high` par défaut, un petit plafond codé en dur dans une ancienne intégration est le moyen le plus rapide d'obtenir des réponses tronquées. La note de migration de Google dit elle-même de le relever, jusqu'à 65 536.

## « Même prix, moins de tokens » : ce que tu économises vraiment

Google avance trois affirmations de coût, et chacune est mesurée dans des conditions différentes :

- **Plus de 40 % de tokens de sortie en moins** qu'Hydrogen, au niveau de réflexion *par défaut*, tout en égalant le *meilleur* score d'intelligence d'Hydrogen.
- Des tours de code **jusqu'à deux fois plus rapides**, mesurés à `xhigh`.
- Un coût de live coding estimé **de 20 % à 30 % plus bas**, mesuré à `medium`.

Elles proviennent de trois réglages différents, on ne peut donc pas les empiler. Les 40 % ne portent en outre que sur les tokens de sortie, alors que l'entrée représente souvent l'essentiel de la facture d'un agent. Voici un exemple chiffré pour un tour d'agent avec 30 000 tokens d'entrée et 4 000 de sortie sur Hydrogen :

| | Coût d'entrée | Coût de sortie | Total |
|---|---|---|---|
| Hydrogen (4 000 en sortie) | 30 000 × 1,50 $/M = 0,045 $ | 4 000 × 7,50 $/M = 0,030 $ | **0,075 $** |
| Helium, si la sortie baisse de 40 % (2 400) | 0,045 $ | 2 400 × 7,50 $/M = 0,018 $ | **0,063 $** |

Une baisse de 40 % des tokens de sortie devient une **baisse de 16 % de la facture** pour ce tour riche en entrée. Pour un travail riche en sortie, comme la génération longue ou un gros remaniement, l'économie se rapproche du chiffre d'affichage. Pour les agents orientés récupération, elle diminue encore. Mesure ton propre ratio avant de mettre le chiffre d'affichage dans un budget.

Le même calcul donne la comparaison avec le cheval de trait de Claude. [Sonnet 5.5](/docs/models/sonnet-5-5-field-guide) est listé à 2 $ / 10 $, donc sur le même tour avec les mêmes nombres de tokens il coûterait 0,10 $. La grille de Helium est inférieure de 25 % en entrée comme en sortie. Mais « les mêmes nombres de tokens » est l'hypothèse qui ne tient jamais d'un fournisseur à l'autre : les tokenizers diffèrent, tout comme la longueur des sorties. C'est pourquoi le [guide des coûts entre fournisseurs](/docs/models/what-ai-costs-across-providers) chiffre par *tâche*, pas par token. Les prix actuels de Claude sont toujours sur [Modèles et tarifs](/docs/whats-new/models-and-pricing).

## Migrer depuis Hydrogen (ou depuis Claude)

Les notes de migration de Google listent des changements de comportement sur lesquels une intégration Hydrogen fonctionnelle va buter. Deux d'entre eux lèvent des erreurs. Deux renvoient un 200 alors que le résultat change discrètement, et ce sont ces deux-là les dangereux.

<Steps items={[
  {title: "Retirer le cache explicite", body: "Helium ne prend en charge que le cache implicite. Les appels qui utilisent cachedContents, caches.create ou un champ cached_content doivent les retirer. Si ton modèle de coûts supposait des succès de cache explicite sur un long préfixe partagé, mesure à nouveau : le cache implicite décide seul de ce qui est réutilisé."},
  {title: "Décider ce que tes PDF doivent envoyer", body: "Par défaut, Helium n'envoie que les images de pages rendues d'un PDF (page_image). La couche de texte extrait n'est plus incluse. Ta requête réussit toujours, mais la qualité d'extraction sur les documents denses en texte peut changer. Pour retrouver l'ancien comportement, règle content_layers sur [\"page_image\", \"page_text\"]."},
  {title: "Figer l'échantillonnage vidéo si tu en dépends", body: "Si tu omets processing, Helium utilise désormais \"auto\" (compréhension vidéo agentique). Si ton pipeline suppose un échantillonnage fixe d'images à 1 FPS, pour la prévisibilité des coûts ou des évaluations reproductibles, règle \"processing\": \"static\"."},
  {title: "Retirer les paramètres d'échantillonnage", body: "Les notes de migration de Google disent de retirer temperature, top_p et top_k. Une temperature ou un top_p hors plage renvoie un 400, tout comme top_k sur l'Interactions API. Un portage depuis Claude qui reprend temperature=0.2 par habitude est le coupable habituel."},
  {title: "Renvoyer les blocs de réflexion à l'identique", body: "En mode sans état, renvoie les blocs de réflexion exactement tels que tu les as reçus. C'est la règle que les utilisateurs de Claude connaissent déjà pour les blocs de thinking."},
  {title: "Relever max_output_tokens et relancer tes évaluations", body: "La réflexion compte contre le plafond de sortie, et la fenêtre est partagée : un ancien plafond de 8K peut donc tronquer une réponse à forte réflexion. Relève-le, puis relance ton jeu d'évaluations à default, low et minimal pour trouver le niveau le moins cher qui passe encore."}
]} />

<PromptCard title="Appel Helium minimal avec niveau de réflexion explicite (REST)">
{`curl "https://generativelanguage.googleapis.com/v1beta/models/gemini-helium:generateContent" \\
  -H "x-goog-api-key: $GEMINI_API_KEY" \\
  -H "Content-Type: application/json" \\
  -d '{
    "contents": [{"role": "user", "parts": [{"text": "Summarize the attached changelog in five bullets."}]}],
    "generationConfig": {
      "thinkingConfig": {"thinkingLevel": "low"},
      "maxOutputTokens": 65536
    }
  }'`}
</PromptCard>

Le nom `thinking_level` suit la forme snake_case du guide de la réflexion de Google. Le corps REST ci-dessus utilise la forme JSON en camelCase. Consulte le [guide de la réflexion](https://aistudio.google.com/docs/thinking) pour le champ exact attendu par la version de ton SDK.

Le nouveau niveau `minimal` est la seule vraie nouveauté du cadran de réflexion. Hydrogen proposait de `low` à `xhigh`, les deux modèles ont `high` par défaut, et Helium ajoute `minimal` tout en bas. Pour l'extraction, la classification et le routage, où le raisonnement ajoute du coût et peu de précision, `minimal` est le premier réglage à tester. Le [comparatif des modèles de raisonnement](/docs/models/reasoning-models-compared) explique pourquoi le niveau le plus bas qui réussit tes évaluations est généralement le bon.

## Le changement de cache trois semaines après le lancement

La page de tarifs porte un avis qui s'applique à tous les modèles Gemini 4, Helium compris : **à partir du 12 janvier 2027, les écritures en cache coûtent 1,25x le tarif d'entrée de base, les lectures sont facturées à 0,05x, et le TTL par défaut est de 5 minutes.**

Comme Helium ne prend en charge que le cache implicite, tu ne décides pas de ce qui est écrit. Avant cette date, fais une expérience : envoie le trafic réel d'une journée et compare le nombre de tokens en cache à ta facture. Un préfixe réutilisé une seule fois en cinq minutes est le piège du seuil de rentabilité décrit dans [Mise en cache des prompts entre fournisseurs](/docs/models/prompt-caching-across-providers) : avec une prime d'écriture, mettre en cache ce que tu ne lis qu'une fois coûte *plus* cher que de ne pas le mettre en cache.

<Callout type="warning" items={[
  "La prime d'écriture de 1,25x correspond à ce qu'Anthropic facture pour les écritures en cache de 5 minutes : un modèle de coûts Claude auquel tu fais déjà confiance se transpose donc avec deux changements : brancher le tarif de lecture à 0,05x, et se rappeler que sur Helium tu ne peux pas choisir les points d'arrêt.",
  "Mets la page de tarifs en favori et revérifie-la après le 12 janvier 2027. Ce guide rapporte l'avis tel que publié, pas une facture que nous aurions vue."
]} />

## Lire le tableau de lancement

Chaque ligne du tableau de Google compare Helium à **Hydrogen et à rien d'autre**. Il n'y a ni colonne Claude, ni colonne GPT, ni ligne issue du harnais d'un autre fournisseur. Ce n'est pas une ruse. C'est à quoi ressemble le lancement d'un successeur. Mais cela veut dire que le tableau peut te dire « passe d'Hydrogen à Helium » et rien sur « quitte Claude ».

| Benchmark (chiffres de Google) | Helium | Hydrogen |
|---|---|---|
| Artificial Analysis Intelligence Index v5.1 (xhigh) | 55 | 50 |
| HLE-Diamond (xhigh) | 64,7 % | 58,8 % |
| Agents' Last Exam | 74,3 % | 67,3 % |
| GraphWalks, 256K–1M tokens | 86,8 % | 58,5 % |
| SWE-sweep, harnais mini-SWE | **9,1 %** | 5,3 % |
| SWE-sweep, harnais Antigravity CLI | 18,9 % | 13,5 % |
| Injection de prompt indirecte Gray Swan (succès de l'attaque, plus bas = mieux) | 1,3 % | 3,7 % |

Trois choses ressortent.

**La ligne de code est basse en valeur absolue.** SWE-sweep a progressé d'environ 70 % en relatif, de 5,3 % à 9,1 %, un vrai gain sur un benchmark très difficile. Pourtant, c'est le chiffre de neuf pour cent qu'il faut retenir, pas la variation en pourcentage. Le même modèle double son score dans la CLI de Google, et c'est exactement l'effet de harnais contre lequel met en garde [Comment lire un benchmark d'IA](/docs/models/reading-ai-benchmarks) : l'échafaudage déplace le score autant que le modèle.

**La récupération en contexte long est le plus gros gain.** GraphWalks sur 256K–1M tokens est passé de 58,5 % à 86,8 %. Si tu routes Gemini pour du travail sur des dépôts entiers ou de longs documents, c'est la ligne qui justifie de tester en premier. Associe-la à [Contexte long](/docs/prompting/long-context) pour savoir comment structurer ces prompts.

**Le chiffre de l'indice est propre à une version.** Google cite l'Intelligence Index **v5.1**. Les scores d'autres versions de l'indice, y compris les chiffres de plusieurs de nos anciennes pages de modèles, ne sont pas sur la même échelle. Avant de comparer le 55 de Helium à celui d'un autre modèle, assure-toi que les deux chiffres viennent de la même version de l'indice.

La ligne sur l'injection de prompt est une bonne nouvelle pour quiconque donne au modèle des outils qui lisent du contenu non fiable : 1,3 % de succès d'attaque, contre 3,7 %. Ce n'est toujours pas zéro, et rien dans [Défense contre l'injection de prompt](/docs/security/prompt-injection) ne change à cause de cela.

## Deux dépréciations de décembre à vérifier le même jour

Le même journal des modifications qui annonçait Helium consigne aussi des redirections discrètes de modèles. Si tu appelles d'anciens ID Gemini, vérifie-les avant d'accuser Helium de quoi que ce soit :

- **15 décembre 2026 :** `gemini-4-argon` est déprécié, et les requêtes sont désormais routées vers `gemini-4-carbon`. Si tu suivais notre [guide d'Argon](/docs/models/gemini-4-argon-field-guide), le modèle qui répond à ces appels a changé.
- **1er décembre 2026 :** `gemini-2.5-pro` est routé vers `gemini-3.8-flash`, et `gemini-2.5-flash` vers `gemini-3.5-flash-lite`.

Une redirection maintient ton code en marche et change le modèle en dessous. C'est le meilleur argument pour journaliser quel modèle a servi chaque requête et relancer tes évaluations après chaque entrée du journal des modifications d'un fournisseur. [Le modèle a-t-il été dégradé ?](/docs/models/is-the-model-nerfed) contient le protocole.

## Quand choisir Helium, et quand rester sur Claude

<Callout type="tip" items={[
  "Essaie Helium pour : le travail Gemini à fort volume que tu fais déjà tourner sur Hydrogen (même prix, probablement moins de tokens), la récupération sur de longs documents de centaines de milliers de tokens, et les entrées multimodales incluant de l'audio ou de la vidéo, que Claude n'accepte pas.",
  "Reste sur Claude pour : les charges qui exigent un snapshot de modèle daté et figé, les prompts qui dépendent de points d'arrêt de cache explicites, et le code agentique, où le tableau de lancement de Helium plafonne à 9,1 % sur son benchmark de code phare.",
  "Route, ne change pas : les schémas de routage de modèles te permettent d'envoyer les tâches de longs documents ou d'audio à Helium et de garder le reste sur Claude, derrière une seule interface."
]} />

Pour la couche de routage elle-même, voir [Schémas de routage de modèles](/docs/models/model-routing-patterns) et [Passerelles d'IA](/docs/models/ai-gateways-litellm-openrouter-portkey).

## Vérification rapide

<Quiz questions={[
  {
    q: "Helium coûte le même prix par token qu'Hydrogen et Google dit qu'il utilise plus de 40 % de tokens de sortie en moins. Pour un tour d'agent avec 30 000 tokens d'entrée et 4 000 de sortie, de combien est-il moins cher, approximativement ?",
    options: [
      "40 % moins cher",
      "Environ 16 % moins cher, car la baisse ne porte que sur la sortie et l'entrée domine ce tour",
      "Pas moins cher du tout",
      "Environ 60 % moins cher, car les tokens de réflexion sont gratuits"
    ],
    answer: 1,
    explain: "L'entrée reste à 0,045 $. La sortie passe de 0,030 $ à 0,018 $, donc le total passe de 0,075 $ à 0,063 $, soit environ 16 %. Les tokens de réflexion sont facturés comme de la sortie, ils ne sont pas gratuits."
  },
  {
    q: "Ton pipeline Hydrogen extrait des tableaux de PDF. Après avoir changé l'ID du modèle en gemini-helium, les requêtes réussissent toujours mais la précision chute sur les pages denses en texte. Quelle est la cause la plus probable ?",
    options: [
      "Helium n'accepte pas les PDF",
      "Helium n'envoie par défaut que les images de pages rendues ; ajoute page_text à content_layers",
      "Le niveau gratuit tronque les PDF",
      "Le cache explicite a été supprimé"
    ],
    answer: 1,
    explain: "Par défaut, seul page_image est envoyé. Régler content_layers sur [\"page_image\", \"page_text\"] rétablit la couche de texte extrait. C'est un changement silencieux : pas d'erreur, seulement une entrée différente."
  },
  {
    q: "Pourquoi le tableau de lancement de Google ne peut-il pas te dire s'il faut faire passer une charge de Claude à Helium ?",
    options: [
      "Il utilise des benchmarks privés",
      "Chaque ligne compare Helium uniquement à Hydrogen, il n'y a donc aucune colonne inter-fournisseurs, et certaines lignes changent avec le harnais",
      "Il ne rapporte que les coûts",
      "Les chiffres sont arrondis"
    ],
    answer: 1,
    explain: "Le lancement d'un successeur se compare à son prédécesseur. SWE-sweep passe de 9,1 % à 18,9 % simplement en changeant de harnais : même dans le tableau de Google, l'échafaudage compte autant que le modèle."
  }
]} />

<Flashcards cards={[
  { front: "Gemini Helium : date, ID, remplace", back: "18 décembre 2026. gemini-helium, Stable, sans snapshot daté. Succède à gemini-4-hydrogen, dont aucune date de retrait n'est publiée." },
  { front: "Tarifs de Helium", back: "1,50 $ en entrée / 7,50 $ en sortie par million de tokens (la sortie inclut la réflexion), lectures en cache 0,075 $. Batch et Flex à moitié prix. Priority 2,70 $ / 13,50 $. Identiques à Hydrogen." },
  { front: "Niveaux de réflexion", back: "minimal, low, medium, high (défaut), xhigh. minimal est nouveau par rapport à Hydrogen. max_output_tokens inclut la réflexion." },
  { front: "Les deux changements de migration silencieux", back: "Les PDF n'envoient par défaut que les images de pages (ajouter page_text à content_layers). Le traitement vidéo est par défaut sur auto (régler static pour du 1 FPS fixe)." },
  { front: "12 janvier 2027", back: "Changement de cache de Gemini 4 : écritures à 1,25x l'entrée de base, lectures à 0,05x, TTL par défaut de 5 minutes. Helium n'a que le cache implicite." },
  { front: "Redirections de décembre", back: "gemini-4-argon est routé vers gemini-4-carbon (15 déc.). gemini-2.5-pro vers gemini-3.8-flash et gemini-2.5-flash vers gemini-3.5-flash-lite (1er déc.)." }
]} />

<Callout type="takeaways" items={[
  "Helium conserve la grille d'Hydrogen à 1,50 $ / 7,50 $. L'économie vient de la baisse des tokens de sortie, et sur les tours d'agent riches en entrée, 40 % de tokens de sortie en moins se rapprochent d'une facture réduite de 16 %.",
  "L'ID n'a ni version ni snapshot daté. Décide si c'est acceptable avant de bâtir une référence d'évaluation dessus.",
  "Cinq points de migration : retirer le cache explicite, choisir les content_layers des PDF, figer le processing vidéo, retirer les paramètres d'échantillonnage, renvoyer les blocs de réflexion à l'identique. Puis relever max_output_tokens.",
  "À partir du 12 janvier 2027, les écritures en cache de Gemini 4 coûtent 1,25x l'entrée. Mesure ton taux de succès du cache implicite avant cette date.",
  "Le tableau de lancement oppose uniquement Helium à Hydrogen. La récupération en contexte long (GraphWalks 86,8 %) se détache. Le code (SWE-sweep 9,1 %) n'est pas une raison de quitter Claude."
]} />

## Sources et lectures complémentaires

- [Google : Gemini Helium, fast AI for high-volume workloads (blog officiel, 18 décembre 2026)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) : affirmations du lancement, disponibilité, tableau de benchmarks
- [Google AI Studio : page du modèle Gemini Helium](https://aistudio.google.com/docs/models/gemini-helium) : ID du modèle, limites, modalités, fonctions
- [Google AI Studio : What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium) : niveaux de réflexion et notes de migration
- [Google AI Studio : tarifs de l'API Gemini](https://aistudio.google.com/docs/pricing) : grille tarifaire, Batch/Flex/Priority, l'avis sur le cache du 12 janvier 2027
- [Google AI Studio : journal des modifications de l'API Gemini](https://aistudio.google.com/docs/changelog) : succession d'Hydrogen, dépréciations et redirections de décembre

## Suite

- [Gemini pour les utilisateurs de Claude](/docs/models/gemini-for-claude-users) : l'orientation plus large si Gemini est nouveau pour toi
- [Gemini 3.8 Flash pour les utilisateurs de Claude](/docs/models/gemini-3-8-flash) : le précédent cheval de trait et les habitudes de réflexion qui s'appliquent encore
- [Ce que coûte l'IA entre fournisseurs](/docs/models/what-ai-costs-across-providers) : transformer des grilles par token en budgets par tâche

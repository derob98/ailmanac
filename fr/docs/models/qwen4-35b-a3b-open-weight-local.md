# Qwen4-35B-A3B : le modèle « 35B » qui se télécharge en 57B, et comment l'exécuter correctement

> Source: https://derob98.github.io/ailmanac/fr/docs/models/qwen4-35b-a3b-open-weight-local · AILmanac (CC BY 4.0) · last verified 2026-12-07

Le premier Qwen4 à poids ouverts d'Alibaba (4 décembre 2026, Apache 2.0) est un MoE multimodal à 1M de contexte. Le nom dit 35B ; les safetensors contiennent 56,8B de paramètres, donc un GGUF 4 bits pèse environ 33 Go, pas 20. Cette page explique l'architecture hybride qui garde un cache KV de 1M de tokens autour de 21 Go, la table de n-grammes de 20,5B que l'on peut déporter sur SSD, la double voie du tokenizer qui change les identifiants de tokens, le protocole de réflexion préservée et les réglages qui comptent vraiment.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={["Dimensionner correctement le matériel : pourquoi un modèle appelé 35B-A3B représente un téléchargement BF16 de 114 Go et un GGUF 4 bits d'environ 33 Go","Comprendre les trois choix d'architecture qui rendent 1M de tokens de contexte abordable sur une seule machine, et estimer soi-même le cache KV à partir de config.json","Savoir quelle partie du modèle peut vivre sur SSD avec peu de perte de vitesse, et pourquoi","Éviter les pièges de protocole : la réflexion préservée, le tokenizer compatible Jinja qui produit d'autres identifiants de tokens, et les arguments d'outils qui reviennent sous forme de chaînes","Choisir l'effort de raisonnement, l'échantillonnage et les réglages de décodage spéculatif d'après la source plutôt que par habitude"]} />

Le 4 décembre 2026, l'équipe Qwen a publié sur Hugging Face le premier modèle à
poids ouverts de la série Qwen4 : **Qwen4-35B-A3B**, sous licence Apache 2.0,
avec entrée texte, image et vidéo et une fenêtre de contexte native de
1 048 576 tokens. Trois jours plus tard, le dépôt a dépassé 6 000 « likes » et
100 000 téléchargements, avec une prise en charge dès le premier jour dans
transformers, llama.cpp, Ollama, MLX, vLLM et SGLang.

La plupart des articles se contentent de répéter le nom et le graphique de
benchmarks. Les faits les plus utiles se trouvent plus bas, dans la fiche du
modèle et dans l'article de lancement de Hugging Face. Commençons par celui
qui décide si le modèle tourne sur votre machine.

<VerifyNote lastVerified="2026-12-07" source="https://huggingface.co/Qwen/Qwen4-35B-A3B">
Les nombres de paramètres, la disposition des couches, les valeurs d'échantillonnage par défaut et les niveaux d'effort de raisonnement proviennent de la fiche officielle du modèle et de `config.json`. Les tailles de fichiers proviennent de l'API Hugging Face pour `Qwen/Qwen4-35B-A3B` et `ggml-org/Qwen4-35B-A3B-GGUF`, ainsi que de la liste des tags Ollama `qwen4`, consultés le 7 décembre 2026. Les chiffres de débit sont les benchmarks de l'article de lancement de Hugging Face, pas des mesures indépendantes. Les options des moteurs changent vite : consultez les recettes liées avant d'en copier une.
</VerifyNote>

## La version en une phrase

Qwen4-35B-A3B est un MoE à 256 experts qui effectue peu de calcul par token
(la fiche du modèle annonce 3B actifs, l'article de Hugging Face environ
3,8B), mais il embarque une table de consultation de n-grammes de 20,5B de
paramètres et une tête de prédiction multi-tokens de 2B en plus de ses poids
« principaux » de 35B. Vous téléchargez et stockez environ 57B de paramètres,
tandis que le travail par token et le cache KV restent petits, car une couche
sur quatre seulement en conserve un.

## Piège n° 1 : « 35B » n'est pas ce que vous téléchargez

La fiche du modèle indique les paramètres ainsi : *« 35B with 3B activated,
plus 20B n-gram embedding and 2B MTP »*. Le nom ne compte que le premier
nombre. Les métadonnées safetensors sur le Hub totalisent **56 823 261 808
paramètres BF16**, soit **113,6 Go** sur disque. Les versions quantifiées
découlent de ce total, pas de 35B :

| Version | Taille (lue le 2026-12-07) | Source |
|---|---|---|
| safetensors BF16 | 113,6 Go | `Qwen/Qwen4-35B-A3B` |
| GGUF Q8_0 | ~49,0 Go, plus 0,6 Go de projecteur de vision | `ggml-org/Qwen4-35B-A3B-GGUF` |
| GGUF Q4_K_M | ~32,9 Go, plus 0,6 Go de projecteur de vision | `ggml-org/Qwen4-35B-A3B-GGUF` |
| GGUF Q2_K | ~27,9 Go | `ggml-org/Qwen4-35B-A3B-GGUF` |
| Ollama `qwen4:latest` / `35b-a3b` | 36–37 Go | ollama.com/library/qwen4 |
| Drafter MTP (optionnel) | 1,1 Go (Q4_0) à 3,8 Go (BF16) | `ggml-org/Qwen4-35B-A3B-GGUF` |

Conséquence pratique : un modèle dense de 35B en 4 bits fait d'ordinaire un
fichier de 20 Go qui tient sur un GPU de 24 Go. Celui-ci non. Si vous avez
dimensionné une machine d'après le nom, une carte de 24 Go ou un Mac de 32 Go
ne contiendra pas le tag Ollama par défaut avec un contexte utile. Prévoyez
48 Go de mémoire unifiée ou plus, ou un déport (voir le piège n° 2).

Notez aussi que Q2_K ne fait gagner qu'environ 5 Go par rapport à Q4_K_M.
C'est notre lecture de la liste des fichiers, et elle suggère qu'une grande
partie du fichier ne rétrécit pas beaucoup avec des largeurs de bits plus
faibles. Descendre à 2 bits libère peu de place et coûte en qualité.

## Comment 1M de tokens de contexte tient sur une seule machine

Le décodeur est composé de dix répétitions d'un bloc de quatre couches : trois
couches **Gated DeltaNet**, puis une couche **Qwen Sparse Attention (QSA)**,
chacune suivie d'un bloc MoE. Les deux types de couches gèrent la mémoire
différemment :

- **Gated DeltaNet** est une couche d'attention linéaire. Elle conserve une
  mémoire de taille fixe et la met à jour à chaque token : aucun cache KV ne
  grandit, quelle que soit la longueur du contexte.
- Les couches **QSA** peuvent regarder n'importe quel token antérieur. Un petit
  indexeur calcule la moyenne des clés par groupes de quatre tokens et choisit
  jusqu'à 512 groupes par requête : chaque étape d'attention lit donc au plus
  environ 2 048 vrais tokens au lieu de tous.

Vous pouvez estimer vous-même le cache KV à partir de `config.json`. Seules
les 10 couches QSA stockent clés et valeurs : 2 têtes KV × 256 dimensions × 2
(K et V) × 2 octets = **20 480 octets par token**. À 1 048 576 tokens, cela
donne environ **21 Go en BF16**. Si les 40 couches conservaient un cache de
même forme, on arriverait à environ 86 Go. Il s'agit de notre propre calcul à
partir de la configuration publiée, qui omet le petit cache de l'indexeur et
l'état fixe de DeltaNet. Les moteurs peuvent le réduire encore : la recette
vLLM de l'article de lancement stocke le cache KV en `nvfp4` et les clés de
l'indexeur en `fp8`.

Le compromis est que l'attention éparse ne lit que les tokens choisis par
l'indexeur. Savoir si cela suffit pour *votre* tâche sur documents longs est à
tester, pas à présumer. La page sur
[Strata et Qwen3.8-Flash-Next](/docs/models/strata-qwen-flash-next-gaming-gpu)
montre comment un réglage KV peut réussir les tests d'aiguille tout en perdant
en précision sur des documents réels. La même prudence s'applique ici.

## Piège n° 2 : plus d'un tiers du modèle est une table de consultation

La couche 2 contient l'**embedding de n-grammes par couche (PLE)**, une table
de 20,5B de paramètres indexée par les deux et les trois derniers tokens. Selon
l'article de Hugging Face, chaque token ne lit que **16 lignes** de cette table
(huit pour le bigramme, huit pour le trigramme), les filtre par une porte et
les ajoute aux flux résiduels.

C'est pourquoi cette table est l'élément naturel à sortir du GPU. Elle
représente plus d'un tiers des paramètres stockés mais presque rien du calcul
par token, et chaque étape n'en touche que quelques kilo-octets. Le runtime
oMLX pour Apple Silicon prend déjà en charge le **déport du PLE sur SSD**,
d'après le même article. Pour les autres moteurs, consultez leurs notes sur
Qwen4 avant de supposer que la même option existe. Nous n'avons pas confirmé
d'équivalent dans llama.cpp.

## Piège n° 3 : le tokenizer a deux voies, et elles divergent sur les identifiants

Qwen fournit un **tokenizer de référence** (`encoding_qwen4.py`, nécessite
`tiktoken` et `trust_remote_code=True`) et le recommande. Un modèle de chat
Jinja est inclus sous `tokenizer-compat/` *pour la rétrocompatibilité
uniquement*.

La différence tient à la façon dont les tokens de contrôle sont reconnus.
L'implémentation de référence distingue les vrais tokens de contrôle des mêmes
caractères saisis dans le contenu. Son propre exemple montre `<think>` dans un
message utilisateur tokenisé comme du texte ordinaire, et non comme le
délimiteur de raisonnement. La voie de compatibilité produit la même *chaîne*,
mais le README du tokenizer avertit que les **identifiants de tokens obtenus
peuvent différer**.

Deux conséquences en découlent, la seconde étant notre inférence :

1. Si vous comparez des sorties ou des log-probs entre moteurs (par exemple
   transformers contre un GGUF qui utilise le modèle Jinja), de petites
   différences peuvent venir de la voie de tokenisation, pas des poids.
2. Un texte qui *ressemble* à un token de contrôle, venant d'un utilisateur,
   d'une page web ou d'un résultat d'outil, n'est traité sans risque que par
   la voie qui sépare les deux. Si vous injectez du contenu non fiable dans un
   agent local, privilégiez les moteurs et modes qui utilisent l'encodage de
   référence, et lisez
   [GGUF malware : le modèle de chat est un programme](/docs/security/gguf-chat-template-malware)
   pour les risques côté modèle de chat.

Un second problème de compatibilité, plus discret, concerne les **arguments
d'outils**. L'analyseur de réponses en mode compatibilité conserve le texte des
paramètres tel qu'écrit. Une valeur comme `75001` reste une chaîne, sauf si
vous passez les mêmes schémas `tools=` à un analyseur transformers qui les
prend en charge (le README indique un test avec 5.24.0). Les analyseurs plus
anciens, 5.13.0 inclus, renvoient des chaînes. Validez les types dans votre
gestionnaire d'outil plutôt que de vous fier à l'analyse.

## Piège n° 4 : la réflexion est préservée par défaut, et votre client doit coopérer

Qwen4 réfléchit par défaut avec `reasoning_effort="high"`, et
`preserve_thinking` est **activé**. L'exemple officiel ajoute le
`reasoning_content` de l'assistant à l'historique des messages, à côté de son
`content`. De nombreux clients de chat compatibles OpenAI suppriment les champs
de raisonnement quand ils reconstruisent l'historique. Avec un tel client, le
modèle ne voit jamais son raisonnement antérieur, même si le réglage dit qu'il
est préservé. C'est notre inférence à partir du protocole : vérifiez ce que
votre client envoie réellement.

Les niveaux d'effort sont `xhigh`, `high` (par défaut), `low` et `off`.
`enable_thinking=False` fonctionne toujours et équivaut à `off`. Le modèle
peut aussi répondre directement sans réfléchir quand il juge la tâche simple,
même au-dessus de `off`. La fiche du modèle prévient qu'**un effort plus faible
n'est pas automatiquement plus rapide dans les boucles d'agent**. Une analyse
plus superficielle peut provoquer davantage d'échecs et de nouvelles
tentatives, ce qui peut augmenter le temps et les tokens totaux. Mesurez le
temps pour terminer la tâche entière, pas le temps par tour.

## Les réglages qui comptent

<Steps items={[{title: "Choisir l'échantillonnage selon le mode, pas par habitude", body: "Réflexion : temperature 1.0, top_p 0.95, top_k 20, presence_penalty 0. Sans réflexion : temperature 0.7, top_p 0.80, top_k 20, presence_penalty 1.5. La fiche autorise un presence_penalty de 0 à 2 contre les répétitions sans fin, mais avertit que des valeurs élevées peuvent provoquer un mélange de langues."}, {title: "Lui laisser la place de terminer", body: "Pour le travail agentique dans la fenêtre de 1M, la fiche suggère jusqu'à 262 144 tokens de raisonnement et 131 072 de réponse finale lorsque votre framework permet de les plafonner séparément. Un max_tokens trop bas interrompt les phases de réflexion."}, {title: "Activer le drafter MTP", body: "Le modèle inclut sa propre tête de prédiction multi-tokens. Dans llama.cpp : --spec-type draft-mtp --spec-draft-n-max 3. L'article de lancement a mesuré +22 % de vitesse de génération avec Q4 sur un Apple M5. Les recettes vLLM et SGLang utilisent 2 tokens de brouillon."}, {title: "Augmenter le budget vidéo seulement si nécessaire", body: "Le préprocesseur vidéo fourni est volontairement prudent. Pour des vidéos d'une heure, la fiche recommande longest_edge 469762048 (environ 224k tokens vidéo) dans video_preprocessor_config.json, ou le réglage équivalent du moteur."}, {title: "Utiliser les analyseurs dédiés", body: "Dans vLLM et SGLang, servez avec --tool-call-parser qwen4 et --reasoning-parser qwen4. Un analyseur générique peut séparer incorrectement le raisonnement et les appels d'outils."}]} />

<PromptCard title="Démarrage rapide en local (llama.cpp, Q4 avec drafter MTP)">{`llama serve -hf ggml-org/Qwen4-35B-A3B-GGUF:Q4_K_M \\
  --spec-type draft-mtp --spec-draft-n-max 3

# then, from any OpenAI-compatible client:
curl http://localhost:8080/v1/chat/completions -H "Content-Type: application/json" -d '{
  "model": "qwen4",
  "messages": [{"role": "user", "content": "Summarise this repo layout"}],
  "chat_template_kwargs": {"reasoning_effort": "low"}
}'`}</PromptCard>

L'équivalent avec Ollama est `ollama run qwen4`. Il télécharge le tag par
défaut de 36–37 Go : vérifiez d'abord votre mémoire libre.

## Quelle vitesse, sur quoi

L'article de lancement de Hugging Face rapporte, pour du BF16 sur un **seul
H200 (141 Go)** avec décodage spéculatif MTP :

| Moteur | Une requête | 64 requêtes simultanées |
|---|---|---|
| vLLM | ~330 tok/s, ~90 ms avant le premier token | ~2 660 tok/s en sortie |
| SGLang | ~260 tok/s, ~80 ms avant le premier token | ~2 180 tok/s en sortie |

Ce sont les chiffres des éditeurs sur du matériel de centre de données. Sur un
Mac ou un GPU grand public, attendez-vous à une fraction de cela. Les +22 %
apportés par MTP sur un M5 sont le seul chiffre Apple Silicon publié à ce jour.

## Une leçon d'entraînement dans l'article de lancement

L'article de Hugging Face inclut une petite recette de fine-tuning par RL
(GRPO asynchrone de TRL, LoRA) qui apprend au modèle à trier des alertes de
sécurité. Son propre résultat est un avertissement utile. Sur 12 tâches mises
de côté, le modèle de base en a réussi **4**, l'adaptateur après 50 mises à
jour **6**, et l'adaptateur après 100 mises à jour **3**, en dessous du modèle
de base, *alors que la récompense d'entraînement continuait de monter*.
Conservez une évaluation mise de côté et choisissez les checkpoints avec elle,
pas avec la courbe de récompense.

## Quand l'utiliser

- **Bon choix :** un modèle local privé sous licence Apache pour des documents
  longs, des captures d'écran ou de la vidéo, sur un Mac de 48 Go ou plus ou un
  seul gros GPU, et l'hébergement autonome où le faible calcul par token rend
  la forte concurrence peu coûteuse.
- **À réfléchir à deux fois :** les cartes de 24 Go sans déport ; les charges
  où chaque token d'un long contexte doit être lu exactement ; les tâches où la
  qualité de pointe compte plus que la confidentialité ou le coût. Pour cela,
  voir [Local ou Claude pour le travail d'agent](/docs/models/local-or-claude-agent).
- **À comparer d'abord :** le plus gros Qwen3.8-Flash-Next utilise la même
  famille d'architecture. L'article de Hugging Face qualifie le nouveau modèle
  de *comparable ou meilleur sur certaines tâches*, ce qui veut dire qu'il ne
  gagne pas toujours.

<Flashcards title="Vocabulaire Qwen4" cards={[{front: "A3B", back: "Environ 3B de paramètres actifs par token (l'article HF dit ~3,8B). Cela décrit le calcul par token, pas la taille du fichier."}, {front: "PLE (embedding de n-grammes par couche)", back: "Une table de consultation de 20,5B de paramètres dans la couche 2, indexée par les bigrammes et trigrammes récents. Chaque token lit 16 lignes, donc elle peut être déportée à peu de frais."}, {front: "Gated DeltaNet", back: "Couche d'attention linéaire à mémoire de taille fixe. Trois couches Qwen4 sur quatre, et elle ne fait grandir aucun cache KV."}, {front: "QSA (Qwen Sparse Attention)", back: "Une couche sur quatre. Un indexeur choisit jusqu'à 512 groupes de quatre tokens : chaque étape porte donc sur au plus environ 2 048 tokens situés n'importe où dans le contexte."}, {front: "MTP", back: "Tête de prédiction multi-tokens (environ 2B de paramètres) qui propose des tokens pour le décodage spéculatif."}, {front: "preserve_thinking", back: "Activé par défaut. Le reasoning_content antérieur reste dans l'historique, mais seulement si votre client le renvoie."}]} />

## Quiz

<Quiz questions={[{q: "Pourquoi la version 4 bits par défaut de Qwen4-35B-A3B demande-t-elle environ 33–37 Go plutôt que ~20 Go ?", options: ["Ollama la stocke en BF16", "Le modèle stocke ~56,8B de paramètres : 35B de poids principaux plus une table de n-grammes de 20,5B et une tête MTP de 2B", "Le contexte de 1M est préalloué dans le fichier", "L'encodeur de vision pèse 15 Go"], answer: 1, explain: "Le nom ne compte que les poids principaux. Les safetensors contiennent 56,8B de paramètres, et les fichiers quantifiés découlent de ce total."}, {q: "Quelle est approximativement la taille du cache KV en BF16 au contexte complet de 1M de tokens, d'après le calcul sur la configuration ?", options: ["Environ 2 Go", "Environ 21 Go", "Environ 86 Go", "Environ 340 Go"], answer: 1, explain: "Seules les 10 couches QSA conservent un KV : 2 têtes × 256 dimensions × 2 × 2 octets = 20 480 octets par token, soit environ 21 Go pour 1M de tokens. Avec les 40 couches, ce serait environ 86 Go."}, {q: "Quelle partie du modèle est la meilleure candidate au déport sur SSD, et pourquoi ?", options: ["Les experts MoE, parce qu'ils sont épars", "Les couches QSA, parce qu'elles sont peu nombreuses", "La table PLE, parce que chaque token n'en lit que 16 lignes", "L'encodeur de vision, parce qu'il est optionnel"], answer: 2, explain: "La table de n-grammes représente plus d'un tiers des paramètres stockés, mais chaque étape n'en lit que quelques kilo-octets. oMLX prend déjà en charge son déport sur SSD."}, {q: "Vous réglez reasoning_effort sur low dans un agent multi-étapes pour gagner du temps, et la durée totale augmente. Que dit la fiche du modèle ?", options: ["C'est un bug", "Un effort plus faible peut entraîner plus d'échecs et de nouvelles tentatives, donc la tâche entière peut prendre plus de temps", "Low désactive les outils", "Low n'est pris en charge que dans SGLang"], answer: 1, explain: "La latence par tour baisse, mais une analyse plus superficielle peut ajouter des nouvelles tentatives. Mesurez le temps pour terminer la tâche entière."}, {q: "Un appel d'outil renvoie le code postal 75001 sous forme de chaîne '75001' alors que votre schéma dit integer. Cause la plus probable ?", options: ["Le modèle ignore les schémas", "Vous avez utilisé l'analyseur de compatibilité Jinja sans passer tools= à un analyseur qui gère les arguments typés", "Le décodage MTP corrompt les nombres", "Les entiers ne sont pas pris en charge dans Qwen4"], answer: 1, explain: "L'analyseur de compatibilité conserve le texte des paramètres tel qu'écrit. Passez les mêmes schémas d'outils à un analyseur qui les prend en charge, ou convertissez les types dans votre gestionnaire."}]} />

## Sources et lectures complémentaires

- [Fiche du modèle Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) : répartition des paramètres, disposition des couches, échantillonnage, effort de raisonnement, conseils sur la longueur de sortie et la vidéo
- [README du tokenizer Qwen4](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/README-tokenizer.md) : encodage de référence contre compatibilité Jinja, différences d'identifiants de tokens, analyse des arguments d'outils typés
- [`config.json`](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/config.json) : les types de couches et les tailles de têtes derrière l'estimation du cache KV
- [Article de lancement Hugging Face : Qwen4](https://huggingface.co/blog/qwen4) : indexeur QSA, consultations PLE, recettes des moteurs, accélération MTP, débit sur H200, exemple GRPO de TRL
- [ggml-org/Qwen4-35B-A3B-GGUF](https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF) : quantifications GGUF officielles, projecteur de vision, fichiers du drafter MTP
- [Bibliothèque Ollama : qwen4](https://ollama.com/library/qwen4/tags) : tailles des tags
- [Recette vLLM](https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B) et [livre de recettes SGLang](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B)
- [heise : Qwen4 s'ouvre](https://www.heise.de/en/news/Qwen4-opens-up-Alibaba-releases-model-with-open-weights-11549776.html) : couverture de l'actualité du lancement

## Suite

- [Exécuter des modèles en local avec Ollama](/docs/models/run-models-locally-ollama) : le point de départ pratique si vous n'avez jamais servi de modèle local
- [Strata : un MoE de 125B à 94 tok/s sur une carte de 12 Go](/docs/models/strata-qwen-flash-next-gaming-gpu) : l'architecture sœur plus grande, et la facture de qualité des astuces locales agressives
- [DeepSeek, Qwen et les modèles ouverts](/docs/models/deepseek-qwen-open-models) : où se situe Qwen dans le paysage des poids ouverts

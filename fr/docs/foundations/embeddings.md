# Embeddings et recherche vectorielle

> Source: https://derob98.github.io/ailmanac/fr/docs/foundations/embeddings · AILmanac (CC BY 4.0)

Le sens sous forme de vecteur, et comment fonctionne la recherche sémantique.

<LevelBadge level="intermediate" />

Un **embedding** transforme un texte en une liste de nombres (un **vecteur**) qui capture son *sens*. Des textes de sens proche obtiennent des vecteurs proches — même s'ils ne partagent aucun mot. C'est l'astuce derrière la **recherche sémantique** et le [RAG](/docs/foundations/rag).

<Callout type="objectives" items={[
  "Se représenter un embedding comme un point dans un espace organisé de sorte que les sens proches soient voisins",
  "Distinguer la recherche par mots-clés de la recherche sémantique — et savoir pourquoi la recherche hybride l'emporte généralement",
  "Parcourir les quatre étapes d'une recherche vectorielle, du découpage en chunks à la recherche du plus proche voisin",
  "Éviter les trois erreurs qui ruinent discrètement la qualité de la recherche : mauvaises tailles de chunks, modèles d'embedding mélangés et absence de filtres de métadonnées",
  "Décider quand vous avez réellement besoin d'une base de données vectorielle et quand ce n'est pas le cas"
]} />

## L'intuition

Imaginez chaque phrase placée comme un point dans un immense espace multidimensionnel, organisé de sorte que **les sens proches soient voisins**. « Comment réinitialiser mon mot de passe ? » atterrit près de « J'ai oublié mon identifiant », loin de « la meilleure pizza de Rome ».

```mermaid
flowchart LR
  T1[reset my password] --> V1["[0.12, -0.4, ...]"]
  T2[forgot my login] --> V2["[0.11, -0.38, ...]"]
  T3[best pizza in Rome] --> V3["[-0.7, 0.2, ...]"]
  V1 -. close .- V2
  V1 -. far .- V3
```

## Recherche sémantique vs recherche par mots-clés

- **La recherche par mots-clés** fait correspondre des mots littéraux (« mot de passe » trouve « mot de passe »).
- **La recherche sémantique** fait correspondre le *sens* — « je n'arrive pas à me connecter » trouve le document de réinitialisation du mot de passe, même sans le mot « mot de passe ».

Les meilleurs résultats **combinent** souvent les deux (recherche hybride).

## Comment fonctionne une recherche vectorielle

<Steps items={[
  {
    "title": "Calculer les embeddings de vos documents et stocker les vecteurs",
    "body": "Découpez d'abord chaque document en chunks, puis calculez l'embedding de chaque chunk et stockez les vecteurs dans une base de données vectorielle. C'est l'étape que vous faites une fois, en amont."
  },
  {
    "title": "Calculer l'embedding de la requête",
    "body": "Au moment de la requête, passez la question de l'utilisateur dans le même modèle d'embedding pour qu'elle se place dans le même espace que vos chunks."
  },
  {
    "title": "Trouver les vecteurs les plus proches",
    "body": "Comparez le vecteur de la requête à ceux stockés par similarité cosinus ou par distance, et gardez les correspondances les plus proches."
  },
  {
    "title": "Renvoyer ces chunks",
    "body": "Généralement pour alimenter un RAG, où le texte récupéré devient le contexte de la réponse du modèle."
  }
]} />

## Notes pratiques

- **Le découpage compte.** Trop grand = correspondances bruitées ; trop petit = contexte perdu. Ajustez-le.
- **Utilisez toujours le même modèle d'embedding** — les vecteurs de modèles différents ne sont pas comparables.
- **Métadonnées + filtres** (date, source, type) rendent la recherche bien plus précise.
- Une base vectorielle n'est pas toujours nécessaire — pour de petits corpus, une simple recherche en mémoire suffit.

<Flashcards cards={[
  { "front": "Embedding", "back": "Une liste de nombres (un vecteur) qui représente le sens d'un texte. Des sens proches donnent des vecteurs proches, même quand les textes ne partagent aucun mot." },
  { "front": "Vecteur", "back": "La liste de nombres produite par un embedding — un point dans un immense espace multidimensionnel organisé de sorte que la proximité signifie un sens proche." },
  { "front": "Recherche par mots-clés vs recherche sémantique", "back": "La recherche par mots-clés fait correspondre des mots littéraux : « mot de passe » trouve « mot de passe ». La recherche sémantique fait correspondre le sens : « je n'arrive pas à me connecter » trouve le document de réinitialisation sans le mot « mot de passe »." },
  { "front": "Recherche hybride", "back": "Combiner recherche par mots-clés et recherche sémantique. Les meilleurs résultats viennent souvent des deux ensemble plutôt que de l'une ou l'autre seule." },
  { "front": "Chunk", "back": "L'unité en laquelle un document est découpé avant l'embedding. Trop grand, il donne des correspondances bruitées ; trop petit, il perd du contexte. C'est un paramètre à ajuster, pas une valeur par défaut à accepter." },
  { "front": "Base de données vectorielle", "back": "L'endroit où sont stockés les chunks vectorisés pour retrouver les vecteurs les plus proches au moment de la requête. Pas toujours nécessaire — pour un petit corpus, une simple recherche en mémoire suffit." },
  { "front": "Similarité cosinus / distance", "back": "La mesure utilisée pour trouver les vecteurs les plus proches de votre vecteur de requête — étape 3 d'une recherche vectorielle." },
  { "front": "Pourquoi ne pas mélanger les modèles d'embedding", "back": "Les vecteurs de modèles différents ne sont pas comparables. Calculez les embeddings des documents et des requêtes avec le même modèle, de façon cohérente." },
  { "front": "Métadonnées + filtres", "back": "Des attributs comme la date, la source et le type, stockés avec chaque vecteur. Filtrer dessus rend la recherche bien plus précise que la seule similarité." }
]} />

<Quiz questions={[
  {
    "q": "Un utilisateur cherche « je n'arrive pas à me connecter » et obtient le document de réinitialisation du mot de passe, qui n'emploie jamais l'expression « se connecter ». Qu'est-ce qui a rendu cela possible ?",
    "options": [
      "La recherche par mots-clés qui fait correspondre des mots littéraux",
      "La recherche sémantique qui fait correspondre le sens plutôt que les mots",
      "Un filtre de métadonnées sur le type de document",
      "Une taille de chunk plus grande"
    ],
    "answer": 1,
    "explain": "La recherche par mots-clés fait correspondre des mots littéraux : « se connecter » ne trouverait donc pas un document qui ne le dit jamais. La recherche sémantique compare le sens : les deux textes ont des embeddings voisins. Les meilleurs résultats combinent souvent les deux — la recherche hybride."
  },
  {
    "q": "Vous recalculez les embeddings de vos documents avec un modèle d'embedding plus récent, mais vous laissez le chemin des requêtes inchangé. Qu'est-ce qui casse ?",
    "options": [
      "Rien — les embeddings sont un format standard",
      "Seulement le découpage, qui doit être refait",
      "La qualité de la recherche, car les vecteurs de modèles différents ne sont pas comparables",
      "Seulement les filtres de métadonnées"
    ],
    "answer": 2,
    "explain": "Les vecteurs de modèles différents ne sont pas comparables — ils vivent dans des espaces différents. Documents et requêtes doivent être vectorisés avec le même modèle, de façon cohérente, ce qui implique de recalculer les deux côtés quand on change de modèle."
  },
  {
    "q": "Les chunks récupérés sont thématiquement justes mais manquent sans cesse le détail dont la réponse avait besoin. Quel réglage est le premier suspect ?",
    "options": [
      "La taille des chunks — trop petits, donc le contexte a été perdu",
      "Le fournisseur de la base de données vectorielle",
      "La similarité cosinus, qu'il faudrait remplacer par une correspondance par mots-clés",
      "Le nombre de dimensions de l'embedding"
    ],
    "answer": 0,
    "explain": "Le découpage est le bon réglage : trop grand, il donne des correspondances bruitées ; trop petit, il perd le contexte environnant dont dépendait la réponse. Des résultats pertinents sur le fond mais incomplets signalent des chunks coupés trop finement."
  }
]} />

<Callout type="takeaways" items={[
  "Un embedding, c'est le sens comme point dans l'espace — la proximité signifie un sens proche, pas des mots partagés.",
  "La recherche sémantique trouve ce que la recherche par mots-clés rate, mais la recherche hybride bat généralement l'une ou l'autre seule.",
  "Quatre étapes : vectoriser et stocker les chunks, vectoriser la requête, trouver les vecteurs les plus proches, renvoyer les chunks.",
  "Un seul modèle d'embedding, utilisé de façon cohérente des deux côtés. Les vecteurs de modèles différents ne sont pas comparables.",
  "La taille des chunks et les filtres de métadonnées font plus pour la qualité de la recherche que le choix de la base vectorielle.",
  "Pour un petit corpus, une simple recherche en mémoire suffit — une base vectorielle n'est pas une obligation."
]} />

## Pour aller plus loin

- [Génération augmentée par récupération (RAG)](/docs/foundations/rag)
- [Fine-tuning vs prompting vs RAG](/docs/foundations/finetune-vs-prompt-vs-rag)
- [Hallucinations et comment les réduire](/docs/foundations/hallucinations)

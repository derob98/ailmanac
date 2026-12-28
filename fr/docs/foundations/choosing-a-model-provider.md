# Choisir un modèle et un fournisseur

> Source: https://derob98.github.io/ailmanac/fr/docs/foundations/choosing-a-model-provider · AILmanac (CC BY 4.0)

Une façon neutre de choisir un modèle — et de lire les benchmarks avec scepticisme. Constituez une présélection à partir des classements, décidez par un bake-off sur vos propres entrées, puis pesez coût, latence, capacités, confidentialité et verrouillage sur une grille.

<LevelBadge level="intermediate" />

Comment choisir entre modèles et fournisseurs sans se perdre dans le battage ? Avec un processus simple et durable — car le classement *précis* change chaque mois, mais la *façon de choisir* ne change pas.

<Callout type="objectives" items={[
  "Lire un benchmark public comme un indice de présélection plutôt que comme un verdict, et connaître les trois raisons pour lesquelles il ne peut pas trancher votre décision",
  "Mener un bake-off sur vos propres entrées réelles — l'habitude la plus rentable dans le choix d'un modèle",
  "Noter les candidats sur les sept facteurs qui décident vraiment du résultat, pas seulement la qualité et le prix",
  "Adopter une posture par défaut qui garde le changement bon marché : milieu de gamme d'abord, modèle derrière la configuration, réévaluation planifiée",
]} />

## Lisez les benchmarks avec scepticisme

Les scores de benchmarks publics sont un indice de départ, pas un verdict :

- Ils peuvent être **truqués ou contaminés** (des données de test qui fuient dans l'entraînement).
- Ils mesurent des tâches **génériques**, pas *votre* tâche.
- De petits écarts de score comptent rarement en pratique.

Utilisez-les pour constituer une présélection, pas pour décider en dernier ressort.

## Le seul benchmark qui compte : le vôtre

Lancez une petite **[évaluation](/docs/foundations/evals)** sur une poignée de *vos entrées réelles* avec 2 à 3 modèles candidats. Cela prend quelques minutes et vous apprend ce qu'aucun classement ne peut vous dire. Ce « bake-off » est la meilleure habitude dans le choix d'un modèle.

<Steps items={[
  {title: "Présélectionner 2 à 3 candidats", body: "Utilisez les classements publics, les grilles de prix et les tableaux de capacités pour réduire le champ — et arrêtez-vous là. La présélection est tout ce à quoi sert un benchmark."},
  {title: "Rassembler une poignée de vos entrées réelles", body: "Pas d'exemples synthétiques. Prenez de vrais prompts, documents ou messages d'utilisateurs de la charge de travail que vous comptez exécuter, y compris les cas délicats qui échouent aujourd'hui."},
  {title: "Écrire ce que « bon » veut dire avant de regarder les sorties", body: "Décidez la condition de réussite à l'avance — extraction correcte, pas de refus, forme analysable, latence sous un budget. Juger après coup transforme un bake-off en simple impression."},
  {title: "Passer les mêmes entrées dans chaque candidat", body: "Même prompt, mêmes entrées, une seule variable à la fois. Conservez les sorties brutes pour pouvoir les relire quand vous n'êtes pas d'accord avec votre propre notation."},
  {title: "Noter, puis décider sur la grille ci-dessous", body: "La qualité n'est qu'une colonne sur sept. Un modèle qui gagne de peu le bake-off mais perd nettement sur le coût ou la latence n'est pas le gagnant."},
  {title: "Le relancer dès que quelque chose bouge", body: "Un nouveau modèle, un changement de prix ou une dérive de vos entrées invalide le résultat. Gardez l'évaluation sous forme de fichier relançable en quelques minutes, pas d'un après-midi ponctuel."},
]} />

<PromptCard title="Transformer une poignée d'entrées réelles en spécification de bake-off réutilisable">
{`I want to choose between these candidate models for one specific task: [list candidates].

The task: [describe it in one or two sentences].
Here are [N] real inputs from the workload, including [N] that currently fail: [paste inputs].

Help me build a small eval I can re-run:
1. Write the pass/fail condition for each input, in advance and in plain language.
2. Flag any input where "good" is ambiguous, and ask me to decide before we score.
3. Give me a single prompt to send to every candidate unchanged.
4. Propose a scoring table with one row per input and one column per candidate.
Do not rank the models yet — I will run them and bring the outputs back.`}
</PromptCard>

## Une grille de décision

Pesez ce qui compte vraiment pour votre cas d'usage :

| Facteur | À se demander |
|---|---|
| **Qualité sur votre tâche** | Le bake-off montre-t-il qu'il est assez bon ? |
| **Coût** | Le prix au jeton à votre volume ([Coût et latence](/docs/foundations/cost-and-latency)) |
| **Latence** | Assez rapide pour l'expérience visée ? |
| **Capacités** | Vision ? Contexte long ? Utilisation d'outils ? Sortie structurée ? |
| **Confidentialité/conformité** | Traitement des données, résidence, certifications ([Confidentialité](/docs/foundations/privacy)) |
| **Fiabilité et écosystème** | Disponibilité, SDK, documentation, support, parcours de migration |
| **Verrouillage** | À quel point est-il difficile de changer plus tard ? |

## Posture pratique

- **Choisissez par défaut un bon modèle de milieu de gamme** et ne montez ou ne descendez que sur preuves.
- **Abstrayez le modèle derrière la configuration**, pas des littéraux éparpillés, pour que changer tienne en une seule ligne ([Erreurs et migration](/docs/api/errors-and-rate-limits)).
- **Réévaluez périodiquement** — la frontière avance vite ; le meilleur d'aujourd'hui ne le sera peut-être pas au prochain trimestre.

(Pour les niveaux propres à Claude, voir [Choisir un modèle Claude](/docs/api/choosing-a-model).)

<Quiz questions={[
  {
    q: "Un nouveau modèle prend la tête du classement que vous suivez, avec deux points de plus que celui que vous utilisez. Que recommande cette page ?",
    options: [
      "Changer — deux points, c'est une vraie différence et le classement est la meilleure preuve disponible.",
      "L'ajouter à une présélection, puis décider par un bake-off sur vos propres entrées réelles, car de petits écarts de score comptent rarement en pratique.",
      "L'ignorer complètement, puisque les benchmarks publics sont truqués et donc sans valeur.",
      "Attendre un trimestre pour voir si le score se maintient avant toute action."
    ],
    answer: 1,
    explain: "Les benchmarks sont un indice de présélection, pas un verdict : ils peuvent être contaminés, ils mesurent des tâches génériques plutôt que les vôtres, et de petits écarts survivent rarement au contact d'entrées réelles. La réponse de la page n'est ni « changer » ni « ignorer » — c'est de laisser le classement réduire le champ et votre propre évaluation trancher."
  },
  {
    q: "Votre bake-off montre le candidat A légèrement devant le candidat B en qualité. Que manque-t-il encore avant de choisir A ?",
    options: [
      "Rien — la qualité sur votre tâche est le facteur décisif.",
      "Un échantillon plus grand, car une poignée d'entrées ne peut jamais étayer une décision.",
      "Les six autres facteurs de la grille : coût à votre volume, latence, capacités, confidentialité et conformité, fiabilité et écosystème, et verrouillage.",
      "Un second avis d'un classement public pour confirmer l'ordre."
    ],
    answer: 2,
    explain: "La qualité n'est qu'une colonne sur sept. Une courte avance en qualité peut facilement être annulée par le prix au jeton à votre volume réel, un budget de latence que l'expérience exige, une capacité manquante comme la vision ou la sortie structurée, un obstacle de conformité, ou un parcours de migration qui rend le choix coûteux à inverser."
  },
  {
    q: "Quelle pratique cette page recommande-t-elle spécifiquement pour garder un futur changement bon marché ?",
    options: [
      "Figer l'ID exact du modèle à chaque point d'appel pour que le comportement soit reproductible.",
      "Garder le modèle derrière la configuration plutôt que dans des littéraux éparpillés, pour que changer tienne en une ligne.",
      "Choisir le fournisseur au plus grand écosystème, puisque le verrouillage est inévitable.",
      "Toujours choisir par défaut le modèle le plus capable du haut de gamme pour ne jamais avoir à monter."
    ],
    answer: 1,
    explain: "La posture a trois volets : choisir par défaut un bon modèle de milieu de gamme et ne bouger que sur preuves, abstraire le modèle derrière la configuration pour que changer tienne en une ligne, et réévaluer périodiquement car la frontière avance. Le verrouillage est explicitement un facteur de la grille précisément parce que c'est un coût que vous choisissez."
  }
]} />

<Callout type="takeaways" items={[
  "Les classements constituent une présélection. Votre propre évaluation prend la décision.",
  "Un bake-off sur une poignée d'entrées réelles prend quelques minutes et vous apprend ce qu'aucun benchmark public ne peut dire.",
  "Décidez ce que « bon » veut dire avant de lire la moindre sortie, sinon le bake-off devient une simple impression.",
  "La qualité est un facteur sur sept — coût, latence, capacités, confidentialité, fiabilité et verrouillage décident aussi des résultats.",
  "Milieu de gamme par défaut, modèle derrière la configuration, réévaluation planifiée : cette posture garde chaque choix ultérieur bon marché.",
]} />

## Pour aller plus loin

- [Claude vs ChatGPT, Gemini et Copilot](/docs/foundations/claude-vs-others)
- [Évaluer la qualité d'une IA (évaluations)](/docs/foundations/evals)
- [Compromis coût et latence](/docs/foundations/cost-and-latency)
- [Comment lire un benchmark d'IA sans se faire piéger](/docs/models/reading-ai-benchmarks) — la version longue du scepticisme par lequel cette page s'ouvre

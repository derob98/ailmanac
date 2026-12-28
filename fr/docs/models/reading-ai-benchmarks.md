# Comment lire un benchmark d'IA sans se faire berner

> Source: https://derob98.github.io/ailmanac/fr/docs/models/reading-ai-benchmarks · AILmanac (CC BY 4.0) · last verified 2026-10-05

Chaque annonce de lancement commence par un chiffre de benchmark. Presque aucune ne dit les trois choses qui décident de sa signification : quel échafaudage l'a produit, sur combien d'essais il est moyenné, et si le modèle avait déjà vu les réponses. Un manuel de lecture pour SWE-bench, SWE-bench Verified, SWE-bench Pro et les classements d'arène — avec les propres notes de bas de page des fournisseurs comme preuves.

<LevelBadge level="intermediate" />

AILmanac cite des chiffres de benchmarks sur des dizaines de pages de modèles. Il en va de même pour chaque annonce de lancement, chaque tableau comparatif et chaque fil « nous battons la frontière ». Presque aucun ne dit les trois choses qui décident de ce qu'un chiffre signifie : **quel échafaudage l'a produit, sur combien d'essais il est moyenné, et si le modèle avait déjà lu les réponses.**

Ces trois points ne sont pas des chicanes. Dans un exemple publié ci-dessous, les mêmes poids de modèle obtiennent **77,2 % et 82,0 %** sur les 500 mêmes problèmes — l'écart de 4,8 points tient entièrement au harnais. Dans un autre, des modèles de pointe qui résolvent **plus de 70 %** d'un benchmark de code en résolvent **environ 23 %** d'un benchmark plus difficile construit à partir du même type de tâche. Aucun des deux écarts n'est un mensonge. Les deux sont invisibles si vous ne lisez que le titre.

Cette page est le manuel pour lire le chiffre plutôt que le titre.

<Callout type="objectives" items={[
  "Savoir ce que mesure littéralement un score SWE-bench — et ce que « Verified » a vérifié",
  "Séparer le modèle de l'échafaudage, en utilisant la propre note méthodologique d'un fournisseur comme preuve",
  "Repérer la décote de contamination : pourquoi un benchmark plus difficile construit sur du code inédit fait chuter les scores de dizaines de points",
  "Lire les chiffres « high compute » et « best-of-n » pour ce qu'ils sont : un autre produit, à un autre prix",
  "Appliquer une liste de six questions à n'importe quelle affirmation de benchmark en moins de deux minutes",
  "Savoir quand un benchmark est saturé et a cessé de vous apprendre quoi que ce soit"
]} />

<VerifyNote lastVerified="2026-10-05" source="https://www.swebench.com/original.html">
Les faits de construction des benchmarks viennent des pages des mainteneurs eux-mêmes : [SWE-bench](https://www.swebench.com/original.html) (2 294 instances, 12 dépôts Python) et [SWE-bench Verified](https://www.swebench.com/verified.html) (500 instances, construit avec OpenAI). La méthodologie d'échafaudage et de calcul au moment du test est citée d'après l'[annonce de Claude Sonnet 4.5 d'Anthropic](https://www.anthropic.com/news/claude-sonnet-4-5) — ce modèle est désormais dépassé, mais la note est citée ici comme un **artefact méthodologique**, pas comme un score actuel ; voir [Modèles et tarifs](/docs/whats-new/models-and-pricing) pour ce qui est actuel. Les chiffres de SWE-bench Pro viennent de l'[annonce de Scale](https://scale.com/blog/swe-bench-pro) et de l'[article SWE-Bench Pro](https://arxiv.org/abs/2509.16941), et sont des **chiffres du moment du lancement pour les modèles testés alors** — voir le [classement en ligne](https://labs.scale.com/leaderboard/swe_bench_pro) pour la situation actuelle. L'article d'OpenAI [*Why we no longer evaluate SWE-bench Verified*](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) bloque la récupération automatisée ; il n'est cité ici que pour son titre et sa position annoncée.
</VerifyNote>

## Ce que mesure littéralement un score SWE-bench

Commençons par la mécanique, car la mécanique est la réserve.

SWE-bench a été construit en explorant les pull requests et issues de **12 dépôts Python populaires**, produisant **2 294 instances de tâche**. Chaque instance donne à un modèle une description d'issue et un instantané du dépôt. Le modèle écrit un correctif. Le correctif est noté en exécutant des tests qui **échouaient avant la vraie correction et passaient après** — l'ensemble « Fail-to-Pass ».

Un score SWE-bench est donc cette phrase et rien de plus :

> *Étant donné un texte d'issue et un dépôt, le système a produit un diff qui fait passer un ensemble précis de tests cachés du rouge au vert.*

Notez tout ce que cette phrase **n'**affirme **pas**. Pas que le correctif est celui qu'un mainteneur fusionnerait. Pas qu'il est lisible, minimal ou sûr. Pas qu'il évite de casser quelque chose qu'aucun test ne couvre. Pas qu'un humain aurait accepté la pull request. Le benchmark est un *oracle de suite de tests*, et les suites de tests sont une spécification incomplète de la correction — c'est la même raison pour laquelle le [détournement de récompense dans les agents de code](/docs/frontiers/reward-hacking-in-coding-agents) est un problème bien réel et non théorique.

### Ce que « Verified » a réellement vérifié

**SWE-bench Verified** est un sous-ensemble de 500 instances de l'original, créé en collaboration avec OpenAI. Des annotateurs humains ont examiné chaque instance pour confirmer trois choses : la description du problème est claire, le correctif de test est correct, et la tâche est résoluble à partir des informations données.

Lisez bien cette liste. Verified a corrigé **les défauts propres du benchmark** — issues sous-spécifiées, correcteurs défaillants, tâches impossibles. C'est une garantie de propreté, pas de difficulté ni de réalisme. « Verified » dans le nom fait entendre aux gens « validé comme mesure de la capacité d'ingénierie ». Cela veut dire « nous avons vérifié que ces 500 questions ont une réponse et sont correctement corrigées ».

<Callout type="key">
**Verified = les questions sont équitables. Pas : les questions sont difficiles, représentatives ou inédites.** Ce sont trois propriétés distinctes, et les deux sections suivantes portent sur celles que Verified n'a jamais revendiquées.
</Callout>

## La taxe de l'échafaudage : le chiffre est un score de système, pas de modèle

C'est la chose la plus utile de cette page, et la preuve est la propre note de bas de page d'un fournisseur.

Quand Anthropic a publié Claude Sonnet 4.5, la note méthodologique indiquait que tous les résultats de Claude utilisaient **« un échafaudage simple avec deux outils — bash et édition de fichiers par remplacement de chaînes »**. Le chiffre phare SWE-bench Verified de **77,2 %** a été produit **sans calcul au moment du test, moyenné sur 10 essais, avec un budget de réflexion de 200K, sur l'ensemble complet de 500 problèmes.**

Le même article rapportait un second chiffre : **82,0 %**, en « high compute ». Cette configuration échantillonne plusieurs tentatives en parallèle, écarte les correctifs qui cassent les tests de régression visibles (échantillonnage par rejet), puis utilise un modèle de notation interne pour choisir le meilleur survivant.

Mêmes poids. Mêmes 500 problèmes. **+4,8 points par le seul harnais.**

```mermaid
flowchart LR
  M["Model weights<br/>(the thing you license)"] --> S["Scaffold<br/>bash + string-replace edit"]
  S --> T["Trial policy<br/>10 runs, averaged"]
  T --> B["Thinking budget<br/>200K tokens"]
  B --> N1["77.2%<br/>reported baseline"]
  B --> P["Parallel sampling"]
  P --> R["Reject patches that<br/>break visible tests"]
  R --> J["Internal scoring model<br/>picks best survivor"]
  J --> N2["82.0%<br/>'high compute'"]
```

Quatre conséquences en découlent, et elles se généralisent bien au-delà de cet exemple.

**1. Une ligne de classement est un agent, pas un modèle.** Deux soumissions des mêmes poids avec des échafaudages différents sont des systèmes différents. Quand un tableau comparatif met le modèle A à 74 % à côté du modèle B à 71 %, et que les lignes viennent de harnais différents, le tableau a mesuré les harnais au moins autant que les modèles. [Les CLI d'agents de code comparées](/docs/models/coding-agent-clis-compared) existent parce que le harnais est une variable de premier plan.

**2. Les chiffres « high compute » sont un autre produit à un autre prix.** Un best-of-n avec vérificateur, c'est n exécutions d'inférence plus une passe de notation. Si le chiffre phare d'un fournisseur est celui en high compute, le prix à payer pour le reproduire est à peu près n fois le prix évident. Demandez toujours à quel chiffre correspond la page de tarifs. [Pourquoi les agents brûlent des tokens](/docs/models/why-agents-burn-tokens) est le versant coût de la même arithmétique.

**3. L'échantillonnage par rejet demande un signal que vous n'avez peut-être pas.** « Écarter les correctifs qui cassent les tests de régression visibles » fonctionne sur SWE-bench parce que chaque instance fournit une suite de tests. Sur votre base de code, cette étape ne vaut que ce que valent vos tests. Un score high compute mesure en partie *la couverture de tests du benchmark*, transplantée dans l'agent sous forme de filtre.

**4. La politique de moyenne est déterminante.** « Moyenné sur 10 essais » est un choix honnête qui coûte des points — les exécutions agentiques ont une forte variance, et un seul meilleur-de-10 se lirait plus haut. Un article qui rapporte une exécution et un article qui rapporte une moyenne sur 10 essais ne sont pas comparables, et la différence est rarement dans le titre.

<Callout type="warning">
Quand un score n'a ni échafaudage indiqué, ni nombre d'essais, ni convention pass@k, ce n'est pas une mesure reproductible — c'est du marketing avec une virgule. C'est vrai que le chiffre flatte Claude ou n'importe quoi d'autre.
</Callout>

## La décote de contamination

La deuxième variable invisible : le modèle a-t-il vu les réponses ?

SWE-bench a été assemblé à partir de l'historique public de GitHub. L'historique public de GitHub est de la donnée d'entraînement. Pour tout benchmark construit ainsi, il n'existe aucun moyen propre de prouver qu'un modèle résout la tâche plutôt que de se rappeler la correction fusionnée. La position d'OpenAI est désormais explicite dans un article intitulé [*Why we no longer evaluate SWE-bench Verified*](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/).

**SWE-Bench Pro** est la réponse structurelle. Scale a construit **1 865 tâches sur 41 dépôts activement maintenus**, délibérément sélectionnés pour que le recouvrement avec les jeux d'entraînement soit improbable par construction :

| Sous-ensemble | Dépôts | Comment la contamination est évitée |
| --- | --- | --- |
| Public | 11 | Licence copyleft forte (famille GPL) — juridiquement délicat à entraîner dessus |
| Mis de côté | 12 | Publié comme benchmark, retenu de la version ouverte |
| Commercial | 18 | Bases de code privées sous accords de partenariat ; jamais publiques |

Les tâches sont aussi plus difficiles à dessein : des problèmes qui prennent aux ingénieurs professionnels **de quelques heures à plusieurs jours**, couvrant typiquement plusieurs fichiers.

Le résultat au lancement est le chiffre à retenir. Des modèles de pointe obtenant **plus de 70 %** sur SWE-bench Verified ont atterri autour de **23 %** sur l'ensemble public de SWE-bench Pro — et *encore moins* sur le sous-ensemble commercial, où le code n'avait manifestement jamais été public :

| Modèle (tel que testé au lancement) | SWE-bench Pro, public | SWE-bench Pro, commercial |
| --- | --- | --- |
| OpenAI GPT-5 | 23,3 % | 14,9 % |
| Claude Opus 4.1 | 23,1 % | 17,8 % |

Ces modèles sont depuis longtemps dépassés — l'enjeu n'est pas la ligne, c'est la **forme**. Même famille de tâche, même mécanisme de notation, deux choix de conception changés (code inédit, horizon plus long), et le chiffre chute de dizaines de points. La chute du public au commercial *au sein du même* benchmark est le signal de contamination publié le plus propre, car elle maintient la difficulté de la tâche à peu près fixe et ne fait varier que la possibilité que le code ait servi à l'entraînement.

<Callout type="tip">
**L'habitude portable :** quand deux benchmarks mesurent « la même chose » et divergent de 40 points, le désaccord est l'information. Demandez quel choix de conception diffère — données inédites, horizon plus long, correcteur plus strict — et supposez que *votre* base de code ressemble au plus difficile. Votre dépôt est privé, durable et sous-testé ; il ressemble bien plus au sous-ensemble commercial qu'à une célèbre issue Django de 2021.
</Callout>

## Saturation : quand un benchmark cesse de porter de l'information

Un benchmark où les meilleurs se regroupent dans les 90 et quelques n'arrive plus à les séparer. L'écart restant est dominé par le bruit du correcteur, les différences d'échafaudage et la poignée d'instances aux spécifications ambiguës.

L'indice utile est une **variante plus difficile appariée**. Dans le tableau de lancement d'[Ember-1](/docs/models/ember-1-reasoning-token-efficiency), les mêmes modèles qui obtiennent 80 à 93 % sur SWE-bench Verified obtiennent **6,7 à 21,3 %** sur SWE-Interact, qui exige de poser des questions à l'utilisateur en cours de tâche. L'une de ces deux colonnes mesure encore quelque chose. Quand vous voyez un titre dans les 90 et quelques, votre premier réflexe est de trouver le chiffre apparié qui n'est pas dans les 90 — c'est là que se situe l'écart de capacité vivant, et c'est le même phénomène que décrit [l'écart capacité–fiabilité](/docs/frontiers/the-capability-reliability-gap) du côté du déploiement.

### Et sur les classements de préférence humaine

Les classements de type arène ont le problème miroir. Le vote humain par paires récompense de façon fiable les réponses **plus longues et plus fortement mises en forme**, indépendamment de leur exactitude. C'est pourquoi LMArena publie une vue distincte **à style contrôlé** qui corrige statistiquement la longueur de réponse et la structure markdown. Si vous citez un rang d'arène, citez de quelle vue il vient — les deux ordres ne sont pas les mêmes, et celui qui n'est pas contrôlé mesure en partie la verbosité.

## Six questions, deux minutes

<Steps items={[
  {
    title: "Quel benchmark, et quelle variante ?",
    body: "SWE-bench, Verified, Lite, Multimodal, Multilingual et Pro sont des jeux de données différents, de tailles et de difficultés différentes. Un chiffre sans variante est illisible. « SWE-bench 74 % » peut vouloir dire quatre choses incompatibles."
  },
  {
    title: "Quel échafaudage l'a produit ?",
    body: "Quels outils, combien de tours, quel budget de réflexion, une récupération éventuelle ? Si l'article ne le dit pas, le chiffre n'est pas reproductible. La divulgation d'Anthropic d'un échafaudage à deux outils bash plus remplacement de chaînes est la norme à imposer à tout le monde — y compris à Anthropic."
  },
  {
    title: "Une exécution ou une moyenne — et pass@1 ou best-of-n ?",
    body: "Les évaluations agentiques ont une forte variance. Une moyenne sur 10 essais et une seule exécution chanceuse diffèrent de plusieurs points sur le même système. « High compute », « best-of-n », « avec vérificateur » et « calcul parallèle au moment du test » veulent tous dire : cela coûte n fois plus que vous ne le pensez."
  },
  {
    title: "Les réponses pourraient-elles être dans les données d'entraînement ?",
    body: "Construit à partir de l'historique public de GitHub avant la date limite du modèle ? Supposez un rappel partiel. Préférez les benchmarks avec sous-ensembles mis de côté ou privés, et pondérez au plus haut le score du sous-ensemble privé — c'est le substitut le plus proche de votre propre dépôt inédit."
  },
  {
    title: "Qui l'a exécuté ?",
    body: "Exécuté par le fournisseur sur des benchmarks choisis par lui est un signal légitime et faible. Cherchez le même modèle sur un classement indépendant à harnais fixe. Quand les chiffres du fournisseur et ceux de l'indépendant divergent, l'écart est généralement l'échafaudage."
  },
  {
    title: "Est-il saturé, et quel est le chiffre difficile apparié ?",
    body: "Si les cinq premiers sont à moins de trois points près du plafond, le classement est du bruit. Trouvez la variante plus difficile appariée — interactive, à horizon long, à dépôt privé — et lisez plutôt cette colonne."
  }
]} />

## Interroger une annonce de lancement

Collez la section de benchmarks d'un fournisseur et faites faire l'étape 2 au modèle. L'enjeu n'est pas le résumé ; c'est la liste de ce qui **manque explicitement**.

<PromptCard title="Audit d'une affirmation de benchmark">
{`You are auditing a benchmark claim for reproducibility. Here is the benchmark section of a model launch post:

<launch_post>
[PASTE THE BENCHMARK SECTION AND ALL FOOTNOTES]
</launch_post>

For each benchmark number reported, produce a row with:
- benchmark name and exact variant (e.g. SWE-bench Verified, 500 instances)
- the score, and whether it is pass@1, best-of-n, or an average of k trials
- the scaffold: tools available, turn limit, thinking/reasoning budget, retrieval
- whether any test-time-compute technique was used (parallel sampling, rejection
  sampling against visible tests, a verifier or scoring model)
- who ran the eval: the vendor, or an independent party with a fixed harness

Then output two lists:
1. NOT STATED — every field above that the post does not disclose.
2. COMPARABILITY RISKS — specific reasons a reader could not place these numbers
   next to another vendor's numbers for the same benchmark.

Do not estimate or infer missing values. If the post does not say it, it goes in
list 1. Quote the footnote text you relied on for each field you did fill in.`}
</PromptCard>

Lancez le même prompt sur les annonces de deux fournisseurs pour le même benchmark et les risques de comparabilité écrivent en général d'eux-mêmes la ligne de réserve du tableau comparatif.

## Erreurs courantes

| Erreur | Pourquoi elle trompe | Que faire à la place |
| --- | --- | --- |
| Traiter une ligne de classement comme un score de modèle | C'est un modèle **plus** un échafaudage, une politique d'essais et un budget de calcul | Ne comparer les lignes qu'au sein d'un harnais fixe, ou comparer honnêtement des systèmes entiers |
| Mettre le chiffre high compute du fournisseur A à côté du pass@1 du fournisseur B | L'un est n exécutions d'inférence avec un vérificateur ; l'autre est une exécution | Aligner la convention de calcul, ou étiqueter l'asymétrie |
| Lire « Verified » comme « validé comme réaliste » | Il a vérifié que les questions ont une réponse et sont correctement corrigées | L'utiliser comme jeu de données propre, pas comme preuve de capacité réelle |
| Citer un score proche du plafond comme preuve d'avance | Les benchmarks saturés classent du bruit | Citer la variante plus difficile appariée |
| Supposer qu'un benchmark issu de GitHub public est non contaminé | Les données précèdent la date limite et sont dans l'exploration | Préférer les sous-ensembles mis de côté ou privés ; les pondérer au plus haut |
| Extrapoler un score de benchmark à votre dépôt | Votre code est privé, durable et peu testé | Construire une petite évaluation sur vos propres tâches — voir [Évaluer votre agent IA](/docs/playbooks/evaluating-agents) |
| Citer un rang d'arène sans la vue | Le vote par paires non contrôlé récompense en partie la longueur et la mise en forme | Dire s'il s'agit du classement à style contrôlé |

La dernière ligne est celle qui compte le plus en pratique. Un benchmark publié répond à « ce modèle est-il bon sur ce benchmark ». La question que vous avez réellement est « ce modèle est-il bon pour mon travail », et le seul instrument pour cela est une évaluation sur vos propres tâches. [Les évaluations](/docs/power-user/evals) expliquent comment en construire une ; vingt de vos vrais tickets, notés selon une grille que vous avez écrite, l'emportent sur tous les classements de cette page pour votre décision.

<Quiz questions={[
  {
    q: "Un fournisseur annonce 82,0 % sur SWE-bench Verified en « high compute », décrit comme un échantillonnage parallèle, l'écartement des correctifs qui cassent les tests de régression visibles, puis un modèle de notation interne choisissant le meilleur survivant. Son chiffre à échafaudage simple sur les mêmes 500 problèmes est de 77,2 %. Que mesure l'écart de 4,8 points ?",
    options: [
      "Une meilleure version des poids du modèle",
      "Le harnais : des exécutions d'inférence supplémentaires plus un vérificateur, pas un changement du modèle",
      "Du bruit de mesure entre deux exécutions",
      "La différence entre SWE-bench et SWE-bench Verified"
    ],
    answer: 1,
    explain: "Mêmes poids, mêmes 500 problèmes. L'écart est entièrement du calcul au moment du test — n tentatives en parallèle, échantillonnage par rejet contre les tests visibles, et un modèle de notation pour sélectionner. C'est un autre produit à environ n fois le coût, et il dépend d'un signal de test que votre propre dépôt n'a peut-être pas."
  },
  {
    q: "Sur SWE-bench Pro au lancement, Claude Opus 4.1 a résolu 23,1 % du sous-ensemble public mais 17,8 % du sous-ensemble commercial — des bases de code privées jamais publiques. Pourquoi la chute du public au commercial est-elle la plus informative des deux chiffres ?",
    options: [
      "Les tâches commerciales sont bien plus longues, donc la chute mesure la longueur de contexte",
      "Elle maintient la conception des tâches à peu près fixe et fait surtout varier la possibilité que le code ait été dans les données d'entraînement",
      "Le sous-ensemble commercial utilise un correcteur plus strict que le public",
      "Les dépôts privés ont une moins bonne couverture de tests, donc la notation est plus sévère"
    ],
    answer: 1,
    explain: "Les deux sous-ensembles sont le même benchmark, même construction, même notation. Ce qui change surtout, c'est la possibilité que le dépôt ait pu être exploré dans les données d'entraînement — ce qui fait de l'écart le signal de contamination publié le plus propre, et du score commercial le meilleur substitut pour votre propre dépôt privé."
  },
  {
    q: "Qu'a réellement garanti l'annotation humaine derrière SWE-bench Verified ?",
    options: [
      "Que les 500 tâches sont représentatives du vrai travail d'ingénierie en production",
      "Que les 500 tâches sont plus difficiles que le reste de SWE-bench",
      "Que les descriptions de problèmes sont claires, que les correctifs de test sont corrects et que les tâches sont résolubles à partir des informations données",
      "Qu'aucune des 500 tâches n'apparaît dans les données d'entraînement d'un modèle"
    ],
    answer: 2,
    explain: "Verified a corrigé les défauts propres du benchmark — issues sous-spécifiées, correcteurs incorrects, tâches irrésolubles. C'est une garantie de propreté. Elle ne dit rien de la difficulté, du réalisme ni de la contamination, et ces trois points sont des propriétés distinctes."
  }
]} />

<Flashcards cards={[
  { front: "SWE-bench, en une ligne", back: "2 294 instances de tâche explorées à partir de pull requests et d'issues de 12 dépôts Python populaires. Un modèle reçoit une issue et un instantané de dépôt ; son correctif est noté selon que les tests « Fail-to-Pass » passent du rouge au vert." },
  { front: "Ce que SWE-bench Verified a vérifié", back: "500 instances de l'original, examinées avec OpenAI par des annotateurs humains pour confirmer que la description du problème est claire, que le correctif de test est correct et que la tâche est résoluble. Une garantie de propreté — pas de difficulté, de réalisme ni d'absence de contamination." },
  { front: "La taxe de l'échafaudage", back: "Une ligne de classement est un modèle PLUS son harnais. La méthodologie publiée d'Anthropic montre les mêmes poids à 77,2 % (échafaudage simple à deux outils, moyenne sur 10 essais, sans calcul au moment du test) et à 82,0 % (« high compute » : échantillonnage parallèle, rejet contre les tests visibles, modèle de notation interne) sur les 500 mêmes problèmes." },
  { front: "Ce que coûte vraiment « high compute » / best-of-n", back: "n exécutions d'inférence plus une passe de vérification. Si le chiffre phare est celui en high compute, le reproduire coûte environ n fois le prix évident — et l'étape de rejet demande un signal de test que votre propre base de code n'a peut-être pas." },
  { front: "SWE-bench Pro", back: "1 865 tâches sur 41 dépôts activement maintenus, réparties en 11 publics (copyleft fort) / 12 mis de côté / 18 commerciaux sous accords de partenariat. Les tâches prennent aux ingénieurs professionnels de quelques heures à plusieurs jours et couvrent généralement plusieurs fichiers. Construit pour que le recouvrement avec les jeux d'entraînement soit improbable par construction." },
  { front: "La décote de contamination", back: "Au lancement, des modèles au-dessus de 70 % sur SWE-bench Verified obtenaient environ 23 % sur l'ensemble public de SWE-bench Pro et moins sur son ensemble commercial (GPT-5 23,3 % → 14,9 % ; Opus 4.1 23,1 % → 17,8 %). La chute public-commercial au sein du même benchmark est le signal de contamination publié le plus propre." },
  { front: "Saturation d'un benchmark — l'indice", back: "Des meilleurs regroupés près du plafond à quelques points près signifient que le classement est du bruit. Trouvez la variante plus difficile appariée : les modèles à 80–93 % sur SWE-bench Verified obtiennent 6,7–21,3 % sur SWE-Interact. La colonne non saturée est celle qui porte encore de l'information." },
  { front: "Le contrôle de style de l'arène", back: "Le vote humain par paires récompense les réponses plus longues et plus mises en forme indépendamment de leur exactitude ; LMArena publie donc un classement à style contrôlé qui corrige la longueur et le markdown. Indiquez toujours de quelle vue vient un rang cité." },
  { front: "Les six questions", back: "Quelle variante ? Quel échafaudage ? Une exécution ou une moyenne, pass@1 ou best-of-n ? Les réponses pourraient-elles être dans les données d'entraînement ? Qui l'a exécuté ? Est-il saturé — et quel est le chiffre difficile apparié ?" }
]} />

<Callout type="takeaways" items={[
  "Un score de benchmark est un score de système. Modèle + échafaudage + politique d'essais + budget de calcul. L'écart publié de 77,2 % contre 82,0 % sur des problèmes identiques en est la preuve.",
  "« Verified » veut dire que les questions sont équitables, pas qu'elles sont difficiles, réalistes ou inédites. Trois propriétés distinctes, un seul mot rassurant.",
  "Les benchmarks issus de GitHub public ne peuvent pas prouver que le modèle ne se souvient pas. Pondérez au plus haut les sous-ensembles mis de côté et privés — ils sont le substitut le plus proche de votre dépôt.",
  "Un désaccord de 40 points entre deux benchmarks mesurant « la même chose » est l'information, pas une erreur. Trouvez le choix de conception qui diffère.",
  "Les scores proches du plafond classent du bruit. Lisez toujours plutôt la variante plus difficile appariée.",
  "Aucun benchmark publié ne répond à votre vraie question. Vingt de vos propres tickets avec une grille battent tous les classements d'ici."
]} />

## Suite

- [Évaluer votre agent IA](/docs/playbooks/evaluating-agents) — le guide pour construire l'évaluation qui répond réellement à votre question, puisqu'aucun benchmark public ne le fera
- [Le modèle a-t-il été dégradé ? Comment le savoir vraiment](/docs/models/is-the-model-nerfed) — la même rigueur de mesure appliquée à l'autre question courante, avec un protocole à plan apparié que vous pouvez exécuter
- [Les CLI d'agents de code comparées](/docs/models/coding-agent-clis-compared) — le harnais comme variable de premier plan, ce que dit précisément la taxe de l'échafaudage

## Sources et lectures complémentaires

- [SWE-bench](https://www.swebench.com/original.html) — construction (2 294 instances, 12 dépôts Python) et mécanisme de notation Fail-to-Pass
- [SWE-bench Verified](https://www.swebench.com/verified.html) — le sous-ensemble de 500 instances construit avec OpenAI, et ce que l'annotation humaine a exactement vérifié
- [Introducing Claude Sonnet 4.5 — Anthropic](https://www.anthropic.com/news/claude-sonnet-4-5) — la note méthodologique citée ici : échafaudage à deux outils, moyenne sur 10 essais, budget de réflexion de 200K, et ce qu'ajoute « high compute »
- [SWE-Bench Pro: Can AI Agents Solve Long-Horizon Software Engineering Tasks? — arXiv 2509.16941](https://arxiv.org/abs/2509.16941) — 1 865 tâches, 41 dépôts, la répartition public / mis de côté / commercial
- [SWE-Bench Pro: Raising the Bar for Agentic Coding — Scale](https://scale.com/blog/swe-bench-pro) — la stratégie contre la contamination (copyleft plus code commercial privé) et les résultats public contre commercial au lancement
- [Classement SWE-Bench Pro — Scale](https://labs.scale.com/leaderboard/swe_bench_pro) — la situation actuelle, quand les chiffres de lancement ci-dessus seront de l'histoire
- [Why we no longer evaluate SWE-bench Verified — OpenAI](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) — cité pour sa position annoncée ; la page bloque la récupération automatisée
- [Classement LMArena](https://lmarena.ai/leaderboard) — comparer les vues par défaut et à style contrôlé des mêmes modèles
- Voir aussi : [Les évaluations](/docs/power-user/evals) · [Le détournement de récompense dans les agents de code](/docs/frontiers/reward-hacking-in-coding-agents) · [L'écart capacité–fiabilité](/docs/frontiers/the-capability-reliability-gap) · [Pourquoi les agents brûlent des tokens](/docs/models/why-agents-burn-tokens)

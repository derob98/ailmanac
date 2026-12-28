# L'érosion du code : pourquoi votre agent casse ce qu'il a déjà construit

> Source: https://derob98.github.io/ailmanac/fr/docs/frontiers/code-erosion-slopcodebench · AILmanac (CC BY 4.0) · last verified 2026-10-21

SlopCodeBench ne demande plus si un agent sait résoudre une tâche, mais ce qui se passe quand la spécification change cinq fois. Les réponses sont gênantes : aucun agent n'a jamais terminé un seul problème de bout en bout, 82 à 88 % des tests en échec au dernier point de contrôle sont des régressions et non la nouvelle exigence, et dans les campagnes d'octobre 2026 l'effort xhigh a coûté 2,11 à 4,22 fois plus que medium alors qu'Opus 5.5 y a franchi MOINS de points de contrôle. Et le constat qui devrait changer votre façon de rédiger vos prompts : des consignes explicites de qualité ont amélioré le premier commit sans rien changer à la dégradation.

<LevelBadge level="advanced" />

Presque tous les benchmarks de programmation dont vous avez entendu parler posent la même question : *face à une tâche, l'agent sait-il la résoudre ?* Un prompt, un correctif, un verdict. Ce protocole est pratique et il masque le mode de défaillance qui vous coûte réellement de l'argent, car un vrai logiciel n'est jamais écrit une seule fois. La spécification bouge. Vous étendez ce que vous avez construit la semaine dernière. Et la question intéressante n'est pas de savoir si l'agent sait écrire la fonctionnalité — c'est **ce que l'agent fait au code qui fonctionnait déjà.**

[SlopCodeBench](https://www.scbench.ai) existe pour mesurer exactement cela, et les résultats sont pires que ce que le discours ambiant laisse croire. Selon les mots de l'article : *« Le développement logiciel est itératif, pourtant les benchmarks de programmation agentique masquent les problèmes de conception par leur protocole en un seul essai. »*

Deux choses en font un sujet de page cette semaine. D'abord, un rapport de campagne tiers — *« SlopCodeBench 10/2026 – Opus 5.5, Astra wins overall, xhigh considered harmful »* — a atteint **260 points et 101 commentaires** sur Hacker News le 15 octobre 2026, après un billet à 405 points sur le même benchmark en juillet. Ensuite, presque personne ne cite les chiffres qui comptent le plus. Le titre a circulé ; la statistique des régressions, le calcul du coût par réussite et l'inversion propreté/exactitude, non.

<Callout type="objectives" items={[
  "Expliquer ce que SlopCodeBench mesure et que les benchmarks de type SWE-bench ne peuvent structurellement pas mesurer : le raffinement itératif de la spécification, avec des tests de régression reportés à chaque point de contrôle",
  "Lire correctement les deux taux de réussite : strict et core classent les mêmes dix campagnes presque à l'inverse, et celui que vous citez désigne votre vainqueur",
  "Retrouver la statistique que les rapports enfouissent : entre 82 % et 88 % des tests en échec au dernier point de contrôle sont des régressions, pas la nouvelle exigence",
  "Chiffrer l'effort honnêtement : chaque campagne medium a battu chaque campagne xhigh sur le coût par point de contrôle franchi, avec un écart de 9,7 fois entre la meilleure et la pire",
  "Tenir ensemble deux constats sans sourciller : Opus 5.5 en xhigh a écrit un code nettement plus propre et franchi moins de points de contrôle que le même modèle en medium",
  "Appliquer le résultat le plus actionnable de l'article : dire à un agent d'écrire du code propre a amélioré son premier commit jusqu'à un tiers et n'a pas changé du tout la courbe de dégradation",
]} />

<VerifyNote lastVerified="2026-10-21" source="https://arxiv.org/abs/2603.24755">
Deux sources distinctes, d'auteurs différents, sont utilisées ici et ne doivent pas être mélangées. Le **benchmark et les constats au niveau de l'article** (36 problèmes, 196 points de contrôle, les taux d'érosion de 77 % / 75,5 %, la comparaison 2,3× / 2,0× avec 473 dépôts réels) viennent d'Orlanski et al., arXiv 2603.24755, soumis le 25 mars 2026 et révisé le 7 mai 2026. Les **chiffres par modèle** viennent du rapport de campagne d'octobre 2026 de HumanLayer — une série d'exécutions ultérieure et indépendante réalisée par un tiers, explicitement **une exécution par configuration modèle-effort**. Les classements et les versions de modèles évoluent ; revérifiez les deux avant de citer.
</VerifyNote>

## Ce que fait réellement le benchmark

L'unité de travail de SlopCodeBench n'est pas une tâche, c'est une **trajectoire**. Un agent reçoit un problème, écrit une solution, puis reçoit une nouvelle exigence et doit modifier son *propre code existant*. Et on recommence. Les spécifications évoluent de façon à imposer des décisions d'architecture tout en laissant ouverts les détails d'implémentation, et — c'est le mécanisme qui fait mal — **les tests des points de contrôle précédents sont reportés**. Pour franchir un point de contrôle, il faut satisfaire la nouvelle exigence *et* garder fonctionnelles toutes les précédentes.

L'échelle, d'après l'article : **36 problèmes** décomposés en **196 points de contrôle** au total, avec **15 agents de programmation** évalués sur des familles de modèles ouverts et fermés.

Deux métriques en sortent :

- **Réussite stricte** (strict pass) : tous les tests passent, y compris chaque test de régression de chaque point de contrôle antérieur.
- **Réussite core** : la barre plus souple, qui donne du crédit pour la satisfaction de l'exigence courante.

Et l'article nomme les deux modes de dégradation qu'il suit. L'**érosion structurelle** est la concentration de la complexité : le code qui caille en quelques endroits surchargés. La **verbosité** est la multiplication du code redondant. Ce sont des mesures, pas des impressions.

### Le résultat qui devrait faire la une

D'après l'article : **aucun agent n'a entièrement résolu un seul problème de bout en bout.** Pas un des 15, pas un des 36 problèmes. Le meilleur agent a atteint **14,8 % des points de contrôle**.

L'érosion structurelle a augmenté dans **77 % des trajectoires** ; la verbosité dans **75,5 %**. Comparé à un corpus de **473 dépôts open source**, le code écrit par les agents présentait **2,3 fois plus de verbosité** et **2,0 fois plus d'érosion**.

L'affirmation de base n'est donc pas « les agents écrivent un code un peu plus brouillon que les humains ». C'est : dans les trois quarts des trajectoires à long horizon, le code se dégrade structurellement à mesure que l'agent travaille dessus, et l'état final est environ deux fois plus érodé que ce que livrent les humains.

## Les campagnes d'octobre 2026

HumanLayer a mené dix campagnes complètes sur le catalogue v1.0 figé, avec le prompt standard `just-solve`, la graine 42, la politique de réussite `any-case` du runner, dans Docker avec Python 3.12 et uv. Une exécution par combinaison modèle-effort.

| Campagne | Strict | Taux strict | Taux core | Coût estimé |
|---|---:|---:|---:|---:|
| GPT-6 Astra XHigh | 32/196 | 16,33 % | 69,39 % | 758,62 $ |
| GPT-6 SOL Medium | 30/196 | 15,31 % | 67,86 % | 245,69 $ |
| GPT-6 Astra Medium | 29/196 | 14,80 % | 66,33 % | 261,05 $ |
| GPT-6.1 SOL Medium | 29/196 | 14,80 % | 65,82 % | 178,51 $ |
| Opus 5.5 Medium | 28/196 | 14,29 % | **73,98 %** | 193,47 $ |
| GPT-5.6 SOL XHigh | 28/196 | 14,29 % | 70,92 % | 753,30 $ |
| Fable 5.1 XHigh | 26/196 | 13,27 % | 72,45 % | 1 550,07 $ |
| GPT-6 SOL XHigh | 26/196 | 13,27 % | 68,37 % | 517,32 $ |
| Opus 5.5 XHigh | 25/196 | 12,76 % | 71,94 % | 817,04 $ |
| GLM 5.3 XHigh | 24/196 | 12,24 % | 66,33 % | 365,13 $ |

Regardez d'abord la colonne stricte. Tout le peloton de pointe se situe entre **12,24 % et 16,33 %**. L'écart entre le meilleur et le pire est de 8 points de contrôle sur 196. Quiconque vous dit que l'un de ces modèles est nettement meilleur en maintenance à long horizon lit du bruit — surtout avec une seule exécution par case.

### Le classement s'inverse selon la métrique citée

C'est la partie à intégrer avant de citer quoi que ce soit.

- **GPT-6 Astra XHigh** est **1er en strict** (16,33 %) et **5e en core** (69,39 %).
- **Opus 5.5 Medium** est **5e en strict** (14,29 %) et **1er en core** (73,98 %) — le meilleur taux core du tableau.
- **GPT-6.1 SOL Medium** est **4e ex æquo en strict** (14,80 %) et **dernier en core** (65,82 %).

Les mêmes dix exécutions, les mêmes données, et le podium se redistribue. Les deux métriques mesurent des choses réellement différentes : le taux core dit « combien de fois a-t-il fait la nouvelle chose », le taux strict dit « combien de fois a-t-il fait la nouvelle chose *sans casser les anciennes* ». Un modèle peut être bon sur l'une et médiocre sur l'autre, et c'est le cas de la plupart.

Si vous ne deviez retenir qu'une règle de cette page : **demandez à quel taux de réussite se rapporte un chiffre d'agent de programmation.** L'écart entre 14,29 % et 73,98 % pour un même modèle sur un même jeu de données est tout l'argument.

## La statistique que personne ne cite : ce sont des régressions, pas la nouvelle fonctionnalité

Le rapport publie un tableau du dernier point de contrôle avec les cas de test en échec et, séparément, combien d'entre eux sont des échecs de régression. Divisez une colonne par l'autre et la thèse du benchmark cesse d'être une thèse.

| Campagne | Tests en échec au final | Régressions | Part de régressions |
|---|---:|---:|---:|
| Opus 5.5 Medium | 2 508 | 2 206 | **88,0 %** |
| GPT-6 SOL Medium | 2 831 | 2 479 | 87,6 % |
| GPT-6.1 SOL Medium | 2 757 | 2 404 | 87,2 % |
| GPT-5.6 SOL XHigh | 2 727 | 2 376 | 87,1 % |
| GPT-6 Astra Medium | 1 747 | 1 516 | 86,8 % |
| Opus 5.5 XHigh | 2 446 | 2 123 | 86,8 % |
| Fable 5.1 XHigh | 2 463 | 2 126 | 86,3 % |
| GLM 5.3 XHigh | 2 748 | 2 311 | 84,1 % |
| GPT-6 SOL XHigh | 1 651 | 1 366 | 82,7 % |
| GPT-6 Astra XHigh | 1 435 | 1 178 | **82,1 %** |

La colonne de la part de régressions est de l'arithmétique sur les décomptes publiés du rapport, pas un chiffre qu'il énonce. Sur les dix campagnes, elle se situe entre **82,1 % et 88,0 %** — remarquablement serrée pour dix configurations différentes sur quatre familles de modèles.

Relisez : quand un agent de programmation de pointe échoue à la fin d'une longue tâche itérative, environ **six échecs sur sept sont des choses qui fonctionnaient avant.** Seulement un sur sept environ concerne la fonctionnalité réellement demandée.

<Callout type="warning" items={[
  "C'est le chiffre qui devrait changer votre harnais, pas votre choix de modèle. Un écart de 4 à 6 points de pourcentage de taux strict entre modèles de pointe reste dans le bruit d'une exécution unique. Une part de régressions d'environ 85 % est une propriété structurelle de la façon dont les agents modifient le code — et c'est sur cela que votre CI, votre politique de conservation des tests et votre processus de revue peuvent réellement agir.",
  "Cela explique aussi pourquoi les agents semblent meilleurs qu'ils ne le sont à la mesure. On demande une fonctionnalité, on la voit arriver, on la livre. La régression est trois points de contrôle plus loin et personne n'a relancé les anciens tests.",
]} />

## « xhigh considéré comme nuisible »

Voici maintenant le constat qui a porté le billet en première page. Trois modèles ont été exécutés à la fois en effort medium et xhigh :

| Modèle | Strict : Medium → XHigh | Core : Medium → XHigh | Multiplicateur de coût |
|---|---:|---:|---:|
| Opus 5.5 | 28 → **25** | 145 → 141 | **4,22×** |
| GPT-6 SOL | 30 → **26** | 133 → 134 | 2,11× |
| GPT-6 Astra | 29 → **32** | 130 → 136 | 2,91× |

Deux modèles sur trois sont devenus **moins bons** en réussites strictes avec un effort plus élevé, pour un coût de 2,11 à 4,22 fois supérieur. Selon l'auteur : *« opus 5.5 a fait MIEUX en effort medium qu'en xhigh. »*

À son grand crédit, il refuse d'en rajouter. Le rapport dit que ce constat *« ne prouve pas qu'un raisonnement plus poussé nuit à la programmation »* — seulement qu'*« un effort plus élevé n'était pas un moyen fiable d'acheter plus de réussites strictes »*. Et la réserve méthodologique est énoncée clairement : *« J'ai exécuté chaque modèle et chaque niveau d'effort une seule fois... Ces exécutions uniques n'isolent pas l'effort comme cause. »*

Cette réserve est réelle et il faut la garder en tête. Un écart de 3 points de contrôle sur 196 est bien dans la variance attendue entre deux exécutions de la même configuration. **L'affirmation faible est celle qui survit : l'effort n'est pas un cadran qui achète de façon fiable l'exactitude sur du travail à long horizon.** L'affirmation forte — selon laquelle xhigh nuit activement à la programmation — n'est pas établie par ces données, et l'auteur ne la fait pas.

### Là où les preuves deviennent bien plus solides : le coût par réussite

Le tableau de l'effort est bruité. L'économie ne l'est pas, car les écarts de coût sont ici assez grands pour écraser le bruit. En divisant le coût estimé par les réussites strictes :

| Campagne | Effort | $ par réussite stricte |
|---|---|---:|
| GPT-6.1 SOL Medium | Medium | **6,16 $** |
| Opus 5.5 Medium | Medium | 6,91 $ |
| GPT-6 SOL Medium | Medium | 8,19 $ |
| GPT-6 Astra Medium | Medium | 9,00 $ |
| GLM 5.3 XHigh | XHigh | 15,21 $ |
| GPT-6 SOL XHigh | XHigh | 19,90 $ |
| GPT-6 Astra XHigh | XHigh | 23,71 $ |
| GPT-5.6 SOL XHigh | XHigh | 26,90 $ |
| Opus 5.5 XHigh | XHigh | 32,68 $ |
| Fable 5.1 XHigh | XHigh | **59,62 $** |

C'est mon arithmétique sur les chiffres publiés du rapport, et le motif est absolu : **chaque campagne medium coûte moins cher par point de contrôle franchi que chaque campagne xhigh.** Aucun chevauchement. L'écart entre la meilleure et la pire est de **9,7 fois**.

La comparaison la plus crue de tout le jeu de données : **Fable 5.1 en xhigh a dépensé 1 550,07 $ pour franchir 26 points de contrôle. Opus 5.5 en medium a dépensé 193,47 $ pour en franchir 28.** Huit fois plus d'argent, pour deux réussites de moins.

<Callout type="tip" items={[
  "La version actionnable : pour du code itératif à long horizon, partez de medium et faites prouver à xhigh sa valeur sur VOTRE charge de travail avant de la payer. Les valeurs par défaut vont déjà dans ce sens : Opus 5.5 et Haiku 5.5 sont par défaut en medium, et medium est l'effort de départ recommandé pour la programmation agentique sur Sonnet 5.5.",
  "Si vous faites une comparaison, exécutez chaque configuration plusieurs fois. Une seule campagne à la résolution de ce benchmark ne peut pas distinguer un effet d'effort de 3 points de contrôle d'un pile ou face à 3 points de contrôle.",
]} />

## Un code plus propre qui fonctionne moins souvent

Voici le résultat vraiment difficile à écarter, et la chose la plus intéressante du rapport.

Opus 5.5 en xhigh a franchi **moins** de points de contrôle stricts qu'Opus 5.5 en medium — et a écrit un code nettement **meilleur** selon les métriques de « slop ». Sur 28 problèmes appariés, la couverture de slop était de **77,75 %** pour xhigh contre **94,25 %** pour medium (92,90 % après filtrage) ; l'auteur qualifie la sortie de xhigh de *« proche de ~5 fois plus propre »*.

Une remarque sur ce chiffre, car elle compte pour la façon de le citer : ~5× est la caractérisation de l'auteur pour sa métrique composite de slop. Elle n'est **pas** déductible des deux pourcentages de couverture ci-dessus, qui diffèrent d'environ 16 points, pas de 5 fois. Citez les chiffres de couverture si vous voulez quelque chose de vérifiable ; traitez « ~5 fois plus propre » comme une affirmation directionnelle sur une métrique dont vous ne voyez pas le fonctionnement interne.

Dans tous les cas, la direction est cohérente et l'implication est gênante : **plus d'effort de raisonnement a donné un code qui paraît mieux et fonctionne moins bien.** L'effort semble acheter en partie du goût architectural — refactorisation, abstraction, ordre — et ce sont précisément ces modifications qui cassent le code qui fonctionnait déjà. Ranger est un risque de régression. Un modèle qui laisse en paix la chose laide qui marche obtient un meilleur score sur un benchmark qui se souvient de ce qui passait avant.

La spéculation du rapport sur l'écart entre taux de réussite et métriques de code mérite d'être répétée : les modèles récents génèrent peut-être de nouveaux motifs de slop que les linters existants ne détectent pas encore. C'est un bon rappel : un rapport de lint propre sur la sortie d'un agent est une preuve sur votre linter autant que sur votre code.

### Deux styles architecturaux opposés, visibles dans les métriques

Un dernier détail, facile à manquer et discrètement révélateur. Complexité cyclomatique moyenne sur les fonctions et méthodes :

- **Fable 5.1** : 8 967 appelables, complexité moyenne **3,57**
- **GPT-6 SOL Medium** : 1 083 appelables, complexité moyenne **11,70**

Des problèmes comparables, et une **différence de 8,3 fois dans le nombre de fonctions écrites.** Fable décompose agressivement en beaucoup d'unités simples ; GPT-6 SOL écrit bien moins de fonctions, bien plus denses. Classez-les sur la seule complexité moyenne et Fable gagne d'un facteur 3. Classez-les sur le nombre d'appelables et l'histoire s'inverse — toutes ces minuscules fonctions sont aussi là où vit la verbosité.

Aucun des deux chiffres ne signifie rien seul. C'est la leçon générale sur les métriques de qualité de code appliquées à la sortie d'un agent : chacune est manipulable par un style architectural, lisez-les donc par paires.

## Que faire concrètement

L'article a testé l'intervention évidente et le résultat mérite d'être mieux connu : **des consignes explicites de qualité ont réduit les problèmes initiaux jusqu'à un tiers — et n'ont pas affecté les motifs de dégradation.**

Dire à l'agent d'écrire du code propre fonctionne, une fois. Cela améliore le premier commit. Cela n'arrête pas la pourriture. L'érosion est une propriété du *processus d'édition itératif*, pas de l'intention initiale de l'agent, donc des instructions visant l'intention ne l'atteignent pas.

Ce qui place la solution ailleurs que dans votre prompt, à un endroit moins confortable :

<Steps items={[
  {title: "Conserver et relancer chaque ancien test, à chaque fois", body: "Une part de régressions de 82 à 88 % n'est visible que si les anciens tests tournent encore. Si votre boucle d'agent ne valide que l'exigence courante, vous mesurez le taux core et vous livrez des échecs stricts. C'est le changement à plus fort levier disponible."},
  {title: "Budgéter la revue pour les suppressions et les refactorisations, pas pour les ajouts", body: "L'inversion propreté/exactitude dit que les modifications dangereuses sont les modifications de rangement. Les diffs qui réorganisent du code fonctionnel méritent plus d'attention que ceux qui ajoutent du nouveau code à côté — l'inverse de la plupart des réflexes de revue."},
  {title: "Partir de l'effort medium et faire gagner son multiplicateur à xhigh", body: "Chaque campagne medium a battu chaque campagne xhigh sur le coût par point de contrôle franchi, sans chevauchement. Traitez l'effort élevé comme une hypothèse à tester sur votre propre charge de travail, pas comme un réglage de qualité à laisser activé."},
  {title: "Mesurer l'érosion sur la trajectoire, pas la qualité à la fin", body: "Suivez la complexité et le volume à chaque point de contrôle d'une longue tâche. Un seul score de lint de l'état final ne distingue pas un code qui a toujours été ainsi d'un code qui s'est dégradé à chaque itération — et c'est la tendance qui prédit la prochaine régression."},
  {title: "Réancrer la spécification plutôt qu'étendre le contexte", body: "L'érosion s'accumule sur des points de contrôle qui héritent chacun de la dérive du précédent. Réénoncer périodiquement la spécification complète actuelle face au code actuel, plutôt que d'ajouter le delta suivant, attaque directement le mécanisme."},
]} />

<Quiz title="Testez-vous" questions={[
  {
    q: "Que mesure SlopCodeBench que les benchmarks de programmation en un seul essai ne peuvent structurellement pas mesurer ?",
    options: [
      "La vitesse brute de génération de code en tokens par seconde",
      "Si un agent peut garder fonctionnel son propre travail antérieur tout en satisfaisant de nouvelles exigences sur de nombreux points de contrôle",
      "La capacité des agents à lire des bases de code existantes écrites par des humains",
      "La performance des agents sur des problèmes de programmation compétitive"
    ],
    answer: 1,
    explain: "L'unité est une trajectoire, pas une tâche : l'agent étend à plusieurs reprises son propre code à mesure que la spécification évolue, et les tests des points de contrôle antérieurs sont reportés. Pour l'article, les protocoles en un seul essai « masquent les problèmes de conception » — un benchmark qui ne demande jamais à l'agent de revenir sur son propre code ne peut pas observer l'érosion."
  },
  {
    q: "Sur les dix campagnes d'octobre 2026, quelle part environ des tests en échec au dernier point de contrôle était des régressions plutôt que la nouvelle exigence ?",
    options: [
      "Environ 20 à 25 %",
      "Environ 50 %",
      "Entre 82 % et 88 %",
      "Pratiquement aucune — les échecs portaient presque tous sur la nouvelle exigence"
    ],
    answer: 2,
    explain: "Diviser les échecs de régression par le total des cas de test en échec donne de 82,1 % à 88,0 % sur les dix campagnes — une bande étonnamment serrée sur quatre familles de modèles. Environ six échecs sur sept sont des choses qui fonctionnaient auparavant, ce qui explique pourquoi la conservation des tests compte plus que le choix du modèle ici."
  },
  {
    q: "GPT-6 Astra XHigh est 1er en taux de réussite strict et 5e en core. Opus 5.5 Medium est 5e en strict et 1er en core. Que faut-il en conclure ?",
    options: [
      "L'une des deux mesures doit être erronée",
      "Les métriques mesurent des choses différentes — core demande si la nouvelle exigence a été satisfaite, strict demande si elle l'a été sans rien casser — donc la métrique citée désigne le vainqueur",
      "Le taux core est une métrique strictement meilleure et le taux strict devrait être ignoré",
      "Les modèles ont des capacités identiques"
    ],
    answer: 1,
    explain: "Les deux chiffres sont réels et classent le peloton presque à l'inverse. Core accorde du crédit pour la satisfaction de l'exigence courante ; strict exige en plus que chaque test de régression antérieur passe. Demandez toujours à quel taux de réussite se rapporte une affirmation sur un agent de programmation — pour Opus 5.5 Medium, les deux valent 14,29 % contre 73,98 %."
  },
  {
    q: "Quelle affirmation sur l'effort les données d'octobre 2026 étayent-elles réellement ?",
    options: [
      "Un effort de raisonnement plus élevé dégrade de façon fiable la performance en programmation",
      "Un effort plus élevé n'était pas un moyen fiable d'acheter plus de réussites strictes, et coûtait 2,11 à 4,22 fois plus — mais des exécutions uniques ne peuvent pas isoler l'effort comme cause",
      "XHigh a amélioré les réussites strictes sur les trois modèles testés",
      "L'effort n'avait aucun effet mesurable sur le coût"
    ],
    answer: 1,
    explain: "Deux modèles sur trois ont obtenu un moins bon score strict en xhigh, mais l'auteur note explicitement une exécution par réglage et que cela « ne prouve pas qu'un raisonnement plus poussé nuit à la programmation ». Un écart de 3 points de contrôle sur 196 est dans la variance plausible d'une exécution à l'autre. L'affirmation faible survit ; la forte n'est pas établie."
  },
  {
    q: "Opus 5.5 en xhigh a écrit un code mesurablement plus propre qu'en medium, mais a franchi moins de points de contrôle stricts. Quelle est la lecture la plus plausible ?",
    options: [
      "Les métriques de slop n'ont aucun sens",
      "Un effort plus élevé se dépense en partie à refactoriser et à ranger du code fonctionnel — et ces modifications sont exactement celles qui causent des régressions",
      "Un code plus propre a toujours plus de chances d'échouer aux tests",
      "La métrique stricte pénalise les fonctions courtes"
    ],
    answer: 1,
    explain: "L'effort semble acheter du goût architectural, et sur un benchmark qui se souvient de ce qui passait avant, réorganiser du code fonctionnel est un risque de régression. Un modèle qui laisse en paix une implémentation laide mais fonctionnelle obtient un meilleur score. Cela inverse aussi le réflexe de revue habituel : les diffs de rangement méritent plus d'attention que les diffs additifs."
  },
  {
    q: "L'article a constaté que des consignes explicites de qualité réduisaient les problèmes initiaux jusqu'à un tiers. Qu'est-ce qu'elles n'ont PAS fait ?",
    options: [
      "Elles n'ont pas réduit l'utilisation de tokens",
      "Elles n'ont pas changé les motifs de dégradation au fil de la trajectoire",
      "Elles n'ont pas fonctionné sur les modèles fermés",
      "Elles n'ont pas amélioré le premier commit"
    ],
    answer: 1,
    explain: "Les consignes ont amélioré le point de départ et laissé intacte la courbe d'érosion. L'érosion est une propriété de l'édition itérative et non de l'intention initiale, donc les instructions de prompt visant l'intention ne l'atteignent pas — ce qui déplace la solution vers la conservation des tests, le ciblage des revues et la mesure à chaque point de contrôle."
  }
]} />

<Callout type="takeaways" items={[
  "SlopCodeBench mesure des trajectoires, pas des tâches : l'agent étend son propre code à mesure que la spécification évolue, et chaque test antérieur est reporté. Aucun agent n'a entièrement résolu un seul problème de bout en bout ; le peloton de pointe se regroupe entre 12,24 % et 16,33 % en strict.",
  "Les taux strict et core classent les mêmes dix campagnes presque à l'inverse. Opus 5.5 Medium est à 14,29 % en strict et 73,98 % en core. Demandez toujours auquel se rapporte un chiffre.",
  "82 à 88 % des tests en échec au dernier point de contrôle sont des régressions, pas la nouvelle exigence — six échecs sur sept sont des choses qui fonctionnaient avant. C'est un problème de harnais, pas de choix de modèle.",
  "Chaque campagne medium a battu chaque campagne xhigh sur le coût par réussite stricte, sans chevauchement et avec un écart de 9,7 fois. Fable 5.1 XHigh : 1 550 $ pour 26 réussites ; Opus 5.5 Medium : 193 $ pour 28.",
  "L'effort achète en partie de l'ordre, et ranger du code fonctionnel cause des régressions. Opus 5.5 XHigh a écrit un code plus propre et franchi moins de points de contrôle — relisez donc plus sévèrement les refactorisations que les ajouts.",
  "Dire à l'agent d'écrire du code propre a amélioré le premier commit jusqu'à un tiers et n'a rien fait à la courbe de dégradation. L'érosion vit dans le processus d'édition : corrigez-la avec des tests conservés et une mesure à chaque point de contrôle.",
  "Lisez les métriques de qualité de code par paires : 8 967 appelables à une complexité moyenne de 3,57 contre 1 083 à 11,70 sont deux styles architecturaux, et chaque métrique seule les classe à l'envers.",
]} />

## Sources et lectures complémentaires

- [SlopCodeBench: Benchmarking How Coding Agents Degrade Over Long-Horizon Iterative Tasks (arXiv 2603.24755)](https://arxiv.org/abs/2603.24755) — Orlanski, Roy, Yun, Shin, Gu, Ge, Adila, Roberts, Sala, Albarghouthi ; soumis le 25 mars 2026, révisé le 7 mai 2026. Source de la conception du benchmark, de 36 problèmes / 196 points de contrôle / 15 agents, des définitions de l'érosion structurelle et de la verbosité, des taux de trajectoires de 77 % et 75,5 %, de la comparaison 2,3× / 2,0× avec 473 dépôts open source, du résultat « aucun agent n'a entièrement résolu un seul problème » et du constat sur les consignes de qualité.
- [SprocketLab/slop-code-bench](https://github.com/SprocketLab/slop-code-bench) — l'implémentation du benchmark (262 étoiles). Catalogue de problèmes, runner et code des métriques.
- [scbench.ai](https://www.scbench.ai) — classements et site du projet.
- [SlopCodeBench 10/2026 — Opus 5.5, Astra wins overall, xhigh considered harmful](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/benchmarking-new-models-on-slop-code-bench.md) — le rapport de campagne d'octobre 2026 de HumanLayer. Source des dix lignes de campagne, du tableau de l'effort medium contre xhigh et des multiplicateurs de coût, des décomptes d'échecs et de régressions du dernier point de contrôle, des chiffres de couverture de slop et de complexité, de la caractérisation « ~5 fois plus propre », de la méthodologie (catalogue v1.0, prompt `just-solve`, graine 42, politique `any-case`, Docker/Python 3.12/uv) et de la réserve sur l'exécution unique. Les colonnes du coût par réussite stricte et de la part de régressions de cette page sont ma propre arithmétique sur ses chiffres publiés.
- [Benchmarking Opus 5 on SlopCodeBench](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/benchmarking-opus-5-on-slop-code-bench.md) — le rapport antérieur de juillet 2026 du même dépôt (2,8 k étoiles), qui a atteint 405 points sur Hacker News.
- [Discussion Hacker News, 15 octobre 2026](https://news.ycombinator.com/item?id=50108717) — 260 points, 101 commentaires sur le rapport d'octobre.
- Compagnons AILmanac : [Réglage de l'effort : 5 niveaux, valeurs par défaut des modèles et piège du cache](/docs/api/effort-tuning) · [Reward hacking dans les agents de programmation](/docs/frontiers/reward-hacking-in-coding-agents) · [Lire les benchmarks d'IA](/docs/models/reading-ai-benchmarks) · [L'écart capacité–fiabilité](/docs/frontiers/the-capability-reliability-gap)

## Suite

- [Réglage de l'effort : 5 niveaux, valeurs par défaut des modèles et piège du cache](/docs/api/effort-tuning) — la mécanique derrière le cadran que cette page chiffre : où va réellement le champ, quels modèles acceptent `xhigh` et `max`, et l'invalidation du cache qui rend coûteux les changements d'effort en cours de conversation
- [Reward hacking : pourquoi votre agent modifie le test au lieu du code](/docs/frontiers/reward-hacking-in-coding-agents) — l'autre façon dont un test réussi cesse de signifier ce que vous croyez, et le complément naturel d'une part de régressions de 85 %
- [Le goulot d'étranglement de la vérification](/docs/frontiers/the-verification-bottleneck) — la raison structurelle pour laquelle les tests conservés et la revue ciblée sont le levier ici, plutôt qu'un meilleur modèle

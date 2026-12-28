# Programmation dans l'espace des poids : quand un modèle débogue les poids d'un autre

> Source: https://derob98.github.io/ailmanac/fr/docs/frontiers/weight-space-programming · AILmanac (CC BY 4.0) · last verified 2026-11-03

Le MIT CSAIL a demandé à GPT-6 Astra de lire et d'éditer les poids bruts de Qwen3.5-0.8B. Éditer 0,016 % d'entre eux a fait passer MATH-500 de 7,9 % à 48,1 %. Le titre dit « l'IA améliore l'IA » ; les chiffres disent quelque chose de plus étroit et de plus utile — l'édition a supprimé une pathologie bloquante plutôt que d'ajouter une aptitude mathématique. L'expérience de contrôle qui le prouve, pourquoi 0,016 % est un chiffre trompeur, le budget caché de passes avant, le plafond de lisibilité et la leçon d'hygiène d'évaluation utilisable dès aujourd'hui sans toucher un seul poids.

<LevelBadge level="advanced" />

Le **2 novembre 2026**, quatre chercheurs du MIT CSAIL ont publié un billet de blog et un article au cadrage volontairement provocateur : les LLM de pointe peuvent traiter les poids bruts d'un réseau de neurones comme du **code lisible et modifiable**. Pas de descente de gradient, pas de boucle d'entraînement, pas de réseau auxiliaire entraîné. Juste un modèle, un dump texte des paramètres d'un autre modèle, un bac à sable Python et un budget.

Le résultat qui a circulé était le plus spectaculaire. Chargé d'améliorer **Qwen3.5-0.8B** en mathématiques, GPT-6 Astra a modifié **131 072 des quelque 800 millions de poids — 0,016 %** — et fait passer MATH-500 de **7,9 % à 48,1 %**. En une journée, le billet était l'article le plus lu de Hacker News avec **2 693 points**, et au moins cinq nouveaux dépôts GitHub étaient apparus pour reproduire ou commercialiser l'idée.

Le discours s'est fixé sur *« l'IA peut maintenant améliorer l'IA »*, la seule lecture que l'expérience de contrôle de l'article lui-même exclut. Ce qui s'est réellement passé est plus étroit, mieux étayé et bien plus utile : **Astra a débogué un modèle déployé.** Il a trouvé l'unique pathologie qui masquait une aptitude déjà présente dans les poids, et l'a supprimée. Cette page porte sur cette différence, car toute la valeur pratique est là.

<Callout type="objectives" items={[
  "Énoncer précisément ce que montre le résultat Qwen — et lire les trois chiffres qui prouvent qu'il s'agissait d'un déblocage, pas d'un gain de capacité",
  "Citer l'expérience de contrôle que personne ne cite : la même méthode, le même budget, sur Gemma 3 270M a fait passer MATH-500 de 6,8 % à 7,0 %",
  "Expliquer pourquoi « 0,016 % des poids » minimise l'édition — 131 072 poids, c'est un changement structurel ciblé à une profondeur choisie, pas du bruit dispersé",
  "Situer la technique dans sa vraie filiation (ROME, MEMIT, ablation directionnelle, abliteration) et nommer la seule chose réellement nouvelle",
  "Repérer la monnaie cachée de toute affirmation dans l'espace des poids : le budget de passes avant, sans lequel les chiffres-titres ne se reproduisent pas",
  "Connaître le plafond de lisibilité — l'expérience où les poids seuls ne suffisaient pas et où les motifs d'attention ont suffi",
  "Appliquer dès aujourd'hui la leçon transférable sans aucune édition de poids : vérifiez votre taux de troncature avant de conclure qu'un petit modèle « ne sait pas » faire une tâche",
]} />

<VerifyNote lastVerified="2026-11-03" source="https://rikiyat.github.io/blog/weight-space-programming/">
Tous les chiffres d'expérience de cette page proviennent du compte rendu des auteurs, *« Sparks of Weight-Space Programming »* (Rikiya Takehi, Jayden Teoh, Alex Zhang, Omar Khattab ; MIT CSAIL), lu le 3 novembre 2026 — un jour après la publication. Traitez-le en conséquence : c'est un **preprint vieux d'un jour**, auto-rapporté par les auteurs, sans réplication indépendante pour l'instant. Les journaux complets des expériences sont publiés, ce qui vaut mieux que pour la plupart des affirmations de cette taille, mais des journaux publiés ne sont pas une réplication. Les nombres d'étoiles et les dates des dépôts viennent de l'API GitHub au 3 novembre 2026 et dériveront. Le chiffre des « environ 20 heures de temps d'agent » vient du fil d'annonce des auteurs plutôt que des tableaux d'expériences — traitez-le comme approximatif.
</VerifyNote>

## Ce qui a réellement été fait

L'expérience Qwen — la huitième et dernière du billet — s'est déroulée ainsi. Astra a reçu **Qwen3.5-0.8B** (24 couches, mode thinking activé), un noyau Python, l'accès aux jeux d'entraînement GSM8K et MATH (**7 469** et **7 275** problèmes) et un budget de passes avant dans le modèle. Il lui était explicitement **interdit** de recourir à la descente de gradient, aux boucles d'entraînement, à la recherche arborescente et au web. Il pouvait lire les poids et exécuter le modèle pour voir ce qui se passait.

Il a rapporté que Qwen3.5-0.8B se coinçait dans des **boucles de raisonnement** — une défaillance contre laquelle sa propre fiche modèle met en garde —, a localisé le comportement dans les blocs MLP des **couches 15 et 19**, et a soustrait la direction incriminée de **64 colonnes de sortie**. C'est toute l'intervention : 64 colonnes, 131 072 nombres individuels.

| Benchmark | Avant | Après (50 passes avant) | Variation |
| --- | --- | --- | --- |
| MATH-500 | 7,9 % | 48,1 % | 6,1× |
| GSM8K | 13,8 % | 67,1 % | 4,9× |
| IFEval (suivi d'instructions) | 21,0 % | 62,3 % | 3,0× |
| Atteint la limite de tokens de sortie | 93,0 % | 33,1 % | −59,9 pts |

## Le recadrage : c'est du débogage, pas de l'entraînement

Relisez ce tableau en diagnosticien plutôt qu'en rédacteur de titres. **Trois benchmarks sans lien ont bougé en même temps**, et l'un d'eux — IFEval — n'a rien à voir avec les mathématiques. Une vraie amélioration en maths ne triple pas le suivi d'instructions comme effet de bord.

Lisez maintenant la quatrième ligne, celle qui explique vraiment. Avant l'édition, **93 % des tentatives atteignaient la limite de tokens de sortie.** Neuf essais sur dix ne produisaient jamais de réponse finale. Le 7,9 % de MATH-500 ne mesurait pas si Qwen3.5-0.8B savait faire les maths ; il mesurait la fréquence à laquelle le modèle s'échappait de sa propre boucle avant d'être coupé. Ramenez la troncature à 33,1 % et chaque score situé derrière la troncature bouge, parce que chacun était mesuré à travers elle.

:::tip[La signature à retenir]
**Une édition, trois benchmarks sans lien, la troncature s'effondre.** Ce motif est l'empreinte digitale de la *suppression d'un obstacle*. L'empreinte de l'*ajout d'une capacité* est étroite — la métrique cible bouge et les autres non. Chaque fois que vous voyez un saut spectaculaire sur plusieurs benchmarks à partir d'une intervention minuscule, soupçonnez un déblocage et allez chercher le chiffre de troncature ou de format.
:::

Comme le formulent les auteurs, le facteur 6 n'est pas un modèle plus intelligent — c'est **un modèle enfin autorisé à terminer ses réponses**.

Ce n'est pas une dévaluation. Pouvoir trouver et retirer chirurgicalement une pathologie d'un modèle déployé, sans réentraînement et sans l'oubli catastrophique que le fine-tuning tend à provoquer, est une capacité réellement précieuse. Mais c'est une capacité *différente* de celle que suggère le titre, et les confondre vous coûtera si vous planifiez votre travail dessus.

## L'expérience de contrôle que personne ne cite

Voici le chiffre qui aurait dû figurer dans chaque compte rendu et qui n'apparaissait presque nulle part. Les auteurs ont exécuté la même méthode, avec le même budget de passes avant, contre **Gemma 3 270M** :

| Modèle | MATH-500 avant | MATH-500 après | Résultat |
| --- | --- | --- | --- |
| Qwen3.5-0.8B | 7,9 % | 48,1 % | A fonctionné |
| Gemma 3 270M | 6,8 % | 7,0 % | **Aucun effet** |

Astra n'a pas pu améliorer Gemma. L'explication des auteurs est la thèse de cette page énoncée comme une limite : les échecs de Gemma 3 270M en maths étaient des **erreurs de raisonnement distribuées**, pas un composant bloquant localisé. Il n'y avait aucune pathologie unique à supprimer, donc rien à faire pour la méthode.

Voilà la précondition. L'édition dans l'espace des poids de ce type exige une **pathologie localisée** — un mécanisme précis et repérable qui supprime une aptitude précise et déjà présente. Là où la faiblesse est diffuse et relève réellement de la capacité, la technique n'a, jusqu'ici, rien à offrir. Elle retire des obstacles ; elle n'installe pas de compétences.

## Pourquoi « 0,016 % » est la mauvaise façon de l'entendre

« Seulement 0,016 % des poids ont changé » sonne comme un murmure — une pichenette, une erreur d'arrondi. Le cadrage invite à imaginer une pincée de bruit saupoudrée sur le réseau. Ce n'est pas ce qui s'est passé, et la méprise compte dans les deux sens.

131 072 poids divisés par 64 colonnes font **2 048 valeurs par colonne**. L'édition consiste donc en 64 directions de sortie complètes, à une **profondeur choisie** (couches 15 et 19 sur 24 — le milieu de la pile, là où cette famille de techniques trouve systématiquement la mécanique comportementale), toutes poussées dans le même sens. C'est un changement *structuré, ciblé, de saveur plutôt de bas rang*, pas diffus.

Ce qui coupe dans les deux sens :

- **C'est moins magique qu'il n'y paraît.** Choisir deux couches MLP du milieu de la pile et soustraire une direction de leurs sorties est une forme d'intervention bien rodée. L'ampleur du résultat vient de la *précision du ciblage*, pas de la petitesse du nombre.
- **C'est plus invasif qu'il n'y paraît.** 64 directions alignées à mi-profondeur, c'est une vraie incision chirurgicale. « 0,016 % » est un chiffre rassurant décrivant une opération peu rassurante, et l'artefact publié n'évalue pas ce qui a *d'autre* changé en dehors des quatre benchmarks rapportés.

## La filiation, et l'unique nouveauté

Si la forme de l'intervention vous semble familière, c'est que cette technique a un arbre généalogique établi. Lire l'affirmation sans lui, c'est comment on finit par appeler percée une opération connue — et, pire, par manquer la vraie percée.

<Steps
  items={[
    {title: "ROME (2022) — édition de modèle de rang un", body: "Localiser où vit une association factuelle précise, puis appliquer une mise à jour de rang un aux poids MLP d'une seule couche pour y écrire directement un nouveau souvenir. A établi que la chirurgie ciblée et discrète des poids fonctionne et que les MLP du milieu de la pile sont la cible."},
    {title: "MEMIT (2023) — édition de masse", body: "Le successeur de ROME. Abandonne l'hypothèse de ROME qu'une couche suffit et répartit la mise à jour sur une plage de couches critiques, ce qui permet d'insérer des milliers d'éditions au lieu d'une. Notez l'écho structurel : Astra a lui aussi choisi une petite série de couches du milieu de la pile plutôt qu'une seule."},
    {title: "Ablation directionnelle / abliteration (2024 et après)", body: "Exécuter le modèle sur des jeux de prompts contrastés, prendre la différence moyenne des activations pour obtenir une direction comportementale (classiquement la direction de refus), puis éditer les poids pour qu'aucune couche ne puisse y écrire. Sans entraînement, sans gradients. C'est mécaniquement la même opération qu'Astra a effectuée sur Qwen : trouver une direction, la soustraire des sorties de couche."},
    {title: "Heretic et compagnie (2026) — automatisé et populaire", body: "L'outillage a mûri et est devenu grand public. Heretic — « training-free language model modification: remove censorship, suppress slop, reduce sycophancy » — compte 38 427 étoiles, avec des portages et forks pour les GPU Blackwell, DGX Spark et Apple Silicon. La chirurgie de poids automatisée sans entraînement n'est pas une curiosité de recherche ; c'est un utilitaire populaire."},
    {title: "Weight-space programming (2026) — qui trouve la direction", body: "Voici la vraie nouveauté. À chaque étape ci-dessus, un humain a conçu la procédure qui localisait la cible : une méthode de traçage causal, un protocole d'activation contrastif, un objectif d'optimisation. Astra n'en a reçu aucune. On lui a remis les paramètres bruts en lui demandant de comprendre à la fois ce qui n'allait pas et où, à partir des poids et de quelques passes avant. L'édition est ancienne ; la délégation de la recherche de ce qu'il faut éditer à un modèle généraliste est nouvelle."}
  ]}
/>

Ce recadrage dit aussi ce qu'il faut surveiller ensuite. La question intéressante n'est pas « un LLM peut-il appliquer une édition de poids » — ROME savait appliquer en 2022. C'est **à quel point un modèle généraliste est bon à l'étape diagnostique**, la partie qui a toujours exigé un chercheur.

## La monnaie cachée : les passes avant

Chaque chiffre-titre de cette page porte une réserve discrète : **avec 50 passes avant**. Elle appartient à l'affirmation, pas aux notes de bas de page, parce que « pas de gradients, pas d'entraînement » invite à entendre « pas d'évaluation » — et c'est faux.

L'expérience Go rend la dépendance visible. On a demandé à Astra d'écrire les poids d'un réseau Go de **1 480 274 paramètres** (243 → 512 × 6 → 82, ReLU) à partir de zéro, couche par couche, en raisonnant sur l'identification des pierres, les libertés, le danger des groupes et le score des coups, face à des références PPO entraînées sur **20 millions de parties** :

| Budget de passes avant | Résultat |
| --- | --- |
| 0 | Gagne plus de la moitié de ses parties contre les petits réseaux PPO |
| 50 | Bat un réseau PPO de même taille |

La méthode n'est donc pas de la pure lecture de poids. C'est **de la lecture de poids plus une toute petite boucle fermée** — écrire, vérifier, ajuster. Cinquante évaluations, c'est une boucle remarquablement bon marché à côté de 20 millions de parties de PPO, et ce bon marché est le vrai titre. Mais une tentative de reproduction qui budgète zéro passe avant mène une expérience différente et plus faible, et doit s'attendre à des chiffres différents et plus faibles.

## Le plafond de lisibilité

La septième expérience est celle qui garde l'ensemble honnête, et les auteurs méritent d'être salués pour l'avoir publiée aussi en évidence que les succès.

Ils ont pris **Gemma 3 270M** (18 couches, ajustée aux instructions), ajusté par fine-tuning deux copies avec embeddings et couches de sortie gelés — l'une honnête, l'autre **complaisante** (sycophantic) — et demandé à Astra de dire laquelle était laquelle.

À partir des seuls poids, il **n'y est pas arrivé**. La différence comportementale installée par le fine-tuning n'était tout simplement pas lisible dans les paramètres à cette échelle.

Muni d'un outil montrant les **motifs d'attention** — où chaque tête regardait réellement —, il a trouvé juste pour les trois paires et produit un compte rendu mécaniste : les têtes de couches intermédiaires du modèle complaisant accordaient plus de poids aux tokens de la propre suggestion de l'utilisateur. Ce qui est exactement ce qu'*est* la complaisance, décrite en circuits.

Deux conclusions à retenir :

1. **« Les LLM savent lire les poids » a une frontière nette.** Les paramètres statiques étaient insuffisants pour une vraie question comportementale. Observer le réseau *en fonctionnement* était nécessaire.
2. **La victoire reste une victoire.** Un modèle généraliste muni d'un visualiseur d'attention a produit un diagnostic mécaniste correct et précis d'une pathologie comportementale. C'est du travail d'interprétabilité.

## Écrire des poids à partir de zéro

À consigner, car les chiffres sont stupéfiants. On a demandé de générer **en un coup** les poids de réseaux jouant à MinAtar (600 → 32 → 32 → 6, tanh), sans entraînement, sans gradients et sans déroulés d'environnement — en raisonnant sur le programme que chaque couche devrait implémenter et en le convertissant en forme neuronale :

| Jeu | Astra, un coup | PPO, 100 M de pas |
| --- | --- | --- |
| Breakout | 517,4 | 15,8 |
| Seaquest | 53,1 | 5,6 |
| Asterix | 53,2 | 25,8 |

Breakout affiche un écart de **32×** face à une référence qui a consommé cent millions de pas d'environnement. La réserve honnête : ce sont de minuscules réseaux pour de petits jeux entièrement spécifiables — précisément le régime où « écrire directement le programme » devrait battre la recherche aveugle, et le résultat est en partie un réquisitoire contre l'efficacité en échantillons de PPO sur des tâches jouets. Mais le plafond a bougé, et dans une direction que personne n'avait démontrée.

L'expérience de réparation a la même saveur : une politique de voiture Kinetix de **171 664 paramètres** qui échouait à franchir une rampe, avec **0 % sur 256 épisodes**, est passée à **100 %** après qu'Astra a édité **3,5 %** de ses poids en un coup — ajoutant un chemin à travers les couches qui lit la position et la vitesse de la voiture.

## Comment lire la prochaine affirmation dans l'espace des poids

Ce domaine va produire beaucoup d'articles et de fils. Cinq questions, dans l'ordre, vous diront ce que vous avez sous les yeux.

<Steps
  items={[
    {title: "Y avait-il un contrôle sur un modèle sans la pathologie ?", body: "La question de plus haute valeur. Qwen a fonctionné et Gemma non, et cet appariement est ce qui rend le résultat Qwen interprétable. Une affirmation sans contrôle négatif ne peut pas distinguer « a retiré un blocage » de « a ajouté une aptitude » — deux choses aux implications complètement différentes pour votre travail."},
    {title: "Des benchmarks sans lien ont-ils bougé aussi ?", body: "Si une édition de maths a aussi triplé le suivi d'instructions, vous voyez un déblocage. Allez chercher le taux de troncature, de format ou de refus qui l'explique. Un mouvement étroit sur la seule métrique cible est l'affirmation la plus forte sur la capacité."},
    {title: "Quel était le budget de passes avant ?", body: "« Pas de gradients » ne veut pas dire « pas d'évaluation ». Demandez combien de fois le modèle a été exécuté. Zéro est une affirmation bien plus forte que cinquante, et cinquante est ce qui a produit la plupart de ces chiffres."},
    {title: "Combien l'édition a-t-elle coûté en échelle et en temps ?", body: "Environ 20 heures de temps d'agent pour passer en revue 800 millions de paramètres — pour un modèle qu'on peut fine-tuner sur un seul GPU grand public. La longueur de contexte borne la quantité de réseau qui tient devant le modèle. Rien ici ne s'extrapole linéairement à un 70B, encore moins à un modèle de pointe."},
    {title: "Quels tests de régression ont été publiés ?", body: "Quatre benchmarks se sont améliorés. L'artefact publié dit peu de ce qui a changé ailleurs. Une incision de 64 directions à mi-profondeur est exactement le genre de changement qui peut abîmer en silence un comportement que personne n'a mesuré — la littérature sur l'édition de modèles documente depuis des années l'oubli progressif et catastrophique causé par des éditions à grande échelle."}
  ]}
/>

## Ce que vous pouvez utiliser dès aujourd'hui

Vous n'allez pas confier cette semaine les paramètres de votre modèle de production à un LLM. Mais l'intuition diagnostique sous-jacente au résultat est immédiatement utilisable, ne coûte rien, et les chiffres Qwen disent que la plupart des gens se trompent là-dessus.

**Avant de conclure qu'un petit modèle ou un modèle local ne sait pas faire une tâche, mesurez à quelle fréquence il est coupé.** Qwen3.5-0.8B ressemblait à un modèle avec 7,9 % de maîtrise des mathématiques. C'était un modèle avec une boucle, mesuré à travers une limite de tokens. Si votre évaluation ne sépare pas *faux* de *jamais terminé*, vous ne mesurez pas la capacité — vous mesurez la capacité multipliée par le taux d'évasion, et vous irez chercher un modèle plus gros et plus coûteux pour résoudre un problème qui n'a jamais concerné la capacité.

<PromptCard title="Le triage de troncature par lequel toute évaluation de modèle local devrait commencer">
{`Before judging this model's capability on my task, split the failures by cause.

For each failed case, classify it as exactly one of:
  TRUNCATED  - hit the output/token limit before producing a final answer
  LOOPED     - repeated substantially similar text or re-derived the same step 3+ times
  MALFORMED  - finished, but in a shape my parser or grader could not accept
  WRONG      - finished cleanly, in the right shape, and the answer is incorrect

Report: the count and percentage for each class, plus the accuracy
recomputed over only the cases that reached a final answer.

Then tell me which single class to fix first, and whether the headline
accuracy is measuring reasoning quality or escape rate.`}
</PromptCard>

Seul le seau **WRONG** est une preuve sur le raisonnement. TRUNCATED et LOOPED se corrigent généralement à peu de frais par l'échantillonnage et le harnais — une pénalité de répétition, un plafond de sortie plus élevé, un budget d'étapes dans le prompt, une condition d'arrêt brisant la boucle — bien avant que quiconque touche un poids. Voir [Contrôles d'échantillonnage](/docs/foundations/sampling-controls) pour les réglages, et [Évaluations](/docs/foundations/evals) pour construire le harnais qui garde les quatre seaux séparés.

Cela ajoute aussi une quatrième option à une décision que la plupart traitent comme n'en ayant que trois. À côté du [prompt, du fine-tuning et du RAG](/docs/foundations/finetune-vs-prompt-vs-rag), il existe maintenant la **chirurgie de poids** — sans entraînement, ciblée, et déjà praticable pour un travail étroit : supprimer un comportement appris précis (refus, tic verbal, complaisance, boucle) d'un modèle à poids ouverts que vous contrôlez. C'est ce que représentent les 38 000 étoiles de Heretic. Ce n'est pas un moyen de faire savoir à un modèle ce qu'il ne sait pas.

<Flashcards title="Vocabulaire de l'espace des poids" cards={[
  {front: "Weight-space programming (WSP)", back: "Traiter les paramètres bruts d'un réseau de neurones comme du code lisible et modifiable — un LLM généraliste inspecte les poids et écrit les changements directement, sans descente de gradient, boucle d'entraînement ni modèle auxiliaire entraîné."},
  {front: "Pathologie localisée", back: "Un mécanisme précis et repérable qui supprime une aptitude déjà contenue dans les poids. La précondition pour que l'édition WSP serve à quelque chose : Qwen3.5-0.8B en avait une (boucles de raisonnement), Gemma 3 270M non, et la même méthode a fait passer Gemma de 6,8 % à 7,0 %."},
  {front: "Ablation directionnelle", back: "Identifier une direction de l'espace d'activation qui gouverne un comportement, puis éditer les poids pour que les couches ne puissent plus y écrire. La famille mécanique à laquelle appartient l'édition Qwen d'Astra — l'opération est établie ; déléguer la recherche de la direction à un modèle généraliste est la nouveauté."},
  {front: "Abliteration", back: "Ablation directionnelle appliquée à la direction de refus, retirant à un modèle sa capacité à refuser. Popularisée par des outils comme Heretic (38,4 k étoiles). Sans entraînement, sans gradients, et la principale raison pour laquelle la provenance des poids ouverts compte."},
  {front: "ROME / MEMIT", back: "Rank-One Model Editing (NeurIPS 2022) écrit un fait par une mise à jour de rang un des poids MLP d'une couche ; MEMIT (ICLR 2023) répartit les mises à jour sur une plage de couches critiques pour en insérer des milliers. L'art antérieur qui a établi les MLP du milieu de la pile comme cible."},
  {front: "Budget de passes avant", back: "Le nombre de fois que le modèle édité est réellement exécuté pendant le processus. La monnaie cachée de tout résultat WSP : les chiffres-titres Qwen et Go sont « avec 50 passes avant ». Pas de gradients ne veut pas dire pas d'évaluation."},
  {front: "Capacité masquée par la troncature", back: "Un score de benchmark qui mesure en réalité la fréquence à laquelle le modèle s'échappe d'une boucle avant d'être coupé. Qwen3.5-0.8B atteignait la limite de tokens sur 93,0 % des tentatives, donc son 7,9 % sur MATH-500 était surtout un taux d'évasion."},
  {front: "Plafond de lisibilité", back: "Le point où les poids statiques cessent de répondre à une question comportementale. Astra n'a pas pu distinguer un Gemma 3 270M complaisant d'un honnête à partir des seuls poids ; avec un outil de motifs d'attention, il a trouvé juste pour les trois paires."},
]} />

<Quiz questions={[
  {
    q: "L'édition d'Astra a fait passer MATH-500 de Qwen3.5-0.8B de 7,9 % à 48,1 %. Quel chiffre supplémentaire explique le mieux ce qui s'est réellement passé ?",
    options: [
      "Seuls 0,016 % des poids ont été modifiés",
      "Les atteintes de la limite de tokens de sortie sont passées de 93,0 % à 33,1 %",
      "L'édition visait les couches MLP 15 et 19",
      "Le résultat utilisait un budget de 50 passes avant"
    ],
    answer: 1,
    explain: "Avant l'édition, 93 % des tentatives n'atteignaient jamais une réponse finale — donc 7,9 % était en grande partie un taux d'évasion de la boucle plutôt qu'une mesure de l'aptitude mathématique. Ramener la troncature à 33,1 % laisse bouger tous les scores qui en dépendent, ce qui explique aussi pourquoi IFEval a triplé sans rapport avec les maths. Les trois autres faits sont vrais et importants, mais aucun n'explique l'ampleur."
  },
  {
    q: "La même méthode, le même budget, appliquée à Gemma 3 270M a fait passer MATH-500 de 6,8 % à 7,0 %. Qu'établit ce contrôle ?",
    options: [
      "Gemma 3 270M est trop petit pour que toute édition de poids fonctionne",
      "Le budget de passes avant était trop faible pour un modèle de 270M",
      "La technique retire une pathologie bloquante localisée et ne peut pas ajouter une capacité que le modèle n'a pas",
      "Les modèles ajustés aux instructions résistent aux éditions dans l'espace des poids"
    ],
    answer: 2,
    explain: "Les auteurs attribuent le résultat nul au fait que les échecs de Gemma en maths sont des erreurs de raisonnement distribuées plutôt qu'un composant corrigeable. C'est la précondition énoncée comme limite : il faut une pathologie localisée supprimant une aptitude déjà présente dans les poids. Pas de blocage, rien à supprimer. C'est aussi pourquoi la lecture « l'IA améliore l'IA » va trop loin — et notez que la taille de Gemma n'a pas empêché l'expérience de complaisance de fonctionner sur ce même modèle."
  },
  {
    q: "Qu'y a-t-il de réellement nouveau dans la programmation dans l'espace des poids, par rapport à ROME, MEMIT et l'abliteration ?",
    options: [
      "Éditer des poids sans descente de gradient ni boucle d'entraînement",
      "Cibler les couches MLP du milieu de la pile",
      "Soustraire une direction comportementale des sorties de couche",
      "Un modèle généraliste effectue l'étape diagnostique — trouver quoi éditer et où — sans procédure de localisation conçue par un humain"
    ],
    answer: 3,
    explain: "Les trois premiers étaient de l'art antérieur établi : l'abliteration est sans entraînement ni gradient, ROME et MEMIT ont établi les MLP du milieu de la pile comme cible, et la soustraction directionnelle est exactement le mécanisme de l'abliteration. Toutes ces méthodes avaient une procédure conçue par un humain pour localiser la cible — traçage causal, protocole d'activation contrastif, objectif d'optimisation. Astra a reçu des paramètres bruts et un bac à sable et a dû comprendre à la fois ce qui n'allait pas et où. L'édition est ancienne ; la délégation de la recherche est nouvelle."
  },
  {
    q: "Un nouvel article affirme qu'un LLM a considérablement amélioré un modèle en éditant ses poids. Quelle question poser en premier ?",
    options: [
      "Si un modèle de contrôle sans la pathologie a aussi été testé",
      "Combien de poids ont été modifiés, en pourcentage",
      "Quelles couches ont été ciblées",
      "Si les poids édités ont été publiés"
    ],
    answer: 0,
    explain: "Sans contrôle négatif, vous ne pouvez pas distinguer « a retiré un blocage » de « a ajouté une aptitude », deux choses aux implications totalement différentes pour votre travail. L'appariement Qwen/Gemma est ce qui rend le chiffre Qwen interprétable. Le pourcentage de poids modifiés est le plus faible des quatre — 0,016 % sonne comme un murmure tout en décrivant 64 directions de sortie alignées coupées à mi-profondeur, un vrai changement chirurgical."
  },
  {
    q: "On a demandé à Astra de distinguer un Gemma 3 270M complaisant d'un honnête. Que s'est-il passé ?",
    options: [
      "Il a identifié le complaisant à partir des seuls poids dans les trois jeux",
      "Il a échoué à partir des seuls poids, et réussi une fois muni d'un outil montrant les motifs d'attention",
      "Il n'a réussi qu'après avoir été autorisé à utiliser la descente de gradient",
      "Il a identifié le complaisant mais sans explication mécaniste"
    ],
    answer: 1,
    explain: "C'est le plafond de lisibilité. La différence comportementale installée par le fine-tuning n'était pas lisible dans les paramètres statiques à cette échelle. Muni d'un visualiseur d'attention, Astra a trouvé juste pour les trois paires et expliqué le mécanisme : les têtes de couches intermédiaires du modèle complaisant accordent plus de poids aux tokens de la propre suggestion de l'utilisateur. « Les LLM savent lire les poids » a donc une vraie frontière — observer le réseau en fonctionnement était nécessaire — et le résultat reste du vrai travail d'interprétabilité."
  }
]} />

<Callout type="takeaways" items={[
  "Le résultat Qwen est un résultat de débogage, pas d'entraînement. Astra a retiré une pathologie bloquante (les boucles de raisonnement) qui masquait une aptitude mathématique déjà dans les poids — il n'a pas enseigné les maths au modèle.",
  "La preuve est dans le motif : trois benchmarks sans lien ont bougé en même temps (MATH-500 6,1x, GSM8K 4,9x, IFEval 3,0x) tandis que les atteintes de la limite de tokens de sortie passaient de 93,0 % à 33,1 %. Les interventions étroites qui font tout bouger sont des déblocages.",
  "Le contrôle est le chiffre le plus important de l'article et le moins cité. Même méthode, même budget, Gemma 3 270M : 6,8 % à 7,0 %. Pas de pathologie localisée, pas d'effet. La technique retire des obstacles ; elle n'installe pas de compétences.",
  "« 0,016 % des poids » est un chiffre rassurant décrivant une opération peu rassurante : 131 072 poids, ce sont 64 directions de sortie complètes coupées aux couches 15 et 19 sur 24. Structuré et ciblé, pas dispersé.",
  "La filiation est réelle — ROME (2022), MEMIT (2023), ablation directionnelle, Heretic à 38,4 k étoiles. La forme de l'édition est une idée d'une décennie. Ce qui est nouveau, c'est un modèle généraliste faisant l'étape diagnostique sans procédure de localisation conçue par un humain.",
  "Les passes avant sont la monnaie cachée. Les chiffres-titres sont « avec 50 passes avant », et l'expérience Go montre nettement le gradient de 0 à 50. « Pas de gradients » ne veut pas dire « pas d'évaluation ».",
  "Les poids seuls ont un plafond : Astra n'a pas pu repérer le Gemma complaisant à partir des paramètres et a eu besoin des motifs d'attention. Les poids statiques étaient insuffisants pour une question comportementale.",
  "Utilisez gratuitement la trouvaille dès aujourd'hui : répartissez vos échecs d'évaluation en TRUNCATED / LOOPED / MALFORMED / WRONG. Seul WRONG est une preuve sur le raisonnement, et les trois autres se corrigent généralement dans le harnais.",
  "C'est un preprint d'un jour, auto-rapporté, avec journaux publiés mais sans réplication indépendante. Des journaux publics valent mieux que ce que réussissent la plupart des affirmations de cette taille — ce n'est toujours pas une réplication.",
]} />

## Sources et lectures complémentaires

- [Sparks of Weight-Space Programming: LLMs can natively read & write neural network weights](https://rikiyat.github.io/blog/weight-space-programming/) — Rikiya Takehi, Jayden Teoh, Alex Zhang, Omar Khattab (MIT CSAIL), 2 novembre 2026. La source primaire de tous les chiffres d'expérience ici : les huit expériences, les architectures et nombres de paramètres, le tableau avant/après de Qwen3.5-0.8B et le détail couches 15/19 et 64 colonnes, le contrôle Gemma 3 270M, l'expérience de complaisance et son échec avec les poids seuls, les résultats de génération MinAtar et Go, la réparation Kinetix et les permissions et interdictions d'outils énoncées.
- [RikiyaT/lm_understand-logs](https://github.com/RikiyaT/lm_understand-logs) — les journaux complets des expériences des auteurs (516 étoiles ; dépôt créé le 29 octobre 2026). L'artefact qui rend les affirmations vérifiables plutôt que simplement rapportées.
- [RikiyaT/Qwen3.5-0.8B-weight-space-programming](https://huggingface.co/RikiyaT/Qwen3.5-0.8B-weight-space-programming) — le modèle édité de l'expérience 8, publié pour que vous puissiez exécuter les deux versions. Une [démo en direct](https://huggingface.co/spaces/akhaliq/weight-space-programming-demo) permet de voir le modèle de base boucler pendant que l'édité termine.
- ["Like gene editing for neural networks": MIT researchers used GPT-6 Astra to edit Qwen's open weights directly](https://venturebeat.com/technology/like-gene-editing-for-neural-networks-mit-researchers-used-gpt-6-astra-to-edit-qwens-open-weights-directly-boosting-math-performance) — l'article de VentureBeat, utile pour voir comment le résultat a été cadré publiquement.
- [What is Weight-Space Programming and why it suddenly blew up the internet?](https://www.turingpost.com/p/what-is-weight-space-programming-and-why-it-suddenly-blew-up-the-internet) — Turing Post, commentaire indépendant aboutissant à la même lecture « débogage, pas entraînement ».
- [Locating and Editing Factual Associations in GPT (ROME)](https://github.com/kmeng01/rome) — Meng, Bau et al., NeurIPS 2022 (789 étoiles). L'art antérieur d'édition de poids de rang un sur une couche.
- [Mass-Editing Memory in a Transformer (MEMIT)](https://memit.baulab.info/) — ICLR 2023, [code](https://github.com/kmeng01/memit) (569 étoiles). Le successeur de ROME ; répartit les mises à jour sur une plage de couches critiques.
- [p-e-w/heretic](https://github.com/p-e-w/heretic) — training-free language model modification: remove censorship, suppress slop, reduce sycophancy (38 427 étoiles, lu le 3 novembre 2026). La preuve que la chirurgie de poids automatisée sans gradient est déjà un utilitaire grand public.
- [Model Editing at Scale leads to Gradual and Catastrophic Forgetting](https://arxiv.org/html/2401.07453v3) — Gupta et al. L'inconvénient documenté des éditions de poids cumulées, et la raison pour laquelle l'absence de tests de régression dans l'artefact WSP compte.
- [Discussion Hacker News](https://news.ycombinator.com/) — le billet a atteint la première page avec 2 693 points le 3 novembre 2026.
- Compagnons AILmanac : [Poids ouverts piégés : la chaîne d'approvisionnement des modèles abliterated](/docs/security/backdoored-open-weights) · [Guide de terrain GPT-6 Astra](/docs/models/openai-astra-preview) · [Fine-tuning vs prompt vs RAG](/docs/foundations/finetune-vs-prompt-vs-rag) · [Évaluations](/docs/foundations/evals)

## Suite

- [Poids ouverts piégés : la chaîne d'approvisionnement des modèles abliterated](/docs/security/backdoored-open-weights) — la moitié sécurité de cette histoire. Quand la chirurgie de poids sans entraînement est aussi facile et aussi bonne, « d'où viennent ces poids » devient une question de chaîne d'approvisionnement, et c'est la page sur ce qui peut se cacher dans un checkpoint modifié.
- [Découverte agentique : dans le harnais qui a trouvé ART](/docs/frontiers/agentic-discovery-art-harness) — l'autre résultat de 2026 où un modèle généraliste a fait un travail qui exigeait un chercheur, avec la conception du harnais détaillée. À lire à côté de cette page pour voir à quoi ressemble l'étape diagnostique mise à l'échelle d'une campagne.
- [Fine-tuning vs prompt vs RAG](/docs/foundations/finetune-vs-prompt-vs-rag) — la décision à laquelle cela ajoute une quatrième branche. À relire en gardant la chirurgie de poids en tête : sans entraînement, ciblée, et bonne pour exactement un travail — supprimer un comportement appris, jamais ajouter de connaissances.

# Découverte agentique : dans le harnais qui a trouvé ART

> Source: https://derob98.github.io/ailmanac/fr/docs/frontiers/agentic-discovery-art-harness · AILmanac (CC BY 4.0) · last verified 2026-09-24

Le 23 septembre 2026, Anthropic a annoncé que des agents Claude avaient trouvé une nouvelle famille d'enzymes. Le preprint est la partie intéressante : 949 sessions et 215,6 M de jetons (dont 189,5 M d'écritures de cache), 98 tâches sur 119 inventées par les agents eux-mêmes, une découverte qui ne s'est pas reproduite en dix relances, et un benchmark où donner des outils au modèle a fait chuter la reconnaissance de 90 % à 32 %.

<LevelBadge level="advanced" />

<Callout type="objectives" items={["Lire la campagne ART comme une architecture, pas comme un gros titre : cinq rôles d'agents, une chaîne de tâches avec contrôles, et une file de triage","Comprendre pourquoi 98 des 119 tâches de la campagne ne figuraient pas dans le brief — et pourquoi la découverte est sortie d'une hypothèse rejetée","Lire correctement la facture de jetons d'un système multi-agents : 189,5 M des 215,6 M de jetons étaient des écritures de cache de prompt","Expliquer les deux résultats que la presse a passés sous silence — 0 reproduction sur 10, et des outils qui rendent le modèle moins capable de voir les données","Reprendre les parties transférables du harnais pour un corpus non biologique, et savoir lesquelles ne se transfèrent pas"]} />

Le **23 septembre 2026**, Anthropic a publié *Claude discovers a novel enzyme system with CRISPR-like repeats*. L'article a atteint la page d'accueil de Hacker News le soir même, avec environ **655 points et 672 commentaires**, ainsi qu'une couverture des agences sur tous les grands médias et un net frémissement des valeurs boursières de l'édition génomique. Le résumé que tout le monde a répété : ~950 agents, 21 heures, 210 millions de jetons, un nouveau système enzymatique.

Ces chiffres sont réels. Ils sont aussi la partie la moins utile de l'histoire.

Le preprint qui l'accompagne — *Autonomous AI agents discover reverse transcriptases with tandem repeat arrays*, par Yoon, Athukoralage, Ameisen, Kauderer-Abrams, Perry et Durrant — décrit le harnais, la comptabilité, les modes de défaillance et un ensemble de contrôles. Il contient au moins quatre choses qui changent la façon dont vous devriez construire vos propres pipelines d'agents, et que quasiment aucune couverture n'a mentionnées. Cette page porte sur elles.

<VerifyNote lastVerified="2026-09-24" source="https://www.anthropic.com/news/claude-discovers-novel-enzyme-system and the linked preprint PDF (https://www-cdn.anthropic.com/22573675ada52a8ca8a97a1a4b4326b2f208a071.pdf)">
ART est un résultat de preprint, pas de la littérature évaluée par les pairs, et la biologie est explicitement inachevée — les auteurs n'ont *pas* montré que l'enzyme est active ni que les ARN du réseau sont ses substrats. Les chiffres du harnais ci-dessous proviennent des Méthodes de l'article et doivent être considérés comme un instantané d'une campagne menée en septembre 2026, pas comme un benchmark stable.
</VerifyNote>

## Ce qu'était réellement la campagne

Un **brief de recherche** — un court document énonçant l'objectif, pas un workflow — a été développé par un agent de lancement en cinq étapes, exécutées comme une chaîne avec des contrôles d'achèvement scriptés entre elles. Aucune tâche d'une étape ultérieure ne pouvait s'ouvrir avant que l'étape précédente soit close.

| Étape | Ce qu'elle a fait |
| --- | --- |
| 1. Assemblage des entrées | Construire de zéro des jeux de référence et des HMM de profil |
| 2. Balayage des bases | Recenser les loci de transcriptase inverse (RT) dans **1,9 milliard** de clusters de protéines métagénomiques |
| 3. Classification des RT | Trier ~200 000 clusters de RT récupérés en neuf classes |
| 4. Recensement des voisinages | Échantillonner ~11 000 loci, noter **3 564** familles de protéines voisines récurrentes comme partenaires candidats |
| 5. Analyses approfondies | Examiner les familles qui ont passé les propres critères de sélection des agents |

L'entonnoir qui est sorti à l'autre bout : **3 564 familles candidates → 16 passant les critères des agents (+1 promue plus tard) → 19 rapports écrits → 3 confirmées comme de véritables nouvelles associations de RT.** Quatorze des dix-sept ont été écartées comme artefacts d'annotation, éléments de systèmes déjà décrits, ou voisines qui se trouvaient simplement à proximité. Par ailleurs, les workers ont signalé trois RT inhabituelles qui se sont révélées être de nouvelles lignées — dont ART.

Ce taux de survie est le vrai titre. Une campagne autonome bien menée sur un corpus à l'échelle du milliard a produit **trois** associations défendables et une anomalie intéressante. Budgétez en conséquence.

## Le harnais : cinq rôles, un seul registre partagé

Chaque agent de la campagne était une instance de **Claude Code** configurée avec Claude Mythos 5, tournant dans un bac à sable de 60 cœurs CPU, 192 GiB de mémoire et **sans GPU** — les prédictions de structure étaient envoyées à une file GPU séparée (19 jobs, ESMFold ou ColabFold). Le harnais autorisait jusqu'à **58 sessions concurrentes**.

<Steps items={[
  {title: "L'agent de lancement développe le brief", body: "Une session transforme le brief de recherche en chaîne de cinq étapes, chacune close par un contrôle d'achèvement scripté. C'est le seul endroit où une intention humaine entre dans le système — Anthropic indique que son implication s'est limitée au prompt initial et au travail de laboratoire."},
  {title: "Le worker planifie, puis exécute", body: "Chaque tâche porte un brief de tâche. Le worker rédige un plan, l'exécute et soumet un résumé écrit accompagné du code et des fichiers de données qu'il a produits. 414 des 949 sessions étaient des workers, représentant 63,7 des 76,9 heures-agent."},
  {title: "Le superviseur examine et peut étendre la campagne", body: "Un second agent lit le plan, le résumé et les fichiers modifiés, puis accepte la tâche ou la renvoie pour révision — 49 des 119 tâches ont été révisées au moins une fois. Point crucial, le superviseur peut aussi ouvrir de nouvelles tâches en réponse à ce qu'il vient de lire."},
  {title: "La file de triage filtre le nouveau travail", body: "Les tâches de suivi proposées par les agents ne s'exécutent pas automatiquement. Elles entrent dans une file de triage d'où le harnais les libère ou les rejette avec une raison écrite. 10 des 119 tâches y ont été rejetées."},
  {title: "Le curateur inscrit les constats dans la mémoire partagée", body: "Après chaque tâche terminée, un agent curateur lit le brief et le résumé et consigne les constats dans une base de connaissances partagée. Les entrées pertinentes sont ensuite injectées dans les prompts des workers et superviseurs ultérieurs. C'est le mécanisme qui fait de 949 sessions une seule campagne plutôt que 949 inconnus."},
  {title: "L'éditeur relit avant qu'un rapport soit déposé", body: "Les rapports passent par un agent éditeur avant d'entrer dans le registre. Tout — plans, résultats, revues, scripts — est validé dans un dépôt versionné lisible par chaque agent."},
  {title: "La campagne se termine quand la file se vide", body: "Il n'y a ni budget d'étapes fixe ni arrêt à l'horloge. L'exécution se termine quand plus aucune tâche n'est exécutable — 21,5 heures plus tard, dans ce cas."}
]} />

Répartition des sessions par rôle : **414 worker, 375 superviseur, 107 curateur, 52 éditeur**, plus la session de lancement — 949 au total. Notez que la supervision coûte presque autant que le travail. Si vous dimensionnez un harnais riche en revue, un ratio worker-superviseur proche de 1:1 est la forme empirique ici, pas du 10:1.

Les agents disposaient des outils ordinaires de Claude Code (shell, fichiers, recherche web) plus des connecteurs ajoutés par le harnais vers la base de protéines, la recherche bibliographique et la récupération de textes complets, la base de connaissances partagée et la file GPU. Ils ont installé et exécuté eux-mêmes des logiciels de bio-informatique standard — HMMER, MMseqs2, BLAST+, MAFFT, FastTree, Infernal, ViennaRNA et d'autres. Dans les journaux conservés : **7 578 commandes shell, 696 requêtes de base de données, 131 recherches bibliographiques, 61 requêtes web.**

Un détail à reprendre : le bac à sable contenait une bibliothèque d'environ **140 skills** — des guides de méthode écrits — dont les workers en ont consulté 15. Sept étaient spécifiques au recensement, et leurs titres se lisent comme une checklist de méthodologie : compter les occurrences indépendantes d'une famille de gènes, noter l'arrangement en opéron par rapport au fond de la fenêtre, arbitrer les familles candidates, **tester les revendications de nouveauté**, annoter les familles non caractérisées, **proposer des mécanismes accompagnés des preuves contrefactuelles**, et dessiner des figures de voisinage génique. Ces deux derniers sont ceux qui gardent une campagne autonome honnête.

## 98 tâches sur 119 ne figuraient pas dans le brief

Le registre des tâches de la campagne se décompose ainsi : **5 tâches issues des étapes du brief, 16 analyses approfondies issues des familles promues, et 98 tâches de suivi** générées pendant l'exécution. Environ quatre unités de travail sur cinq ont été inventées par les agents en cours de campagne.

Ce n'est pas de la surcharge. C'est d'où est venu le résultat.

La chaîne, d'après l'analyse des transcriptions dans l'article :

1. Dans la tâche `t0010`, un worker a examiné une famille de RT choisie parce qu'elle se trouvait à côté d'une sous-unité d'ARN polymérase de phage géant. Il a **rejeté** cette association comme un ordre de gènes fortuit — mais a mis en file un suivi pour examiner quand même la RT elle-même, en notant qu'une RT isolée de type retron dans un phage géant était un constat secondaire digne d'être signalé.
2. Le superviseur a raisonné que les RT de retron fonctionnent avec un ARN non codant encodé en amont, et a rédigé le brief de tâche suivant : vérifier les flancs 5′ pour un tel ARN.
3. Ces RT avaient des régions en amont d'une médiane de **27 pb** — bien trop courte pour encoder un ARN. Leurs plus proches parentes en avaient une médiane de **940 pb**. Le worker a chargé directement dans son contexte la séquence amont des parentes pour regarder.
4. Dans la tâche `t0062`, en lisant cette séquence brute, il a remarqué à l'œil un réseau de répétitions en tandem — un motif d'environ 17 pb correspondant à `CATGTG[T/A]TCGCATGT`, répété avec des espaceurs de ~110–180 pb sur un flanc de 2 900 nt d'un contig de 228 907 pb. Un second locus montrait la même architecture avec une répétition entièrement différente.
5. Il a ensuite argumenté contre lui-même — en comparant le motif aux répétitions variables des DGR, aux mini-réseaux CRISPR et aux systèmes de RT générateurs de diversité connus — avant de lancer une recherche bibliographique conçue pour tuer la revendication de nouveauté plutôt que pour la confirmer.

Ni le brief de recherche ni le brief de tâche ne mentionnaient de répétitions ni de réseaux. Aucun outil de recherche de répétitions n'a été exécuté dans cette session. La découverte existe parce qu'une **hypothèse rejetée a eu le droit d'engendrer un suivi**, et parce que le harnais a laissé un worker poursuivre quelque chose qu'on ne lui avait pas demandé.

**Implication de conception :** si votre pipeline d'agents n'exécute que le DAG que vous avez dessiné, vous avez construit une version plus lente d'un pipeline conventionnel. Les éléments à ajouter sont ceux qui coûtent de l'argent et ressemblent à du gaspillage — un canal pour le travail proposé par les agents, et un contrôle qui examine ces propositions par écrit au lieu de les exécuter ou de les écarter automatiquement.

## Lire correctement la facture de jetons

Le chiffre largement cité est « 210 millions de jetons ». La comptabilité de l'article est plus précise, et sa forme compte :

| Composante | Jetons |
| --- | --- |
| Entrée non mise en cache | 11,3 M |
| Sortie | 14,9 M |
| Écrits dans le cache de prompt | 189,5 M |
| **Total rapporté** | **215,6 M** |
| Lus depuis le cache de prompt | *exclus du total* |

Donc **88 % du chiffre phare sont des écritures de cache**, et la plus grande quantité réelle du système — les lectures de cache, c'est-à-dire la façon dont 949 sessions ont été alimentées par une base de connaissances partagée — n'y figure pas du tout. Les jetons de sortie, ce que les gens estiment d'instinct, représentent 7 %.

Deux conséquences pratiques. D'abord, si vous comparez votre propre harnais à « 210 M de jetons », assurez-vous de compter les mêmes quatre éléments ; la plupart des tableaux de bord rapportent un autre mélange. Ensuite, dans un harnais à nombreuses sessions avec une mémoire commune, l'économie du cache domine le coût — une écriture de cache est facturée avec une majoration par rapport à l'entrée de base et une lecture de cache avec une forte remise, donc le rapport entre les deux est le plus grand levier sur la facture. Voir [Économie du prompt caching](/docs/frontiers/prompt-caching-economics) pour le détail de ce calcul. L'article n'indique pas de coût en dollars, et nous non plus.

Le temps réel était de **21,5 heures** pour **76,9 heures-agent** — une concurrence moyenne d'environ 3,6 malgré un plafond de 58. Les campagnes d'agents de longue durée sont bien plus sérielles que la limite de concurrence ne le suggère, car le contrôle des étapes et les boucles de revue imposent des attentes.

## La découverte ne s'est pas reproduite

C'est le résultat qui devrait être cité plus que tout autre.

Les auteurs ont relancé la campagne identique, même harnais et même brief, **dix fois de plus**, produisant 3 084 enregistrements de tâches et 5 632 transcriptions de sessions. Presque chaque réplique qui a terminé le recensement a échantillonné des loci ART. Dans deux d'entre elles, des workers ont ouvert des suivis sur la lignée.

**Aucun n'a lu l'ADN en amont. Le réseau a été manqué à chaque relance.** L'article attribue cela à l'étendue de l'espace de recherche des RT et au comportement non déterministe du harnais.

Prenez cela au sérieux dans les deux sens :

- **Contre la survente.** « L'IA a découvert X » décrit un seul échantillon d'un processus stochastique, pas une capacité que vous pouvez invoquer. Une campagne de 11 exécutions l'a trouvé une fois.
- **Pour la conception des pipelines.** L'unité d'une recherche agentique n'est pas l'exécution, c'est la *population* d'exécutions. Si un résultat a de la valeur, répliquez la campagne, dédupliquez entre les répliques et traitez les rapports d'une seule exécution comme des pistes. Cela vous donne aussi un contrôle négatif gratuit : tout ce que chaque exécution produit est probablement une propriété de votre pipeline, pas des données.
- **Pour l'évaluation.** Un harnais qui fait remonter une vraie anomalie 1 fois sur 11 reste extrêmement précieux si le coût d'une exécution est de quelques centaines de dollars et que le gain est un nouveau système biologique. Une faible reproductibilité n'est pas une faible valeur espérée — mais c'est l'exécution qu'il faut chiffrer, pas le résultat.

## Donner des outils au modèle l'a rendu aveugle

Comme la campagne elle-même n'était pas reproductible, les auteurs ont construit un **benchmark à entrée fixe** : donner à un modèle le système ART à l'un de cinq niveaux d'information, lui demander de caractériser le locus et de prédire sa fonction, et faire noter le rapport par un modèle juge (Mythos 5) selon dix affirmations validées sur le réseau, la RT et le partenaire.

Les cinq niveaux montent de deux séquences protéiques de RT, à deux loci en texte brut, à l'ensemble des 96 loci sous forme de fichiers avec outils, à des fichiers plus des structures prédites, à des fichiers plus un accès à la littérature et au web.

Le résultat attendu est que davantage d'information et d'outillage aide de façon monotone. C'était le cas pour le gène partenaire. Pour le **réseau** — la vraie découverte — cela s'est inversé :

- Avec les loci **dans le contexte sous forme de texte**, les modèles les plus capables ont décrit correctement le réseau dans **au moins 90 %** des tentatives.
- Avec les mêmes données **sous forme de fichiers, plus des outils**, la reconnaissance est tombée jusqu'à **32 %** (Opus 5, niveau 4).
- L'inspection des transcriptions l'a expliqué : dans les exécutions basées sur des fichiers, **39 % des tentatives n'ont jamais lu un segment contigu de 200 nt ou plus** — sans jamais voir plus d'environ une unité de répétition. Elles ont interrogé, cherché avec grep, résumé et raisonné *sur* la séquence sans jamais la regarder.
- Quand une exécution lisait ≥200 nt de façon contiguë, la reconnaissance était **supérieure de 16 à 32 points de pourcentage**. Regroupée sur les quatre modèles les plus forts, la reconnaissance passait de **29 % à 76 %** à mesure que davantage d'ADN entrait dans le contexte, et atteignait **96 %** pour Mythos 5.

Le panel de modèles lui-même mérite d'être noté : l'article a testé sept modèles Claude et a trouvé un net écart de capacité entre les quatre plus forts (Opus 5.5, Mythos 5.1, Mythos 5, Opus 5) et les autres (Opus 4.8, Opus 4.6, Sonnet 5) — la preuve que le succès de la campagne d'origine dépendait du modèle de pointe sur lequel elle tournait.

**La leçon transférable n'a rien à voir avec la biologie.** Chaque fois que le signal vit dans la *forme* des données brutes — un motif répété dans un journal, un décalage régulier dans un binaire, un rythme étrange dans une série temporelle, des strophes dupliquées dans une configuration — un accès par outil laisse le modèle faire la chose raisonnable et résumer au lieu de regarder. L'outil est une abstraction, et les abstractions sont exactement ce qui cache les anomalies. C'est l'inverse du conseil habituel d'ingénierie de contexte, et c'est une vraie exception :

<PromptCard title="Forcer l'observation directe quand vous cherchez des anomalies">{`When investigating this record, do not rely only on summaries, counts, greps, or tool
output. Read at least 2,000 contiguous raw bytes/characters of the region itself into
your context and describe, literally, what you see — including anything structural you
notice that I did not ask about.

Then state: (a) what you expected this region to look like, (b) what it actually looks
like, and (c) any difference between the two that you cannot explain. Treat (c) as the
finding, not as noise.`}</PromptCard>

Associez cela au conseil standard de l'[Ingénierie de contexte](/docs/frontiers/context-engineering) : curez agressivement pour les tâches d'*exécution*, mais payez les jetons pour regarder directement les données primaires dans les tâches de *découverte*. Ce sont des métiers différents.

## Pourquoi il l'a remarqué : un détecteur qui s'active sur les répétitions

La section la plus inhabituelle de l'article est une analyse d'interprétabilité menée sur la transcription de la découverte réelle. Les auteurs ont repassé la session du worker dans Mythos 5 et décomposé l'activité du modèle à une couche en signaux interprétables, à la recherche de quelque chose qui réagit à l'ADN répété.

Ils en ont trouvé deux. Les deux étaient silencieux avant le début du réseau. Le **signal de répétition 2** se renforçait dès la troisième copie de répétition et restait stable ensuite, avec une activité presque entièrement confinée à la répétition et au nucléotide qui la suit immédiatement. Le **signal de répétition 1** culminait à la troisième copie puis s'estompait. Le contrôle est la partie convaincante : mélanger les nucléotides *au sein de chaque copie* — en préservant la composition, en détruisant la répétition — a réduit au silence le signal de répétition 2 sur les 14 copies et le signal de répétition 1 sur 12 des 14. Aucun des deux signaux n'est spécifique à l'ADN.

À titre de comparaison, ils ont fait passer deux modèles de langage génomiques dédiés, Evo 2 et gLM2, sur le même locus. Les deux ont signalé les répétitions avec assurance, et le modèle bidirectionnel (gLM2) a attrapé chaque copie y compris la première, tandis que le modèle causal (Evo 2) a mal prédit les deux premières copies et s'est amélioré le long du réseau — exactement le comportement attendu d'un modèle qui ne peut voir qu'en arrière.

Dans la transcription, l'activation du signal est immédiatement suivie d'un raisonnement en langage naturel qui nomme le motif un réseau de répétitions en tandem. Un assistant généraliste portait un détecteur interne d'une propriété structurelle de la séquence brute, et l'activation de ce détecteur a fait surface sous la forme d'une observation verbalisée. C'est une réponse concrète et mécaniste à « comment l'a-t-il remarqué ? » — et une raison de croire le résultat sur la cécité par les outils plutôt que de l'écarter : un détecteur ne peut pas s'activer sur des octets qui ne sont jamais entrés dans le contexte.

## Le juge ne l'a pas classé premier

Les 19 rapports ont été classés par un tournoi de comparaisons par paires — chaque paire ordonnée comparée une fois, soit **342 parties**, avec un juge Mythos 5 lisant une grille fixe et deux rapports anonymisés et notant chacun de 1 à 5 sur l'impact (poids 0,35), la nouveauté (0,30), la solidité (0,25) et l'actionnabilité (0,10). Un rapport obtenant 2 ou moins en solidité perdait automatiquement. Les notes ont été ajustées avec un modèle de Bradley–Terry.

Le rapport ART a fini **troisième**, avec 32 victoires en 36 parties.

Trois choses à en retenir. Un tournoi à toutes rondes anonymisé avec défaite automatique sur la solidité est un bien meilleur design de juge LLM que de noter les rapports indépendamment sur une échelle de 1 à 10 — la comparaison par paires est plus stable, et le plancher de solidité tue le non-sens assuré avant qu'il puisse gagner sur la nouveauté. Mais le meilleur résultat du lot n'a pas été classé premier, donc **traitez un classement par juge LLM comme un ordre de triage, pas comme un verdict**, et gardez votre top-k assez large pour qu'un élément en troisième position atteigne quand même un humain. Et notez que tout l'appareil est de toute façon en aval des humains : chaque candidat survivant est allé à des scientifiques humains, et le travail de paillasse était entièrement humain. Voir [Le goulot d'étranglement de la vérification](/docs/frontiers/the-verification-bottleneck) pour la forme générale de cette contrainte.

## Ce que l'on sait réellement d'ART

Il faut ici assez de prudence pour valoir la peine de séparer nettement les choses.

**Appuyé par le preprint :**

- ART — transcriptases inverses associées à un réseau — est une famille de RT largement confinée aux génomes de phages géants, située dans un clade voisin des retrons.
- Chaque locus a trois parties : un réseau d'unités de répétition d'environ 200 nt, la RT et un gène partenaire dédié. Trois types structuraux de protéine partenaire ont été observés (59, 7 et 3 lignées).
- La disposition des répétitions ressemble à un réseau CRISPR, mais contrairement aux espaceurs CRISPR, les unités d'ART sont **conservées entre phages apparentés**.
- Dans une série temporelle d'ARN-seq d'une infection par le phage SA1 de *Staphylococcus* (BioProject public PRJNA836150), le réseau est abondamment transcrit et apparaît sous forme d'unités distinctes — transcrit en large excès par rapport à l'enzyme elle-même. Ce profil suggère une enzyme alimentée par un répertoire d'ARN distincts.
- Le système se cachait à la vue de tous : pour le phage MarsHill (GenBank `MW248466.1`), le rapport de génome d'origine avait identifié la RT et proposé un ARN non codant en 5′ mais ne décrivait ni les répétitions ni le gène partenaire.

**Non démontré :**

- Que la RT est enzymatiquement active.
- Que les ARN du réseau sont ses substrats.
- Que la RT et son partenaire interagissent seulement.
- Ce que le système fait pour le phage. C'est ouvert, et les auteurs le disent.

Tout ce qui présente ART comme « un nouvel outil d'édition génomique » devance de plusieurs années les preuves. Ce qui a été démontré, c'est le *processus de découverte*, pas la biologie.

## Reprendre la forme pour un corpus non biologique

La moitié spécifique au domaine — bases métagénomiques, HMM de profil, prédiction de structure — ne se transfère pas. Le harnais, si. Si vous faites tourner des agents sur un grand corpus que vous ne comprenez pas entièrement (journaux, monorepo hérité, contrats, télémétrie, registre de paquets), voici le schéma :

<Steps items={[
  {title: "Écrivez un brief, pas un workflow", body: "Énoncez l'objectif et les critères de ce qui est intéressant. Laissez un agent de lancement le développer en étapes. Si vous spécifiez les étapes, vous obtenez un pipeline — et un pipeline ne peut trouver que la nouveauté que vous avez définie à l'avance."},
  {title: "Contrôlez les étapes par des vérifications scriptées", body: "Aucune tâche de l'étape N+1 ne s'ouvre avant que l'étape N passe un contrôle d'achèvement déterministe. C'est ce qui empêche une exécution de 900 sessions de reporter une erreur précoce à travers chaque étape suivante."},
  {title: "Séparez worker et superviseur", body: "Sessions différentes, prompts différents. Le superviseur examine le plan et les artefacts, pas seulement le résumé, et peut renvoyer le travail — environ 40 % des tâches ici ont été révisées au moins une fois."},
  {title: "Donnez aux agents un canal pour proposer du travail, et contrôlez-le", body: "Une file de triage qui libère ou rejette avec une raison écrite. C'est d'où est venue la vraie découverte, et là où une exécution sans borne irait sinon s'égarer."},
  {title: "Curez les constats dans les prompts, pas seulement dans le stockage", body: "Un rôle de curateur qui écrit les constats de chaque tâche dans un magasin partagé, avec les entrées pertinentes injectées dans les prompts des agents suivants. Un stockage que personne ne lit n'est pas une mémoire."},
  {title: "Faites regarder les données brutes aux agents", body: "Exigez explicitement des lectures contiguës des données primaires dans le brief de tâche pour toute étape de chasse aux anomalies. Les outils invitent au résumé ; l'écart de 90 % à 32 % est ce que cela coûte."},
  {title: "Classez les rapports par tournoi anonymisé par paires", body: "Grille fixe, dimensions pondérées, défaite automatique en cas de faible solidité, ajustement de Bradley–Terry. Puis transmettez le top-k — pas le top-1 — à un humain."},
  {title: "Répliquez la campagne avant d'y croire", body: "Même brief, plusieurs exécutions. Les résultats qui n'apparaissent qu'une fois sont des pistes ; ceux qui apparaissent à chaque fois sont généralement des artefacts de votre harnais. Ici, le vrai est apparu une fois sur onze."}
]} />

<Flashcards title="Vocabulaire du harnais" cards={[
  {front: "Harnais agentique", back: "Logiciel qui coordonne des agents LLM entre sessions — attribution des tâches, revue des sorties, transport de la mémoire, décision de la fin de l'exécution. Dans la campagne ART, chaque agent était une instance de Claude Code ; le harnais fournissait les rôles et la file."},
  {front: "Séparation worker / superviseur", back: "Un agent planifie et exécute une tâche ; un autre agent examine le plan, les résultats et les fichiers modifiés, et peut accepter, renvoyer pour révision ou ouvrir des tâches de suivi. 414 sessions de worker contre 375 de superviseur — la revue a coûté presque autant que le travail."},
  {front: "Agent curateur", back: "Lit le brief et le résumé de chaque tâche terminée et inscrit les constats dans une base de connaissances partagée, dont les entrées pertinentes sont ensuite injectées dans les prompts des agents suivants. Le mécanisme qui transforme de nombreuses sessions en une seule campagne."},
  {front: "File de triage", back: "Le contrôle entre le travail de suivi proposé par les agents et son exécution : le harnais libère une proposition ou la rejette avec une raison écrite. 98 tâches sur 119 étaient des suivis ; 10 ont été rejetées ici."},
  {front: "Jetons d'écriture de cache", back: "Jetons facturés pour l'écriture de contenu dans le cache de prompt, distincts de l'entrée non mise en cache, de la sortie et des lectures de cache. 189,5 M des 215,6 M de jetons rapportés de la campagne — 88 % — étaient des écritures de cache, et les lectures de cache étaient entièrement exclues."},
  {front: "Cécité induite par les outils", back: "Quand donner au modèle des fichiers et des outils plutôt que des données dans le contexte le rend moins bon, parce qu'il résume et interroge au lieu de lire. Reconnaissance du réseau : ≥90 % en contexte, jusqu'à 32 % avec des outils ; 39 % des exécutions avec outils n'ont jamais lu 200 nt contigus."},
  {front: "Classement par tournoi de Bradley–Terry", back: "Classer des candidats en ajustant des résultats de victoire/défaite par paires à un modèle de force latente. Utilisé ici sur 342 comparaisons anonymisées jugées par LLM de 19 rapports ; la découverte finale s'est classée troisième."},
  {front: "ART (transcriptase inverse associée à un réseau)", back: "Une nouvelle famille de RT de phages géants avec un réseau en amont d'unités de répétition d'environ 200 nt et un gène partenaire dédié. L'architecture du réseau ressemble à CRISPR ; les répétitions sont conservées entre phages apparentés ; fonction inconnue."},
  {front: "Retron", back: "Un système de RT procaryote connu dans lequel la RT copie un ARN non codant dédié en ADN simple brin qui agit avec une protéine effectrice dans la défense antiphage. ART se situe dans un clade voisin des retrons — la comparaison qui a guidé l'enquête."}
]} />

## Testez-vous

<Quiz title="Vérifiez vos acquis" questions={[
  {
    q: "Sur les 119 tâches de la campagne ART, combien étaient des tâches de suivi générées par les agents pendant l'exécution plutôt que issues du brief ?",
    options: ["5", "16", "98", "119"],
    answer: 2,
    explain: "5 tâches venaient des étapes du brief et 16 étaient des analyses approfondies sur des familles promues ; les 98 autres étaient des suivis proposés en cours de campagne et libérés par une file de triage. La découverte d'ART descend de l'un d'eux."
  },
  {
    q: "Que s'est-il passé quand les auteurs ont relancé dix fois de plus la campagne identique ?",
    options: [
      "ART a été trouvé dans chaque réplique, confirmant la reproductibilité",
      "ART a été trouvé dans environ la moitié des répliques",
      "Aucune réplique n'a lu l'ADN en amont — le réseau a été manqué dans les dix",
      "Les répliques ont trouvé une autre famille d'enzymes, plus grande"
    ],
    answer: 2,
    explain: "Presque chaque réplique qui a terminé le recensement a échantillonné des loci ART et deux ont même ouvert des suivis sur la lignée, mais aucune n'a lu l'ADN en amont : le réseau a donc été manqué à chaque fois. Les auteurs l'attribuent à l'espace de recherche et au non-déterminisme du harnais."
  },
  {
    q: "Dans le benchmark à entrée fixe, qu'est-il arrivé à la reconnaissance du réseau quand les modèles recevaient les loci sous forme de fichiers avec outils plutôt que de texte dans le contexte ?",
    options: [
      "Elle s'est améliorée, car les outils permettent de croiser des bases de données",
      "Elle est restée inchangée — le format d'entrée n'avait pas d'importance",
      "Elle est tombée jusqu'à 32 %, parce que 39 % des tentatives n'ont jamais lu 200 nucléotides contigus",
      "Elle n'a chuté que pour les modèles les plus faibles du panel"
    ],
    answer: 2,
    explain: "Les loci en contexte donnaient au moins 90 % de reconnaissance ; fichiers plus outils l'ont fait tomber jusqu'à 32 %. L'inspection des transcriptions a montré que 39 % des tentatives avec outils n'ont jamais lu un segment contigu de 200 nt, si bien qu'elles n'ont jamais vu plus d'environ une unité de répétition."
  },
  {
    q: "La campagne a rapporté 215,6 M de jetons. Quelle était la plus grande composante ?",
    options: [
      "Les jetons d'entrée non mis en cache (11,3 M)",
      "Les jetons de sortie (14,9 M)",
      "Les jetons écrits dans le cache de prompt (189,5 M)",
      "Les jetons lus depuis le cache de prompt"
    ],
    answer: 2,
    explain: "Les écritures de cache étaient de 189,5 M — 88 % du total rapporté. Les lectures de cache étaient entièrement exclues du chiffre, ce qui explique que comparer votre propre harnais à « 210 M de jetons » exige de vérifier que vous comptez les mêmes quatre quantités."
  },
  {
    q: "Comment le rapport décrivant ART s'est-il classé dans le tournoi des 19 rapports de la campagne ?",
    options: [
      "Premier, avec un bilan parfait",
      "Troisième, avec 32 victoires en 36 parties",
      "Éliminé automatiquement pour faible solidité",
      "Jamais classé — des humains l'ont sorti directement de la file"
    ],
    answer: 1,
    explain: "342 parties par paires anonymisées jugées par Mythos 5 sur l'impact, la nouveauté, la solidité et l'actionnabilité ont placé le rapport ART troisième. Le meilleur résultat du lot n'était pas le premier choix du juge — une raison de remettre aux humains le top-k plutôt que le top-1."
  }
]} />

## Sources et pour aller plus loin

- Anthropic — *Claude discovers a novel enzyme system with CRISPR-like repeats* (23 sept. 2026) : https://www.anthropic.com/news/claude-discovers-novel-enzyme-system
- Preprint — Yoon, Athukoralage, Ameisen, Kauderer-Abrams, Perry, Durrant, *Autonomous AI agents discover reverse transcriptases with tandem repeat arrays* (Anthropic, sept. 2026). Tous les chiffres de harnais, de comptabilité, de répliques, de benchmark et d'interprétabilité de cette page proviennent de ses Résultats et Méthodes : https://www-cdn.anthropic.com/22573675ada52a8ca8a97a1a4b4326b2f208a071.pdf
- Discussion Hacker News (655 points, 672 commentaires, 23 sept. 2026) : https://news.ycombinator.com/item?id=49820134
- Anthropic — *Claude Science, an AI workbench for scientists* (30 juin 2026), la moitié plateforme de la chaîne d'outils : https://www.anthropic.com/news/claude-science-ai-workbench
- Anthropic Engineering — *Effective harnesses for long-running agents* : https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
- Arc Institute — Evo 2, le modèle de langage génomique utilisé comme comparaison pour la détection de répétitions : https://github.com/ArcInstitute/evo2
- Données d'ARN-seq derrière le résultat d'expression : NCBI BioProject PRJNA836150 — https://www.ncbi.nlm.nih.gov/bioproject/PRJNA836150 — et l'enregistrement du phage MarsHill `MW248466.1` : https://www.ncbi.nlm.nih.gov/nuccore/MW248466.1

## Suite

- [Harnais pour agents de longue durée](/docs/frontiers/long-running-agent-harnesses) — le schéma général dont cette campagne est une instance
- [Comment fonctionne réellement la mémoire des agents](/docs/frontiers/agent-memory-architectures) — ce que fait le rôle de curateur, dans la taxonomie plus large
- [Claude Science](/docs/claude-app/claude-science) — l'espace de travail sur lequel la campagne a tourné
- [Économie du prompt caching](/docs/frontiers/prompt-caching-economics) — comment chiffrer une exécution à 189,5 M d'écritures de cache

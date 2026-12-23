# Muse Ember : le palier exécutant et la tranche que personne n'a chiffrée

> Source: https://derob98.github.io/ailmanac/fr/docs/models/muse-ember-executor-tier · AILmanac (CC BY 4.0) · last verified 2026-11-10

Muse Ember de Meta est sorti le 9 novembre 2026 à 0,10 $/0,50 $ — exactement la grille tarifaire de Claude Haiku 5.5. Les deux modèles sont tarifés selon la longueur du prompt, et leurs seuils sont à des endroits différents : Haiku retarife ×5 au-delà de 100K, Ember ×3 au-delà de 200K. Cela laisse une tranche 100K-200K où Ember coûte exactement un cinquième de Haiku et un douzième sur les lectures de cache. Plus la ligne de benchmark qu'Ember perd de 7,7 points, l'asymétrie de harnais dans la note de bas de page de Meta, et la verbosité qui mange une partie de la remise.

<LevelBadge level="intermediate" />

Le **9 novembre 2026**, Meta Superintelligence Labs a publié **Muse Ember** (`muse-ember-1.0`) : son plus petit modèle, destiné sans détour à « ce que les agents répètent toute la journée — appels d'outils, sous-tâches de code, routage, extraction et analyse de longs documents ». Il est arrivé à **0,10 $ par million de tokens d'entrée et 0,50 $ par million de sortie**.

Ce n'est pas un chiffre fortuit. C'est, au centime près, la grille tarifaire de [Claude Haiku 5.5](/docs/models/haiku-5-5-the-100k-price-cliff). Le tableau de lancement de Meta compare Muse Ember à Haiku 5.5 et à GPT-6 Luna, et à rien d'autre.

La question intéressante n'est donc pas « est-il bon marché ». Les deux le sont. La question intéressante est celle à laquelle aucune des deux pages de lancement ne répond : **à prix affichés identiques, lequel vous facture réellement moins ?** La réponse dépend entièrement de la longueur de vos prompts — car *les deux* modèles sont tarifés selon la longueur du prompt, et leurs seuils sont à des endroits différents.

<Callout type="objectives" items={[
  "Lire le tableau tarifaire à trois tranches que Haiku 5.5 et Muse Ember créent ensemble — et trouver la fenêtre 100K-200K où Ember coûte exactement un cinquième de Haiku en entrée et en sortie, et un douzième sur les lectures de cache",
  "Budgéter une boucle d'agent selon le contexte de POINTE plutôt que le contexte moyen, car un franchissement de seuil retarife la requête qui l'a franchi",
  "Interpréter honnêtement le tableau de benchmarks de Meta : huit lignes gagnées, une ligne perdue de 7,7 points, et une égalité sur l'indice principal",
  "Repérer l'asymétrie de harnais enfouie dans la note 1 de Meta — la ligne Terminal-Bench compare trois harnais d'agent différents, pas trois modèles",
  "Savoir ce que Meta n'a pas publié : pas de nombre de paramètres, pas de fiche de modèle, pas d'échelle d'effort de raisonnement, pas de poids ouverts",
  "Décider si Ember a sa place dans votre pile comme exécutant sous un planificateur, ce que Meta comme les preuves indépendantes soutiennent réellement",
]} />

<VerifyNote lastVerified="2026-11-10" source="Meta's launch post (research.meta.ai/blog/muse-ember), including its footnotes 1 and 2; Haiku 5.5 prices from Anthropic's rate card as documented in AILmanac's own Haiku 5.5 page; independent benchmark and verbosity figures from Artificial Analysis as reported by OrcaRouter's Muse Ember analysis.">
Les prix et les scores de benchmarks ont un jour et sont publiés par le fournisseur. La tranche &gt;200K (0,30 $ / 0,012 $ / 1,50 $) figure dans la **note 2** de l'article de Meta, pas dans son corps — confirmez-la sur la page actuelle du modèle chez Meta avant de budgéter dessus. Que cette tranche retarife la **requête entière** ou seulement les tokens au-dessus de la limite **n'est pas précisé par Meta** ; cette page le signale comme une question ouverte plutôt que de la trancher. Les lignes de benchmarks marquées « Meta internal » n'ont aucune reproduction tierce. L'entrée audio et vidéo est une affirmation de Meta ; les listes indépendantes au moment de la rédaction ne notent que l'entrée texte et image avec sortie texte. Le nombre de paramètres, l'architecture, la date limite de connaissances, le prix d'écriture en cache, le prix en batch et les limites de débit ne sont pas divulgués.
</VerifyNote>

## La version en un paragraphe

Muse Ember est un **modèle exécutant à poids fermés, capable de raisonner, à long contexte**, avec une fenêtre de 1M de tokens et un **plafond de sortie de 512K**, tarifé **0,10 $ / 0,004 $ en cache / 0,50 $** par million de tokens pour les prompts jusqu'à 200 000 tokens, avec un palier de **×3 sur les trois tarifs** au-delà. Meta le positionne comme l'échelon du bas d'une échelle de trois modèles — *Muse Wonder planifie, Muse Spark code, Muse Ember fait le volume* — et ses propres évaluations le mettent à **égalité avec Claude Haiku 5.5 sur l'Artificial Analysis Intelligence Index (36 contre 36) pour environ un tiers du coût par tâche (0,136 $ contre 0,411 $)**. Il gagne huit des dix lignes de benchmarks de Meta et en perd une qui compte pour quiconque livre du code.

## Partie 1 — Le tableau à trois tranches

Voici ce que la couverture du lancement a manqué. Haiku 5.5 et Muse Ember ont le **même prix affiché** et la **même fenêtre de contexte de 1M**, et passent tous deux à une grille chère dès qu'un prompt devient long. Mais le seuil de Haiku est à **100 000 tokens** et multiplie par **5** ; celui d'Ember est à **200 000 tokens** et multiplie par **3**.

Alignez-les et le prix affiché cesse d'être l'histoire :

| Longueur du prompt | Haiku 5.5 entrée / sortie / lecture cache | Muse Ember entrée / sortie / lecture cache | Avantage d'Ember |
|---|---|---|---|
| **≤ 100K tokens** | 0,10 $ / 0,50 $ / 0,01 $ | 0,10 $ / 0,50 $ / 0,004 $ | Égalité en entrée/sortie ; lectures de cache **2,5×** moins chères |
| **100K – 200K tokens** | 0,50 $ / 2,50 $ / 0,05 $ | 0,10 $ / 0,50 $ / 0,004 $ | Entrée/sortie **5×** moins chères ; lectures de cache **12,5×** moins chères |
| **> 200K tokens** | 0,50 $ / 2,50 $ / 0,05 $ | 0,30 $ / 1,50 $ / 0,012 $ | Entrée/sortie **1,67×** moins chères ; lectures de cache **4,17×** moins chères |

Tous les chiffres par million de tokens. Les tranches de Haiku viennent de la grille d'Anthropic ; celles d'Ember de la note 2 de l'article de lancement de Meta.

Trois choses ressortent de ce tableau, et aucune n'est visible dans l'annonce de l'un ou l'autre fournisseur.

### La tranche du milieu est là où se joue la décision

Entre 100 000 et 200 000 tokens de prompt, Haiku 5.5 a déjà été retarifé et Muse Ember non. Dans cette fenêtre, les deux modèles qui annoncent un prix identique diffèrent d'**exactement 5× en entrée et en sortie** et de **12,5× sur les lectures de cache**.

Ce n'est pas une fenêtre exotique. Un agent de code qui a lu quelques fichiers, un journal de tests et une sortie de compilation s'y trouve au milieu d'une session. Si vous routez du travail de sous-agents à fort volume et que vos transcriptions atterrissent habituellement entre 100K et 200K tokens, cette seule tranche est le plus grand levier de coût dont vous disposez — plus grand que la réduction des prompts, que la stratégie de cache, que le réglage de l'effort.

### Au-delà de 200K, l'écart se resserre bien plus qu'on ne l'imagine

Une fois les deux modèles sur leurs grilles chères, l'avantage d'Ember passe de 5× à **1,67×** en entrée et en sortie. Si votre charge de travail vit entièrement au-delà de 200K tokens, les deux sont bien plus proches que l'arithmétique de la tranche 2 ne le suggère, et d'autres facteurs — le résultat FrontierCode ci-dessous, la verbosité de sortie, la latence, le cloud sur lequel vous êtes déjà — devraient décider à la place du prix.

### Les lectures de cache sont la victoire discrète

Le tarif d'entrée en cache d'Ember de **0,004 $/M** est le chiffre agressif de toute la comparaison — Meta le présente comme une remise de 96 % sur son propre tarif d'entrée. Face aux 0,01 $ de Haiku sous le seuil, c'est 2,5× ; face aux 0,05 $ de Haiku au-dessus, **12,5×**.

Cela compte de façon disproportionnée pour les boucles d'agent, car un agent renvoie un préfixe stable (prompt système, schémas d'outils) à chaque étape. Ce préfixe se met en cache. Ce qui ne se met *pas* en cache, c'est la transcription croissante, qui est facturée comme entrée neuve à chaque étape. Une longue exécution d'agent est donc surtout de lectures de cache bon marché plus une queue chère et croissante — et le tarif de lecture de cache se multiplie sur chaque étape de chaque exécution.

<Callout type="warning" items={[
  "La note de Meta dit seulement que « pour des prompts plus longs, Muse Ember coûte 0,30 $ » — elle ne dit pas si le tarif plus élevé s'applique à la requête entière ou seulement aux tokens au-delà de 200 000. Le comportement documenté de Haiku 5.5 est un retarifage de la requête entière. Tant que Meta ne dit pas le contraire, budgétez un retarifage de la requête entière pour Ember aussi : c'est l'hypothèse prudente, et c'est celle qui concorde avec le précédent voisin.",
]} />

## Partie 2 — Budgéter selon le contexte de pointe, pas le contexte moyen

Un seuil qui retarife une requête a une conséquence que les moyennes masquent complètement : **le seul chiffre qui compte est le point haut d'une requête unique.**

Prenons une boucle d'agent de 20 étapes. Chaque étape renvoie le prompt système, les schémas d'outils et la transcription accumulée. Le préfixe est stable et se met en cache à 0,004 $/M. La transcription grandit à chaque étape et est facturée neuve.

<Steps items={[
  {title: "Mesurer le contexte de pointe par exécution, pas le contexte moyen", body: "Journalisez le nombre de tokens d'entrée de chaque requête d'une exécution et gardez le maximum. Une exécution qui fait 90K tokens en moyenne peut facilement culminer à 210K à sa dernière étape — et sur une grille tarifaire selon la longueur du prompt, cette dernière étape peut être facturée au tarif cher plutôt qu'à la moyenne."},
  {title: "Trouver quelle étape franchit la ligne", body: "Instrumentez la boucle pour connaître l'indice de l'étape où les tokens d'entrée dépassent 200 000 (Ember) ou 100 000 (Haiku). Cette étape, et chaque étape suivante, est la partie chère de la facture. Tout ce qui précède est presque gratuit en comparaison."},
  {title: "Plafonner la sortie des outils avant son entrée dans la transcription", body: "Un seul journal de compilation ou une seule sortie de tests suffit souvent à faire franchir un seuil à une exécution. Un plafond fixe sur chaque résultat d'outil réduit la transcription sans réécrire le préfixe stable dont dépend votre cache — il économise donc à la fois l'argent des tranches et l'argent du cache."},
  {title: "Comparer aux modèles à long contexte à tarif fixe au-dessus de la ligne", body: "Quand votre pointe dépasse de façon fiable le seuil, un modèle au prix affiché plus bas et au seuil pire peut perdre face à un modèle au prix affiché plus haut et sans seuil du tout. Refaites la comparaison à votre pointe réelle, pas au prix de la grille."},
  {title: "Mesurer les étapes jusqu'à une terminaison valide", body: "Le coût par token n'est pas le coût par tâche. Un modèle qui a besoin de 28 étapes là où un autre en demande 20 peut coûter plus cher à moitié prix par token. C'est la mesure qui décide du choix de l'exécutant, et aucun fournisseur ne la publie."},
]} />

<PromptCard title="Journaliser les tokens d'entrée de pointe par exécution pour savoir dans quelle tranche vous êtes réellement facturé">{`# Pseudocode for any agent loop, any provider.
# The number you need is the MAX, not the mean.

peak_input = 0
for step in run:
    resp = call_model(messages=transcript, tools=schemas)
    peak_input = max(peak_input, resp.usage.input_tokens)
    transcript.append(resp)

print("peak input tokens:", peak_input)
# Haiku 5.5  -> expensive card above 100_000
# Muse Ember -> expensive card above 200_000`}</PromptCard>

## Partie 3 — Lire honnêtement le tableau de benchmarks de Meta

Meta a publié dix lignes de comparaison, toutes à l'effort de raisonnement maximal, face à Claude Haiku 5.5 et GPT-6 Luna. Ember en gagne huit, en égalise une et en perd une.

| Benchmark | Muse Ember | Haiku 5.5 | GPT-6 Luna | Mesuré par |
|---|---|---|---|---|
| AutomationBench-AA | **37,8 %** | 13,9 % | 20,2 % | Artificial Analysis, pass@1 strict |
| Agents' Last Exam (sous-ensemble Linux) | **61,6 %** | 57,0 % | 57,1 % | Interne à Meta |
| Personal Superintelligence Index | **46,8 %** | 36,1 % | 37,0 % | Composite interne à Meta |
| Terminal-Bench 4.0 | **40,9 %** | 39,2 % | 16,4 % | Meilleur harnais publié de chaque modèle |
| Coding Agent Index-AA | **46** | 37 | 31 | Artificial Analysis |
| **FrontierCode 2.0-AA** | 27,2 % | **34,9 %** | 25,2 % | Artificial Analysis |
| GDP.pdf-AA | **22,8 %** | 20,8 % | **22,8 %** | Artificial Analysis |
| OSWorld 2.1 (crédit partiel) | **69,5 %** | 68,9 % | 50,5 % | Interne à Meta |
| PerceptionBench (avec outils) | **80,6 %** | 78,6 % | 62,8 % | Interne à Meta |
| Artificial Analysis Intelligence Index v5 | **36** | **36** | 28 | Artificial Analysis |

Quatre observations qui changent la lecture.

### L'écart d'AutomationBench est le vrai titre, et c'est une affirmation différente de « il code bien »

**37,8 % contre les 13,9 % de Haiku** est un rapport de 2,7× et de loin la plus grande marge du tableau. AutomationBench-AA note l'achèvement de flux de travail métier en pass@1 strict. Ce résultat soutient une affirmation précise — Ember est inhabituellement bon pour *terminer un travail procédural en plusieurs étapes* — et c'est la preuve la plus solide du cadrage « exécutant ». Il ne dit rien de la qualité du code.

### FrontierCode est la ligne à prendre au sérieux

**Ember 27,2 %, Haiku 34,9 %** — une perte de 7,7 points, et la seule ligne qu'Ember perd. FrontierCode 2.0-AA note de vraies tâches d'ingénierie, et Meta a inclus la ligne plutôt que de l'omettre, ce qui est à son crédit.

Mettez-la à côté de Coding Agent Index-AA, où Ember gagne 46 à 37, et une image cohérente apparaît : **Ember est meilleur pour piloter une boucle d'agent de code et moins bon pour produire le code qui doit survivre à la revue.** C'est exactement le profil d'un exécutant et exactement le mauvais profil pour le modèle qui écrit votre diff de production.

### La quasi-égalité à Terminal-Bench compare trois harnais, pas trois modèles

La note 1 de Meta est la phrase la plus importante de la page. La ligne Terminal-Bench 4.0 a fait tourner **chaque modèle dans son propre meilleur harnais publié** :

- Muse Ember → **mini-swe-agent**
- Claude Haiku 5.5 → **Claude Code**
- GPT-6 Luna → **Codex**

Un résultat de 40,9 contre 39,2 sur trois *échafaudages d'agent différents* n'est pas une différence de modèle de 1,7 point. Le choix du harnais déplace à lui seul les scores agentiques de plusieurs points, ce qui est précisément le piège dont traite [Comment lire un benchmark d'IA sans se faire berner](/docs/models/reading-ai-benchmarks). Traitez cette ligne comme « à peu près comparable », pas comme une victoire.

### L'indice est une égalité ; l'efficacité est la victoire

Le tableau de Meta marque Ember et Haiku 5.5 comme meilleur résultat à **36** sur l'Intelligence Index. Le nuage de points sous-jacent est un peu moins flatteur — **Ember 35,8 à 0,136 $ par tâche, Haiku 36,2 à 0,411 $ par tâche**. L'échelle complète :

| Modèle | Coût par tâche → Indice |
|---|---|
| Muse Ember | 0,116 $ → 33,9 · 0,136 $ → **35,8** |
| Claude Haiku 5.5 | 0,092 $ → 24,6 · 0,159 $ → 29,6 · 0,248 $ → 34,3 · 0,411 $ → **36,2** |
| GPT-6 Luna | 0,073 $ → 21,4 · 0,104 $ → 23,3 · 0,152 $ → **27,8** |

Bien lue, l'affirmation de Meta n'est pas « nous battons Haiku ». C'est « nous atteignons le meilleur score de Haiku pour environ un tiers du coût par tâche, et nous battons tous les réglages de GPT-6 Luna ». Les deux sont étayées. Notez aussi que Haiku a une échelle d'effort à quatre échelons dans ces données et Ember à deux — Ember est marqué capable de raisonner, mais **Meta n'a publié aucune documentation sur les réglages d'effort** : vous ne pouvez donc pas choisir délibérément l'échelon à 0,116 $ comme vous le faites avec le paramètre `effort` de Haiku.

## Partie 4 — La verbosité qui mange une partie de la remise

Un chiffre de l'exécution indépendante de l'indice ne figure pas dans l'article de Meta : sur l'Intelligence Index, Ember a émis **environ 115 millions de tokens de sortie contre une médiane de 97,1 millions**, l'évaluateur le décrivant comme « un peu verbeux ».

C'est environ 18 % au-dessus de la médiane de sortie, sur un modèle dont les tokens de sortie coûtent 5× ses tokens d'entrée. La verbosité est le seul endroit où un exécutant bon marché rend discrètement son avantage, et elle se cumule avec le nombre d'étapes : un modèle verbeux qui écrit de longs raisonnements intermédiaires dans une transcription la fait aussi grossir plus vite — ce qui pousse l'exécution vers le seuil de 200K plus tôt.

Le contre-exemple est réel, pourtant, et vient de partenaires de lancement plutôt que de Meta : You.com a rapporté un **p95 de latence de 2,2 secondes** et **36 à 48 % de tokens de sortie en moins** dans ses propres tests de code, et Cloudflare a rapporté qu'il tournait **jusqu'à 30 % plus vite en queue de distribution** que le modèle comparable testé. Ce sont des citations de partenaires dans un article de lancement — utiles comme direction, pas une mesure indépendante.

<Callout type="note" items={[
  "Ces deux conclusions sont réellement en conflit : l'exécution indépendante de l'indice a mesuré une verbosité supérieure à la médiane, tandis qu'un partenaire de lancement a mesuré 36 à 48 % de tokens de sortie en moins que son modèle en place. Les deux peuvent être vraies — la verbosité dépend de la charge de travail, et You.com comparait à une base différente de la médiane de l'indice. La résolution est de mesurer les tokens de sortie par tâche terminée sur votre propre charge de travail avant de modéliser les économies.",
]} />

## Partie 5 — Ce que Meta n'a pas livré

Les manques sont aussi instructifs que les spécifications, et ils vont tous dans la même direction.

- **Pas de poids.** Ember est propriétaire et servi par Meta. Il ne fait pas partie de la gamme à poids ouverts de Meta.
- **Pas de nombre de paramètres, pas de note d'architecture, pas de fiche de modèle.** « Le plus petit et le plus efficace » est toute la divulgation.
- **Pas d'échelle d'effort de raisonnement.** Le modèle est décrit comme capable de raisonner sans réglages publiés, ce qui veut dire que vous ne pouvez pas régler vous-même l'échelon coût/qualité.
- **Pas de date limite de connaissances, pas de limites de débit, pas de prix d'écriture en cache, pas de tarif en batch.**
- **Pas de chiffres de débit indépendants.** Pas de tokens par seconde, pas de délai avant le premier token, pas de temps par tâche venant d'un tiers.
- **La modalité est contestée.** Meta affirme une compréhension native du texte, de l'image, de l'audio et de la vidéo ; les listes indépendantes au moment de la rédaction notent l'entrée texte et image avec sortie texte. Si l'entrée audio ou vidéo est déterminante pour vous, vérifiez-la sur la page du modèle en ligne avant de construire dessus.

Côté sécurité, Meta dit qu'Ember a été évalué selon son Superintelligence Scaling Framework sur les risques chimique/biologique, cybersécurité et perte de contrôle et est resté sous les seuils de haut risque du cadre, et que malgré sa taille il a reçu le même entraînement de sécurité de base — y compris des tests de résistance aux instructions cachées dans des pages web, des documents et des sorties d'outils. Ce dernier point est pertinent pour un exécutant qui passera sa vie à lire des sorties d'outils non fiables ; voir [l'injection de prompt](/docs/security/prompt-injection) pour savoir pourquoi c'est la bonne chose à tester et pourquoi réussir une évaluation interne n'est pas une garantie.

## Partie 6 — Où il s'insère

Le cadrage de Meta est explicite : **Muse Wonder pour les problèmes les plus difficiles, Muse Spark pour le code et les flux agentiques, Muse Ember pour le travail répétable à grande échelle.** Pour mémoire, Muse Spark 1.3 obtient 37 sur l'indice à **2,39 $ par tâche** sur une grille de 1,25 $/4,25 $ — donc dans la gamme de Meta elle-même, Ember est à un point d'indice de Spark 1.3 pour environ **1/17e du coût par tâche**.

Disponibilité : Muse Code et la Meta Model API, avec prise en charge de l'API Responses ; Ember, Spark et Wonder sont aussi proposés sur Google Cloud et Oracle Cloud. Le partenaire de lancement Cline l'a décrit comme conçu pour le travail de sous-agents comme le code et l'analyse de documents.

Le verdict honnête est celui vers lequel pointent le prix et la forme des benchmarks : **tout chez Ember dit exécutant, et rien de publié ne dit planificateur.** Mettez un modèle de pointe sur les décisions et Ember sur le volume. Si vous construisez cette forme à deux paliers, les [patrons de routage de modèles](/docs/models/model-routing-patterns) couvrent la mécanique, et [pourquoi les agents brûlent des tokens](/docs/models/why-agents-burn-tokens) couvre l'origine réelle du volume.

<Flashcards cards={[
  {front: "Les tranches de prix de Muse Ember", back: "Prompt ≤200K : 0,10 $ en entrée / 0,004 $ entrée en cache / 0,50 $ en sortie par MTok. >200K : 0,30 $ / 0,012 $ / 1,50 $ — un palier ×3 sur les trois tarifs."},
  {front: "Les tranches de prix de Haiku 5.5", back: "Prompt ≤100K : 0,10 $ / 0,50 $, lecture de cache 0,01 $. >100K : 0,50 $ / 2,50 $, lecture de cache 0,05 $ — un retarifage ×5 de la requête entière."},
  {front: "La tranche 100K-200K", back: "Haiku a déjà été retarifé ; Ember non. Ember coûte 5× moins en entrée/sortie et 12,5× moins en lectures de cache dans cette fenêtre."},
  {front: "La ligne qu'Ember perd", back: "FrontierCode 2.0-AA : 27,2 % contre 34,9 % pour Haiku 5.5 — une perte de 7,7 points sur de vraies tâches d'ingénierie notées sur leur capacité à être fusionnées."},
  {front: "Le piège de la note 1 de Meta", back: "La ligne Terminal-Bench 4.0 a fait tourner chaque modèle dans un harnais différent — mini-swe-agent pour Ember, Claude Code pour Haiku, Codex pour Luna. Ce n'est pas une comparaison propre de modèles."},
  {front: "Pourquoi budgéter selon le contexte de pointe", back: "Une grille tarifaire selon la longueur du prompt retarife la requête qui franchit le seuil. Le nombre d'entrées maximal d'une exécution décide de la facture ; la moyenne la masque."},
  {front: "L'échelle à trois modèles de Meta", back: "Muse Wonder planifie les problèmes les plus difficiles, Muse Spark gère le code et les flux agentiques, Muse Ember exécute le travail répétable à volume."},
  {front: "Tokens de sortie max", back: "512K pour Muse Ember, contre 128K pour Haiku 5.5 — les deux sur une fenêtre de contexte de 1M de tokens."},
]} />

<Quiz title="Vérifiez-vous" questions={[
  {q: "Muse Ember et Haiku 5.5 affichent tous deux 0,10 $/0,50 $ par MTok. Sur un prompt de 150 000 tokens, comment se comparent-ils ?", options: ["Toujours identiques — le prix affiché est le prix", "Ember est environ 5× moins cher, parce que Haiku a été retarifé au-delà de 100K et pas Ember", "Haiku est moins cher, parce que son seuil n'affecte que les tokens au-delà de 100K"], answer: 1, explain: "La grille chère de Haiku 5.5 commence au-dessus de 100 000 tokens (0,50 $/2,50 $) ; celle d'Ember au-dessus de 200 000. À 150K, Ember est encore à 0,10 $/0,50 $ et Haiku non — un écart de 5× en entrée et en sortie, et de 12,5× sur les lectures de cache."},
  {q: "Qu'advient-il de l'avantage de prix d'Ember une fois vos prompts au-delà de 200 000 tokens ?", options: ["Il disparaît entièrement — les deux deviennent identiques", "Il se resserre d'environ 5× à environ 1,67× en entrée et en sortie", "Il grandit, car Ember n'a pas de tranche supérieure"], answer: 1, explain: "Au-dessus de 200K, Ember passe à 0,30 $/1,50 $ tandis que Haiku est à 0,50 $/2,50 $. Le rapport tombe de 5× à environ 1,67×, donc d'autres facteurs doivent guider la décision dans ce régime."},
  {q: "Pourquoi budgéter une boucle d'agent selon le contexte de pointe plutôt que le contexte moyen ?", options: ["Parce que les fournisseurs facturent de toute façon sur la moyenne, donc la pointe est une marge de sécurité", "Parce qu'une grille tarifaire selon la longueur du prompt retarife la requête qui franchit le seuil, donc une seule étape tardive peut être facturée au tarif cher", "Parce que le contexte de pointe détermine votre fenêtre de contexte, pas votre prix"], answer: 1, explain: "Les seuils agissent par requête. Une exécution qui fait 90K tokens en moyenne mais culmine à 210K a des étapes facturées sur la grille chère. La moyenne masque précisément les étapes qui coûtent le plus."},
  {q: "Sur quelle ligne de benchmark Muse Ember perd-il face à Claude Haiku 5.5 dans le tableau de Meta ?", options: ["AutomationBench-AA", "Coding Agent Index-AA", "FrontierCode 2.0-AA"], answer: 2, explain: "FrontierCode 2.0-AA : 27,2 % pour Ember contre 34,9 % pour Haiku 5.5 — la seule ligne qu'Ember perd, et celle qui note de vraies tâches d'ingénierie."},
  {q: "Que révèle la note 1 de l'article de Meta sur la comparaison Terminal-Bench 4.0 ?", options: ["Que les scores étaient auto-déclarés sans évaluateur", "Que chaque modèle a tourné dans un harnais d'agent différent — respectivement mini-swe-agent, Claude Code et Codex", "Que le benchmark a été exécuté à faible effort de raisonnement"], answer: 1, explain: "Chaque modèle a été exécuté dans son propre meilleur harnais publié. Le seul choix du harnais déplace les scores agentiques de plusieurs points : un résultat de 40,9 contre 39,2 sur trois échafaudages n'est donc pas une différence de modèle propre."},
  {q: "Quel chiffre de Muse Ember N'est PAS divulgué par Meta ?", options: ["Le plafond de sortie de 512K", "Le prix d'entrée en cache de 0,004 $/M", "Le nombre de paramètres"], answer: 2, explain: "Meta a publié la fenêtre de contexte, le plafond de sortie et la grille tarifaire complète, mais ni nombre de paramètres, ni note d'architecture, ni fiche de modèle — seulement la description « le plus petit et le plus efficace »."},
  {q: "Les données d'indice de Meta montrent Ember à 35,8 et Haiku 5.5 à 36,2. Quelle est l'affirmation défendable ?", options: ["Ember est le modèle le plus intelligent", "Ember atteint à peu près le meilleur score de Haiku pour environ un tiers du coût par tâche", "Les deux modèles sont indiscernables sur tous les benchmarks"], answer: 1, explain: "Haiku devance de peu le score de l'indice (0,411 $/tâche pour 36,2 contre 0,136 $ pour 35,8 chez Ember). L'affirmation étayée est l'efficacité — une qualité comparable par tâche à environ un tiers du coût — pas la supériorité."}
]} />

## Sources et lectures complémentaires

- [Muse Ember — article de lancement de Meta](https://research.meta.ai/blog/muse-ember) — la source primaire : grille tarifaire, tableau de benchmarks à dix lignes, note 1 (harnais par modèle) et note 2 (la tranche &gt;200K), le positionnement Wonder/Spark/Ember, les citations de partenaires de Cloudflare, You.com et Cline, et le résumé de sécurité du Superintelligence Scaling Framework
- [Build with Muse Ember — blog développeur de Meta](https://dev.meta.ai/resources/blog/build-with-muse-ember) — la fiche modèle destinée aux développeurs, où la disponibilité et les détails de modalité sont tenus à jour
- [Muse Wonder — article de lancement de Meta](https://research.meta.ai/blog/muse-wonder) — le planificateur au sommet de l'échelle dont Ember occupe le bas
- [Introducing Muse Spark 1.3 — Meta](https://research.meta.ai/blog/introducing-muse-spark-1-3) — l'échelon du milieu, et le chiffre de 2,39 $ par tâche auquel Ember est comparé
- [Muse Ember: the executor tier and its 200K price cliff — OrcaRouter](https://www.orcarouter.ai/blog/muse-ember-agent-loop-executor) — l'analyse indépendante qui a établi l'arithmétique des tranches et la règle de budget pointe contre moyenne, et rapporté le nombre de tokens de sortie supérieur à la médiane
- [Artificial Analysis](https://artificialanalysis.ai/) — l'évaluateur derrière chaque ligne du tableau de Meta marquée « -AA », plus le nuage de points de l'Intelligence Index v5 et la note sur la verbosité
- [Meta releases Muse Ember — TechCrunch](https://techcrunch.com/2026/11/09/meta-releases-muse-ember-a-new-lightweight-model-for-agent-execution/) — couverture du jour du lancement et place du modèle dans la séquence de sorties 2026 de Meta

## Suite

- [Claude Haiku 5.5 : le seuil de prix à 100K](/docs/models/haiku-5-5-the-100k-price-cliff) — l'autre moitié de cette comparaison, en détail : où se situe le seuil en mots anglais, le piège de la lecture de cache, et le seul levier où réduire un prompt de 21 % coupe 84 % du coût
- [Muse Code + Muse Spark 1.2 : l'agent de code en terminal de Meta](/docs/models/muse-code-and-spark-1-2) — le produit dans lequel Ember est livré, et l'offre contributeur qui a tarifé Spark au tarif d'Ember en échange de vos prompts
- [Patrons de routage de modèles](/docs/models/model-routing-patterns) — comment câbler réellement une séparation planificateur plus exécutant sans que la couche de routage ne mange les économies
- [Comment lire un benchmark d'IA sans se faire berner](/docs/models/reading-ai-benchmarks) — à lire avant de croire une ligne de n'importe quel tableau de lancement, y compris ceux ci-dessus

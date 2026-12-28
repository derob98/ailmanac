# Harnais pour agents de longue durée

> Source: https://derob98.github.io/ailmanac/fr/docs/frontiers/long-running-agent-harnesses · AILmanac (CC BY 4.0) · last verified 2026-08-08

Quand le travail d'un agent dépasse une seule fenêtre de contexte, le harnais — l'échafaudage autour du modèle qui porte l'état, vérifie la progression et reprend après une défaillance d'une session à l'autre — compte autant que le modèle lui-même.

<LevelBadge level="advanced" />

# Harnais pour agents de longue durée

<Callout type="objectives" items={[
  "Pourquoi c'est le mur de la session, et non le modèle, qui fait échouer les agents de longue durée",
  "Les deux choses qu'un harnais transmet d'une session à l'autre : les artefacts et la mémoire externe",
  "La séparation initialiseur / ouvrier, et pourquoi démarrer et continuer sont deux métiers différents",
  "Une liste de contrôle en cinq étapes pour concevoir un harnais qui résiste aux défaillances"
]} />

La plupart des guides optimisent le modèle et le prompt. Mais dès que le travail d'un agent est trop gros pour tenir dans une fenêtre de contexte — un refactoring de plusieurs jours, un projet de recherche, une migration sur des centaines de fichiers —, ce qui décide du succès est rarement le modèle. C'est le **harnais** : l'échafaudage autour du modèle qui fait avancer l'état, vérifie que la progression est réelle et reprend quand une étape tourne mal.

Une définition utile : **un harnais encode tout ce que le modèle ne sait pas faire de façon fiable tout seul.** Le modèle raisonne et agit à l'intérieur d'un tour ; le harnais fait en sorte que ces tours s'additionnent en quelque chose d'une session à l'autre.

<VerifyNote lastVerified="2026-08-08" source="https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents">
Le cadrage et les motifs présentés ici s'appuient sur les articles d'ingénierie d'Anthropic, principalement « Effective harnesses for long-running agents » et son pendant « Effective context engineering for AI agents ». Lisez-les pour la version canonique, de première main.
</VerifyNote>

## Le mur de la session

Une fenêtre de contexte est un plafond rigide. La plupart des projets non triviaux ne peuvent pas être menés à terme dans une seule. Un agent de longue durée ne s'exécute donc pas comme une seule conversation géante : il s'exécute comme une *suite* de sessions bornées, chacune repartant à peu près de zéro.

Cela crée le problème central : **comment la session N+1 sait-elle ce qu'a fait la session N ?** Sans réponse, l'agent redécouvre tout (lent, coûteux, source d'erreurs) ou se contredit lui-même. Le premier rôle du harnais est de combler cet écart.

## Ce que le harnais transmet d'une session à l'autre

Le pont est construit à partir de deux choses que le modèle n'a pas nativement :

- **Les artefacts** : des sorties durables laissées dans le monde — code commité, plan écrit, journal de progression, tests mis à jour. La session suivante les lit au lieu de les redéduire.
- **La mémoire externe** : un stock soigneusement curé (fichiers, bloc-notes, liste de tâches) qui contient l'état *à fort signal* : ce qui est fait, ce qui vient ensuite, ce qui a été décidé et pourquoi. Avant que la fenêtre ne se remplisse, l'agent résume la phase terminée dans la mémoire et laisse tomber l'historique brut tour par tour. C'est la **compaction** : échanger un historique verbeux contre un résumé comprimé qu'on peut recharger.

La discipline est la même que pour l'[ingénierie de contexte](/docs/frontiers/context-engineering) : non pas « tout retenir », mais « transmettre le plus petit ensemble de tokens à fort signal qui permette à la session suivante de continuer correctement ».

## Le motif initialiseur-ouvrier

Un motif décrit par Anthropic pour le Claude Agent SDK sépare le travail en deux :

- Un **initialiseur** s'exécute une seule fois, à la première session : il met en place l'environnement — dépendances, configuration, carte de la base de code, plan — pour que les sessions suivantes n'en paient pas le coût à chaque fois.
- Un **ouvrier** s'exécute à chaque session suivante : il fait avancer le travail d'un incrément et, point crucial, **laisse des artefacts clairs au prochain ouvrier** avant de s'arrêter.

L'idée est que « démarrer le travail » et « continuer le travail » sont deux métiers différents, avec des besoins de contexte différents. Les confondre fait gaspiller la fenêtre à tout réinitialiser à chaque fois.

## La vérification fait partie du harnais, pas d'un après-coup

Un agent de longue durée cumule ses propres erreurs : une hypothèse fausse à la session 2 devient le socle des sessions 3 à 30. Le harnais doit rendre la progression *vérifiable* — des tests qu'il peut lancer, un build qu'il peut casser, un linter, une « définition de terminé » explicite — pour que l'agent repère la dérive tôt au lieu de construire en toute confiance sur du sable.

C'est l'[écart capacité–fiabilité](/docs/frontiers/the-capability-reliability-gap) sous forme opérationnelle : le modèle est capable de l'étape, mais seule une boucle de vérification rend fiable une *suite* d'étapes. L'endroit où vous laissez l'agent agir sans ce contrôle est exactement celui où vous l'avez placé sur l'[échelle de confiance](/docs/frontiers/the-trust-ladder).

## Concevoir son propre harnais

Une liste de contrôle pratique quand le travail dépassera une fenêtre :

<Steps items={[
  {title: "Externaliser l'état tôt", body: "Décidez dès maintenant où vit la progression — un `PROGRESS.md`, une liste de tâches, des commits — et non quand le contexte est déjà plein."},
  {title: "Rendre les sessions reprenables", body: "Chaque session doit pouvoir démarrer à partir des seuls artefacts. Si elle a besoin de la conversation précédente pour avoir du sens, le harnais laisse fuir de l'état."},
  {title: "Compacter délibérément", body: "Résumez les phases terminées dans la mémoire avant que la fenêtre n'impose une troncature brouillonne."},
  {title: "Prévoir un point de contrôle", body: "Donnez à l'agent une commande qui répond à « le travail est-il toujours correct ? » — et faites-la exécuter avant de déclarer une étape terminée."},
  {title: "Prévoir la reprise", body: "Partez du principe qu'une session échouera en pleine étape. La suivante doit détecter l'état à moitié fait et continuer, sans le dupliquer ni le corrompre."}
]} />

À retenir : pour les tâches courtes, optimisez le prompt. Pour le travail qui s'étend sur plusieurs sessions, **optimisez le harnais** : c'est la partie qui fait d'un modèle capable un modèle fiable.

<Flashcards cards={[
  {front: "Harnais", back: "L'échafaudage autour du modèle qui encode tout ce qu'il ne sait pas faire de façon fiable seul : porter l'état, vérifier la progression, reprendre après une défaillance d'une session à l'autre."},
  {front: "Artefacts", back: "Sorties durables laissées dans le monde — code commité, plan écrit, journal de progression, tests mis à jour — que la session suivante lit au lieu de les redéduire."},
  {front: "Compaction", back: "Résumer une phase terminée dans la mémoire externe avant que la fenêtre ne se remplisse, en échangeant un historique verbeux contre un résumé comprimé et rechargeable."},
  {front: "Initialiseur contre ouvrier", back: "L'initialiseur s'exécute une fois pour mettre en place l'environnement, la configuration, la carte de la base de code et le plan ; l'ouvrier s'exécute à chaque session suivante, fait un incrément et laisse des artefacts clairs au suivant."}
]} />

<Quiz questions={[
  {q: "Une nouvelle session ne comprend sa tâche qu'en relisant la conversation précédente. Que cela vous apprend-il ?", options: ["Le modèle est trop petit", "Le harnais laisse fuir de l'état : les sessions devraient reprendre à partir des seuls artefacts", "La compaction fonctionne comme prévu", "L'initialiseur s'est exécuté deux fois"], answer: 1, explain: "Chaque session doit pouvoir démarrer à partir des seuls artefacts ; avoir besoin de la conversation précédente signifie que le harnais laisse fuir de l'état."},
  {q: "Pourquoi séparer le travail en initialiseur et ouvrier ?", options: ["Les ouvriers ne peuvent pas appeler d'outils", "Démarrer le travail et le continuer ont des besoins de contexte différents, donc réinitialiser à chaque session gaspille la fenêtre", "Le Agent SDK exige deux modèles", "Cela supprime le besoin de vérification"], answer: 1, explain: "L'initialiseur paie le coût de mise en place une fois ; chaque ouvrier fait un incrément et laisse des artefacts — les confondre fait gaspiller la fenêtre à tout réinitialiser à chaque fois."},
  {q: "Pourquoi la vérification fait-elle partie du harnais plutôt qu'un après-coup ?", options: ["Les erreurs se cumulent d'une session à l'autre — une hypothèse fausse au départ devient le socle de tout ce qui suit", "Les tests rendent le modèle plus rapide", "La vérification remplace la mémoire externe", "Les linters réduisent le coût en tokens"], answer: 0, explain: "Un agent de longue durée cumule ses propres erreurs ; une progression vérifiable (tests, builds, définition de terminé) détecte la dérive tôt."}
]} />

<Callout type="takeaways" items={[
  "Pour les tâches courtes, optimisez le prompt ; pour le travail qui s'étend sur plusieurs sessions, optimisez le harnais",
  "Franchissez le mur de la session avec des artefacts et une mémoire externe curée, compactée délibérément",
  "Séparez la mise en place unique (initialiseur) de la progression par incréments (ouvrier)",
  "Rendez la progression vérifiable et les sessions reprenables — puis prévoyez qu'une session échoue en pleine étape"
]} />

## Suite

- [Ingénierie de contexte](/docs/frontiers/context-engineering) — curer la fenêtre que le harnais recharge
- [L'écart capacité–fiabilité](/docs/frontiers/the-capability-reliability-gap) — pourquoi les boucles de vérification comptent
- [L'Échelle de confiance](/docs/frontiers/the-trust-ladder) — quelle autonomie accorder
- [Sous-agents](/docs/claude-code/subagents) et [Mode headless et Agent SDK](/docs/claude-code/headless-and-agent-sdk) — construire des harnais avec Claude Code
- [Runtimes d'agents : isolats contre conteneurs](/docs/frontiers/agent-runtimes-isolates-vs-containers) — la primitive de calcul sur laquelle tourne le harnais

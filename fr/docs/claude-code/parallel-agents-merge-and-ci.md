# Agents parallèles au moment de la fusion : conflits d'intention et mur de la CI (2026)

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-code/parallel-agents-merge-and-ci · AILmanac (CC BY 4.0) · last verified 2026-09-22

Les worktrees empêchent les agents d'écraser les fichiers les uns des autres. Ils n'empêchent pas deux plans qui ne peuvent pas être vrais en même temps de fusionner proprement. La couche de coordination au-dessus de Git (le protocole de Foremerge, décodé) et la chirurgie de CI que Linear a menée quand les agents ont commencé à ajouter 2 000 tests par semaine — avec tous les chiffres.

<LevelBadge level="advanced" />

<VerifyNote lastVerified="2026-09-22" source="Linear engineering post 'AI coding has made CI a bottleneck, so we reworked ours to keep up' by Mufeez Amjad, Sept 21 2026 (linear.app/now/ci-bottleneck-reworked) and its Hacker News thread (item 49792067); github.com/naw103/foremerge — README, docs/protocol.md, docs/conflict-detection.md — Apache-2.0, Rust, repo created Aug 21 2026, v0.4.3 released Sept 18 2026, 491 stars on Sept 22 2026 per the GitHub API; Show HN thread item 49789356. Star counts, version numbers and one company's CI timings all decay fast — the mechanisms and the ratios are the durable part." />

<Callout type="objectives" items={[
  "Nommer les trois modes de défaillance qui survivent à l'isolation par worktree — et pourquoi une fusion git propre n'est pas la preuve que deux plans d'agents sont compatibles",
  "Lire les vraies règles d'un protocole de coordination : portées sémantiques, opérations qui préservent vs qui ne préservent pas, et les cinq règles de conflit livrées par Foremerge",
  "Comprendre pourquoi le chemin de détection est volontairement déterministe, sans modèle, et pourquoi les claims sont des baux consultatifs plutôt que des verrous",
  "Trouver le vrai chemin critique de votre CI — les courts jobs de contrôle, pas les longs shards de tests — à l'aide des chiffres avant/après mesurés par Linear",
  "Connaître la taxe du sharding : pourquoi doubler les shards ne divise pas le temps réel par deux, et ce qui doit devenir bon marché en premier"
]} />

Les 21 et 22 septembre 2026, deux histoires ont atteint la page d'accueil de Hacker News à un jour d'écart. L'une était un article d'ingénierie de Linear intitulé *« AI coding has made CI a bottleneck, so we reworked ours to keep up »*. L'autre était un Show HN pour **Foremerge**, un outil dont l'argument est « détecter les conflits d'intention avant les conflits de code ».

Elles décrivent la même chose depuis deux extrémités opposées. Les agents ont rendu la production d'un diff presque gratuite. Tout ce qui vient après le diff — prouver qu'il est correct, prouver qu'il est compatible avec les quatre autres diffs que vos autres agents écrivent en ce moment — coûte toujours ce que cela a toujours coûté. C'est donc là que se forme la file d'attente.

AILmanac couvre déjà la moitié humaine de ce problème dans [Le goulot d'étranglement de la vérification](/docs/frontiers/the-verification-bottleneck), et l'isolation au niveau des fichiers dans [Git Worktrees](/docs/claude-code/worktrees). Cette page est la mécanique intermédiaire : ce qui casse quand plusieurs agents travaillent sur un seul dépôt à la fois, et que faire concrètement.

---

## Partie 1 — Git compare des diffs. Il ne peut pas comparer des plans.

Un worktree donne à chaque session son propre répertoire et sa propre branche. Cela résout exactement un problème : deux processus qui écrivent le même fichier en même temps. Cela ne fait rien contre la défaillance plus coûteuse, qui est celle de deux *plans* qui ne peuvent pas être vrais ensemble.

L'exemple canonique de l'auteur de Foremerge : une session a remplacé `PaymentService` par une implémentation spécifique à Stripe, tandis qu'une autre a ajouté la prise en charge de PayPal par-dessus l'abstraction d'origine. Git a fusionné les deux branches proprement. La seconde modification dépendait désormais d'un point d'extension que la première avait supprimé.

Rien dans la mécanique de fusion n'aurait pu l'attraper, parce que rien dans la mécanique de fusion ne sait ce que chaque agent *essayait de faire*.

| Mode de défaillance | À quoi cela ressemble | Pourquoi l'isolation n'aide pas |
| --- | --- | --- |
| **Destructif vs additif** | L'agent A remplace ou supprime ce que l'agent B étend | Les deux diffs touchent des lignes différentes, voire des fichiers différents — la fusion est propre, la conception est cassée |
| **Travail en double** | Deux agents résolvent le même problème sous des angles différents | Aucune des branches n'est en conflit ; vous payez deux fois, puis encore pour réconcilier |
| **Dérive de contrat** | Un agent change une API, un schéma ou une configuration ; un autre code contre l'ancienne forme | Ça compile. Ça part en production. Ça échoue à l'exécution |

L'auteur rapporte un cas de production où deux jobs « started rearranging the same matching schema from opposite ends » et la perte de données est apparue trois jours plus tard en production. C'est la forme de cette classe de bugs : silencieux à la fusion, coûteux plus tard.

<Callout type="key" items={["Les worktrees isolent les fichiers. Les files de fusion sérialisent l'intégration. Aucune des deux couches n'a de représentation de l'intention, donc aucune ne peut détecter un conflit qui n'existe qu'entre deux plans."]} />

---

## Partie 2 — Ce que fait réellement une couche de coordination

**[Foremerge](https://github.com/naw103/foremerge)** est l'instance concrète qui mérite d'être étudiée, non parce que vous devez l'adopter, mais parce que ses décisions de conception sont celles que toute équipe rencontre en essayant de résoudre cela en interne. Apache-2.0, écrit en Rust, dépôt ouvert le 21 août 2026, en v0.4.3 au 18 septembre et 491 étoiles au 22 septembre.

L'idée : les agents **déclarent ce qu'ils sont sur le point de faire avant de le faire**, sous une forme comparable par machine. Deux plans qui ne peuvent pas être vrais ensemble entrent alors en collision dans un magasin interrogeable plutôt que dans votre fusion.

### Des portées sémantiques, pas des chemins de fichiers

Une portée est un petit objet structuré — un type, une clé et une opération — plutôt qu'un chemin :

```json
{ "kind": "symbol", "key": "PaymentService", "operation": "replace" }
```

Types reconnus : `symbol`, `api`, `schema`, `config`, `infra`, `test`, `migration`, `env`, `file`, `component`, `contract`, `domain`. Le type et la clé sont mis en minuscules pour la comparaison canonique.

La distinction décisive est dans l'opération, et c'est la partie que la plupart des gens ratent quand ils esquissent cela eux-mêmes :

- **Préservante** — `add`, `extend`, `modify`. Tout ce qui dépend de cet élément continue de fonctionner.
- **Non préservante** — `replace`, `remove`, `rename`, `migrate`. Ce n'est pas le cas.

Ce seul binaire transforme « deux agents ont touché `PaymentService` » (inutile, cela arrive constamment) en « un agent supprime le point d'extension sur lequel l'autre construit » (exploitable).

### Les cinq règles, fidèles au comportement

| Règle | Se déclenche quand | Gravité |
| --- | --- | --- |
| **FM-C001** Destructif vs additif | Un côté non préservant, l'autre préservant, sur des portées qui se chevauchent | HIGH quand les deux opérations ont été déclarées explicitement ; MEDIUM quand elles sont déduites |
| **FM-C002** Réécriture divergente | Les deux côtés non préservants sur la même portée | HIGH affirmé / MEDIUM signalé — demande aux agents de choisir d'abord une conception cible |
| **FM-C003** Contrat partagé | Les deux côtés préservants sur une portée qui se chevauche | MEDIUM, jamais affirmé — une note de coordination ; les changements peuvent très bien être compatibles |
| **FM-C004** Travail en double | Similarité de résumé — tokenisé, CamelCase découpé, mots vides retirés — avec Jaccard ≥ 0,62, ou opérations identiques plus portées qui se chevauchent au-dessus de 0,42 | MEDIUM, jamais affirmé |
| **FM-C005** Claim qui se chevauche | Un claim actif existe déjà sur la même portée canonique | MEDIUM, avertissement souple — le nouveau claim est quand même créé |

Deux détails sont à emprunter même si vous n'installez jamais l'outil. Premièrement, **seules les correspondances exactes de portée canonique peuvent affirmer un constat** ; tout ce qui est déduit ou apparié de façon lâche est rétrogradé en MEDIUM et simplement signalé. Deuxièmement, passer outre un constat HIGH exige une justification écrite non vide — l'échappatoire existe, mais elle laisse une trace.

### Trois refus délibérés

<Steps items={[
  {title: "Pas de verrous — les claims sont des baux consultatifs", body: "Un claim porte une durée de bail en secondes et ne devient jamais une propriété exclusive. Le raisonnement est opérationnel : un agent planté qui détient un verrou strict bloque toute la flotte. Le travail abandonné expire de lui-même. Le modèle de menace est énoncé clairement : des agents faillibles, pas des agents adverses."},
  {title: "Pas de modèle dans le chemin de détection", body: "La détection de conflits est déterministe et heuristique — mêmes entrées, même réponse, à chaque exécution. L'argument de l'auteur : un juge qui change d'avis d'une exécution à l'autre détruit exactement la confiance que la couche existe pour offrir. Cela signifie aussi que vous pouvez tester unitairement vos règles de conflit, ce qu'un arbitre LLM ne permet pas."},
  {title: "Pas de blocage de fusion", body: "Les files de fusion sont explicitement hors périmètre — l'hébergeur Git s'en charge. C'est une couche en amont du code, qui ne remplace ni la revue de code, ni la CI, ni la gouvernance d'architecture."}
]} />

### Où vit l'état — la partie élégante

L'état est un unique fichier SQLite en mode WAL dans `.git/foremerge/state.sqlite3`. Pas de serveur, pas de démon, pas d'infrastructure. Et comme tous les worktrees d'un dépôt partagent déjà le répertoire Git commun, **l'état de coordination partagé entre worktrees vient gratuitement** — ce qui a rendu l'isolation possible est aussi ce qui rend la coordination possible.

<PromptCard title="Le brancher à une flotte de sessions Claude Code">{`# install + initialise coordination in the repo
curl -fsSL https://foremerge.com/install.sh | sh
foremerge init
foremerge setup all      # wires the agent clients (Claude Code, Codex, Cursor) over MCP

# what an agent does before it writes a line of code
foremerge intent publish
foremerge work claim
foremerge changeset accept`}</PromptCard>

### Le problème de conformité qu'aucune ingénierie ne fait disparaître

Le protocole ne fonctionne que si les agents publient réellement leur intention. Avec MCP dans la boucle, l'auteur soutient que la conformité est forte parce que déclarer une intention n'est qu'un appel d'outil de plus dans la boucle de l'agent — même mécanisme que n'importe quel autre [serveur MCP](/docs/claude-code/mcp). Foremerge expose ainsi 18 outils de cycle de vie, dont `publish_intent`, `publish_changeset` et `run_verification`, et installe des skills natives lors de la configuration.

Sans MCP, la conformité est ce que votre prompt système parvient à persuader le modèle de faire — autrement dit, peu fiable précisément au moment où la flotte devient occupée.

<Callout type="warning" items={["Pas encore de benchmarks publiés, les commandes de validation ne sont pas isolées dans un bac à sable, et le projet est antérieur à la 1.0 et vieux de trois semaines au moment de la rédaction. Considérez le protocole comme la leçon et le binaire comme une expérience.","Une couche de coordination ajoute une étape à la boucle de chaque agent. Si votre flotte compte deux sessions, la charge n'en vaut pas la peine — des worktrees plus une politique de branches de courte durée restent gagnants."]} />

---

## Partie 3 — Le mur de la CI, chiffres à l'appui

Passons maintenant à l'autre extrémité. L'équipe d'ingénierie de Linear a publié l'arithmétique de ce qui se passe quand les agents sont productifs : la suite de tests a **presque quadruplé depuis le début de l'année**, en croissant d'environ **2 000 tests par semaine**.

Leur titre honnête : après tout le travail ci-dessous, l'attente médiane d'une pull request est passée de **plus de 6 minutes à un peu plus de 5**. Sans les optimisations, la même suite ferait maintenant attendre les développeurs **environ 11 minutes**. Ce cadrage est la vraie leçon — l'essentiel de l'effort a servi à faire du surplace face à une suite qui double sur vous.

### Le chemin critique, ce sont les jobs courts

L'intuition dit d'optimiser les longs shards de tests. Les mesures disent autre chose. Chaque exécution commence par des jobs de contrôle qui vérifient quels chemins une PR a touchés et si ces tests ont déjà réussi pour les mêmes entrées. Aucun des huit shards de tests d'API ne peut démarrer avant leur fin — quelques secondes gagnées sur un minuscule job profitent donc à chaque job en aval.

| Travail de contrôle | Avant | Après |
| --- | --- | --- |
| Détection de changements, exécution la plus lente | 138 s | 37 s |
| Détection de changements, médiane | 26 s | 8 s |
| Checkout sur le contrôle le plus lent | 94 s | 20 s |
| Jobs de contrôle sans aucun checkout | 27 s | 7 s |
| Gain sur le chemin de fusion par pull request d'API | — | 42 s |

Deux astuces précises : un **checkout partiel, sans blobs et à historique limité** suffisait à la détection de changements (encore ~11 s), et `actions/checkout` a été remplacé par une action composite qui réessaie avec un délai croissant et définit `GIT_HTTP_LOW_SPEED_LIMIT` / `GIT_HTTP_LOW_SPEED_TIME` pour qu'une connexion bloquée abandonne au bout d'environ 30 secondes au lieu de figer l'exécution.

Puis le gain le plus économique du tableau : **sept contrôles indépendants** démarraient chacun un runner, extrayaient le dépôt et installaient les dépendances pour quelques secondes de vrai travail. Les regrouper a fait économiser environ **87 000 minutes de runner par mois — 11,8 % de l'usage total de la CI.**

<Callout type="key" items={["Optimiser le job le plus lent raccourcit la queue. Optimiser les jobs de contrôle raccourcit l'attente de tout le monde. Mesurez le chemin critique avant de toucher à la suite de tests."]} />

### Le coût de mise en place décide jusqu'où vous pouvez découper en shards

Doubler les shards ne divise pas le temps réel par deux, car chaque shard repaie sa mise en place. Linear n'a pu passer de quatre à huit shards qu'*après* avoir rendu la mise en place par shard bon marché :

| Composante de mise en place | Avant | Après |
| --- | --- | --- |
| Mise en place par shard | 110–140 s | 67–73 s (−44 %) |
| `pnpm install` | 44–73 s | 16–18 s |
| Mise en place de la base de données (snapshots) | 12 s par conteneur | 1–2 s par conteneur |

Le résultat : à quatre shards, la mise en place consommait **8,3 minutes** au total. Après les réductions, ils ont pu faire tourner **huit shards pour 7,5 minutes** de mise en place totale — plus de parallélisme pour moins de charge agrégée. Le job critique est sorti environ **19 % plus rapide et 19 % moins cher**, le shard le plus lent passant de **5,25 à 4,33 minutes** et le temps de runner total des shards d'API de **32,8 à 22 minutes par exécution**.

### Changez d'outil avant de réécrire les règles

Les plus gros gains individuels n'étaient pas astucieux — ils consistaient à remplacer une implémentation lente par une rapide qui fait le même travail.

| Changement | Effet mesuré |
| --- | --- |
| Runners hébergés par GitHub → runners tiers | Jobs **34 % plus rapides** en moyenne ; charges `tsc` **−52 %** |
| `tsc` → `tsgo` | Médiane hebdomadaire de la vérification TypeScript **−73 %** |
| Règles de lint personnalisées sensibles aux types → analyse statique AST seule | Lint de l'API **−68 %**, lint du dépôt entier **−55 %** (plus d'autres économies grâce à Oxlint) |
| Projet Vitest en opt-in avec `isolate: false` | Temps de shard **300–379 s → ~195 s**, soit environ **17 %** des dépenses mensuelles de CI |

Ce dernier point est un vrai compromis, pas un repas gratuit : désactiver l'isolation permet à des fichiers de test sûrs de partager un registre de modules dans chaque worker. C'est en opt-in par projet précisément parce qu'un test qui modifie l'état d'un module va désormais empoisonner ses voisins. Des tests plus rapides, des garanties plus faibles — décidez en connaissance de cause.

### Le contrepoint du fil de discussion

La discussion Hacker News n'a pas laissé passer la prémisse sans contestation, et l'objection mérite d'être retenue : *un agent qui ajoute 2 000 tests par semaine n'ajoute pas forcément la valeur de signal de 2 000 tests.* Plusieurs commentateurs ont décrit des agents écrivant de grands volumes de tests de faible valeur de manière inefficace, ce qui gonfle le coût de la CI pour toujours et rend les changements futurs plus difficiles — chacun de ces tests est une chose qu'un refactoring ultérieur devra satisfaire ou supprimer.

Avant de passer un trimestre à rendre la CI 19 % plus rapide, il vaut la peine de se demander si une partie de la suite devrait exister. Un test qui n'échoue jamais pour une vraie raison est un pur coût de possession.

---

## Que faire cette semaine

<Steps items={[
  {title: "1. Mesurez l'attente, pas la durée d'exécution", body: "Relevez le temps médian entre l'ouverture de la PR et le passage au vert de tous les contrôles sur les 30 derniers jours. Puis découpez-le : quelle part relève du contrôle/de la mise en place avant tout vrai travail, et quelle part de l'exécution réelle des tests ? La plupart des équipes ne l'ont jamais regardé et sont surprises par le rapport."},
  {title: "2. Trouvez chaque job qui démarre un runner pour moins de 30 secondes de travail", body: "Chacun paie un démarrage de runner complet, un checkout et une installation des dépendances. Regroupez-les en un seul job. C'est généralement la plus grosse économie disponible et cela prend un après-midi."},
  {title: "3. Corrigez la mise en place avant d'ajouter des shards", body: "Mettez en cache ou en snapshot les parties coûteuses — installation des dépendances, création de la base. Ensuite seulement, augmentez le nombre de shards et re-mesurez : si la mise en place agrégée croît plus vite que l'exécution ne diminue, vous êtes allé un cran trop loin."},
  {title: "4. Remplacez les outils lents par des équivalents rapides", body: "Vérificateurs de types plus rapides, linters AST seuls, runners plus rapides. Cela ne change ni la sémantique ni les règles, donc coûte presque rien en revue et se révoque trivialement."},
  {title: "5. Décidez de votre politique de coordination avant que la flotte grandisse", body: "À deux agents parallèles : worktrees plus branches de courte durée. À cinq ou plus sur une même base de code : exigez un plan déclaré (portée + opération) avant le code, que ce soit un protocole comme Foremerge, un fichier de tâches partagé ou un agent principal qui possède la conception. L'ad hoc ne survit pas à la transition."},
  {title: "6. Mettez un plafond à la génération de tests", body: "Donnez à vos agents une instruction explicite dans CLAUDE.md ou AGENTS.md sur les cas où NE PAS écrire de test. Sinon, le coût de la CI croît linéairement avec la production des agents, pour toujours."}
]} />

<PromptCard title="Auditez votre propre chemin critique avec Claude Code">{`Read our CI configuration under .github/workflows (or the CI config in this repo).

Produce a table of every job with: does it block other jobs, its typical duration,
and whether it starts a runner + checkout + dependency install to do less than
30 seconds of real work.

Then answer three things:
1. Which jobs are on the critical path before any test can start?
2. Which short jobs could be batched into one, and what would that save?
3. Where does the same expensive setup step (dependency install, DB creation,
   checkout) get repeated across jobs that could share a cache or a snapshot?

Do not change any files. Output the table and the three answers only.`}</PromptCard>

---

## Termes à retenir

<Flashcards cards={[
  { front: "Conflit d'intention", back: "Deux plans d'agents qui ne peuvent pas être vrais ensemble, même si leurs diffs fusionnent proprement. Git compare des diffs ; il n'a aucune représentation de ce que chaque agent essayait de faire." },
  { front: "Portée sémantique", back: "Une cible structurée — type, clé et opération — comme un symbole nommé PaymentService qu'on remplace. Comparée canoniquement (type et clé en minuscules) plutôt que par chemin de fichier." },
  { front: "Opération préservante vs non préservante", back: "Préservante : add, extend, modify — les dépendants continuent de fonctionner. Non préservante : replace, remove, rename, migrate — ils ne le font pas. Ce binaire rend la détection de conflits utile plutôt que bruyante." },
  { front: "Bail consultatif (claim)", back: "Propriété limitée dans le temps et non exclusive d'une portée. Jamais un verrou de fichier, car un agent planté qui détient un verrou strict bloquerait toute la flotte. Les claims abandonnés expirent." },
  { front: "Constat affirmé vs signalé", back: "Seule une correspondance exacte de portée canonique avec des opérations déclarées explicitement peut affirmer un constat HIGH. Les opérations déduites et les correspondances lâches sont rétrogradées en MEDIUM et simplement signalées." },
  { front: "Job de contrôle (gating)", back: "Un court job de CI qui doit se terminer avant tout vrai travail — détection de changements, recherche de cache, checkout. Les secondes qui y sont gagnées se multiplient sur chaque job en aval, c'est pourquoi le chemin critique est généralement composé de jobs courts, pas longs." },
  { front: "Taxe du sharding", back: "Chaque shard répète la mise en place. Doubler les shards ne paie que lorsque la mise en place par shard est assez bon marché pour que la charge agrégée ne croisse pas plus vite que le temps d'exécution ne diminue." },
  { front: "Compromis d'isolation des tests (isolate: false)", back: "Laisser des fichiers de test sûrs partager un registre de modules dans un worker rend les shards bien plus rapides — Linear a mesuré 300–379 s ramenées à ~195 s — mais un test qui modifie l'état d'un module empoisonne désormais ses voisins. Opt-in par projet." }
]} />

<Quiz title="Vérifiez vos acquis" questions={[
  {
    q: "Deux agents travaillent dans des worktrees séparés. L'agent A remplace PaymentService par une classe spécifique à Stripe ; l'agent B ajoute la prise en charge de PayPal à l'abstraction d'origine. Que fait Git à la fusion ?",
    options: [
      "Lève un conflit de fusion, car les deux ont touché PaymentService",
      "Fusionne proprement les deux branches, laissant B dépendre d'un point d'extension que A a supprimé",
      "Refuse la fusion tant qu'un humain n'a pas résolu la différence sémantique"
    ],
    answer: 1,
    explain: "C'est l'exemple documenté. Les diffs ne se chevauchent pas textuellement, donc la fusion est propre — et la seconde modification dépend maintenant de quelque chose que la première a supprimé. Git compare des diffs, pas des plans."
  },
  {
    q: "Dans le modèle de Foremerge, quelle paire d'opérations sur la même portée déclenche le constat de gravité la plus élevée ?",
    options: [
      "Deux opérations préservantes (add + extend)",
      "Une non préservante et une préservante (replace + extend)",
      "Deux opérations identiques (modify + modify)"
    ],
    answer: 1,
    explain: "FM-C001, destructif vs additif : un côté replace/remove/rename/migrate tandis que l'autre est add/extend/modify. Deux opérations préservantes relèvent de FM-C003 — MEDIUM, et jamais affirmé, car elles peuvent très bien être compatibles."
  },
  {
    q: "Pourquoi les claims sont-ils des baux consultatifs plutôt que des verrous exclusifs ?",
    options: [
      "Parce que SQLite ne peut pas implémenter de verrouillage",
      "Parce qu'un seul agent planté qui détient un verrou strict bloquerait toute la flotte",
      "Parce que Git verrouille déjà les fichiers pendant une fusion"
    ],
    answer: 1,
    explain: "Raisonnement de conception énoncé : le modèle de menace est celui d'agents faillibles, pas adverses. Les verrous stricts transforment un plantage en blocage de toute la flotte ; les claims sont donc des baux consultatifs qui expirent d'eux-mêmes."
  },
  {
    q: "Pourquoi n'y a-t-il volontairement aucun LLM dans le chemin de détection des conflits ?",
    options: [
      "Le coût — exécuter un modèle sur chaque intention serait trop cher",
      "Le déterminisme — un juge qui change d'avis d'une exécution à l'autre détruit la confiance que la couche existe pour offrir",
      "La latence — les modèles sont trop lents pour un hook de pré-commit"
    ],
    answer: 1,
    explain: "Les règles sont déterministes et heuristiques : mêmes entrées, même réponse, à chaque exécution. Cela rend aussi les règles de conflit testables unitairement, ce qu'un arbitre LLM n'est pas."
  },
  {
    q: "Linear a ramené l'attente médiane des PR de plus de 6 minutes à un peu plus de 5. Quelle aurait été l'attente sans ces optimisations, sur la suite actuelle ?",
    options: [
      "Environ 7 minutes",
      "Environ 11 minutes",
      "Environ 30 minutes"
    ],
    answer: 1,
    explain: "Environ 11 minutes — presque le double. La suite ayant presque quadruplé cette année, à environ 2 000 nouveaux tests par semaine, l'essentiel de l'effort d'ingénierie a servi à faire du surplace plutôt qu'à produire une accélération visible."
  },
  {
    q: "Quel changement a fait économiser environ 87 000 minutes de runner par mois — 11,8 % de l'usage total de la CI ?",
    options: [
      "Passer de quatre à huit shards de tests",
      "Regrouper sept courts contrôles indépendants qui démarraient chacun un runner, extrayaient le dépôt et installaient les dépendances",
      "Passer de tsc à tsgo"
    ],
    answer: 1,
    explain: "Les sept minuscules contrôles payaient chacun le démarrage complet du runner, le checkout et l'installation pour quelques secondes de vrai travail. Les regrouper a été la plus grosse économie d'usage — plus que n'importe quelle optimisation de la suite de tests de la liste."
  },
  {
    q: "Pourquoi Linear n'a-t-il pas pu simplement doubler son nombre de shards de quatre à huit au départ ?",
    options: [
      "GitHub Actions plafonne les jobs concurrents à quatre",
      "Chaque shard répète la mise en place, donc plus de shards signifiait plus de charge agrégée tant que la mise en place par shard n'était pas réduite de 44 %",
      "Leur exécuteur de tests ne prenait pas en charge plus de quatre shards"
    ],
    answer: 1,
    explain: "La taxe du sharding. À quatre shards, la mise en place coûtait 8,3 minutes au total ; ce n'est qu'après avoir fait passer la mise en place par shard de 110–140 s à 67–73 s que huit shards ont pu tourner pour 7,5 minutes de mise en place totale."
  }
]} />

<Callout type="takeaways" items={[
  "Les worktrees isolent les fichiers ; ils ne peuvent pas détecter deux plans qui se contredisent. Les trois survivants de l'isolation sont les collisions destructif-vs-additif, le travail en double et la dérive de contrat.",
  "Une couche de coordination fonctionne en faisant déclarer aux agents une portée — type, clé, opération — avant d'écrire du code, et la séparation préservante vs non préservante de cette opération est ce qui rend la détection exploitable plutôt que bruyante.",
  "Gardez le chemin de détection déterministe et les claims consultatifs : un juge non reproductible détruit la confiance, et un verrou strict transforme un agent planté en flotte bloquée.",
  "Votre chemin critique de CI est probablement composé de courts jobs de contrôle, pas de longs shards de tests — le contrôle médian de détection de changements de Linear est passé de 26 s à 8 s, et regrouper sept minuscules contrôles a économisé 11,8 % de l'usage total de la CI.",
  "Le sharding est taxé par la mise en place : réduisez d'abord la mise en place par shard, puis ajoutez des shards, puis re-mesurez.",
  "Les changements d'outils (tsgo −73 % sur la vérification tsc, lint AST seul −68 %, runners tiers −34 %) ne changent aucune sémantique et sont les gains les plus économiques disponibles.",
  "Rien de tout cela ne rattrape une flotte d'agents qui génère des tests sans plafond — plafonnez la génération de tests dans CLAUDE.md ou AGENTS.md avant d'optimiser la suite qui les exécute."
]} />

## Sources et pour aller plus loin

- [AI coding has made CI a bottleneck, so we reworked ours to keep up](https://linear.app/now/ci-bottleneck-reworked) — Mufeez Amjad, Linear, 21 septembre 2026. Tous les chiffres de CI de cette page viennent de là.
- [Discussion Hacker News sur l'article de Linear](https://news.ycombinator.com/item?id=49792067) — y compris le contrepoint sur le volume de tests.
- [naw103/foremerge](https://github.com/naw103/foremerge) — Apache-2.0, Rust. Objets du protocole, CLI et intégration MCP.
- [foremerge/docs/protocol.md](https://github.com/naw103/foremerge/blob/main/docs/protocol.md) — types de portée, opérations préservantes vs non préservantes, sémantique des baux, cycle de vie des objets.
- [foremerge/docs/conflict-detection.md](https://github.com/naw103/foremerge/blob/main/docs/conflict-detection.md) — les règles FM-C001 à FM-C005 et leurs gravités.
- [Parallel coding agents without the carnage](https://dev.to/naw103/parallel-coding-agents-without-the-carnage-gf9) et [31 hard questions about coordinating parallel coding agents](https://dev.to/naw103/31-hard-questions-about-coordinating-parallel-coding-agents-answered-2md2) — les analyses des modes de défaillance par l'auteur.
- [Show HN: Foremerge](https://news.ycombinator.com/item?id=49789356) — 22 septembre 2026.
- [Documentation de git worktree](https://git-scm.com/docs/git-worktree) — la couche d'isolation qui sous-tend tout cela.

## Suite

- [Git Worktrees et flux de travail parallèles](/docs/claude-code/worktrees) — la couche d'isolation des fichiers sur laquelle s'appuie cette page
- [Limites d'une flotte de sous-agents](/docs/claude-code/subagent-fleet-limits) — combien d'agents parallèles vous pouvez réellement faire tourner avant que le coût de coordination ne domine
- [Le goulot d'étranglement de la vérification](/docs/frontiers/the-verification-bottleneck) — la moitié humaine du même problème : examiner ce que la flotte a produit
- [CI/CD pour le code écrit par des agents](/docs/playbooks/ci-for-agent-written-code) — l'arithmétique de la file de fusion et le contrôle qui empêche un agent de corriger ses propres devoirs

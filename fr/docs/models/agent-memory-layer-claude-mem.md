# La couche mémoire tierce : comment claude-mem fonctionne vraiment

> Source: https://derob98.github.io/ailmanac/fr/docs/models/agent-memory-layer-claude-mem · AILmanac (CC BY 4.0) · last verified 2026-10-26

claude-mem compte 103 000 étoiles GitHub et répond à la plainte de tout utilisateur d'agent de codage : l'agent oublie tout à la fin de la session. En dessous, c'est un second modèle qui tourne dans un démon en arrière-plan et lit chaque appel d'outil que vous faites — et sur la voie hébergée, son propre jeu de données de coûts associe cet observateur à un modèle DeepSeek, pas à Claude. Les six hooks, le contrat de codes de sortie qui peut bloquer votre session, le rappel en trois couches qui fait tenir l'arithmétique des tokens, où atterrissent les données, qui paie la compression et une checklist pour évaluer toute couche mémoire avant de l'installer.

<LevelBadge level="advanced" />

<Callout type="objectives" items={["Comprendre ce que « mémoire » signifie dans cette classe d'outils : pas une transcription sauvegardée, mais des observations extraites par un second modèle qui surveille vos appels d'outils", "Apprendre le cycle de vie en six hooks et le contrat de codes de sortie qui décide si une couche mémoire défaillante se dégrade discrètement ou bloque votre session de codage", "Voir le détail que presque personne ne vérifie : l'observateur est un modèle distinct chez un fournisseur que vous choisissez, et le propre jeu de données de coûts de claude-mem associe son observateur hébergé à un modèle DeepSeek — le contenu de votre session ne va pas forcément à Claude", "Suivre le rappel en trois couches qui fait tenir l'arithmétique des tokens — un résultat d'index de ~50-100 tokens avant une récupération de détail de ~500-1 000 tokens — et pourquoi cet ordre est toute la conception", "Savoir où atterrissent les données : SQLite avec FTS5, un magasin vectoriel Chroma qui indexe séparément chaque fait extrait, et un worker sur le port 37700 + (uid % 100)", "Déterminer qui paie la compression, et pourquoi une offre hébergée à 30 $/mois existe", "Éviter cinq modes de défaillance documentés, à commencer par celui où les tokens de raisonnement de l'observateur ont mangé le budget de sortie de la session", "Appliquer une checklist d'évaluation en huit points à toute couche mémoire d'agent avant de la laisser lire chaque fichier que touche votre agent"]} />

Tout utilisateur d'agent de codage se heurte au même mur. Vous passez une heure à établir le contexte — quel module possède quoi, pourquoi l'approche précédente a échoué, le piège unique du build — puis la session se termine et tout disparaît. Demain, vous expliquez à nouveau.

**claude-mem** est la réponse la plus populaire à ce problème, de très loin : **103 252 étoiles** sur GitHub au 26 octobre 2026, Apache-2.0, et livré assez vite pour être passé de la v13.38 à la v15.2.1 dans les douze jours précédant la rédaction de cette page. Il fonctionne avec Claude Code, Cursor, Codex, OpenCode, Antigravity, Claude Desktop et plusieurs autres.

Cette page n'est pas un guide d'installation — le README le fait bien. C'est ce que le README ne fait pas : expliquer ce qu'est réellement l'outil sur le plan architectural, ce qu'il coûte, ce qui lit votre code et ce qui casse. L'essentiel de ce qui suit vient du dossier `docs/` du dépôt, détaillé, honnête, et presque certainement non lu par la grande majorité de ces 103 000 étoiles.

<VerifyNote lastVerified="2026-10-26" source="Primary: the thedotmack/claude-mem repository — README.md, docs/architecture-overview.md (hook table and timeouts, data flow, worker port formula, SQLite schema, Chroma document naming, dedup hash, generator restart backoff, the exit-0/exit-2 degradation contract, the two session-id types), docs/security.md (cmem_ key prefix, SHA-256 storage, the local-dev bypass requiring two env vars, BullMQ/Redis notes), docs/ip-boundary.md (the open-core split), docs/expense-pricing/README.md (the cmem-observer to deepseek/deepseek-v4-flash mapping on/after 2026-08-08, and the ~98%-input working shape), and the GitHub release notes for v15.0.0, v15.0.2, v15.1.0, v15.2.0 and v15.2.1. Star count (103,252), licence (Apache-2.0), creation date (2025-08-31) and last push (2026-10-26) verified via the GitHub API on 2026-10-26. Pricing ($30/month after a 30-day trial) and the 'moves memory generation off your primary agent's subscription' framing are from cmem.ai. This project ships multiple releases per week and renames features between majors — treat every specific port, flag, command, default and price here as a snapshot, and check the current release notes before relying on one. The architecture-overview hook table lists Setup plus five lifecycle events; the README describes six hooks including UserPromptSubmit and Stop separately. Where the two disagree, this page follows architecture-overview.md and says so." />

## Ce qu'il stocke n'est pas votre transcription

Le premier modèle mental à écarter est « il sauvegarde mes conversations ». Ce n'est pas le cas. L'unité de stockage est une **observation** : une note structurée avec un type, un titre et un récit, extraite *par un modèle* de ce que votre agent a fait.

Le flux, d'après le diagramme de flux de données du dépôt :

1. Vous soumettez un prompt. Le gestionnaire `session-init` enregistre la session et demande au worker un contexte sémantiquement pertinent.
2. Votre agent utilise un outil. Le hook `PostToolUse` envoie cet usage d'outil au worker, qui le met en file.
3. Le **SDKAgent** du worker — une session de modèle, tournant dans un démon en arrière-plan — lit la file et produit des observations et des résumés.
4. Celles-ci atterrissent dans SQLite, sont synchronisées dans un magasin vectoriel Chroma et diffusées vers une interface locale par server-sent events.

La chose qui surveille votre travail est donc un **second modèle**, et ce qu'il lit, c'est **chaque appel d'outil** : lectures de fichiers, écritures de fichiers, sorties de commandes, résultats de recherche. C'est le ticket d'entrée de toute cette catégorie d'outils, et il vaut la peine de le dire clairement avant tout le reste.

<Callout type="key" items={["Une couche mémoire n'est pas une fonctionnalité de stockage. C'est un second modèle abonné en permanence à tout ce que touche votre premier modèle. Évaluez-la comme vous évalueriez l'ajout de n'importe quel modèle à votre pipeline — ce qu'elle lit, où elle l'envoie, qui paie ses tokens et ce qui se passe quand elle échoue."]} />

## Les six hooks, et l'unique contrat qui compte sur le plan opérationnel

claude-mem s'installe comme un ensemble de hooks de cycle de vie, chacun invoqué par une commande unique sans shell de la forme `claude-mem hook claude-code <event>`. Selon `docs/architecture-overview.md` :

| Événement | Gestionnaire | Ce qu'il fait | Timeout |
|---|---|---|---|
| Setup | `version-check.js` | Vérification du marqueur de version en moins de 100 ms ; affiche une invite à lancer `npx claude-mem repair` en cas de discordance | 60s |
| SessionStart | démarrage du worker + contexte | Démarre le service worker et injecte le contexte antérieur | 60s |
| UserPromptSubmit | `session-init` | Enregistre la session, démarre l'agent SDK, injection sémantique | 60s |
| PostToolUse | `observation` | Capture l'usage des outils et le met en file dans le worker | 120s |
| Summary | `summarize` | Demande un résumé de session à l'agent SDK | 120s |
| SessionEnd | `session-complete` | Termine la session et vide les messages en attente | 30s |

Voici maintenant la partie qui comptera pour vous à 2 h du matin. L'orchestrateur de hooks met en œuvre un **contrat de dégradation** explicite :

- **Erreurs de transport** — `ECONNREFUSED`, timeouts, 5xx du worker — **exit 0**. Non bloquant. Un worker arrêté ne bloque jamais votre session de codage.
- **Bugs du client** — 4xx, `TypeError`, `ReferenceError` — **exit 2**. Bloquant, au motif déclaré que ceux-ci indiquent un bug à corriger.

C'est une conception défendable, avec une conséquence à intégrer : **« le démon mémoire est mort » est inoffensif, mais « le démon mémoire répond 400 » ne l'est pas.** Une requête malformée, une dérive de schéma après une mise à jour partielle ou une clé expirée qui se manifeste en 4xx relèvent de la catégorie que l'outil a délibérément choisi de rendre bruyante. C'est aussi pourquoi le hook Setup insiste sur `npx claude-mem repair` après une mise à jour externe du plugin — une installation en décalage de version est exactement la manière d'atteindre la branche bloquante.

<Callout type="warning" items={["Si une session de codage se met à échouer immédiatement après la mise à jour d'un plugin, vérifiez votre couche mémoire avant de déboguer votre agent. Le contrat publié ici est que les échecs de transport se dégradent en silence et que les échecs côté client bloquent — le symptôme d'une installation à moitié mise à jour est donc une session qui ne démarre pas, pas une session sans mémoire."]} />

## Le rappel en trois couches est la vraie idée

N'importe quel système de mémoire sait stocker. Le difficile, c'est une récupération qui ne coûte pas plus de contexte qu'elle n'en économise — déversez vingt notes mémorisées dans chaque démarrage de session et vous avez aggravé le problème.

La réponse de claude-mem, livrée par défaut dans la **v15.0.0** le 20 octobre 2026 sous le nom *Smart memory search*, est une recherche en trois étapes que l'agent raisonne pas à pas, plutôt qu'une récupération unique :

<Steps items={[
  {title: "Rechercher dans l'index compact", body: "Une requête plein texte (SQLite FTS5, éventuellement hybridée avec des vecteurs Chroma) renvoie une liste compacte de résultats avec des identifiants d'observation. Le README les situe à environ 50-100 tokens par résultat — assez pour juger de la pertinence, pas assez pour être utile seul."},
  {title: "Inspecter la chronologie autour de ce qui semble pertinent", body: "À partir d'un identifiant d'observation prometteur, récupérer le contexte chronologique autour. C'est l'étape qui distingue « une note qui correspond à vos mots-clés » de « la note qui correspond, plus ce qui s'est passé juste avant et juste après »."},
  {title: "Récupérer les détails complets des seuls identifiants retenus", body: "Ce n'est qu'ici que le texte complet de l'observation entre dans le contexte, à environ 500-1 000 tokens chacune. L'affirmation du README pour cet ordre est d'environ 10x d'économie de tokens par rapport à une récupération des détails d'emblée."}
]} />

Les trois étapes sont exposées à l'agent comme des outils MCP — `search(query, type, date, project, limit)`, `timeline(observation_id, query)` et `get_observations(ids[])` — ce qui permet à l'agent de raisonner entre elles au lieu que la récupération soit un pipeline fixe.

La leçon transférable n'a rien à voir avec claude-mem. **Filtrez sur des représentations peu coûteuses, puis payez le détail sur les survivants.** C'est le même schéma que lire une page de résultats avant d'ouvrir un onglet, le même qu'un index de base de données avant de lire une ligne, et la bonne forme pour toute récupération que vous greffez sur un agent. Si vous concevez la vôtre, voyez [l'ingénierie du contexte](/docs/frontiers/context-engineering) pour le cadrage général et [comment fonctionne vraiment la mémoire d'agent](/docs/frontiers/agent-memory-architectures) pour la taxonomie dans laquelle s'inscrit cet outil.

## Où vivent réellement vos données

Tout ce qui est local atterrit sous `~/.claude-mem/`. Deux magasins aux rôles distincts :

**SQLite** (`claude-mem.db`), avec FTS5 pour la recherche plein texte :

| Table | Rôle |
|---|---|
| `sdk_sessions` | Cycle de vie de la session, et correspondance entre les deux identifiants de session |
| `observations` | Les notes extraites : type, titre, récit, hash du contenu |
| `session_summaries` | Par session : demande / appris / accompli |
| `user_prompts` | L'historique de vos prompts |
| `pending_messages` | La file de travail par session |
| `observation_feedback` | Signaux d'usage par observation |

**ChromaDB** (`chroma.sqlite3`) pour les embeddings vectoriels, accédé via `chroma-mcp` sur stdio. Le détail à noter : **chaque observation produit plusieurs documents, pas un seul** — `obs_{id}_narrative` pour le texte principal, plus `obs_{id}_fact_0`, `obs_{id}_fact_1`, etc. pour chaque fait extrait. Les faits sont encodés individuellement, ce qui explique qu'une requête sur un détail précis puisse récupérer une observation dont le résumé global porte sur autre chose.

Le worker est un démon Express sur un **port par utilisateur : `37700 + (uid % 100)`**. Si vous avez vu `localhost:37777` dans les notes de version et la doc du projet, c'est le port d'un uid, pas une constante — un petit détail qui vous coûtera dix minutes, exactement une fois.

<Callout type="note" items={["Le worker lie une API HTTP locale et en sert une interface. docs/security.md est explicite : la bêta serveur utilise par défaut l'authentification par clé d'API, les clés portent le préfixe cmem_ et ne sont affichées qu'une fois avec seul un hash SHA-256 stocké, et le contournement de développement en loopback exige deux variables d'environnement définies ensemble (CLAUDE_MEM_AUTH_MODE=local-dev et CLAUDE_MEM_ALLOW_LOCAL_DEV_BYPASS=1) et ne doit pas être utilisé derrière un reverse proxy ni sur une adresse de liaison joignable publiquement. Prenez cela comme une règle stricte : ce démon détient un index consultable de tout ce que lisent vos agents."]} />

## Qui paie la compression — et quel modèle lit votre code

Voici le fait qui m'a le plus surpris, et la raison d'être de cette page.

L'observateur est un **appel de modèle distinct**, et vous choisissez son fournisseur à l'installation : `npx claude-mem install --provider [host|openrouter|gemini|anthropic]`. Quatre options, quatre réponses différentes à « où va le contenu de ma session ».

Le propre jeu de données de comptabilité des coûts du dépôt, dans `docs/expense-pricing/README.md`, documente comment tarifer le trafic de l'observateur — et, ce faisant, documente ce qu'est l'observateur hébergé. Sa recette de jointure dit de résoudre l'identifiant de modèle `cmem-observer` en **`deepseek/deepseek-v4-flash`** à partir du 2026-08-08, et en `deepseek/deepseek-chat` avant.

Il y a ici une contradiction apparente à lever, car vous la rencontrerez en lisant le dépôt : `docs/architecture-overview.md` nomme le composant observateur `SDKAgent (Claude Agent SDK)`, ce qui laisse penser que ce doit être Claude. Les deux sont vrais à la fois. L'Agent SDK est le *harnais* — la boucle qui gère la session et analyse les réponses — et il peut être pointé vers un endpoint non-Anthropic, ce qu'impliquent précisément les notes de version v15.0.2 quand elles décrivent des requêtes d'observateur allant vers « OpenRouter, la passerelle cmem.ai et des endpoints compatibles OpenAI ». Le SDK est le client ; c'est le drapeau de fournisseur qui décide qui répond.

Lisez aussi le mapping DeepSeek avec soin, car il est facile de le surestimer ou de le sous-estimer. Cela ne signifie pas que le projet cache quoi que ce soit — le fournisseur est un drapeau d'installation documenté et le jeu de données est publié dans le dépôt ouvert. Cela signifie en revanche que **un outil nommé `claude-mem`, sur sa voie hébergée, a tarifé son observateur comme un modèle DeepSeek**, et que si votre hypothèse était « ça tourne sur Claude à cause du nom », l'hypothèse était fausse. Si votre code ne peut pas aller vers un fournisseur d'inférence tiers, `--provider anthropic` ou un endpoint compatible OpenAI auto-hébergé est un choix à faire délibérément.

Le même jeu de données vous donne aussi la *forme* de ce trafic : les propres notes du projet traitent l'usage de l'observateur comme environ **98 % de tokens d'entrée**, ce qu'on attend exactement d'un processus dont le travail est de lire la sortie des outils et d'émettre de courtes notes. Lourd en prompt, léger en sortie.

Et c'est toute l'économie de l'offre hébergée. Le produit payant, **CMEM Pro**, est décrit sur cmem.ai comme une observation hébergée avec synchronisation cloud à **30 $/mois après un essai gratuit de 30 jours**, avec l'argument que l'observation hébergée *sort la génération de mémoire de l'abonnement de votre agent principal*. Autrement dit : par défaut, quelqu'un doit payer pour qu'un second modèle lise tout ce que fait votre premier modèle. Soit c'est votre propre compte fournisseur et les limites de votre forfait, soit ce sont 30 $/mois à quelqu'un d'autre. Le site prend aussi soin de dire que l'effet sur l'usage de tokens dépend de votre charge de travail et de votre fournisseur, et que Pro ne change ni le prix ni les limites d'un autre abonnement.

<Callout type="key" items={["Toute couche mémoire a une seconde facture cachée : le coût du modèle qui écrit les souvenirs. Avant d'en installer une, répondez à trois questions. Quel modèle fait l'extraction ? Quel compte la paie ? Et le contenu qu'il lit a-t-il le droit d'aller là-bas ? Pour claude-mem, les réponses sont configurables, documentées, et pas ce que le nom laisse penser par défaut."]} />

La séparation de licences est elle aussi publiée, dans `docs/ip-boundary.md`, et c'est une frontière open-core nette à connaître si vous prévoyez de construire dessus : Apache-2.0 couvre le moteur de mémoire, le serveur, la CLI, les SDK, les schémas REST, les outils MCP, les adaptateurs Claude Code et d'agents génériques et les adaptateurs de stockage. Les domaines commerciaux réservés incluent Magic Recall hébergé, la synchronisation de mémoire d'équipe/organisation, le tableau de bord d'administration, SSO/SAML/SCIM, le RBAC d'entreprise et l'interface d'audit, le moteur DLP/politiques, les évaluations gérées et les connecteurs privés. Le moteur est donc réellement à vous pour l'intégrer ; la surface équipe et entreprise ne l'est pas.

## Cinq modes de défaillance documentés

Tous viennent des notes de version et de la documentation d'architecture du projet, la meilleure source possible pour une liste de pièges.

**1. Les tokens de raisonnement de l'observateur ont mangé le budget de sortie de la session.** Corrigé dans la **v15.0.2** (23 octobre 2026) : les requêtes de l'observateur vers OpenRouter, la passerelle cmem.ai et les endpoints compatibles OpenAI désactivent désormais le raisonnement par défaut, car les tokens de raisonnement remplissaient le budget de sortie et ne laissaient plus rien à émettre à la session. C'est le bug le plus instructif de la liste — pure conséquence de placer un modèle de raisonnement dans un rôle d'extraction à budget contraint, et il se reproduira dans tout ce que vous construirez de la même façon.

**2. Deux identifiants de session non interchangeables.** `contentSessionId` vient de l'hôte et est invariant pour la session ; `memorySessionId` vient de l'agent SDK et **change à chaque redémarrage du worker**. La doc d'architecture juge la conversion entre eux critique pour les contraintes de clé étrangère. Si vous interrogez directement le magasin SQLite, ce sera la première chose qui vous déroutera.

**3. La déduplication a une fenêtre de 30 secondes.** Le hash du contenu est `SHA256(memory_session_id + title + narrative)` tronqué à 16 caractères hexadécimaux, et une répétition dans les 30 secondes renvoie l'identifiant existant au lieu d'insérer. Utile, et aussi une raison pour laquelle des observations d'apparence identique peuvent légitimement coexister si elles sont arrivées à 31 secondes d'écart.

**4. Les plantages du générateur sont retentés trois fois, puis cessent.** Le backoff est de 1 s, 2 s, 4 s ; après plus de trois redémarrages consécutifs, le worker cesse de réessayer et laisse l'itérateur se terminer. Le compteur est remis à zéro quand le générateur termine son travail naturellement. Les messages en attente survivent aux redémarrages et sont purgés par le chemin de l'analyseur à la prochaine réponse valide — un observateur qui plante en permanence signifie donc une file qui grossit en silence, pas des entrées perdues.

**5. L'empreinte d'installation dépasse celle d'un `npm install`.** `npx claude-mem install` installe **Bun et uv globalement**, exécute `bun install` dans le cache du plugin et écrit un marqueur de version. Le README précise que `npm install -g` n'installe que le SDK et qu'il faut utiliser `npx claude-mem install`. Deux runtimes de gestionnaires de paquets installés globalement par un outil de mémoire sont un choix d'ingénierie raisonnable, mais aussi une surface de chaîne d'approvisionnement dont vous devez savoir que vous l'avez acceptée — [auditer les skills d'agent](/docs/security/vetting-agent-skills) est la discipline générale.

<Callout type="warning" items={["La vélocité des versions coupe dans les deux sens. Entre le 13 et le 25 octobre 2026, ce projet a livré de la v13.38 à la v15.2.1 — deux montées de version majeure en douze jours, avec des fonctionnalités renommées entre elles (le viewer, le mode de rappel, les vues de travail). Un outil aussi actif corrige vite les bugs et casse vite vos notes. Épinglez une version si vous le documentez pour une équipe, et lisez les notes de version avant de mettre à jour, pas après."]} />

## Ce qui quitte votre machine, et l'unique contrôle à connaître

`docs/security.md` et le README donnent ensemble une image exploitable :

- Le moteur local stocke la mémoire sur votre machine, sous `~/.claude-mem/`.
- La synchronisation cloud est optionnelle ; si vous l'activez, les données synchronisées sont aussi stockées par CMEM. Le conseil du site lui-même est de lire la politique de confidentialité avant de se connecter.
- `CLAUDE_MEM_ONLINE_OPTIN=false` saute le flux de connexion.
- Le contenu enveloppé dans des **balises `<private>` est exclu entièrement du stockage** — non écrit dans le magasin d'observations, ni dans la mémoire de profil ou de projet.

Ce dernier est le contrôle le plus important à retenir, car c'est le seul en bande. Tout le reste est une décision de configuration prise une fois à l'installation ; `<private>` est ce que vous pouvez utiliser en cours de session quand un secret, un nom de client ou un nom d'hôte de production s'apprête à traverser un appel d'outil.

C'est aussi, par construction, un contrôle qu'il faut penser à utiliser. Pour la question plus large de ce qu'un agent expédie hors de votre machine dans le cours normal de son travail, voyez [ce que votre agent envoie](/docs/security/what-your-agent-uploads).

<PromptCard title="Inspecter ce qu'une couche mémoire a réellement enregistré sur vous">
{`# Where the local stores live, and how big they have got
du -sh ~/.claude-mem/ 2>/dev/null
ls -la ~/.claude-mem/

# Which worker port is yours (the formula, not the number in the docs)
python3 -c "import os; print(37700 + (os.getuid() % 100))"

# Read the observation store directly — it is plain SQLite
sqlite3 ~/.claude-mem/claude-mem.db ".tables"
sqlite3 ~/.claude-mem/claude-mem.db \\
  "SELECT type, title, substr(narrative,1,90) FROM observations
   ORDER BY rowid DESC LIMIT 15;"

# Which model actually wrote your memories (the field the cost docs join on)
sqlite3 ~/.claude-mem/claude-mem.db \\
  "SELECT generated_by_model, COUNT(*) FROM observations
   GROUP BY 1 ORDER BY 2 DESC;"

# And your own prompt history, which is stored separately
sqlite3 ~/.claude-mem/claude-mem.db \\
  "SELECT COUNT(*) FROM user_prompts;"`}
</PromptCard>

<Callout type="note" items={["Les noms de colonnes viennent du tableau de schéma de docs/architecture-overview.md et de la recette de jointure de docs/expense-pricing/README.md, qui nomme generated_by_model et created_at sur les lignes d'observation. Un projet qui livre deux versions majeures en douze jours peut les renommer — si une requête échoue, lancez .schema observations et ajustez. Le but de l'exercice n'est pas le SQL exact ; c'est que vous pouvez et devriez lire ce qu'une couche mémoire a écrit sur vous, car c'est un fichier SQLite local et rien ne vous en empêche."]} />

## Évaluer toute couche mémoire, pas seulement celle-ci

Cette catégorie va continuer à croître, et les questions se généralisent. Posez-les avant d'installer la suivante.

<Steps items={[
  {title: "Quelle est l'unité de stockage ?", body: "Une transcription brute, une note extraite par un modèle ou un artefact de connaissance compilé ? L'extraction signifie que le jugement d'un second modèle s'interpose entre ce qui s'est passé et ce dont vous vous souvenez — ce qui est généralement voulu, et aussi un endroit où des erreurs peuvent devenir permanentes."},
  {title: "Quel modèle fait l'extraction, et à qui est la facture ?", body: "Demandez explicitement. claude-mem en fait un drapeau à quatre valeurs et documente son observateur hébergé comme un modèle DeepSeek dans son propre jeu de données de coûts. Si un outil ne veut pas le dire, c'est votre réponse."},
  {title: "La récupération est-elle filtrée avant d'être chargée ?", body: "Une couche mémoire qui injecte tout ce qu'elle a au démarrage de la session est une taxe de contexte, pas une économie de contexte. Cherchez une étape d'index peu coûteuse avant une étape de détail, et vérifiez ce que coûte en tokens une entrée d'index."},
  {title: "Que se passe-t-il quand elle échoue ?", body: "Trouvez le contrat de dégradation. claude-mem en publie un : les erreurs de transport sortent en exit 0 et ne bloquent jamais, les erreurs client sortent en exit 2 et bloquent. Un outil sans contrat énoncé finira par bloquer votre session pour une raison que vous ne verrez pas."},
  {title: "Pouvez-vous lire et supprimer le magasin vous-même ?", body: "Un fichier SQLite local que vous pouvez interroger et rm est une posture de confidentialité très différente d'un index cloud opaque. Vérifiez à la fois le format local et si la synchronisation est opt-in ou opt-out."},
  {title: "Existe-t-il un contrôle d'exclusion en bande ?", body: "Vous aurez besoin d'empêcher l'enregistrement d'une chose précise, en cours de session, sans rien reconfigurer. Les balises <private> sont la réponse de claude-mem ; un outil sans équivalent signifie que votre seul contrôle est « ne pas l'utiliser pour ce travail »."},
  {title: "Qu'installe-t-elle réellement ?", body: "Des runtimes globaux, un démon en arrière-plan, un serveur MCP, des hooks sur chaque appel d'outil. Tous raisonnables isolément ; à compter avant de les accepter."},
  {title: "À quelle vitesse évolue-t-elle, et en avez-vous besoin ?", body: "Des versions rapides signifient des corrections rapides et des casses rapides. Si vous le déployez pour une équipe, épinglez une version et maîtrisez la mise à jour, plutôt que de laisser chaque développeur sur une version majeure différente."}
]} />

<Callout type="takeaways" items={["claude-mem n'est pas un magasin de transcriptions. C'est un second modèle dans un démon en arrière-plan qui lit chaque appel d'outil et écrit des observations structurées — le vrai coût et la vraie capacité de toute cette classe d'outils.", "L'observateur est un modèle distinct chez un fournisseur que vous choisissez à l'installation (host, OpenRouter, Gemini ou Anthropic). Le propre jeu de données de coûts du projet associe son identifiant hébergé cmem-observer à deepseek/deepseek-v4-flash depuis le 2026-08-08 : le nom ne vous dit donc pas où va votre code.", "Quelqu'un doit payer l'extraction. Par défaut, c'est votre propre compte fournisseur ; l'argument à 30 $/mois de CMEM Pro est explicitement que l'observation hébergée sort la génération de mémoire de l'abonnement de votre agent principal.", "Le rappel se fait en trois étapes, pas une : un résultat d'index de ~50-100 tokens, puis le contexte chronologique, puis une récupération de détail de ~500-1 000 tokens pour les seuls identifiants retenus. « Filtrer à bas coût, récupérer à coût élevé » est le schéma transférable et la raison pour laquelle l'arithmétique des tokens tient.", "Le contrat de dégradation est publié et asymétrique : les échecs de transport sortent en exit 0 et ne bloquent jamais votre session, les échecs côté client sortent en exit 2 et bloquent. Une installation à moitié mise à jour est donc une session qui ne démarre pas.", "Le trafic de l'observateur représente environ 98 % de tokens d'entrée selon la comptabilité du projet — un processus de lecture, pas d'écriture. Tarifez-le ainsi.", "Chaque observation devient plusieurs documents Chroma, un par fait extrait plus le récit, ce qui explique qu'une requête sur un petit détail puisse faire remonter une note nominalement consacrée à autre chose.", "Le correctif v15.0.2 est le bug le plus instructif du projet : un modèle de raisonnement dans un rôle d'extraction a dépensé le budget de sortie en raisonnement et laissé les sessions sans rien à émettre. Désactivez le raisonnement sur tout modèle utilisé comme résumeur.", "Deux runtimes de gestionnaires de paquets (Bun et uv) sont installés globalement, un démon lie 37700 + (uid % 100) et un serveur MCP rejoint votre agent. Tout est défendable, tout est à compter comme surface avant d'accepter.", "Le seul contrôle en bande est la balise <private>, qui exclut entièrement le contenu du stockage. Tout le reste est décidé à l'installation."]} />

<Flashcards title="Douze termes de la pile des couches mémoire" cards={[
  {front: "Observation", back: "L'unité de stockage de claude-mem : une note structurée avec un type, un titre et un récit, extraite par le modèle observateur à partir de l'usage d'outils de votre agent. Pas un extrait de transcription."},
  {front: "Observateur / SDKAgent", back: "La seconde session de modèle, tournant dans le démon worker, qui lit l'usage d'outils en file et écrit observations et résumés. Son fournisseur est un drapeau d'installation."},
  {front: "Démon worker", back: "Un service Express local géré par le runtime Bun, sur le port par utilisateur 37700 + (uid % 100). Contient le gestionnaire de sessions, l'orchestration de recherche, la synchronisation Chroma et l'interface."},
  {front: "Divulgation progressive / Smart recall", back: "Récupération en trois étapes — index compact, puis contexte chronologique, puis détails complets des identifiants retenus — l'agent raisonnant entre les étapes. Par défaut depuis la v15.0.0."},
  {front: "FTS5", back: "L'extension de recherche plein texte de SQLite, la moitié mots-clés de la recherche hybride de claude-mem. Les embeddings Chroma fournissent la moitié sémantique."},
  {front: "Embedding par fait", back: "Chroma stocke un document pour le récit d'une observation plus un par fait extrait — obs_ID_narrative, obs_ID_fact_0, obs_ID_fact_1, etc. Une observation devient plusieurs vecteurs, si bien qu'une requête étroite peut récupérer une note au titre large."},
  {front: "Contrat de dégradation", back: "La règle qui associe classe d'échec et code de sortie : les erreurs de transport sortent en exit 0 (ne bloquent jamais la session hôte), les erreurs client en exit 2 (bloquent, car elles signalent un bug)."},
  {front: "contentSessionId vs memorySessionId", back: "L'identifiant de session de l'hôte, invariant pour la session, contre celui de l'agent SDK, qui change à chaque redémarrage du worker. La conversion entre eux est déterminante pour les clés étrangères."},
  {front: "Hash du contenu", back: "SHA256(memory_session_id + title + narrative) tronqué à 16 caractères hexadécimaux, utilisé pour dédupliquer les répétitions arrivant dans une fenêtre de 30 secondes."},
  {front: "Balise <private>", back: "Le seul contrôle d'exclusion en bande : le contenu qu'elle enveloppe est exclu entièrement du stockage et jamais écrit dans la mémoire de profil ou de projet."},
  {front: "CMEM Pro", back: "L'offre payante d'observation hébergée et de synchronisation cloud : 30 $/mois après 30 jours d'essai, présentée comme sortant la génération de mémoire de l'abonnement de votre agent principal."},
  {front: "Open core (ip-boundary)", back: "Le moteur, le serveur, la CLI, les SDK, les outils MCP et les adaptateurs sont en Apache-2.0 ; le rappel hébergé, la synchronisation d'équipe, SSO, RBAC, l'interface d'audit, le moteur DLP et les évaluations gérées sont des domaines commerciaux réservés."},
]} />

<Quiz title="Testez-vous" questions={[
  {
    q: "Votre session de codage échoue à démarrer immédiatement après une mise à jour de plugin. Vu le contrat de dégradation publié de claude-mem, quelle est la relation la plus probable ?",
    options: [
      "Sans rapport — la couche mémoire est conçue pour ne jamais bloquer la session hôte",
      "Le worker mémoire est probablement arrêté, ce qui bloque le démarrage de la session",
      "Une installation en décalage de version produit des erreurs côté client, que le contrat rend délibérément bloquantes (exit 2)",
      "Le magasin vectoriel Chroma est corrompu, ce qui arrête le hook SessionStart"
    ],
    answer: 2,
    explain: "Le contrat est asymétrique à dessein : les échecs de transport (connexion refusée, timeouts, 5xx) sortent en exit 0 et ne bloquent jamais, tandis que les 4xx et exceptions côté client sortent en exit 2 et bloquent. Une installation à moitié mise à jour est exactement la manière d'atteindre la branche bloquante — d'où l'insistance du hook Setup sur npx claude-mem repair en cas de discordance de version."
  },
  {
    q: "Quelle affirmation sur le modèle qui écrit les observations de claude-mem est exacte ?",
    options: [
      "C'est toujours Claude, puisque l'outil tourne dans Claude Code",
      "C'est un modèle distinct dont le fournisseur est un drapeau d'installation, et le propre jeu de données de coûts du projet associe son identifiant d'observateur hébergé à un modèle DeepSeek",
      "C'est un petit modèle local fourni avec l'installateur, donc rien ne quitte votre machine",
      "Il n'y a pas de modèle — les observations sont produites par analyse déterministe de la sortie des outils"
    ],
    answer: 1,
    explain: "Le drapeau d'installation propose host, OpenRouter, Gemini ou Anthropic. docs/expense-pricing/README.md résout l'identifiant cmem-observer en deepseek/deepseek-v4-flash à partir du 2026-08-08. Le nom ne détermine pas où va le contenu de votre session ; le drapeau, si."
  },
  {
    q: "Pourquoi le rappel en trois étapes économise-t-il des tokens au lieu d'en dépenser ?",
    options: [
      "Parce que les embeddings sont quantifiés, donc chaque récupération coûte moins",
      "Parce qu'il met en cache les observations récupérées entre les sessions",
      "Parce que l'étape peu coûteuse (un résultat d'index de ~50-100 tokens) décide de la pertinence avant que l'étape coûteuse (une récupération de détail de ~500-1 000 tokens) ne s'exécute sur les seuls survivants",
      "Parce que le modèle de résumé compresse le détail avant qu'il atteigne l'agent"
    ],
    answer: 2,
    explain: "Filtrez sur des représentations peu coûteuses, puis payez le détail sur ce qui survit. C'est la même forme que lire une page de résultats avant d'ouvrir des onglets, ou un index avant de lire une ligne — et le bon schéma pour toute récupération attachée à un agent."
  },
  {
    q: "La version v15.0.2 a désactivé le raisonnement par défaut pour les requêtes de l'observateur. Quelle défaillance corrigeait-elle, et quelle est la leçon générale ?",
    options: [
      "Les tokens de raisonnement rendaient les observations moins précises ; préférez des modèles sans raisonnement pour la qualité d'extraction",
      "Les tokens de raisonnement remplissaient le budget de sortie, ne laissant plus rien à émettre à la session — donc désactivez le raisonnement sur tout modèle utilisé comme résumeur à budget contraint",
      "Les traces de raisonnement étaient stockées comme observations, laissant fuiter la chaîne de pensée dans le magasin de mémoire",
      "Les requêtes de raisonnement étaient rejetées par les endpoints compatibles OpenAI, provoquant une boucle de plantage du worker"
    ],
    answer: 1,
    explain: "Les notes de version sont explicites : les tokens de raisonnement remplissaient le budget de sortie et laissaient des sessions sans aucune sortie. C'est la pure conséquence de placer un modèle de raisonnement dans un rôle d'extraction à sortie plafonnée, et cela se reproduira dans tout ce que vous construirez de la même façon."
  },
  {
    q: "Vous devez empêcher l'enregistrement d'une chose précise — un nom d'hôte de production — en cours de session, sans rien reconfigurer. Que vous donne claude-mem ?",
    options: [
      "Une commande slash /forget qui supprime rétroactivement les observations correspondantes",
      "Le contenu enveloppé dans des balises <private> est exclu entièrement du stockage, y compris de la mémoire de profil et de projet",
      "Un glob d'exclusion dans ~/.claude-mem/settings.json, qui s'applique dès la prochaine session",
      "Rien — le seul contrôle est de désactiver le plugin pour cette session"
    ],
    answer: 1,
    explain: "<private> est l'unique contrôle en bande, et le seul qui fonctionne en cours de session. Tout le reste — choix du fournisseur, opt-in de la synchronisation cloud, périmètre des sources — se décide à l'installation ou dans les paramètres. C'est aussi, par construction, quelque chose qu'il faut penser à utiliser."
  },
  {
    q: "La doc dit que le worker écoute sur le port 37700 + (uid % 100), tandis que les notes de version mentionnent localhost:37777. Que conclure ?",
    options: [
      "Le port a changé entre les versions et 37777 est le courant",
      "37777 est le port calculé d'un utilisateur, pas une constante — calculez le vôtre à partir de votre propre uid",
      "37777 est l'interface et l'API est sur un autre port",
      "La formule ne s'applique qu'aux déploiements serveur multi-utilisateurs"
    ],
    answer: 1,
    explain: "37700 + (uid % 100) est par utilisateur à dessein, pour que deux comptes d'une même machine n'entrent pas en collision. Un nombre précis dans un changelog est ce que l'uid de son auteur a produit. Calculez le vôtre plutôt que de le copier."
  }
]} />

## Sources et lectures complémentaires

- **thedotmack/claude-mem** : https://github.com/thedotmack/claude-mem — le projet. Apache-2.0, créé le 31 août 2025, 103 252 étoiles et dernier push le 26 octobre 2026 (vérifié via l'API GitHub à cette date).
- **`docs/architecture-overview.md`** : https://github.com/thedotmack/claude-mem/blob/main/docs/architecture-overview.md — la meilleure source de cette page. Diagramme des couches, tableau des hooks avec timeouts, diagramme de flux de données, schémas de file en attente et de redémarrage du générateur, contrat de dégradation exit 0/exit 2, hash de déduplication, les deux types d'identifiants de session, le schéma SQLite et le nommage des documents Chroma.
- **`docs/security.md`** : https://github.com/thedotmack/claude-mem/blob/main/docs/security.md — valeurs par défaut d'authentification par clé d'API, préfixe `cmem_` et stockage SHA-256 seul, les deux variables d'environnement requises ensemble pour le contournement loopback et les notes BullMQ/Redis.
- **`docs/ip-boundary.md`** : https://github.com/thedotmack/claude-mem/blob/main/docs/ip-boundary.md — la séparation open-core entre composants Apache-2.0 et domaines commerciaux réservés.
- **`docs/expense-pricing/README.md`** : https://github.com/thedotmack/claude-mem/blob/main/docs/expense-pricing/README.md — le jeu de données de comptabilité des coûts de l'observateur, le mapping `cmem-observer` vers `deepseek/deepseek-v4-flash` depuis le 2026-08-08 et la forme de travail à ~98 % d'entrée. C'est le fichier qui répond à « quel modèle lit mon code ».
- **Notes de version v15.0.0** (Smart memory search par défaut) : https://github.com/thedotmack/claude-mem/releases/tag/v15.0.0 — le rappel en trois étapes devenant le défaut le 20 octobre 2026.
- **Notes de version v15.0.2** (raisonnement désactivé pour les requêtes de l'observateur) : https://github.com/thedotmack/claude-mem/releases/tag/v15.0.2 — le bug du budget de sortie, et l'élément le plus instructif du changelog.
- **Notes de version v15.2.1** : https://github.com/thedotmack/claude-mem/releases/tag/v15.2.1 — la publication npm est passée à la publication de confiance avec OIDC et attestations de provenance, après que `NPM_TOKEN` échouait depuis la v13.26.1. À noter pour quiconque audite la chaîne d'approvisionnement du paquet.
- **cmem.ai** : https://cmem.ai/ — l'offre hébergée : 30 $/mois après 30 jours d'essai, l'argument « sort la génération de mémoire de l'abonnement de votre agent principal », les déclarations sur le stockage local et la synchronisation cloud, et la réserve honnête que les effets sur les tokens dépendent de votre charge de travail et de votre fournisseur.
- **Model Context Protocol** — spécification des outils : https://modelcontextprotocol.io/docs/concepts/tools — comment les outils `search`, `timeline` et `get_observations` atteignent votre agent.
- **SQLite FTS5** : https://www.sqlite.org/fts5.html — l'index plein texte derrière la première étape peu coûteuse du rappel.
- **Chroma** : https://docs.trychroma.com/ — le magasin vectoriel, et le modèle de documents par fait qui fait que des requêtes étroites atteignent des notes larges.

## Suite

- [Comment fonctionne vraiment la mémoire d'agent](/docs/frontiers/agent-memory-architectures) — la taxonomie dans laquelle s'inscrit cet outil : ce qui compte comme mémoire, sur quelle couche opère chaque approche, et pourquoi la plupart échouent à la récupération plutôt qu'au stockage
- [Hindsight : la mémoire d'agent qui apprend](/docs/models/hindsight-agent-memory-that-learns) — l'autre extrémité de l'espace de conception, où la mémoire est mise à jour par résultat plutôt qu'extraite des transcriptions
- [CLAUDE.md et fichiers de mémoire](/docs/claude-code/claude-md) — la base de référence native, écrite à la main, avec laquelle chacun de ces outils est implicitement en concurrence, et celle à bien maîtriser avant d'ajouter un démon
- [Ce que votre agent envoie](/docs/security/what-your-agent-uploads) — la version plus large de la question que cette page pose sur l'observateur : ce qui quitte votre machine pendant qu'un agent fait un travail ordinaire

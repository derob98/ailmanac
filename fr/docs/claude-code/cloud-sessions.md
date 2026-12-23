# Cloud Sessions : la VM dans laquelle Claude Code tourne quand ce n'est pas votre portable

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-code/cloud-sessions · AILmanac (CC BY 4.0) · last verified 2026-10-26

Guide pratique des sessions cloud et des environnements cloud de Claude Code — exactement ce qui passe de votre machine et ce qui ne passe silencieusement pas, les quatre niveaux d'accès réseau et les quatre chemins qui les contournent, les secrets réseau, scripts de configuration contre hooks SessionStart, la règle des ~5 minutes pour le cache, les limites de ressources et de temps, et l'aller-retour --cloud/--teleport.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Construire le bon modèle mental : cinq surfaces, un environnement enregistré, une VM neuve et jetable par session",
  "Apprendre le tableau qui piège tout le monde : ce qui passe de votre machine à une session cloud, et les cinq éléments qui ne passent silencieusement pas",
  "Choisir un niveau d'accès réseau — None, Trusted, Full, Custom — et connaître les quatre types de trafic qui contournent quand même votre liste d'autorisation",
  "Donner à une session une clé d'API qu'elle peut utiliser mais jamais lire, grâce à un secret réseau",
  "Choisir correctement entre un script de configuration et un hook SessionStart, et rester sous la règle des ~5 minutes qui décide si votre environnement est mis en cache",
  "Planifier autour des vrais plafonds de ressources et de temps : 4 vCPU / 16 Go / 30 Go, un délai de commande par défaut de 2 minutes, et une VM qui se met en pause quand vous vous éloignez",
  "Faire l'aller-retour complet : claude --cloud pour envoyer le travail, claude -p --cloud pour le piloter, claude --teleport pour le rapatrier",
]} />

<VerifyNote lastVerified="2026-10-26" source="https://code.claude.com/docs/en/cloud-environments">
Vérifié sur les pages officielles [Configure cloud environments](https://code.claude.com/docs/en/cloud-environments) et [Use Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web). Les sessions cloud sont disponibles sur les formules **Pro, Max et Team**, et pour les utilisateurs Enterprise ayant des sièges premium ou des sièges Chat + Claude Code ; si votre organisation utilise des rôles personnalisés, il vous faut aussi un rôle comportant la permission des sessions cloud. Les plafonds de ressources sont décrits par Anthropic comme approximatifs et peuvent changer. Les versions des outils préinstallés évoluent en continu — considérez le tableau de la chaîne d'outils ici comme une forme, et confirmez les versions dans une session réelle.
</VerifyNote>

Une session cloud est une session Claude Code qui s'exécute sur la machine de quelqu'un d'autre plutôt que sur la vôtre — celle d'Anthropic par défaut, ou [vos propres runners](/docs/claude-code/self-hosted-environments) si votre organisation l'y oriente. Vous fermez le portable ; le travail continue. La VM n'est pas facturée à part : une session cloud puise dans les mêmes limites d'usage de formule que tout le reste de ce que vous faites avec Claude.

Cette partie est facile à comprendre. Celle qui coûte un après-midi est plus subtile : **une session cloud n'est pas votre portable avec un autre nom d'hôte.** C'est une machine Ubuntu neuve avec votre dépôt *validé* dessus et rien d'autre de vous. La moitié de la configuration que vous avez peaufinée pendant des mois vit dans `~/.claude/` sur votre machine et ne fait pas le voyage. Cette page porte surtout sur cette frontière.

## La version en un paragraphe

Vous enregistrez un **environnement cloud** — un ensemble nommé de politique réseau, de variables d'environnement et d'un script de configuration. Chaque surface capable de démarrer une session cloud choisit l'un de vos environnements. Au démarrage d'une session, Anthropic provisionne une VM isolée (Ubuntu 24.04 sur x86_64, quoi que vous exécutiez en local), clone votre dépôt depuis GitHub, exécute votre script de configuration, prend un instantané du système de fichiers pour que la session suivante saute cette étape, et lance Claude Code. Tout le trafic sortant passe par un proxy qui applique votre niveau d'accès. Le trafic GitHub emprunte un chemin séparé où votre vrai identifiant n'entre jamais dans la VM. Quand vous cessez de taper, la VM se met en pause avec ses fichiers intacts ; laissée assez longtemps, elle est récupérée, et rouvrir la session en construit une nouvelle.

```mermaid
flowchart LR
  subgraph surf [Surfaces]
    W[claude.ai/code]
    D[Desktop app]
    M[Mobile app]
    T["claude --cloud"]
    S[Scheduled tasks]
  end
  surf --> ENV[Cloud environment<br/>network policy + env vars + setup script]
  ENV --> VM[Session VM<br/>Ubuntu 24.04 x86_64<br/>4 vCPU / 16 GB / 30 GB]
  VM -->|outbound only| P[Security proxy<br/>enforces access level]
  VM -->|separate path| GP[GitHub proxy<br/>your token stays outside]
  P --> NET[Allowed domains]
  GP --> GH[github.com]
  VM -.->|always reachable| API[api.anthropic.com]
```

### Un environnement, cinq surfaces

Les mêmes environnements enregistrés s'appliquent partout où vous démarrez une session cloud : votre navigateur sur claude.ai/code, l'application Desktop, l'application mobile Claude, votre terminal via `claude --cloud`, et les tâches planifiées cloud. Configurez l'environnement une fois et chaque surface en hérite.

Deux voisins ne sont *pas* des sessions cloud, et les confondre cause de vraies erreurs :

- **Remote Control** connecte les interfaces web et mobile à une session qui s'exécute sur **votre propre machine**. Elle utilise vos fichiers et votre réseau — aucun environnement cloud n'est impliqué.
- **`--remote-control`** n'a rien à voir avec `--cloud`, malgré des noms proches. `--cloud` crée une session sur l'infrastructure d'Anthropic ; `--remote-control` expose une session locale à votre téléphone.

Si vous n'avez pas encore d'environnement, l'intégration en crée un appelé **Default** : accès réseau **Trusted**, aucune variable, aucun script de configuration. Sur Team et Enterprise, l'intégration web peut plutôt afficher un formulaire de création de premier environnement tant qu'un Owner n'a pas activé **Quick setup** ; garder les valeurs par défaut du formulaire produit la même chose.

## Ce qui passe de votre machine — et ce qui ne passe pas

C'est la section à lire deux fois. Une session cloud démarre à partir d'un **clone neuf de votre dépôt**. La règle qui explique chaque ligne ci-dessous : *si c'est validé (commité), c'est là ; si cela n'existe que sur votre machine, ce n'est pas là.*

| Votre élément | Dans une session cloud ? | Pourquoi |
| :--- | :--- | :--- |
| `CLAUDE.md` du dépôt, `.claude/rules/` | ✅ Oui | Fait partie du clone |
| `.claude/skills/`, `.claude/agents/`, `.claude/commands/` du dépôt | ✅ Oui | Fait partie du clone |
| Hooks et règles de permission de `.claude/settings.json` du dépôt | ✅ Dans une session à un seul dépôt | Fait partie du clone |
| Serveurs MCP de `.mcp.json` du dépôt | ✅ Dans une session à un seul dépôt | Trouvés depuis le répertoire de travail de la session |
| Réglages gérés par le serveur de l'organisation | ✅ Oui (pas dans les sessions Claude Tag) | Récupérés auprès d'Anthropic au démarrage de la session |
| Skills activées sur claude.ai | ✅ Oui | Chargées depuis votre compte, pas du dépôt |
| **Votre `~/.claude/CLAUDE.md` utilisateur** | ❌ Non | Vit sur votre machine, pas dans le dépôt |
| **Vos `~/.claude/skills/`, `agents/`, `commands/` utilisateur** | ❌ Non | Même raison. Validez-les plutôt dans le `.claude/` du dépôt |
| **Plugins et marketplaces** | ❌ Non | Une session cloud n'installe ni `enabledPlugins` ni les marketplaces de `extraKnownMarketplaces` — ni depuis le dépôt ni depuis vos réglages utilisateur |
| **Serveurs MCP ajoutés en portée locale ou utilisateur** | ❌ Non | Ils écrivent dans `~/.claude.json`. Ajoutez-les de nouveau avec `claude mcp add --scope project` et validez le `.mcp.json` obtenu |
| **Fichiers de réglages MDM / gérés sur votre appareil** | ❌ Non | La session s'exécute sur une VM gérée par Anthropic |
| **Variables de transport** comme `NODE_EXTRA_CA_CERTS` ou des certificats clients mTLS dans un bloc `env` du dépôt | ❌ Ignorées | L'environnement d'hébergement possède la connexion API de la session ; chaque clé ignorée est notée dans le journal de débogage de la session |
| **Authentification interactive** comme AWS SSO | ❌ Non | Exige une connexion par navigateur impossible dans une session cloud |

Deux pièges se cachent dans ce tableau :

- **Le trou des plugins est le plus coûteux.** Un dépôt qui active un plugin dans `.claude/settings.json` obtient ce plugin en local et rien dans le cloud. Si un flux de travail dépend de skills ou de commandes fournies par un plugin, validez leurs équivalents dans `.claude/` ou acceptez que les sessions cloud se comportent différemment. Voir [plugins et marketplaces](/docs/claude-code/plugins-marketplaces) pour ce qui vit où.
- **« Session à un seul dépôt » est déterminant.** Dans un environnement hébergé par Anthropic, une session rattachée à *plusieurs* dépôts ne charge les hooks et règles de permission d'**aucun** d'eux, et un fil cloud dans un [projet](/docs/claude-code/projects-coordinator-threads) ne charge que le `CLAUDE.md` de la racine du dépôt, `.claude/CLAUDE.md` et les `.claude/rules/` non spécifiques à un chemin. Si votre configuration dépend d'un hook SessionStart, une session multi-dépôts ne l'exécutera pas — provisionnez plutôt avec un script de configuration.

### Récupérer quand même vos préférences personnelles

Vous n'avez pas à pousser des règles de style personnelles dans un dépôt partagé. Un script de configuration sur l'un de **vos propres** environnements peut écrire directement le fichier de mémoire au niveau utilisateur :

<PromptCard title="Script de configuration : préférences personnelles sans toucher au dépôt">{`#!/bin/bash
mkdir -p ~/.claude
cat > ~/.claude/CLAUDE.md <<'EOF'
Use conventional commit messages.
Prefer small, reviewable diffs over one large change.
EOF`}</PromptCard>

Claude Code le charge comme instructions utilisateur. Confirmez que cela a marché en exécutant `/context` dans votre prochaine session cloud et en cherchant `/root/.claude/CLAUDE.md` sous **Memory files**. Ne le faites pas sur un environnement partagé — cela s'appliquerait à toute l'organisation.

## Accès réseau : quatre niveaux, et les quatre choses qui les ignorent

Chaque environnement porte exactement un niveau d'accès réseau, qui régit les connexions sortantes du réseau de la session.

| Niveau | Ce que les sessions peuvent atteindre |
| :--- | :--- |
| **None** | Rien via le réseau de la session |
| **Trusted** (par défaut) | Une liste d'autorisation maintenue par Anthropic : registres de paquets, GitHub/GitLab/Bitbucket, registres de conteneurs, points d'accès des principaux SDK cloud |
| **Full** | N'importe quel domaine |
| **Custom** | Votre propre liste, un domaine par ligne ; un `*.` initial correspond à tous les sous-domaines. Une case à cocher décide si les valeurs par défaut de Trusted sont aussi incluses |

Changer le niveau d'un environnement hébergé par Anthropic prend effet dans les sessions **existantes** en une minute environ. Pas besoin d'en démarrer une nouvelle.

Venons-en à ce qui compte pour la modélisation des menaces. Quatre types de trafic empruntent un chemin qui ne touche jamais votre liste d'autorisation, **quel que soit le niveau choisi — None compris** :

<Steps items={[
  {title: "GitHub, via son propre proxy", body: "Toutes les opérations GitHub dans les environnements hébergés par Anthropic passent par un proxy dédié qui garde votre vrai identifiant hors de la VM. Indépendant du niveau d'accès."},
  {title: "Les connecteurs MCP que vous activez", body: "Le trafic des connecteurs passe par les serveurs d'Anthropic plutôt que par le réseau de la session ; vous n'ajoutez donc jamais l'hôte d'un connecteur aux Allowed domains. Revers de la médaille : une liste d'autorisation ne limite pas ce qu'un connecteur activé peut atteindre. Désactivez les connecteurs dont vous n'avez pas besoin."},
  {title: "Les hôtes listés dans vos secrets réseau", body: "Les sessions peuvent atteindre les hôtes d'un secret même si le niveau d'accès ne les autoriserait pas autrement. Ajouter un secret élargit la portée en plus de joindre un identifiant."},
  {title: "api.anthropic.com", body: "Les requêtes d'inférence de Claude Code partent même à None. Anthropic le dit clairement dans ses notes d'isolation : avec l'accès réseau désactivé, Claude Code peut toujours parler à l'API d'Anthropic, ce qui peut permettre à des données de sortir de la VM. None n'est pas un isolement physique (air gap)."},
]} />

Si vous comptiez utiliser **None** comme frontière de confinement pour du code non fiable, relisez ce quatrième point, puis lisez [hardening autonomous runs](/docs/security/hardening-autonomous-runs). Le niveau réseau réduit le rayon d'explosion ; ce n'est pas une garantie de bac à sable.

Il n'existe pas non plus de liste d'autorisation au niveau de l'organisation qu'un administrateur pourrait imposer à l'environnement de chaque membre, ni de réglage géré par le serveur qui y ajoute des domaines. Pour uniformiser une liste dans une équipe, il faut un **environnement partagé de l'organisation** créé par un Owner, avec un accès **Custom** et cette liste.

### L'arête vive du proxy GitHub : pas de GraphQL

Ceci mérite son propre titre parce que cela casse les réflexes. Le proxy GitHub **rejette entièrement GraphQL** avec un 403, ce qui signifie que les sous-commandes `gh` reposant sur GraphQL échouent dans les sessions cloud :

- `gh pr ...` et `gh issue ...` → 403, avec indication du repli REST
- Un `GH_TOKEN` personnel n'y change rien — la restriction s'applique à chaque requête via le proxy, quels que soient les identifiants
- Les API qui n'existent *qu'*en GraphQL, comme Projects v2, sont inaccessibles via le proxy

Le contournement est REST, que parlent à la fois les outils GitHub intégrés et `gh api` :

<PromptCard title="REST au lieu des sous-commandes gh reposant sur GraphQL">{`gh api repos/OWNER/REPO/pulls --jq '.[] | "\\(.number) \\(.title)"'
gh api repos/OWNER/REPO/issues/42/comments -f body="rerunning the flaky suite"`}</PromptCard>

Le proxy applique trois autres règles à connaître : il rejette les **suppressions de branches** et les poussées de tout ce qui n'est pas une branche (un tag, par exemple) ; il ne sert des requêtes d'API que pour les dépôts **rattachés à la session**, en renvoyant sinon un 403 contenant `is not enabled for this session` — y compris pour les archives de sources récupérées depuis `codeload.github.com`, même publiques ; et il substitue votre vrai identifiant côté serveur, si bien que lorsque le proxy gère l'authentification, `GH_TOKEN` et `GITHUB_TOKEN` valent le texte littéral `proxy-injected` dans la VM. `gh` fonctionne très bien avec ce texte de remplacement. Un de vos scripts qui lit directement `GITHUB_TOKEN` en attendant un jeton utilisable, non.

<PromptCard title="Vérifier dans quel cas d'authentification GitHub se trouve votre session">{`echo $GH_TOKEN`}</PromptCard>

## Secrets réseau : une clé que la session utilise mais ne peut pas lire

Les variables d'environnement sont le mauvais endroit pour des identifiants, et l'interface d'Anthropic le dit elle-même : quiconque peut utiliser l'environnement peut lire ses variables. Un **secret réseau** est le bon endroit. Vous enregistrez une clé d'API sur l'environnement, listez les hôtes auxquels elle s'applique, et le proxy d'agent d'Anthropic la joint aux requêtes correspondantes **après leur sortie de la VM**. La clé elle-même n'entre jamais dans la session, n'apparaît pas dans `env` et ne figure dans aucun fichier. Vous ne pouvez pas non plus la relire après l'avoir enregistrée — pour changer la valeur ou les hôtes d'un secret, supprimez-le et ajoutez-le de nouveau.

Notes de mise en place qui évitent un aller-retour :

- **Formules** : Pro, Max, Team et Enterprise. Sur Pro, Max et Team, vous pouvez ajouter des secrets à vos propres environnements quel que soit votre rôle ; sur Enterprise, il faut un rôle d'administrateur d'organisation, sinon demandez à un Owner de placer le secret sur un environnement partagé et exécutez vos sessions dedans. Sur Team sans ce rôle, le formulaire **Add secret** est une variante plus courte à un seul hôte, sans joker `*.`.
- **Le type de secret par défaut** est **Bearer** : l'en-tête `Authorization` avec un préfixe `Bearer`. Pour un en-tête comme `X-Api-Key` qui porte la valeur brute, changez le nom de l'en-tête et effacez le préfixe.
- **Blocages stricts** : les environnements auto-hébergés n'ont pas du tout de secrets réseau, l'API doit accepter les connexions depuis Internet (les requêtes partent du réseau d'Anthropic, pas du vôtre), et les organisations utilisant des clés de chiffrement gérées par le client ne peuvent pas enregistrer de secrets.

Certaines requêtes ne reçoivent jamais un secret que vous ajoutez, par conception : GitHub (le proxy GitHub l'authentifie déjà), `api.anthropic.com` et les registres de paquets publics (`registry.npmjs.org`, `jsr.io`, `npm.jsr.io`, `pypi.org`, `files.pythonhosted.org`, `index.crates.io`, `proxy.golang.org`), tout ce que fait votre **script de configuration** — il s'exécute avant que Claude Code se connecte au proxy d'agent — et l'export de télémétrie de Claude Code lui-même.

Un mode de défaillance discret : si deux secrets ont des hôtes qui **se chevauchent sans correspondre exactement**, aucun n'obtient de marqueur d'avertissement et le proxy n'en envoie qu'un seul. Gardez les listes d'hôtes disjointes.

## Scripts de configuration contre hooks SessionStart

Les deux s'exécutent avant que vous tiriez un travail utile d'une session, et on choisit sans cesse le mauvais. La ligne de partage est simple :

- **Script de configuration** → provisionner la **VM** : chaînes d'outils et outils en ligne de commande non préinstallés. Cloud uniquement.
- **[Hook SessionStart](/docs/claude-code/hooks)** → configuration du projet qui doit se faire **partout**, cloud et local, comme `npm install`.

| | Script de configuration | Hook SessionStart |
| :--- | :--- | :--- |
| Configuré dans | La boîte de dialogue de l'environnement (plus la page d'administration **Cloud environments** pour les environnements partagés) | Un fichier de réglages, en général le `.claude/settings.json` du dépôt |
| Quand il s'exécute | Avant le lancement de Claude Code — **entièrement ignoré** quand un environnement en cache existe | Après le lancement de Claude Code, à chaque session, reprises comprises |
| Où il s'exécute | Sessions cloud uniquement | En local **et** dans le cloud |
| Mis en cache | Oui, s'il se termine en cinq minutes environ | Non — il paie son coût à chaque démarrage et reprise |

Un script de configuration est du Bash, s'exécute **en root** sur Ubuntu 24.04, et comporte quatre contraintes à respecter :

<Steps items={[
  {title: "Sortez avec zéro, sinon la session ne démarre pas", body: "Une sortie non nulle fait échouer la session, pas seulement l'étape. Ajoutez || true à tout ce qui n'est pas critique pour qu'un registre capricieux ne bloque pas votre travail."},
  {title: "Terminez en cinq minutes environ, ou perdez la mise en cache", body: "Au-delà, Anthropic ne prend pas d'instantané de l'environnement — chaque session paie alors le coût complet de la configuration. Parallélisez les installations indépendantes avec & et wait ; reportez un seul énorme téléchargement dans un hook SessionStart en arrière-plan."},
  {title: "Les installations ont besoin du réseau", body: "Les installations de paquets doivent atteindre les registres. Trusted couvre npm, PyPI, RubyGems et crates.io. À None, chaque installation de votre script échoue."},
  {title: "Les variables de l'environnement ne sont pas encore définies", body: "Le script s'exécute avant que la session applique les variables de l'environnement. Tout ce dont le script lui-même a besoin, définissez-le dans le script."},
]} />

<PromptCard title="Script de configuration : installer un outil non préinstallé">{`#!/bin/bash
apt update && apt install -y shellcheck || true`}</PromptCard>

### La mise en cache de l'environnement, et quand le cache est faux

Quand la configuration se termine dans le budget de ~5 minutes, Anthropic prend un instantané du système de fichiers et démarre les sessions suivantes depuis celui-ci, en sautant le script. C'est pourquoi un script de configuration lent vaut la peine d'être optimisé une fois : les images Docker récupérées, les paquets installés et les fichiers écrits survivent tous.

Ce que l'instantané conserve et perd découle du fait que c'est un instantané du **système de fichiers** :

- ✅ Conservé : paquets installés, images Docker récupérées, fichiers écrits
- ❌ Perdu : tout ce qui était simplement *en cours d'exécution*. Une base de données démarrée par le script, une pile `docker compose up`, un serveur de développement — tout disparaît. Démarrez-les à chaque session, en le demandant à Claude ou depuis un hook SessionStart.

Le cache se reconstruit quand vous changez le script de configuration ou les hôtes autorisés, et quand il expire au bout d'environ sept jours. Il ne se reconstruit **pas** quand une VM en pause est restaurée — modifier votre script de configuration n'atteint donc pas une session simplement inactive. Pour appliquer un changement immédiatement, démarrez une nouvelle session.

### Installer des dépendances uniquement dans le cloud

Comme les hooks s'exécutent aux deux endroits, délimitez-les avec la variable que définit la VM. `CLAUDE_CODE_REMOTE` vaut `true` dans une session cloud et n'est jamais `true` en local :

<PromptCard title="scripts/install_pkgs.sh — cloud uniquement, et idempotent">{`#!/bin/bash

if [ "$CLAUDE_CODE_REMOTE" != "true" ]; then
  exit 0
fi

cd "$CLAUDE_PROJECT_DIR" || exit 1
hashes=node_modules/.install_pkgs.sha256

if ! sha256sum --check --status "$hashes" 2>/dev/null; then
  # Delete the old hashes first, so a failed install runs again next time
  rm -f "$hashes"
  if npm install; then
    sha256sum scripts/install_pkgs.sh package.json package-lock.json > "$hashes" || rm -f "$hashes"
  fi
fi

exit 0`}</PromptCard>

La vérification de hachage est la moitié importante : un hook SessionStart s'exécute à chaque démarrage *et* à chaque reprise, donc un `npm install` inconditionnel est une latence que vous payez pour toujours. Si votre installation lit d'autres entrées — un `package.json` d'espace de travail, un `.npmrc`, les fichiers propres d'un script `postinstall` — ajoutez-les à la ligne `sha256sum`, sinon vous garderez des paquets périmés quand l'un d'eux change.

## Ce qu'il y a dans la boîte, et où sont les plafonds

Chaque session hébergée par Anthropic reçoit une VM neuve avec des chaînes d'outils courantes préinstallées : Python avec pip/poetry/uv/pytest/ruff/mypy/black ; Node 20, 21 et 22 avec npm/yarn/pnpm/bun ; Ruby, PHP avec Composer, OpenJDK avec Maven et Gradle, Go, Rust, GCC/Clang/cmake/ninja ; Docker et Compose ; PostgreSQL et Redis ; et les habituels `git`, `gh`, `jq`, `yq`, `ripgrep`, `tmux`.

Quatre remarques pratiques à ce sujet :

- **C'est du Linux x86_64, pas votre Mac.** Quand une dépendance fournit des binaires précompilés — gems Ruby natifs, wheels Python précompilés — c'est la version Linux x86_64 qu'il vous faut.
- **Vous n'avez pas de shell.** Claude exécute chaque commande pour vous ; formulez donc le travail sur la VM comme des demandes dans votre prompt. Pour voir les versions, demandez à Claude d'exécuter `check-tools` (une commande shell de la VM, pas une commande slash) ; pour les outils qu'il ne signale pas, demandez `psql --version` et consorts.
- **Les bases de données sont installées mais pas démarrées.** Demandez à Claude d'exécuter `service postgresql start` ou `service redis-server start`.
- **Bun est installé mais présente des problèmes connus de compatibilité avec le proxy** pour la récupération de paquets, car tout le trafic sortant passe par le proxy de sécurité. Les chaînes d'outils hors de la liste — le SDK .NET, par exemple — exigent un script de configuration, même si leurs registres figurent dans la liste d'autorisation Trusted.

**Plafonds de ressources** (approximatifs, susceptibles de changer) : **4 vCPU, 16 Go de RAM, 30 Go de disque**. Un build ou une suite de tests gourmand en mémoire peut être arrêté par la VM. Au-delà, les réponses sont Remote Control sur votre propre matériel, ou un [environnement auto-hébergé](/docs/claude-code/self-hosted-environments) sur du calcul que votre organisation exploite.

**Les plafonds de temps** sont ceux qui surprennent en plein travail :

| Limite | Par défaut | Comment la changer |
| :--- | :--- | :--- |
| Commande au premier plan | 2 minutes (Claude peut en demander jusqu'à 10) | `BASH_DEFAULT_TIMEOUT_MS` / `BASH_MAX_TIMEOUT_MS` dans les variables de l'environnement, en millisecondes |
| Commande passée en arrière-plan après dépassement | Jusqu'à 30 minutes de plus | Relever `BASH_DEFAULT_TIMEOUT_MS` au-dessus de `1800000` allonge aussi cette durée |
| Hook `command` SessionStart | Annulé après 600 secondes | Définir `timeout` (secondes) sur l'entrée du hook, ou l'exécuter avec `async: true` |
| Script de configuration | Non mis en cache au-delà d'environ 5 minutes | Paralléliser, ou déplacer la partie longue vers un hook en arrière-plan |
| Session inactive | La VM se met en pause après quelques minutes, fichiers sauvegardés | Rien à configurer — votre prochain message la restaure |

Une commande qui dépasse le délai n'est d'ailleurs pas tuée : Claude Code la passe en arrière-plan, sauf si elle commence par `sleep`.

### Quand la VM revient — ou non

Après quelques minutes d'inactivité, la VM se met en pause avec ses fichiers sauvegardés, et votre prochain message restaure la même VM. Deux conséquences :

- **Les variables d'environnement sont relues** à la création et à chaque démarrage de Claude Code dans la VM — donc à la restauration après inactivité et à la reconstruction. Après avoir modifié une variable, une session en cours garde donc l'ancienne valeur jusqu'à la prochaine restauration de sa VM. Pour utiliser tout de suite une nouvelle valeur, demandez à Claude de la définir en ligne (`LOG_LEVEL=trace npm test`) ou démarrez une nouvelle session.
- **Une VM en pause peut être récupérée plus tard.** Rouvrir la session provisionne alors une VM *neuve* : votre historique de conversation est restauré, mais pas le travail en arrière-plan. Les commandes shell encore en cours, les sous-agents en plein vol, les tâches planifiées liées à la session ou un `/loop` en attente ne se reportent pas. Claude Code indique à Claude quelles commandes et quels sous-agents se sont arrêtés — et quels sous-agents peuvent être repris plutôt que relancés — de sorte que « continue ce qui a été coupé » est un prochain prompt raisonnable.

Deux variables d'environnement se comportent de façon particulière. Les valeurs `OTEL_*` sont réservées à l'export de télémétrie de Claude Code et ne sont pas transmises aux commandes que Claude exécute. Et les sessions cloud définissent elles-mêmes `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`, de sorte que le compactage se déclenche en cours de fenêtre d'auto-compactage plutôt qu'au remplissage — définir cette clé vous-même n'a aucun effet. Si vous voulez déplacer la fenêtre, définissez plutôt `CLAUDE_CODE_AUTO_COMPACT_WINDOW`. ([Context management](/docs/claude-code/context-management) couvre la fenêtre elle-même.)

## L'aller-retour : l'envoyer, le piloter, le rapatrier

<Steps items={[
  {title: "Envoyez le travail avec claude --cloud", body: "Crée une nouvelle session cloud pour votre dépôt actuel. La VM clone le remote GitHub de votre répertoire courant sur votre branche actuelle — pas votre copie locale. Poussez d'abord."},
  {title: "Pilotez-la de n'importe où avec claude -p --cloud <session-id>", body: "Poste un message dans une session en cours et quitte. Il n'envoie aucun état local et s'authentifie avec votre compte, donc il fonctionne depuis n'importe quelle machine où vous êtes connecté — y compris un script de CI."},
  {title: "Rapatriez-la avec claude --teleport", body: "Récupère la branche de la session, l'extrait et charge la conversation complète dans votre terminal. Depuis la CLI, ce transfert est à sens unique : vous pouvez rapatrier une session cloud, mais vous ne pouvez pas envoyer une session de terminal existante vers le cloud."},
]} />

<PromptCard title="Démarrer une session cloud depuis votre terminal">{`claude --cloud "Fix the authentication bug in src/auth/login.ts"`}</PromptCard>

Chaque invocation de `--cloud` est une session indépendante, ce qui rend l'éclatement en parallèle trivial — et fait des limites de débit le point à surveiller, puisque les sessions parallèles les consomment proportionnellement :

<PromptCard title="Éclater trois tâches indépendantes">{`claude --cloud "Fix the flaky test in auth.spec.ts"
claude --cloud "Update the API documentation"
claude --cloud "Refactor the logger to use structured output"`}</PromptCard>

Le schéma le plus rentable ici est **planifier en local, exécuter dans le cloud**. Réfléchir est peu coûteux et interactif sur votre machine ; l'exécution est ce que vous voulez déléguer :

<PromptCard title="Planifier en local, puis confier le plan à une session cloud">{`claude --permission-mode plan
# collaborate on the approach, save the plan to the repo, commit, push
claude --cloud "Execute the migration plan in docs/migration-plan.md"`}</PromptCard>

<PromptCard title="Piloter une session en cours depuis n'importe quelle machine connectée">{`claude -p "add a test for the empty-list case" --cloud <session-id>

# machine-readable result: {ok, session_id, url}
claude -p "status?" --cloud <session-id> --output-format json`}</PromptCard>

<PromptCard title="Rapatrier une session cloud dans votre terminal">{`claude --teleport              # interactive picker
claude --teleport <session-id>  # straight to one session`}</PromptCard>

Dans une session CLI en cours, `/teleport` (ou `/tp`) ouvre le même sélecteur sans redémarrage ; `/tasks` liste les sessions d'arrière-plan et `t` téléporte vers celle qui est sélectionnée. Teleport vérifie quatre choses avant de reprendre : un **état git propre** (il propose de mettre de côté), le **même dépôt** (un fork ne convient pas), la **branche de la session poussée** vers le remote, et le **même compte claude.ai**. Il n'attend en outre jamais de saisie — si git ou ssh demandait une phrase secrète ou une confirmation d'hôte inconnu, la récupération échoue ; chargez donc votre clé dans `ssh-agent` et lancez d'abord un `git fetch` manuel.

Un détail à intégrer : **la session téléportée est une copie.** Le travail que vous faites ensuite en local reste local et n'apparaît pas dans la session cloud sur claude.ai ou votre téléphone. Pour continuer à piloter depuis votre téléphone après la téléportation, lancez `/remote-control` dans la session locale. Et `--teleport` n'est pas `--resume` : `--resume` rouvre une conversation depuis l'historique local de cette machine et ne liste pas du tout les sessions cloud.

### Relier la sortie à la session

Chaque session cloud a une URL de transcription, et la session peut lire son propre identifiant dans `CLAUDE_CODE_REMOTE_SESSION_ID`. Les commits que Claude crée dans une session cloud portent déjà un trailer git `Claude-Session:` et les descriptions de PR incluent le lien (définissez `attribution.sessionUrl` à `false` pour supprimer les deux). Pour tout le reste — un rapport généré, un message Slack — construisez l'URL vous-même. Notez l'échange de préfixe, la seule chose que l'on se trompe à faire :

<PromptCard title="Transformer l'identifiant de session en URL de transcription">{`echo "https://claude.ai/code/\${CLAUDE_CODE_REMOTE_SESSION_ID/#cse_/session_}"`}</PromptCard>

## Huit pièges

1. **`--cloud` clone votre remote, pas votre arbre de travail.** La VM extrait votre branche actuelle *depuis GitHub*. Les commits locaux non poussés et les modifications non validées n'y sont pas. Si vous voyez une ligne commençant par `Branch <name> is not on GitHub`, la session démarre quand même — mais depuis un ancêtre poussé ou la branche par défaut. Poussez et recommencez.
2. **Pas de remote, ou pas de GitHub App ? Claude Code téléverse plutôt votre dépôt.** Depuis un dépôt sans remote git, ou un dépôt github.com sur lequel la GitHub App de Claude n'est pas installée, Claude Code empaquette le dépôt local et le téléverse — l'historique de toutes les branches plus les modifications non validées des fichiers suivis. Forcez-le avec `CCR_FORCE_BUNDLE=1`. Limites : un dépôt git avec au moins un commit, moins de 100 Mo, et les **fichiers non suivis sont exclus** (faites donc `git add` de tout ce que la session doit voir).
3. **La protection des fichiers d'identifiants dépend de la plateforme.** Sur macOS, Linux et WSL, le téléversement de l'archive omet les modifications non validées des fichiers ressemblant à des identifiants — `.env`, `*.tfvars` de Terraform, `id_rsa`, `*.pem` — et affiche un avis `Left on this machine:`. **Sur Windows natif, ce n'est pas le cas** : les modifications non validées des fichiers suivis sont téléversées telles quelles, quel que soit le nom du fichier. Mettez de côté (stash) d'abord.
4. **Le filtrage par IP tue toute session cloud hébergée par Anthropic.** Les sessions cloud appellent l'API d'Anthropic depuis l'infrastructure d'Anthropic, pas depuis votre réseau. Si votre organisation a activé le filtrage par IP, chacune échoue avec une erreur d'authentification — de même que les exécutions de [Code Review](/docs/playbooks/ci-for-agent-written-code) et les tâches planifiées cloud sur des environnements hébergés. La solution est une exemption accordée par le support Anthropic, ou un routage vers un environnement auto-hébergé, qui appelle l'API depuis votre propre réseau.
5. **ZDR, HIPAA et CMEK sont des blocages stricts.** Les organisations avec Zero Data Retention ou la configuration HIPAA ne peuvent pas utiliser `/web-setup` ni d'autres fonctions de sessions cloud ; les organisations utilisant des clés de chiffrement gérées par le client ne peuvent pas démarrer de sessions cloud du tout.
6. **Les sessions cloud exigent une connexion claude.ai, pas une clé d'API.** `--cloud` et `--teleport` sont indisponibles quand Claude Code est configuré pour Amazon Bedrock, Agent Platform de Google Cloud ou un autre fournisseur tiers — l'erreur nomme votre fournisseur. Une passerelle LLM configurée uniquement via `ANTHROPIC_BASE_URL` ne déclenche pas cette vérification, mais il vous faut quand même `claude auth login`. La politique `allow_remote_sessions` de votre organisation doit aussi être activée.
7. **Archivez les environnements ; vous ne pouvez pas les supprimer.** Les environnements hébergés par Anthropic n'ont pas d'option de suppression — seulement **Archive**, qui affecte les nouvelles sessions, pas celles en cours. Supprimez d'abord les secrets réseau dont vous ne voulez plus *avant* d'archiver : ils restent attachés dans les sessions encore en cours. Si l'environnement archivé était votre valeur par défaut enregistrée pour la CLI, les nouvelles sessions CLI se rabattent sur un autre environnement de votre liste.
8. **Certaines commandes slash se comportent différemment.** Les commandes qui ouvrent un sélecteur de terminal prennent un argument à la place — `/model sonnet`, `/effort`, `/rename`. Les commandes réservées au terminal comme `/plugin` et `/resume` ne sont pas disponibles. `/config` dans le navigateur ouvre vos réglages au lieu de définir une valeur ; pour changer un réglage d'une session cloud, définissez une variable d'environnement ou validez la clé dans le `.claude/settings.json` du dépôt. Les [agent teams](/docs/api/cowork-and-agent-teams) sont désactivées par défaut et exigent `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` dans les variables de l'environnement.

## Uniformiser tout cela pour une équipe

Sur les formules Team et Enterprise, un Owner peut créer des **environnements partagés de l'organisation** depuis la page d'administration **Cloud environments**. Ils apparaissent dans le sélecteur de chaque membre sous un titre **Organization**, sous les environnements **Personal** du membre, et s'ouvrent en lecture seule pour tous — Owners compris — depuis le sélecteur ; les modifications se font sur la page d'administration. Un Owner peut aussi partager l'un de ses environnements personnels depuis sa ligne **Who can use it**, ce qui conserve l'ID de l'environnement : les sessions et tâches planifiées qui le visent déjà ne sont donc pas affectées.

Deux points à bien faire quand vous le faites :

- **Mettez les identifiants dans des secrets réseau, pas dans des variables.** Les sessions de chaque membre peuvent lire les variables d'un environnement partagé.
- **Définissez séparément la valeur par défaut de l'organisation**, dans les réglages d'administration de Claude Code. Les membres qui n'ont pas choisi d'environnement la reçoivent. Les sessions de canal Claude Tag, où Claude agit comme l'organisation et non comme un membre, ne peuvent utiliser *que* des environnements de niveau organisation — partagés ou auto-hébergés — ; un canal qui a besoin d'une chaîne d'outils non standard exige donc un environnement partagé avec un script de configuration qui l'installe.

Depuis la CLI, `/remote-env` choisit votre environnement par défaut pour `claude --cloud` et l'enregistre dans `remote.defaultEnvironmentId` dans vos [réglages utilisateur](/docs/claude-code/settings), de sorte qu'il s'applique dans tous les projets de votre machine jusqu'à ce que vous le changiez — sauf si une couche de réglages de priorité supérieure, comme les réglages de projet d'un dépôt, définit la même clé. `/remote-env` ne définit que la valeur par défaut : il ne démarre pas de session et ne peut ni créer ni modifier d'environnements.

<Quiz title="Vérifiez votre compréhension" questions={[
  {q: "Le ~/.claude/skills/ de votre portable contient une skill dont vous vous servez chaque jour. Vous démarrez une session cloud. La skill est-elle disponible ?", options: ["Oui — les réglages utilisateur se synchronisent avec votre compte", "Non — elle vit sur votre machine, pas dans le dépôt ; validez-la plutôt dans le .claude/skills/ du dépôt", "Seulement si le dépôt a un CLAUDE.md"], answer: 1, explain: "Les skills, agents et commandes au niveau utilisateur vivent dans ~/.claude/ sur votre machine et ne font pas le voyage. Le répertoire .claude/ du dépôt, si, car il fait partie du clone. Les skills activées sur claude.ai sont la seule exception qui se charge depuis votre compte."},
  {q: "Vous réglez l'accès réseau d'un environnement sur None pour confiner un audit de dépendances risqué. Que peut encore atteindre la session ?", options: ["Rien du tout — None est un isolement physique (air gap)", "api.anthropic.com, GitHub via son proxy, les connecteurs MCP que vous avez activés et les hôtes de vos secrets réseau", "Seulement la liste d'autorisation Trusted"], answer: 1, explain: "Quatre types de trafic contournent la liste d'autorisation de la session à tous les niveaux, None compris : les requêtes propres de Claude Code vers l'API d'Anthropic, GitHub via son proxy dédié, le trafic des connecteurs MCP routé par les serveurs d'Anthropic, et les hôtes listés dans les secrets réseau de l'environnement. None réduit le rayon d'explosion ; ce n'est pas une garantie de bac à sable."},
  {q: "Votre script de configuration installe une grosse chaîne d'outils et prend environ sept minutes. Que se passe-t-il ?", options: ["Rien — il s'exécute une fois et est mis en cache", "La session ne démarre pas", "L'environnement n'est pas mis en cache, donc chaque nouvelle session repaie les sept minutes complètes"], answer: 2, explain: "La mise en cache exige que le script se termine en cinq minutes environ. Au-delà, Anthropic ne prend pas d'instantané du système de fichiers et chaque session réexécute la configuration. Parallélisez les installations indépendantes avec & et wait, ou déplacez un seul long téléchargement dans un hook SessionStart en arrière-plan."},
  {q: "Claude doit lister les pull requests ouvertes dans une session cloud. Quelle commande fonctionne ?", options: ["gh pr list", "gh api repos/OWNER/REPO/pulls", "Aucune — GitHub est inaccessible depuis les sessions cloud"], answer: 1, explain: "Le proxy GitHub rejette GraphQL avec un 403, et gh pr / gh issue reposent sur GraphQL. REST fonctionne : les outils GitHub intégrés et gh api l'utilisent. Fournir votre propre GH_TOKEN ne lève pas la restriction."},
  {q: "Vous validez du travail local, lancez claude --cloud \"run the test suite\", et la session teste le mauvais code. Cause la plus probable ?", options: ["Le script de configuration a échoué silencieusement", "Vous avez commité sans pousser — la VM clone votre branche depuis GitHub, pas votre copie locale", "Le cache de l'environnement était périmé"], answer: 1, explain: "--cloud clone le remote GitHub de votre répertoire courant sur votre branche actuelle. Les commits qui n'existent qu'en local ne sont pas dans la session. Si la branche n'a jamais été poussée, Claude Code affiche une ligne commençant par \"Branch <name> is not on GitHub\" et démarre depuis un ancêtre poussé ou la branche par défaut."},
]} />

<Callout type="takeaways" items={[
  "Une session cloud est une VM Ubuntu 24.04 x86_64 neuve avec votre dépôt VALIDÉ dessus. Tout ce qui ne vit que dans ~/.claude/ — mémoire utilisateur, skills, agents, commandes, serveurs MCP de portée locale — ne fait pas le voyage. Les plugins jamais, ni depuis le dépôt ni depuis vos réglages utilisateur.",
  "Un seul environnement cloud enregistré (politique réseau + variables + script de configuration) sert les cinq surfaces : navigateur, Desktop, mobile, claude --cloud et tâches planifiées.",
  "Quatre niveaux réseau : None, Trusted (par défaut), Full, Custom. Quatre types de trafic les contournent tous — api.anthropic.com, le proxy GitHub, les connecteurs MCP et les hôtes des secrets réseau. None n'est pas un isolement physique (air gap).",
  "Les identifiants vont dans des secrets réseau, jamais dans des variables d'environnement : le proxy d'agent joint la clé après la sortie de la requête de la VM, donc la session peut l'utiliser mais jamais la lire. Les variables sont lisibles par quiconque peut utiliser l'environnement.",
  "Script de configuration = provisionner la VM, cloud uniquement, mis en cache s'il se termine en ~5 minutes. Hook SessionStart = configuration du projet, s'exécute partout, jamais mis en cache. Limitez un hook au cloud avec CLAUDE_CODE_REMOTE=true.",
  "Le cache est un instantané du système de fichiers : les paquets installés et les images récupérées survivent, les processus en cours non. Démarrez les bases de données et les piles compose à chaque session.",
  "Plafonds à prévoir : ~4 vCPU / 16 Go / 30 Go, un délai de commande par défaut de 2 minutes (30 de plus une fois en arrière-plan), et une VM qui se met en pause à l'inactivité et peut être récupérée — en perdant les commandes et sous-agents en cours, mais pas votre historique.",
  "claude --cloud clone votre remote GitHub, pas votre arbre de travail. Poussez d'abord. Le transfert CLI est à sens unique : --teleport rapatrie une session comme copie locale, et rien n'envoie une session de terminal vers le cloud.",
]} />

## Ensuite

- Exécuter ces mêmes sessions sur du matériel que vous possédez → [Self-Hosted Environments](/docs/claude-code/self-hosted-environments)
- Les trois façons dont le travail survit à un prompt, comparées → [Background Tasks, Loops, and Scheduled Runs](/docs/claude-code/background-tasks)
- Une conversation qui coordonne de nombreuses sessions cloud → [Projects and Coordinator Threads](/docs/claude-code/projects-coordinator-threads)
- Mettre une session cloud sur une horloge → [Cowork Scheduled Tasks](/docs/claude-app/cowork-scheduled-tasks)

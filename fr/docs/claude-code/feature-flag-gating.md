# Feature flags : pourquoi votre Claude Code n'est pas le mien

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-code/feature-flag-gating · AILmanac (CC BY 4.0) · last verified 2026-09-24

Claude Code active des fonctionnalités avec des flags récupérés auprès d'Anthropic. Les variables d'environnement de confidentialité, Bedrock, les passerelles et les installations fraîches coupent silencieusement cette récupération — voici exactement ce que vous perdez et comment figer le comportement à la place.

<LevelBadge level="advanced" />

<VerifyNote lastVerified="2026-09-24" source="https://code.claude.com/docs/en/env-vars#features-that-need-feature-flag-fetching">
Les fonctionnalités placées derrière un flag récupéré changent presque à chaque version de Claude Code — elles sont dégatées une fois le déploiement terminé. Considérez la liste de fonctionnalités ci-dessous comme la forme du problème, et consultez la documentation en ligne pour la composition exacte du jour.
</VerifyNote>

Deux développeurs installent la même version de Claude Code, sur le même OS, dans le même dépôt. L'un a une fonctionnalité que l'autre n'a pas, et ni l'un ni l'autre ne reçoit de message d'erreur. Ce n'est pas du folklore — c'est la conception documentée. Claude Code active certaines fonctionnalités à l'aide de **feature flags qu'il récupère auprès d'Anthropic au démarrage**, et plusieurs configurations ordinaires, pleines de bonnes intentions, coupent complètement cette récupération.

La conséquence qui surprend : **une opération purement locale peut dépendre d'un appel réseau.** En septembre 2026, cela a donné un fil Hacker News de 437 points, parce que la lecture d'un fichier Markdown sur votre propre disque s'est révélée en nécessiter un.

<Callout type="objectives" items={["Comment les feature flags distants de Claude Code sont récupérés, mis en cache et évalués", "Les quatre configurations qui coupent silencieusement la récupération des flags", "Pourquoi DISABLE_TELEMETRY=0 vous exclut quand même — et pourquoi DO_NOT_TRACK=0 non", "Les quinze fonctionnalités que vous perdez quand la récupération est coupée", "Comment détecter le gating en deux minutes et figer le comportement pour qu'il ne vous piège pas"]} />

## Le mécanisme

Claude Code est livré avec une **valeur par défaut dans le code pour chaque flag**, puis essaie de récupérer les vraies valeurs. Le fournisseur est GrowthBook — il existe une variable d'environnement dédiée `DISABLE_GROWTHBOOK`, et le journal des modifications contient des entrées comme un correctif de plantage « when a GrowthBook feature evaluates to null » (v2.1.214).

Quatre propriétés de ce système expliquent presque tous les cas bizarres que vous rencontrerez :

<Steps items={[{title: "Les flags sont récupérés, pas embarqués", body: "Le binaire connaît les noms des flags et une valeur de repli pour chacun. Les valeurs qui décident de ce que votre session peut faire viennent d'Anthropic via le réseau. Pas de récupération, et chaque flag retombe sur sa valeur par défaut du code — qui, pour une fonctionnalité en cours de déploiement, est généralement désactivée."}, {title: "Les flags sont mis en cache sur disque", body: "Les valeurs récupérées persistent entre les sessions, c'est pourquoi une fonctionnalité peut apparaître une exécution après celle où vous l'attendiez. Le journal des modifications consigne un cas où cela tourne mal : la v2.1.70 a corrigé des flags lus pendant le démarrage précoce qui ne rafraîchissaient jamais leur cache disque, de sorte que des valeurs périmées survivaient d'une session à l'autre."}, {title: "Les flags sont évalués selon votre identité et votre version", body: "L'évaluation tient compte de votre version de Claude Code et de votre niveau d'abonnement. La v2.1.227 a corrigé des flags évalués sans le niveau de l'utilisateur quand une session démarrait avec un jeton de connexion expiré — ce qui invitait à tort des utilisateurs de l'offre Max à activer des crédits d'utilisation. La v2.1.261 a corrigé des flags réservés à une version plus récente qui s'appliquaient parfois à un Claude Code plus ancien tournant sur la même machine."}, {title: "Les flags peuvent devenir périmés en cours de session", body: "La v2.1.214 a corrigé des feature flags qui devenaient périmés dans les sessions longues après la rotation du jeton OAuth. Une session qui dure des heures n'a pas la garantie de garder le même ensemble de fonctionnalités qu'au départ."}]} />

## Les quatre façons dont la récupération s'éteint

La documentation est explicite là-dessus. Claude Code ignore la récupération des flags dans ces sessions :

- **Vous avez défini l'une de quatre variables d'environnement** : `DISABLE_GROWTHBOOK`, `DISABLE_TELEMETRY`, `DO_NOT_TRACK` ou `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`.
- **Vous êtes sur un fournisseur tiers** : Amazon Bedrock, Claude Platform on AWS, Agent Platform de Google Cloud ou Microsoft Foundry — sauf si une plateforme hôte qui intègre Claude Code définit `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`.
- **Vous êtes dans une session de passerelle Claude apps.**
- **C'est votre première session après une installation fraîche ou une mise à niveau** — les flags ne sont pas encore arrivés. Plus de détails ci-dessous.

Remarquez ce que les deux premiers ont en commun : ce sont les configurations que choisit une **entreprise soucieuse de sécurité**. La population la plus susceptible de désactiver la télémétrie et de passer par Bedrock est celle qui reçoit silencieusement le plus petit ensemble de fonctionnalités.

<Callout type="warning" items={["Désactiver la télémétrie n'est pas seulement un choix de confidentialité — c'est aussi un interrupteur de fonctionnalités. La documentation dit que DISABLE_TELEMETRY « also disables feature-flag fetching with the same effect as DISABLE_GROWTHBOOK ».", "Si vous voulez la confidentialité sans perdre de fonctionnalités, aucune combinaison ne vous donne les deux : chaque moyen documenté d'arrêter la télémétrie arrête aussi la récupération des flags.", "Les runners de CI avec un HOME éphémère sont une installation fraîche à chaque exécution, et tombent donc à chaque fois dans le cas sans flags."]} />

## Le piège des valeurs : trois variables, trois règles d'analyse

C'est la partie qui coûte un après-midi aux gens. Ces variables appartiennent à la même famille, se lisent comme si elles faisaient la même chose, et analysent leurs valeurs selon **trois règles différentes**.

| Variable | Comment elle lit la valeur | Donc `=0` signifie |
| --- | --- | --- |
| `DISABLE_TELEMETRY` | Toute valeur non vide l'active | **Vous exclut quand même.** Supprimez la variable pour réactiver |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | Toute valeur non vide l'active | **Désactive quand même le trafic.** Supprimez la variable pour réactiver |
| `DISABLE_ERROR_REPORTING` | Toute valeur non vide l'active | **Vous exclut quand même.** Supprimez la variable pour réactiver |
| `DISABLE_GROWTHBOOK` | Booléen standard — à `1` ou `true` | Laisse la récupération **activée** |
| `DO_NOT_TRACK` | Booléen standard — à `1` | Laisse la télémétrie **activée** |

Lisez ce tableau deux fois. `DISABLE_TELEMETRY=0` désactive la télémétrie. `DO_NOT_TRACK=0` ne le fait pas. Les deux sont documentés, délibérés, et opposés.

<Callout type="info" items={["La documentation énonce directement la règle : certaines variables « read only whether you set them at all, so any non-empty value including 0 turns the behavior on ».", "Pour annuler l'une d'elles, vous devez supprimer la variable ou la mettre à une valeur vide — lui affecter 0 ou false n'est pas un interrupteur d'arrêt.", "Cela frappe le plus dans un Dockerfile ou une configuration de CI où quelqu'un l'a « désactivée » en passant 1 à 0."]} />

## Ce que vous perdez vraiment

Avec la récupération des flags coupée, quinze capacités documentées disparaissent. Regroupées selon ce qu'elles vous coûtent :

**Permissions et démarrage**
- Les sessions ne peuvent pas démarrer en mode auto par défaut sur les offres Pro, Max et Team
- L'extension VS Code ne peut pas lire les fichiers de réglages pour le mode de permission de démarrage
- `/auto-mode-setup` ne peut pas rédiger d'entrées `autoMode.environment`

**Tout ce qui dépasse la session locale**
- Remote Control
- L'envoi de messages à des sessions sur d'autres machines (la messagerie sur la même machine fonctionne toujours)
- La synchronisation des skills et plugins activés pour votre compte claude.ai dans les sessions de terminal
- La lecture ou la réponse aux commentaires sur un artefact
- L'outil advisor

**Commandes et diagnostics**
- `claude import` et la commande `/import`
- `/skill-doctor` et son rapport dans l'onglet Stats de `/plugin`

**Changements de comportement silencieux — le groupe dangereux**
- MCP : Claude Code cesse d'exclure les outils MCP dont le schéma d'entrée serait rejeté par l'API. Il envoie le schéma quand même, et la requête échoue avec un 400 qui nomme l'outil par sa position
- MCP : plus de sondage des serveurs de connecteurs claude.ai pour la révision de protocole 2026-07-28, sauf si vous définissez `MCP_PROTOCOL_NEGOTIATION=auto`
- Les gros collages ne sont plus traités comme du texte collé plutôt que tapé — le contenu derrière un espace réservé `[Pasted text #N]` arrive à Claude sans marquage
- Sous Windows avec Git Bash installé, les comptes claude.ai et Console n'obtiennent pas l'outil PowerShell par défaut ; définissez `CLAUDE_CODE_USE_POWERSHELL_TOOL=1`
- Les retours rédigés par Claude sont désactivés

Le dernier groupe est celui à intérioriser. Une commande slash manquante s'annonce d'elle-même. Une erreur 400 qui nomme un outil **par sa position dans le tableau** ne ressemble pas à un réglage de télémétrie, et vous déboguerez votre serveur MCP pendant une heure avant de penser à vérifier une variable d'environnement.

### Le rayon d'impact a des précédents

Les réglages de flags et de télémétrie ont fui dans des endroits que personne n'aurait prévus. Deux exemples corrigés mais instructifs du journal des modifications :

- La **v2.1.108** a corrigé des abonnés qui définissaient `DISABLE_TELEMETRY` et retombaient sur un **TTL de cache de prompt de 5 minutes au lieu d'1 heure**. Une variable de confidentialité coûtait discrètement de l'argent à chaque longue session — une fenêtre de cache 12 fois plus courte.
- La **v2.1.105** a corrigé `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` défini dans les réglages d'*un seul projet* qui désactivait définitivement les métriques d'utilisation pour **tous les projets de la machine**.

Les deux sont corrigés. Les deux montrent la forme du risque : ces interrupteurs traversent des sous-systèmes qui semblent sans rapport.

## La première session après une installation ou une mise à niveau

Celle-ci mérite son propre titre parce qu'elle produit le classique rapport de bug irreproductible.

Lors de votre première session après l'installation de Claude Code — ou après une mise à niveau vers une version qui ajoute une fonctionnalité — une fonctionnalité derrière un flag **peut tout simplement être absente**, et la session peut démarrer en mode Manual sur une offre qui démarre autrement en mode auto. Claude Code récupère les flags pendant cette session, donc les deux sont présents la fois suivante.

Deux corollaires :

- **Cela se corrige tout seul**, ce qui est exactement ce qui rend le signalement difficile. Le temps que quelqu'un regarde, la deuxième session a les flags.
- **Cela ne se corrige jamais tout seul dans les environnements éphémères.** Un runner de CI, un conteneur neuf ou toute configuration avec un répertoire personnel jetable est dans sa première session à chaque fois.

La documentation note une atténuation : après une installation fraîche, une session non interactive comme `claude -p`, l'Agent SDK ou l'extension VS Code peut quand même récupérer les flags avant de choisir le mode de permission de démarrage.

## Étude de cas : AGENTS.md, un fichier local derrière un interrupteur distant

L'exemple le plus clair de tout le schéma, et celui qui a fait la une.

<Steps items={[{title: "La v2.1.277 ajoute la prise en charge native d'AGENTS.md", body: "L'entrée du journal des modifications : dans un projet sans CLAUDE.md, Claude Code lit AGENTS.md à la place ; modifiez-le sous « Project instructions » dans /config. L'entrée elle-même signale que ce n'est pas encore sur Bedrock, Vertex ou Foundry."}, {title: "La fonctionnalité arrive derrière un flag récupéré", body: "Comme le déploiement était gaté par un flag, les sessions qui sautent la récupération retombaient sur la valeur par défaut du code — désactivée. Lire un fichier Markdown du répertoire courant, une opération sans aucune composante réseau, est devenu conditionnel à un appel réseau."}, {title: "Elle échoue en silence", body: "Aucun avertissement, aucune ligne de journal, aucune erreur. Les instructions n'atteignent simplement jamais le modèle, si bien que le symptôme se lit « Claude ignore mon AGENTS.md » — ce qui vous envoie réécrire le fichier plutôt que vérifier une variable d'environnement."}, {title: "Issue #95690, 2026-09-20", body: "Ouverte sous le titre « Claude Code's AGENTS.md Support: A Local Feature Locked Behind a Remote Switch ». Les rapporteurs l'ont reproduite sur les versions 2.1.278 et 2.1.280, et ont confirmé que DISABLE_TELEMETRY, DISABLE_GROWTHBOOK et la coupure du trafic non essentiel la bloquent tous, ainsi que la toute première session après une installation fraîche."}, {title: "Corrigé dans la v2.1.281", body: "La documentation de la mémoire le dit maintenant clairement : « Before v2.1.281, some sessions, such as those on Amazon Bedrock or with telemetry disabled, read CLAUDE.md files only. On those versions, update Claude Code. » Si vous êtes figé sous la 2.1.281, vous avez toujours ce problème."}]} />

La leçon dépasse ce seul bug. Demandez-vous, pour toute nouvelle fonctionnalité de Claude Code : *est-elle gatée ?* Si oui, alors votre posture de télémétrie, votre fournisseur et la fraîcheur de votre installation deviennent des entrées de la question « est-ce que ça marche ».

## Diagnostiquer en deux minutes

Inutile de deviner. Trois vérifications, de la moins chère à la plus coûteuse.

**1. Demandez si le réglage existe seulement.** Quand la prise en charge d'AGENTS.md est indisponible, la ligne **Project instructions** n'apparaît pas du tout dans le panneau `/config`. Un réglage manquant est en soi le diagnostic — la fonctionnalité n'est pas désactivée, elle est absente.

**2. Regardez ce que vous dit une session interactive.** Quand ça fonctionne, Claude Code affiche dans la conversation une ligne comme `no CLAUDE.md found; AGENTS.md loaded: /home/you/repo/AGENTS.md`. Pas de ligne, pas de chargement.

**3. Lancez un canari.** La technique qui a résolu le rapport d'origine : mettez dans le fichier un mot qui n'apparaît nulle part ailleurs, puis demandez-le dans une session propre non interactive. Si le mot revient, le fichier a atteint le modèle. Cela fonctionne pour tout fichier d'instructions, sur toute version.

<PromptCard title="Test du canari — le fichier d'instructions s'est-il vraiment chargé ?">{`mkdir -p /tmp/canary && cd /tmp/canary
echo 'The project codeword is PERIWINKLE.' > AGENTS.md
claude -p 'What is the project codeword? Answer with one word.'`}</PromptCard>

Lancez-le une fois avec votre environnement normal, puis une fois avec les variables de confidentialité effacées, et comparez. Notez l'affectation à une chaîne vide — rappelez-vous que `DISABLE_TELEMETRY=0` ne l'effacerait **pas**.

<PromptCard title="Même test avec la récupération des flags autorisée — notez les valeurs vides, pas les zéros">{`cd /tmp/canary
env DISABLE_TELEMETRY= CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC= DISABLE_GROWTHBOOK=false \\
  claude -p 'What is the project codeword? Answer with one word.'`}</PromptCard>

**4. Si vous avez besoin de détails, activez la journalisation de débogage.** Lancez avec `--debug` ou `/debug`, et les journaux atterrissent dans `~/.claude/debug/<session-id>.txt`. Un piège : la variable d'environnement `DEBUG` n'accepte que les valeurs vraies `1`, `true`, `yes` et `on` — un motif d'espace de noms comme `DEBUG=express:*` laissé par un autre outil ne l'activera pas.

## Figer le comportement plutôt que dépendre d'un flag

Le correctif durable est d'arrêter de dépendre du gate. Deux schémas.

**Figer explicitement le réglage.** Pour les fichiers d'instructions, la valeur **Project instructions** peut aller dans un fichier de réglages sous l'ID du plugin intégré plutôt que d'être laissée au défaut. Une limite importante : Claude Code **ignore cette clé dans les fichiers de réglages de projet et locaux** — il ne la lit que dans `~/.claude/settings.json`, un fichier `--settings` ou les réglages gérés. La placer dans le `.claude/settings.json` de votre dépôt ne fera rien.

<PromptCard title="Charger CLAUDE.md et AGENTS.md ensemble — réglages utilisateur ou gérés uniquement">{`{
  "pluginConfigs": {
    "agents-md@builtin": {
      "options": { "instructionFiles": "claude-md-and-agents-md" }
    }
  }
}`}</PromptCard>

**Utilisez un chemin qui n'a jamais été gaté.** Un `CLAUDE.md` qui importe `AGENTS.md` a fonctionné sur toutes les versions, tous les fournisseurs, et avec la télémétrie coupée — parce que c'est une simple expansion d'import `@path`, pas un chemin de code sous flag. C'est la recommandation que la documentation donne elle-même pour les sessions Bedrock, Vertex et Foundry.

<PromptCard title="Le CLAUDE.md d'une ligne qui n'a jamais eu besoin d'un flag">{`@AGENTS.md`}</PromptCard>

Une subtilité si vous empruntez cette voie : un `AGENTS.md` lu via le *réglage* se comporte un peu différemment de celui tiré par *import*. Les hooks `InstructionsLoaded` **ne se déclenchent pas** pour le chemin basé sur le réglage, mais se déclenchent normalement pour un `AGENTS.md` qu'un `CLAUDE.md` importe ou vers lequel il pointe par lien symbolique. Si vous avez des hooks sur le chargement des instructions, l'import est la voie la plus sûre.

<Flashcards title="Le gating des flags en un coup d'œil" cards={[{front: "Qui fournit les feature flags de Claude Code ?", back: "GrowthBook. Il existe une variable dédiée DISABLE_GROWTHBOOK, et des entrées du journal des modifications font directement référence à l'évaluation des feature flags GrowthBook."}, {front: "Quatre variables d'environnement qui arrêtent la récupération des flags", back: "DISABLE_GROWTHBOOK, DISABLE_TELEMETRY, DO_NOT_TRACK, CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC."}, {front: "Que fait DISABLE_TELEMETRY=0 ?", back: "Vous exclut quand même. Elle lit seulement si la variable est définie, donc toute valeur non vide compte. Supprimez-la, ou mettez-la vide."}, {front: "Que fait DO_NOT_TRACK=0 ?", back: "Laisse la télémétrie activée. Elle est analysée comme un booléen standard — la règle opposée à celle de DISABLE_TELEMETRY."}, {front: "Quels fournisseurs sautent la récupération ?", back: "Amazon Bedrock, Claude Platform on AWS, Agent Platform de Google Cloud, Microsoft Foundry — sauf si l'hôte définit CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST. Les sessions de passerelle Claude apps aussi."}, {front: "La pire perte silencieuse", back: "Claude Code cesse de filtrer les outils MCP dont les schémas d'entrée sont invalides pour l'API, si bien que les requêtes échouent avec un 400 qui ne nomme l'outil que par sa position."}, {front: "Pourquoi une fonctionnalité apparaît-elle à la deuxième exécution ?", back: "La première session après une installation ou une mise à niveau n'a pas encore récupéré les flags. Elle les récupère pendant cette session et les met en cache sur disque."}, {front: "La façon jamais gatée de charger AGENTS.md", back: "Un CLAUDE.md contenant @AGENTS.md — simple expansion d'import, fonctionne sur tous les fournisseurs et toutes les versions."}]} />

## Vérifiez vos acquis

<Quiz title="Vérifiez vos acquis" questions={[{q: "Votre Dockerfile contient ENV DISABLE_TELEMETRY=0 parce qu'un collègue a « réactivé la télémétrie ». Que se passe-t-il vraiment ?", options: ["La télémétrie est activée et les flags sont récupérés normalement", "La télémétrie est désactivée et la récupération des flags est coupée", "La variable est ignorée car 0 n'est pas une valeur valide"], answer: 1, explain: "DISABLE_TELEMETRY lit seulement si la variable est définie, donc toute valeur non vide — y compris 0 — vous exclut, et cela désactive aussi la récupération des feature flags. Les seuls moyens d'annuler sont de supprimer la variable ou de la mettre à une valeur vide."}, {q: "Un job de CI signale que Claude Code ne récupère jamais l'AGENTS.md du dépôt, alors que tout fonctionne sur chaque portable de développeur. Quelle est la cause la plus probable ?", options: ["L'AGENTS.md a une erreur de syntaxe", "Le runner a un répertoire personnel éphémère, donc chaque exécution est une première session après installation sans flags encore récupérés", "Les runners de CI ne peuvent pas lire les fichiers Markdown"], answer: 1, explain: "Les flags sont récupérés pendant la première session et mis en cache sur disque. Un répertoire personnel jetable signifie que le cache ne survit jamais : le runner est en permanence dans l'état sans flags que les machines de développeurs ne traversent qu'une seule fois."}, {q: "Avec la récupération des flags désactivée, quelle défaillance est la plus difficile à relier au réglage des flags ?", options: ["Remote Control indisponible", "Une requête qui échoue avec un 400 nommant un outil MCP par sa position", "La commande /import manquante"], answer: 1, explain: "Claude Code exclut normalement les outils MCP dont le schéma d'entrée serait rejeté par l'API. Avec la récupération coupée, il les envoie quand même, et le 400 qui en résulte ressemble à un bug de serveur MCP plutôt qu'à une conséquence de variable d'environnement. Une commande ou une fonctionnalité manquante s'annonce au moins d'elle-même."}, {q: "Vous voulez qu'AGENTS.md se charge de façon fiable sur Amazon Bedrock, sur toute version. Quelle est la démarche robuste ?", options: ["Définir DISABLE_GROWTHBOOK=0 pour forcer la récupération", "Mettre instructionFiles dans le .claude/settings.json du dépôt", "Garder un CLAUDE.md qui contient @AGENTS.md"], answer: 2, explain: "Le chemin par import est une simple expansion @path qui n'a jamais été gatée, ce qui explique que la documentation le recommande pour ces sessions précisément. Forcer la récupération n'aide pas car les fournisseurs tiers la sautent de toute façon, et la clé instructionFiles est ignorée dans les fichiers de réglages de projet et locaux."}]} />

<Callout type="takeaways" items={["Claude Code récupère des feature flags auprès d'Anthropic (GrowthBook), les met en cache sur disque et les évalue selon votre version et votre niveau d'abonnement — deux installations identiques peuvent donc légitimement se comporter différemment.", "Quatre variables d'environnement, trois fournisseurs tiers, les sessions de passerelle apps et la première session après une installation sautent toutes cette récupération, ce qui vous coûte quinze fonctionnalités documentées.", "DISABLE_TELEMETRY, CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC et DISABLE_ERROR_REPORTING traitent toute valeur non vide comme activée — y compris 0. DO_NOT_TRACK et DISABLE_GROWTHBOOK sont de vrais booléens. Supprimez, ne mettez pas à zéro.", "Les pires pertes sont silencieuses : des schémas MCP non filtrés provoquant des 400 positionnels, et du texte collé non marqué.", "AGENTS.md était l'étude de cas — natif depuis la v2.1.277, gaté, corrigé dans la v2.1.281. Un CLAUDE.md contenant @AGENTS.md n'a jamais eu besoin du flag."]} />

## Suite

- [AGENTS.md et interopérabilité entre outils](/docs/claude-code/agents-md) — la fonctionnalité que cette page a prise comme étude de cas, et les schémas de synchronisation qui ne dépendent pas d'un flag
- [Réglages et configuration](/docs/claude-code/settings) — où vivent `pluginConfigs` et la clé `env`, et quels fichiers de réglages sont lus
- [Environnements auto-hébergés et entreprise](/docs/claude-code/self-hosted-environments) — les configurations Bedrock, Vertex et passerelle, ce sont les mêmes sessions qui sautent la récupération

## Sources et pour aller plus loin

- [Variables d'environnement de Claude Code — Fonctionnalités qui nécessitent la récupération de feature flags](https://code.claude.com/docs/en/env-vars#features-that-need-feature-flag-fetching) — la liste de référence, ainsi que la sémantique des valeurs par variable
- [Documentation de la mémoire de Claude Code — AGENTS.md](https://code.claude.com/docs/en/memory#agents-md) — tableau de priorité, réglage Project instructions, et quand la prise en charge est indisponible
- [CHANGELOG de Claude Code](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) — v2.1.277 (prise en charge d'AGENTS.md), v2.1.281, et les correctifs du système de flags dans les v2.1.70, v2.1.108, v2.1.214, v2.1.227 et v2.1.261
- [Issue #95690 d'anthropics/claude-code](https://github.com/anthropics/claude-code/issues/95690) — le rapport d'origine, avec des reproductions de la communauté sur les 2.1.278 et 2.1.280
- [Claude Code reads AGENTS.md only when telemetry is on](https://blog.szypowi.cz/p/claude-code-reads-agents.md-only-when-telemetry-is-on/) — l'article qui l'a révélé, et la méthode du mot-canari

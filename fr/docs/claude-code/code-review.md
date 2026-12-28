# Claude Code Review : revues de PR, REVIEW.md et /code-review

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-code/code-review · AILmanac (CC BY 4.0) · last verified 2026-12-07

Comment Claude examine vos pull requests : le service géré Code Review vs /code-review en local vs ultrareview, rédiger un REVIEW.md qui réduit les nits et qui est vraiment pris en compte, les commandes de commentaire, bloquer les fusions depuis la CI, et garder des coûts de revue prévisibles.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Choisir la bonne façon d'obtenir une revue de Claude : le service géré Code Review, /code-review en local, ultrareview ou votre propre CI",
  "Rédiger un REVIEW.md qui recalibre la gravité, plafonne les nits et ignore les fichiers générés — et savoir pourquoi il peut être ignoré en silence",
  "Piloter les revues depuis une pull request avec les commandes de commentaire @claude review",
  "Bloquer une fusion sur les constats Important depuis un script, sans confondre « pas de verdict » et « pas de bugs »",
  "Estimer et plafonner le coût des revues automatiques avant de les déployer"
]} />

<VerifyNote lastVerified="2026-12-07" source="https://code.claude.com/docs/en/code-review">
Les faits de cette page proviennent de la documentation officielle de Claude Code : [Code Review](https://code.claude.com/docs/en/code-review), [Personnaliser Code Review](https://code.claude.com/docs/en/code-review-customize), [Lire et demander des revues sur une pull request](https://code.claude.com/docs/en/code-review-pull-requests), [Coûts et utilisation de Code Review](https://code.claude.com/docs/en/code-review-costs), [Revue en local avec /code-review](https://code.claude.com/docs/en/code-review-local) et le [journal des modifications de Claude Code](https://code.claude.com/docs/en/changelog) (v2.1.334, 1er décembre 2026). Les offres, limites et flags changent souvent — revérifiez avant le déploiement.
</VerifyNote>

Les agents écrivent désormais une grande part du code de nombreux dépôts, et le goulot d'étranglement s'est déplacé vers la revue ([pourquoi c'est important](/docs/frontiers/the-verification-bottleneck)). Anthropic propose **deux relecteurs différents** sous presque le même nom, et les confondre est la première source de « mes règles sont ignorées » :

- **Code Review** (le service géré) — examine les pull requests GitHub sur l'infrastructure d'Anthropic et publie des commentaires en ligne. Offres Team et Enterprise ; un Owner l'active.
- **`/code-review`** (la commande slash) — examine votre branche dans votre propre session Claude Code, sur n'importe quelle offre. `/review` en est un alias.

Ils lisent des **fichiers d'instructions différents**, sont facturés différemment et rendent compte différemment. Cette page les met côte à côte — avec ultrareview et votre propre CI — puis approfondit ce que les équipes ratent : `REVIEW.md`.

## Quel relecteur utiliser ?

| Option | Démarre quand | S'exécute sur | Qui peut l'utiliser | Lit |
|---|---|---|---|---|
| **Code Review** (géré) | PR ouverte / poussée (selon le réglage du dépôt) ou un commentaire `@claude review` | Infrastructure d'Anthropic | Organisations Team et Enterprise sur GitHub, une fois activé par un Owner | `CLAUDE.md` + `REVIEW.md` |
| **`/code-review`** | Vous la tapez (ou demandez à Claude de relire) | Votre session Claude Code | Tout le monde, toute offre | `CLAUDE.md` (voir la note REVIEW.md ci-dessous) |
| **Ultrareview** (`/code-review ultra`) | Vous la lancez depuis Claude Code | Un bac à sable cloud | Nécessite une connexion claude.ai | Votre branche vs la branche par défaut |
| **Claude dans votre CI** | Les événements de votre pipeline | Vos propres runners | Quiconque a une clé d'API ou des identifiants cloud | Ce que votre workflow transmet |
| **Votre propre relecteur** | Vous ou Claude invoquez un [sous-agent](/docs/claude-code/subagents) ou une [skill](/docs/claude-code/skills) | Là où tourne Claude Code | Quiconque en écrit un | Ce que vous lui donnez |

Une règle empirique qui découle du tableau : **utilisez `/code-review` avant de pousser, et Code Review après.** La commande locale attrape les bugs quand ils sont peu coûteux à corriger dans votre propre contexte ; le service géré est le portail partagé et cohérent que toute PR traverse.

:::caution[Pas disponible partout]
Le service géré n'est pas disponible pour les organisations avec Zero Data Retention ou la configuration HIPAA, n'est pas couvert par le BAA d'Anthropic, et n'est pas encore disponible avec des clés de chiffrement gérées par le client. Ultrareview n'est pas disponible sur Amazon Bedrock, Agent Platform de Google Cloud ou Microsoft Foundry — là, `/code-review ultra` bascule sur une revue locale. Consultez les notes de disponibilité officielles avant de planifier autour de l'un ou l'autre.
:::

## Comment fonctionne une revue gérée

```mermaid
flowchart LR
    PR["Pull request<br/>opened / pushed / @claude review"] --> F["Find<br/>several agents read the diff<br/>+ surrounding code in parallel"]
    F --> V["Verify<br/>candidate findings checked<br/>against the code"]
    V --> R["Rank<br/>deduplicate + sort<br/>by severity"]
    R --> P["Post<br/>inline comments, summary,<br/>'Claude Code Review' check run"]
    RM["REVIEW.md + CLAUDE.md<br/>(from the base/default branch)"] -.-> F
    RM -.-> V
    RM -.-> R
```

Quatre éléments de ce pipeline déterminent la façon de l'utiliser :

- **Il lit, il n'exécute pas.** Une revue travaille à partir du diff et du code environnant sans rien compiler ni exécuter. Votre suite de tests reste ce qui prouve le comportement — voir [la CI pour le code écrit par des agents](/docs/playbooks/ci-for-agent-written-code).
- **Il ne bloque pas par lui-même.** Le check run se conclut en neutre (ou ignoré), ce que GitHub compte comme réussi pour un check requis. Si vous voulez que les constats bloquent une fusion, c'est à vous de le faire (voir [Bloquer une fusion depuis la CI](#bloquer-une-fusion-depuis-la-ci)) ou via une politique Claude Approvals.
- **Vous ne choisissez pas le modèle.** Code Review choisit les modèles ; vous contrôlez la minutie via le **niveau de revue** — Quick, Standard (par défaut) ou Deep — défini par organisation et surchargeable par dépôt.
- **L'accès est en lecture seule pendant la revue.** Il ne pousse pas de commits ; sur la PR, il publie des commentaires et le check run, et résout ses propres fils précédents.

### Lire les constats

| Marqueur | Gravité | Signification |
|---|---|---|
| 🔴 | Important | Un bug à corriger avant la fusion |
| 🟡 | Nit | Un problème mineur qui mérite d'être corrigé |
| 🟣 | Pre-existing | Un bug déjà présent dans la base de code avant cette PR |

Pour clore un constat, résolvez son fil ou poussez un correctif — la revue suivante résout elle-même son fil précédent quand elle juge le problème corrigé. Si vous n'êtes pas d'accord, **répondez** au commentaire : la revue suivante lit les réponses à ses constats précédents. Quand le même type de faux constat revient, c'est le signal d'ajouter une règle à `REVIEW.md` plutôt que de discuter à chaque PR.

## REVIEW.md : régler ce qui est signalé

Deux fichiers orientent le relecteur géré :

- **`CLAUDE.md`** — vos [instructions de projet](/docs/claude-code/claude-md). Une revue lit le fichier racine ainsi que le `CLAUDE.md` des répertoires parents de chaque fichier modifié, et peut signaler les changements qui les enfreignent.
- **`REVIEW.md`** — des instructions pour les revues uniquement : quoi signaler, à quelle gravité, quoi ignorer. Du Markdown libre à la racine du dépôt. Il change *ce que* la revue trouve et rapporte, pas le format de la revue.

Gardez le contexte général du projet dans `CLAUDE.md` (chaque tâche le lit, y compris `/code-review` en local), et les règles propres à la revue dans `REVIEW.md`.

### Un REVIEW.md de départ

Chaque section ci-dessous répond à un symptôme listé par la documentation officielle : de mauvaises choses marquées Important, trop de nits, des commentaires sur du code généré ou sur ce que la CI vérifie déjà, une règle d'équipe non vérifiée, et des constats qui se révèlent faux.

<PromptCard title="REVIEW.md — modèle de départ pour un service backend (adaptez les chemins)">{`# Review instructions

## What Important means here

Important is reserved for findings that would break behavior, leak data,
or block a rollback: incorrect logic, queries not scoped to the caller's
tenant, PII in logs or error messages, migrations that aren't backward
compatible. Style, naming and refactoring suggestions are Nit at most.

## Cap the nits

Report at most five Nits per review.

## Do not report

- Anything CI already enforces: lint, formatting, type errors, spelling
- Generated code under \`src/gen/\`, any \`*.lock\` file, vendored code
- In \`scripts/\`, only report if near-certain and severe

## Always check

- Every new API route has an integration test
- Log lines never include email addresses, user IDs or request bodies

## Evidence bar

Behavior claims need a file:line citation in the source,
not an inference from a function's name.`}</PromptCard>

### Pourquoi votre REVIEW.md est ignoré

C'est la partie que presque personne ne documente bien, et c'est l'origine de la plupart des rapports « Claude a ignoré mes règles ».

**1. Il est lu depuis la branche de base, jamais depuis la PR.** Code Review lit `REVIEW.md` depuis la branche de base de la pull request ou la branche par défaut — jamais depuis les modifications de la pull request elle-même. Une PR qui *ajoute* `REVIEW.md` n'est pas relue avec lui. Fusionnez d'abord le fichier. (C'est aussi une propriété de sécurité : une PR ne peut pas réécrire les règles selon lesquelles elle est jugée.)

**2. Les règles d'assouplissement exigent une branche protégée.** Abaisser la gravité d'un constat, exclure des chemins ou des classes de problèmes et plafonner les nits ne sont pris en compte que lorsque le fichier racine est lu depuis une branche par défaut **protégée**. Ce qui compte comme protection : sur la branche par défaut, une règle de protection de branche classique ou un ruleset ; sur toute autre branche, un ruleset uniquement. Un ruleset compte s'il restreint les mises à jour, ou exige des pull requests avec au moins une approbation *et* invalide les approbations périmées à chaque nouveau push (ou exige que l'approbation vienne après le dernier push).

| Votre configuration de branches | Copie lue | Fichiers lus |
|---|---|---|
| Branche par défaut protégée ; la PR la cible (ou une branche non protégée) | Branche par défaut | Fichier racine, ses inclusions, la plupart des fichiers de sous-répertoires |
| La PR cible une autre branche protégée par un ruleset | Cette branche de base | Fichier racine, ses inclusions, la plupart des fichiers de sous-répertoires |
| Branche par défaut non protégée, la branche de base n'a aucune protection | Branche par défaut | Fichier racine uniquement |
| Code Review ne peut pas confirmer la protection (p. ex. défaut non protégée + base avec seulement une règle classique) | **Aucune** | **Aucun** |

La dernière ligne est le piège : avec cette configuration, aucun `REVIEW.md` n'est appliqué.

**3. Les inclusions obéissent à des règles strictes.** Vous pouvez répartir les règles en fichiers et les inclure avec une ligne contenant uniquement `@file.md` :

```markdown
# Review instructions

Report at most five Nits per review.

@review-security.md
@review-api.md
@.claude/skills/api-review/SKILL.md
```

- Les fichiers inclus doivent se trouver **à la racine du dépôt**, à côté de `REVIEW.md` — `@docs/rules.md` n'est pas inclus. La seule exception est une skill, écrite `.claude/skills/<dossier>/SKILL.md`.
- Les noms doivent correspondre exactement (casse comprise) et ne pas contenir d'espaces. Un nom qui ne correspond pas reste du texte brut, et le check run ne le signale **pas** comme ignoré.
- Les inclusions ne vont qu'à un niveau : une ligne `@` dans un fichier inclus reste du texte brut.
- Au plus **huit** fichiers inclus ; `REVIEW.md` plus ses inclusions sous **150 000 octets** (un fichier qui dépasserait la limite est ignoré en entier) ; un fichier de skill d'au plus **30 000 octets**.
- Plus de **64** liens Markdown vers des fichiers du dépôt dans `REVIEW.md` et ses inclusions font ignorer à la revue **tout** votre `REVIEW.md` racine (les liens http/https/mailto et les ancres `#` ne comptent pas).
- Les inclusions ne sont développées que sur une branche protégée. Sur une branche par défaut non protégée, la ligne `@` reste du texte.

**4. Une skill incluse n'apporte que son corps.** Code Review ne lit pas son frontmatter, n'exécute pas les commandes injectées avec `!`, laisse `$ARGUMENTS` tel quel, et n'accepte ni exclusions ni plafonds de nits issus du texte d'une skill — placez-les dans `REVIEW.md` ou dans un fichier voisin.

**5. Certains sous-répertoires sont ignorés.** Sur une branche protégée, vous pouvez ajouter un `REVIEW.md` dans un sous-répertoire (par exemple `services/billing/REVIEW.md`) pour ajouter des vérifications aux changements qu'il contient. Mais les fichiers situés dans ou sous des répertoires nommés comme des tests, fixtures, exemples, `generated`, `vendor`, `node_modules` et similaires sont ignorés — placez les règles pour ceux-ci dans le fichier racine. Gardez les fichiers de sous-répertoires qui s'appliquent à une PR sous 150 000 octets au total.

:::tip[Déboguer depuis le check run]
Quand quelque chose dans `REVIEW.md` ne s'est pas appliqué, ouvrez l'onglet **Checks** de la PR → **Claude Code Review**. Le check run signale les lignes d'inclusion ignorées et indique quand des instructions n'ont pas été appliquées — mais, comme noté plus haut, tous les cas silencieux n'y apparaissent pas.
:::

## Piloter les revues depuis la pull request

Publiez-les comme un **nouveau commentaire de PR de premier niveau**, avec la commande seule sur la première ligne (d'autre texte peut suivre). Les commentaires de diff en ligne, les corps de revue et les commentaires modifiés ne comptent pas ; il faut la permission write, maintain ou admin ; les commentaires de bots sont ignorés ; la PR doit être ouverte.

<PromptCard title="Commandes de commentaire">{`@claude review          # one review now
@claude review always   # review now + review every future push on this PR
@claude review stop     # end the push subscription (also: off, pause)`}</PromptCard>

Les brouillons et les PR issues de forks sont ignorés par les revues automatiques — demandez-les par un commentaire. Un `always` ou un `stop` mal orthographié est lu comme un simple `@claude review`. Et dans un dépôt réglé sur **After every push**, `stop` n'arrête pas les revues de push ; convertir la PR en brouillon le fait.

Après un push qui ne change pas les lignes que la PR ajoute et retire (un commit vide, une fusion propre de la base, un rebase propre), Code Review peut conserver le résultat précédent au lieu de relire. Le check run affiche alors **« Code review skipped — no new changes »** ou **« Code review not repeated — earlier findings still open »**. Commentez `@claude review` ou cliquez sur **Re-run** pour forcer une nouvelle revue.

## Bloquer une fusion depuis la CI

Comme le check run est neutre, bloquer une fusion sur les constats Important est votre travail. Le texte de Details du check run se termine par une ligne lisible par machine :

```text
<!-- bughunter-severity: {"nit":1,"normal":2,"pre_existing":0} -->
```

`normal` est le nombre de constats **Important**. Un script de blocage, dans l'ordre prescrit par la documentation :

```bash
# CHECK_RUN_ID = id of the "Claude Code Review" run on the PR head commit:
#   gh api repos/OWNER/REPO/commits/<sha>/check-runs --jq '.check_runs[] | {id, name}'
TITLE=$(gh api repos/OWNER/REPO/check-runs/$CHECK_RUN_ID --jq .output.title)

case "$TITLE" in
  "Code review not repeated"*) echo "Earlier Important findings still open"; exit 1 ;;
  *"no new changes")           echo "No open Important findings";        exit 0 ;;
esac

IMPORTANT=$(gh api repos/OWNER/REPO/check-runs/$CHECK_RUN_ID --jq '
  (.output.text | split("\n") | last
    | scan("^<!-- bughunter-severity: (.*) -->$")[0] | fromjson)?
  // error("no severity line") | .normal') || { echo "No verdict"; exit 1; }

[ "$IMPORTANT" -eq 0 ] || { echo "$IMPORTANT Important finding(s)"; exit 1; }
```

Deux détails font toute la différence :

- **N'analysez que la dernière ligne.** Les lignes au-dessus peuvent contenir des noms de fichiers de la PR — du texte contrôlé par un attaquant si la PR vient d'un contributeur non fiable.
- **Une ligne absente signifie « pas de verdict », pas « zéro constat ».** Traitez-la comme un échec (ou une vérification manuelle), jamais comme une réussite.

Les décomptes incluent les constats des revues précédentes dont les fils sont encore ouverts : résoudre ou corriger les fils est donc ce qui lève le blocage.

## /code-review en local en 60 secondes

<PromptCard title="/code-review — les commandes à retenir">{`/code-review                      # your branch + uncommitted changes
/code-review main...my-feature    # one branch against another
/code-review 1234                 # a pull request by number
/code-review src/auth             # a path
/code-review low                  # fewer, higher-confidence findings
/code-review --fix                # apply findings to the working tree
/code-review --comment 1234       # post findings as inline PR comments
/code-review ultra --fix          # deeper cloud review, then apply fixes`}</PromptCard>

- Dans une session de terminal, elle s'exécute comme un **sous-agent en arrière-plan** avec son propre contexte, et ne remplit donc pas votre conversation.
- **L'effort est persistant :** sans niveau saisi, elle réutilise le dernier niveau tapé (`low` = moins de constats, plus fiables ; `medium`–`max` élargissent la couverture). `ultra` n'utilise ni ne met à jour cette mémoire.
- **`--fix` et le retour arrière :** les modifications `--fix` d'une revue en arrière-plan se font en dehors des [points de contrôle](/docs/claude-code/checkpoints-and-rewind) de votre session, donc `/rewind` ne les annulera pas — utilisez git. Faites un commit avant de la lancer.
- **Empêcher Claude de la lancer de lui-même** tout en la gardant saisissable : définissez `"skillOverrides": { "code-review": "user-invocable-only" }` dans un fichier de réglages.

:::note[REVIEW.md et la commande locale — les sources divergent]
La [page `/code-review`](https://code.claude.com/docs/en/code-review-local) officielle indique que la commande locale suit votre `CLAUDE.md` et **ne lit pas `REVIEW.md`**. Le [journal des modifications de la v2.1.334](https://code.claude.com/docs/en/changelog) (1er décembre 2026) indique qu'elle a « added folder-level REVIEW.md support to `/code-review`: local reviews also follow REVIEW.md files in folders above a committed change ». Tant que la documentation n'a pas rattrapé, placez dans `CLAUDE.md` tout ce que vous voulez voir appliqué par **les deux** relecteurs, et testez le comportement local sur votre version (`claude --version`).
:::

## Garder la facture prévisible

Le service géré n'a **pas de prix forfaitaire par revue** : il est facturé à l'usage de jetons via des crédits d'utilisation, séparément de l'usage inclus dans votre offre, et imputé à l'organisation. Le coût par revue dépend du niveau de revue, de la taille du changement, de la complexité du code environnant et du nombre de problèmes candidats à vérifier. Le nombre de revues est fixé par le réglage **Review runs** de chaque dépôt — et un dépôt nouvellement ajouté démarre sur **After every push**, l'option la plus coûteuse.

<Steps items={[
  {title: "Fixer d'abord une limite de dépense", body: "Sur claude.ai/admin-settings/usage, définissez une limite mensuelle pour le service Claude Code Review. Les revues sont ignorées (avec un commentaire de PR qui en donne la cause) quand cette limite, la limite de l'organisation ou le solde de crédits est épuisé — ou quand ce qu'il reste est inférieur au coût attendu d'une revue."},
  {title: "Piloter sur quelques dépôts représentatifs", body: "Activez Code Review avec Review runs réglé sur « Once after PR creation » ou « Manual (@claude review) » — pas sur le défaut After every push."},
  {title: "Lire la vraie moyenne", body: "Après plusieurs revues, ouvrez Organization settings → Claude Ship, cliquez sur Edit sur chaque ligne de dépôt et lisez le coût moyen par revue."},
  {title: "Faire le calcul", body: "Coût moyen × PR ouvertes par mois. Si vous prévoyez After every push, multipliez encore par le nombre typique de pushes par PR."},
  {title: "Ajuster avant de passer à l'échelle", body: "Utilisez Quick pour les dépôts courants et Deep seulement pour les critiques ; utilisez @claude review always pour inscrire des PR individuelles à haut risque aux revues de push plutôt qu'un dépôt entier."}
]} />

Suivez l'activité sur `claude.ai/analytics/code-review`. Les coûts par dépôt y sont estimés au prix catalogue et ne couvrent que les revues publiées — votre facture Anthropic fait foi.

## Erreurs courantes

- **Ajouter `REVIEW.md` dans la PR même qu'il doit gouverner.** Il est lu depuis la branche de base ; fusionnez-le d'abord.
- **Laisser la branche par défaut non protégée** et s'étonner que les plafonds de nits et les exclusions ne fonctionnent pas.
- **Mettre `@docs/review-rules.md` dans `REVIEW.md`.** Seuls les fichiers à la racine (et `.claude/skills/<dossier>/SKILL.md`) sont inclus.
- **Prendre un check vert pour « pas de bugs ».** Le check est neutre par conception ; une revue sans constat ne signifie pas que le code est correct ou sûr.
- **Déployer sur After every push** sans pilote ni limite de dépense.
- **Lancer `/code-review --fix` sur du travail non commité** en s'attendant à ce que `/rewind` l'annule.

<Quiz questions={[
  {q: "Votre PR ajoute un REVIEW.md qui plafonne les nits à trois. La même PR reçoit 11 nits. Pourquoi ?", options: ["REVIEW.md ne prend en charge que des plafonds de cinq ou plus", "Code Review lit REVIEW.md depuis la branche de base ou par défaut, jamais depuis les modifications de la PR elle-même", "Les plafonds de nits doivent aller dans CLAUDE.md", "Le niveau de revue était réglé sur Deep"], answer: 1, explain: "REVIEW.md est lu depuis la branche de base/par défaut. Fusionnez-le d'abord — et protégez cette branche, car les plafonds de nits ne sont pris en compte que depuis une branche protégée."},
  {q: "Votre script de blocage CI ne trouve aucune ligne bughunter-severity dans le check run. Que doit-il faire ?", options: ["Réussir — pas de ligne signifie zéro constat", "La traiter comme une absence de verdict et échouer ou demander une vérification manuelle", "Ré-analyser tout le texte de Details pour le mot Important", "Approuver la PR automatiquement"], answer: 1, explain: "La documentation dit qu'une ligne absente est une absence de verdict, pas zéro constat. Et seule la dernière ligne doit être analysée, car les lignes au-dessus peuvent contenir des noms de fichiers de la PR."},
  {q: "Vous voulez que chaque PR soit relue par Claude, sur l'offre Pro, sans configuration d'administrateur. Quelle option convient ?", options: ["Le service géré Code Review", "/code-review en local, lancé avant de pousser", "Code Review avec Review runs réglé sur Manual", "Il n'y a pas d'option sur Pro"], answer: 1, explain: "Le service géré est destiné aux organisations Team et Enterprise et nécessite qu'un Owner l'active. /code-review fonctionne sur toute offre, dans votre propre session Claude Code."}
]} />

<Callout type="takeaways" items={[
  "Deux relecteurs, deux fichiers de règles : le service géré lit CLAUDE.md + REVIEW.md ; /code-review en local est documenté comme lisant CLAUDE.md — placez-y les règles partagées",
  "REVIEW.md vient de la branche de base et ses règles d'assouplissement exigent une protection de branche — fusionnez-le, puis protégez la branche",
  "Le check run ne bloque jamais de lui-même : bloquez les fusions sur le compte « normal » de la dernière ligne, et traitez une ligne absente comme une absence de verdict",
  "Pilotez avec une limite de dépense et « Once after PR creation » avant de passer à l'échelle — les nouveaux dépôts démarrent sur After every push"
]} />

## Suite

- [La CI pour le code écrit par des agents](/docs/playbooks/ci-for-agent-written-code) — les tests et vérifications qu'un relecteur qui ne fait que lire le code ne peut pas remplacer
- [Open Code Review : le relecteur IA hybride](/docs/models/open-code-review-hybrid-ai-reviewer) — un relecteur inter-modèles qui ne partage pas le contexte de l'auteur
- [CLAUDE.md](/docs/claude-code/claude-md) — rédigez les règles de projet que les deux relecteurs suivent

# Personnalisation de la statusline

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-code/statusline · AILmanac (CC BY 4.0) · last verified 2026-10-26

La statusline est un script shell qui reçoit toute la session en JSON sur stdin — modèle, fenêtre de contexte, coût, limites de débit, état de la PR et santé du cache de prompt. Quels champs méritent vraiment leur place, les déclencheurs de mise à jour, et trois recettes dont une ligne de santé du cache qui révèle la fuite de coût la plus discrète des longues sessions.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Comprendre le contrat : Claude Code envoie toute la session en JSON à un script par un pipe et affiche ce que le script imprime",
  "La configurer dans les deux sens — demander à /statusline en langage naturel, ou écrire vous-même le bloc statusLine",
  "Choisir la poignée de champs qui méritent vraiment leur place, parmi la soixantaine disponibles",
  "Connaître les huit événements qui relancent votre script, le debounce de 300 ms, et quand vous avez besoin de refreshInterval",
  "Construire trois recettes : une barre de contexte, une ligne PR et limites de débit, et un indicateur de santé du cache de prompt",
  "Éviter les quatre pièges : tput cols ne fonctionne pas, champs null avant le premier appel d'API, annulation en cours d'exécution, et perte des indications clavier",
]} />

<VerifyNote lastVerified="2026-10-26" source="https://code.claude.com/docs/en/statusline">
Vérifié par rapport à la page officielle [Personnaliser votre barre d'état](https://code.claude.com/docs/en/statusline). Plusieurs champs ont des versions minimales : `prompt_cache` et `rate_limits.spend_limit` exigent Claude Code v2.1.251+, `last_miss_cause` et `miss_causes` exigent v2.1.260+, et `pr.kind` avec les données de merge request GitLab exige v2.1.234+. Le schéma d'entrée s'enrichit d'une version à l'autre — consultez le tableau officiel des champs avant de dépendre d'une clé.
</VerifyNote>

La **statusline** est une bande en bas de Claude Code qui exécute **n'importe quel script shell que vous configurez**. Claude Code lui envoie par un pipe tout l'état de la session en JSON sur stdin ; votre script imprime quelque chose ; Claude Code l'affiche. Elle s'exécute localement et ne consomme aucun jeton d'API.

Ce contrat, c'est toute la fonctionnalité. Tout ce qui suit porte sur ce qu'il y a *dans* le JSON et sur le moment où le script s'exécute.

Elle s'affiche sur sa propre ligne **au-dessus** des badges de pied de page intégrés plutôt que de les remplacer — mais en configurer une fait que Claude Code n'affiche plus la plupart des indications clavier du pied de page, dont `esc to interrupt`, le repli `? for shortcuts` et l'indication de dictée `hold space to speak`. À savoir avant de confier cette configuration à un coéquipier qui s'appuie sur elles.

## La mettre en place

Deux voies. La rapide consiste à décrire ce que vous voulez :

<PromptCard title="Laissez Claude Code écrire le script pour vous">{`/statusline show model name and context percentage with a progress bar`}</PromptCard>

Il génère un script dans `~/.claude/`, met à jour vos réglages et demande la permission pour les modifications de fichiers. Lancer `/statusline delete` (ou `clear`, ou « remove it ») la retire.

La voie manuelle est un bloc `statusLine` dans `~/.claude/settings.json` ou dans les [réglages du projet](/docs/claude-code/settings) :

```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh",
    "padding": 2,
    "refreshInterval": 10
  }
}
```

Quatre champs, dont trois facultatifs :

| Champ | Signification |
| :--- | :--- |
| `type` | `"command"` |
| `command` | Un chemin de script **ou une commande shell en ligne** — elle s'exécute dans un shell, donc une ligne unique convient |
| `padding` | Espacement horizontal supplémentaire en caractères, `0` par défaut. Indentation relative, pas distance absolue au bord du terminal |
| `refreshInterval` | Relancer toutes les N secondes **en plus** des déclencheurs d'événements. Minimum `1`. Laissez non défini pour n'exécuter que sur événements |
| `hideVimModeIndicator` | Mettez `true` quand votre script affiche lui-même `vim.mode`, pour que le mode ne s'affiche pas deux fois |

Comme `command` s'exécute dans un shell, la plus petite statusline utile possible n'a besoin d'aucun fichier de script — juste `jq` :

```json
{
  "statusLine": {
    "type": "command",
    "command": "jq -r '\"[\\(.model.display_name)] \\(.context_window.used_percentage // 0)% context\"'"
  }
}
```

## Ce que contient le JSON

L'entrée est volumineuse — modèle, espace de travail, coût, fenêtre de contexte, limites de débit, état de la PR, worktree, mode vim, cache de prompt. La tentation est de tout afficher. Résistez : une statusline que vous cessez de lire est pire que pas de statusline.

Voici les champs qui méritent leur place pour la plupart des gens, regroupés selon la surprise qu'ils évitent :

| Champ | Évite |
| :--- | :--- |
| `model.display_name` | De brûler Opus sur une tâche triviale |
| `context_window.used_percentage` | De manquer de contexte en pleine tâche — votre signal pour [`/compact`](/docs/claude-code/context-management) |
| `workspace.current_dir`, `workspace.git_worktree` | De modifier la mauvaise copie quand plusieurs [worktrees](/docs/claude-code/worktrees) sont ouverts |
| `rate_limits.five_hour.used_percentage` | De se heurter à un mur sans avertissement |
| `cost.total_cost_usd` | Qu'une session devienne discrètement coûteuse (estimation côté client au prix catalogue — pas votre facture) |
| `effort.level`, `fast_mode` | D'oublier que vous avez laissé l'effort à `max` |
| `pr.number`, `pr.review_state` | De basculer vers un navigateur pour vérifier si la revue est arrivée |
| `prompt_cache.hit_ratio`, `prompt_cache.warm` | La fuite de coût la plus discrète qui soit — voir [la troisième recette](#recette-3--santé-du-cache-la-fuite-que-vous-ne-voyez-pas) |

Trois remarques structurelles sur le schéma qui font gagner un vrai temps de débogage :

- **`cwd` et `workspace.current_dir` contiennent la même valeur.** Préférez `workspace.current_dir`, par cohérence avec `workspace.project_dir` — qui est l'endroit où Claude Code a été *lancé*, et peut différer une fois le répertoire de travail changé en cours de session.
- **`workspace.git_worktree` et `worktree.*` ne sont pas la même chose.** `workspace.git_worktree` est renseigné pour *tout* worktree lié créé avec `git worktree add`, et absent dans l'arbre principal. L'objet `worktree.*` n'existe que pendant une **session worktree** de Claude Code.
- **`used_percentage` ne compte que l'entrée.** Il est calculé à partir de `input_tokens + cache_creation_input_tokens + cache_read_input_tokens` et exclut les jetons de sortie. Si vous calculez vous-même un pourcentage à partir de `current_usage`, utilisez la même formule d'entrée seule, sinon votre nombre ne correspondra pas à celui de Claude Code.

<Flashcards cards={[
  {front: "model.display_name", back: "Nom lisible du modèle, p. ex. \"Opus\". model.id contient l'identifiant brut."},
  {front: "workspace.current_dir vs workspace.project_dir", back: "current_dir est l'endroit où vous êtes maintenant ; project_dir est l'endroit où Claude Code a été lancé. Ils divergent quand le répertoire de travail change en cours de session. cwd duplique current_dir."},
  {front: "workspace.git_worktree vs worktree.name", back: "git_worktree est renseigné pour tout worktree git lié et absent dans l'arbre principal. worktree.* n'existe que pendant une session worktree de Claude Code."},
  {front: "context_window.used_percentage", back: "Pourcentage précalculé de la fenêtre utilisée, à partir des jetons d'ENTRÉE seulement (entrée fraîche + écritures de cache + lectures de cache). Exclut les jetons de sortie."},
  {front: "context_window.current_usage", back: "Les mêmes jetons détaillés : input_tokens, output_tokens, cache_creation_input_tokens, cache_read_input_tokens. null avant le premier appel d'API, et de nouveau juste après /compact jusqu'au prochain appel."},
  {front: "cost.total_cost_usd", back: "Estimation côté client au prix catalogue, pas un montant facturé. Repasse à 0 $ quand /clear démarre une nouvelle session."},
  {front: "rate_limits.five_hour / .seven_day", back: "used_percentage (0–100) et resets_at (secondes d'époque Unix) pour chaque fenêtre. Atteindre resets_at est en soi un déclencheur de mise à jour."},
  {front: "prompt_cache.warm", back: "Indique si le préfixe en cache est encore dans son TTL. false quand la dernière réponse n'a signalé aucun jeton de cache — même si caching_observed est true."},
  {front: "prompt_cache.hit_ratio", back: "Jetons lus dans le cache sur l'ensemble des jetons d'entrée de la session, de 0 à 1. Le dénominateur compte lectures de cache, écritures de cache et entrée non mise en cache. null tant que tout est à zéro."},
  {front: "prompt_cache.last_miss_cause.causes", back: "Pourquoi le dernier échec de cache s'est produit : tools_changed, system_prompt_changed, ttl_expired_5m, likely_server_side. null jusqu'au premier échec. Exige v2.1.260+."},
  {front: "pr.review_state", back: "approved, pending, changes_requested ou draft pour la PR ouverte de la branche courante. Peut être absent même quand pr est présent."},
  {front: "exceeds_200k_tokens", back: "Un seuil FIXE de 200k sur le total de jetons de la dernière réponse — pas relatif à votre context_window_size réelle."},
]} />

## Quand votre script s'exécute

Une fois au démarrage de la session, y compris à la reprise. Ensuite, à chacun de ces moments :

<Steps items={[
  {title: "Un nouveau message de l'assistant arrive", body: "Le cas courant, et la raison pour laquelle un pourcentage de contexte reste à peu près à jour sans aucun minuteur."},
  {title: "Un changement d'état de votre fait", body: "Fin de /compact, changement du mode de permission, bascule du mode vim, ou modification de la commande dans vos réglages statusLine."},
  {title: "Une échéance dans les données reçues en dernier", body: "Une fenêtre de limite de débit qui atteint son resets_at, ou un cache de prompt chaud qui atteint son expires_at. Claude Code lit ces horodatages dans le JSON qu'il vous a déjà donné et planifie une réexécution."},
  {title: "Un minuteur refreshInterval, si vous en avez défini un", body: "Le seul déclencheur qui se produit quand il ne se passe rien — c'est exactement le moment où vous en avez besoin."},
]} />

Trois comportements découlent de cette liste :

- **Les mises à jour sont regroupées avec un debounce de 300 ms**, de sorte que des changements rapides se fondent en une seule exécution. Modifier la `command` elle-même saute le debounce et s'exécute immédiatement.
- **Un nouveau déclencheur annule un script en cours d'exécution.** Gardez-le rapide. Une statusline qui appelle un appel réseau lent sera régulièrement tuée avant d'imprimer.
- **Les déclencheurs d'événements se taisent quand la session principale est inactive** — le cas classique étant un coordinateur qui attend des [sous-agents](/docs/claude-code/subagents) en arrière-plan qui modifient l'état git sous vos pieds. C'est, avec une horloge ou tout segment d'origine externe, à quoi sert `refreshInterval`.

Votre script peut imprimer plus d'une ligne simple : **chaque `echo` est une ligne**, les codes d'échappement ANSI donnent de la couleur (`\033[32m` vert, `\033[0m` réinitialisation), et les séquences OSC 8 rendent le texte cliquable dans iTerm2, Kitty ou WezTerm.

## Trois recettes

### Recette 1 : la barre de contexte

La ligne la plus précieuse, et celle qui vaut d'être là même si vous n'ajoutez rien d'autre. Notez les valeurs de repli `// 0` — `current_usage` est `null` avant le premier appel d'API et de nouveau juste après `/compact`, si bien qu'une expression `jq` non protégée imprime `null` précisément aux moments où vous avez le plus de chances de regarder.

```bash
#!/usr/bin/env bash
input=$(cat)

model=$(echo "$input" | jq -r '.model.display_name // "claude"')
dir=$(echo "$input" | jq -r '.workspace.current_dir // "."')
pct=$(echo "$input" | jq -r '.context_window.used_percentage // 0' | cut -d. -f1)

# 20-cell bar: fill proportional to pct
filled=$(( pct / 5 ))
bar=""
for ((i = 0; i < 20; i++)); do
  if (( i < filled )); then bar+="▓"; else bar+="░"; fi
done

# green under 60%, yellow under 85%, red above
if   (( pct < 60 )); then color="\033[32m"
elif (( pct < 85 )); then color="\033[33m"
else                      color="\033[31m"
fi

printf "%s · %s · ${color}%s %s%%\033[0m" "$model" "$(basename "$dir")" "$bar" "$pct"
```

### Recette 2 : branche, état de la PR et marge sur vos limites de débit

`pr.*` reflète le badge PR du pied de page — et dans un dépôt GitLab il est rempli à partir de la **merge request** ouverte de la branche, avec `pr.kind` à `mr` et `pr.number` valant le numéro de la MR. Les champs de limites de débit sont ceux que l'on regrette de ne pas avoir eus après coup.

```bash
#!/usr/bin/env bash
input=$(cat)

branch=$(git branch --show-current 2>/dev/null)
wt=$(echo "$input" | jq -r '.workspace.git_worktree // empty')
pr=$(echo "$input" | jq -r '.pr.number // empty')
state=$(echo "$input" | jq -r '.pr.review_state // empty')
limit=$(echo "$input" | jq -r '.rate_limits.five_hour.used_percentage // empty')

line="${branch:-no-git}"
[ -n "$wt" ]    && line+=" ⎇ $wt"
[ -n "$pr" ]    && line+=" · #$pr${state:+ ($state)}"
[ -n "$limit" ] && line+=" · 5h ${limit%.*}%"

printf "%s" "$line"
```

### Recette 3 : santé du cache, la fuite que vous ne voyez pas

C'est la recette que personne n'écrit, et celle qui rapporte le plus dans les longues sessions agentiques. Le [cache de prompt](/docs/api/prompt-caching) est ce qui rend abordable une session de 100 tours — et un seul octet changeant près du haut de votre prompt le détruit en silence, en retraitant tout le préfixe à chaque tour au prix fort. Rien dans l'interface par défaut ne vous dit que cela se produit.

`prompt_cache` le fait. Deux champs portent l'essentiel du signal — `warm` (le préfixe est-il encore dans son TTL) et `hit_ratio` (lectures de cache sur l'ensemble des jetons d'entrée, de 0 à 1) — et `last_miss_cause.causes` nomme le coupable : `tools_changed`, `system_prompt_changed`, `ttl_expired_5m` ou `likely_server_side`.

```bash
#!/usr/bin/env bash
input=$(cat)

warm=$(echo "$input" | jq -r '.prompt_cache.warm // empty')
ratio=$(echo "$input" | jq -r '.prompt_cache.hit_ratio // empty')
cause=$(echo "$input" | jq -r '.prompt_cache.last_miss_cause.causes[0] // empty')
misses=$(echo "$input" | jq -r '.prompt_cache.misses // 0')

# prompt_cache is absent until the main conversation's first API response
[ -z "$warm" ] && { printf "cache: —"; exit 0; }

pct=$(awk "BEGIN{printf \"%d\", ${ratio:-0} * 100}")
if [ "$warm" = "true" ]; then icon="\033[32m●\033[0m"; else icon="\033[31m○\033[0m"; fi

printf "cache: ${icon} %s%% hit" "$pct"
(( misses > 0 )) && printf " · %s miss%s%s" "$misses" "$([ "$misses" -eq 1 ] || echo es)" "${cause:+ ($cause)}"
```

Une cause `system_prompt_changed` qui apparaît à chaque tour signifie que quelque chose dans le préfixe de votre prompt n'est pas déterministe — un horodatage dans un [`CLAUDE.md`](/docs/claude-code/claude-md), un hook qui injecte une sortie changeante. `tools_changed` à chaque tour signifie généralement qu'un [serveur MCP](/docs/claude-code/mcp-token-cost) enregistre ses outils de façon incohérente. Les deux sont corrigeables dès qu'on peut les voir. Claude Code affiche les mêmes statistiques sur la ligne `Prompt cache (main)` de `/usage` si vous préférez vérifier à la demande.

Notez que ces statistiques ne couvrent que la **conversation principale** — les requêtes des sous-agents ne sont pas comptées.

## Quatre pièges

1. **`tput cols` ne fonctionne pas.** Claude Code capture la sortie de votre script au lieu de la relier au terminal, si bien que `tput cols` et la détection de largeur au niveau du langage ne peuvent pas voir la taille du terminal. Lisez plutôt les variables d'environnement `COLUMNS` et `LINES` — Claude Code définit les deux aux dimensions courantes avant chaque exécution.
2. **Protégez chaque champ.** `current_usage` est `null` avant le premier appel d'API et de nouveau juste après `/compact` ; `prompt_cache` et `rate_limits.spend_limit` sont absents jusqu'à la première réponse d'API ; `pr.review_state` peut être absent même quand `pr` est présent ; `effort.level` est absent sur les modèles sans ce paramètre. Utilisez `// empty` ou `// 0` partout.
3. **Les scripts lents sont annulés, pas mis en file.** Un nouveau déclencheur tue l'exécution en cours. Si vous voulez des données externes, mettez-les en cache dans un fichier depuis un processus séparé et faites lire ce fichier à la statusline.
4. **Les montants en dollars de la limite de dépense sont en retard.** Derrière une passerelle Claude apps, `used_percentage` arrive avec chaque réponse, mais `used_usd`, `limit_usd` et `period` sont récupérés séparément environ toutes les cinq minutes — ils peuvent donc brièvement différer du pourcentage. Traitez-les comme facultatifs même quand `spend_limit` est présent.

## Vous ne voulez pas écrire de script ?

Des outils communautaires comme `ccstatusline` fournissent des statuslines prêtes à l'emploi et configurables que vous pouvez simplement installer. C'est un point de départ raisonnable — et comme tout script tiers qui s'exécute à chaque message de l'assistant avec vos privilèges, lisez-le avant de lui faire confiance. Voir [Examiner le code tiers](/docs/security/reviewing-third-party-code).

<Quiz title="Vérifiez votre compréhension" questions={[
  {q: "Votre statusline affiche une horloge et un indicateur git « dirty ». Pendant qu'une session coordinatrice attend des sous-agents en arrière-plan, les deux se figent. Pourquoi, et qu'est-ce qui corrige cela ?", options: ["Le script a planté ; ajoutez une gestion d'erreurs", "Les déclencheurs d'événements se taisent quand la session principale est inactive — définissez refreshInterval pour relancer sur un minuteur fixe", "Claude Code met en cache la sortie de la statusline pendant cinq minutes"], answer: 1, explain: "La statusline est pilotée par les événements : nouveaux messages de l'assistant, /compact, changements de mode et échéances de données. Une session principale inactive n'en produit aucun, même pendant que des sous-agents modifient l'état git. refreshInterval (minimum 1 seconde) ajoute un minuteur en plus des événements."},
  {q: "Juste après /compact, votre pourcentage de contexte affiche \"null\". Que s'est-il passé ?", options: ["used_percentage est indisponible pendant le compactage", "current_usage vaut null après /compact jusqu'au prochain appel d'API — une expression jq non protégée imprime null", "Le script a été annulé en cours d'exécution"], answer: 1, explain: "current_usage vaut null avant le premier appel d'API d'une session et de nouveau immédiatement après /compact jusqu'à ce que le prochain appel le repeuple. Utilisez toujours une valeur de repli comme // 0. Il en va de même pour prompt_cache et rate_limits.spend_limit, absents jusqu'à la première réponse d'API."},
  {q: "Vous voulez que votre statusline se tronque proprement sur un terminal étroit, et appelez donc tput cols. Il ne renvoie rien d'utile. Pourquoi ?", options: ["tput n'est pas installé dans le shell de la statusline", "Claude Code capture la sortie du script au lieu de la relier au terminal, donc la détection de largeur échoue — lisez plutôt la variable d'environnement COLUMNS", "La statusline s'affiche toujours à largeur fixe"], answer: 1, explain: "Comme la sortie est capturée, le script n'a aucun terminal à interroger. Claude Code définit COLUMNS et LINES aux dimensions courantes avant d'exécuter votre script ; lisez-les."},
  {q: "prompt_cache.last_miss_cause.causes signale system_prompt_changed presque à chaque tour. Que cela vous dit-il ?", options: ["Rien d'exploitable — les échecs de cache sont normaux", "Quelque chose dans le préfixe de votre prompt n'est pas déterministe (un horodatage dans CLAUDE.md, un hook qui injecte une sortie changeante), si bien que le préfixe en cache est invalidé à chaque tour et retraité au prix fort", "Votre TTL de cache est réglé sur 5m au lieu d'1h"], answer: 1, explain: "Un préfixe changeant détruit le cache de prompt à chaque tour, ce qui est l'une des fuites de coût les plus discrètes des longues sessions. system_prompt_changed pointe vers le préfixe ; tools_changed pointe généralement vers un serveur MCP qui enregistre ses outils de façon incohérente."},
  {q: "Vous calculez vous-même le pourcentage de contexte à partir de current_usage et obtenez un nombre différent de used_percentage. Raison la plus probable ?", options: ["used_percentage est arrondi", "Vous avez inclus output_tokens — used_percentage ne compte que l'entrée : input_tokens + cache_creation_input_tokens + cache_read_input_tokens", "Vous avez utilisé la mauvaise context_window_size"], answer: 1, explain: "used_percentage est calculé à partir des jetons d'entrée seulement et exclut les jetons de sortie. Reprenez cette formule, sinon votre nombre ne concordera pas avec celui de Claude Code."},
]} />

<Callout type="takeaways" items={[
  "La statusline n'est qu'un script : Claude Code envoie toute la session en JSON sur stdin par un pipe et affiche ce que le script imprime sur stdout. Elle s'exécute localement et ne coûte aucun jeton.",
  "/statusline avec une description en langage naturel écrit le script et branche les réglages pour vous. La forme manuelle est un bloc statusLine avec type, command, et les champs facultatifs padding, refreshInterval et hideVimModeIndicator.",
  "Sur la soixantaine de champs, une poignée mérite sa place : model.display_name, context_window.used_percentage, le répertoire ou le worktree, rate_limits.five_hour.used_percentage et — dans les longues sessions — prompt_cache.",
  "Pilotée par les événements avec un debounce de 300 ms. Une session principale inactive ne déclenche aucun événement : les segments temporels ou d'origine externe ont donc besoin de refreshInterval. Un nouveau déclencheur ANNULE un script en cours, donc gardez-le rapide.",
  "Protégez chaque champ avec // empty ou // 0 : current_usage vaut null avant le premier appel d'API et juste après /compact, et prompt_cache et spend_limit sont absents jusqu'à la première réponse d'API.",
  "used_percentage ne compte que l'entrée (entrée fraîche + écritures de cache + lectures de cache). Reprenez cette formule si vous le calculez vous-même.",
  "tput cols ne peut pas voir le terminal depuis le script — lisez COLUMNS et LINES, que Claude Code définit avant chaque exécution.",
  "Un segment prompt_cache est l'ajout inhabituel le plus rentable : warm plus hit_ratio disent si votre préfixe est mis en cache, et last_miss_cause.causes nomme ce qui l'a cassé.",
]} />

## Suite

- [Gestion du contexte](/docs/claude-code/context-management) — ce que signifie réellement le pourcentage que vous venez d'afficher, et comment agir dessus
- [Prompt caching](/docs/api/prompt-caching) — pourquoi `hit_ratio` vaut la peine d'être surveillé, et ce qui détruit un préfixe en cache
- [settings.json](/docs/claude-code/settings) — où vit le bloc `statusLine`, et quel niveau l'emporte
- [Git Worktrees](/docs/claude-code/worktrees) — la fonctionnalité que décrivent `workspace.git_worktree` et `worktree.*`

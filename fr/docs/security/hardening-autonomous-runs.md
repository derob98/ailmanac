# Renforcer les exécutions autonomes

> Source: https://derob98.github.io/ailmanac/fr/docs/security/hardening-autonomous-runs · AILmanac (CC BY 4.0)

Verrouillez les exécutions headless/CI pour qu'un agent ne puisse pas toucher aux secrets ni à la production.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Les trois risques propres à une exécution sans personne pour surveiller",
  "Une checklist de durcissement en huit points, dans l'ordre où l'appliquer",
  "Quelle primitive de permission retire réellement une capacité — et laquelle ne fait que la pré-approuver",
  "Pourquoi un token à moindre privilège compte plus qu'un prompt soigné",
  "Comment plafonner une boucle qui s'emballe avec un budget imposé par la plateforme plutôt qu'une consigne pleine d'espoir",
  "Pourquoi les fichiers d'instructions persistants doivent être comparés (diff) vers un endroit où l'agent ne peut pas écrire"
]} />

Exécuter Claude en mode [headless](/docs/claude-code/headless-and-agent-sdk) ou sur une [planification](/docs/claude-code/background-tasks) — en CI, dans une tâche cron, dans un hook de pre-commit — supprime l'humain qui repérerait normalement une mauvaise action. C'est précisément cette commodité qui impose à ces exécutions les garde-fous les plus stricts.

## Les risques propres aux exécutions sans surveillance

- **Personne pour dire « non »** à un appel d'outil risqué sur le moment.
- **Des identifiants ambiants.** La CI dispose souvent de tokens puissants (déploiement, registre de paquets, cloud). Un agent qui s'y exécute les hérite.
- **Des entrées non fiables.** Une exécution déclenchée par une PR ou une issue peut traiter du contenu écrit par un attaquant ([injection](/docs/security/prompt-injection)).

<Callout type="warning">
Le mode de défaillance à prévenir n'est pas un modèle malveillant. C'est un modèle ordinaire, détenant un token qu'on n'aurait jamais dû lui donner, qui agit sur un texte écrit par un attaquant. Chacun des points ci-dessous retire l'un de ces trois ingrédients.
</Callout>

## Une checklist de durcissement

<Steps items={[
  {title: "Refuser explicitement les secrets", body: <>Bloquez la lecture de <code>.env</code>, des fichiers de clés et des chemins d'identifiants via des <a href="/docs/claude-code/permissions">règles de refus (deny) de permissions</a>. Ne comptez pas sur le modèle pour les éviter. Les règles deny sont la <em>seule</em> primitive qui retire une capacité — voyez <a href="/docs/claude-code/agent-sdk-permissions">l'ordre d'évaluation en six étapes</a> pour comprendre pourquoi une liste d'autorisation ne peut pas faire ce travail.</>},
  {title: "Ne jamais utiliser le mode bypass/yolo sur une machine avec de vrais accès", body: <>Réservez « ignorer toutes les invites » aux bacs à sable jetables. Et sachez ce qu'il ne contourne <em>pas</em> : les règles deny, les règles ask et les hooks <code>PreToolUse</code> s'exécutent tous en amont du mode.</>},
  {title: "Limiter le périmètre du token", body: <>Donnez à l'exécution un token à moindre privilège (en lecture seule si possible), pas vos identifiants à accès complet. C'est le point à plus fort effet de levier de la liste, car c'est celui qu'une instruction injectée ne peut pas contourner à force d'arguments.</>},
  {title: "Isoler en bac à sable et rester éphémère", body: <>Exécutez dans un conteneur détruit ensuite ; aucun accès persistant à la production. Associez-le au <a href="/docs/claude-code/sandbox-credential-masking">masquage des identifiants</a> pour qu'une valeur divulguée soit inutilisable hors de l'exécution.</>},
  {title: "Autoriser par liste les commandes et les domaines", body: <>Autorisez vos commandes de test/lint/build ; refusez celles qui touchent au réseau ou qui sont destructrices. Restreignez les règles — <code>Bash(npm test *)</code>, pas un simple <code>Bash</code>.</>},
  {title: "Plafonner", body: <>Itérations maximales, budget de temps, budget de tokens/coût — pour qu'une boucle ou un agent manipulé ne puisse pas s'emballer. Sur la boucle hébergée par Anthropic, utilisez les <a href="/docs/api/managed-agents-session-budgets">budgets de session de Managed Agents</a> pour un plafond en USD strict, imposé par la plateforme, qui met la session en pause avec <code>stop_reason: "budget_reached"</code>.</>},
  {title: "Rendre les sorties vérifiables, pas appliquées automatiquement", body: <>Préférez « ouvrir une PR / publier un commentaire » à « pousser sur main ». Un humain fusionne. Cela transforme chaque défaillance d'un incident en un diff rejeté.</>},
  {title: "Comparer (diff) les fichiers de mémoire persistante d'une session à l'autre", body: <><code>CLAUDE.md</code>, <code>.cursorrules</code>, <code>SOUL.md</code>, <code>MEMORY.md</code>, fichiers de skills d'agent — tout ce qui est injecté automatiquement comme instructions — doit être comparé et journalisé dans un endroit où l'agent ne peut pas écrire. Voyez <a href="/docs/security/mind-viruses-agent-to-agent-propagation">Mind Viruses</a> pour le mécanisme de propagation mesuré contre lequel cela protège.</>}
]} />

```mermaid
flowchart LR
  T[Trigger: PR / cron] --> S[Sandboxed runner]
  S --> P[Least-privilege token]
  S --> D[Deny secrets + destructive cmds]
  S --> O[Output = PR/comment, human merges]
```

## Deny retire, allow ne fait que pré-approuver

L'erreur la plus courante dans une exécution durcie est de prendre le mauvais levier. Une liste d'autorisation ressemble à un verrou et n'en est pas un : tout ce que vous laissez en dehors reste disponible pour l'agent et retombe simplement sur le mode de permission de la session.

<PromptCard title="Retire la capacité — l'outil disparaît de la requête">{`claude -p "run the test suite" \\
  --disallowedTools "Bash(curl *)" "Read(//.ssh/**)" "Edit(//etc/**)"`}</PromptCard>

<PromptCard title="Rend une liste de pré-approbation exacte — tout le reste est refusé, pas demandé">{`claude -p "run the test suite" \\
  --permission-mode dontAsk \\
  --allowedTools "Bash(npm test)" "Read"`}</PromptCard>

La seconde forme est celle qu'il vous faut en CI : `dontAsk` transforme chaque invite potentielle en refus, si bien qu'une exécution qui rencontre un imprévu échoue bruyamment au lieu de se bloquer ou de retomber silencieusement sur une valeur par défaut permissive.

## Un contrôle à chaque appel

Les règles allow et deny correspondent à des motifs. Quand il vous faut un contrôle qui inspecte le *contenu* d'un appel — une chaîne ressemblant à un secret dans un argument, un nom d'hôte inattendu — placez-le dans un [hook](/docs/claude-code/hooks) `PreToolUse`. Les hooks s'exécutent avant toute autre étape de permission, et un refus de hook tient même en mode bypass.

<PromptCard title="Refuser tout appel d'outil qui transporte du matériel secret">{`# .claude/settings.json -> hooks.PreToolUse
# Exit code 2 blocks the call and tells Claude why.
jq -e '.tool_input | tostring | test("AKIA|BEGIN PRIVATE KEY|ghp_")' >/dev/null \\
  && { echo "secret material in tool input" >&2; exit 2; } || exit 0`}</PromptCard>

## Exemple : un relecteur CI sûr

Un bot de revue de PR doit : récupérer le code en lecture seule, n'avoir **aucun** accès au déploiement ni aux secrets, s'exécuter dans un conteneur et **commenter** ses constats — sans jamais modifier les branches protégées. Voir le [pas-à-pas de revue de PR](/docs/walkthroughs/pr-review-action).

<Quiz questions={[
  {
    q: "Votre exécution CI utilise bypassPermissions dans un conteneur. Lequel de ces éléments bloque encore un appel d'outil ?",
    options: [
      "Une entrée allowedTools que vous avez oublié d'ajouter",
      "Une règle deny, une règle ask ou un hook PreToolUse",
      "Rien — bypass veut dire bypass",
      "Le jugement du modèle lui-même"
    ],
    answer: 1,
    explain: "Les règles deny, les règles ask et les hooks sont tous évalués avant le mode de permission : ils survivent donc à bypassPermissions. allowedTools se place après le mode et ne peut rien restreindre."
  },
  {
    q: "Quelle mesure unique limite le plus les dégâts d'une injection de prompt réussie dans une exécution CI ?",
    options: [
      "Un prompt système plus long et plus ferme demandant à l'agent d'ignorer les instructions du texte de la PR",
      "Un token à moindre privilège, limité à ce dont le job a réellement besoin",
      "Demander à l'agent de résumer l'entrée non fiable avant d'agir dessus",
      "Relever le plafond d'itérations pour lui laisser de la marge pour se corriger"
    ],
    answer: 1,
    explain: "Les défenses au niveau du prompt peuvent être contournées par des arguments ; un token qui ne peut pas déployer ne peut pas déployer. Limitez l'identifiant et le pire cas se réduit, quoi que l'agent ait été convaincu de tenter."
  },
  {
    q: "Pourquoi CLAUDE.md et les fichiers de skills doivent-ils être comparés (diff) vers un emplacement où l'agent ne peut pas écrire ?",
    options: [
      "Pour garder un historique git propre",
      "Parce qu'ils sont injectés automatiquement comme instructions : une modification silencieuse change toutes les exécutions futures",
      "Pour réduire la consommation de tokens à chaque exécution",
      "Parce que Claude Code refuse de démarrer s'ils changent"
    ],
    answer: 1,
    explain: "Tout ce qui est injecté automatiquement comme instructions est un canal de persistance. Si l'agent peut écrire le fichier et aussi tenir le journal, une compromission peut modifier les instructions et effacer les preuves — le journal doit donc vivre hors de sa portée."
  }
]} />

<Callout type="takeaways" items={[
  "Les exécutions sans surveillance perdent le veto humain, héritent d'identifiants ambiants et lisent souvent du texte écrit par un attaquant — retirez un ingrédient à la fois.",
  "Les règles deny et les hooks retirent une capacité ; les listes allow ne font que pré-approuver. Associez allowedTools à dontAsk pour le rendre exact.",
  "Limitez le token avant de peaufiner le prompt. C'est la défense qu'une injection ne peut pas contourner par la parole.",
  "Plafonnez le coût et les itérations avec un budget imposé par la plateforme, pas avec une consigne.",
  "Livrez les sorties sous forme de PR ou de commentaire pour qu'une fusion humaine reste dans la boucle.",
  "Comparez (diff) les fichiers d'instructions injectés automatiquement vers un stockage où l'agent ne peut pas écrire."
]} />

## Suite

- [Permissions de l'Agent SDK : l'ordre en six étapes](/docs/claude-code/agent-sdk-permissions) — quelle primitive l'emporte exactement, et les cinq façons dont une liste d'autorisation ne fait silencieusement rien
- [Permissions et modes de permission](/docs/claude-code/permissions)
- [Sécuriser les agents et les outils](/docs/security/securing-agents)
- [Mode headless et Agent SDK](/docs/claude-code/headless-and-agent-sdk)
- [La CLI claude : les options qui changent le résultat](/docs/claude-code/cli-flags) — le jeu d'options pour les exécutions bornées, et `--restricted` pour une machine partagée

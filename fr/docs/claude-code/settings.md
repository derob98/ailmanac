# settings.json : le système de configuration

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-code/settings · AILmanac (CC BY 4.0) · last verified 2026-09-23

Niveaux de fichiers et priorité, sections clés, et configuration projet vs personnelle.

<LevelBadge level="intermediate" />

<VerifyNote lastVerified="2026-09-23" source="https://code.claude.com/docs/en/settings">
Pile de priorité à cinq niveaux (géré → ligne de commande → projet local → projet partagé → utilisateur) et règle « les variables d'environnement ne sont pas un niveau » issues de la page officielle [Fichiers de réglages et priorité](https://code.claude.com/docs/en/settings). Les surcharges clé par clé sont listées dans la [référence des réglages](https://code.claude.com/docs/en/settings-reference).
</VerifyNote>

`settings.json` est l'endroit où vit la configuration de Claude Code — [permissions](/docs/claude-code/permissions), [hooks](/docs/claude-code/hooks), variables d'environnement, modèles par défaut, et plus encore. Comprendre les **niveaux** est la clé.

<Callout type="objectives" items={["La pile de priorité à cinq niveaux, et quel fichier l'emporte quand deux d'entre eux définissent la même clé","Pourquoi les variables d'environnement ne sont pas un niveau, et ce que cela implique pour ANTHROPIC_MODEL","Dans quel fichier placer un réglage : convention d'équipe versionnée, surcharge personnelle ou expérience d'une seule session","Les quatre sections que vous modifierez réellement, et où chacune est documentée en détail","Comment modifier sans casser le fichier, et ce qui n'a jamais sa place dans un fichier de réglages versionné"]} />

## Les niveaux (priorité la plus haute d'abord)

Quand la même clé est définie à plusieurs endroits, Claude Code utilise la valeur du niveau le plus haut qui la définit :

<Steps items={[
  {title: "Géré / entreprise", body: "managed-settings.json, une politique MDM ou des réglages gérés côté serveur depuis la console claude.ai. Rien de ce que vous définissez ne les remplace (à l'exception de quelques cas sensibles pour la sécurité)."},
  {title: "Ligne de commande", body: "claude --settings '<json-or-path>', pour une seule session. Se place au-dessus de tous les fichiers sauf le niveau géré, et n'écrit dans aucun fichier — c'est donc l'outil idéal pour une expérience dont vous ne voulez pas garder la trace."},
  {title: "Projet (personnel)", body: ".claude/settings.local.json, ignoré par git. Vos surcharges pour ce dépôt : chemins propres à la machine, un modèle que vous préférez ici, un hook que vous seul voulez."},
  {title: "Projet (partagé)", body: ".claude/settings.json, versionné dans le dépôt. Les conventions de toute l'équipe — le fichier qu'un nouveau coéquipier hérite en clonant."},
  {title: "Utilisateur", body: "~/.claude/settings.json. Vos valeurs par défaut pour tous les projets. Priorité la plus basse : un dépôt peut donc toujours vous surcharger."}
]} />

```mermaid
flowchart TB
  M[Managed / enterprise] -->|overrides| C[Command line --settings]
  C -->|overrides| L[Project local]
  L -->|overrides| P[Project shared]
  P -->|overrides| U[User]
```

:::note[Les variables d'environnement ne sont pas un niveau]
Elles se situent en dehors de cette pile et sont résolues clé par clé. Par exemple, `ANTHROPIC_MODEL` s'applique par-dessus la clé `model` de n'importe quel fichier, tandis que `ANTHROPIC_DEFAULT_MODEL` ne s'applique que si aucun fichier ne définit `model`.
:::

:::tip[Versionnez le fichier partagé, ignorez le local]
Placez les conventions d'équipe dans `.claude/settings.json` (versionné). Placez les ajustements personnels et les chemins propres à la machine dans `.claude/settings.local.json` (ignoré par git). L'équipe reste cohérente sans que vos préférences soient imposées aux autres.
:::

## Ce que vous allez souvent définir

- **`permissions`** — règles allow/ask/deny. Voir [Permissions](/docs/claude-code/permissions).
- **`hooks`** — commandes exécutées lors d'événements du cycle de vie. Voir [Hooks](/docs/claude-code/hooks).
- **`env`** — variables d'environnement pour la session.
- **Valeurs par défaut du modèle / du comportement** — p. ex. le modèle préféré.

## Modifier en toute sécurité

- Gardez un JSON valide (une virgule en trop le cassera).
- Préférez des règles de permission **étroites** aux règles larges.
- Ne mettez jamais de secrets dans un fichier versionné — utilisez des références `env` ou un gestionnaire de secrets.

<PromptCard title="Essayer un réglage pour une session sans l'écrire dans aucun fichier">
{`claude --settings '{"permissions":{"allow":["Bash(git log *)"]}}'`}
</PromptCard>

Des fichiers de départ prêts à copier se trouvent dans [Recettes de hooks et settings.json](/docs/templates/hooks-settings). Quand un fichier est mal formé ou qu'une clé ne fait pas ce que vous attendez, `claude doctor` affiche les erreurs de validation des fichiers de réglages sans démarrer de session — voir [la page de la CLI](/docs/claude-code/cli-flags) pour cela et pour `--safe-mode`.

## Vérifiez vos acquis

<Quiz questions={[
  {
    q: "Le .claude/settings.json versionné de votre dépôt définit un modèle, et votre ~/.claude/settings.json en définit un autre. Lequel s'applique ?",
    options: [
      "Votre fichier utilisateur — les réglages personnels l'emportent toujours",
      "Le fichier versionné du dépôt — le projet partagé se place au-dessus de l'utilisateur",
      "Aucun ; le conflit est une erreur",
      "Celui qui a été modifié en dernier"
    ],
    answer: 1,
    explain: "Les réglages utilisateur sont le niveau le plus bas : un dépôt peut donc toujours surcharger vos valeurs personnelles par défaut. L'ordre est géré → ligne de commande → projet local → projet partagé → utilisateur."
  },
  {
    q: "Où placer un chemin absolu propre à une machine ?",
    options: [
      ".claude/settings.json, pour que l'équipe l'ait",
      ".claude/settings.local.json, ignoré par git",
      "~/.claude/settings.json, pour qu'il s'applique à tous les projets",
      "managed-settings.json"
    ],
    answer: 1,
    explain: "settings.local.json est le niveau limité au projet et ignoré par git : adapté aux chemins et préférences qui n'ont de sens que sur votre machine, sans les imposer à vos coéquipiers."
  },
  {
    q: "Quelle affirmation sur les variables d'environnement est correcte ?",
    options: [
      "Elles forment un sixième niveau, juste en dessous des réglages gérés",
      "Elles sont résolues clé par clé et se situent hors de la pile — ANTHROPIC_MODEL surcharge la clé model de n'importe quel fichier, tandis qu'ANTHROPIC_DEFAULT_MODEL ne s'applique que si aucun fichier ne la définit",
      "Elles sont ignorées dès qu'un fichier de réglages existe",
      "Elles ne fonctionnent que si elles sont définies dans la section env de settings.json"
    ],
    answer: 1,
    explain: "La documentation est explicite : les variables d'environnement ne sont pas un niveau de priorité. Chacune a sa propre règle, ce qui explique que deux variables pour le même concept puissent se comporter différemment."
  }
]} />

<Callout type="takeaways" items={["Cinq niveaux, une règle : le niveau le plus haut qui définit une clé l'emporte. Le niveau géré est absolu ; les réglages utilisateur sont les plus faibles.","Fichier versionné pour les conventions d'équipe, fichier local pour les valeurs personnelles et propres à la machine, --settings pour une expérience jetable.","Les variables d'environnement ne sont pas un niveau. Vérifiez la règle propre à chaque variable au lieu de supposer une position dans la pile.","Les secrets ne vont jamais dans un fichier de réglages versionné.","Quand un réglage semble ignoré, lancez claude doctor pour voir les erreurs de validation avant de toucher à autre chose."]} />

## Suite

- [La CLI claude : les flags qui changent les résultats](/docs/claude-code/cli-flags) — le pendant par session de chaque clé ci-dessus
- [Permissions et modes de permission](/docs/claude-code/permissions)
- [Hooks : l'automatisation déterministe](/docs/claude-code/hooks)
- [Commandes slash personnalisées](/docs/claude-code/slash-commands)

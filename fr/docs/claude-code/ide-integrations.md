# Intégrations IDE

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-code/ide-integrations · AILmanac (CC BY 4.0) · last verified 2026-07-16

Extensions VS Code et JetBrains, diffs en ligne et réglages partagés.

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Ce que l'intégration à l'éditeur ajoute au terminal : diffs en ligne et contexte de l'éditeur",
  "Quels éditeurs sont pris en charge et où installer l'extension",
  "Pourquoi votre CLAUDE.md, vos permissions, vos hooks et vos réglages restent identiques",
  "Quand privilégier l'IDE et quand la CLI est mieux adaptée"
]} />

<VerifyNote lastVerified="2026-07-16" source="https://code.claude.com/docs/en/vs-code">
Les IDE pris en charge et les étapes de configuration changent — vérifiez dans la documentation officielle des intégrations IDE.
</VerifyNote>

Vous n'êtes pas obligé de vivre dans le terminal. Claude Code s'intègre à votre éditeur pour que vous examiniez les changements **sous forme de diffs, là où vous codez**.

## Ce que vous obtenez

- **Diffs en ligne.** Les modifications proposées apparaissent sous forme de diff révisable dans l'éditeur, pas seulement en texte dans un terminal.
- **Contexte de l'éditeur.** Vos fichiers ouverts, votre sélection et votre projet sont accessibles à Claude.
- **Le même cerveau.** C'est le même Claude Code — votre [CLAUDE.md](/docs/claude-code/claude-md), vos [permissions](/docs/claude-code/permissions), vos [hooks](/docs/claude-code/hooks) et vos [réglages](/docs/claude-code/settings) s'appliquent à l'identique entre la CLI et l'IDE. Configurez une fois, utilisez partout.

## Éditeurs pris en charge

- **VS Code** (et les éditeurs basés sur VS Code) via l'extension.
- **IDE JetBrains** (IntelliJ IDEA, PyCharm, WebStorm, PhpStorm, GoLand, Android Studio) via le [plugin](https://code.claude.com/docs/en/jetbrains).

Installez depuis la marketplace de l'éditeur et authentifiez-vous ; consultez la [documentation officielle](https://code.claude.com/docs/en/vs-code) pour les étapes actuelles.

<Steps items={[
  {title: "Installer depuis la marketplace de votre éditeur", body: "VS Code (et les éditeurs basés sur VS Code) utilisent l'extension ; les IDE JetBrains utilisent le plugin."},
  {title: "S'authentifier", body: "Connectez-vous à l'invite — la documentation officielle détaille les étapes actuelles pour chaque éditeur."},
  {title: "Examiner les modifications sous forme de diffs", body: "Les changements proposés apparaissent désormais sous forme de diffs révisables dans l'éditeur, avec vos fichiers ouverts et votre sélection comme contexte pour Claude."}
]} />

## CLI ou IDE — lequel ?

C'est le même outil ; choisissez selon votre préférence et la tâche :

| Privilégiez l'IDE quand… | Privilégiez la CLI quand… |
|---|---|
| Vous voulez examiner les diffs visuellement | Vous écrivez des scripts ou êtes en mode [headless](/docs/claude-code/headless-and-agent-sdk) |
| Vous codez déjà dans l'éditeur | Vous êtes sur un serveur / en SSH |
| Vous aimez avoir le contexte de l'éditeur intégré | Vous voulez un contrôle maximal et des pipes |

:::tip[Les réglages sont partagés]
Comme la CLI et l'IDE lisent la même configuration, configurez votre [CLAUDE.md](/docs/claude-code/claude-md) et vos [permissions](/docs/claude-code/permissions) une seule fois : ils vous suivent de l'un à l'autre.
:::

<Quiz questions={[
  {q: "Vous avez configuré des permissions et un CLAUDE.md dans la CLI. Que se passe-t-il quand vous ouvrez l'extension IDE ?", options: ["Vous devez les reconfigurer dans l'IDE", "Ils s'appliquent à l'identique — la CLI et l'IDE lisent la même configuration", "Seul CLAUDE.md est repris", "L'IDE ignore les hooks"], answer: 1, explain: "C'est le même Claude Code : CLAUDE.md, permissions, hooks et réglages s'appliquent à l'identique entre la CLI et l'IDE."},
  {q: "Vous travaillez sur un serveur distant en SSH et voulez envoyer une sortie vers un script via un pipe. Quelle option convient le mieux ?", options: ["L'extension IDE", "La CLI", "Aucune — Claude Code ne peut pas fonctionner en SSH"], answer: 1, explain: "Privilégiez la CLI sur un serveur ou en SSH, pour les scripts/le mode headless, et quand vous voulez des pipes et un contrôle maximal."}
]} />

<Callout type="takeaways" items={[
  "L'intégration IDE, c'est le même Claude Code, avec en plus les diffs en ligne et le contexte de l'éditeur",
  "VS Code (et les éditeurs basés sur VS Code) via l'extension ; les IDE JetBrains via le plugin",
  "Configurez une fois : CLAUDE.md, permissions, hooks et réglages vous suivent entre la CLI et l'IDE",
  "Choisissez l'IDE pour la revue visuelle des diffs, la CLI pour le headless, le SSH et les scripts"
]} />

## Suite

- [CLAUDE.md et fichiers de mémoire](/docs/claude-code/claude-md)
- [Mode Plan](/docs/claude-code/plan-mode)
- [settings.json](/docs/claude-code/settings)

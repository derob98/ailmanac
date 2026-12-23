# Claude dans Chrome et computer use

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-app/chrome-and-computer-use · AILmanac (CC BY 4.0) · last verified 2026-08-02

L'agent de navigateur et le contrôle du bureau, et le modèle de sécurité.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Distinguer l'agent de navigateur du computer use général et choisir le plus restreint",
  "Comprendre pourquoi agir sur une page web fait de l'injection de prompt une menace réelle, pas théorique",
  "Appliquer quatre garde-fous avant de laisser un agent cliquer et taper à votre place",
  "Classer une tâche en « bien adaptée » ou « prudence » avant de la lancer"
]} />

<VerifyNote lastVerified="2026-08-02" source="https://platform.claude.com/docs">
La disponibilité du navigateur et du computer use (statut bêta, plateformes, offres) et leur comportement exact changent souvent : confirmez les détails et les limites actuels dans la documentation officielle.
</VerifyNote>

Claude ne fait pas que parler : il peut **piloter des logiciels**, lire une page web dans le navigateur et agir dessus, ou contrôler un ordinateur (déplacer le curseur, cliquer, taper) pour accomplir des tâches à travers plusieurs applications. C'est puissant, et les garde-fous méritent d'être compris.

## Deux capacités liées

- **Claude dans Chrome** : un agent côté navigateur qui peut lire la page en cours et y agir (naviguer, cliquer, remplir des formulaires) en votre nom.
- **Computer use** : un contrôle plus général du bureau (captures d'écran + souris et clavier) pour piloter des applications natives et des flux sur plusieurs applications.

Utilisez-les pour ce qui serait sinon fastidieux : rassembler des informations sur plusieurs pages, remplir des formulaires répétitifs, mener des tâches web en plusieurs étapes.

:::tip[Choisissez la capacité la plus restreinte]
Si la tâche se déroule entièrement dans une page web, utilisez l'agent de navigateur plutôt que le contrôle complet du bureau. Moins de portée, c'est moins de choses qui peuvent mal tourner.
:::

## Le modèle de sécurité (à lire en premier)

Laisser une IA cliquer et taper à votre place est précisément là où l'[injection de prompt](/docs/security/prompt-injection) devient dangereuse : une page web malveillante peut contenir des instructions qui tentent de détourner l'agent.

La raison pour laquelle cela compte davantage qu'en chat est simple : en chat, un modèle détourné ne peut que *dire* quelque chose de faux. Un agent doté d'une souris peut *faire* quelque chose de faux, et il est déjà connecté à vos comptes.

<Steps items={[
  {
    title: "Être présent et superviser tout ce qui a des conséquences",
    body: "Ne partez pas au milieu d'une tâche. La supervision est le contrôle qui fonctionne encore quand tous les autres échouent."
  },
  {
    title: "Ne pas le pointer à la légère vers des comptes sensibles",
    body: "Banque, consoles cloud, panneaux d'administration, tout ce qui déplace de l'argent ou accorde des accès. Le confort ne vaut jamais le rayon d'impact."
  },
  {
    title: "Vérifier les destinations",
    body: "Un agent ne doit pas suivre un lien suspect ni obéir à des instructions cachées dans une page. Le contenu qu'il lit est de la donnée, pas un ordre : voir [Injection de prompt](/docs/security/prompt-injection)."
  },
  {
    title: "Accorder le moindre privilège",
    body: "Les modes restreints et à permissions existent justement pour que l'agent puisse regarder sans agir là où il ne doit pas. Commencez en lecture seule et n'élargissez que lorsqu'une tâche l'exige : voir [Sécuriser les agents et les outils](/docs/security/securing-agents)."
  }
]} />

:::warning[Considérez liens et pages comme non fiables]
Toute page visitée par l'agent peut contenir un texte écrit exprès pour le rediriger. Cela inclut les pages atteintes en suivant un lien depuis une page à laquelle vous faisiez *bien* confiance.
:::

<PromptCard title="Délimiter une tâche de navigateur avant de lui confier la souris">
{`Work only inside the tab that's already open. Don't navigate to any other
domain, don't log in anywhere, and don't submit any form. Collect the data
I asked for, then show me what you found and stop.`}
</PromptCard>

## Bonnes tâches et tâches risquées

| Bien adapté | Prudence |
|---|---|
| Recherche sur plusieurs pages, en lecture seule | Tout ce qui dépense de l'argent |
| Remplir un formulaire connu et anodin | Se connecter à des comptes sensibles |
| Extraire des informations sous votre surveillance | Agir sur des e-mails ou des pages d'inconnus |

<Quiz questions={[
  {
    q: "Pourquoi l'injection de prompt est-elle plus dangereuse pour un agent de navigateur que pour un chat classique ?",
    options: [
      "Les agents de navigateur utilisent un modèle moins entraîné à la sécurité",
      "Un chat détourné ne peut que dire quelque chose de faux ; un agent détourné peut agir, dans vos sessions connectées",
      "Les pages web peuvent lire les poids du modèle",
      "L'injection ne fonctionne que via HTTP, qu'utilisent les navigateurs"
    ],
    answer: 1,
    explain: "C'est la capacité qui change, pas le modèle. Donner une souris à un modèle transforme une mauvaise *réponse* en mauvaise *action* dans des comptes où vous êtes déjà authentifié."
  },
  {
    q: "Une tâche se déroule entièrement dans une seule page web. Quelle capacité choisir ?",
    options: [
      "Le computer use complet, pour laisser à l'agent une marge d'improvisation",
      "L'agent de navigateur : la capacité la plus restreinte pour ce travail",
      "L'un ou l'autre ; le modèle de sécurité est identique",
      "Aucun ; les pages web ne peuvent pas être automatisées"
    ],
    answer: 1,
    explain: "Préférez la capacité la plus étroite qui fait le travail. Le contrôle du bureau ajoute une portée inutile, et chaque once de portée en plus agrandit le rayon d'impact."
  },
  {
    q: "Laquelle de ces tâches va dans la colonne « prudence » ?",
    options: [
      "Lire plusieurs pages de documentation et les résumer",
      "Extraire un tableau d'une page pendant que vous regardez",
      "Agir sur des instructions trouvées dans l'e-mail d'un inconnu",
      "Remplir un formulaire que vous avez rédigé vous-même"
    ],
    answer: 2,
    explain: "Contenu non fiable plus capacité d'agir : voilà la combinaison dangereuse. L'e-mail d'un inconnu est exactement le vecteur d'injection contre lequel le modèle de sécurité est conçu."
  }
]} />

<Callout type="takeaways" items={[
  "Des agents capables de cliquer transforment de mauvaises réponses en mauvaises actions : supervisez en conséquence",
  "Choisissez la capacité la plus étroite : l'agent de navigateur plutôt que le bureau complet quand la tâche le permet",
  "Tout ce que l'agent lit est de la donnée non fiable, y compris les pages à un lien d'une page de confiance",
  "Commencez en lecture seule, accordez le moindre privilège et laissez l'argent et l'administration hors périmètre"
]} />

## Ensuite

- [L'injection de prompt expliquée](/docs/security/prompt-injection)
- [Sécuriser les agents et les outils](/docs/security/securing-agents)
- [L'IA dans vos outils existants](/docs/claude-app/ai-in-your-tools)
- [Comparatif des agents computer use](/docs/models/computer-use-agents) : construire le vôtre avec les API Claude/GPT/Gemini, le bug de coordonnées qui casse la plupart des premiers essais et comment lire OSWorld honnêtement

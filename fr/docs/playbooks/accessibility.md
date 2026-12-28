# Accessibilité : Claude comme outil d'assistance

> Source: https://derob98.github.io/ailmanac/fr/docs/playbooks/accessibility · AILmanac (CC BY 4.0)

Utiliser Claude pour la dyslexie, la basse vision, la neurodivergence et l'apprentissage des langues.

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Citer cinq façons dont Claude peut servir d'outil d'assistance : charge de lecture, basse vision, concentration, apprentissage des langues et angoisse de l'écriture",
  "Copier trois prompts prêts à l'emploi qui adaptent un texte à votre rythme, votre format et votre langue",
  "Connaître les limites : une aide, pas un clinicien, et c'est vous qui décidez de ce que vous partagez"
]} />

L'un des usages les plus utiles de l'IA est aussi l'un des moins remarqués : celui d'**outil d'assistance**. Claude peut adapter l'information à *vous* — votre rythme, votre format, votre langue — ce qui peut vraiment rééquilibrer les choses.

## Comment il aide

- **Dyslexie / charge de lecture** — « réécris ceci en phrases courtes et simples », « résume les points clés », « explique cela en langage clair ».
- **Basse vision** — associez-le au [mode vocal](/docs/claude-app/voice-mode) pour écouter et dicter ; demandez un texte propre et bien structuré que les lecteurs d'écran gèrent bien. Si vous utilisez la CLI, Claude Code dispose d'un [mode lecteur d'écran et de réglages d'accessibilité](/docs/claude-code/accessibility) dédiés.
- **Neurodivergence / concentration (TDAH, etc.)** — « découpe ceci en liste de contrôle », « quelle est la prochaine étape unique ? », transformer un pavé de texte en plan clair, rédiger l'e-mail sur lequel vous bloquez.
- **Apprenants en langues** — traduire, simplifier, expliquer des expressions idiomatiques, s'exercer à la conversation ou obtenir la même idée à différents niveaux de difficulté.
- **Angoisse de l'écriture** — obtenir un premier brouillon sans jugement sur lequel réagir, ce qui abaisse la barrière pour commencer.

## Prompts à essayer

Remplacez la partie entre accolades par votre propre texte.

<PromptCard title="Rendre le texte facile à lire">{`Rewrite this so it's easy to read: short sentences, simple words, one idea per
line. Keep all the meaning. Text: {paste}`}</PromptCard>

<PromptCard title="Le transformer en liste de contrôle">{`Turn this into a step-by-step checklist with the single most important step
marked. {paste}`}</PromptCard>

<PromptCard title="L'apprendre dans votre langue">{`Explain this in {your language}, then give me 3 phrases to practice.`}</PromptCard>

## À garder en tête

- **C'est une aide, pas un clinicien.** Pour les décisions de santé, médicales ou juridiques, consultez un professionnel — vérifiez tout ce qui est important ([Usage responsable](/docs/security/responsible-use)).
- **La voix et le mobile** le rendent disponible où que vous soyez ([Mode vocal](/docs/claude-app/voice-mode), [Mobile](/docs/claude-app/mobile)).
- **Vos données vous appartiennent** — ne partagez que ce avec quoi vous êtes à l'aise ([Confidentialité](/docs/foundations/privacy)).

:::tip[Le site lui-même]
AILmanac vise aussi l'accessibilité : langage clair, badges de niveau, navigation au clavier, bon contraste. Vous avez trouvé un problème d'accessibilité ? [Dites-le-nous](/docs/contribute/contribute-in-10-minutes).
:::

<Quiz title="Testez-vous" questions={[
  {q: "Vous avez une basse vision et utilisez surtout Claude Code dans le terminal. Vers quoi cette page vous oriente-t-elle ?", options: ["Vers rien : la CLI n'est pas accessible", "Vers le mode lecteur d'écran et les réglages d'accessibilité de Claude Code, plus le mode vocal pour écouter et dicter", "Uniquement vers l'application mobile"], answer: 1, explain: "La page associe le mode vocal à un texte propre et adapté aux lecteurs d'écran, et renvoie vers le mode lecteur d'écran et les réglages d'accessibilité de Claude Code pour les utilisateurs de la CLI."},
  {q: "Un pavé de texte vous empêche de démarrer une tâche. Quel motif de prompt de cette page convient le mieux ?", options: ["Demander une version plus longue et plus détaillée", "Demander à Claude de le découper en liste de contrôle et de nommer la prochaine étape unique", "Demander à Claude de le traduire dans une autre langue"], answer: 1, explain: "Pour la concentration et la neurodivergence, la page suggère « découpe ceci en liste de contrôle » et « quelle est la prochaine étape unique ? »"},
  {q: "Claude a simplifié pour vous un courrier sur une décision médicale. Que devez-vous faire avant d'agir ?", options: ["Agir directement : la simplification garde tout le sens", "Vérifier tout ce qui est important auprès d'un professionnel : Claude est une aide, pas un clinicien", "Demander à Claude de confirmer sa propre réponse"], answer: 1, explain: "La page est explicite : pour les décisions de santé, médicales ou juridiques, consultez un professionnel et vérifiez tout ce qui est important."}
]} />

<Callout type="takeaways" items={[
  "Claude peut adapter l'information à votre rythme, votre format et votre langue, ce qui en fait un outil d'assistance vraiment rééquilibrant.",
  "Demandez la forme dont vous avez besoin : phrases courtes, liste de contrôle avec une prochaine étape, ou la même idée à une autre difficulté ou dans une autre langue.",
  "Le mode vocal et le mode lecteur d'écran de Claude Code couvrent la basse vision ; le mobile le rend disponible partout.",
  "C'est une aide, pas un clinicien : vérifiez les décisions importantes et ne partagez que ce avec quoi vous êtes à l'aise."
]} />

## Suite

- [Parler à Claude (mode vocal)](/docs/claude-app/voice-mode)
- [Accessibilité de Claude Code (mode lecteur d'écran)](/docs/claude-code/accessibility)
- [Apprendre et étudier](/docs/playbooks/learning)
- [Productivité au quotidien](/docs/playbooks/productivity)

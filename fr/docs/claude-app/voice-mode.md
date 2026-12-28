# Parler à Claude (mode vocal)

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-app/voice-mode · AILmanac (CC BY 4.0) · last verified 2026-08-02

Des conversations vocales mains libres et multilingues dans les applications Claude.

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Connaître les trois tâches pour lesquelles le mode vocal est vraiment meilleur que la saisie",
  "Démarrer une conversation vocale et comprendre ce qui est enregistré dans la discussion",
  "Formuler une demande orale pour que la réponse ne divague pas",
  "Utiliser le flux « voix en entrée, texte en sortie » : capturer à la voix, affiner à l'écran"
]} />

<VerifyNote lastVerified="2026-08-02" source="https://platform.claude.com/docs">
La disponibilité de la voix, les langues prises en charge et les commandes exactes varient selon l'application et la formule, et changent souvent — confirmez le comportement actuel dans l'aide ou la documentation officielle de Claude.
</VerifyNote>

Parfois, l'entrée la plus rapide est votre voix. Le mode vocal vous permet de **parler** à Claude et d'entendre ou de lire ses réponses — idéal pour capturer des idées, réfléchir à voix haute ou utiliser Claude mains libres.

## Ce pour quoi il est bon

- **Capturer des idées en déplacement** — racontez une pensée confuse ; demandez à Claude de la structurer.
- **Les moments mains libres** — marche, trajet, cuisine.
- **S'entraîner et réfléchir en échangeant** — un aller-retour paraît naturel à voix haute.
- **Accessibilité** — parler peut être plus facile que taper pour beaucoup de personnes (voir [Accessibilité](/docs/playbooks/accessibility)).

## Pour commencer

<Steps items={[
  {
    title: "Ouvrez l'application Claude",
    body: "En général l'application mobile — la disponibilité varie selon la plateforme et la formule ; consultez la note ci-dessus si vous ne voyez pas la commande."
  },
  {
    title: "Lancez une conversation vocale depuis l'écran de discussion",
    body: "La voix est un mode *à l'intérieur* d'une conversation normale, pas un endroit séparé. Tout ce que vous dites arrive dans la même discussion que celle où vous écririez autrement."
  },
  {
    title: "Parlez naturellement, puis faites une pause",
    body: "Claude répond, et une **transcription** est enregistrée dans la discussion — vous pouvez donc la relire, la copier ou continuer à travailler avec ce que vous avez dit sous forme de texte."
  },
  {
    title: "Choisissez le style d'interaction adapté au moment",
    body: "Vous pouvez en général alterner entre **appuyer pour parler** et **mains libres**. Le mode est **multilingue** : parlez la langue dans laquelle vous pensez plutôt que de traduire dans votre tête."
  }
]} />

## Conseils pour de bons résultats vocaux

- **Placez la demande en tête.** « Aide-moi à structurer un discours de mariage — trois minutes, chaleureux et drôle » fonctionne mieux que de tourner autour du pot.
- **Dites le format voulu.** « Donne-moi cinq puces » — sinon les réponses orales peuvent divaguer.
- **Servez-vous de la voix pour ébaucher, de l'écran pour affiner.** Capturez à la voix, puis retouchez le texte dans la même discussion.

<PromptCard title="Demande orale placée en tête">
{`Help me outline a three-minute wedding speech — warm and funny, for my
sister. Give me five bullet points, then stop so I can react to them.`}
</PromptCard>

:::tip[Voix en entrée, texte en sortie]
Un flux puissant : videz votre tête à la voix, puis tapez *« transforme ça en e-mail propre »* — la transcription devient votre matière première.
:::

<PromptCard title="Transformer un vidage vocal en quelque chose d'utilisable">
{`Everything above is a raw voice transcript — I was thinking out loud, so
it's repetitive and out of order. Turn it into a clean outline with headings.
Keep my own phrasing where it's good; cut the filler. Don't add ideas I
didn't say.`}
</PromptCard>

<Quiz questions={[
  {
    q: "Vous racontez à la voix une idée confuse de cinq minutes et la réponse divague. Quelle est la cause la plus probable ?",
    options: [
      "Le mode vocal utilise un modèle plus faible que la discussion écrite",
      "Vous n'avez jamais indiqué la demande ni le format de sortie au départ",
      "Les transcriptions ne sont pas enregistrées, donc Claude a perdu le début",
      "L'entrée multilingue dégrade la qualité de la réponse"
    ],
    answer: 1,
    explain: "Les demandes orales divaguent quand elles tournent autour du pot. Placez la demande en tête et nommez le format — « donne-moi cinq puces » — et la réponse se resserre."
  },
  {
    q: "Après une conversation vocale, que pouvez-vous faire de ce que vous avez dit ?",
    options: [
      "Rien — les sessions vocales sont éphémères et ne laissent aucune trace",
      "Seulement réécouter l'audio",
      "Travailler avec la transcription enregistrée sous forme de texte dans la même discussion",
      "L'exporter, mais seulement sur le bureau"
    ],
    answer: 2,
    explain: "Une transcription est enregistrée dans la discussion. C'est ce qui rend possible le flux « voix en entrée, texte en sortie » : la transcription devient une matière première que vous demandez ensuite à Claude de remodeler."
  },
  {
    q: "Quelle langue devez-vous parler avec le mode vocal ?",
    options: [
      "L'anglais, puis demander une traduction",
      "La langue dans laquelle vous pensez — le mode vocal est multilingue",
      "Celle dans laquelle votre compte a été créé",
      "Elle doit correspondre à la langue de l'interface de l'application"
    ],
    answer: 1,
    explain: "Il est multilingue ; traduire dans votre tête avant de parler ne fait qu'ajouter de la friction et perdre des nuances."
  }
]} />

<Callout type="takeaways" items={[
  "La voix gagne sur l'*entrée* — capture, moments mains libres et accessibilité — pas sur l'édition de longs textes",
  "Placez la demande en tête et nommez le format de sortie, sinon les réponses orales divaguent",
  "La transcription est le vrai livrable : capturez à la voix, puis remodelez-la sous forme de texte",
  "La disponibilité et les commandes varient selon l'application et la formule — vérifiez dans la documentation officielle"
]} />

## Ensuite

- [Claude Voice with Opus & Sonnet (July 2026 update)](/docs/models/claude-voice-2026-opus-sonnet) — ce qui a changé, le sélecteur de modèle en pleine conversation, les applications connectées en voix, et en quoi cela diffère de GPT-Live
- [Claude sur mobile](/docs/claude-app/mobile)
- [Premiers pas avec Claude.ai](/docs/claude-app/getting-started)
- [Accessibilité : Claude comme outil d'assistance](/docs/playbooks/accessibility)

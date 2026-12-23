# Claude sur mobile

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-app/mobile · AILmanac (CC BY 4.0) · last verified 2026-08-02

Les applications iOS et Android comme surface à part entière.

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Décider, tâche par tâche, si le mobile ou le bureau est la bonne surface",
  "Utiliser les entrées que seul un téléphone offre : la voix, l'appareil photo et la feuille de partage",
  "Appliquer le flux « capturer à la voix, affiner à l'écran » sur les deux appareils",
  "Savoir quel travail reporter volontairement sur le bureau au lieu de se battre avec le téléphone"
]} />

<VerifyNote lastVerified="2026-08-02" source="https://www.anthropic.com">
Les fonctionnalités mobiles et la disponibilité selon les plateformes évoluent — confirmez les capacités actuelles dans les boutiques d'applications ou la documentation officielle.
</VerifyNote>

Claude n'est pas qu'un onglet de bureau. Les **applications iOS et Android** le mettent dans votre poche — idéal pour capturer des idées, poser des questions rapides et utiliser la [voix](/docs/claude-app/voice-mode) en déplacement.

## Ce pour quoi le mobile est excellent

- **Capturer en mouvement.** Une pensée dans l'ascenseur, la photo d'un tableau blanc, un rapide « résume ceci » — le mobile brille pour ce que vous perdriez autrement.
- **La voix d'abord.** Parler est souvent plus rapide que taper sur un téléphone — voir [Mode vocal](/docs/claude-app/voice-mode).
- **Photos et captures d'écran.** Photographiez un menu, un formulaire, un message d'erreur, un panneau, et posez-lui des questions (entrée multimodale).
- **Continuité.** Les conversations et les [Projets](/docs/claude-app/projects) se synchronisent : vous pouvez commencer sur mobile et finir sur le bureau.

## Ce qui est mieux sur le bureau

- La **rédaction et l'édition** de longs textes.
- Le travail avec de **gros documents** ou de nombreux fichiers.
- Les **[Artifacts](/docs/claude-app/artifacts)** et tout ce qui profite de la place à l'écran.
- Le travail de **développeur** ([Claude Code](/docs/claude-code/what-is-claude-code) fonctionne sur bureau/CLI).

## Un bon flux de travail mobile

**Capturer à la voix → affiner à l'écran.** Videz une idée confuse à la [voix](/docs/claude-app/voice-mode) en marchant, puis demandez plus tard à Claude de *« transformer cette transcription en plan propre »*. Le téléphone rassemble la matière brute ; vous peaufinez n'importe où.

<Steps items={[
  {
    title: "Capturez sur le téléphone, sans éditer",
    body: "Utilisez la [voix](/docs/claude-app/voice-mode) ou l'appareil photo tant que la pensée est fraîche. N'essayez pas de la rendre propre — l'essentiel est de ne pas la perdre."
  },
  {
    title: "Dites ce que c'est, pour que le désordre soit attendu",
    body: "Une phrase comme *« ceci est un vidage vocal brut, ne le nettoie pas encore »* évite que Claude peaufine trop tôt une idée à peine formée."
  },
  {
    title: "Passez sur le bureau et remodelez-la",
    body: "La même conversation est là. Demandez maintenant le plan, le brouillon ou l'[Artifact](/docs/claude-app/artifacts) — sur un écran où vous pouvez vraiment éditer."
  },
  {
    title: "Gardez le contexte récurrent dans un Projet",
    body: "Si vous capturez régulièrement sur le même sujet, mettez-le dans un [Projet](/docs/claude-app/projects) pour que chaque capture arrive avec le contexte déjà chargé."
  }
]} />

<PromptCard title="Capturer maintenant, façonner plus tard">
{`This is a raw voice dump from a walk — don't polish it yet. Just read it
back to me as a numbered list of the distinct ideas you can find, so I can
see what's actually in there. I'll tell you which ones to develop.`}
</PromptCard>

:::tip[Utilisez la feuille de partage]
Sur mobile, vous pouvez souvent partager du texte, des liens ou des images directement vers Claude depuis d'autres applications — une façon rapide de demander « résume ceci » sans copier-coller.
:::

<Quiz questions={[
  {
    q: "Vous devez réécrire un rapport de 4 000 mots avec beaucoup de retouches. Quelle surface ?",
    options: [
      "Le mobile — les applications se synchronisent, donc peu importe",
      "Le bureau — l'édition de longs textes et les gros documents demandent de la place à l'écran",
      "Le mobile à la voix, puisque parler est plus rapide que taper",
      "L'un ou l'autre ; le seul facteur limitant est le modèle"
    ],
    answer: 1,
    explain: "Le mobile gagne sur la *capture* ; le bureau gagne sur l'*édition*. Une réécriture lourde d'un long document est exactement le cas à reporter sur un grand écran."
  },
  {
    q: "Qu'est-ce qui rend le téléphone réellement meilleur que le bureau pour certaines tâches ?",
    options: [
      "Il a une fenêtre de contexte plus grande",
      "Il exécute un modèle plus rapide",
      "Il a des entrées que le bureau n'a pas : la voix, l'appareil photo et la feuille de partage",
      "Les Projets sont réservés au mobile"
    ],
    answer: 2,
    explain: "L'avantage du téléphone, c'est l'entrée, pas l'intelligence : un appareil photo pour les tableaux blancs et les messages d'erreur, la voix pour une capture mains libres, et la feuille de partage pour y envoyer du contenu depuis n'importe quelle application."
  },
  {
    q: "Pourquoi dire à Claude « ceci est un vidage vocal brut, ne le nettoie pas encore » ?",
    options: [
      "Cela désactive la transcription",
      "Cela fait passer l'application en mode vocal",
      "Cela évite que Claude peaufine une idée à peine formée avant que vous ayez choisi une direction",
      "C'est nécessaire pour que les Projets se synchronisent"
    ],
    answer: 2,
    explain: "Désigner la matière comme brute garde Claude en mode « montre-moi ce qu'il y a » plutôt que de l'engager dans un brouillon dont vous ne voudrez peut-être pas."
  }
]} />

<Callout type="takeaways" items={[
  "Répartissez par tâche, pas par habitude : le téléphone capture, le bureau édite",
  "La voix, l'appareil photo et la feuille de partage sont les vrais avantages du téléphone — utilisez-les",
  "Indiquez qu'une capture est brute pour que Claude l'organise au lieu de rédiger trop tôt",
  "Les conversations et les Projets se synchronisent : commencer sur mobile ne vous coûte rien"
]} />

## Ensuite

- [Parler à Claude (mode vocal)](/docs/claude-app/voice-mode)
- [Premiers pas avec Claude.ai](/docs/claude-app/getting-started)
- [Productivité au quotidien](/docs/playbooks/productivity)

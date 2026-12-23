# Apprendre et étudier

> Source: https://derob98.github.io/ailmanac/fr/docs/playbooks/learning · AILmanac (CC BY 4.0)

Tutorat socratique et teach-back — apprendre avec l'IA, pas tricher avec elle.

<LevelBadge level="all" />

<Callout type="objectives" items={[
  "Mener une session d'étude en cinq étapes qui se termine par votre capacité à expliquer la chose sans aide",
  "Distinguer les cinq modes d'enseignement et savoir lequel choisir à quel moment",
  "Utiliser le teach-back — l'étape que la plupart des gens sautent, et la seule qui révèle ce que vous ne savez pas",
  "Repérer la frontière entre recevoir des conseils et recevoir le corrigé, et rester du bon côté",
  "Intégrer la pratique espacée au workflow pour que la compréhension survive à la semaine",
]} />

L'IA peut être le tuteur patient et toujours disponible que la plupart d'entre nous n'ont jamais eu — *si* vous l'utilisez pour **comprendre**, pas pour déléguer votre réflexion. La différence entre apprendre et tricher tient au workflow.

Voici le piège, et il est confortable. Une explication lue donne exactement la même impression qu'une explication comprise. Le sentiment arrive en premier et l'écart se révèle plus tard, dans la salle d'examen ou lors de la revue de code. Chacun des modes ci-dessous sert à faire apparaître cet écart **tant que vous pouvez encore y remédier**.

## Des modes qui enseignent vraiment

- **Explique comme si j'étais débutant.** « Explique [concept] simplement, avec une analogie et un exemple. » Puis approfondissez par couches.
- **Tutorat socratique.** « Ne me donne pas la réponse — pose-moi des questions qui m'y mènent. »
- **Teach-back.** Expliquez, puis *vous* reformulez ; l'IA corrige vos lacunes. C'est là que l'apprentissage s'ancre vraiment.
- **Interroge-moi.** « Génère 5 questions sur [sujet], puis note mes réponses et explique mes erreurs. »
- **Plan d'étude.** « J'ai 2 semaines pour [examen]. Construis un plan et fais-moi travailler mes points faibles. »

Les modes ne sont pas des alternatives — ils forment une séquence. L'explication met la forme de l'idée dans votre tête ; le teach-back et les quiz vérifient si elle s'y est vraiment installée.

## Une session qui enseigne, pas à pas

<Steps items={[
  {title: "Dire ce que vous savez déjà — avant de poser quoi que ce soit", body: "Ouvrez avec votre compréhension actuelle, même fausse : « Je pense qu'un index de base de données est comme une copie triée d'une colonne, mais je ne sais pas pourquoi cela accélère les recherches. » Un tuteur qui connaît votre point de départ enseigne à partir de là. Un tuteur qui l'ignore vous resservira le manuel, et c'est le manuel qui a déjà échoué."},
  {title: "Demander une couche, pas tout le sujet", body: "Demandez la version simple avec une analogie et un exemple, puis arrêtez-vous. La profondeur l'emporte sur l'étendue, et une réponse de 2 000 mots est un document que vous survolerez, pas une leçon que vous assimilerez. N'approfondissez qu'une fois la couche actuelle acquise."},
  {title: "Basculer le tuteur en mode socratique pour la partie difficile", body: "Là où vous sentez le brouillard, demandez-lui d'arrêter d'expliquer et de se mettre à poser des questions : « Ne me donne pas la réponse — pose-moi des questions qui m'y mènent. » Être interrogé et être informé produisent les mêmes mots et des souvenirs complètement différents."},
  {title: "Le réexpliquer, avec vos mots, sans regarder", body: "Fermez l'explication et écrivez votre version de mémoire. Puis remettez-la pour qu'elle soit corrigée, avec bienveillance et précision. Les endroits où vous devenez flou ne sont pas des problèmes d'écriture — ce sont exactement les endroits que vous ne comprenez pas encore, et ils restent invisibles tant que vous n'essayez pas de les dire à voix haute."},
  {title: "Se faire interroger, puis planifier le retour", body: "Demandez cinq questions, répondez-y et faites expliquer vos erreurs. Puis mettez un rappel dans votre agenda deux ou trois jours plus tard pour réinterroger la même matière à froid. La deuxième passe est celle où la compréhension cesse d'être un sentiment et devient quelque chose qui vous appartient."}
]} />

## Prompts de départ

<PromptCard title="Ouvrir une session de tutorat (mode socratique)">{`Tutor me on {topic}. Start by asking what I already know, then teach one step at
a time and check my understanding before moving on. Don't just give answers.`}</PromptCard>

<PromptCard title="Teach-back — l'étape qui révèle les lacunes">{`I'll explain {concept} back to you. Point out anything wrong or missing, kindly
and specifically. Here's my explanation: {your attempt}`}</PromptCard>

<PromptCard title="Interroge-moi, puis explique seulement mes erreurs">{`Generate 5 questions on {topic}, ranging from recall to application. Ask them one
at a time, wait for my answer, and don't reveal the answer before I reply. At the
end, explain only the ones I got wrong and tell me what to review.`}</PromptCard>

<PromptCard title="Plan d'étude de deux semaines avec travail des points faibles">{`I have 2 weeks before an exam on {topic}. I'm currently weak on {weak areas}.
Build a day-by-day plan that spends most of the time on my weak spots, includes
spaced review of anything I've already covered, and ends with a mock test.`}</PromptCard>

## L'utiliser pour apprendre, pas pour tricher

:::warning[Pour un travail noté, demandez des conseils — pas le corrigé]
Si vous collez un devoir et recopiez le résultat, vous ne l'avez pas appris (et vous enfreignez peut-être le règlement de votre école). Demandez des indices, des vérifications et des explications qui mènent *vous* à la réponse. Assumez le résultat.
:::

- **Vérifiez les faits** — les tuteurs peuvent se tromper avec aplomb ; recoupez les affirmations clés ([Hallucinations](/docs/foundations/hallucinations)).
- **Un concept à la fois** — la profondeur l'emporte sur l'étendue.
- **Pratique espacée** — revenez et réinterrogez ; c'est ce qui fait que ça reste.

## Bonus : un apprentissage accessible

Pour la dyslexie, l'apprentissage des langues ou les différences d'attention, l'IA peut reformuler, simplifier, traduire et s'adapter patiemment au rythme — voir [Accessibilité](/docs/playbooks/accessibility).

<Flashcards cards={[
  {front: "Explique comme si j'étais débutant", back: "Demandez la version simple avec une analogie et un exemple, puis approfondissez par couches. Met la forme d'une idée dans votre tête — mais ne prouve rien, à lui seul, sur le fait que vous l'avez comprise."},
  {front: "Tutorat socratique", back: "« Ne me donne pas la réponse — pose-moi des questions qui m'y mènent. » Idéal pour la partie d'un sujet où vous sentez du brouillard plutôt que de la confusion, car être interrogé et être informé produisent des souvenirs très différents."},
  {front: "Teach-back", back: "Vous reformulez le concept de mémoire et l'IA corrige vos lacunes. L'étape que la plupart des gens sautent et la seule qui révèle de façon fiable ce que vous ne savez pas, parce que le flou dans votre propre explication correspond directement aux trous dans votre compréhension."},
  {front: "Interroge-moi", back: "« Génère 5 questions sur le sujet, puis note mes réponses et explique mes erreurs. » Transforme la reconnaissance passive en rappel actif — et les erreurs forment la liste d'étude que vous n'auriez jamais écrite vous-même."},
  {front: "Pratique espacée", back: "Revenir à la même matière quelques jours plus tard et réinterroger à froid. La deuxième passe convertit un sentiment de compréhension en quelque chose de durable."},
  {front: "Le piège de la fluidité", back: "Une explication claire que vous lisez donne la même impression qu'une explication que vous avez comprise. L'écart n'apparaît que lorsqu'on vous demande de produire l'idée vous-même — c'est pourquoi le workflow se termine par le teach-back et les quiz, pas par la lecture."}
]} />

<Quiz questions={[
  {
    q: "Vous venez de lire une explication nette d'un concept par l'IA et tout vous a paru limpide. Que cela dit-il sur le fait que vous l'avez appris ?",
    options: [
      "Vous l'avez appris — la clarté est tout l'intérêt",
      "Très peu ; une explication claire que vous lisez donne la même impression qu'une explication que vous avez comprise",
      "Rien tant que vous n'avez pas lu au moins deux explications différentes",
      "Vous l'avez appris tant que vous pouvez répéter l'analogie"
    ],
    answer: 1,
    explain: "C'est le piège de la fluidité. Le sentiment de comprendre arrive quand l'explication est claire, pas quand le savoir est à vous — et l'écart reste caché jusqu'à ce que quelque chose vous force à produire l'idée sans aide. C'est pourquoi la session se termine par le teach-back et les quiz plutôt que par la lecture."
  },
  {
    q: "Vous êtes coincé dans le milieu brumeux d'un sujet — vous suivez chaque phrase mais n'arrivez pas à assembler l'ensemble. Quel mode convient le mieux ?",
    options: [
      "Explique comme si j'étais débutant, encore une fois",
      "Tutorat socratique — lui faire poser des questions au lieu d'expliquer",
      "Plan d'étude, pour y revenir plus tard",
      "Interroge-moi, pour voir à quel point c'est grave"
    ],
    answer: 1,
    explain: "Relire une explication que vous pouvez déjà suivre n'apporte rien ; les phrases n'ont jamais été le problème. Demander au tuteur d'arrêter d'expliquer et de poser des questions vous fait faire l'assemblage, c'est-à-dire la partie qui ne se faisait pas."
  },
  {
    q: "Un devoir noté est à rendre ce soir et vous n'avez plus de temps. Quelle demande reste du bon côté de la frontière ?",
    options: [
      "« Écris la réponse pour que j'étudie la structure, je la reformulerai »",
      "« Pose-moi des questions sur mon brouillon et montre-moi où mon raisonnement flanche »",
      "« Donne-moi le corrigé et je vérifierai mon travail avec »",
      "« Fais la question 3 et je ferai le reste moi-même »"
    ],
    answer: 1,
    explain: "Les indices, vérifications et explications qui vous mènent à la réponse sont des conseils. Une réponse toute faite que vous reformulez, c'est le corrigé avec des étapes en plus — vous ne l'avez pas appris, et cela peut enfreindre le règlement de votre école. Assumez le résultat."
  }
]} />

<Callout type="takeaways" items={[
  "C'est le workflow qui fait la différence entre apprendre et tricher — pas le sujet, ni l'outil",
  "Commencez par dire ce que vous savez déjà ; un tuteur sans votre point de départ ne fait que resservir le manuel qui vous a déjà fait défaut",
  "Une couche à la fois, puis réexpliquez de mémoire — les endroits où vous devenez flou sont ceux que vous ne comprenez pas",
  "Terminez chaque session en planifiant le quiz à froid, deux ou trois jours plus tard",
  "Pour un travail noté, demandez des indices et des vérifications, jamais la réponse finie — et vérifiez les faits, car un tuteur sûr de lui peut quand même se tromper",
]} />

## Suite

- [Pack de skills Étudiant et Apprentissage](/docs/templates/skills)
- [Qu'est-ce qu'un LLM ?](/docs/foundations/what-is-an-llm)
- [Accessibilité : Claude comme outil d'assistance](/docs/playbooks/accessibility)

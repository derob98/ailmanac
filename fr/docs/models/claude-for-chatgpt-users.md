# Passer de ChatGPT à Claude

> Source: https://derob98.github.io/ailmanac/fr/docs/models/claude-for-chatgpt-users · AILmanac (CC BY 4.0) · last verified 2026-12-23

Passer de ChatGPT à Claude sans repartir de zéro : ce qui suit (mémoire, instructions, Projects, Custom GPTs, historique des chats), ce qu'il faut reconstruire à la main, le flux officiel d'importation de la mémoire et un plan de migration d'une heure.

<LevelBadge level="beginner" />

Vous utilisez ChatGPT depuis un an ou plus. Il connaît votre métier, votre ton, les projets sur lesquels vous revenez sans cesse. Changer donne l'impression de tout perdre. Vous n'en perdrez pas la plus grande partie. **Une partie** passe par un import officiel, une autre se reconstruit en une dizaine de minutes, et un élément (tout votre historique de chats) ne se transfère pas du tout. Savoir lequel est lequel, c'est toute la migration.

<Callout type="objectives" items={[
  "Savoir quels éléments de ChatGPT se transfèrent automatiquement, lesquels se reconstruisent et lesquels restent derrière",
  "Lancer le flux officiel d'importation de la mémoire de Claude et vérifier ce qu'il a réellement conservé",
  "Transformer vos instructions personnalisées, Projects et Custom GPTs en leurs équivalents Claude",
  "Sauvegarder tout votre historique ChatGPT avant de résilier quoi que ce soit",
]} />

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
Le centre d'aide d'Anthropic indique que l'import de mémoire est disponible pour les offres Free, Pro, Max, Ultra, Team et Enterprise sur le web et dans Claude Desktop, sauf pour les organisations Enterprise encore sur l'ancienne expérience de mémoire. Anthropic qualifie l'import d'**expérimental** : Claude "may not always successfully incorporate imported memories" (peut ne pas toujours intégrer correctement les souvenirs importés). Les noms de menus diffèrent entre la nouvelle disposition des réglages (**Settings → Your Claude**) et l'ancienne (**Settings → Memory**). Les offres et les menus évoluent, vérifiez donc la page liée avant de vous y fier.
</VerifyNote>

## La carte de la migration

Chaque élément de ChatGPT entre dans l'une de ces trois catégories :

| Ce que vous avez dans ChatGPT | Où cela va dans Claude | Comment cela se transfère |
| --- | --- | --- |
| **Mémoire** (ce que ChatGPT a appris sur vous) | La [mémoire](/docs/claude-app/memory) de Claude | **Import officiel** : prompt d'export dans ChatGPT, collage dans Claude |
| **Instructions personnalisées** | **Instructions** dans Settings → Your Claude ([instructions personnalisées](/docs/claude-app/custom-instructions)) | **Copier-coller** : environ 2 minutes |
| **Projects** (fichiers + instructions) | [Projects](/docs/claude-app/projects) de Claude (connaissances + instructions du projet) | **Reconstruire** : recharger les fichiers, coller les instructions |
| **Custom GPTs** | Un **Project** Claude (pour un persona avec fichiers de référence) ou un **Skill** (pour une procédure répétable) | **Reconstruire** : coller les instructions du GPT, recharger ses fichiers de connaissances |
| **GPT Actions** (appels à des API externes) | [Connecteurs](/docs/claude-app/connectors) (MCP) | **Reconstruire** : trouver ou configurer un connecteur pour le même service |
| **Canvas** | [Artifacts](/docs/claude-app/artifacts) | Rien à transférer : c'est la même idée |
| **Historique complet des chats** | Non importé | **Reste derrière** : exportez-le comme sauvegarde et conservez-le |

L'import couvre donc la première ligne, et seulement celle-là. Tout le reste vous incombe, et c'est surtout du copier-coller.

```mermaid
flowchart LR
  A[ChatGPT] --> B[Memory]
  A --> C[Custom instructions]
  A --> D[Projects and Custom GPTs]
  A --> E[Chat history]
  B -->|official import| F[Claude memory]
  C -->|copy-paste| G[Instructions in Settings]
  D -->|rebuild| H[Claude Projects or Skills]
  E -->|data export| I[Local backup only]
```

## Étape 0 : sauvegardez ChatGPT avant de toucher à quoi que ce soit

Faites-le en premier, même si vous pensez ne jamais le consulter. Vos anciens chats sont le seul élément qu'aucun import ne transfère, et vous ne pouvez plus les récupérer une fois le compte supprimé.

<Steps items={[
  {title: "Demander l'export", body: "Sur le web : menu du profil → Settings → Data controls → sous Export data, sélectionnez Export, puis Confirm export. Les applications iOS et Android offrent la même option dans Data controls."},
  {title: "Attendre l'e-mail (cela peut prendre des jours)", body: "OpenAI indique que les exports peuvent mettre jusqu'à 7 jours à arriver, et que le lien de téléchargement expire 24 heures après sa réception. Téléchargez-le dès qu'il arrive, en restant connecté au même compte."},
  {title: "Vérifier que le ZIP s'ouvre", body: "Vos conversations sont stockées en JSON dans le ZIP, et les exports volumineux les répartissent en plusieurs fichiers numérotés. Si le ZIP ne s'extrait pas, OpenAI suggère de demander les données via son Privacy Portal."},
  {title: "Le garder privé", body: "L'export contient tout ce que vous avez saisi dans ChatGPT. Rangez-le comme un fichier de mots de passe, pas dans un dossier partagé."},
]} />

<VerifyNote lastVerified="2026-12-23" source="https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data">
Centre d'aide d'OpenAI : l'export en libre-service est disponible sur ChatGPT Free, Go, Plus, Pro et les espaces de travail Edu éligibles, mais **pas** sur ChatGPT Business, Enterprise ou les espaces de travail ChatGPT for Healthcare, où il faut s'adresser au propriétaire de l'espace de travail. Un export ne peut pas restaurer des chats déjà supprimés.
</VerifyNote>

:::tip[Votre historique reste utile dans Claude, de façon sélective]
Il n'existe pas de bouton « importer tous mes chats » dans Claude. Mais une poignée d'anciennes conversations peut valoir beaucoup : le long fil où vous avez établi vos tarifs, ou celui avec vos règles de relecture. Copiez-les dans un fichier texte et ajoutez-le aux connaissances du Project Claude concerné. Ne téléversez pas tout l'export. Un gros tas d'anciens chats donne à Claude beaucoup de bruit et très peu de signal.
:::

## Étape 1 : importer votre mémoire (5 minutes)

Claude dispose d'un flux intégré pour cela. Vous n'avez pas besoin d'écrire le prompt d'export vous-même : Claude en fournit un qui demande à l'autre assistant de lister tout ce qu'il a stocké sur vous dans un seul bloc de code.

<Steps items={[
  {title: "Ouvrir le flux d'import dans Claude", body: "Settings → Your Claude (ou Settings → Memory dans l'ancienne disposition) → Import. Il affiche le prompt d'export recommandé par Anthropic et une zone de texte."},
  {title: "Exécuter ce prompt dans ChatGPT", body: "Collez-le dans un nouveau chat ChatGPT. Lisez le résultat avant de le copier : c'est l'occasion de supprimer ce qui est sensible ou périmé, comme un ancien emploi ou votre adresse personnelle."},
  {title: "Recoller le résultat dans Claude", body: "Collez-le dans la zone de texte et sélectionnez Add to memory. Claude en extrait les informations clés et les enregistre sous forme d'entrées de mémoire individuelles que vous pouvez consulter dans le panneau de mémoire."},
  {title: "Vérifier ce qui a vraiment été conservé", body: "Sélectionnez See what Claude learned about you, ou demandez dans un nouveau chat : \"I updated my memory. What did you learn about me?\" Comparez la réponse avec ce que vous avez collé."},
]} />

Ce qu'il faut attendre de la vérification :

- **Les détails professionnels restent, les anecdotes personnelles peut-être pas.** Anthropic indique que la mémoire de Claude se concentre sur les sujets liés au travail, si bien que Claude peut écarter des détails personnels sans rapport avec le travail. C'est voulu, pas un bug.
- **Il manque quelque chose d'important ?** Ajoutez-le à la main : dans Settings → Your Claude, sélectionnez Open à côté de la mémoire de Claude et utilisez la zone « Tell Claude what to change », ou demandez simplement à Claude dans le chat.
- **Les imports peuvent aussi rater des éléments.** La fonctionnalité est présentée comme expérimentale. Si une correction venue de ChatGPT est importante (« n'arrondis jamais les chiffres dans les synthèses financières »), ne comptez pas sur la mémoire pour la transmettre. Mettez-la dans vos instructions (étape 2), où elle s'applique à chaque chat.

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
Le même article d'aide couvre le sens inverse. Vous pouvez demander à Claude de recopier mot pour mot ses souvenirs de vous ou, sur le web et dans Claude Desktop, les télécharger sous forme de .zip de fichiers Markdown depuis Settings → Your Claude → Export memory. Sur les offres Team et Enterprise, l'option n'apparaît que si l'organisation autorise ses membres à exporter leurs propres données. Vous n'êtes donc pas enfermé : le passage fonctionne dans les deux sens.
</VerifyNote>

## Étape 2 : transférer vos instructions personnalisées (2 minutes)

Les instructions personnalisées de ChatGPT correspondent aux **Instructions** de Claude, valables pour tout le compte : Settings → Your Claude → Instructions (appelées « Instructions for Claude » dans l'ancienne disposition). Anthropic indique que tout ce que vous y mettez s'applique à toutes vos conversations avec Claude.

Ne collez pas à l'aveugle. Les instructions écrites pour ChatGPT contiennent souvent des contournements des habitudes de ChatGPT dont vous n'avez peut-être plus besoin, et chaque règle inutile rend les autres plus difficiles à suivre. Faites d'abord faire un nettoyage par Claude :

<PromptCard title="Clean up ChatGPT custom instructions for Claude">{`Below are the custom instructions I used in ChatGPT. I'm moving them into
Claude's account-wide Instructions.

1. Keep everything about who I am, what I work on, and how I want answers
   formatted.
2. Flag any rule that looks like a workaround for one specific assistant's
   quirks, and ask me whether I still want it.
3. Merge duplicates and resolve contradictions (ask me if unsure).
4. Return the final version as plain text, under 200 words.

<chatgpt_instructions>
[paste your ChatGPT custom instructions here]
</chatgpt_instructions>`}</PromptCard>

Les balises `<chatgpt_instructions>` n'ont rien de magique. Elles marquent simplement clairement où commence et où finit votre texte collé, une habitude qui fonctionne bien avec Claude ([balises XML](/docs/prompting/xml-tags)).

## Étape 3 : reconstruire Projects et Custom GPTs (10 minutes chacun)

### Un Project ChatGPT → un Project Claude

C'est à peu près la même chose : un espace de travail avec ses propres fichiers, instructions et chats. Créez un Project Claude, téléversez les mêmes fichiers dans ses connaissances et collez les instructions du Project dans **Set project instructions**. Une différence à connaître : Anthropic précise que le contexte **n'est pas partagé entre les chats** d'un Project Claude, sauf s'il figure dans les connaissances du projet, donc tout ce qu'un chat découvre et dont le suivant a besoin doit aller dans un fichier de connaissances.

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/9517075-what-are-projects">
Les Projects sont disponibles sur toutes les offres, y compris Free, où vous pouvez en créer jusqu'à cinq. Une version repensée (une conversation qui répartit le travail en fils cloud parallèles) est en cours de déploiement en bêta sur Pro, Max et Ultra, les propriétaires Team et Enterprise décidant si elle est activée. Les étapes de cette page décrivent les Projects classiques. Voir [Projects](/docs/claude-app/projects) pour les deux versions.
</VerifyNote>

### Un Custom GPT → un Project ou un Skill

Un Custom GPT regroupe trois choses : des instructions, des fichiers de connaissances et parfois des Actions. Dans Claude, elles se répartissent selon *l'usage* du GPT :

- **Un persona avec du matériel de référence** (« notre éditeur de voix de marque qui connaît notre charte éditoriale ») → un **Project**. Les instructions du GPT deviennent les instructions du projet ; ses fichiers de connaissances deviennent les connaissances du projet.
- **Une procédure répétable** (« transformer des notes de réunion en notre format de synthèse standard ») → un **Skill**. Anthropic décrit les skills comme des dossiers d'instructions, de scripts et de ressources que Claude charge lorsqu'ils sont pertinents pour la tâche. Vous n'ouvrez pas de chat spécial pour cela : Claude le prend en compte automatiquement. Voir [Skills et plugins](/docs/power-user/skills-and-plugins).
- **Des Actions qui appellent une API externe** → un [connecteur](/docs/claude-app/connectors). Il n'y a pas de conversion automatique. Si un connecteur existe pour le même service, utilisez-le. Sinon, c'est une tâche de développeur ([MCP](/docs/api/mcp)).

Si vous avez créé le GPT vous-même, ses instructions se trouvent dans l'onglet Configure de l'éditeur de GPT. Copiez-les avant de résilier votre abonnement. (OpenAI abandonne de toute façon les Custom GPTs au profit des plugins, voir [ChatGPT pour les utilisateurs de Claude](/docs/models/chatgpt-for-claude-users).)

<PromptCard title="Convert a Custom GPT's instructions into Claude project instructions">{`Here are the instructions from a Custom GPT I built in ChatGPT. Rewrite them
as Claude project instructions:

- Keep the role, the audience, the output format and every hard rule.
- Remove references to GPT-specific features (Actions, the GPT store,
  "conversation starters").
- If the instructions assume files I uploaded, list which files I should
  add to the project knowledge.
- If this is really a repeatable step-by-step procedure rather than a
  persona, tell me it would work better as a Skill, and why.

<gpt_instructions>
[paste the GPT's instructions here]
</gpt_instructions>`}</PromptCard>

## Étape 4 : les habitudes qui changent

Vos compétences en prompting se transfèrent en grande partie : un contexte clair, des exemples et un format de sortie précisé fonctionnent sur tous les modèles. Le [guide de portage](/docs/models/porting-prompts-across-models) en détaille les points. Quelques éléments paraissent différents la première semaine :

- **Choisissez un modèle selon la tâche, pas selon le nom.** L'application de Claude a son propre sélecteur de modèle, et la gamme change. Consultez [Quel Claude utiliser ?](/docs/start-here/which-claude) et [modèles et tarifs](/docs/whats-new/models-and-pricing) plutôt que d'associer « le modèle que j'utilisais dans ChatGPT » à un nom de Claude.
- **Donnez-lui le document entier.** Si vous découpiez les longs fichiers pour ChatGPT, essayez d'abord de coller ou de téléverser le tout. Voir [contexte long](/docs/prompting/long-context) pour savoir comment le structurer.
- **Demandez l'artifact.** Là où vous ouvririez Canvas, demandez à Claude un document, une page ou une petite application, et elle s'ouvre comme un [artifact](/docs/claude-app/artifacts) que vous pouvez itérer.
- **Les limites d'utilisation fonctionnent différemment.** Les offres de Claude mesurent l'usage à leur manière, si bien qu'une routine ChatGPT intensive peut atteindre les limites à d'autres moments. Voir [offres et facturation](/docs/claude-app/plans-and-billing).

## Votre checklist de migration d'une heure

<Steps items={[
  {title: "Minute 0 : demander l'export des données ChatGPT", body: "Il peut mettre des jours à arriver, alors lancez-le en premier et continuez à travailler."},
  {title: "Minute 5 : importer la mémoire", body: "Settings → Your Claude → Import, exécutez le prompt dans ChatGPT, relisez et masquez, recollez, puis demandez à Claude ce qu'il a appris."},
  {title: "Minute 15 : transférer les instructions personnalisées", body: "Nettoyez-les avec le prompt ci-dessus et collez-les dans Instructions."},
  {title: "Minute 20 : reconstruire vos deux ou trois Projects ou GPTs les plus utilisés", body: "Pas tous. Reconstruisez ceux que vous avez ouverts la semaine dernière. Les autres peuvent attendre qu'ils vous manquent vraiment."},
  {title: "Semaine 1 : utiliser les deux en parallèle", body: "Gardez ChatGPT une semaine. Chaque fois que Claude se trompe sur quelque chose que ChatGPT réussissait, trouvez l'instruction, le fichier ou le souvenir manquant et ajoutez-le."},
  {title: "À l'arrivée de l'export : le télécharger dans les 24 heures", body: "Vérifiez qu'il s'ouvre et rangez-le en privé. Seulement ensuite, résiliez ou supprimez quoi que ce soit côté ChatGPT."},
]} />

<Quiz questions={[
  {q: "Quel élément de ChatGPT le flux d'import officiel de Claude transfère-t-il ?", options: ["Votre historique complet de chats", "Votre mémoire : ce que l'assistant a appris sur vous", "Vos Custom GPTs", "Vos Projects et leurs fichiers"], answer: 1, explain: "L'import intégré ne couvre que la mémoire. Les instructions, Projects et Custom GPTs se reconstruisent par copier-coller, et l'historique des chats reste dans votre export de données ChatGPT."},
  {q: "Vous importez votre mémoire et Claude ne mentionne pas votre passe-temps, la restauration de vélos anciens. Quelle est la raison probable ?", options: ["L'import a échoué et doit être refait", "La mémoire de Claude se concentre sur les sujets liés au travail, donc elle peut ne pas conserver des détails personnels sans rapport", "Les offres gratuites ne peuvent pas importer la mémoire", "La mémoire ne se met à jour qu'après 30 jours"], answer: 1, explain: "Anthropic indique que la mémoire de Claude est conçue pour se concentrer sur les sujets de travail et peut ne pas conserver des détails personnels importés sans rapport avec le travail. Ajoutez-le à la main si cela compte."},
  {q: "Un Custom GPT transforme des notes de réunion en format de synthèse standard de votre équipe. Quel est son meilleur équivalent dans Claude ?", options: ["Une entrée de mémoire", "Un Skill, car c'est une procédure répétable", "Un style", "Un connecteur"], answer: 1, explain: "Une procédure répétable étape par étape correspond à un Skill, que Claude charge quand la tâche l'exige. Un persona avec des fichiers de référence convient mieux à un Project."},
]} />

<Callout type="takeaways" items={[
  "Commencez par l'export de données ChatGPT. C'est la seule copie de votre historique de chats, il peut mettre des jours à arriver, et le lien expire après 24 heures.",
  "La mémoire passe par l'import officiel. Relisez et masquez l'export avant de le coller, puis demandez à Claude ce qu'il a appris.",
  "Les instructions personnalisées, Projects et Custom GPTs se transfèrent par copier-coller avec un prompt de nettoyage. Ne reconstruisez que ceux que vous utilisez vraiment.",
  "Tout ce qui doit toujours s'appliquer va dans les Instructions ou les instructions du projet, pas dans la mémoire importée, qui est expérimentale.",
]} />

## Sources

- [Import and export your memory from Claude — Claude Help Center](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude) : les offres, les étapes d'import, la mise en garde sur le focus professionnel et l'export de la mémoire.
- [Use Claude's personalization features — Claude Help Center](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features) : Instructions du compte, instructions de projet et skills.
- [What are projects? — Claude Help Center](https://support.claude.com/en/articles/9517075-what-are-projects) : les Projects sur toutes les offres, les connaissances du projet et la refonte en bêta.
- [What are skills? — Claude Help Center](https://support.claude.com/en/articles/12512176-what-are-skills) : ce qu'est un skill et comment Claude le charge.
- [Exporting your ChatGPT history and data — OpenAI Help Center](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data) : étapes d'export, délais de 7 jours et de 24 heures, et offres pouvant exporter.

## Suite

- **Faire durer le changement** → [Instructions personnalisées](/docs/claude-app/custom-instructions) · [Projects](/docs/claude-app/projects) · [Mémoire entre les chats](/docs/claude-app/memory)
- **Emporter aussi vos prompts** → [Porter des prompts d'un modèle à l'autre](/docs/models/porting-prompts-across-models)
- **Vous utilisez encore les deux ?** → [ChatGPT pour les utilisateurs de Claude](/docs/models/chatgpt-for-claude-users), la même carte lue dans l'autre sens

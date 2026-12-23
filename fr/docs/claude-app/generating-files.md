# Générer de vrais fichiers (docx/pptx/xlsx/pdf)

> Source: https://derob98.github.io/ailmanac/fr/docs/claude-app/generating-files · AILmanac (CC BY 4.0) · last verified 2026-10-20

Claude écrit et exécute du code dans un bac à sable pour vous remettre un document Word, une présentation, un tableur ou un PDF finalisé. Comment le briefer, le plafond de 30 Mo, l'option à activer, et le risque d'injection de prompt qui accompagne le fait de donner un ordinateur à un modèle.

<LevelBadge level="beginner" />

<VerifyNote lastVerified="2026-10-20" source="https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude">
Selon le Centre d'aide d'Anthropic : *« Code execution and file creation is available to all Claude users (Free, Pro, Max, Team, and Enterprise) on the web, Claude Desktop, and Claude Mobile. »* Claude peut créer des fichiers **.xlsx, .pptx, .docx et PDF**, avec un plafond de **30 Mo par fichier, en téléversement comme en téléchargement**. Sur Free, Pro et Max, vous devez l'activer vous-même dans **Settings → Capabilities** ; sur Team et Enterprise, un propriétaire le contrôle dans les paramètres de l'organisation. Ces réglages évoluent — confirmez dans le Centre d'aide.
</VerifyNote>

Au-delà du texte à l'écran, Claude peut produire de **vrais fichiers téléchargeables** — documents Word, présentations PowerPoint, tableurs Excel, PDF — mis en forme et prêts à l'emploi. Le mécanisme mérite d'être connu, car il explique à la fois la puissance et le risque : Claude **écrit et exécute du code dans un environnement informatique isolé (bac à sable)**, puis vous remet ce que ce code a produit.

<Callout type="objectives" items={[
  "Activer la fonctionnalité, et savoir quelles surfaces et quelles formules la proposent",
  "Briefer un fichier pour que la première tentative soit utilisable, et non la troisième",
  "Choisir correctement entre un fichier généré, un Claude Doc et un tableau de bord",
  "Rester sous le plafond de 30 Mo et savoir où le fichier peut aller",
  "Comprendre le risque d'injection de prompt lié à un bac à sable, et comment le limiter"
]} />

## Commencez par l'activer

<Steps items={[
  {title: "Free, Pro et Max — basculez l'option", body: "Ouvrez Settings → Capabilities et activez « Code execution and file creation ». Si Claude continue de décrire un tableur au lieu d'en produire un, c'est presque toujours la raison."},
  {title: "Team et Enterprise — demandez à un propriétaire", body: "La fonctionnalité est contrôlée de manière centralisée dans les paramètres de l'organisation. Un membre ne peut pas l'activer pour lui-même."},
  {title: "Vérifiez votre surface", body: "Elle fonctionne sur Claude sur le web, Claude Desktop et Claude Mobile. C'est l'une des rares fonctions de création qui n'est pas réservée au web et au bureau."}
]} />

## Ce que vous pouvez demander

- **Word (.docx)** — rapports, lettres, propositions, documents mis en forme.
- **PowerPoint (.pptx)** — présentations à partir d'un plan ou de notes.
- **Excel (.xlsx)** — tableurs avec données, formules, modèles simples.
- **PDF** — versions prêtes à imprimer de ce qui précède.

Les fichiers terminés peuvent être **téléchargés, ou enregistrés directement dans Google Drive**.

## Fichier, Doc ou tableau de bord ?

C'est le choix que l'on rate le plus souvent, et il est devenu plus tranché depuis que Claude Docs et Slides sont [disponibles pour tous sur toutes les formules](/docs/claude-app/one-claude-docs-and-slides).

| Vous voulez | Choisissez | Parce que |
| --- | --- | --- |
| Un livrable à transmettre et à ne plus retoucher dans Claude | **Un fichier généré** (cette page) | Téléchargement unique. Pas d'URL, pas de collaborateurs, pas de commentaires. |
| Un document qui va continuer d'évoluer, avec des collègues dedans | **Un Claude Doc ou Slides** | Artefact vivant avec une URL, co-édition en temps réel et commentaires. Exportable en fichier une fois terminé. |
| Des chiffres qui restent à jour quand les données changent | **Un Claude Dashboard** | Chaque graphique repose sur une requête en direct, pas sur un instantané. Voir [Dashboards & Motion](/docs/claude-app/dashboards-and-motion). |

Une règle utile : **si vous seriez agacé de devoir le re-télécharger la semaine prochaine, c'est un Doc qu'il vous fallait.**

## Comment obtenir un bon fichier

<Steps items={[
  {title: "Décrivez le livrable, pas le sujet", body: "Type, public, longueur, sections, ton. « Une présentation sur la tarification » produit des approximations ; « six diapositives pour un conseil d'administration, un graphique par diapositive, pas de listes à puces » produit un brouillon que vous pouvez retoucher."},
  {title: "Fournissez le contenu ou la source", body: "Collez les notes, joignez les données ou donnez le plan — ou demandez à Claude de rédiger d'abord le contenu, puis seulement ensuite le fichier. Deux étapes valent mieux qu'une seule, confuse."},
  {title: "Affinez dans le chat, exportez en dernier", body: "Il est bien plus facile de corriger une structure en conversation que dans le .pptx terminé. Itérez sur le plan, puis demandez le fichier."},
  {title: "Vérifiez chaque nombre calculé", body: "Un tableur construit par Claude peut contenir une formule subtilement fausse, et un total d'apparence assurée est l'erreur la plus difficile à remarquer. Contrôlez par sondage les cellules qui comptent — voir Hallucinations."}
]} />

<PromptCard title="Un brief de fichier assez structuré pour réussir du premier coup">{`Turn these notes into a 6-slide investor update deck (.pptx).

Slides, in order: traction, revenue, roadmap, team, the ask, appendix.
Audience: existing seed investors, read on a laptop, not presented live.

Rules:
- One idea per slide. No slide gets more than 25 words of body text.
- Revenue slide: a single chart, monthly, last 12 months.
- Clean and minimal: one accent color, no stock imagery, no icons.
- Use only numbers from my notes. If a figure I need isn't there,
  leave the placeholder [TBD] and list what's missing at the end.

Notes:
[paste your notes here]`}</PromptCard>

Cette dernière règle est celle qui vous sauve. Sans elle, un chiffre manquant est comblé par quelque chose de plausible ; avec elle, vous obtenez une liste des lacunes. Ne diffusez jamais des chiffres issus d'un tableur généré que vous n'avez pas vérifiés — voir [Hallucinations](/docs/foundations/hallucinations).

## Les limites à connaître

<Callout type="warning" items={[
  "30 Mo par fichier, dans les deux sens. C'est le plafond de ce que vous téléversez et de ce que Claude vous remet. Les gros jeux de données doivent être échantillonnés, agrégés ou découpés avant d'être transmis.",
  "Du vrai code s'exécute dans un bac à sable. Claude dispose d'« un environnement informatique isolé » — un conteneur séparé de vos systèmes. C'est ce qui rend possible une formule Excel fonctionnelle, et c'est aussi une surface d'attaque.",
  "L'accès réseau est un réglage, pas un acquis. Les configurations vont de désactivé (paquets préinstallés uniquement), à gestionnaires de paquets uniquement — le défaut pour Team et Enterprise — puis à des domaines précis autorisés, jusqu'à tous les domaines sauf une liste de blocage légale. Celle dont vous disposez change ce que Claude peut récupérer en cours de tâche.",
  "L'injection de prompt est le vrai risque ici. L'avertissement d'Anthropic : un acteur malveillant peut ajouter discrètement des instructions via des fichiers ou des sites externes pour amener Claude à exécuter du code malveillant ou à divulguer des données. Leur conseil est de surveiller Claude pendant qu'il utilise la fonctionnalité et de l'arrêter si vous le voyez toucher des données de façon inattendue."
]} />

L'habitude pratique : **traitez tout fichier ou URL que vous n'avez pas écrit comme une entrée non fiable.** Soyez particulièrement prudent lorsqu'une même requête à la fois lit un document externe *et* dispose d'un accès réseau — c'est cette combinaison qui transforme une instruction cachée en exfiltration. Le même raisonnement, en détail, se trouve sur [Prompt Injection](/docs/security/prompt-injection) et [Reviewing Third-Party Code](/docs/security/reviewing-third-party-code).

## Sous le capot

Ces capacités reposent sur les [Skills](/docs/claude-code/skills) — le même mécanisme que vous pouvez écrire vous-même. Le savoir est utile de deux façons : cela explique pourquoi la qualité des fichiers s'améliore sans nouveau modèle, et cela signifie qu'un style maison que vous réexpliquez sans cesse peut être capturé une fois pour toutes dans une skill, au lieu d'être collé dans chaque prompt.

## Quiz

<Quiz questions={[
  {q: "Vous demandez un .xlsx à Claude sur la formule Pro et il décrit le tableur en texte au lieu de produire un fichier. Quelle est la cause la plus probable ?", options: ["La création de fichiers est réservée à Max, Team et Enterprise", "« Code execution and file creation » est désactivé dans Settings → Capabilities", "Les tableurs doivent être demandés depuis Claude Desktop", "La conversation est trop longue"], answer: 1, explain: "La création de fichiers est disponible sur toutes les formules — Free, Pro, Max, Team et Enterprise — sur le web, Desktop et Mobile, mais sur Free, Pro et Max vous devez activer vous-même « Code execution and file creation » dans Settings → Capabilities. Sur Team et Enterprise, un propriétaire le contrôle de façon centralisée."},
  {q: "Il vous faut un rapport trimestriel que votre équipe va continuer à modifier ensemble pendant les trois prochaines semaines. Que devez-vous demander ?", options: ["Un .docx généré — c'est le vrai format de livrable", "Un Claude Doc, exporté en .docx une fois finalisé", "Un Claude Dashboard", "Un PDF, régénéré après chaque modification"], answer: 1, explain: "Un fichier généré est un téléchargement unique, sans URL, collaborateurs ni commentaires. Un Claude Doc est un artefact vivant avec co-édition en temps réel, qui s'exporte en Word, PDF, Markdown ou Google Docs une fois le contenu stabilisé. Ne passez à un fichier que lorsque vous avez fini de le modifier."},
  {q: "Quel est le plafond de taille de fichier indiqué pour la création de fichiers ?", options: ["10 Mo par fichier", "30 Mo par fichier, en téléversement comme en téléchargement", "100 Mo par conversation", "Aucune limite documentée"], answer: 1, explain: "Le maximum documenté est de 30 Mo par fichier, et il s'applique dans les deux sens — ce que vous téléversez et ce que Claude produit. Les grosses données sources doivent être échantillonnées ou agrégées avant d'être transmises."},
  {q: "Pourquoi Anthropic vous demande-t-il de surveiller Claude pendant qu'il crée des fichiers ?", options: ["Parce que les fichiers générés peuvent dépasser votre limite d'usage sans avertissement", "Parce que le bac à sable a accès à votre système de fichiers local", "Parce qu'un fichier ou un site externe peut contenir des instructions cachées qui amènent Claude à exécuter du code malveillant ou à divulguer des données", "Parce que les formules des fichiers .xlsx sont générées sans validation"], answer: 2, explain: "La fonctionnalité donne à Claude un environnement isolé qui exécute du vrai code, et Anthropic signale qu'un acteur malveillant peut glisser discrètement des instructions dans un fichier ou un site externe. Leur conseil est de surveiller l'exécution et de l'arrêter si Claude commence à utiliser ou à consulter des données de manière inattendue. Le bac à sable est isolé de vos propres systèmes — le risque, ce sont les instructions injectées, pas l'accès au système de fichiers local."}
]} />

<Callout type="takeaways" items={[
  "La création de fichiers est disponible sur toutes les formules et toutes les surfaces — web, Desktop et Mobile — mais les utilisateurs Free, Pro et Max doivent d'abord l'activer dans Settings → Capabilities.",
  "Elle fonctionne en écrivant et en exécutant du code dans un bac à sable isolé. C'est pourquoi les formules Excel se calculent réellement, et pourquoi les consignes de sécurité existent.",
  "Briefez le livrable, pas le sujet : type, public, longueur, structure, et une règle explicite selon laquelle les lacunes sont signalées plutôt qu'inventées.",
  "Choisissez délibérément : un fichier est un téléchargement unique, un Claude Doc est un document vivant, un Dashboard est une requête en direct. Se tromper vous coûte une reconstruction.",
  "30 Mo par fichier, dans les deux sens. Échantillonnez ou agrégez tout ce qui est plus gros avant de le transmettre.",
  "Traitez tout fichier ou URL externe comme une entrée non fiable, et surveillez l'exécution — les instructions cachées sont le risque documenté, et elles sont pires quand l'accès réseau est grand ouvert."
]} />

## Ensuite

- [Claude Dashboards & Claude Motion](/docs/claude-app/dashboards-and-motion) — quand il vous faut des chiffres en direct plutôt qu'un instantané
- [One Claude: The Merge, Claude Docs & Claude Slides](/docs/claude-app/one-claude-docs-and-slides) — l'alternative du document vivant au téléchargement
- [Artifacts: Live, Runnable Outputs](/docs/claude-app/artifacts) — le panneau dans lequel tout s'affiche
- [Writing & Content Creation](/docs/playbooks/writing) · [Business, Marketing & Strategy](/docs/playbooks/business)

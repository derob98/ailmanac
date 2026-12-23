# La demi-vie de la fraîcheur

> Source: https://derob98.github.io/ailmanac/fr/docs/frontiers/freshness-half-life · AILmanac (CC BY 4.0) · last verified 2026-08-21

Chaque fait sur l'IA se périme à son propre rythme. Une grille pour décider ce qu'il faut mémoriser, ce qu'il faut revérifier et ce sur quoi il ne faut jamais se fier à sa mémoire.

<LevelBadge level="all" />

<Callout type="objectives" items={[
  "Expliquer pourquoi les faits sur l'IA pourrissent à des vitesses différentes et ce qu'est une « demi-vie de fraîcheur »",
  "Choisir le bon geste pour chaque fait : le garder en mémoire, le revérifier, ou mettre un lien au lieu de le mémoriser",
  "Classer les faits dans les quatre niveaux (volatil, rapide, lent, durable) et repérer la « confusion de niveau »",
  "Reprendre pour vos propres notes et documents le système sur lequel repose AILmanac"
]} />

# La demi-vie de la fraîcheur

Voici une grille de lecture autour de laquelle AILmanac est construit, et l'idée la plus utile que nous puissions vous transmettre pour travailler avec l'IA :

> **Tous les faits sur l'IA ne pourrissent pas à la même vitesse. Il ne faut donc pas les traiter de la même façon.**

Le prix d'un modèle, le nom du « meilleur » modèle, le fonctionnement des transformers : ce sont tous des « faits », mais l'un change chaque semaine, l'autre chaque mois, et le dernier n'a presque pas bougé depuis des années. Si vous rangez les trois dans votre tête avec la même confiance, vous aurez tort en toute confiance sur deux d'entre eux en moins d'un mois.

Un modèle que nous trouvons utile : donner à chaque fait une **demi-vie de fraîcheur**, c'est-à-dire une idée approximative du temps au bout duquel il a une chance sur deux d'être périmé, puis décider comment le traiter *en fonction de cette demi-vie*, et non de l'importance qu'il semble avoir.

## Le geste central : adapter le traitement à la demi-vie

Il n'y a que trois choses à faire d'un fait :

- **Le garder en mémoire** : le conserver en tête et agir dessus sans le revérifier.
- **Le revérifier** : partir du principe qu'il a pu dériver et le confronter à une source avant de s'y fier.
- **Mettre un lien, ne pas mémoriser** : ne jamais stocker la valeur elle-même, mais un pointeur vers l'endroit où vit la valeur à jour.

L'erreur que presque tout le monde commet est de mémoriser des choses qu'il faudrait lier. On retient un prix, on le répète en réunion six mois plus tard, et on se trompe. La demi-vie de fraîcheur indique quel geste choisir.

## Les niveaux

Un modèle utile consiste à classer les faits sur l'IA en quatre niveaux de dégradation. Les frontières sont floues exprès : ce qui compte, c'est le *gradient*, pas des seuils exacts.

| Niveau | Demi-vie | Exemples | Que faire |
| --- | --- | --- | --- |
| **Volatil** | Heures à jours | Prix exacts, limites de débit, état des files d'attente et de la capacité, libellés et noms de boutons de l'interface, « l'API est-elle disponible en ce moment » | **Mettre un lien, ne pas mémoriser.** Ne jamais citer de mémoire. Toujours récupérer la valeur à jour auprès de la source officielle au moment où vous en avez besoin. |
| **Rapide** | Semaines | Quel modèle est le « meilleur » ou celui « par défaut » pour une tâche, réglages recommandés, fonctionnalités en préversion | **Revérifier avant de s'y fier.** On peut garder une hypothèse de travail ; vérifiez avant de miser quoi que ce soit dessus. |
| **Lent** | Mois | Quelles fonctionnalités existent, noms des outils et des produits, grands paliers de capacité (« peut-il voir des images ? ») | **Mémoriser, mais dater.** Gardez-le en tête, avec un « à peu près à telle date » mental, et revérifiez quand l'enjeu est élevé. |
| **Durable** | Années | Comment les transformers prédisent les tokens, pourquoi les fenêtres de contexte comptent, principes de prompting, l'[Échelle de confiance](/docs/frontiers/the-trust-ladder), ce cadre lui-même | **Mémoriser sans réserve.** Ce sont les fondations qui valent la peine d'être apprises. L'investissement ici se compose. |

<Flashcards cards={[
  {front: "Volatil (heures à jours)", back: "Prix exacts, limites de débit, état de la capacité, libellés de l'interface. Mettez un lien, ne mémorisez pas : récupérez la valeur à jour auprès de la source officielle quand vous en avez besoin."},
  {front: "Rapide (semaines)", back: "Quel modèle est le meilleur ou celui par défaut pour une tâche, réglages recommandés, fonctionnalités en préversion. À revérifier avant de s'y fier."},
  {front: "Lent (mois)", back: "Quelles fonctionnalités existent, noms des outils et des produits, grands paliers de capacité. À mémoriser, mais en y ajoutant une date « à peu près à telle date »."},
  {front: "Durable (années)", back: "Comment les transformers prédisent les tokens, pourquoi les fenêtres de contexte comptent, principes de prompting. À mémoriser sans réserve : les apprendre se compose."},
  {front: "Confusion de niveau", back: "Traiter un fait volatil comme s'il était durable, par exemple citer de mémoire un prix par token. Correction : le traiter un niveau plus bas et lier la source."}
]} />

### Comment lire les niveaux

Le piège est la **confusion de niveau** : traiter un fait volatil comme s'il était durable. « Claude coûte X $ le million de tokens » *ressemble* à un fait solide, alors les gens le mémorisent. Mais sa demi-vie se compte en jours, pas en années. La solution n'est pas de mémoriser plus fort ; c'est de **le descendre d'un niveau** dans la façon de le traiter : renvoyer à la source plutôt que citer un chiffre.

L'erreur inverse est plus rare mais réelle : rechercher sans cesse des choses durables (« comment fonctionne un LLM ? ») au lieu de les apprendre une bonne fois. Si la demi-vie d'un fait se mesure en années, arrêtez de le revérifier et intégrez-le.

Un test rapide quand vous vous surprenez à énoncer un fait sur l'IA : **« Quelle est la demi-vie de ce que je viens de dire ? »** Si la réponse honnête est « des jours », vous devriez pointer vers une source, pas vers votre mémoire.

## Pourquoi cela compte plus pour l'IA que presque partout ailleurs

La plupart des domaines ont un mélange confortable de faits durables et volatils. L'IA est inhabituelle : une grande part des « faits » que les gens répètent relèvent des niveaux **Volatil** et **Rapide** : noms de modèles, prix, limites, ce qui est le meilleur cette semaine. Le rapport entre volatil et durable est élevé. C'est précisément pour cela que tant de conseils sur l'IA vieillissent mal, et qu'une habitude centrée sur la fraîcheur rapporte plus ici que dans des domaines qui évoluent plus lentement.

Cela explique aussi une règle contre-intuitive : **plus un conseil paraît sûr de lui sur un chiffre précis, plus vous devez vous en méfier.** La précision et la fraîcheur sont souvent en tension. « Utilisez le modèle le moins cher qui en est capable » est un conseil durable. « Utilisez le modèle X à Y $ » est une photo d'un instant.

## Comment AILmanac lui-même repose sur cette idée

Ce n'est pas qu'une théorie que nous vous livrons : c'est le système d'exploitation de tout le site.

- **Les faits volatils ne sont jamais écrits en dur dans le texte.** Les prix, les limites et les noms des modèles actuels vivent à un seul endroit, `data/models.json`, notre source unique de vérité, et sur la page [Modèles et tarifs](/docs/whats-new/models-and-pricing), que nous maintenons vérifiée. Partout ailleurs, nous renvoyons vers ces éléments plutôt que de répéter un chiffre qui pourrirait.
- **Chaque page volatile porte un cachet `<VerifyNote>`** indiquant quand un humain l'a vérifiée pour la dernière fois auprès de la source officielle, comme ceci :

<VerifyNote lastVerified="2026-08-21" source="https://platform.claude.com/docs" />

- **Le [tableau de bord de fraîcheur](/docs/whats-new/freshness) note chaque page** d'après sa date de dernière vérification et votre horloge actuelle, de sorte que le site ne peut pas se périmer en silence sans que cela se voie. Ce tableau de bord est la demi-vie de fraîcheur rendue littérale : il fait apparaître les pages qui ont probablement dépassé leur demi-vie et qu'un humain doit revérifier.
- **Dans le doute, nous pointons vers [la documentation officielle](https://platform.claude.com/docs)** au lieu de recopier une valeur. Un lien vers une source maintenue a une demi-vie bien plus longue qu'un chiffre collé dans un paragraphe.

Si vous construisez vos propres notes, prompts ou documents internes autour de Claude, reprenez cela tel quel : gardez vos faits volatils à un seul endroit, daté et lié, et écrivez tout le reste pour qu'il leur survive.

<Quiz title="Testez-vous" questions={[
  {q: "Un collègue cite de mémoire, en réunion, un prix par token de Claude. De quelle erreur s'agit-il ?", options: ["Revérifier trop souvent un fait durable", "La confusion de niveau : mémoriser un fait volatil qu'il faudrait lier à sa source à jour", "Aucune : les prix sont des faits de niveau lent"], answer: 1, explain: "Les prix exacts relèvent du niveau Volatil (heures à jours). La solution est de lier la source officielle au lieu de citer un chiffre."},
  {q: "À quel niveau appartient « pourquoi les fenêtres de contexte comptent », et que faire de ce fait ?", options: ["Volatil : ne jamais le mémoriser", "Rapide : le revérifier chaque semaine", "Durable : le mémoriser sans réserve, il vaut la peine d'être appris"], answer: 2, explain: "Les idées fondamentales comme la façon dont les transformers prédisent les tokens et l'importance des fenêtres de contexte ont une demi-vie de plusieurs années."},
  {q: "Selon cette page, comment faut-il lire un conseil très sûr de lui sur un chiffre précis ?", options: ["Comme plus digne de confiance, parce qu'il est précis", "Avec plus de méfiance : précision et fraîcheur sont souvent en tension", "Comme un conseil durable"], answer: 1, explain: "« Utilisez le modèle le moins cher qui en est capable » est durable. « Utilisez le modèle X à Y $ » est une photo d'un instant."}
]} />

<Callout type="takeaways" items={[
  "Donnez à chaque fait sur l'IA une demi-vie de fraîcheur et traitez-le en fonction d'elle, pas de l'importance qu'il semble avoir.",
  "Trois gestes : mémoriser les faits durables, revérifier les rapides, et lier (jamais mémoriser) les volatils.",
  "Demandez-vous « quelle est la demi-vie de ce que je viens de dire ? » Si c'est des jours, pointez vers une source.",
  "Gardez les faits volatils à un seul endroit, daté et lié, et écrivez tout le reste pour qu'il leur survive."
]} />

## Voir aussi

- [Tableau de bord de fraîcheur](/docs/whats-new/freshness)
- [Modèles et tarifs](/docs/whats-new/models-and-pricing)
- [L'Échelle de confiance](/docs/frontiers/the-trust-ladder)


## Suite

- [L'Échelle de confiance](/docs/frontiers/the-trust-ladder)

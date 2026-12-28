# Productivité au quotidien

> Source: https://derob98.github.io/ailmanac/fr/docs/playbooks/productivity · AILmanac (CC BY 4.0)

Vos cinq premiers usages à forte valeur de Claude pour le travail de tous les jours, avec des prompts à copier-coller.

<LevelBadge level="beginner" />

Cinq choses dont presque tout le monde peut se servir dès aujourd'hui. Chacune vient avec un prompt de départ : collez-le, remplacez les crochets, affinez en langage courant.

<Callout type="objectives" items={[
  "Rédiger une réponse, un résumé ou un plan à partir d'un seul prompt à copier-coller",
  "Reconnaître les trois éléments que chacun de ces prompts nomme : objectif, format, contraintes",
  "Utiliser des relances pour orienter un résultat au lieu de réécrire le prompt de zéro",
  "Obtenir un texte qui vous ressemble, en fournissant un échantillon de votre propre écriture",
  "Savoir quels résultats vous devez vérifier avant d'agir"
]} />

## 1. Maîtriser votre boîte de réception

<PromptCard title="Rédiger une réponse à un e-mail reçu">
{`Here's an email I received. Draft a polite, concise reply that [accepts the
meeting but proposes Thursday instead]. Keep it under 80 words.

Email: [paste]`}
</PromptCard>

Relances utiles : *« plus formel »*, *« ajoute une phrase de remerciement »*, *« donne-moi deux versions »*.

## 2. Résumer les choses longues

<PromptCard title="Tout résumer, en isolant les décisions">
{`Summarise this in 5 bullet points a busy manager could read in 30 seconds,
then list any decisions or action items separately.

Text: [paste]`}
</PromptCard>

Fonctionne sur des articles, des notes de réunion, des fils de discussion et des rapports. Pour de très longs textes, demandez le résumé **d'abord**, puis approfondissez.

## 3. Planifier et découper le travail

<PromptCard title="Transformer un objectif flou en plan avec les risques signalés">
{`I need to [organise a 30-person team offsite] by [October]. Give me a
step-by-step plan with rough timing, and flag the 3 things most likely
to go wrong.`}
</PromptCard>

Parfait pour les plans de projet, les listes de contrôle et pour transformer un objectif flou en prochaines actions.

## 4. Réfléchir avec vous

<PromptCard title="Mettre une décision à l'épreuve au lieu de simplement la prendre">
{`I'm deciding between [option A] and [option B] for [situation]. Lay out the
trade-offs in a table, then tell me what else I should consider before
deciding.`}
</PromptCard>

Utilisez-le comme partenaire d'entraînement : demandez-lui de défendre la thèse inverse pour mettre votre raisonnement à l'épreuve.

## 5. Rédiger, puis se l'approprier

<PromptCard title="Obtenir un brouillon dans votre propre voix">
{`Write a first draft of [a LinkedIn post announcing our new feature].
Match this voice: [paste a paragraph you wrote]. Then suggest a punchier
opening line.`}
</PromptCard>

Fournir un échantillon de *votre* écriture est le secret pour obtenir des textes qui ne sonnent pas génériques.

## Les deux habitudes qui comptent

<Steps items={[
  {
    "title": "Donner du contexte, puis itérer",
    "body": "Chaque prompt ci-dessus nomme l'objectif, le format et les contraintes : c'est toute la recette. Et aucun n'a besoin d'être juste du premier coup : dites ce qui ne va pas en langage courant (« plus court », « moins formel », « deux versions ») au lieu de réécrire le prompt."
  },
  {
    "title": "Vérifier tout ce qui est factuel",
    "body": "Les dates, les chiffres, les noms, les citations et les « faits » peuvent être faux avec aplomb. Le résumé d'un document que vous avez collé est peu risqué ; un chiffre de marché que le modèle a rappelé de mémoire ne l'est pas. Pour tout ce qui compte, vérifiez."
  }
]} />

Ces deux habitudes ont chacune une page derrière elles : [Les bases du prompting](/docs/prompting/basics) pour nommer objectif, format et contraintes, et [Les hallucinations](/docs/foundations/hallucinations) pour savoir quels résultats peuvent être faux avec aplomb.

<Quiz questions={[
  {
    "q": "Vous collez un rapport de 40 pages et voulez le comprendre. Que suggère cette page de demander en premier ?",
    "options": [
      "Une analyse détaillée section par section",
      "Le résumé en 5 points, puis approfondir les parties qui comptent",
      "La liste de tous les chiffres du document",
      "Une réécriture en langage plus simple"
    ],
    "answer": 1,
    "explain": "Pour de très longs textes, demandez d'abord le résumé puis approfondissez. Il vous donne une carte avant de consacrer votre attention à une section précise — et il vous dit vite si le document est bien celui qu'il vous fallait."
  },
  {
    "q": "Le brouillon revient générique et ne vous ressemble pas. Quelle est la solution que cette page nomme ?",
    "options": [
      "Demander un ton plus créatif",
      "Coller un paragraphe de votre propre écriture comme échantillon de voix",
      "Demander dix versions et en choisir une",
      "Écrire une description plus longue de votre personnalité"
    ],
    "answer": 1,
    "explain": "Fournir un échantillon de votre propre écriture est le geste le plus efficace. Une description de voix (« amical mais professionnel ») est interprétée ; un vrai paragraphe de vous est imité."
  },
  {
    "q": "Lequel de ces résultats a le plus besoin d'être vérifié avant d'agir ?",
    "options": [
      "Un résumé de notes que vous avez collées dans le prompt",
      "Une réponse rédigée à partir d'un e-mail que vous avez collé",
      "Une statistique de marché produite par le modèle de mémoire",
      "Un tableau de compromis entre deux options que vous avez décrites"
    ],
    "answer": 2,
    "explain": "Tout ce qui s'appuie sur un texte que vous avez fourni peut être vérifié par rapport à ce texte. Un chiffre que le modèle a rappelé sans source est celui qui peut être faux avec aplomb — ce sont les dates, chiffres, noms et citations à vérifier."
  }
]} />

<Callout type="takeaways" items={[
  "Objectif + format + contraintes, c'est toute la recette. Les cinq prompts ici suivent ce motif.",
  "Affinez en langage courant plutôt que de réécrire : « plus court », « plus formel », « deux versions » fonctionnent tous.",
  "Résumez d'abord, puis approfondissez, dès que le texte est long.",
  "Un échantillon de votre propre écriture vaut mieux que toute description de votre ton.",
  "Les résultats ancrés dans vos textes sont faciles à vérifier ; les faits rappelés de mémoire sont ceux qui piquent."
]} />

## Suite

- Améliorer votre prompting → [Bibliothèque de motifs de prompts](/docs/prompting/pattern-library)
- Un espace de travail persistant pour un projet → [Projets](/docs/claude-app/projects)
- Utiliser l'IA dans vos outils existants → [L'IA dans vos outils existants](/docs/claude-app/ai-in-your-tools)

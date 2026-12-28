# Plan directeur des agents de commerce (référence Anthropic)

> Source: https://derob98.github.io/ailmanac/fr/docs/models/commerce-agents-blueprint · AILmanac (CC BY 4.0) · last verified 2026-09-08

Le plan directeur open source d'Anthropic (sept. 2026) pour les agents d'achat et de vente sur Claude : la séparation en deux agents, le garde-fou des écritures en attente, et les motifs réutilisables même si vous ne faites pas de commerce.

<LevelBadge level="intermediate" />

# Plan directeur des agents de commerce (référence Anthropic)

<Callout
  type="objectives"
  items={[
    "Comprendre la séparation en deux agents (achat et commerçant) et pourquoi Anthropic n'a PAS utilisé de routeur d'intentions ni de sous-agents par domaine",
    "Apprendre le garde-fou des écritures en attente : comment aucun appel d'outil du modèle ne déplace jamais d'argent ni ne modifie la boutique — chaque écriture aboutit à une interface approuvée par un humain",
    "Voir les trois chemins d'exécution (Messages API, Agent SDK, Managed Agents) et comment le MÊME code de base se branche sur les trois",
    "Reprendre trois motifs transférables pour tout agent qui touche un vrai système métier : identifiants émis par le serveur, texte tiers encadré, et séparation prompt / skill"
  ]}
/>

Le 2 septembre 2026, Anthropic a publié **`anthropics/commerce-agents`** : un plan directeur de référence sous licence Apache 2.0 pour construire des agents d'achat et de vente sur Claude. Il fournit deux agents fonctionnels, quatre exemples sectoriels (commerce de détail, voyage, télécoms, divertissement) et, surtout, un ensemble de **motifs de garde-fous implémentés dans le code, pas dans les prompts**. Anthropic précise que le dépôt est une implémentation de référence qu'elle ne maintiendra *pas* comme un produit et pour laquelle elle n'accepte *pas* de contributions extérieures.

Ce qui est intéressant n'est pas qu'on puisse désormais construire un robot d'achat. C'est la **forme** : une vision particulièrement tranchée de la façon dont un agent qui touche de vrais systèmes métier devrait être structuré. Tout ce qui suit se transpose à n'importe quel agent qui doit écrire dans un vrai back-end : stocks, fiches clients, banque, outils d'exploitation.

## La séparation : deux agents, pas un

Anthropic livre **un agent d'achat** (côté client) et **un agent commerçant** (côté personnel), chacun avec sa propre interface de back-end (`StorefrontBackend` et `MerchantBackend`) et son propre ensemble de skills. Elle a volontairement **évité** de construire :

- un routeur d'intentions qui distribue vers des sous-agents
- des sous-agents par domaine (un « agent panier », un « agent retours » et un « agent recherche »)
- un agent monolithique qui fait à la fois le travail du consommateur et celui du personnel

À la place : **un agent unifié par public, dans une boucle d'agent standard, avec des skills et des outils.** Leur consigne, dans l'article [anatomie des agents de commerce efficaces](https://claude.com/blog/the-anatomy-of-effective-commerce-agents) : *« tout ce dont l'agent a besoin à la plupart des tours va en général dans le prompt système »*, donc pour un agent d'achat, la recherche dans le catalogue vit dans le prompt, parce qu'elle intervient à presque chaque tour. *« Le reste va dans des skills. »* Service client, personnalisation, retours : des skills.

C'est une position forte. Les routeurs d'intentions et les sous-agents par domaine sont l'architecture par défaut de beaucoup de tutoriels, et Anthropic vous dit : pour un seul public avec des sessions étroitement couplées, ne le faites pas.

## Le garde-fou porteur : les écritures en attente

<Callout
  type="tip"
  items={[
    "La ligne la plus importante du plan directeur : « Aucun appel d'outil du modèle ne déplace d'argent ni ne modifie l'entreprise. » Chaque mutation passe par une étape d'approbation contrôlée par le serveur. Si vous ne retenez qu'une chose du dépôt, retenez celle-ci."
  ]}
/>

Le plan directeur impose la sécurité dans le code, pas dans les prompts. Le mécanisme comporte trois parties :

<Steps
  items={[
    {
      title: "1. Le serveur émet chaque identifiant que le modèle a le droit de référencer",
      body: "Le serveur tient, par session, un registre de chaque identifiant de produit, SKU, campagne et prix qu'il a remis au modèle. Les écritures et les rendus n'acceptent QUE les identifiants de ce registre. Si le modèle hallucine un SKU, le harnais refuse, sans le moindre travail de prompt engineering."
    },
    {
      title: "2. Chaque écriture est mise en attente, jamais appliquée",
      body: "Passation de commande, paiements, remboursements, changements de prix et lancements de campagne aboutissent tous à un brouillon généré par le serveur, avec son propre identifiant d'approbation. L'appel d'outil renvoie l'identifiant du brouillon et un aperçu. Rien n'est encore en production."
    },
    {
      title: "3. L'approbation se fait sur une vraie interface humaine",
      body: "Une modification en attente n'aboutit que lorsque l'identifiant d'approbation est validé via une vraie interface : un bouton dans le portail de l'opérateur, une confirmation dans la CLI. L'agent ne peut pas s'auto-approuver ; le point d'accès d'approbation n'accepte pas d'identité générée par le modèle."
    }
  ]}
/>

Le plan directeur traite aussi deux autres pièges classiques :

- **Contenu réglementé :** pour les frais, les mentions obligatoires et le prix affiché au consommateur, le modèle choisit *quel* produit présenter ; les *mots* viennent d'un texte approuvé fourni par le serveur. Le modèle n'écrit jamais le texte des mentions.
- **Assainissement du texte tiers :** tout contenu généré par des utilisateurs (avis, notes de vendeurs, messages) est enveloppé dans des marqueurs de « texte encadré » avant d'atteindre le modèle, pour qu'il ne puisse pas introduire d'instructions en contrebande dans le prompt.

## Paiements : explicitement hors périmètre

Le plan directeur **ne passe aucune commande et ne débite aucune carte**. Le passage en caisse est affiché pour que l'application hôte le termine. Selon Anthropic, cela « garde la gestion des paiements, les règles antifraude et les identifiants en dehors de l'agent ». Visa, Mastercard et Accenture sont cités comme partenaires dans l'annonce, mais l'étape de paiement vit dans votre caisse existante ou chez un fournisseur de paiements agentiques, jamais dans la surface d'outils du modèle.

C'est une autre ligne tranchée : **si cela peut faire perdre de l'argent d'un seul coup, le modèle n'y touche pas.**

## Trois chemins d'exécution, un seul cœur

Le dépôt sépare chaque agent en un paquet **core** (types, interface de back-end, prompt, contrats d'outils) et des paquets **runtime** distincts qui adaptent le cœur à différentes surfaces de service :

<PromptCard title="Messages API — la boucle de référence">
{`from shopping_agent import ShoppingAgentConfig
from shopping_agent_runtime import ShoppingAgent

agent = ShoppingAgent(
  backend=your_backend,
  skills_dir=Path("shopping-agent/skills"),
  config=ShoppingAgentConfig(brand_name="Your Store"),
)
async for event in agent.stream_turn(messages, session, state):
  # yields: text_delta | tool_call | ui | cart_update | turn_complete
  ...
await agent.update_memory(messages, session)`}
</PromptCard>

<PromptCard title="Agent SDK — avec une console locale">
{`python shopping-agent/runtime-agent-sdk/main.py \\
  --once "a two-person tent under $250"

python merchant-agent/runtime-agent-sdk/main.py
# prints staged changes and waits for y/n approval`}
</PromptCard>

<PromptCard title="Managed Agents (bêta) — hébergé">
{`scripts/deploy_managed_agent.sh \\
  shopping-agent/managed-agents/shopping-agent

# The manifest declares tools + a storefront MCP server;
# Anthropic hosts the loop.`}
</PromptCard>

Le même code `core/` tourne sous les trois, et c'est là le vrai motif portable : **séparer le contrat de l'agent (outils, prompt, interface de back-end) du harnais qui le sert.** Si vous remplacez la Messages API par Managed Agents dans six mois, seul le paquet runtime change.

## Mémoire : pas dans le contexte

La mémoire à long terme (préférences, commandes passées, notes de service) est **conservée dans vos bases de données existantes**, pas dans le contexte du modèle. L'extraction se fait *de façon asynchrone après la fin de la conversation* : vous ne payez pas de latence pour mettre à jour la mémoire sur le chemin critique. Au tour suivant, le runtime hydrate le prompt système avec la mémoire pertinente.

Cela mérite d'être retenu même si vous ne faites pas de commerce : fourrer des résumés de conversation dans le contexte à chaque tour est une erreur de performance courante. La forme du plan directeur, écrire en asynchrone et lire au début du tour, est la moins coûteuse.

## Les quatre secteurs (et pourquoi ils diffèrent)

`examples/` contient des démos de bout en bout pour quatre secteurs, chacun avec une particularité structurelle que vous pouvez copier :

- **Commerce de détail** : le cas de base. Catalogue standard, panier, passage en caisse.
- **Voyage** : un stock lié à des dates (un siège d'avion expire), présentation d'itinéraires avec comparaison multi-tronçons.
- **Télécoms** : contexte du compte (« votre forfait actuel est X »), matrices de forfaits, mentions de frais réglementées.
- **Divertissement** : réservations temporaires de billets, listes d'attente, plans de salle.

Si votre produit n'est pas du commerce mais présente l'un de ces traits (stock qui expire, mentions réglementées, réservations temporaires), le secteur correspondant vaut la peine d'être lu avant de concevoir votre propre agent.

## Le faire tourner en un après-midi

<PromptCard title="Cloner, installer, lancer un secteur">
{`git clone https://github.com/anthropics/commerce-agents.git
cd commerce-agents

python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env  # add ANTHROPIC_API_KEY

(cd examples && npm ci)

python scripts/run_demo.py retail
# API on :8000, storefront on :3000`}
</PromptCard>

Le dépôt se vérifie avec `ruff check . && ruff format --check . && pytest && python scripts/check.py`, et un `python scripts/verify_all.py` permet un passage complet.

## Termes à connaître

<Flashcards
  cards={[
    { front: "Écriture en attente", back: "Une mutation renvoyée par l'agent sous forme de brouillon avec un identifiant d'approbation généré par le serveur, appliquée seulement après validation par un humain sur une vraie interface. Le motif de garde-fou central du plan directeur." },
    { front: "Identifiant émis par le serveur", back: "Tout identifiant de produit, SKU ou campagne que le point d'accès d'écriture acceptera doit avoir été remis au modèle par le serveur pendant cette session. Bloque net les identifiants hallucinés." },
    { front: "Texte encadré", back: "Envelopper le contenu tiers généré par des utilisateurs dans des marqueurs avant qu'il n'atteigne le modèle, pour qu'un texte non fiable ne puisse pas introduire d'instructions en contrebande dans le prompt." },
    { front: "Séparation du runtime", back: "La structure du dépôt d'Anthropic : un seul paquet « core » avec le prompt, les contrats d'outils et l'interface de back-end, plus des paquets runtime distincts (Messages API, Agent SDK, Managed Agents) qui adaptent le cœur à différentes surfaces de service." },
    { front: "Prompt contre skill", back: "La règle d'Anthropic : ce dont l'agent a besoin à la plupart des tours va dans le prompt système (par ex. la recherche dans le catalogue pour un agent d'achat). Tout le reste va dans des skills (par ex. retours, personnalisation)." }
  ]}
/>

## Testez-vous

<Quiz
  questions={[
    {
      q: "Pourquoi le plan directeur met-il chaque écriture en attente au lieu de s'en remettre à des consignes de prompt comme « ne passe jamais de commande sans confirmation » ?",
      options: [
        "Pour faciliter les tests du modèle",
        "Parce que les règles au niveau du prompt peuvent être contournées par jailbreak ; un serveur qui n'accepte que des identifiants approuvés ne peut pas être convaincu de renoncer à son contrôle",
        "Pour réduire le coût de l'API",
        "Parce qu'on ne peut pas faire confiance à Claude pour produire du JSON structuré"
      ],
      answer: 1,
      explain: "Les garde-fous dans le code tiennent face à des prompts hostiles. Le serveur traite chaque mutation comme un brouillon avec un identifiant généré par lui et ne l'applique qu'après approbation humaine via une vraie interface : le modèle n'a aucun moyen de s'auto-approuver, quoi qu'on lui dise."
    },
    {
      q: "En quoi l'architecture de l'agent commerçant diffère-t-elle du motif « routeur + sous-agents » qu'enseignent de nombreux tutoriels ?",
      options: [
        "Elle utilise plus de sous-agents, un par fonction métier",
        "Elle utilise un seul agent unifié pour le personnel, avec des skills au lieu de sous-agents, et sans routeur d'intentions",
        "Elle utilise deux modèles, un pour lire et un pour écrire",
        "Elle fait passer chaque requête par GPT avant Claude"
      ],
      answer: 1,
      explain: "Anthropic recommande explicitement un agent par public dans une boucle standard, avec des skills pour les capacités moins fréquentes. Elle déconseille les routeurs d'intentions et les sous-agents spécifiques à un domaine pour des sessions étroitement couplées."
    },
    {
      q: "Où vit la mémoire client à long terme dans le plan directeur ?",
      options: [
        "Concaténée dans le prompt système à chaque tour",
        "Dans l'outil de mémoire propre à Claude",
        "Dans vos bases de données existantes, extraite de façon asynchrone après la fin de la conversation et chargée au tour suivant",
        "Dans un magasin vectoriel interrogé à chaque appel d'outil"
      ],
      answer: 2,
      explain: "Le plan directeur garde la mémoire dans les bases de données existantes et l'extrait de façon asynchrone après la conversation, sans coût sur le chemin critique, puis charge la mémoire pertinente dans le prompt système du tour suivant."
    },
    {
      q: "Le plan directeur « ne passe aucune commande et ne débite aucune carte ». Pourquoi ?",
      options: [
        "Anthropic ne prend pas en charge l'utilisation d'outils pour les paiements",
        "Parce que le passage en caisse est affiché pour que l'application hôte le termine, ce qui garde la gestion des paiements, les règles antifraude et les identifiants en dehors de l'agent",
        "Parce que c'est une démo qui n'a pas besoin de vrais paiements",
        "Parce que Claude Managed Agents bloque les actions qui déplacent de l'argent"
      ],
      answer: 1,
      explain: "Le plan directeur confie volontairement le passage en caisse à l'application hôte ou à un fournisseur de paiements agentiques : le modèle n'a jamais d'identifiants de paiement ni la possibilité de débiter. Même principe que les écritures en attente : si cela peut faire perdre de l'argent d'un seul coup, le modèle n'y touche pas."
    }
  ]}
/>

<VerifyNote
  lastVerified="2026-09-08"
  source="https://claude.com/blog/claude-for-commerce-agents · https://github.com/anthropics/commerce-agents"
/>

## Sources et lectures complémentaires

- [Building Commerce Agents with Claude](https://claude.com/blog/claude-for-commerce-agents) — l'article de lancement d'Anthropic du 2 sept. 2026
- [A guide to the anatomy of effective commerce agents](https://claude.com/blog/the-anatomy-of-effective-commerce-agents) — l'analyse d'architecture d'Anthropic sur la séparation, les prompts contre les skills et les garde-fous
- [anthropics/commerce-agents](https://github.com/anthropics/commerce-agents) — le dépôt de référence sous licence Apache 2.0
- [Anthropic's commerce agent blueprint: two reference agents you can run in an afternoon](https://www.aicodex.to/articles/claude-commerce-agents) — compte rendu indépendant
- [Anthropic Debuts Commerce Agent Blueprint With Visa and Mastercard (PYMNTS)](https://www.pymnts.com/news/artificial-intelligence/2026/anthropic-built-the-shopping-brain-and-skipped-the-wallet/) — le cadrage des paiements hors périmètre

## Suite

- **Les agents en général sur Claude :** [Construire des agents](/docs/api/building-agents) — la boucle sous-jacente sur laquelle tourne le plan directeur.
- **Le chemin hébergé :** [Managed Agents et magasins de mémoire](/docs/api/managed-agents-memory-stores) — là où `scripts/deploy_managed_agent.sh` envoie le code.
- **L'alternative open source :** [Frameworks d'agents open source](/docs/models/open-source-agent-frameworks) — pour comparer, si vous préférez construire votre propre harnais.

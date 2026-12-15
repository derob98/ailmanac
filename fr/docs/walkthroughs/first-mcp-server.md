# Construire et brancher votre premier serveur MCP

> Source: https://derob98.github.io/ailmanac/fr/docs/walkthroughs/first-mcp-server · AILmanac (CC BY 4.0) · last verified 2026-12-07

Connectez Claude à vos données via une création de serveur MCP guidée.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Écrire un serveur MCP fonctionnel avec un outil en une dizaine de lignes de Python",
  "Le déclarer à Claude Code avec un fichier .mcp.json au niveau du projet",
  "Vérifier que l’outil est réellement appelé — et le déboguer quand il ne l’est pas",
  "Remplacer l’outil jouet par une vraie capacité sans élargir votre surface d’attaque"
]} />

<VerifyNote lastVerified="2026-12-07" source="https://py.sdk.modelcontextprotocol.io/v2/migration/#fastmcp-renamed-to-mcpserver">
Les API du SDK MCP et la configuration évoluent — vérifiez par rapport à la documentation officielle MCP et à la documentation MCP de Claude Code.
</VerifyNote>

Exposons un outil personnalisé à Claude en construisant un tout petit serveur [MCP](/docs/claude-code/mcp) et en le connectant. Nous le garderons minimal pour que le *branchement* soit clair — vous y intégrerez ensuite votre véritable logique.

## Ce que nous construisons

Un serveur stdio doté d’un seul outil, `word_count`, que Claude peut appeler. Le même schéma se généralise à « interroge ma base de données », « ouvre un ticket », etc.

```mermaid
flowchart LR
  CC[Claude Code] -- call word_count --> S[Your MCP server]
  S -- result --> CC
```

## Étape 1 — Le serveur

`server.py` (Python ; une version TypeScript se trouve dans [Modèles de structure MCP](/docs/templates/mcp-config)) :

```python
from mcp.server import MCPServer

mcp = MCPServer("text-tools")

@mcp.tool()
def word_count(text: str) -> int:
    """Count the words in a piece of text."""
    return len(text.split())

if __name__ == "__main__":
    mcp.run()  # stdio transport
```

Il s’agit du SDK Python actuel (2.x), où la classe serveur de haut niveau est `MCPServer`. Les anciens tutoriels importent `FastMCP` depuis `mcp.server.fastmcp` : cette classe a été renommée dans le SDK 2.0 et, après un `pip install mcp` neuf, l’ancien import échoue avec `ModuleNotFoundError: No module named 'mcp.server.fastmcp'`. Changez l’import comme ci-dessus ou fixez `mcp<2` pour continuer à exécuter du code v1 ([guide de migration](https://py.sdk.modelcontextprotocol.io/v2/migration/#fastmcp-renamed-to-mcpserver)).

La docstring n’est pas décorative — c’est la description de l’outil que le modèle lit pour décider de l’appeler ou non. Docstring vague, outil inutilisé.

## Étape 2 — Le déclarer

Ajoutez ceci à `.mcp.json` à la racine de votre dépôt :

```json
{ "mcpServers": {
  "text-tools": { "command": "python", "args": ["server.py"] }
} }
```

## Étape 3 — Connecter et tester

<Steps items={[
  {
    title: "Démarrez Claude Code dans le dépôt",
    body: "Le serveur est déclaré à la racine du projet, le répertoire de travail compte donc — lancez depuis l’endroit où se trouve .mcp.json."
  },
  {
    title: "Demandez l’outil par son nom",
    body: "Nommer le serveur dès votre première requête lève toute ambiguïté : le modèle a-t-il *choisi* de ne pas l’appeler, ou *ne pouvait-il pas le voir* ?"
  },
  {
    title: "Confirmez que l’appel a bien eu lieu",
    body: "Vous voulez voir l’invocation de l’outil, pas seulement une réponse plausible. Un modèle sait compter quatre mots tout seul — cela ne prouve rien sur votre branchement."
  },
  {
    title: "Si l’outil n’est pas visible, procédez par dichotomie",
    body: "Lancez d’abord le serveur seul : il doit démarrer proprement et rester actif. Si c’est le cas, le problème vient de .mcp.json — en général un chemin relatif erroné ou le mauvais interpréteur dans le PATH."
  }
]} />

<PromptCard title="Prompt de vérification">
{`Use the text-tools server to count the words in: "the quick brown fox".`}
</PromptCard>

Claude devrait appeler `word_count` et renvoyer `4`.

## Étape 4 — Le rendre réel

Remplacez `word_count` par votre véritable capacité — une requête en base de données, un appel à une API interne, une opération sur des fichiers. Ajoutez la validation des entrées et renvoyez les erreurs sous forme de résultats.

Renvoyer les erreurs *comme des résultats* plutôt que lever une exception est ce qui permet au modèle de se rattraper : un message comme `"no such project: foo"` entraîne une nouvelle tentative avec un argument corrigé, alors qu’un serveur planté disparaît simplement de la session.

## Liste de contrôle sécurité

:::warning[Un serveur, c’est du code + des accès]
- **Moindre privilège** — uniquement les données/actions dont il a besoin ([Sécuriser les agents](/docs/security/securing-agents)).
- **Validez les entrées** que le modèle envoie.
- Les données non fiables qu’il renvoie peuvent véhiculer une [injection de prompt](/docs/security/prompt-injection).
- **Examinez** tout serveur tiers avant de le connecter.
:::

<Quiz questions={[
  {
    q: "Claude répond « 4 » mais vous ne voyez jamais d’appel d’outil. Qu’avez-vous prouvé ?",
    options: [
      "Le serveur fonctionne — la réponse est correcte",
      "Rien sur le branchement ; le modèle sait compter quatre mots sans aide",
      "Que le transport stdio est mal configuré",
      "Que la docstring est trop longue"
    ],
    answer: 1,
    explain: "Une réponse correcte n’est pas la preuve d’un appel d’outil. Vérifiez toujours l’invocation elle-même — c’est pourquoi l’outil jouet doit produire quelque chose que vous pouvez voir se passer, et non quelque chose que le modèle pourrait deviner."
  },
  {
    q: "Votre outil est déclaré mais Claude ne le voit pas. Que vérifiez-vous en premier ?",
    options: [
      "Réécrire la docstring de l’outil",
      "Passer du transport stdio à HTTP",
      "Lancer le serveur seul — il doit démarrer proprement et rester actif",
      "Déplacer .mcp.json dans votre répertoire personnel"
    ],
    answer: 2,
    explain: "Procédez par dichotomie : si le serveur tourne bien seul, le problème est dans .mcp.json (souvent un chemin relatif ou le mauvais interpréteur). Sinon, vous avez un bug de serveur, pas de branchement."
  },
  {
    q: "Pourquoi renvoyer les erreurs comme résultats d’outil plutôt que lever une exception ?",
    options: [
      "Les exceptions sont interdites par la spécification MCP",
      "Une erreur renvoyée permet au modèle de la lire et de réessayer avec des arguments corrigés",
      "Cela rend le serveur plus rapide",
      "Cela dispense de valider les entrées"
    ],
    answer: 1,
    explain: "Un résultat que le modèle peut lire devient une étape récupérable. Un plantage retire le serveur de la session : le modèle perd toute la capacité — et ne peut généralement pas vous dire pourquoi."
  }
]} />

<Callout type="takeaways" items={[
  "Un outil, le transport stdio, un .mcp.json au niveau du projet — voilà tout le serveur viable minimal",
  "La docstring est le seul signal du modèle pour savoir quand appeler votre outil ; rédigez-la comme un contrat d’API",
  "Vérifiez l’invocation, pas la réponse, sinon vous livrerez un branchement qui n’a jamais réellement tourné",
  "Les erreurs renvoyées comme résultats sont récupérables ; les exceptions suppriment silencieusement la capacité"
]} />

## Suite

- [Serveurs MCP dans Claude Code](/docs/claude-code/mcp)
- [Configuration MCP et structures de serveurs](/docs/templates/mcp-config)
- [Utilisation d’outils / Appel de fonctions](/docs/api/tool-use)

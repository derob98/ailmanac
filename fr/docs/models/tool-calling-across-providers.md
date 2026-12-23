# L'appel d'outils chez les différents fournisseurs

> Source: https://derob98.github.io/ailmanac/fr/docs/models/tool-calling-across-providers · AILmanac (CC BY 4.0) · last verified 2026-11-11

Tous les grands fournisseurs font de l'appel de fonctions, et deux d'entre eux ne s'accordent sur aucun nom de champ. Les quatre dialectes côte à côte, le bug « arguments = chaîne » qui casse tous les portages, le seul fournisseur sans aucun identifiant de corrélation, et pourquoi forcer un outil est le motif qui échoue désormais sur les modèles Claude les plus récents et nulle part ailleurs.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Lire la même définition d'outil dans les quatre dialectes de fil — Anthropic, OpenAI Chat Completions, OpenAI Responses et Gemini — et passer de l'un à l'autre sans deviner les noms de champs",
  "Éviter le bug de portage le plus courant : les arguments arrivent sous forme de chaîne JSON chez certains fournisseurs et d'objet analysé chez d'autres",
  "Savoir quel fournisseur ne donne aucun identifiant de corrélation, et quoi faire",
  "Comprendre pourquoi forcer un appel d'outil est portable partout SAUF sur les modèles Claude les plus récents — l'inverse de ce que la plupart des gens supposent",
  "Distinguer les trois dialectes de schéma : JSON Schema brut, le sous-ensemble du mode strict d'OpenAI, et le sous-ensemble OpenAPI de Gemini avec ses propres limites de rejet",
  "Concevoir un adaptateur de fournisseur qui isole les cinq choses qui diffèrent réellement, au lieu de réécrire votre boucle d'agent par fournisseur",
]} />

<VerifyNote lastVerified="2026-11-11" source="https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools">
Chaque nom de champ et chaque valeur d'énumération de cette page a été lu dans la documentation actuelle du fournisseur à la date ci-dessus. Les formats de fil évoluent — Google a migré sa documentation d'appel de fonctions vers une nouvelle API et étiquette désormais la forme classique « Legacy » — revérifiez donc chaque fournisseur avant de livrer : [Anthropic](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools) · [OpenAI](https://developers.openai.com/api/docs/guides/function-calling) · [Google](https://aistudio.google.com/docs/function-calling) · [Mistral](https://docs.mistral.ai/capabilities/function_calling) · [vLLM](https://docs.vllm.ai/en/latest/features/tool_calling/) · [Ollama](https://github.com/ollama/ollama/blob/main/docs/api.md).
</VerifyNote>

L'appel d'outils est l'idée la plus portable de l'ingénierie d'agents et le *code* le moins portable. Le concept est identique partout : vous décrivez des fonctions avec un schéma JSON, le modèle répond en en demandant une, vous l'exécutez, vous renvoyez le résultat, la boucle continue. Quatre fournisseurs, un concept — et **aucun nom de champ en commun** sur l'aller-retour.

Cette page est la couche de traduction. Si vous voulez la forme Anthropic en détail — les trois règles de forme de message qui renvoient une 400, `strict: true`, les outils côté serveur — c'est [Utilisation d'outils / appel de fonctions](/docs/api/tool-use). Ici, nous ne nous intéressons qu'à ce qui change quand vous déménagez.

## Le même outil, quatre dialectes

Un outil, `get_weather`, écrit de quatre façons. Lisez les trois lignes qui diffèrent, pas celles qui concordent.

| | Anthropic Messages | OpenAI Chat Completions | OpenAI Responses | Gemini (classique) |
|---|---|---|---|---|
| **Où vont les outils** | `tools: [...]` | `tools: [...]` | `tools: [...]` | `tools: [{functionDeclarations: [...]}]` |
| **Forme de la définition** | à plat : `name`, `description`, `input_schema` | imbriquée : `{type: "function", function: {...}}` | à plat : `{type: "function", name, ...}` | à plat, dans `functionDeclarations` |
| **Clé du schéma** | `input_schema` | `parameters` | `parameters` | `parameters` |
| **Requête du modèle** | bloc de contenu `tool_use` | `tool_calls[]` sur le message | élément `function_call` | partie `functionCall` |
| **Champ des arguments** | `input` — **un objet** | `function.arguments` — **une chaîne** | `arguments` — **une chaîne** | `args` — **un objet** |
| **Identifiant de corrélation** | `id` | `id` | `call_id` | `id` |
| **Votre réponse** | bloc `tool_result` | message avec `role: "tool"` | élément `function_call_output` | partie `functionResponse` |
| **Champ d'ID sur la réponse** | `tool_use_id` | `tool_call_id` | `call_id` | `id` |
| **Charge utile du résultat** | `content` (chaîne *ou* blocs typés) | `content` (chaîne) | `output` (chaîne) | `response` (objet structuré) |
| **Signalement d'erreur** | `is_error: true` sur le résultat | aucun champ dédié | aucun champ dédié | aucun champ dédié |

Mistral suit exactement la colonne OpenAI Chat Completions — objet `function` imbriqué, `tool_calls` avec `id`, et une réponse `role: "tool"` portant `name`, `content` et `tool_call_id`.

:::tip[Les trois lignes qui coûtent une journée aux gens]
`input_schema` contre `parameters`, `input` contre `arguments`, et `tool_use_id` contre `tool_call_id` contre `call_id` contre `id`. Tout le reste de ce tableau est cosmétique. Ce sont ces trois-là qui font qu'un portage produit en silence une boucle qui ne se termine jamais.
:::

## Le bug « arguments = chaîne »

C'est le défaut inter-fournisseurs le plus courant, et il ne s'annonce pas par une erreur de type.

<Steps items={[
  {title: "Chez Anthropic et Gemini, les arguments sont déjà analysés", body: "Le bloc tool_use d'Anthropic porte input sous forme d'objet JSON. La partie functionCall de Gemini porte args sous forme d'objet. Vous lisez directement les champs et passez à la suite."},
  {title: "Chez OpenAI et Mistral, les arguments sont une chaîne encodée en JSON", body: "Chat Completions vous donne function.arguments, et l'API Responses vous donne arguments — les deux sont des chaînes contenant du JSON. Vous devez les analyser avant usage."},
  {title: "Pourquoi le bug se cache", body: "Dans un langage dynamique, accéder à une clé sur une chaîne ne lève pas d'erreur là où on l'attend — cela donne undefined ou plante au fond de votre gestionnaire, et l'on accuse le modèle d'« halluciner un mauvais argument » alors que la charge utile était parfaite. L'indice est un outil qui fonctionne chez un fournisseur et renvoie des valeurs quasi vides chez un autre avec des prompts identiques."},
  {title: "La correction tient en une ligne dans l'adaptateur, pas dans le gestionnaire", body: "Normalisez à la frontière : analysez chez les fournisseurs qui envoient une chaîne, laissez passer chez ceux qui envoient un objet, et laissez chaque gestionnaire d'outil en aval supposer un objet analysé. N'éparpillez jamais l'analyse entre les gestionnaires — c'est ainsi que l'on obtient une base de code où la moitié des outils marchent chez la moitié des fournisseurs."},
  {title: "Puis traitez un échec d'analyse comme un résultat d'outil, pas comme une exception", body: "Du JSON malformé dans cette chaîne est possible sauf si vous utilisez un mode de décodage contraint. Attrapez-le et renvoyez l'erreur au modèle comme résultat d'outil pour qu'il réessaie — planter la boucle n'apprend rien au modèle."}
]} />

<PromptCard title="Un normaliseur qui réduit les quatre dialectes à une seule forme interne">{`// One adapter, four dialects. Every tool handler downstream sees {id, name, args}.
function normalizeToolCalls(providerResponse, provider) {
  switch (provider) {
    case "anthropic":
      // stop_reason === "tool_use"; arguments are ALREADY an object
      return providerResponse.content
        .filter((b) => b.type === "tool_use")
        .map((b) => ({ id: b.id, name: b.name, args: b.input }));

    case "openai-chat":
    case "mistral": {
      const calls = providerResponse.choices[0].message.tool_calls ?? [];
      // .arguments is a STRING — parse it exactly here and nowhere else
      return calls.map((c) => ({
        id: c.id,
        name: c.function.name,
        args: parseOrError(c.function.arguments),
      }));
    }

    case "openai-responses":
      return providerResponse.output
        .filter((i) => i.type === "function_call")
        .map((i) => ({
          id: i.call_id,                      // note: call_id, not id
          name: i.name,
          args: parseOrError(i.arguments),    // also a STRING
        }));

    case "gemini": {
      const parts = providerResponse.candidates[0].content.parts ?? [];
      return parts
        .filter((p) => p.functionCall)
        // Gemini echoes an id you must send back on the functionResponse
        .map((p) => ({ id: p.functionCall.id, name: p.functionCall.name, args: p.functionCall.args }));
    }
  }
}

function parseOrError(s) {
  try { return JSON.parse(s); } catch { return { __parseError: s }; }
}`}</PromptCard>

### Ollama n'a pas d'identifiant de corrélation

Cela mérite son propre titre, parce que cela casse une hypothèse que votre adaptateur encode presque certainement. `/api/chat` d'Ollama accepte le champ `tools` de style OpenAI et renvoie des `tool_calls` dont les entrées portent un `function` avec `name` et `arguments` — mais le message de résultat d'outil documenté n'a **aucun champ `tool_call_id`**. La corrélation se fait par position et par nom d'outil plutôt que par identifiant.

Cela compte dès qu'un modèle demande deux outils à la fois : sans identifiant sur lequel s'appuyer, vous ne pouvez pas renvoyer les résultats dans le désordre, et deux appels au *même* outil avec des arguments différents ne se distinguent que par leur position dans le tableau. Si vous faites tourner le même agent contre un fournisseur hébergé et un modèle Ollama local — un montage courant d'économie décrit dans [Claude plus modèles locaux](/docs/models/claude-plus-local-models) — faites synthétiser localement par votre adaptateur un identifiant fondé sur l'index et préservez strictement l'ordre du tableau. Ollama expose aussi un point d'accès `/v1` compatible OpenAI, qui est la cible la plus simple si votre client est déjà écrit pour la forme OpenAI.

## Forcer un outil : le piège de portabilité que personne n'attend

Chaque fournisseur a un bouton pour « vous devez appeler un outil ». Ils s'accordent en gros — puis les modèles Claude les plus récents brisent le motif, ce qui est l'inverse de l'histoire habituelle où Anthropic est la référence portable.

| Fournisseur | Valeurs | Forcer un outil précis |
|---|---|---|
| Anthropic | `auto` (défaut avec des outils), `any`, `tool`, `none` | `{"type": "tool", "name": "..."}` |
| OpenAI | `"auto"` (défaut), `"required"`, `"none"` | `{"type": "function", "name": "..."}`, ou `allowed_tools` |
| Gemini (classique) | `VALIDATED`, `AUTO`, `ANY`, `NONE` | `ANY` plus `allowed_function_names` |
| Mistral | `auto` (défaut), `any`, `none` | — |

<Callout type="warning" items={[
  "Sur Claude Fable 5.2 et 5.1, Mythos 5.2 et 5.1, Opus 5.5 et Sonnet 5.5, les valeurs tool_choice any et tool renvoient une erreur 400. La ligne d'apparence portable de votre adaptateur est celle qui échoue, et seulement sur les modèles les plus récents — là où vous voulez justement le plus l'exécuter.",
  "Le conseil d'Anthropic est d'utiliser auto avec l'utilisation stricte d'outils à la place. none fonctionne toujours partout."
]} />

Deux autres asymétries de ce tableau passent facilement inaperçues :

- **`VALIDATED` de Gemini est un mode que les autres n'ont pas.** Il devient le défaut quand des outils intégrés ou des sorties structurées sont aussi activés, et il contraint la sortie à un appel de fonction ou à du texte *avec conformité au schéma* — un réglage intermédiaire entre « décide librement » et « tu dois appeler quelque chose ».
- **Le mode `ANY` de Gemini a un plafond de complexité de schéma.** La documentation est explicite : en mode `ANY`, les schémas très grands ou profondément imbriqués peuvent être rejetés, car le schéma est compilé en machine à états avec des limites sur les états, les branchements et l'imbrication ; les dépasser donne une `400 INVALID_ARGUMENT`. Un schéma simplement verbeux chez les autres fournisseurs peut être *invalide* ici.

Pour l'histoire complète sur les raisons du retrait de l'utilisation forcée d'outils chez Claude — et les deux tâches sans rapport qu'elle remplissait — voir [Utilisation d'outils / appel de fonctions](/docs/api/tool-use).

## Trois dialectes de schéma, pas un

Tout le monde dit « JSON Schema ». Seuls certains le pensent vraiment.

<Steps items={[
  {title: "JSON Schema brut — Anthropic, OpenAI (non strict), Mistral, Ollama", body: "Vous passez un objet JSON Schema ordinaire et le modèle le traite comme une indication. Les mots-clés non pris en charge tendent à être ignorés plutôt que rejetés, ce qui est indulgent au moment de la requête et inutile au moment du débogage : une contrainte que le fournisseur a silencieusement abandonnée ressemble à un modèle qui l'a ignorée."},
  {title: "Mode strict d'OpenAI — un sous-ensemble volontairement réduit", body: "Régler strict: true sur un outil ajoute des exigences structurelles : additionalProperties: false sur chaque objet, CHAQUE propriété listée dans required (modélisez un champ optionnel comme une union avec null plutôt que de l'omettre), et une racine qui est un objet plutôt qu'un tableau ou un primitif nu. La surface prise en charge couvre les types de base, array avec items, object avec properties, enum, et $ref/$defs pour la récursion. La documentation d'OpenAI note que certains mots-clés ne sont pas pris en charge sans publier de liste d'exclusion exhaustive : traitez donc un mot-clé inconnu comme non pris en charge jusqu'à ce qu'une requête prouve le contraire."},
  {title: "Gemini — un sous-ensemble du schéma OpenAPI, pas JSON Schema", body: "La documentation décrit le format parameters comme un sous-ensemble du schéma OpenAPI. En pratique, c'est le dialecte le plus susceptible de rejeter un schéma porté d'ailleurs, et celui où il faut tester avec votre vrai schéma plutôt qu'un schéma jouet."},
  {title: "Le geste portable : écrire le schéma le plus simple qui fonctionne", body: "Objets plats, propriétés primitives et enum, tableaux peu profonds, required explicite, additionalProperties: false, aucune composition astucieuse. Un schéma qui satisfait le mode strict d'OpenAI et reste assez peu profond pour le mode ANY de Gemini sera accepté partout — et les modèles suivent de toute façon plus fidèlement les schémas simples, donc vous ne perdez presque rien."}
]} />

Le `strict: true` d'Anthropic lui-même est traité dans [Utilisation d'outils](/docs/api/tool-use), et le chemin de *réponse* contraint par schéma (par opposition à un appel d'outil) dans [Sortie structurée](/docs/api/structured-output).

## Ce que le résultat peut contenir

Asymétrique d'une façon qui compte pour les agents multimodaux :

- **Anthropic** — `tool_result.content` accepte une chaîne simple *ou* un tableau de blocs de contenu typés : `text`, `image`, `document`, `search_result`. Un outil peut renvoyer une capture d'écran et Claude la regardera.
- **Gemini** — `functionResponse.response` est un objet structuré par conception, pas une simple chaîne.
- **OpenAI** — le `content` du message `tool` de Chat Completions et le `function_call_output.output` de l'API Responses sont documentés comme des champs chaîne : vous encodez donc vous-même les données structurées en JSON.

Le plus petit dénominateur commun portable est donc « une chaîne JSON », et le coût de l'adopter est de renoncer à la capacité d'Anthropic de renvoyer une image depuis un outil. Si votre agent fait des captures d'écran, de l'extraction ou du rendu, ce n'est pas une petite perte — gardez-la comme capacité propre au fournisseur derrière un drapeau de fonctionnalité plutôt que de l'aplatir.

## Poids ouverts : l'analyseur fait partie du déploiement

Exécuter un modèle à poids ouverts n'hérite pas de l'appel d'outils gratuitement. La forme du fil est compatible OpenAI, mais l'*extraction* d'un appel d'outil à partir du texte brut du modèle est une question côté serveur que vous devez configurer.

- **vLLM** sert la forme `tools`/`tool_calls` compatible OpenAI sur `/v1/chat/completions`, mais exige `--enable-auto-tool-choice` plus un `--tool-call-parser` nommant un analyseur propre au modèle (l'ensemble fourni inclut `llama3_json`, `mistral`, `hermes`, `granite`, `jamba`, `deepseek_v3`, `pythonic` et d'autres, et des analyseurs personnalisés peuvent être enregistrés avec `--tool-parser-plugin`).
- Sans analyseur chargé, une requête avec un `tool_choice` nommé renvoie **HTTP 400**. La première utilisation d'un choix nommé paie aussi une latence unique de compilation de la machine à états.
- La réserve honnête est dans la documentation de vLLM elle-même : pour certains modèles au format Mistral, un appel **n'est pas garanti** même quand le choix d'outil est forcé. Tout contrat que votre agent construit sur « forcé veut dire forcé » a besoin d'un chemin de repli ici.

<PromptCard title="Servir un modèle à poids ouverts avec des appels d'outils fonctionnels (vLLM)">{`# The two flags are not optional: without them a named tool_choice returns 400.
vllm serve <model-id> \\
  --enable-auto-tool-choice \\
  --tool-call-parser hermes          # must match the model's tool-call format

# Then point any OpenAI-shaped client at it:
#   base_url = "http://localhost:8000/v1"
# Your adapter's "openai-chat" branch works unchanged — but keep a fallback
# for the documented case where a forced call does not arrive.`}</PromptCard>

Voir [Exécuter des modèles en local avec Ollama](/docs/models/run-models-locally-ollama) et [Agents de code locaux](/docs/models/local-coding-agents) pour la configuration environnante.

## Google a déplacé la documentation — et l'API

Assez d'actualité pour être signalé à part, car cela change la forme contre laquelle vous devriez écrire. La documentation d'appel de fonctions de Google a migré : la page sur `ai.google.dev` sert désormais par défaut une **nouvelle API Interactions** et redirige vers AI Studio, tandis que la forme classique Generate Content — `functionDeclarations`, `functionCall`, `functionResponse`, `tool_config.function_calling_config.mode` — est **explicitement étiquetée « Legacy »**.

La nouvelle API Interactions utilise une forme d'outil à plat plus proche de celle d'OpenAI : `{type: "function", name, description, parameters}`, la requête du modèle arrivant sous forme de `FunctionCallStep` portant `name` et `arguments`, et le mode réglé par `tool_choice` dans `generation_config` avec `auto`, `any` et `none`, plus `allowed_tools` pour restreindre les outils pouvant être appelés.

La lecture stratégique : **l'industrie converge vers la forme à plat d'OpenAI**, et Google vient de s'en rapprocher. Cela ne fait pas disparaître le problème — la scission de l'encodage des arguments et celle du champ d'identifiant survivent à la convergence — mais cela veut dire qu'une nouvelle intégration écrite aujourd'hui devrait viser la forme à plat, et que la colonne Gemini classique du tableau ci-dessus relève désormais de la maintenance plutôt que du neuf.

## La liste de contrôle de portabilité

<Steps items={[
  {title: "Mettre les quatre dialectes derrière un seul adaptateur, dès aujourd'hui", body: "Deux fonctions : une qui rend votre liste interne d'outils dans la forme de définition du fournisseur, et une qui normalise la réponse du fournisseur en {id, name, args}. Si des noms de fournisseurs apparaissent ailleurs dans votre base de code, vous porterez deux fois."},
  {title: "Normaliser l'encodage des arguments exactement une fois", body: "Analysez là où le fournisseur envoie une chaîne, laissez passer là où il envoie un objet, et faites d'un échec d'analyse un résultat d'outil plutôt qu'une exception."},
  {title: "Ne jamais supposer qu'un identifiant de corrélation existe", body: "Synthétisez un identifiant fondé sur l'index quand le fournisseur n'en fournit pas, et préservez strictement l'ordre du tableau pour que l'appariement positionnel fonctionne encore."},
  {title: "Traiter le choix d'outil forcé comme une capacité, pas comme un réglage", body: "Détectez-la. Elle n'est pas prise en charge sur les modèles Claude les plus récents, non fiable pour certains formats de modèles sous vLLM, et limitée en complexité de schéma dans le mode ANY de Gemini. Concevez le prompt pour que auto choisisse le bon outil, et gardez le forçage comme une optimisation."},
  {title: "Écrire un seul schéma qui satisfait le dialecte le plus étroit", body: "À plat, peu profond, required explicite, additionalProperties: false, aucun mot-clé exotique. Il passe le mode strict d'OpenAI, survit au sous-ensemble OpenAPI de Gemini, et les modèles le suivent mieux."},
  {title: "Décider consciemment ce à quoi vous renoncez", body: "Renvoyer une image depuis un outil, forcer un outil précis et le mode VALIDATED de Gemini sont de vraies capacités qui ne survivent pas au plus petit dénominateur commun. Gardez-les derrière des drapeaux plutôt que de prétendre que les fournisseurs sont identiques."},
  {title: "Tester la boucle, pas l'appel", body: "Un seul appel d'outil réussi ne prouve presque rien. Les bugs vivent dans l'aller-retour : le deuxième tour, deux appels à la fois, un outil qui échoue, et un résultat qui n'est pas une chaîne simple."}
]} />

<Flashcards title="Noms de champs à mémoriser" cards={[
  {front: "Anthropic : clé de schéma, bloc de requête, bloc de réponse", back: "input_schema sur l'outil ; un bloc de contenu tool_use avec id, name et input (un objet) ; un bloc tool_result avec tool_use_id, content et is_error optionnel. Le stop_reason de premier niveau est \"tool_use\"."},
  {front: "OpenAI Chat Completions : les trois noms de champs", back: "parameters sur l'objet function imbriqué ; tool_calls[] sur le message de l'assistant, où function.arguments est une CHAÎNE JSON ; un message de réponse avec role \"tool\" et tool_call_id."},
  {front: "OpenAI Responses : ce qui change par rapport à Chat Completions", back: "La définition d'outil devient à plat — {type: \"function\", name, parameters, strict}. La requête arrive comme élément function_call et la réponse est un élément function_call_output, et le champ d'identifiant est call_id plutôt que tool_call_id."},
  {front: "Gemini (classique) : les quatre noms", back: "tools: [{functionDeclarations: [...]}] ; une partie functionCall avec name, args (un objet) et id ; une partie functionResponse avec name, response (un objet structuré) et l'id correspondant."},
  {front: "Quels fournisseurs envoient les arguments sous forme de chaîne ?", back: "OpenAI (les deux API) et Mistral envoient une chaîne encodée en JSON à analyser. L'input d'Anthropic et l'args de Gemini sont déjà des objets. C'est le bug inter-fournisseurs le plus courant, et il échoue silencieusement."},
  {front: "Quel fournisseur n'a pas d'identifiant de corrélation ?", back: "Le message de résultat d'outil documenté d'Ollama n'a pas de tool_call_id — la corrélation est positionnelle et par nom d'outil. Synthétisez un identifiant fondé sur l'index dans votre adaptateur et ne réordonnez jamais les résultats."},
  {front: "Équivalents de tool_choice", back: "Anthropic auto / any / tool / none ; OpenAI \"auto\" / \"required\" / \"none\" ; Gemini VALIDATED / AUTO / ANY / NONE ; Mistral auto / any / none. Le forçage n'est pas pris en charge sur les modèles Claude les plus récents, qui renvoient une 400."},
  {front: "Les trois dialectes de schéma", back: "JSON Schema brut (Anthropic, OpenAI non strict, Mistral, Ollama) ; le sous-ensemble réduit du mode strict d'OpenAI (additionalProperties false, chaque propriété requise, racine objet) ; le sous-ensemble du schéma OpenAPI de Gemini — celui qui rejette le plus volontiers un schéma porté."},
  {front: "Les deux options obligatoires de vLLM", back: "--enable-auto-tool-choice et --tool-call-parser <nom> correspondant au format du modèle. Sans elles, un tool_choice nommé renvoie HTTP 400. Et pour certains modèles au format Mistral, la documentation dit qu'un appel n'est pas garanti même forcé."},
]} />

<Quiz questions={[
  {
    q: "Votre agent fonctionne sur Claude et vous le portez vers OpenAI. Les outils s'exécutent maintenant mais reçoivent des champs vides, sans aucune erreur de type. Quelle est la première chose à vérifier ?",
    options: [
      "Si le schéma de l'outil utilise un mot-clé JSON Schema non pris en charge",
      "Si vous avez analysé function.arguments, qu'OpenAI envoie sous forme de chaîne JSON alors que l'input d'Anthropic est déjà un objet",
      "Si tool_choice est réglé sur auto",
      "Si le modèle prend en charge les appels d'outils parallèles"
    ],
    answer: 1,
    explain: "Le tool_use.input d'Anthropic et le functionCall.args de Gemini arrivent sous forme d'objets ; le function.arguments d'OpenAI et l'arguments de l'API Responses arrivent sous forme de chaînes JSON. Accéder à des clés sur une chaîne échoue discrètement dans un langage dynamique, ce qui explique pourquoi cela ressemble à un modèle qui envoie de mauvais arguments. Normalisez l'encodage une fois, à la frontière de l'adaptateur."
  },
  {
    q: "Vous avez écrit un seul adaptateur et réglé tool_choice pour forcer un outil précis, parce que cette ligne paraissait identique chez tous les fournisseurs. Où échoue-t-elle ?",
    options: [
      "Chez Gemini, qui n'a aucun moyen de forcer un outil précis",
      "Chez OpenAI, qui a supprimé required",
      "Sur les modèles Claude les plus récents — any et tool renvoient une 400",
      "Nulle part ; le forçage est le seul réglage entièrement portable"
    ],
    answer: 2,
    explain: "C'est l'inverse de l'attente habituelle. Sur Claude Fable 5.2 et 5.1, Mythos 5.2 et 5.1, Opus 5.5 et Sonnet 5.5, les valeurs tool_choice any et tool renvoient une 400 ; le conseil est d'utiliser auto avec l'utilisation stricte d'outils à la place. Le required d'OpenAI et le ANY de Gemini fonctionnent toujours, et Gemini peut même restreindre à des outils nommés via allowed_function_names."
  },
  {
    q: "Vous faites tourner le même agent contre un fournisseur hébergé et un modèle Ollama local. Le modèle demande deux outils dans un tour et vos résultats sont attachés aux mauvais appels. Pourquoi ?",
    options: [
      "Ollama ne prend pas du tout en charge les appels d'outils parallèles",
      "Le message de résultat d'outil d'Ollama n'a pas de tool_call_id, donc la corrélation est positionnelle et par nom",
      "Ollama exige une option --tool-call-parser",
      "Ollama renvoie les arguments sous forme de chaîne et votre analyse les a réordonnés"
    ],
    answer: 1,
    explain: "Le message de résultat d'outil documenté d'Ollama ne porte aucun champ tool_call_id — contrairement au tool_use_id d'Anthropic, au tool_call_id / call_id d'OpenAI et à l'id de Gemini. Sans identifiant sur lequel s'appuyer, les résultats ne peuvent pas être renvoyés dans le désordre, et deux appels au même outil ne se distinguent que par la position. Synthétisez un identifiant fondé sur l'index dans l'adaptateur et préservez l'ordre. (L'option d'analyseur concerne vLLM, pas Ollama.)"
  },
  {
    q: "Un schéma qui fonctionne bien chez Anthropic est rejeté avec 400 INVALID_ARGUMENT par Gemini en mode ANY. Quelle est la cause la plus probable ?",
    options: [
      "Gemini exige additionalProperties: false sur chaque objet",
      "Le schéma est trop grand ou trop imbriqué — le mode ANY le compile en machine à états avec des limites",
      "Gemini ne prend pas en charge les propriétés enum",
      "La racine du schéma est un objet plutôt qu'un tableau"
    ],
    answer: 1,
    explain: "La documentation de Gemini dit qu'en mode ANY les schémas très grands ou profondément imbriqués peuvent être rejetés, parce que le schéma est compilé en machine à états avec des limites sur les états, les branchements et l'imbrication. Un schéma simplement verbeux ailleurs peut être invalide ici — c'est le principal argument pour écrire le schéma le plus plat qui fait le travail."
  }
]} />

<Callout type="takeaways" items={[
  "Un concept, quatre dialectes : les seules lignes qui diffèrent vraiment sont la clé du schéma (input_schema contre parameters), le champ des arguments et le nom de l'identifiant de corrélation.",
  "Les arguments sont une chaîne JSON chez OpenAI et Mistral, et un objet analysé chez Anthropic et Gemini — normalisez exactement une fois, à la frontière de l'adaptateur.",
  "Ollama ne fournit aucun identifiant de corrélation ; synthétisez-en un et ne réordonnez jamais les résultats d'outils.",
  "Forcer un appel d'outil est portable partout SAUF sur les modèles Claude les plus récents, qui renvoient une 400 sur any et tool — détectez la capacité au lieu de la supposer.",
  "Trois dialectes de schéma, donc écrivez pour le plus étroit : à plat, peu profond, required explicite, additionalProperties false, aucun mot-clé exotique.",
  "Les poids ouverts demandent une configuration côté serveur — vLLM veut --enable-auto-tool-choice plus un --tool-call-parser correspondant, et ne garantit pas un appel forcé pour tous les formats de modèles.",
  "Google étiquette désormais la forme Gemini classique Legacy et sa nouvelle API utilise la forme à plat d'OpenAI — visez la forme à plat pour tout nouveau développement.",
]} />

## Suite

- [Utilisation d'outils / appel de fonctions](/docs/api/tool-use) — la forme Anthropic en détail, y compris les trois règles de forme de message qui renvoient une 400
- [Porter des prompts d'un modèle à l'autre](/docs/models/porting-prompts-across-models) — ce qui se transfère et ce qui casse au-dessus du format de fil
- [La mise en cache des prompts chez les différents fournisseurs](/docs/models/prompt-caching-across-providers) — l'autre endroit où une optimisation d'apparence portable s'inverse discrètement
- [Passerelles d'IA : LiteLLM, OpenRouter, Portkey](/docs/models/ai-gateways-litellm-openrouter-portkey) — quand acheter la couche d'adaptation plutôt que de l'écrire

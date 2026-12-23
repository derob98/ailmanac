# Construa e conecte o seu primeiro servidor MCP

> Source: https://derob98.github.io/ailmanac/pt-BR/docs/walkthroughs/first-mcp-server · AILmanac (CC BY 4.0) · last verified 2026-12-07

Conecte o Claude aos seus dados por meio de uma construção MCP guiada.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Escreva um servidor MCP funcional, com uma ferramenta, em cerca de dez linhas de Python",
  "Declare-o ao Claude Code com um .mcp.json no nível do projeto",
  "Verifique se a ferramenta está mesmo sendo chamada — e depure quando não estiver",
  "Troque a ferramenta de brinquedo por uma capacidade real sem ampliar a sua superfície de ataque"
]} />

<VerifyNote lastVerified="2026-12-07" source="https://py.sdk.modelcontextprotocol.io/v2/migration/#fastmcp-renamed-to-mcpserver">
As APIs do SDK do MCP e a configuração evoluem — confirme na documentação oficial do MCP e na documentação de MCP do Claude Code.
</VerifyNote>

Vamos expor uma ferramenta personalizada ao Claude construindo um pequeno servidor [MCP](/docs/claude-code/mcp) e conectando-o. Vamos mantê-lo minimalista para que a *conexão* fique clara — depois você substitui pela sua lógica real.

## O que vamos construir

Um servidor stdio com uma ferramenta, `word_count`, que o Claude pode chamar. O mesmo padrão escala para "consultar meu banco de dados", "abrir um ticket", etc.

```mermaid
flowchart LR
  CC[Claude Code] -- call word_count --> S[Your MCP server]
  S -- result --> CC
```

## Passo 1 — O servidor

`server.py` (Python; uma versão em TypeScript está em [scaffolds de MCP](/docs/templates/mcp-config)):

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

Este é o SDK Python atual (2.x), em que a classe de servidor de alto nível é `MCPServer`. Tutoriais antigos importam `FastMCP` de `mcp.server.fastmcp`: essa classe foi renomeada no SDK 2.0 e, em um `pip install mcp` novo, o import antigo falha com `ModuleNotFoundError: No module named 'mcp.server.fastmcp'`. Troque o import como acima ou fixe `mcp<2` para continuar rodando código v1 ([guia de migração](https://py.sdk.modelcontextprotocol.io/v2/migration/#fastmcp-renamed-to-mcpserver)).

A docstring não é enfeite — é a descrição da ferramenta que o modelo lê para decidir se vai chamá-la. Docstring vaga, ferramenta sem uso.

## Passo 2 — Declare-o

Adicione ao `.mcp.json` na raiz do seu repositório:

```json
{ "mcpServers": {
  "text-tools": { "command": "python", "args": ["server.py"] }
} }
```

## Passo 3 — Conecte e teste

<Steps items={[
  {
    title: "Inicie o Claude Code no repositório",
    body: "O servidor é declarado na raiz do projeto, então o diretório de trabalho importa — inicie a partir do mesmo lugar onde está o .mcp.json."
  },
  {
    title: "Peça a ferramenta pelo nome",
    body: "Citar o servidor no primeiro pedido elimina qualquer ambiguidade entre o modelo ter *escolhido* não chamá-la e *não conseguir vê-la*."
  },
  {
    title: "Confirme que a chamada realmente aconteceu",
    body: "Você quer ver a invocação da ferramenta, não apenas uma resposta plausível. Um modelo consegue contar quatro palavras sozinho — isso não prova nada sobre a sua conexão."
  },
  {
    title: "Se a ferramenta não aparecer, divida o problema ao meio",
    body: "Rode primeiro o servidor sozinho: ele deve iniciar sem erros e continuar rodando. Se funcionar, a falha está no .mcp.json — geralmente um caminho relativo errado ou o interpretador errado no PATH."
  }
]} />

<PromptCard title="Prompt de verificação">
{`Use the text-tools server to count the words in: "the quick brown fox".`}
</PromptCard>

O Claude deve chamar `word_count` e reportar `4`.

## Passo 4 — Torne-o real

Substitua `word_count` pela sua capacidade de verdade — uma consulta a banco de dados, uma chamada a uma API interna, uma operação de arquivo. Adicione validação de entrada e retorne erros como resultados.

Retornar erros *como resultados*, em vez de lançar exceções, é o que permite ao modelo se recuperar: uma mensagem como `"no such project: foo"` leva a uma nova tentativa com o argumento corrigido, enquanto um servidor que caiu simplesmente desaparece da sessão.

## Checklist de segurança

:::warning[Um servidor é código + acesso]
- **Privilégio mínimo** — apenas os dados/ações de que ele precisa ([Protegendo Agentes](/docs/security/securing-agents)).
- **Valide as entradas** que o modelo envia.
- Dados não confiáveis que ele retorna podem carregar [injeção de prompt](/docs/security/prompt-injection).
- **Revise** qualquer servidor de terceiros antes de conectá-lo.
:::

<Quiz questions={[
  {
    q: "O Claude responde \"4\", mas você nunca vê uma chamada de ferramenta. O que você provou?",
    options: [
      "O servidor funciona — a resposta está correta",
      "Nada sobre a conexão; o modelo consegue contar quatro palavras sem ajuda",
      "Que o transporte stdio está mal configurado",
      "Que a docstring é longa demais"
    ],
    answer: 1,
    explain: "Uma resposta correta não é evidência de chamada de ferramenta. Sempre verifique a própria invocação — por isso a ferramenta de brinquedo deve ser algo que você possa ver acontecer, e não algo que o modelo consiga adivinhar."
  },
  {
    q: "Sua ferramenta está declarada, mas o Claude não a vê. O que você verifica primeiro?",
    options: [
      "Reescrever a docstring da ferramenta",
      "Trocar o transporte de stdio para HTTP",
      "Rodar o servidor isoladamente — ele deve iniciar sem erros e continuar rodando",
      "Mover o .mcp.json para o seu diretório home"
    ],
    answer: 2,
    explain: "Divida o problema: se o servidor roda bem sozinho, a falha está no .mcp.json (comumente um caminho relativo ou o interpretador errado). Se não roda, o bug é do servidor, não da conexão."
  },
  {
    q: "Por que retornar erros como resultados da ferramenta em vez de lançar uma exceção?",
    options: [
      "A especificação MCP não permite exceções",
      "Um erro retornado permite que o modelo o leia e tente de novo com argumentos corrigidos",
      "Deixa o servidor mais rápido",
      "Dispensa a validação de entrada"
    ],
    answer: 1,
    explain: "Um resultado que o modelo consegue ler vira um passo recuperável. Uma queda remove o servidor da sessão, e o modelo perde a capacidade por completo — e em geral não consegue dizer por quê."
  }
]} />

<Callout type="takeaways" items={[
  "Uma ferramenta, transporte stdio, .mcp.json no nível do projeto — esse é o servidor mínimo viável inteiro",
  "A docstring é o único sinal do modelo sobre quando chamar sua ferramenta; escreva-a como um contrato de API",
  "Verifique a invocação, não a resposta, ou você vai entregar uma conexão que nunca rodou",
  "Erros retornados como resultados são recuperáveis; exceções removem a capacidade silenciosamente"
]} />

## Próximos passos

- [Servidores MCP no Claude Code](/docs/claude-code/mcp)
- [Configuração de MCP e scaffolds de servidor](/docs/templates/mcp-config)
- [Uso de ferramentas / function calling](/docs/api/tool-use)

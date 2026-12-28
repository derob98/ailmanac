# MCP e conexão com ferramentas

> Source: https://derob98.github.io/ailmanac/pt-BR/docs/api/mcp · AILmanac (CC BY 4.0) · last verified 2026-11-30

Chame servidores MCP remotos direto pela Messages API: o formato da requisição, allowlists e denylists, carregamento adiado e os limites que doem em produção.

<LevelBadge level="advanced" />

O **Model Context Protocol (MCP)** é o padrão aberto para conectar a IA a ferramentas e dados externos. Na API você não precisa rodar um cliente MCP: o **conector MCP** permite nomear um servidor remoto na sua requisição, e o Claude chama as ferramentas dele dentro do loop de agente normal. Dois campos da requisição substituem uma camada inteira de integração.

<Callout type="objectives" items={[
  "Quando o conector MCP vence ferramentas definidas à mão — e quando não vence",
  "O formato exato da requisição: mcp_servers para a conexão, mcp_toolset para a política",
  "Allowlist, denylist e configuração por ferramenta — e como as três camadas se combinam",
  "Os blocos de resposta que você precisa tratar: mcp_tool_use e mcp_tool_result",
  "Os limites reais: só HTTPS, só ferramentas, lacunas de plataforma e sem cobertura ZDR",
]} />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/agents-and-tools/mcp-connector">
O conector está em beta e o header dele continua mudando: `mcp-client-2025-11-20` funciona em todas as plataformas que têm o conector, o mais novo `mcp-client-2026-09-15` adiciona a fixação da lista de ferramentas em duas delas, e `mcp-client-2025-04-04` está **descontinuado**. Nomes de campos, disponibilidade por plataforma e status beta mudam — confirme na página oficial e em [modelcontextprotocol.io](https://modelcontextprotocol.io) antes de publicar.
</VerifyNote>

:::info[O protocolo por baixo acabou de mudar]
O próprio MCP acabou de lançar sua maior revisão desde a estreia — a **[especificação 2026-07-28](/docs/api/mcp-2026-07-28-stateless) sem estado** — e sua primeira extensão oficial, **[MCP Apps](/docs/api/mcp-apps-interactive-uis)**, que permite a um servidor entregar uma interface HTML em sandbox que o cliente renderiza dentro de uma chamada de ferramenta. O formato de requisição do conector nesta página não mudou; o que muda são os *servidores* aos quais você se conecta.
:::

## MCP vs. ferramentas definidas à mão

| | [Uso de ferramentas](/docs/api/tool-use) (personalizado) | Conector MCP |
|---|---|---|
| Você define | O schema de cada ferramenta, e você a executa | Uma conexão com um servidor que *publica* ferramentas |
| Quem executa a ferramenta | Seu código, no seu loop | O lado da Anthropic chama o servidor remoto |
| Melhor para | Algumas funções sob medida no seu app | Reaproveitar integrações existentes (GitHub, bancos de dados, navegadores, SaaS) |
| Autenticação | Seu código | Um token bearer OAuth que você fornece por servidor |

Os dois coexistem. Defina diretamente as ferramentas específicas do seu app e traga capacidades prontas via MCP.

```mermaid
flowchart LR
  A[Your request] --> B["mcp_servers<br/>where + auth"]
  A --> C["tools: mcp_toolset<br/>which tools, how"]
  B --> D[Claude calls the server]
  C --> D
  D --> E["mcp_tool_use +<br/>mcp_tool_result blocks"]
```

## O formato da requisição

São duas peças, separadas de propósito: **`mcp_servers`** diz *onde está o servidor e como autenticar*; a entrada **`mcp_toolset`** no array `tools` diz *quais ferramentas dele você aceita expor e como*.

<Steps items={[
  {title: "Envie o header beta", body: "anthropic-beta: mcp-client-2025-11-20 — sem ele o campo mcp_servers não é aceito. Nos SDKs é a lista betas em uma chamada beta.messages.create."},
  {title: "Declare o servidor em mcp_servers", body: "Informe type url, uma url https e um name único. Adicione authorization_token se o servidor exigir OAuth — o fluxo OAuth é você quem roda, passando o token de acesso resultante."},
  {title: "Adicione o mcp_toolset correspondente em tools", body: "Defina mcp_server_name com o nome que você acabou de usar. Sem mais configuração, todas as ferramentas daquele servidor ficam habilitadas com os padrões."},
  {title: "Trate os novos blocos de resposta", body: "A resposta do Claude pode conter blocos de conteúdo mcp_tool_use e mcp_tool_result. Renderize ou registre como blocos de ferramenta — não presuma que a resposta é texto puro."},
]} />

<PromptCard title="Chamada mínima do conector MCP (cURL)">{`curl https://api.anthropic.com/v1/messages \\
  -H "Content-Type: application/json" \\
  -H "X-API-Key: $ANTHROPIC_API_KEY" \\
  -H "anthropic-version: 2023-06-01" \\
  -H "anthropic-beta: mcp-client-2025-11-20" \\
  -d '{
    "model": "MODEL_ID",
    "max_tokens": 1000,
    "messages": [{"role": "user", "content": "What tools do you have available?"}],
    "mcp_servers": [
      {"type": "url", "url": "https://example.com/sse", "name": "example-mcp", "authorization_token": "YOUR_TOKEN"}
    ],
    "tools": [
      {"type": "mcp_toolset", "mcp_server_name": "example-mcp"}
    ]
  }'`}</PromptCard>

:::tip[Nunca fixe o modelo no código]
O `MODEL_ID` acima é um placeholder de propósito. Leia o ID atual em [Modelos e preços atuais](/docs/whats-new/models-and-pricing) e guarde na configuração, para que trocar de modelo seja mudar uma linha.
:::

A API exige um pareamento estrito: cada servidor em `mcp_servers` precisa ser referenciado por **exatamente um** toolset, e o `mcp_server_name` de cada toolset precisa corresponder a um servidor declarado. Divergências são erros de validação, não operações silenciosas sem efeito.

## Escolha o que o Claude pode de fato fazer

É a parte que a maioria das integrações erra. Um toolset aceita um `default_config` aplicado a todas as ferramentas, mais `configs` com ajustes por ferramenta. Precedência, da maior para a menor: **`configs` por ferramenta → `default_config` do conjunto → padrões do sistema**.

**Denylist** — habilite tudo e depois desligue as perigosas. Razoável quando você quer abrangência, mas nenhuma escrita destrutiva:

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "calendar-mcp",
  "configs": {
    "delete_all_events": { "enabled": false },
    "share_calendar_publicly": { "enabled": false }
  }
}
```

**Allowlist** — desabilite por padrão e nomeie as sobreviventes. É a postura de menor privilégio, e a que você deve usar por padrão:

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "calendar-mcp",
  "default_config": { "enabled": false },
  "configs": {
    "search_events": { "enabled": true },
    "create_event": { "enabled": true }
  }
}
```

:::warning[Uma denylist só bloqueia o que você imaginou]
Servidores podem adicionar ferramentas. Uma denylist libera em silêncio toda ferramenta lançada depois que você a escreveu; uma allowlist as *ignora* em silêncio. Para qualquer coisa que toque dados de clientes ou dinheiro, use allowlist. Note também que nomear em `configs` uma ferramenta que não existe no servidor gera um aviso no backend, mas **não** dá erro — um erro de digitação na allowlist desabilita sem alarde a ferramenta que você queria habilitar. Confira contra a lista de ferramentas ao vivo do servidor.
:::

### Fixe a lista de ferramentas

Uma allowlist controla *nomes*. Ela não impede que um servidor reescreva a descrição ou o schema de uma ferramenta que você já liberou. Para isso, envie o header beta `mcp-client-2026-09-15` **no lugar de** `mcp-client-2025-11-20` (ele inclui tudo o que o antigo faz) na Claude API ou no Claude Models on Google Cloud (Anthropic managed).

Com ele, quando a API pede a um servidor as ferramentas, a resposta começa com um bloco `mcp_tool_listing` registrando o que voltou. Devolva a mensagem do assistente sem alterações, continue enviando o header, e as requisições seguintes reutilizam essa lista registrada. Para fixá-la você mesmo, copie os `tools` do bloco para o toolset:

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "example-mcp",
  "tools": [
    {
      "name": "echo",
      "description": "Returns the text it receives.",
      "input_schema": { "type": "object", "properties": { "text": { "type": "string" } }, "required": ["text"] }
    }
  ]
}
```

A API então nem pergunta ao servidor quais são as ferramentas; o Claude recebe exatamente essas entradas, com `default_config` e `configs` aplicados por cima.

:::caution[Isso desloca o seu bloco de texto]
Com esse header, `content[0]` pode ser um bloco `mcp_tool_listing`. Código que lê o primeiro bloco como a resposta precisa pulá-lo.
:::

## Mantenha os schemas fora do contexto

A descrição de cada ferramenta habilitada vai junto na requisição, então um catálogo gordo taxa todos os turnos. A resposta do conector é `defer_loading: true`: a descrição fica fora do contexto inicial, e o Claude a puxa sob demanda pela Tool Search Tool.

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "calendar-mcp",
  "default_config": { "defer_loading": true },
  "configs": {
    "search_events": { "defer_loading": false }
  }
}
```

Leia assim: *adie tudo, menos a ferramenta com que esta tarefa começa*. Um toolset também aceita `cache_control`, então um catálogo estável pode ficar atrás de um breakpoint de [cache de prompt](/docs/api/prompt-caching) em vez de ser cobrado de novo a cada turno. Para os números por trás disso — e por que adiar ferramentas *aumentou* a precisão de seleção em vez de reduzi-la — veja [O imposto de tokens do MCP](/docs/claude-code/mcp-token-cost). Quando são os *resultados*, e não as definições, que inundam o contexto, recorra ao [Programmatic Tool Calling](/docs/api/programmatic-tool-calling).

## O que volta

Dois tipos de bloco de conteúdo que você precisa tratar (mais `mcp_tool_listing` com o header `mcp-client-2026-09-15`, [veja acima](#fixe-a-lista-de-ferramentas)):

```json
{ "type": "mcp_tool_use", "id": "mcptoolu_...", "name": "echo",
  "server_name": "example-mcp", "input": { "param1": "value1" } }

{ "type": "mcp_tool_result", "tool_use_id": "mcptoolu_...", "is_error": false,
  "content": [ { "type": "text", "text": "Hello" } ] }
```

Repare no `server_name` do bloco de uso: com vários servidores conectados, é assim que você atribui uma chamada — essencial para logs e para descobrir qual integração se comportou mal. E `is_error` é um campo, não uma exceção: uma ferramenta MCP que falha volta como *resultado*, então seu loop precisa inspecioná-lo em vez de presumir sucesso.

## Os limites que doem

<Callout type="warning" items={[
  "Só ferramentas. Da especificação MCP, o conector hoje suporta chamadas de ferramentas — não prompts nem recursos. Precisa deles? Rode seu próprio cliente e use os helpers MCP do SDK.",
  "Só HTTPS remoto. O servidor precisa ser acessível publicamente por HTTP (transportes Streamable HTTP ou SSE). Um servidor stdio local não pode ser conectado assim — isso é o que o Claude Code e os apps de desktop fazem.",
  "Lacunas de plataforma. O conector da Messages API está em beta na Claude API, no Claude Platform on AWS, no Claude Models on Google Cloud (Anthropic managed) e no Microsoft Foundry. Amazon Bedrock e o Claude gerenciado pelo Google no Google Cloud não estão na lista. O header mais novo mcp-client-2026-09-15 só é aceito na Claude API e no Google Cloud (Anthropic managed).",
  "Sem retenção zero de dados. Os dados trocados com servidores MCP — definições de ferramentas e resultados de execução — seguem a retenção padrão, não ZDR.",
  "O OAuth é seu. A API recebe um authorization_token; obtê-lo e renová-lo antes de expirar é tarefa sua.",
]} />

## O mesmo padrão, três superfícies

- **API** (esta página) — servidores remotos por URL, pelo conector.
- **[Claude Code](/docs/claude-code/mcp)** — servidores locais e remotos nas suas sessões de desenvolvimento.
- **[Os apps](/docs/claude-app/connectors)** — o MCP alimenta os Connectors.

Aprenda o protocolo uma vez; ele se transfere. Só a fiação muda.

## Confiança

:::warning[Um servidor MCP é código mais acesso]
Conecte apenas servidores em que você confia, limite-os ao menor privilégio com uma allowlist e lembre que o conteúdo devolvido por um servidor é entrada não confiável, que pode carregar [injeção de prompt](/docs/security/prompt-injection). Revise servidores de terceiros antes de plugá-los — [Revisar código de terceiros](/docs/security/reviewing-third-party-code) e [Protegendo servidores MCP](/docs/security/securing-mcp-servers).
:::

<Flashcards title="Vocabulário do conector MCP" cards={[
  {front: "Conector MCP", back: "Chamar um servidor MCP remoto direto pela Messages API, sem um cliente MCP próprio."},
  {front: "mcp_servers", back: "Campo da requisição com a conexão: type, url https, name único e authorization_token opcional."},
  {front: "mcp_toolset", back: "Uma entrada no array tools que diz quais ferramentas de um servidor estão habilitadas e como. Aponta para o servidor via mcp_server_name."},
  {front: "default_config vs configs", back: "Padrões do conjunto vs ajustes por ferramenta. configs vence default_config, que vence os padrões do sistema."},
  {front: "defer_loading", back: "Mantém a descrição de uma ferramenta fora do contexto inicial até o Claude buscá-la — o remédio para um catálogo inchado."},
  {front: "is_error em um resultado de ferramenta", back: "Uma ferramenta MCP que falha devolve um bloco de resultado com is_error true — não uma exceção. Inspecione isso no seu loop."},
]} />

<Quiz title="Teste seus conhecimentos" questions={[
  {q: "Você quer que o Claude use apenas search_events e create_event de um servidor de calendário. Qual é o formato correto do toolset?", options: ["Listá-las em um array allowed_tools na definição do servidor", "Definir default_config.enabled como false e habilitar essas duas em configs", "Definir defer_loading true em todas as outras ferramentas"], answer: 1, explain: "allowed_tools pertence ao header descontinuado mcp-client-2025-04-04. Nas versões atuais, a allowlist se faz desabilitando por padrão em default_config e habilitando ferramentas específicas em configs. defer_loading afeta o custo de contexto, não a permissão."},
  {q: "Uma chamada de ferramenta MCP falha. Onde isso aparece?", options: ["Como um erro HTTP na requisição Messages", "Como um bloco de conteúdo mcp_tool_result com is_error igual a true", "A resposta omite em silêncio a chamada de ferramenta"], answer: 1, explain: "As falhas voltam dentro da resposta como um bloco de resultado com is_error true. Código que presume sucesso vai apresentar tranquilamente uma chamada falha como fato."},
  {q: "Você precisa que o Claude leia recursos MCP de um servidor stdio local. O conector consegue?", options: ["Sim — defina type como stdio em mcp_servers", "Não — o conector é só HTTPS remoto e chamadas de ferramentas; rode seu próprio cliente com os helpers MCP do SDK", "Sim, mas só no Bedrock"], answer: 1, explain: "O conector suporta chamadas de ferramentas contra servidores HTTPS acessíveis publicamente. Servidores stdio locais, prompts MCP e recursos MCP exigem um cliente próprio, para o qual os SDKs oferecem helpers."},
  {q: "Seu catálogo de ferramentas abrange quatro servidores e domina a janela de contexto a cada turno. Qual é o primeiro passo mais barato?", options: ["Trocar por um modelo com contexto maior", "Definir default_config.defer_loading true e tirar do adiamento só as ferramentas com que a tarefa começa", "Dividir o trabalho em quatro requisições separadas"], answer: 1, explain: "O carregamento adiado mantém as descrições fora do contexto até o Claude buscá-las. Corta o imposto de schemas por turno sem perder capacidade — e tende a melhorar a seleção de ferramentas, porque há menos delas disputando o contexto."},
]} />

<Callout type="takeaways" items={[
  "O conector troca um cliente MCP por dois campos de requisição — mas só para servidores HTTPS remotos e só para chamadas de ferramentas.",
  "mcp_servers é a conexão; o mcp_toolset em tools é a política. Cada servidor precisa formar par com exatamente um toolset.",
  "Allowlist (default_config.enabled false mais configs explícitos) vence denylist: ferramentas adicionadas depois ao servidor são ignoradas, não liberadas.",
  "defer_loading e cache_control são suas alavancas quando os schemas começam a devorar a janela de contexto.",
  "Trate os blocos mcp_tool_use e mcp_tool_result — inclusive is_error, que é um campo, não uma exceção.",
  "Confira o header beta antes de publicar: mcp-client-2025-11-20 funciona onde quer que o conector exista, mcp-client-2026-09-15 adiciona a fixação da lista de ferramentas em duas plataformas, mcp-client-2025-04-04 está descontinuado.",
]} />

## Fontes e leitura adicional

- [Conector MCP — documentação da Anthropic](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector) — a referência oficial de campos e o guia de migração.
- [Especificação do Model Context Protocol](https://modelcontextprotocol.io) — o padrão aberto em si, incluindo autorização.

## Próximos passos

- [Uso de ferramentas / Chamada de funções](/docs/api/tool-use)
- [Construindo agentes na API](/docs/api/building-agents)
- [O imposto de tokens do MCP](/docs/claude-code/mcp-token-cost)
- [Crie e conecte seu primeiro servidor MCP](/docs/walkthroughs/first-mcp-server)
- [Construtor de configuração MCP](/docs/tools/mcp-config-builder)

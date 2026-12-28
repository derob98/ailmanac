# Conecte o Claude a ferramentas e agentes locais com MCP

> Source: https://derob98.github.io/ailmanac/pt-BR/docs/models/claude-mcp-local-tools · AILmanac (CC BY 4.0) · last verified 2026-12-08

O Model Context Protocol deixa o Claude orquestrar ferramentas, dados e agentes rodando de forma privada na sua própria máquina — a sinergia Claude-como-cérebro, capacidades-locais. Adicione ou construa um servidor MCP local.

<LevelBadge level="intermediate" />

Você quer que o Claude seja o **cérebro** e a sua máquina forneça as **mãos** — ler seus arquivos, consultar seu banco de dados, rodar seu script, até chamar um modelo local ou um agente local, tudo sem os seus dados saírem do laptop. Essa sinergia já tem um padrão: o **Model Context Protocol (MCP)**. Em uma frase: o MCP é um padrão aberto que deixa um cliente de IA chamar ferramentas e dados externos através de pequenos programas chamados **servidores MCP** — e esses servidores podem rodar de forma privada, localmente, na sua própria máquina. Esta página mostra o que é o MCP, como a arquitetura local se encaixa, como **adicionar** um servidor local ao Claude e como **construir** um pequeno servidor seu.

<Callout type="objectives" items={[
  "Explicar o MCP em uma frase — um padrão aberto para que um cliente de IA chame ferramentas e dados externos via servidores MCP",
  "Ver a arquitetura local: um cliente MCP (Claude Code / Claude Desktop) falando com um servidor MCP local por stdio",
  "Entender por que ISSO É a sinergia Claude-como-cérebro + capacidades-locais que você quer",
  "Adicionar um servidor MCP local ao Claude com um comando",
  "Construir um pequeno servidor MCP que expõe uma ferramenta",
  "Conhecer a fronteira de confiança — servidores MCP agem com os SEUS privilégios, então instale só o que você confia",
]} />

## O que é o MCP (em uma frase)

**O MCP é um padrão aberto para conectar aplicações de IA a sistemas externos.** Um cliente de IA (como o Claude) fala um protocolo; qualquer **servidor MCP** que o fale pode se plugar e oferecer novas habilidades ao cliente. A analogia oficial é uma **porta USB-C para IA**: em vez de uma integração sob medida por ferramenta, você constrói para um conector e ele funciona em todo lugar.

A Anthropic introduziu e abriu o código do MCP, e desde o primeiro dia ele veio com **suporte a servidor MCP local** para que o Claude pudesse se conectar a sistemas internos e conjuntos de dados rodando na sua própria máquina.

<VerifyNote lastVerified="2026-12-08" source="https://modelcontextprotocol.io/">
Números de adoção, a data de revisão da spec, a governança (a tutela do MCP) e o elenco exato de clientes que suportam MCP mudam com frequência. Trate qualquer número específico como perecível e confirme em <a href="https://modelcontextprotocol.io/">modelcontextprotocol.io</a> e no anúncio da Anthropic. Os fatos duráveis — o MCP é um padrão aberto, cliente ↔ servidor, servidores podem rodar localmente, amplamente adotado entre clientes — são estáveis.
</VerifyNote>

Um servidor MCP pode expor três tipos de coisa ao cliente:

- **Tools (ferramentas)** — ações que o modelo pode chamar (ler um arquivo, rodar uma consulta, bater numa API). É o mesmo formato do [uso de ferramentas](/docs/api/tool-use) nativo do modelo: uma capacidade nomeada com entradas tipadas.
- **Resources (recursos)** — dados que o cliente pode ler (arquivos, registros, documentos).
- **Prompts** — templates de prompt reutilizáveis e parametrizados que o servidor oferece.

Para esta página, o destaque são as **tools**: um servidor MCP local é como você entrega ao Claude uma nova capacidade privada.

## Por que essa é a sinergia que você quer

O que as pessoas querem dizer com "Claude como o cérebro, meu computador como o corpo" é exatamente a divisão cliente/servidor do MCP:

- **O Claude é o orquestrador.** Ele lê o seu objetivo, decide qual ferramenta chamar, a chama, lê o resultado e decide o próximo passo.
- **Os servidores MCP locais são as capacidades.** Cada um é um pequeno programa que *você* roda na *sua* máquina: um servidor de filesystem, um servidor de banco de dados, um wrapper em torno de um script local, até um servidor que chama um [modelo local](/docs/models/local-ai-agents) ou passa trabalho a um agente local.

Como o servidor roda localmente e o Claude fala com ele pela entrada/saída padrão da sua própria máquina, **os seus dados e ações ficam no seu hardware** — o modelo orquestra, mas as leituras de arquivo, o SQL e a execução do script acontecem localmente. Essa é a versão que preserva a privacidade do trabalho agêntico: cérebro na nuvem (ou local também), mãos estritamente na sua máquina.

E como o MCP é **um padrão aberto adotado por muitos clientes**, um servidor que você constrói não fica preso a um único app. O mesmo servidor local que você conecta ao [Claude Code](/docs/claude-code/what-is-claude-code) pode ser usado por outros clientes que falam MCP — construa uma vez, reuse em todo lugar.

## A arquitetura local

A menor imagem útil tem duas partes e um canal:

- **Cliente MCP (host).** O app de IA — por exemplo o [Claude Code](/docs/claude-code/what-is-claude-code) ou o Claude Desktop. Ele contém o modelo e decide quais ferramentas chamar.
- **Servidor MCP.** Um processo separado que anuncia tools/resources/prompts e os executa quando solicitado.
- **Transporte.** Para servidores locais, o cliente inicia o servidor como um subprocesso e eles falam por **stdio** (entrada/saída padrão) usando mensagens JSON-RPC. Sem rede, sem porta — apenas um pipe local entre dois processos na sua máquina. (Servidores remotos também existem, por HTTP; esta página é sobre o caso local, por stdio.)

```
┌─────────────────────────┐         stdio (JSON-RPC)        ┌──────────────────────────┐
│  MCP CLIENT / HOST       │ ──── launches as subprocess ──▶ │  LOCAL MCP SERVER         │
│  Claude Code / Desktop   │ ◀── tools/resources/prompts ─── │  filesystem · db · script │
│  (the model = the brain) │                                 │  · local model / agent    │
└─────────────────────────┘                                  └──────────────────────────┘
                                                              runs on YOUR machine, YOUR data
```

O modelo nunca toca no seu disco diretamente — ele pede ao servidor local, e o servidor (rodando com as suas permissões) faz o trabalho e retorna um resultado.

## Adicione um servidor MCP local ao Claude

O caminho mais rápido é o comando `claude mcp add` do Claude Code, que registra um servidor que o cliente iniciará por stdio. O formato geral é um nome, depois o comando que inicia o servidor.

<Steps items={[
  {title: "Escolha um servidor que você confia", body: "Comece com um servidor de referência oficial (ex.: o servidor de filesystem) para que o comportamento seja conhecido. O grupo de direção (steering group) do MCP mantém um pequeno conjunto de servidores MCP de referência que você pode rodar localmente — filesystem, git, memory, fetch, time e mais alguns."},
  {title: "Registre-o no cliente", body: "Use `claude mcp add <name> -- <command...>`. A parte depois de `--` é exatamente o comando que o Claude Code vai rodar para iniciar o servidor como subprocesso local; ele fala com ele por stdio."},
  {title: "Confirme que carregou", body: "Rode `claude mcp list` para ver os servidores registrados, depois inicie uma sessão e pergunte ao Claude quais ferramentas ele tem agora. As ferramentas do servidor devem aparecer como capacidades chamáveis."},
  {title: "Use-o em uma tarefa", body: "Dê ao Claude um objetivo que precise da nova capacidade (\"leia os arquivos em ./notes e resuma-os\"). O Claude chama as ferramentas do servidor; o trabalho acontece localmente."},
]} />

Um `claude mcp add` mínimo para um servidor de filesystem local (tudo depois de `--` é o comando de inicialização):

<PromptCard title="Adicione um servidor MCP de filesystem local ao Claude Code">{`claude mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /path/to/allowed/dir`}</PromptCard>

Se você preferir editar a config diretamente, um servidor stdio é declarado pelo comando que o inicia. O formato é assim:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/dir"]
    }
  }
}
```

<VerifyNote lastVerified="2026-12-08" source="https://modelcontextprotocol.io/">
Os subcomandos exatos de `claude mcp`, os escopos de configuração, a localização do arquivo de config e os nomes precisos dos pacotes dos servidores de referência evoluem. Confirme a sintaxe atual no <a href="/docs/claude-code/mcp">guia de MCP do Claude Code</a> e no repositório de servidores de referência antes de depender de uma flag ou nome de pacote específico.
</VerifyNote>

## Construa um pequeno servidor MCP

Um servidor é apenas um programa que usa um SDK do MCP, declara uma ferramenta e a serve por stdio. Aqui está a ideia inteira em TypeScript com o SDK v2 (`@modelcontextprotocol/server`) — uma ferramenta que soma dois números (troque o corpo por "rode meu script", "consulte meu BD", "chame meu modelo local"):

```bash
npm install @modelcontextprotocol/server zod
```

```ts
import { McpServer } from "@modelcontextprotocol/server";
import { serveStdio } from "@modelcontextprotocol/server/stdio";
import { z } from "zod";

// serveStdio may build more than one instance, so return a fresh server each call.
function createServer() {
  const server = new McpServer({ name: "my-local-tools", version: "0.1.0" });

  // Declare ONE tool. Inputs are typed; the body runs locally with your privileges.
  server.registerTool(
    "add",
    {
      description: "Add two numbers",
      inputSchema: z.object({ a: z.number(), b: z.number() }),
    },
    async ({ a, b }) => ({
      content: [{ type: "text", text: String(a + b) }],
    }),
  );

  return server;
}

// Talk to the client over stdio — this is what makes it a LOCAL server.
serveStdio(createServer);
```

O `serveStdio` negocia a revisão do protocolo com cada cliente, então o servidor atende tanto os clientes atuais (2026-07-28) quanto os mais antigos. O padrão da v1, `server.connect(new StdioServerTransport())`, ainda compila, mas um servidor ligado dessa forma só atende clientes da era 2025. Primeiro compile para JavaScript (`npx tsc`) e depois aponte o Claude para o arquivo gerado.

Registre-o no Claude exatamente como qualquer outro servidor stdio — aponte o comando de inicialização para o seu arquivo:

<PromptCard title="Adicione o seu próprio servidor local ao Claude Code">{`claude mcp add my-local-tools -- node /abs/path/to/server.js`}</PromptCard>

Esse é o loop completo: o Claude (cérebro) vê uma nova ferramenta, a chama quando relevante, e o seu código (mãos) roda localmente e retorna o resultado. Como ele fala o mesmo protocolo aberto, este servidor também funciona em outros clientes MCP sem mudanças.

<Callout type="warning" items={["Servidores MCP rodam com os seus privilégios e podem tomar ações reais — instale apenas servidores que você confia e fique atento a prompt-injection via resultados de ferramentas."]} />

## Teste-se

<Quiz title="Teste-se" questions={[{q: "Em uma frase, o que é o MCP?", options: ["Um novo modelo Claude", "Um padrão aberto que deixa um cliente de IA chamar ferramentas e dados externos via servidores MCP", "Um banco de dados só na nuvem para prompts"], answer: 1, explain: "O MCP é um padrão aberto para que uma aplicação de IA (o cliente) se conecte a sistemas externos através de servidores MCP que expõem tools, resources e prompts."}, {q: "Para um servidor MCP LOCAL, como o cliente costuma falar com ele?", options: ["Por um endpoint HTTPS público", "Iniciando-o como subprocesso e trocando JSON-RPC por stdio", "Enviando os seus arquivos para a Anthropic"], answer: 1, explain: "Um servidor local é iniciado pelo cliente como subprocesso; eles se comunicam por stdio (entrada/saída padrão) — sem rede, os dados ficam na sua máquina."}, {q: "Por que construir um servidor MCP compensa entre ferramentas?", options: ["Porque cada cliente precisa do seu próprio protocolo custom", "Porque o MCP é um padrão aberto adotado por muitos clientes, então um servidor que você constrói funciona entre eles", "Porque servidores só rodam dentro do Claude Desktop"], answer: 1, explain: "O MCP é amplamente adotado entre clientes. Construa um servidor uma vez para o padrão aberto e vários clientes que falam MCP podem usá-lo."}, {q: "Qual é a principal razão para avaliar um servidor antes de instalá-lo?", options: ["Ele pode ser lento", "Servidores MCP rodam com os seus privilégios e podem tomar ações reais, além disso resultados de ferramentas podem carregar prompt-injection", "Servidores custam dinheiro por chamada"], answer: 1, explain: "Um servidor MCP local executa com as suas permissões e pode agir na sua máquina; servidores não confiáveis — ou conteúdo malicioso retornado como resultado de ferramenta — são um risco real."}]} />

<Flashcards cards={[{front: "MCP, em uma frase?", back: "Um padrão aberto para que um cliente de IA (Claude) chame ferramentas e dados externos através de servidores MCP."}, {front: "O que roda onde no setup local?", back: "O modelo/cérebro é o cliente MCP; a capacidade é um servidor MCP local — um pequeno programa na SUA máquina que o cliente inicia e com o qual fala por stdio."}, {front: "O que um servidor pode expor?", back: "Tools (ações chamáveis), resources (dados legíveis) e prompts (templates reutilizáveis). As tools são o destaque para dar ao Claude uma nova capacidade local."}, {front: "Por que essa é a sinergia 'Claude-como-cérebro + mãos-locais'?", back: "O Claude orquestra; o servidor local faz as leituras de arquivo / SQL / script / chamadas a modelo local no seu hardware, então os seus dados e ações ficam na sua máquina."}, {front: "Adicionar um servidor local ao Claude Code?", back: "claude mcp add <name> -- <comando para iniciar o servidor> — o comando depois de -- é rodado como subprocesso local e falado por stdio."}, {front: "Construir um — as três peças?", back: "Use um SDK do MCP, registerTool(...) com um schema de entrada tipado, depois conecte um StdioServerTransport. O corpo da ferramenta é o seu código local."}, {front: "Construa uma vez, reuse onde?", back: "Em qualquer cliente que fale MCP — o MCP é amplamente adotado, então um servidor não fica preso a um app."}, {front: "A regra de confiança?", back: "Servidores rodam com os seus privilégios e podem tomar ações reais; instale apenas os que você confia e cuidado com prompt-injection chegando via resultados de ferramentas."}]} />

<Callout type="takeaways" items={["O MCP é um padrão aberto para que um cliente de IA chame ferramentas e dados externos via servidores MCP — a Anthropic o introduziu com suporte a servidor local desde o começo.", "A arquitetura local é simples: um cliente MCP (Claude Code / Desktop) inicia um servidor MCP local como subprocesso e fala com ele por stdio — os seus dados ficam na sua máquina.", "Essa é a sinergia Claude-como-cérebro + capacidades-locais: o Claude orquestra; servidores locais (filesystem, BD, um script, até um modelo ou agente local) fornecem as mãos.", "Adicione um servidor com um comando (claude mcp add ... -- <comando de inicialização>); construa um com um SDK do MCP registrando uma ferramenta e conectando um transporte stdio.", "O MCP é amplamente adotado, então um servidor local que você constrói funciona entre muitos clientes — construa uma vez, reuse em todo lugar.", "Servidores agem com os seus privilégios: instale só o que você confia e trate resultados de ferramentas como um possível vetor de prompt-injection."]} />

## Próximo

- Use MCP a partir do terminal no dia a dia → [Claude Code: MCP](/docs/claude-code/mcp)
- O que é o orquestrador → [O que é Claude Code](/docs/claude-code/what-is-claude-code)
- O formato de tool-calling que as ferramentas MCP seguem → [Uso de ferramentas](/docs/api/tool-use)
- Rode o modelo ou agente local que um servidor pode envelopar → [Agentes de IA locais](/docs/models/local-ai-agents)

## Fontes e leitura adicional

- [Model Context Protocol — site oficial](https://modelcontextprotocol.io/)
- [Arquitetura e conceitos do MCP](https://modelcontextprotocol.io/docs/learn/architecture)
- [Construa um servidor MCP (guia oficial)](https://modelcontextprotocol.io/docs/develop/build-server)
- [Introducing the Model Context Protocol — Anthropic](https://www.anthropic.com/news/model-context-protocol)
- [Servidores MCP de referência (filesystem, git, fetch, …)](https://github.com/modelcontextprotocol/servers)
- [Model Context Protocol — Wikipedia (visão geral e adoção)](https://en.wikipedia.org/wiki/Model_Context_Protocol)

# Grok para Usuários do Claude

> Source: https://derob98.github.io/ailmanac/pt-BR/docs/models/grok-for-claude-users · AILmanac (CC BY 4.0) · last verified 2026-12-06

Fluente em Claude, mas precisa do Grok da xAI? As diferenças que importam — busca em tempo real no X/web, uma API compatível com OpenAI e o agente de código Grok Build — além de tudo o que se transfere.

<LevelBadge level="beginner" />

Você já pensa em Claude. Aí um colega de equipe jura pelo **Grok** para perguntas sobre o que está acontecendo *agora*, um projeto precisa de um assistente conectado direto ao X/Twitter, ou alguém te entrega uma base de código no formato da OpenAI e pede para apontá-la para a xAI. Boa notícia: quase tudo o que você sabe se transfere — e em um aspecto (a API) a troca é quase de graça. Esta página mapeia seu modelo mental do Claude sobre o **Grok da xAI**, sinaliza o punhado de coisas que genuinamente funcionam de forma diferente e diz quando o Grok costuma ser a melhor escolha.

<Callout type="objectives" items={[
  "Traduzir conceitos do Claude para seus equivalentes no Grok (o app Grok, a API + console da xAI, variantes de modelo, Grok Build)",
  "Saber quais dos seus hábitos de prompting do Claude são mantidos sem mudança (quase todos)",
  "Entender os dois diferenciais genuínos do Grok: busca nativa em tempo real no X/web e uma API compatível com OpenAI",
  "Saber quando o Grok tende a brilhar — trabalho ao vivo/de atualidades e migrações drop-in da OpenAI",
]} />

<VerifyNote lastVerified="2026-12-06" source="https://docs.grok.com/developers/models">
Nomes exatos de modelos, números de versão, tamanhos de janela de contexto, níveis de plano e preços **mudam constantemente** na xAI (o Grok lançou várias versões pontuais só em 2026). Esta página ensina o modelo mental durável e o mapeamento de conceitos; para qualquer nome, limite ou preço específico, consulte a documentação atual da própria xAI (linkada em Fontes) em vez de confiar em um número aqui.
</VerifyNote>

## O mapa de conceitos em 60 segundos

Se você só for ler uma seção, leia esta. Veja como as coisas que você conhece no Claude se alinham com o mundo do Grok:

| No Claude você chama de… | No mundo do Grok é… | Mesma ideia? |
| --- | --- | --- |
| Claude.ai (o app de chat) | O **app Grok** (grok.com, os apps do X, mobile) | Sim — a superfície de consumidor/assistente |
| Seletor de modelo (Opus / Sonnet / Haiku) | A lista de modelos do Grok (um carro-chefe como o **Grok 4.7**, versões 4.x anteriores, variantes **com raciocínio** e **sem raciocínio**, além de modelos dedicados de imagem, vídeo e voz) | Sim — mesma ideia, nomes diferentes |
| Claude Code (código agêntico no terminal) | **Grok Build** (a CLI do agente de código da xAI) | Próximo — veja abaixo |
| O Console / API + o workbench | A **API da xAI** (`https://api.x.ai/v1`) + o console da xAI | Sim — superfície de dev para prototipar e obter uma chave |
| Uso de ferramentas / function calling (API) | **Function calling** (formato compatível com OpenAI) | Sim — mesmo loop, e aqui até o JSON é familiar |
| Busca na web / citações | **Busca nativa em tempo real no X + web** integrada ao modelo | Próximo — mas visivelmente mais "ao vivo" |

A conclusão: quase não há *conceito novo* para aprender. É mais **renomear e realocar** coisas que você já entende — mais duas áreas em que o Grok genuinamente vai mais longe do que o Claude: **acesso em tempo real aos dados do X/web** e uma **API drop-in compatível com OpenAI**.

## A API é drop-in — essa é a grande sacada para quem constrói

Aqui está a diferença que mais muda para desenvolvedores: **a API da xAI segue a especificação de API da OpenAI.** A URL base é `https://api.x.ai/v1`, então, se você já tem código conversando com um cliente compatível com OpenAI, migrar muitas vezes é só *mudar a URL base e trocar a chave.* <VerifyNote lastVerified="2026-12-06" source="https://docs.grok.com/developers/quickstart">A xAI documenta sua API como compatível com OpenAI, com URL base `https://api.x.ai/v1`; a superfície de compatibilidade exata (quais parâmetros e endpoints mapeiam de forma limpa) evolui — verifique no quickstart atual da xAI.</VerifyNote>

Para um usuário do Claude, vale internalizar isso, porque a Messages API do Claude tem seu *próprio* formato (seu próprio formato de requisição/resposta, seus próprios blocos `tool_use`/`tool_result`). Vindo do Claude, ajuste seu reflexo assim:

<Steps items={[
  {title: "Aponte para o SDK da OpenAI, não o da Anthropic", body: "O Grok é acessado por meio de clientes no estilo OpenAI. Você não traduz para um terceiro dialeto — você reutiliza o formato de requisição da OpenAI que você (ou uma biblioteca) já conhece."},
  {title: "Mude a URL base + a chave", body: "Defina a URL base como https://api.x.ai/v1 e use uma chave da xAI. Boa parte da sua infraestrutura já compatível com OpenAI continua funcionando."},
  {title: "Reutilize o JSON de tool-calling quase na íntegra", body: "Como o formato é compatível com OpenAI, as definições de function calling se transferem muito mais diretamente do que entre Claude e OpenAI — uma conveniência genuína, não uma armadilha."},
  {title: "Ainda assim, confirme o ID do modelo", body: "A única coisa que você precisa definir corretamente é o nome do modelo (por exemplo, um id atual grok-4.x). IDs de modelo são o detalhe que muda mais rápido — consulte a página de modelos ao vivo."},
]} />

<PromptCard title="Migração drop-in (Python, SDK da OpenAI)">
{`from openai import OpenAI

client = OpenAI(
    api_key="YOUR_XAI_KEY",          # an xAI key, not an OpenAI key
    base_url="https://api.x.ai/v1",  # the only structural change
)

resp = client.chat.completions.create(
    model="grok-4.7",                # confirm the current id in xAI docs
    messages=[{"role": "user", "content": "Summarize today's top AI headline."}],
)
print(resp.choices[0].message.content)`}
</PromptCard>

<Callout type="warning" items={[
  "Drop-in ≠ comportamento idêntico. O formato de transmissão é compatível com OpenAI, mas o modelo é o Grok — sua personalidade, limites de recusa e conhecimento em tempo real diferem. Rode novamente seus evals; não presuma que um prompt ajustado para o Claude (ou GPT) tenha o mesmo desempenho.",
  "Nunca cole uma chave de API ativa em um prompt, em um repositório ou em um chat. Use variáveis de ambiente e gerenciamento de segredos, exatamente como faria com uma chave da Anthropic.",
]} />

## Busca em tempo real no X + web é o verdadeiro destaque

É aqui que o Grok mais diverge dos seus hábitos com o Claude. O Grok é construído pela xAI com **acesso nativo, em tempo real, a informações do X (Twitter) e da web**, e a xAI posiciona a busca ao vivo como parte central de como o modelo responde. <VerifyNote lastVerified="2026-12-06" source="https://docs.grok.com/developers/tools/overview">A xAI documenta Web Search e X Search como ferramentas nativas da API, ao lado do function calling; o comportamento exato de recuperação, a atualidade e quaisquer limites por plano mudam — verifique nas páginas de produto atuais da xAI.</VerifyNote>

Para um usuário do Claude, a mudança mental é esta: com o Claude você recorre a uma ferramenta de busca, a um pipeline de recuperação ou a um conector quando precisa de informação *atual*, e raciocina com cuidado sobre seu corte de conhecimento. Com o Grok, "o que está acontecendo agora no X / na web" está mais próximo de um padrão embutido. Isso torna o Grok uma escolha natural para perguntas **ao vivo, de atualidades e de pulso social** — e muda aquilo em que você deve *desconfiar*: resultados ao vivo ainda exigem a mesma disciplina de checagem de fontes que você aplicaria a qualquer conteúdo da web.

<Callout type="tip" items={[
  "Apoie-se no Grok para o eixo da atualidade: notícias de última hora, discussões em alta, 'o que as pessoas estão dizendo hoje'. É estruturalmente onde ele é forte.",
  "Mantenha seus instintos do Claude para verificação: tempo real ≠ confiável. Peça fontes e trate um post viral como uma afirmação a checar, não como um fato.",
  "A atualidade tem meia-vida. Para material de referência durável, uma resposta de busca ao vivo pode ficar desatualizada ou dar peso demais à opinião recente mais barulhenta — veja a nota abaixo.",
]} />

Para a ideia mais profunda de *por que* recência e verdade não são a mesma coisa, veja [Atualidade e Meia-Vida](/docs/frontiers/freshness-half-life) e [Alucinações](/docs/foundations/hallucinations) — ambos se aplicam diretamente a qualquer assistente de busca em tempo real.

## O Grok Build é a resposta da xAI ao Claude Code

Se você vive no **Claude Code**, o **Grok Build** da xAI é o análogo mais próximo: um agente de código competindo na mesma pista do Claude Code e da Codex CLI da OpenAI. Ele roda no seu terminal como o comando `grok` (de forma interativa, ou headless com `grok -p` para scripts e CI) e como um app de desktop, a **Agents Window**. Ele cria subagentes com contexto próprio, executa tarefas em segundo plano e oferece Cloud Agents nos níveis mais altos. Não há um modelo de código separado para escolher: a xAI recomenda o carro-chefe Grok 4.7 para código, e o Grok Build também pode rodar modelos de fronteira de outros provedores. <VerifyNote lastVerified="2026-12-06" source="https://docs.grok.com/build/overview">A xAI documenta o Grok Build como uma interface de terminal (o comando `grok`, com modo headless) e uma Agents Window de desktop, vendido como parte do The X Subscription; níveis de plano, modelos incluídos e recursos mudam rápido — trate as especificidades como sensíveis ao tempo e verifique.</VerifyNote>

Os conceitos se transferem quase um a um a partir do Claude Code:

| Ideia do Claude Code | Análogo no Grok Build | Notas |
| --- | --- | --- |
| Edições agênticas a partir do terminal | Igual — uma CLI de agente de código | O loop central (ler → planejar → editar → executar) é o formato compartilhado de toda essa categoria |
| Subagentes / trabalho paralelo | Subagentes (sessões filhas com contexto próprio) | Ambos dividem trabalho grande entre auxiliares; os detalhes de orquestração diferem |
| Execuções em segundo plano e na nuvem | Tarefas em segundo plano, além de Cloud Agents nos níveis mais altos | Delegue uma implementação maior e deixe rodar sem você |

O ponto durável: **a habilidade de operar uma CLI de código agêntica é portátil.** Escrever uma tarefa clara, manter o contexto enxuto, revisar diffs e conduzir com checkpoints são as mesmas disciplinas, seja o agente o Claude Code, o Codex ou o Grok Build. Veja [O Que É o Claude Code?](/docs/claude-code/what-is-claude-code) para o modelo mental, e [Agentes de Código Locais](/docs/models/local-coding-agents) para o campo mais amplo.

## O que realmente precisa de ajuste

A maior parte do seu conhecimento do Claude se transfere. Aqui está a lista curta das coisas que são genuinamente diferentes:

- **Dialeto de API (a seu favor).** O Grok fala o formato compatível com OpenAI, não a Messages da Anthropic. Se você vem da API do Claude, muda para o formato de requisição/resposta da OpenAI — e ganha reúso fácil de qualquer coisa já construída para endpoints compatíveis com OpenAI.
- **Tempo real por padrão.** O aterramento em atualidades é mais embutido no Grok. Ajuste quando você recorre a ele — e continue verificando fontes.
- **Persona e limites.** A voz e os limites de conteúdo do Grok são ajustados de forma diferente dos do Claude. Não presuma que um system prompt calibrado para o estilo do Claude produza o mesmo tom ou as mesmas recusas.
- **Especificidades voláteis.** Nomes de modelos, variantes, limites de contexto e preços mudam rápido (o Grok lançou vários releases ao longo de 2026). Crie o hábito de confirmar na fonte — exatamente como você deveria fazer com o Claude também.

## Quando o Grok tende a brilhar

Ambos são assistentes gerais capazes, e a diferença em qualquer tarefa dada muitas vezes é pequena e mutável — então trate isto como *tendências*, não leis, e deixe seu próprio [eval nos seus próprios dados](/docs/models/choosing-a-model) decidir:

- **Trabalho ao vivo e de atualidades.** "O que está acontecendo agora", tópicos em alta e perguntas de pulso social favorecem a busca nativa em tempo real no X/web do Grok.
- **Migrações drop-in da OpenAI.** Se você já tem código compatível com OpenAI, apontá-lo para a xAI é uma das trocas de menor atrito do mercado.
- **Delegações de código no terminal em primeiro lugar.** Se você gosta do fluxo Claude Code / Codex, o Grok Build é uma terceira opção natural para testar em A/B nas suas próprias tarefas.

A resposta honesta na maioria das vezes: **aquele em que você (ou sua equipe) já estão configurados, e aquele que vence seu eval na tarefa que importa.** A habilidade é portátil; o custo de configuração é o verdadeiro custo de troca. Para a forma neutra em relação a fornecedores de escolher, veja [Escolhendo um Modelo](/docs/models/choosing-a-model) e [Quanto a IA Custa Entre Fornecedores](/docs/models/what-ai-costs-across-providers).

<Flashcards title="Vocabulário Grok para Claude" cards={[
  {front: "O app Grok (grok.com / no X)", back: "A superfície de consumidor/assistente da xAI, fortemente atrelada ao X. ≈ Claude.ai."},
  {front: "API da xAI (api.x.ai/v1)", back: "Endpoint compatível com OpenAI. Migre código compatível com OpenAI mudando a URL base + a chave. Formato diferente da Messages API do Claude."},
  {front: "Busca em tempo real no X + web", back: "O aterramento ao vivo embutido do Grok em dados do X/web. A maior diferença genuína em relação ao Claude — recorra a ele para atualidade, mas ainda verifique as fontes."},
  {front: "Grok Build", back: "O agente de código da xAI: a interface de terminal `grok` e um app de desktop, com subagentes e tarefas em segundo plano. ≈ Claude Code / OpenAI Codex CLI."},
  {front: "Modelos Grok (por exemplo, Grok 4.7, variantes com e sem raciocínio)", back: "A versão do seletor de modelos do Grok. ≈ Opus/Sonnet/Haiku — escolha por capacidade, velocidade e custo."},
  {front: "Function calling", back: "O uso de ferramentas do Grok, em JSON compatível com OpenAI. Mesmo loop declarar→chamar→executar→retornar do uso de ferramentas do Claude — e aqui o JSON se transfere mais diretamente."},
]} />

<Quiz title="Teste-se" questions={[
  {q: "Você tem um serviço já escrito para um cliente compatível com OpenAI e quer testar o Grok. Qual é a jogada durável e de menor atrito?", options: ["Reescrever tudo primeiro para o formato da Messages API do Claude", "Mudar a URL base para https://api.x.ai/v1, trocar por uma chave da xAI e definir um id de modelo Grok atual", "Você não consegue — a xAI tem um dialeto de API completamente proprietário"], answer: 1, explain: "A API da xAI é compatível com OpenAI, com URL base https://api.x.ai/v1, então uma integração no formato OpenAI geralmente migra mudando a URL base, a chave e o id do modelo. (Ainda assim, rode os evals de novo — mesmo formato de transmissão, modelo diferente.)"},
  {q: "Uma tarefa é 'resumir o que as pessoas estão dizendo sobre o anúncio de hoje no X.' Por que o Grok pode ser a escolha natural — e qual disciplina ainda se aplica?", options: ["O Grok é sempre mais preciso que o Claude, então nenhuma checagem é necessária", "A busca nativa em tempo real no X/web do Grok combina com perguntas ao vivo/atuais, mas você ainda deve verificar as fontes e tratar posts virais como afirmações", "Só o Claude consegue acessar a web, então isso é uma pegadinha"], answer: 1, explain: "O aterramento em tempo real no X/web é a força estrutural do Grok para atualidade. Mas ao vivo ≠ confiável — a mesma disciplina de checagem de fontes e de alucinação do seu trabalho com o Claude continua valendo."},
  {q: "Você adora o fluxo do Claude Code. Qual é a forma precisa de pensar no Grok Build?", options: ["Um paradigma totalmente diferente que você precisa reaprender do zero", "A mesma categoria de CLI de código agêntico — as habilidades de operação se transferem, só os detalhes de orquestração e o modelo diferem", "Uma ferramenta só de GUI, sem fluxo de terminal"], answer: 1, explain: "O Grok Build é o agente de código da xAI (uma interface de terminal com subagentes e tarefas em segundo plano, além de um app de desktop), bem dentro da categoria Claude Code / Codex. As disciplinas de operá-lo — tarefas claras, contexto enxuto, revisão de diffs — se transferem diretamente."},
]} />

<Callout type="takeaways" items={[
  "Quase nenhum conceito novo: o app Grok ≈ Claude.ai, as variantes do Grok ≈ Opus/Sonnet/Haiku, o Grok Build ≈ Claude Code, function calling ≈ uso de ferramentas.",
  "A API é a diferença que se destaca — é compatível com OpenAI (URL base api.x.ai/v1), então código no formato OpenAI migra com uma troca de URL base + chave, ao contrário da própria Messages API do Claude.",
  "A busca em tempo real no X/web é mais embutida no Grok — recorra a ela para atualidade e eventos atuais, mas mantenha sua disciplina de checagem de fontes do Claude.",
  "O Grok Build é um agente de código de terminal na pista do Claude Code / Codex; a habilidade de operar uma CLI agêntica é portátil.",
  "Nomes, variantes, limites de contexto e preços ficam desatualizados rápido na xAI — verifique as especificidades na documentação da xAI, assim como você deveria fazer com o Claude.",
]} />

## Fontes e leitura adicional

- [Models | xAI Docs](https://docs.grok.com/developers/models) — a lista canônica e atual de modelos Grok, janelas de contexto e preços.
- [Quickstart | xAI Docs](https://docs.grok.com/developers/quickstart) — a URL base compatível com OpenAI e a configuração da primeira chamada.
- [Structured Outputs | xAI Docs](https://docs.grok.com/developers/model-capabilities/text/structured-outputs) — suporte a saída com esquema imposto.
- [Tools Overview | xAI Docs](https://docs.grok.com/developers/tools/overview) — function calling e ferramentas nativas (busca na web/X, código).
- [Grok 4 | xAI](https://spacexsi.com/news/grok-4) — o enquadramento da própria xAI para o modelo carro-chefe, uso nativo de ferramentas e busca em tempo real.
- [API: Frontier Models | xAI](https://x.ai/api) — a visão geral do produto para desenvolvedores e o posicionamento.

## Próximo

- A forma neutra em relação a fornecedores de escolher → [Escolhendo um Modelo](/docs/models/choosing-a-model)
- Vindo também dos outros grandes assistentes? → [ChatGPT para Usuários do Claude](/docs/models/chatgpt-for-claude-users) · [Gemini para Usuários do Claude](/docs/models/gemini-for-claude-users)
- Por que tempo real ≠ verdade → [Atualidade e Meia-Vida](/docs/frontiers/freshness-half-life) · [Alucinações](/docs/foundations/hallucinations)
- Código no terminal entre ferramentas → [O Que É o Claude Code?](/docs/claude-code/what-is-claude-code) · [Agentes de Código Locais](/docs/models/local-coding-agents)
- Hábitos que viajam para todo lugar → [Fundamentos de Prompting](/docs/prompting/basics) · [Uso de Ferramentas](/docs/api/tool-use)

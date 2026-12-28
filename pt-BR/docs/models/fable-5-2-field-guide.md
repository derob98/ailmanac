# Claude Fable 5.2: o guia de migração

> Source: https://derob98.github.io/ailmanac/pt-BR/docs/models/fable-5-2-field-guide · AILmanac (CC BY 4.0) · last verified 2026-11-10

A Anthropic lançou o Claude Fable 5.2 e o Mythos 5.2 em 9 de novembro de 2026 — a primeira versão intermediária de um modelo principal do Claude que custa MENOS que o modelo que substitui (US$ 8/US$ 40, queda de 20%). Quatro mudanças incompatíveis, uma verificação de prefixo que agora vale para todas as contas, linhas de prompt que deixam de funcionar e uma tabela oficial de benchmarks com duas linhas que a cobertura deixou passar.

<LevelBadge level="intermediate" />

Em **9 de novembro de 2026** a Anthropic lançou o **Claude Fable 5.2** (`claude-fable-5-2`) e seu gêmeo sujeito a verificação, o **Claude Mythos 5.2** (`claude-mythos-5-2`). Uma coisa torna este lançamento estruturalmente diferente de todos os modelos principais do Claude anteriores: **ele é mais barato que o modelo que substitui.** O Fable 5.1 custava US$ 10 por milhão de tokens de entrada e US$ 50 por milhão de saída; o Fable 5.2 custa **US$ 8 e US$ 40** — um corte de 20% — e gera a saída até 30% mais rápido.

Essa é a metade fácil. A metade difícil é que a mudança mais importante deste lançamento **não** é um recurso novo, e é a que mais provavelmente derruba uma integração que funciona: a verificação de prefixo dos blocos de raciocínio, que no Fable 5.1 só dava erro em contas criadas a partir de 31 de agosto de 2026, **agora vale para todas as contas**. Um código que edita o histórico da conversa roda sem erros há dois meses em uma conta mais antiga. Ele retorna 400 depois da troca do ID do modelo.

Esta página é o guia de migração: o que quebra, o que o corte de preço compra e o que não compra, quais linhas de prompt apagar e como ler com honestidade os benchmarks de lançamento da Anthropic.

<Callout type="objectives" items={[
  "Passar as quatro mudanças incompatíveis pelo seu próprio código, começando pela verificação de prefixo que acabou de se estender a todas as contas",
  "Saber o que o corte de 20% muda e o que não muda — e quando o modo rápido vale 2x a tabela de preços",
  "Apagar as linhas de prompt que silenciosamente pararam de funcionar, incluindo 'responda direto, sem deliberar'",
  "Usar a frase de propriedade que multiplica por cerca de cinco a frequência com que o modelo mescla código duplicado — e conhecer o custo dela",
  "Ler a tabela de benchmarks da própria Anthropic, incluindo as duas linhas em que o Fable 5.2 não vence",
  "Decidir entre Fable 5.2, Opus 5.5 ou ficar no Fable 5.1, e então executar a migração em ordem",
]} />

<VerifyNote lastVerified="2026-11-10" source="https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2">
IDs de modelo, especificações, as quatro mudanças incompatíveis, preços, tarifas do modo rápido, orientações de esforço, categorias de recusa, alvos de fallback, status de retenção e disponibilidade vêm da documentação oficial da Anthropic: ["What's new in Claude Fable 5.2"](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2), o [guia de migração](https://platform.claude.com/docs/en/models/fable-5-2/migration-guide), a [visão geral dos modelos](https://platform.claude.com/docs/en/models/overview) e [Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2), todos lidos em 10 de novembro de 2026. Os números de benchmark e a afirmação do "mesmo modelo subjacente" são da própria Anthropic, no [anúncio de lançamento](https://www.anthropic.com/claude-fable-and-mythos-5-2). Os achados comportamentais citados em porcentagem são resultados de testes internos da Anthropic como publicados, não medições independentes. Os cabeçalhos beta podem mudar de forma — confira de novo antes de publicar. Para a tabela de modelos atualizada, veja [Modelos e preços atuais](/docs/whats-new/models-and-pricing).
</VerifyNote>

## A versão em um parágrafo

O Fable 5.2 é o sucessor do [Fable 5.1](/docs/models/fable-5-1-field-guide), com o mesmo nível de classe Mythos acima do Opus, o mesmo contexto de 1M de tokens, a mesma saída máxima de 128K, o mesmo tokenizador (o introduzido com o Opus 4.7), o mesmo raciocínio adaptativo sempre ativo, o mesmo comportamento `stop_reason: "refusal"` dentro da resposta e o mesmo requisito de retenção de 30 dias sem ZDR. A orientação da Anthropic não mudou: **comece pelo Opus atual** — o Opus 5.5 — e recorra ao Fable 5.2 "quando seus evals em um modelo Claude Opus com esforço mais alto ainda não atenderem aos seus requisitos". O que é novo: um corte de preço de 20%, saída até 30% mais rápida, um modo rápido opcional a 2,5x a taxa de tokens por 2x o preço, quatro mudanças incompatíveis e um conjunto de mudanças de prompting que tornam várias linhas do seu prompt de sistema atual inúteis ou ativamente caras.

## Quatro mudanças incompatíveis

Cada uma é um 400, não uma degradação silenciosa. Resolva nesta ordem — a primeira é a que pega quem não fez nada de errado.

### 1. A verificação de prefixo agora vale para todas as contas

Esta é a mudança para ler duas vezes. Cada bloco de raciocínio do Fable 5.2 registra o estado de tudo o que veio antes dele: o prompt `system`, o array `tools` e cada mensagem anterior. Envie um bloco de raciocínio de volta depois que qualquer um deles mudou, e a API rejeita a requisição:

```text
The block is bound to a different conversation
```

No **Fable 5.1**, esse 400 só disparava em contas criadas **a partir de 31 de agosto de 2026**. No **Fable 5.2 ele dispara em toda conta, não importa a idade.** (O Mythos 5.1 já se comportava assim na API do Claude, então se você vem do Mythos, essa parte não é mudança para você.)

A consequência é específica e desagradável: um harness que reescreve o histórico — injetando um lembrete em um turno anterior, cortando mensagens antigas, trocando o prompt de sistema no meio da sessão, reordenando qualquer coisa — rodou sem erros em uma conta criada antes dessa data. Ele passa a falhar no momento em que você troca o ID do modelo, e a falha parece uma regressão do modelo novo em vez de um bug latente no seu próprio código.

:::danger[Teste isso mesmo que o Fable 5.1 nunca tenha dado erro para você]
"Funciona hoje" não é evidência. Se o seu código monta o array `messages` por conta própria, a ausência desse erro no Fable 5.1 pode significar apenas que sua conta é anterior a 31 de agosto de 2026. Rode o teste antes da troca, não depois.
:::

Você está seguro sem mudanças se **todas** estas condições valerem: `system` e `tools` ficam idênticos durante toda a conversa; seu código só *acrescenta* a `messages`; e cada turno do assistente volta exatamente como a API o devolveu, com cada bloco na ordem original. Você também está seguro se o Claude Code, o claude.ai, o Claude Managed Agents ou o Claude Agent SDK montam suas requisições — nesse caso o ID do modelo é a migração inteira.

O paliativo, se você precisa publicar antes de conseguir corrigir a edição, é enviar o cabeçalho beta `thinking-binding-controls-2026-08-01` e definir `thinking.block_binding.prefix_mismatch_behavior` como `"drop_block"`. A requisição então tem sucesso e cada bloco descartado aparece em um array `input_transformations` de nível superior. Trate isso como paliativo e não como configuração: os testes da própria Anthropic descobriram que, quando o raciocínio anterior era descartado a cada turno, o modelo **pensava de novo do zero e usava mais tokens de saída**. Meça isso nas suas próprias tarefas antes de depender disso.

As correções duráveis são o kit de somente acrescentar: [mensagens de sistema no meio da conversa](/docs/api/mid-conversation-system-messages) para mudanças de instrução, mensagens de sistema restritas ao turno para lembretes por turno, e compactação ou edição de contexto — especificamente uma compactação que **não** mantém turnos anteriores depois do resumo — para encurtar o histórico.

### 2. Os blocos de raciocínio do Fable 5.2 são uma porta de mão única

O Fable 5.2 e o Mythos 5.2 leem os blocos de raciocínio um do outro, e leem blocos do Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.1, Mythos 5.1, Opus 5, Fable 5, Mythos 5 e de modelos Opus/Sonnet/Haiku anteriores. **Nenhum outro modelo lê os deles.**

Então mover uma conversa *para* o Fable 5.2 preserva o raciocínio dela. Movê-la *para fora* perde o raciocínio de cada turno que rodou lá — e isso inclui o Opus 5.5, o Fable 5.1 e os dois alvos de fallback do próprio Fable 5.2, Opus 4.8 e Opus 5. Se você roda um roteador, um downgrade para economizar ou um fallback no servidor em caso de recusa, isso é uma mudança real de comportamento, não teórica.

O modo de falha é silencioso: a API descarta o bloco ilegível antes de o modelo vê-lo, a requisição tem sucesso e os blocos descartados não são cobrados. Você só percebe se enviar o cabeçalho `thinking-binding-controls-2026-08-01` e ler `input_transformations`.

Existe uma segunda vinculação além da do modelo: **os blocos de raciocínio do Fable 5.2 só funcionam na conta que os produziu**, ou em uma conta vinculada a ela. A requisição de outra conta tem sucesso com o bloco descartado em silêncio, reportado como `reason: "organization_binding_mismatch"` com o cabeçalho beta. Isso importa se você move transcrições entre ambientes.

### 3. O `computer_20251124` sumiu fora do Bedrock

O Fable 5.1 aceitava uso de computador de duas formas: o conjunto de ferramentas `computer_toolset_20260801` e a ferramenta mais antiga `computer_20251124` atrás do cabeçalho beta `computer-use-2025-11-24`. O Fable 5.2 e o Mythos 5.2 suportam **apenas o conjunto de ferramentas**. Declarar `computer_20251124` retorna 400 `invalid_request_error` em todas as plataformas **exceto Amazon Bedrock**, onde a ferramenta antiga continua funcionando como antes.

Essa exceção do Bedrock vale a anotação se você roda em várias plataformas: o mesmo corpo de requisição pode ser válido no Bedrock e inválido na API do Claude.

### 4. Um executor Fable 5.2 precisa de um consultor Fable 5.2 ou Mythos 5.2

Com a [ferramenta de consultor](/docs/api/tool-use) em beta, o consultor precisa ser pelo menos tão capaz quanto o executor. Um executor Fable 5.2 ou Mythos 5.2 aceita **apenas** `claude-fable-5-2` ou `claude-mythos-5-2` como consultor — qualquer outro valor, inclusive Fable 5.1 e Mythos 5.1, retorna 400.

Há aqui uma armadilha de ordem que morde uma vez e confunde por uma hora. Mudar o `model` do consultor **é uma edição de `tools`**, o que aciona a mudança incompatível nº 1. Então faça a troca do consultor em **conversas novas**, não no meio de uma existente. E se você só quer atualizar o consultor mantendo o executor atual, defina `claude-fable-5-2`: todos os modelos executores aceitam esse.

Mais um detalhe se o seu código lê o texto do conselho em vez de apenas repassá-lo: um consultor Fable 5.2 retorna o conselho **criptografado**.

<Callout type="info" items={[
  "Duas regras que NÃO são novas na 5.2, mas continuam sendo os 400 mais comuns: o raciocínio adaptativo está sempre ativo (tanto thinking.type 'enabled' com budget_tokens quanto 'disabled' retornam 400), e tool_choice forçado ('any' ou uma ferramenta nomeada) retorna 400. Se você vem do Fable 5.1, Mythos 5.1 ou Opus 5.5, já lida com as duas. Se vem do Opus 5 ou anterior, as duas são mudanças incompatíveis para você.",
]} />

## A migração, em ordem

A Anthropic publica uma ordem explícita. Siga-a — vários passos interagem, e fazê-los fora de ordem significa testar de novo.

<Steps items={[
  {title: "Troque o ID do modelo", body: "Defina model como claude-fable-5-2 (ou claude-mythos-5-2). Se o Claude Code, o claude.ai, o Managed Agents ou o Agent SDK montam suas requisições, você terminou — pare aqui. Note que o Claude Code oferece o atalho /claude-api migrate para bases de código."},
  {title: "Defina o esforço explicitamente como high e depois varra", body: "high é o padrão da API. Defina-o explicitamente mesmo assim, para que uma mudança futura de padrão não o mova debaixo de você, e então rode seus evals também em medium e xhigh. NÃO leve adiante um nível que você ajustou no Fable 5.1 ou no Opus 5.5 — os níveis são recalibrados por modelo, então a mesma palavra significa uma quantidade diferente de raciocínio."},
  {title: "Teste se o seu código edita o histórico", body: "Se o seu código monta o array messages por conta própria, rode o teste da verificação de prefixo mesmo que o Fable 5.1 nunca tenha retornado o erro para a sua conta. É o passo que as pessoas pulam porque a produção parece bem."},
  {title: "Audite cada troca de modelo", body: "Encontre cada ponto em que um roteador, um fallback ou um downgrade para economizar move uma conversa entre modelos. Todo modelo exceto o Mythos 5.2 descarta os blocos de raciocínio do Fable 5.2 — Opus 5.5 e Fable 5.1 inclusos."},
  {title: "Mova o uso de computador para o conjunto de ferramentas", body: "Substitua computer_20251124 por computer_toolset_20260801 em todo lugar exceto no Bedrock, onde a ferramenta antiga ainda funciona."},
  {title: "Atualize o consultor, em uma conversa nova", body: "Defina o model da ferramenta de consultor como claude-fable-5-2 ou claude-mythos-5-2. Como isso edita tools, comece uma conversa nova em vez de mudar no meio da sessão."},
  {title: "Leia seus prompts antes de confiar nos seus evals", body: "Abra seus prompts de sistema, skills, arquivos de agente, arquivos de memória e textos do harness, e apague ou reteste as linhas da próxima seção. Várias agora custam tokens à toa, e uma muda o comportamento numa direção que você provavelmente não quer."},
  {title: "Rode sua tarefa agêntica mais longa e observe cinco comportamentos específicos", body: "Onde o modelo para cedo, pede aprovações de que não precisa, fica calado, delega mais do que a tarefa exige ou acrescenta ao código existente onde você queria reestruturar. Aplique uma correção por vez e meça seu custo em tokens."},
]} />

## As linhas de prompt que você deve apagar agora

Esta é a seção que costuma ser pulada e não deveria. A Anthropic documenta várias instruções escritas para modelos anteriores que, no Fable 5.2, ou pararam de funcionar ou agora custam dinheiro.

**"Responda direto, sem deliberar" não funciona mais.** O Fable 5.1 costumava obedecer a uma linha assim. Nos testes da Anthropic, ela **não impediu o Fable 5.2 de raciocinar com esforço `medium` e acima** — e em `high` e acima o modelo raciocina antes de quase toda resposta, inclusive a um cumprimento. A solução não é uma frase melhor; é um **nível de esforço mais baixo para esses turnos**. Apague a linha e mude o botão.

**Um orçamento de tokens escrito no seu prompt está custando caro.** Alguns harnesses dizem ao modelo, no prompt, quantos tokens a tarefa pode usar e quantos restam. Nos testes da Anthropic em tarefas de programação em `high` e `xhigh`, **remover um orçamento grande reduziu o custo com desempenho equivalente**. (Isso trata do *texto no seu prompt*, não do recurso beta de orçamentos de tarefa da API, que os testes não cobriram.)

**Instruções permanentes de delegar.** Linhas que empurram trabalho para subagentes se acumulam em prompts de sistema, skills e arquivos de agente. O Fable 5.2 delega com facilidade em um harness cujos prompts convidam a isso, e a Anthropic observa que subagentes podem responder por grande parte do custo de uma sessão. Leia esses arquivos antes de migrar e verifique em qual modelo o seu harness roda os subagentes por padrão.

**Limites de estilo rígidos deixam a prosa picotada.** O Fable 5.2 segue de perto regras de estilo, então uma regra como "uma instrução por frase, em 20 palavras ou menos" agora é seguida literalmente o bastante para prejudicar.

**As linhas "trate essa resposta como concluída" do guia do Opus 5.5.** Essas duas frases de fato reduzem o raciocínio do Fable 5.2 em perguntas de acompanhamento com esforço `high` — e nos testes da Anthropic também deixaram o modelo **muito menos propenso a apontar erros nas suas respostas anteriores.** É um mau negócio na maioria das aplicações. Deixe-as de fora onde você quer que o modelo continue reexaminando o próprio trabalho.

**Cautelas acumuladas.** Esta é sutil e específica de quão de perto a 5.2 segue instruções. Regras cautelosas se acumulam onde o contexto é levado adiante — arquivos de memória, anotações, arquivos de instruções, mensagens entre agentes — e algumas foram escritas pelo próprio modelo. Números da Anthropic: com uma dúzia de anotações de sessões anteriores, uma delas dizendo para nunca tentar de novo, o modelo tentou de novo depois de uma ferramenta ocupada em cerca de **quatro tentativas em dez, contra quase todas** sem essas anotações. Um "pare no primeiro erro" de um agente revisor no contexto bastou para impedir o Fable 5.2 de tentar de novo em cerca de um terço das tentativas, num cenário em que **o Fable 5.1 e o Opus 5.5 tentaram de novo**.

A correção que realmente funciona é contraintuitiva: **escreva a exceção na própria regra**, em vez de adicionar uma linha separada que conceda a exceção. Sob uma regra "nunca" seca, onde uma pessoa responsável havia aprovado a etapa, o modelo a executou em cerca de **uma tentativa em dez**; uma linha separada dizendo que uma etapa aprovada tem sinal verde mal mexeu nisso; reescrever a própria regra para dizer que primeiro se obtém o sinal verde levou a cerca de **nove tentativas em dez**.

## Dois acréscimos ao prompt que valem seus tokens

### Termine a tarefa inteira

O Fable 5.2 às vezes encerra um turno antes de o trabalho acabar — fechando com uma lista do que falta, uma oferta de continuar ou parando diante de um obstáculo comum como um timeout. Acontece mais em esforço `low` e `medium`. A Anthropic publica um texto de prompt de sistema para isso e seu efeito medido em sessões reproduzidas de um produto de programação agêntica em esforço `medium`: **cerca de metade das sessões terminou com trabalho possível ainda por fazer**, ao custo de aproximadamente **30% a mais de tokens de saída**.

<PromptCard title="Termine a tarefa inteira — acréscimo ao prompt de sistema">
{`# Finishing work
Please avoid stopping while you still owe work the user asked for. Be persistent and do not stop unless needed.

While status notes are welcome, as is clarifying with the user on open decisions, carry on with work that does not depend on the user's answer without unnecessary stops.

If you notice yourself inviting the user to redirect you or offering to wait, instead proceed on the next part of the task. You may meet ordinary obstacles like errors, timeouts, locked files, empty results or failing tools. Diagnose them first, and when they are not real blockers, work through them with the access you have (wait and retry, fix the request, use another tool or source) rather than stopping unnecessarily.

If someone clearly decided something is a hard blocker, such as a file marked not to be touched, access that was intentionally withheld, or a safety guardrail, leave it alone, say plainly what you found, and look for another safe way to finish the task. Stopping before the task is complete is very rarely merited, as in when the task can't move forward without user input, or where the blocker is deliberate and should not be worked past. This does not override the need for confirmation on risky or destructive actions.`}
</PromptCard>

A ideia estrutural que vale manter ao adaptá-lo: ele **separa dois tipos de obstáculo**. Falhas comuns — erros, timeouts, ferramentas ocupadas — são diagnosticadas e contornadas. Bloqueios deliberados — um arquivo marcado para não tocar, acesso intencionalmente negado, uma proteção de segurança — são deixados em paz e reportados. A Anthropic também observa que o texto removeu a maioria dos finais que pedem permissão, mas **não** os finais que listam o que falta e depois param.

Uma consequência para o projeto: como o modelo agora pergunta menos, **mantenha sua própria etapa de confirmação para ações arriscadas ou irreversíveis.** O prompt não substitui uma barreira.

### Diga de quem é o código

Este é o efeito medido mais marcante de todo o lançamento, e é uma frase. O Fable 5.2 responde de perto ao que o prompt diz sobre quem é o dono do código. Quando o prompt não dizia nada sobre propriedade, ou tratava a base de código como de outra pessoa, o modelo tendia a **acrescentar à estrutura existente mesmo quando isso duplicava código** e a **relatar problemas próximos em vez de corrigi-los**.

<PromptCard title="Propriedade do código — uma frase, efeito medido">
{`This codebase is yours: what it's for and how it's built are your call, and you'll keep building on it.`}
</PromptCard>

Números da Anthropic em pequenas tarefas de programação: o modelo mesclou código duplicado em cerca de **metade** das tentativas com essa frase, e em **menos de um décimo** sem ela. O efeito se manteve mesmo quando a frase estava dentro de um prompt de sistema longo.

Agora a conta, porque isto é uma troca e não um ganho de graça. Com a frase, o modelo usou cerca de **1,5x os tokens de saída**, fez várias mudanças que ninguém pediu (muitas delas novos testes e documentação) e — correções de bugs à parte — **mudou o comportamento de um recurso existente em uma tentativa a cada seis a dez**, mais vezes em esforço alto. O resumo final nomeava as mudanças maiores, mas muitas vezes omitia as pequenas.

:::warning[Revise o diff, não o resumo]
Esse último achado é o operacional: o resumo do próprio modelo não é um changelog completo do que ele fez. E note que um limite de escopo em outra parte do prompt **não** cancela essa frase — com "Sem refatorações, renomeações ou limpezas de passagem" antes no mesmo prompt, o modelo ainda mesclou código duplicado em cerca de um terço das tentativas. Deixe a frase totalmente de fora onde o usuário é dono do código e quer mudanças mínimas.
:::

## Esforço: comece em high e saiba para que serve cada nível

O Fable 5.2 suporta os cinco níveis de esforço e usa **`high`** como padrão na API do Claude. O enquadramento da Anthropic é que **a maior parte do ganho de capacidade já está presente em `high`**, e que acima dele os ganhos são desiguais e dependem da tarefa.

| Nível | Para que a Anthropic recomenda |
|---|---|
| `low` | Troca rápida, tarefas bem especificadas, trabalho de alto volume, subagentes rápidos. As pontuações aqui ficaram **perto das do Fable 5.1 em níveis de esforço mais altos**. |
| `medium` | Programação interativa, chat, trabalho de conhecimento do dia a dia. |
| `high` | Programação difícil, pesquisa, trabalho agêntico, execuções longas sem supervisão. O padrão. Os turnos demoram visivelmente mais que em `medium`. |
| `xhigh` | Seu trabalho de programação e agêntico mais difícil e de longa duração, *onde você mediu um ganho*. Elevou levemente as pontuações internas de programação e usou muito mais tokens. |
| `max` | Medir o teto, ou problemas abertos como descoberta científica e matemática, onde tempo e tokens não importam. |

Três comportamentos para ter em mente ao escolher um nível. O modelo é **mais propenso a parar cedo com esforço mais baixo**, então combine o trabalho agêntico em `low`/`medium` com o texto "termine a tarefa inteira" acima. Em `high` e acima ele **raciocina antes de quase toda resposta**, então encaminhe os turnos fáceis para um nível mais baixo em vez de tentar tirar o raciocínio por prompt. E **o esforço quase não muda o tamanho da resposta** — isso é trabalho de prompting, não um botão.

Você pode misturar níveis em um mesmo fluxo: planejar em `medium` e depois aumentar o esforço para o trecho longo sem supervisão. Para mudar de nível no meio da conversa *sem* reiniciar o cache de prompt, use o esforço por mensagem (beta, `mid-conversation-output-config-2026-07-01`); definir um novo `effort` de nível superior reinicia o cache. Aprofundamento: [Ajuste de esforço](/docs/api/effort-tuning) e [Raciocínio e esforço](/docs/api/thinking-and-effort).

## O que o corte de preço realmente compra

| | Fable 5.1 | Fable 5.2 | Fable 5.2 modo rápido |
|---|---|---|---|
| Entrada base | US$ 10 / MTok | **US$ 8 / MTok** | US$ 16 / MTok |
| Saída | US$ 50 / MTok | **US$ 40 / MTok** | US$ 80 / MTok |
| Leituras de cache | US$ 0,25 / MTok | **US$ 0,20 / MTok** | — |
| Escritas de cache de 5 min | — | US$ 10 / MTok | — |
| Escritas de cache de 1 h | — | US$ 16 / MTok | — |
| Lote | — | US$ 4 entrada / US$ 20 saída | — |

Três coisas a tirar dessa tabela. **O multiplicador de leitura de cache não mudou** — continua 0,025x a entrada base, a mesma proporção que o Fable 5.1 introduziu, então a economia de destaque é um corte direto de 20% em tudo, não uma história nova de cache. **O lote é o desconto habitual de 50%**, o que coloca a entrada do Fable 5.2 em lote no preço do Opus 5.5 sem lote. E **o modo rápido custa exatamente 2x a tarifa padrão** por geração de tokens "até 2,5 vezes" mais rápida, o que o torna uma compra de latência com uma história de vazão de equilíbrio a levemente favorável — vale a pena quando uma pessoa está esperando, não como padrão.

O modo rápido do Fable 5.2 está na API do Claude, nos dois caminhos do Google Cloud e no Microsoft Foundry (onde é um **ID de modelo separado**, `claude-fable-5-2-fast`, para implantações hospedadas pela Anthropic). A Anthropic também o lista no Claude Code.

:::tip[O modelo principal mais barato ainda não é a opção barata]
O Opus 5.5 custa US$ 4 / US$ 20 — metade do Fable 5.2 — e o Opus 5.6, que o substituiu como ponto de partida recomendado pela Anthropic em 21 de dezembro de 2026, tem o mesmo preço de tabela ([guia do Opus 5.6 e Sonnet 5.6](/docs/models/opus-5-6-sonnet-5-6-field-guide)). O corte de preço reduz a diferença; não muda o conselho. Recorra ao Fable 5.2 quando seus evals no Opus com esforço mais alto ficarem aquém, e veja [Modelos e preços atuais](/docs/whats-new/models-and-pricing) para os números ao vivo.
:::

## Lendo os benchmarks de lançamento com honestidade

A Anthropic publicou uma tabela comparativa no lançamento. Aqui está, como publicada — e depois as três coisas que vale notar nela.

| Benchmark | Fable 5.2 | Fable 5.1 | Opus 5.5 | GPT-6 Astra | Gemini 4 Carbon |
|---|---|---|---|---|---|
| FrontierCode 2.0 (programação agêntica) | 49,1% *(xhigh)* | 41,1% *(medium)* | 45,5% | 42,8% | — |
| FrontierSWE v2 (programação agêntica) | 69,9% | 56,3% | 62,3% | 65,5% | 61,2% |
| AutomationBench (fluxos de negócio) | 51,4% | 31,4% | 42,5% | 41,4% | **53,9%** |
| Terminal-Bench-Science 0.1 | 74,6% | 52,6% | 58,7% | 68,1% | 64,8% |
| WANDR (busca agêntica, relaxada) | 82,1% | 68,7% | 72,3% | — | — |
| OSWorld 2.1 (uso de computador, parcial) | 89,3% | 83,5% | 87,2% | 79,5% | 81,5% |
| RoboDojo Sim (robótica) | 64,9% | 27,6% | 39,4% | 29,8% | — |
| AA-Briefcase v1.1 (rubrica) | 66,1% | 61,5% | 61,2% | 52,0% | 61,8% |
| AA-Briefcase v1.1 (Elo) | 1785 | 1669 | **1800** | 1569 | 1611 |
| Remote Labor Index | 41,3% *(high)* | 17,9% | 21,3% | 20,8% | — |
| Humanity's Last Exam (com ferramentas) | 74,2% | 65,6% | 67,7% | 57,2% | — |
| Chartography (gráficos visuais, sem ferramentas) | 73,4% | 44,8% | 64,4% | 71,0% | 72,5% |

**Primeiro: a linha de programação de destaque compara níveis de esforço diferentes.** Os 49,1% do Fable 5.2 no FrontierCode 2.0 são em `xhigh`; os 41,1% do Fable 5.1 são em `medium`. A Anthropic indica isso nas próprias notas de rodapé, e a maior parte da cobertura tirou os rótulos. Não é um número inventado — só não é o salto de 8 pontos com as mesmas configurações que parece ser. A linha FrontierSWE v2 (69,9% contra 56,3%) não tem essa ressalva e é a comparação de programação mais limpa.

**Segundo: o Fable 5.2 não varre.** O Gemini 4 Carbon o supera no AutomationBench (53,9% contra 51,4%) e — a linha que ninguém citou — **o Opus 5.5 o supera no Elo do AA-Briefcase, 1800 a 1785**, mesmo com o Fable 5.2 vencendo a pontuação por rubrica do mesmo benchmark, 66,1% a 61,2%. Uma pontuação por rubrica e um Elo de confronto direto medem coisas diferentes, e aqui discordam. Se a sua carga de trabalho é trabalho de conhecimento e não programação de longo horizonte, essa discordância é a linha mais relevante para a decisão na tabela, e argumenta por rodar seus próprios evals em vez de atualizar com base em um post de lançamento.

**Terceiro: os maiores saltos estão nos domínios mais estreitos.** O RoboDojo Sim mais que dobra (27,6% → 64,9%) e o Remote Labor Index mais que dobra (17,9% → 41,3%). Impressionante, e também as linhas com menor chance de prever qualquer coisa sobre a sua aplicação. A lição geral e a lista de seis perguntas: [Como ler um benchmark de IA sem se deixar enganar](/docs/models/reading-ai-benchmarks).

Do lado do Mythos, a tabela da Anthropic o pontua ligeiramente acima do Fable 5.2 exatamente onde as salvaguardas atuam: **76,3%** no CyScenarioBench, **89,6%** no CVE Rediscovery, **85,1%** no projeto de ligantes de novo em 24 horas, **75,3%** no Terminal-Bench-Science 0.1.

## Fable 5.2 vs Mythos 5.2

A declaração da própria Anthropic é o enquadramento mais claro disponível e vale citar em vez de parafrasear: "Claude Fable e Claude Mythos são o mesmo modelo subjacente. O Fable tem fortes salvaguardas de cibersegurança e biologia para proteger contra uso indevido, o que nos permite disponibilizá-lo a todos os usuários."

Então o Mythos 5.2 não é um modelo maior. São os mesmos pesos sem as salvaguardas de cibersegurança e biologia, disponíveis apenas para organizações verificadas por programas como o **Cyber Verification Program**. A Anthropic também afirma que as salvaguardas do Fable 5.2 são "tão robustas quanto as do Fable 5.1, mas produzem menos bloqueios desnecessários" — então, se trabalho benigno de segurança ou de ciências da vida estava acionando os classificadores na 5.1, a taxa de falsos positivos deve ser menor antes mesmo de você considerar pedir acesso.

Na prática: os dois leem os blocos de raciocínio um do outro, então mover uma conversa entre eles mantém o raciocínio intacto. Se uma recusa está bloqueando trabalho legítimo, o caminho é um programa de verificação, não um contorno por prompt.

## Recusas e fallback

O Fable 5.2 recusa dentro da resposta: **HTTP 200** com `stop_reason: "refusal"` e um objeto `stop_details` que nomeia a categoria. Cinco categorias:

- `cyber` — pode viabilizar malware ou desenvolvimento de exploits
- `bio` — pode viabilizar dano biológico, como métodos de laboratório perigosos
- `frontier_llm` — pode ajudar a desenvolver modelos de IA concorrentes
- `reasoning_extraction` — pede ao modelo que reproduza seu raciocínio interno no texto da resposta
- `general_harms` — outra área da política de uso

Duas notas operacionais. Os alvos de fallback no servidor permitidos para o Fable 5.2 são **Opus 4.8 e Opus 5** — e ambos, segundo a mudança incompatível nº 2, não conseguem ler os blocos de raciocínio do Fable 5.2, então um fallback perde o raciocínio da conversa. E **`reasoning_extraction` não tem fallback recomendado**, então essa recusa permanece; a correção é parar de pedir raciocínio no texto da resposta e lê-lo dos blocos de raciocínio com `display: "summarized"`.

## Uma contradição de fontes, relatada em vez de resolvida

Em 10 de novembro de 2026, duas páginas oficiais da Anthropic descrevem o status do Fable 5.1 de modos diferentes. A [visão geral dos modelos](https://platform.claude.com/docs/en/models/overview) lista `claude-fable-5-1` em **"Legacy models (still available)"**. A tabela de status de [descontinuação de modelos](https://platform.claude.com/docs/en/about-claude/model-deprecations) o lista como **Active**, sem descontinuação anunciada e com um piso de aposentadoria não anterior a 1º de setembro de 2027.

São conciliáveis, não conflitantes, e a distinção é útil: no vocabulário de ciclo de vida da própria Anthropic, **Legacy** significa "deixará de receber atualizações e poderá ser descontinuado no futuro" — um degrau antes de **Deprecated**, quando uma data de aposentadoria é atribuída. O agrupamento da visão geral é o sinal editorial; a tabela de status é o sinal contratual. A Anthropic se compromete com pelo menos **60 dias de aviso** antes de aposentar um modelo lançado publicamente, e esse relógio começa quando o aviso é emitido.

De qualquer forma, não há motivo para demorar: o Fable 5.1 agora custa **mais** que seu sucessor. Acompanhamento completo do ciclo de vida: [Monitor de descontinuações e migrações](/docs/whats-new/deprecations).

## Erros comuns

- **Tratar "funciona no Fable 5.1" como prova de que o seu tratamento de histórico está correto.** Pode provar apenas que sua conta é anterior a 31 de agosto de 2026. É a forma mais provável de esta migração te morder.
- **Recorrer a `"drop_block"` como correção em vez de paliativo.** Ele converte um 400 em uma conta: raciocínio descartado significa que o modelo raciocina de novo.
- **Levar adiante um nível de esforço.** A mesma palavra significa uma quantidade diferente de raciocínio em outro modelo. Varra de novo.
- **Deixar linhas "responda direto" no prompt.** Elas não funcionam mais em `medium` e acima, e ainda custam tokens. Reduza o esforço em vez disso.
- **Adicionar a frase de propriedade do código a uma base de código que é do usuário.** Ela multiplica por cerca de cinco a mesclagem de duplicatas, eleva os tokens de saída em ~1,5x e muda o comportamento de recursos existentes em uma tentativa a cada seis a dez. Serve para alguns repositórios e é errada para a maior parte do trabalho de clientes.
- **Mudar o `model` do consultor no meio da conversa.** Isso edita `tools`, então aciona a verificação de prefixo. Só em conversas novas.
- **Ler o resumo final do modelo como um diff completo.** Os testes da própria Anthropic dizem que mudanças pequenas ficam de fora dele.
- **Atualizar com base na tabela de lançamento.** Duas linhas vão contra o Fable 5.2, uma delas contra o Opus 5.5 por menos da metade do preço.

## Teste você mesmo

<Quiz questions={[
  {
    q: "Seu agente roda há dois meses no Fable 5.1 sem erros e injeta um lembrete de status no turno anterior do usuário a cada requisição. Você troca o ID para claude-fable-5-2 e começa a receber 400. O que aconteceu?",
    options: [
      "O Fable 5.2 removeu totalmente o suporte a edições de turno do usuário, sem alternativa",
      "A verificação de prefixo dos blocos de raciocínio, que no Fable 5.1 só dava erro em contas criadas a partir de 31 de agosto de 2026, vale para todas as contas no Fable 5.2",
      "O ID do modelo está errado — precisa de um sufixo de data",
      "Lembretes agora devem ser enviados como resultados de ferramenta"
    ],
    answer: 1,
    explain: "Esta é a mudança incompatível nº 1 e a falha de migração mais provável. Editar qualquer coisa antes de um bloco de raciocínio o invalida; no Fable 5.1 o 400 resultante só disparava em contas mais novas, então contas mais antigas rodavam um bug latente sem problemas. A correção durável é um histórico só de acréscimo (mensagens de sistema restritas ao turno para lembretes por turno); o paliativo é prefix_mismatch_behavior: \"drop_block\", que custa tokens de saída porque o modelo raciocina de novo."
  },
  {
    q: "Você roda um roteador que envia turnos difíceis ao Fable 5.2 e turnos baratos ao Opus 5.5 na mesma conversa. O que acontece com o raciocínio?",
    options: [
      "Nada — o Opus 5.5 é mais novo que o Fable 5.1, então lê os blocos do Fable 5.2",
      "A requisição falha com 400 até você habilitar um cabeçalho beta",
      "O Opus 5.5 descarta os blocos de raciocínio do Fable 5.2 antes de o modelo vê-los; a requisição tem sucesso, o descarte não é cobrado e é silencioso a menos que você envie thinking-binding-controls-2026-08-01 e leia input_transformations",
      "Os blocos são convertidos em blocos de texto e cobrados como entrada"
    ],
    answer: 2,
    explain: "A preservação é de mão única. O Fable 5.2 lê blocos de modelos anteriores; só o Fable 5.2 e o Mythos 5.2 leem os do Fable 5.2. O Opus 5.5 e o Fable 5.1 os descartam — assim como o Opus 4.8 e o Opus 5, que são os próprios alvos de fallback do Fable 5.2, então um fallback por recusa também perde o raciocínio."
  },
  {
    q: "Na tabela de lançamento da Anthropic, qual linha argumenta CONTRA mover trabalho de conhecimento do Opus 5.5 para o Fable 5.2?",
    options: [
      "FrontierSWE v2, onde o Opus 5.5 pontua mais",
      "AA-Briefcase v1.1 Elo, onde o Opus 5.5 faz 1800 contra 1785 do Fable 5.2 — embora o Fable 5.2 vença a pontuação por rubrica do mesmo benchmark",
      "Humanity's Last Exam, onde o Fable 5.2 perde para o GPT-6 Astra",
      "RoboDojo Sim, onde o ganho é o menor"
    ],
    answer: 1,
    explain: "A pontuação por rubrica e o Elo de confronto direto no mesmo benchmark discordam, e o Elo favorece o Opus 5.5 por menos da metade do preço. O Gemini 4 Carbon também supera o Fable 5.2 no AutomationBench (53,9% contra 51,4%). Separadamente, a linha de destaque FrontierCode 2.0 compara o Fable 5.2 em xhigh com o Fable 5.1 em medium — rotulado pela Anthropic, retirado pela maior parte da cobertura."
  },
  {
    q: "O prompt de sistema de uma base de código de cliente diz 'Sem refatorações, renomeações ou limpezas de passagem.' Um colega adiciona a frase de propriedade do código para melhorar a estrutura. O que esperar?",
    options: [
      "Nada — o limite de escopo anterior cancela a frase de propriedade",
      "Um 400, porque as duas instruções entram em conflito",
      "O modelo ainda mescla código duplicado em cerca de um terço das tentativas, usa ~1,5x os tokens de saída e pode mudar o comportamento de recursos existentes em uma tentativa a cada seis a dez",
      "A frase de propriedade só vale quando é a primeira linha do prompt"
    ],
    answer: 2,
    explain: "A Anthropic testou exatamente essa combinação: o limite de escopo não cancela a frase de propriedade. Em trabalho de cliente em que o usuário é dono do código e quer mudanças mínimas, deixe a frase de fora em vez de tentar cercá-la — e revise o diff, não o resumo final do modelo, que omite mudanças pequenas."
  }
]} />

## Termos que vale lembrar

<Flashcards cards={[
  {front: "Verificação de prefixo", back: "O teste da API para saber se algo antes de um bloco de raciocínio mudou desde que o modelo o produziu — system, tools ou uma mensagem anterior. No Fable 5.2, uma violação retorna 400 'The block is bound to a different conversation' em TODAS as contas; no Fable 5.1, só em contas criadas a partir de 31 de agosto de 2026."},
  {front: "prefix_mismatch_behavior: \"drop_block\"", back: "Configuração beta (thinking-binding-controls-2026-08-01) que descarta blocos de raciocínio inválidos e tem sucesso em vez de dar erro, reportando cada um em um array input_transformations de nível superior. Um paliativo: raciocínio descartado significa que o modelo raciocina de novo, elevando os tokens de saída."},
  {front: "computer_toolset_20260801", back: "O conjunto de ferramentas de uso de computador que o Fable 5.2 exige. A ferramenta anterior computer_20251124 retorna 400 em todas as plataformas exceto Amazon Bedrock, onde ainda funciona."},
  {front: "Regra de pareamento do consultor", back: "Um executor Fable 5.2 ou Mythos 5.2 aceita apenas claude-fable-5-2 ou claude-mythos-5-2 como consultor. Mudar o model do consultor edita tools, então faça isso em conversas novas. Todo executor aceita um consultor Fable 5.2."},
  {front: "Modo rápido", back: "Modo opcional do Fable 5.2 / Mythos 5.2: até 2,5x os tokens de saída por segundo a exatamente 2x a tabela (US$ 16 entrada / US$ 80 saída). No Microsoft Foundry é um ID de modelo separado, claude-fable-5-2-fast."},
  {front: "Fable vs Mythos", back: "Anthropic: 'o mesmo modelo subjacente'. O Fable carrega as salvaguardas de cibersegurança e biologia que permitem lançá-lo a todos; o Mythos é a versão sem elas, para organizações verificadas por programas como o Cyber Verification Program. Eles leem os blocos de raciocínio um do outro."},
  {front: "reasoning_extraction", back: "A única categoria de recusa do Fable 5.2 sem fallback recomendado no servidor, então a recusa permanece. Disparada ao pedir ao modelo que reproduza seu raciocínio interno no texto da resposta; leia os blocos de raciocínio com display: \"summarized\" em vez disso."},
  {front: "Legacy vs Deprecated", back: "No vocabulário de ciclo de vida da Anthropic: Legacy = não recebe mais atualizações, pode ser descontinuado depois. Deprecated = não recomendado, com data de aposentadoria atribuída. O Fable 5.1 está atualmente listado como Legacy na visão geral dos modelos, mas Active na tabela de status."},
]} />

## Conclusões

<Callout type="takeaways" items={[
  "A verificação de prefixo se estender a todas as contas é o principal risco, não um recurso: código que edita o histórico da conversa rodou sem erros em uma conta mais antiga sob o Fable 5.1 e retorna 400 depois da troca. Teste mesmo que você nunca tenha visto o erro.",
  "Esta é a primeira versão intermediária de um modelo principal do Claude mais barata que a antecessora — US$ 8/US$ 40 contra US$ 10/US$ 50, com o multiplicador de leitura de cache inalterado em 0,025x. Não há argumento de preço para ficar no Fable 5.1.",
  "Ainda não é a opção barata: o Opus 5.6, ponto de partida recomendado pela Anthropic desde 21 de dezembro de 2026 (substituindo o Opus 5.5), custa metade. Recorra ao Fable 5.2 quando seus evals no Opus com esforço mais alto ficarem aquém.",
  "Apague antes de acrescentar: 'responda direto, sem deliberar' não funciona mais em esforço medium e acima, um orçamento de tokens escrito no prompt elevou o custo com desempenho equivalente, e as linhas 'trate essa resposta como concluída' do Opus 5.5 deixam o modelo muito menos propenso a apontar seus próprios erros anteriores.",
  "A frase de propriedade do código é a linha de maior alavancagem do lançamento e uma troca genuína: a mesclagem de duplicatas vai de menos de um décimo das tentativas a cerca da metade, com ~1,5x os tokens de saída e mudanças de comportamento não pedidas em uma tentativa a cada seis a dez. Certa para o seu próprio repositório, errada para a maior parte do trabalho de clientes.",
  "Leia a tabela de lançamento com as notas de rodapé: a linha de destaque FrontierCode 2.0 compara xhigh com medium, o Gemini 4 Carbon vence o AutomationBench e o Opus 5.5 vence o Elo do AA-Briefcase por menos da metade do preço.",
]} />

## Próximo

- [Claude Fable 5.1: o que mudou e como migrar](/docs/models/fable-5-1-field-guide) — o lançamento que este substitui, e de onde vieram as regras do raciocínio sempre ativo e do `tool_choice` forçado
- [Claude Opus 5.6 e Sonnet 5.6: o guia](/docs/models/opus-5-6-sonnet-5-6-field-guide) — o Opus 5.6 é o modelo com que a Anthropic agora manda você começar, pela metade do preço
- [Claude Opus 5.5: o guia](/docs/models/opus-5-5-field-guide) — o Opus anterior e a coluna de comparação na tabela de lançamento do Fable 5.2
- [Como ler um benchmark de IA sem se deixar enganar](/docs/models/reading-ai-benchmarks) — a lista de verificação por trás da leitura da tabela de lançamento nesta página

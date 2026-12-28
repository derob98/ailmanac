# Agentes de uso do computador comparados

> Source: https://derob98.github.io/ailmanac/pt-BR/docs/models/computer-use-agents · AILmanac (CC BY 4.0) · last verified 2026-11-30

Claude, GPT e Gemini já conseguem controlar uma tela, mas cada um expõe um espaço de ações, um contrato de coordenadas e uma barreira de segurança diferentes. O que realmente quebra e como construir um loop que aguente.

<LevelBadge level="advanced" />

Todos os grandes laboratórios agora oferecem um modelo capaz de olhar para uma tela e clicar nela. A ferramenta computer use da Anthropic, a ferramenta `computer` da OpenAI e a ferramenta `computer_use` do Google resolvem o mesmo formato de problema — tirar uma captura, decidir uma ação, executá-la, capturar de novo — e as três são *incompatíveis entre si no protocolo de maneiras que não ficam óbvias até seus cliques começarem a cair 40 pixels fora do lugar*.

Esta página é o guia no nível do harness, não o ranking. O ranking muda todo mês; os modos de falha abaixo são os mesmos desde que a primeira prévia foi lançada.

:::caution[Leitura de segurança relacionada]
Quando a tela que um agente controla é um *navegador*, o agente também fica acima de uma fronteira na qual a web confia há 30 anos — veja [Navegadores agênticos quebram a política de mesma origem](/docs/security/agentic-browsers-same-origin) para os achados da UW sobre Atlas, Comet, Gemini in Chrome e Claude for Chrome.
:::

:::tip[Padrão relacionado]
Na variante de *login compartilhado* — um agente que controla uma sessão real do Chromium herdando seus cookies, via [ego lite](/docs/models/browser-agents-shared-login) e sua skill ego-browser — o loop acima se reduz a um modelo de JavaScript por turno e a postura de segurança se inverte (o agente tem seus privilégios por design).
:::

<Callout type="objectives" items={[
  "Entender o loop de agente que os três provedores compartilham — e os três pontos em que divergem",
  "Corrigir o bug de coordenadas que quebra a maioria das primeiras tentativas (Retina, redução de escala e limites de tamanho de imagem)",
  "Conhecer a barreira de segurança de cada provedor, porque ela faz parte do protocolo e não é um complemento opcional",
  "Ler o OSWorld com honestidade: o que a linha de base humana realmente significa",
  "Escolher corretamente o esforço de raciocínio — a opção mais barata não é a que você imaginaria",
]} />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool">
Nomes de modelos, cabeçalhos beta, limites de pixels e pontuações de benchmark mudam rápido nesta área. A `computer_toolset_20260801` da Anthropic não precisa de cabeçalho beta, enquanto as versões anteriores de ferramenta `computer_2025…` continuam em beta. A *mecânica* abaixo é duradoura; reconfira qualquer número, cabeçalho ou id de modelo na documentação do provedor listada em Fontes antes de publicar.
</VerifyNote>

## O loop que todos compartilham

Tire as marcas e os três são a mesma máquina de estados:

<Steps items={[
  {title: "Envie a tarefa e uma captura de tela", body: "O modelo recebe sua instrução e uma imagem da tela atual. Alguns provedores também querem a URL atual ou um histórico curto das ações recentes."},
  {title: "O modelo devolve uma ação, não um resultado", body: "Clique em (x, y). Digite isto. Role aqui. É um pedido para o seu código fazer algo — o modelo não consegue tocar na máquina sozinho."},
  {title: "Seu harness executa", body: "Isso é responsabilidade sua. A Anthropic diz com todas as letras: sua aplicação precisa executar a ferramenta; o Claude não pode executá-la diretamente. Você implementa a captura de tela, o mouse e o teclado."},
  {title: "Capture de novo e devolva", body: "A nova tela volta como resultado de ferramenta. O modelo vê a consequência da própria ação — esse é todo o sinal de realimentação."},
  {title: "Repita até não voltar nenhuma ação", body: "O término é a ausência de um novo pedido de ação, não um sinalizador de 'concluído'. Seu loop precisa de um limite próprio de passos e de detecção de travamento."},
]} />

A consequência que passa despercebida: **a única percepção de mundo do modelo é a imagem que você envia.** Toda falha abaixo é, na verdade, uma falha dessa imagem ou do espaço de coordenadas que ela implica.

## Onde os três divergem

A divergência não é «qual é mais inteligente». É o *contrato*.

| | Anthropic (Claude) | OpenAI (GPT) | Google (Gemini) |
|---|---|---|---|
| **Espaço de ações** | 17 primitivas de desktop, cada uma sendo uma ferramenta-membro própria da `computer_toolset_20260801`: `screenshot`, `zoom`, `left_click`, `left_click_drag`, `type`, `key`, `scroll`, `hold_key`, `wait`… | Ações de interface estruturadas: `click`, `double_click`, `scroll`, `type`, `keypress`, `drag`, `move`, `wait`, `screenshot` | Um conjunto por ambiente: o navegador acrescenta `navigate`, `go_back`, `go_forward`; o mobile acrescenta `open_app`, `list_apps`, `long_press`; o desktop são comandos de mouse e teclado no nível do sistema operacional |
| **Coordenadas** | Pixels da captura que você devolveu. A toolset não aceita dimensões de tela | Pixels; se você reduzir a captura, é você quem mapeia as coordenadas de volta | **Normalizadas em uma grade 1000×1000** (0–999 em cada eixo), qualquer que seja o tamanho da tela. Cada ação também traz um campo `intent` |
| **Encanamento do loop** | Muitas vezes vários blocos `tool_use` por turno; execute-os em ordem, responda a **todos** e repita o `toolset_name` | `computer_call` com um array `actions` ordenado → `computer_call_output` identificado por `call_id`; `previous_response_id` carrega o histórico para você não reenviá-lo | Chamada de função → `function_result` com uma captura nova |
| **Barreira de segurança** | Classificadores de injeção examinam automaticamente o que a ferramenta devolve | `pending_safety_checks` que você precisa confirmar explicitamente | `safety_decision` com categorias de política |
| **Ponto forte** | Controle geral de desktop / nível do sistema operacional | Desktop e navegador, mais um caminho de execução de código | Navegador, Android e desktop, escolhidos por requisição |

A linha do espaço de ações é a que decide a arquitetura. Os conjuntos de navegador e mobile do Google são **semânticos** — `go_back` é um conceito que o modelo consegue nomear. O uso do computador da Anthropic é **mecânico** — voltar significa que o modelo precisa achar e clicar no botão de voltar, ou apertar a combinação de teclas certa. Ações semânticas só existem onde o ambiente as define; primitivas mecânicas funcionam em qualquer lugar. (Para trabalho que fica dentro de páginas web, a Anthropic agora indica uma [ferramenta browser use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool) separada, cujos membros agem sobre a própria página.)

Portanto: portar um agente de uso do computador entre provedores **não** é trocar de modelo. É reescrever o executor de ações do harness. Orce de acordo. (Mesma lição de [CLIs de agentes de código comparadas](/docs/models/coding-agent-clis-compared): é com o harness, não com o modelo, que você está de fato casado.)

## O bug de coordenadas que devora sua primeira semana

Esta é a coisa de maior valor da página, porque quase todo mundo cai nela e o sintoma parece «o modelo é ruim de clique».

**Ele não é ruim de clique. Sua imagem e seu espaço de coordenadas discordam.**

Três causas independentes, que se acumulam:

### 1. Retina / HiDPI dobra sua imagem

Telas Retina do macOS capturam com uma razão de pixels do dispositivo igual a 2 — a imagem tem *o dobro* da resolução das coordenadas lógicas da tela. Envie assim e o modelo raciocina sobre uma imagem de 2880 de largura enquanto seu executor de cliques pensa em pontos lógicos de 1440. Todo clique cai mais ou menos na metade da posição pretendida, de forma consistente, em uma direção.

Correção: reduza por 2 antes de enviar, **ou** divida por dois as coordenadas que o modelo devolve. Não as duas coisas.

### 2. Imagens grandes demais: rejeitadas na nova toolset, reduzidas em silêncio no resto

Os modelos têm limites de tamanho de imagem — e eles variam *entre modelos do mesmo laboratório*. O Claude Opus 4.7 e os modelos posteriores, incluindo todos os que suportam `computer_toolset_20260801`, aceitam até **2.576 pixels** na borda longa *e* **4.784 tokens visuais** no total (`⌈width / 28⌉ × ⌈height / 28⌉`, cerca de 3,75 megapixels). Modelos Claude anteriores aceitam **1.568 pixels** e cerca de 1,15 megapixel. Confira os dois limites: uma captura pode passar no teste da borda longa e ainda estourar o total de tokens.

O que acontece acima do limite agora depende da ferramenta:

- **`computer_toolset_20260801` falha de forma barulhenta.** A API não reduz para você; uma captura ou imagem de zoom grande demais é rejeitada com um erro de validação.
- **No resto, a armadilha é silenciosa.** Entradas de imagem comuns são **reduzidas para você**, e integrações antigas da ferramenta computer dependiam disso. O modelo então devolve coordenadas no espaço da imagem que *ele* viu, e você nunca fica sabendo o fator de escala. A OpenAI documenta o mesmo risco: até `detail: "original"` pode redimensionar imagens que excedam os limites do modelo.

Nos dois casos a correção é idêntica: **sempre redimensione no cliente**, guarde o fator e reescale você mesmo as coordenadas devolvidas. Só as versões antigas da ferramenta do Claude também querem `display_width_px`/`display_height_px` com as dimensões que você realmente enviou — a toolset **rejeita** esses campos.

### 3. Configurações de detalhe e proporção

Na ferramenta da OpenAI, prefira `detail: "original"` nas capturas: a OpenAI diz que isso preserva a resolução e melhora a precisão dos cliques, ao custo de mais tokens de entrada. No Gemini, lembre-se de converter: `x / 1000 * screen_width`. E se você redimensionar sem preservar a proporção, os cliques caem na *região* certa e erram o *alvo*.

<PromptCard title="Escala de coordenadas — o formato da correção">
{`# Before sending: shrink to fit the model's image limit, remember the factor.
# Claude Opus 4.7 and later. Older Claude models: 1568 px and ~1.15 MP.
import math
LONG_EDGE_LIMIT, MAX_VISUAL_TOKENS = 2576, 4784

scale = min(1.0, LONG_EDGE_LIMIT / max(width, height))
sent_w, sent_h = int(width * scale), int(height * scale)
while math.ceil(sent_w / 28) * math.ceil(sent_h / 28) > MAX_VISUAL_TOKENS:
    scale *= 0.99
    sent_w, sent_h = int(width * scale), int(height * scale)
# -> send the resized image. computer_toolset_20260801 takes no display dimensions.

# After the model replies: map its coordinates back to the real screen.
real_x, real_y = model_x / scale, model_y / scale
# On a Retina capture you did NOT pre-downscale, divide by the device pixel ratio too.`}
</PromptCard>

### Cola rápida de sintoma → causa

| Sintoma | Quase certamente |
|---|---|
| Cliques consistentemente deslocados em uma direção | Coordenadas do espaço de pixels da captura aplicadas, sem escala, a uma tela de outro tamanho |
| Cliques caem na área certa mas erram alvos pequenos | Detalhe perdido na redução, ou proporção distorcida no redimensionamento |
| Precisão ruim em todo lugar | Resolução *baixa* demais — tente 1280x720 como piso |
| O modelo lê errado textos minúsculos (títulos de aba, nomes de arquivo, números de linha) | Ele precisa de zoom, e você desativou ou não implementou `zoom` |

**Orientação de resolução, dos próprios fornecedores:** a Anthropic sugere 1024x768 ou 1280x720 para desktop em geral, 1280x800 ou 1366x768 para aplicações web, e diz explicitamente para evitar passar de 1920x1080. Os exemplos atuais da OpenAI usam um viewport de 1440x900. Maior *não* é melhor — você paga tokens por pixels e depois joga o detalhe fora na redução.

### A saída de emergência do zoom

Na `computer_toolset_20260801`, `zoom` é um dos 17 membros e vem **ativado por padrão**: implemente-o, ou retenha-o com `"configs": {"zoom": {"enabled": false}}`. (Na antiga `computer_20251124` ele ficava desativado até você definir `enable_zoom: true`.) Com ele ligado, o Claude amplia uma região quando precisa ler texto pequeno ilegível na resolução base da captura: nomes de arquivo na barra lateral, títulos de aba, texto da barra de status, números de linha, rótulos de botões.

Nota operacional nada óbvia: se o Claude *não* está dando zoom quando você espera, a correção costuma ser perguntar sobre **uma região ou um elemento específico**, e não sobre a tela como um todo.

### Saindo de `computer_20251124`

Claude Fable 5.2, Mythos 5.2, Opus 5.5, Sonnet 5.5 e Haiku 5.5 recebem o uso do computador via `{"type": "computer_toolset_20260801"}` e retornam **400** para versões de ferramenta que não aceitam, como `computer_20251124` na Claude API. (No Amazon Bedrock esses modelos ainda a aceitam.) No sentido inverso, Opus 4.7, Opus 4.6 e Sonnet 4.6 suportam *apenas* `computer_20251124`, atrás do cabeçalho beta `computer-use-2025-11-24`. Trocar a string de tipo não basta:

<Steps items={[
  {title: "Remova os campos antigos", body: "Tire o cabeçalho beta e apague name, display_width_px, display_height_px, display_number e enable_zoom da entrada de tools. A toolset rejeita cada um desses campos."},
  {title: "Despache por name mais toolset_name", body: "Não existe mais input.action. A ação é o name do bloco tool_use, e o bloco carrega toolset_name: computer. Repita esse toolset_name em todo tool_result."},
  {title: "Trate lotes", body: "O Claude frequentemente devolve várias ações em um turno. Execute-as em ordem e pare na primeira falha. Todo bloco precisa de um resultado: responda os pulados com is_error true e exatamente 'Not executed: an earlier computer action in this turn failed.' Deixar um sem resposta faz a requisição falhar. Se você ainda não consegue executar lotes, defina disable_parallel_tool_use em tool_choice."},
  {title: "Confirme antes de cada bloco, não de cada turno", body: "Um lote pode concluir uma ação de várias etapas dentro de um único turno. Se um humano aprova ações com consequências, verifique antes de cada bloco ser executado."},
  {title: "Respeite repeat em key", body: "O membro key aceita um repeat opcional de 1 a 100. Um handler que ignora campos desconhecidos aperta a tecla uma vez só."},
  {title: "Pare de podar capturas antigas", body: "Em Fable 5.2, Fable 5.1, Mythos 5.2, Mythos 5.1, Opus 5.5, Sonnet 5.5 e Haiku 5.5, remover uma captura anterior invalida todos os blocos de pensamento posteriores do histórico. Acima de 20 imagens por requisição, um limite mais rígido por imagem passa a valer para todas, então redimensione para menor em vez de podar."},
]} />

## Barreiras de segurança fazem parte do protocolo

Não trate isso como um acessório. Nas três APIs, o mecanismo de segurança muda o formato do seu loop.

A **Anthropic** treinou o modelo para resistir a injeção de prompt *e* executa classificadores sobre seus prompts automaticamente quando as ferramentas de uso do computador estão em jogo. Quando um classificador identifica uma provável injeção **no que a ferramenta devolve, como uma captura de tela**, ele orienta o modelo a verificar se a instrução veio mesmo do usuário antes de agir. Isso é ótimo com um humano presente e se encaixa mal em um pipeline sem supervisão — por isso existe um opt-out, liberado mediante contato com o suporte.

A **OpenAI** expõe `pending_safety_checks` que seu código precisa confirmar explicitamente (`acknowledged_safety_checks`) antes de o loop prosseguir. A barreira está nas suas mãos, e pulá-la é uma decisão que você toma no código.

O **Google** devolve uma `safety_decision` — permitido, `require_confirmation` ou bloqueado — guiada por categorias de política que incluem `FINANCIAL_TRANSACTIONS`, `COMMUNICATION_TOOL`, `ACCOUNT_CREATION`, `SENSITIVE_DATA_MODIFICATION` e `LEGAL_TERMS_AND_AGREEMENTS`. Você pode sobrepor algumas categorias, mas o Google avisa que o modelo ainda pode perguntar, então sempre trate a decisão. A triagem de injeção de prompt nas capturas está disponível como opt-in.

A ameaça é real e específica: **uma captura de tela é entrada não confiável.** Texto renderizado em uma página, em uma imagem, em um PDF que o agente abriu — tudo isso chega ao modelo pelo mesmo canal das suas instruções. A própria documentação da Anthropic observa que o Claude, em algumas circunstâncias, seguirá instruções encontradas no conteúdo mesmo quando conflitam com as suas. As mitigações de todos os provedores convergem para as mesmas três regras: isole o ambiente, mantenha um humano nas ações de alto impacto e trate tudo na tela como hostil.

Se o agente precisa fazer login, esse risco sobe muito — credenciais mais conteúdo injetável é a pior combinação nesta área. Veja [Protegendo agentes locais e híbridos](/docs/models/securing-local-and-hybrid-agents) e [Injeção de prompt](/docs/security/prompt-injection) para o manual de defesa.

## Lendo o OSWorld com honestidade

O **OSWorld** é a régua compartilhada, e é boa porque é difícil de fraudar: coloca um agente em um sistema operacional real com aplicações reais e avalia com verificação **baseada em execução** — um script confere se o arquivo foi de fato salvo, não se o agente disse que salvou. O benchmark abrange **369 tarefas** (361 no conjunto padrão de avaliação, já que um punhado de tarefas do Google Drive exige preparação manual) e traz **134 funções de avaliação baseadas em execução**. O OSWorld-Verified é a revisão depurada, com os exemplos quebrados relatados pela comunidade corrigidos e o tempo de avaliação reduzido para cerca de uma hora na AWS.

Dois números que vale a pena manter juntos:

- **A linha de base humana é de ~72,4%.** Não 100%. Essas tarefas são realmente chatinhas, e humanos também se atrapalham.
- **Quando o OSWorld foi lançado, o melhor modelo marcava 12,24%.**

Agentes de fronteira já relatam pontuações na casa dos 70 para cima — o que significa que a manchete «agentes atingiram o nível humano no uso do computador» é *aritmeticamente defensável e praticamente enganosa*. Uma pontuação de benchmark é um resultado de **modelo + harness + scaffold**, exatamente como em um benchmark de código (veja [A lacuna entre capacidade e confiabilidade](/docs/frontiers/the-capability-reliability-gap)). O seu harness não é o deles. E uma taxa de 75% em tarefas isoladas se acumula brutalmente: um fluxo de oito passos em que cada passo é 95% confiável tem sucesso em cerca de 66% das vezes.

Trate o OSWorld como evidência de que a *capacidade* existe, e o seu próprio conjunto de avaliação como a única evidência de que o seu *produto* funciona.

## O resultado sobre esforço de raciocínio que ninguém espera

Os benchmarks internos da Anthropic trazem uma orientação que inverte a intuição comum. Ela foi publicada apenas para os modelos que usam a antiga ferramenta `computer_20251124`, então trate-a como uma hipótese a testar nos mais novos (vários dos quais, de todo modo, não permitem desligar o pensamento):

- **Opus 4.7:** esforço `high` como padrão; caia para `low` em cargas de alto volume ou sensíveis a custo.
- **Sonnet 4.6 e Opus 4.6:** `medium` é a melhor relação precisão/custo. **Evite `max`** — em tarefas de interface ele adiciona custo em tokens sem melhorar a precisão.
- O contraintuitivo: nesses modelos, **o esforço `low` usa *menos* tokens de saída do que desativar o pensamento por completo.** Um pouco de raciocínio evita erros, erros custam novas tentativas — e novas tentativas custam muito mais tokens do que o raciocínio custou.

Então, nesses modelos, «desligue o pensamento para economizar» costuma estar errado no uso do computador.

Mais um detalhe na escolha do modelo, de novo entre os modelos de `computer_20251124`: precisão mecânica de clique não é o mesmo eixo que inteligência. O Sonnet 4.6 é mecanicamente *mais* preciso ao clicar que o Opus 4.6, e mais robusto quando as capturas foram muito reduzidas. O Opus 4.7 diminui essa diferença e eleva o limite de pixels, de modo que já de início precisa de menos redução.

<Flashcards cards={[
  {front: "Por que os cliques caem na metade da posição pretendida em um Mac?", back: "A Retina captura com razão de pixels do dispositivo 2 — a captura tem o dobro do espaço lógico de coordenadas. Reduza a imagem pela metade, ou divida por dois as coordenadas devolvidas. Não as duas coisas."},
  {front: "Por que a redução de imagem no servidor é uma armadilha?", back: "O modelo devolve coordenadas no espaço da imagem que viu, e você nunca fica sabendo o fator de escala. A computer_toolset_20260801 agora rejeita capturas grandes demais com um erro de validação. Sempre redimensione no cliente."},
  {front: "Limites de imagem do Claude para uso do computador", back: "Opus 4.7 e posteriores: 2.576 px na borda longa e 4.784 tokens visuais. Modelos anteriores: 1.568 px e ~1,15 MP. Com computer_toolset_20260801, tudo acima do limite é rejeitado."},
  {front: "Linha de base humana do OSWorld", back: "~72,4% — não 100%. As tarefas são realmente difíceis, e a melhor pontuação inicial de um modelo foi 12,24%."},
  {front: "Esforço de raciocínio mais barato no uso do computador com Claude", back: "Não é 'desligado'. No Sonnet 4.6 / Opus 4.6, `low` usa menos tokens de saída que desativar o pensamento, porque menos erros significam menos novas tentativas. Evite `max` em tarefas de interface."},
  {front: "Espaço de ações do Gemini x o da Anthropic", back: "O Gemini escolhe um conjunto por ambiente, com ações semânticas no navegador (navigate, go_back) e no mobile (open_app), e coordenadas normalizadas de 0 a 999. O uso do computador do Claude são primitivas mecânicas de desktop em pixels da captura."},
  {front: "safety_decision / pending_safety_checks", back: "O Google devolve uma safety_decision (permitido / require_confirmation / bloqueado) por categoria de política; a OpenAI devolve pending_safety_checks que seu código precisa confirmar antes de continuar. A barreira está dentro do loop, não em volta dele."},
]} />

## Um harness que sobrevive ao contato com a realidade

<Steps items={[
  {title: "Sandbox primeiro, sempre", body: "Um contêiner ou VM sem nada de valioso dentro. Todos os provedores dizem isso e todos falam sério: mais cedo ou mais tarde o agente vai clicar em algo que você não pretendia."},
  {title: "Fixe o espaço de coordenadas", body: "Capture, redimensione no cliente até o limite do seu modelo e guarde o fator de escala (ou converta a partir da grade 0–999 do Gemini). Escreva isso uma vez e nunca mais pense no assunto."},
  {title: "Limite o loop", body: "O término é 'nenhuma ação a mais devolvida' — o que nunca acontece se o agente estiver preso em um modal que não consegue fechar. Adicione um orçamento máximo de passos e um detector de travamento (capturas idênticas N vezes seguidas)."},
  {title: "Decida explicitamente sua política de barreira de segurança", body: "Humano no loop, ou sem supervisão com opt-out e um raio de impacto menor. Não descubra isso por acidente quando um pedido de confirmação travar seu cron job."},
  {title: "Monte uma avaliação de dez tarefas antes da segunda funcionalidade", body: "Verificada por execução, como faz o OSWorld: confira que o mundo mudou, não que o agente disse que mudou. É o único número sobre o seu sistema que significa alguma coisa."},
  {title: "Prefira a API aos pixels sempre que puder", body: "O agente de uso do computador mais confiável é o que não precisa usar o computador. Se o alvo tem uma API, um servidor MCP ou uma CLI, esse caminho é mais rápido, mais barato e ordens de magnitude mais confiável. Telas são o plano B, não o objetivo."},
]} />

Esse último passo é o estratégico. O uso do computador é o adaptador universal para software sem API — aplicações desktop legadas, portais de fornecedores, qualquer coisa atrás de um login sem caminho de integração. É uma gambiarra magnífica, e continua sendo uma gambiarra. Recorra primeiro a [MCP e ferramentas de verdade](/docs/models/claude-mcp-local-tools).

<Quiz questions={[
  {
    q: "Os cliques do seu agente de uso do computador saem consistentemente deslocados em uma direção. Qual é a causa mais provável?",
    options: [
      "O modelo não é inteligente o bastante para tarefas de interface",
      "Coordenadas do espaço de pixels da captura são aplicadas sem escala a uma tela de outro tamanho",
      "A resolução da tela é alta demais para a aplicação",
      "Você precisa ativar o pensamento estendido"
    ],
    answer: 1,
    explain: "Um deslocamento constante em uma direção é a assinatura de um descompasso de espaços de coordenadas — classicamente uma captura Retina 2x, ou uma captura que você redimensionou sem reescalar as coordenadas devolvidas. Redimensione no cliente e guarde o fator."
  },
  {
    q: "Quando uma API reduz automaticamente capturas grandes demais, por que depender disso é um bug e não uma comodidade?",
    options: [
      "Deixa a requisição mais lenta",
      "Remove informação de cor de que o modelo precisa",
      "O modelo devolve coordenadas no espaço da imagem redimensionada, e você nunca fica sabendo o fator de escala para mapeá-las de volta",
      "Faz a requisição ser rejeitada"
    ],
    answer: 2,
    explain: "O redimensionamento acontece no servidor, então seu código não tem fator de escala. As coordenadas do modelo estão corretas — para uma imagem que você nunca viu. Redimensione no cliente para que o fator seja seu. (A computer_toolset_20260801 do Claude, em vez disso, rejeita capturas grandes demais.)"
  },
  {
    q: "No uso do computador com Claude no Sonnet 4.6, qual configuração de esforço de raciocínio costuma custar MENOS tokens de saída?",
    options: [
      "Pensamento totalmente desativado",
      "low",
      "max",
      "Todas têm custo idêntico"
    ],
    answer: 1,
    explain: "Contraintuitivo, mas documentado: `low` usa menos tokens de saída do que desligar o pensamento, porque um pouco de raciocínio evita erros, e erros causam novas tentativas que custam muito mais que o raciocínio. `max` adiciona custo sem ganho de precisão em tarefas de interface."
  },
  {
    q: "A linha de base humana do OSWorld é de cerca de 72%. O que isso implica sobre um agente com 75%?",
    options: [
      "O agente é sobre-humano e está pronto para produção em qualquer tarefa de interface",
      "O benchmark está quebrado e deve ser ignorado",
      "Ele superou uma barra difícil na média de tarefas isoladas — mas a pontuação é um resultado de modelo mais harness, e a confiabilidade em vários passos se acumula para baixo",
      "Significa que o agente terá sucesso 75% das vezes no seu fluxo de trabalho"
    ],
    answer: 2,
    explain: "O número é real, mas é um par de modelo, harness e scaffold — não uma pontuação portátil do modelo. E o sucesso por passo se acumula: oito passos a 95% cada dão só ~66% de ponta a ponta. Construa sua própria avaliação verificada por execução."
  },
  {
    q: "Por que uma captura de tela é considerada entrada não confiável?",
    options: [
      "Capturas podem carregar malware na codificação da imagem",
      "O texto renderizado na tela chega ao modelo pelo mesmo canal das suas instruções, então o conteúdo de uma página pode agir como instrução injetada",
      "Capturas são sempre grandes demais para a API",
      "O modelo não consegue ler texto em imagens de forma confiável"
    ],
    answer: 1,
    explain: "É injeção de prompt via pixels. A documentação da Anthropic observa que o Claude às vezes seguirá instruções encontradas no conteúdo mesmo quando conflitam com as suas. Daí os classificadores automáticos de capturas, a safety_decision do Google e os pending_safety_checks da OpenAI — a barreira está embutida no protocolo."
  }
]} />

## Fontes e leitura complementar

- [Anthropic — Computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) — ferramentas-membro, ações em lote, a migração de `computer_20251124`, limites de imagem, escala de coordenadas, classificadores de injeção.
- [OpenAI — Computer use guide](https://developers.openai.com/api/docs/guides/tools-computer-use) e [receitas de integração](https://developers.openai.com/api/docs/guides/tools-computer-use-integration) — o loop `computer_call` / `computer_call_output`, verificações de segurança, detalhe das capturas.
- [Google — Gemini computer use](https://aistudio.google.com/docs/computer-use) — os conjuntos de ações e as coordenadas normalizadas em navegador, mobile e desktop; categorias de política da `safety_decision`.
- [OSWorld](http://osworld-v1.xlang.ai/) e [xlang-ai/OSWorld](https://github.com/xlang-ai/OSWorld) — o benchmark, sua verificação baseada em execução e a linha de base humana.
- [anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts) — a implementação de referência `computer-use-demo` (contêiner, display virtual, loop de agente).
- [openai/openai-cua-sample-app](https://github.com/openai/openai-cua-sample-app) — o harness de referência de uso do computador da OpenAI.
- [browser-use/browser-use](https://github.com/browser-use/browser-use) — um harness de agente de navegador agnóstico de modelo e muito usado, se você quer o caso do navegador sem construir o loop por conta própria.


## Próximos passos

- [Navegadores de login compartilhado para agentes de IA: o padrão ego lite](/docs/models/browser-agents-shared-login)
- [Agentes de desktop sem pixels](/docs/models/desktop-agents-accessibility-tree) — outra arquitetura por inteiro: ler a árvore de acessibilidade do sistema operacional em vez da tela, e os bugs de coordenadas acima deixam de existir. Cobre o contrato de refs, a resolução que falha fechada e a regra de nova tentativa entregue x não entregue de que todo loop desta página também precisa

# Migrando do ChatGPT para o Claude

> Source: https://derob98.github.io/ailmanac/pt-BR/docs/models/claude-for-chatgpt-users · AILmanac (CC BY 4.0) · last verified 2026-12-23

Mudar do ChatGPT para o Claude sem recomeçar do zero: o que é transferido (memória, instruções, Projects, Custom GPTs, histórico de chats), o que precisa ser refeito à mão, o fluxo oficial de importação de memória e um plano de migração de uma hora.

<LevelBadge level="beginner" />

Você usa o ChatGPT há um ano ou mais. Ele conhece seu trabalho, seu tom, os projetos aos quais você sempre volta. Mudar parece perder tudo isso. Na maior parte, você não vai perder. **Uma parte** passa por uma importação oficial, outra você refaz em uns dez minutos, e uma (seu histórico completo de chats) não é transferida de jeito nenhum. Saber qual é qual é a migração inteira.

<Callout type="objectives" items={[
  "Saber quais itens do ChatGPT são transferidos automaticamente, quais você refaz e quais ficam para trás",
  "Executar o fluxo oficial de importação de memória do Claude e conferir o que ele realmente manteve",
  "Transformar suas instruções personalizadas, Projects e Custom GPTs nos equivalentes do Claude",
  "Fazer backup de todo o seu histórico do ChatGPT antes de cancelar qualquer coisa",
]} />

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
A central de ajuda da Anthropic lista a importação de memória para os planos Free, Pro, Max, Ultra, Team e Enterprise na web e no Claude Desktop, exceto organizações Enterprise que ainda usam a experiência de memória anterior. A Anthropic classifica a importação como **experimental**: o Claude "may not always successfully incorporate imported memories" (pode nem sempre incorporar com sucesso as memórias importadas). Os nomes dos menus diferem entre o layout atualizado de Configurações (**Settings → Your Claude**) e o mais antigo (**Settings → Memory**). Planos e menus mudam, então confira a página vinculada antes de confiar neles.
</VerifyNote>

## O mapa da migração

Cada item do ChatGPT cai em um de três grupos:

| O que você tem no ChatGPT | Para onde vai no Claude | Como é transferido |
| --- | --- | --- |
| **Memória** (o que o ChatGPT aprendeu sobre você) | A [memória](/docs/claude-app/memory) do Claude | **Importação oficial**: prompt de exportação no ChatGPT, colar no Claude |
| **Instruções personalizadas** | **Instructions** em Settings → Your Claude ([instruções personalizadas](/docs/claude-app/custom-instructions)) | **Copiar e colar**: cerca de 2 minutos |
| **Projects** (arquivos + instruções) | [Projects](/docs/claude-app/projects) do Claude (conhecimento + instruções do projeto) | **Refazer**: reenviar os arquivos, colar as instruções |
| **Custom GPTs** | Um **Project** do Claude (para uma persona com arquivos de referência) ou uma **Skill** (para um procedimento repetível) | **Refazer**: colar as instruções do GPT, reenviar seus arquivos de conhecimento |
| **GPT Actions** (chamadas a APIs externas) | [Conectores](/docs/claude-app/connectors) (MCP) | **Refazer**: encontrar ou configurar um conector para o mesmo serviço |
| **Canvas** | [Artifacts](/docs/claude-app/artifacts) | Nada a transferir: é a mesma ideia |
| **Histórico completo de chats** | Não é importado | **Fica para trás**: exporte como backup e guarde |

Ou seja, a importação cobre a primeira linha, e só ela. Todo o resto é com você, e é principalmente copiar e colar.

```mermaid
flowchart LR
  A[ChatGPT] --> B[Memory]
  A --> C[Custom instructions]
  A --> D[Projects and Custom GPTs]
  A --> E[Chat history]
  B -->|official import| F[Claude memory]
  C -->|copy-paste| G[Instructions in Settings]
  D -->|rebuild| H[Claude Projects or Skills]
  E -->|data export| I[Local backup only]
```

## Passo 0: faça backup do ChatGPT antes de mexer em qualquer coisa

Faça isso primeiro, mesmo que ache que nunca vai olhar. Seus chats antigos são o único item que nenhuma importação leva, e não dá para recuperá-los depois de excluir a conta.

<Steps items={[
  {title: "Solicite a exportação", body: "Na web: menu do perfil → Settings → Data controls → em Export data, selecione Export e depois Confirm export. Os apps de iOS e Android têm a mesma opção em Data controls."},
  {title: "Aguarde o e-mail (pode levar dias)", body: "A OpenAI diz que as exportações podem levar até 7 dias para chegar, e o link de download expira 24 horas depois de recebido. Baixe assim que chegar, com a sessão iniciada na mesma conta."},
  {title: "Confira se o ZIP abre", body: "Suas conversas ficam em JSON dentro do ZIP, e exportações maiores as dividem em vários arquivos numerados. Se o ZIP não extrair, a OpenAI sugere solicitar os dados pelo seu Privacy Portal."},
  {title: "Mantenha privado", body: "A exportação contém tudo o que você já digitou no ChatGPT. Guarde-a como um arquivo de senhas, não em uma pasta compartilhada."},
]} />

<VerifyNote lastVerified="2026-12-23" source="https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data">
Central de ajuda da OpenAI: a exportação por conta própria está disponível no ChatGPT Free, Go, Plus, Pro e em workspaces Edu elegíveis, mas **não** em workspaces ChatGPT Business, Enterprise ou ChatGPT for Healthcare, onde você pede ao proprietário do workspace. Uma exportação não restaura chats que você já excluiu.
</VerifyNote>

:::tip[Seu histórico ainda é útil no Claude, de forma seletiva]
Não existe um botão "importar todos os meus chats" no Claude. Mas um punhado de conversas antigas pode valer muito: o longo thread em que você definiu seus preços, ou o das suas regras de edição. Copie-as para um arquivo de texto e adicione ao conhecimento do Project do Claude relevante. Não envie a exportação inteira. Uma pilha gigante de chats antigos dá ao Claude muito ruído e pouquíssimo sinal.
:::

## Passo 1: importe sua memória (5 minutos)

O Claude tem um fluxo embutido para isso. Você não precisa escrever o prompt de exportação: o Claude fornece um que pede ao outro assistente para listar tudo o que ele guardou sobre você em um único bloco de código.

<Steps items={[
  {title: "Abra o fluxo de importação no Claude", body: "Settings → Your Claude (ou Settings → Memory no layout antigo) → Import. Ele mostra o prompt de exportação recomendado pela Anthropic e uma caixa de texto."},
  {title: "Execute esse prompt no ChatGPT", body: "Cole em um novo chat do ChatGPT. Leia o resultado antes de copiar: é a hora de apagar o que for sensível ou desatualizado, como um emprego antigo ou seu endereço residencial."},
  {title: "Cole o resultado de volta no Claude", body: "Cole na caixa de texto e selecione Add to memory. O Claude extrai as informações principais e as salva como entradas de memória individuais que você pode revisar no painel de memória."},
  {title: "Confira o que ele realmente manteve", body: "Selecione See what Claude learned about you, ou pergunte em um novo chat: \"I updated my memory. What did you learn about me?\" Compare a resposta com o que você colou."},
]} />

O que esperar da conferência:

- **Detalhes de trabalho ficam; curiosidades pessoais talvez não.** A Anthropic diz que a memória do Claude se concentra em assuntos de trabalho, então o Claude pode descartar detalhes pessoais sem relação com o trabalho. É proposital, não um bug.
- **Faltou algo importante?** Adicione à mão: em Settings → Your Claude, selecione Open ao lado da memória do Claude e use a caixa "Tell Claude what to change", ou simplesmente peça ao Claude no chat.
- **As importações também podem falhar.** O recurso é rotulado como experimental. Se uma correção vinda do ChatGPT for importante ("nunca arredonde números em resumos financeiros"), não confie que a memória a leve. Coloque-a nas suas instruções (Passo 2), onde vale para todo chat.

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
O mesmo artigo de ajuda cobre a direção inversa. Você pode pedir ao Claude para escrever literalmente as memórias que ele tem sobre você ou, na web e no Claude Desktop, baixá-las como um .zip de arquivos Markdown em Settings → Your Claude → Export memory. Nos planos Team e Enterprise, a opção só aparece se a organização permitir que os membros exportem os próprios dados. Então você não fica preso: a mudança funciona nos dois sentidos.
</VerifyNote>

## Passo 2: mova suas instruções personalizadas (2 minutos)

As instruções personalizadas do ChatGPT correspondem às **Instructions** do Claude, válidas para toda a conta: Settings → Your Claude → Instructions (chamadas de "Instructions for Claude" no layout antigo). A Anthropic diz que tudo o que você colocar ali vale para todas as suas conversas com o Claude.

Não cole às cegas. Instruções escritas para o ChatGPT costumam incluir contornos para manias do ChatGPT de que você talvez não precise mais, e cada regra desnecessária dificulta o cumprimento das outras. Peça ao Claude uma limpeza primeiro:

<PromptCard title="Clean up ChatGPT custom instructions for Claude">{`Below are the custom instructions I used in ChatGPT. I'm moving them into
Claude's account-wide Instructions.

1. Keep everything about who I am, what I work on, and how I want answers
   formatted.
2. Flag any rule that looks like a workaround for one specific assistant's
   quirks, and ask me whether I still want it.
3. Merge duplicates and resolve contradictions (ask me if unsure).
4. Return the final version as plain text, under 200 words.

<chatgpt_instructions>
[paste your ChatGPT custom instructions here]
</chatgpt_instructions>`}</PromptCard>

As tags `<chatgpt_instructions>` não têm nada de mágico. Elas só marcam com clareza onde começa e termina o texto colado, um hábito que funciona bem com o Claude ([tags XML](/docs/prompting/xml-tags)).

## Passo 3: refaça Projects e Custom GPTs (10 minutos cada)

### Um Project do ChatGPT → um Project do Claude

São quase a mesma coisa: um espaço de trabalho com seus próprios arquivos, instruções e chats. Crie um Project do Claude, envie os mesmos arquivos para o conhecimento dele e cole as instruções do Project em **Set project instructions**. Uma diferença a conhecer: a Anthropic observa que o contexto **não é compartilhado entre chats** em um Project do Claude, a menos que esteja no conhecimento do projeto, então tudo o que um chat descobre e o próximo precisa deve ir para um arquivo de conhecimento.

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/9517075-what-are-projects">
Os Projects estão disponíveis em todos os planos, inclusive no Free, onde você pode criar até cinco. Uma versão redesenhada (uma conversa que divide o trabalho em threads paralelas na nuvem) está sendo liberada em beta nos planos Pro, Max e Ultra, com os proprietários de Team e Enterprise controlando se ela fica ativada. Os passos desta página descrevem os Projects clássicos. Veja [Projects](/docs/claude-app/projects) para as duas versões.
</VerifyNote>

### Um Custom GPT → um Project ou uma Skill

Um Custom GPT reúne três coisas: instruções, arquivos de conhecimento e, às vezes, Actions. No Claude elas se dividem conforme *a finalidade* do GPT:

- **Uma persona com material de referência** ("nosso editor de voz de marca que conhece nosso guia de estilo") → um **Project**. As instruções do GPT viram instruções do projeto; seus arquivos de conhecimento viram o conhecimento do projeto.
- **Um procedimento repetível** ("transformar notas de reunião no nosso formato padrão de resumo") → uma **Skill**. A Anthropic descreve as skills como pastas de instruções, scripts e recursos que o Claude carrega quando são relevantes para a tarefa. Você não abre um chat especial para uma: o Claude a aciona automaticamente. Veja [Skills e plugins](/docs/power-user/skills-and-plugins).
- **Actions que chamam uma API externa** → um [conector](/docs/claude-app/connectors). Não existe conversão automática. Se existir um conector para o mesmo serviço, use-o. Caso contrário, é uma tarefa de desenvolvedor ([MCP](/docs/api/mcp)).

Se você mesmo criou o GPT, as instruções dele estão na aba Configure do editor de GPT. Copie-as antes de cancelar a assinatura. (A OpenAI está aposentando os Custom GPTs em favor de plugins de qualquer forma, veja [ChatGPT para usuários do Claude](/docs/models/chatgpt-for-claude-users).)

<PromptCard title="Convert a Custom GPT's instructions into Claude project instructions">{`Here are the instructions from a Custom GPT I built in ChatGPT. Rewrite them
as Claude project instructions:

- Keep the role, the audience, the output format and every hard rule.
- Remove references to GPT-specific features (Actions, the GPT store,
  "conversation starters").
- If the instructions assume files I uploaded, list which files I should
  add to the project knowledge.
- If this is really a repeatable step-by-step procedure rather than a
  persona, tell me it would work better as a Skill, and why.

<gpt_instructions>
[paste the GPT's instructions here]
</gpt_instructions>`}</PromptCard>

## Passo 4: os hábitos que mudam

Suas habilidades de prompting se transferem quase todas: contexto claro, exemplos e um formato de saída declarado funcionam em qualquer modelo. O [guia de portabilidade](/docs/models/porting-prompts-across-models) cobre os detalhes. Algumas coisas parecem diferentes na primeira semana:

- **Escolha o modelo pela tarefa, não pelo nome.** O app do Claude tem seu próprio seletor de modelos, e a linha muda. Consulte [Qual Claude devo usar?](/docs/start-here/which-claude) e [modelos e preços](/docs/whats-new/models-and-pricing) em vez de associar "o modelo que eu usava no ChatGPT" a um nome do Claude.
- **Dê o documento inteiro.** Se você dividia arquivos longos para o ChatGPT, tente colar ou enviar tudo primeiro. Veja [contexto longo](/docs/prompting/long-context) para saber como estruturá-lo.
- **Peça o artifact.** Onde você abriria o Canvas, peça ao Claude um documento, uma página ou um pequeno app, e ele abre como um [artifact](/docs/claude-app/artifacts) que você pode iterar.
- **Os limites de uso funcionam de outro jeito.** Os planos do Claude medem o uso à sua maneira, então uma rotina pesada no ChatGPT pode atingir limites em pontos diferentes. Veja [planos e cobrança](/docs/claude-app/plans-and-billing).

## Seu checklist de migração de uma hora

<Steps items={[
  {title: "Minuto 0: solicite a exportação de dados do ChatGPT", body: "Ela pode levar dias para chegar, então comece por ela e continue trabalhando."},
  {title: "Minuto 5: importe a memória", body: "Settings → Your Claude → Import, execute o prompt no ChatGPT, revise e oculte o que for sensível, cole de volta e depois pergunte ao Claude o que ele aprendeu."},
  {title: "Minuto 15: mova as instruções personalizadas", body: "Limpe-as com o prompt acima e cole em Instructions."},
  {title: "Minuto 20: refaça seus dois ou três Projects ou GPTs mais usados", body: "Não todos. Refaça os que você abriu na semana passada. O resto pode esperar até você realmente sentir falta."},
  {title: "Semana 1: use os dois lado a lado", body: "Mantenha o ChatGPT por uma semana. Toda vez que o Claude errar algo que o ChatGPT acertava, encontre a instrução, o arquivo ou a memória que faltou e adicione."},
  {title: "Quando a exportação chegar: baixe em até 24 horas", body: "Confira se ela abre e guarde em privado. Só então cancele ou exclua qualquer coisa do lado do ChatGPT."},
]} />

<Quiz questions={[
  {q: "Qual item do ChatGPT o fluxo oficial de importação do Claude traz?", options: ["Seu histórico completo de chats", "Sua memória: o que o assistente aprendeu sobre você", "Seus Custom GPTs", "Seus Projects e seus arquivos"], answer: 1, explain: "A importação embutida cobre apenas a memória. Instruções, Projects e Custom GPTs são refeitos copiando e colando, e o histórico de chats fica na sua exportação de dados do ChatGPT."},
  {q: "Você importa sua memória e o Claude não menciona seu hobby de restaurar bicicletas antigas. Qual é o motivo provável?", options: ["A importação falhou e precisa ser repetida", "A memória do Claude se concentra em assuntos de trabalho, então pode não manter detalhes pessoais sem relação", "Planos gratuitos não podem importar memória", "A memória só é atualizada após 30 dias"], answer: 1, explain: "A Anthropic diz que a memória do Claude foi projetada para focar em assuntos de trabalho e pode não reter detalhes pessoais importados que não tenham relação com o trabalho. Adicione à mão se for importante."},
  {q: "Um Custom GPT transforma notas de reunião no formato padrão de resumo da sua equipe. Qual é seu melhor equivalente no Claude?", options: ["Uma entrada de memória", "Uma Skill, porque é um procedimento repetível", "Um estilo", "Um conector"], answer: 1, explain: "Um procedimento repetível passo a passo combina com uma Skill, que o Claude carrega quando a tarefa pede. Uma persona com arquivos de referência combina melhor com um Project."},
]} />

<Callout type="takeaways" items={[
  "Comece pela exportação de dados do ChatGPT. É a única cópia do seu histórico de chats, pode levar dias para chegar e o link expira após 24 horas.",
  "A memória passa pela importação oficial. Revise e oculte o que for sensível na exportação antes de colar e depois pergunte ao Claude o que ele aprendeu.",
  "Instruções personalizadas, Projects e Custom GPTs passam por copiar e colar mais um prompt de limpeza. Refaça só os que você realmente usa.",
  "Tudo o que precisa valer sempre vai em Instructions ou nas instruções do projeto, não na memória importada, que é experimental.",
]} />

## Fontes

- [Import and export your memory from Claude — Claude Help Center](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude): planos, os passos de importação, a ressalva do foco em trabalho e a exportação de memória.
- [Use Claude's personalization features — Claude Help Center](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features): Instructions da conta versus instruções de projeto e skills.
- [What are projects? — Claude Help Center](https://support.claude.com/en/articles/9517075-what-are-projects): Projects em todos os planos, conhecimento do projeto e o redesenho em beta.
- [What are skills? — Claude Help Center](https://support.claude.com/en/articles/12512176-what-are-skills): o que é uma skill e como o Claude a carrega.
- [Exporting your ChatGPT history and data — OpenAI Help Center](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data): passos de exportação, os prazos de 7 dias e 24 horas e quais planos podem exportar.

## Próximos passos

- **Faça a mudança pegar** → [Instruções personalizadas](/docs/claude-app/custom-instructions) · [Projects](/docs/claude-app/projects) · [Memória entre chats](/docs/claude-app/memory)
- **Leve seus prompts também** → [Portando prompts entre modelos](/docs/models/porting-prompts-across-models)
- **Ainda usa os dois?** → [ChatGPT para usuários do Claude](/docs/models/chatgpt-for-claude-users), o mesmo mapa lido na outra direção

# Solução de problemas do Claude Code

> Source: https://derob98.github.io/ailmanac/pt-BR/docs/claude-code/troubleshooting · AILmanac (CC BY 4.0) · last verified 2026-12-21

Do sintoma à solução: travamentos, memória alta, busca quebrada, thrashing da compactação e terminais ilegíveis.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={["Levar qualquer problema do Claude Code à sua solução em um passo, usando uma tabela de sintomas", "Executar os dois comandos de diagnóstico que resolvem a maioria dos problemas de configuração antes de depurar à mão", "Isolar se a causa real é um plugin, um servidor MCP ou um hook", "Corrigir as quatro falhas clássicas em execução: memória alta, travamentos, thrashing da compactação e busca que não encontra nada", "Reunir as evidências certas antes de abrir um relatório de bug"]} />

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
Os comandos, flags e variáveis de ambiente desta página foram verificados com a documentação oficial de solução de problemas do Claude Code. Os diagnósticos mudam entre versões — confirme lá antes de confiar em um flag exato.
</VerifyNote>

## A ideia central

Quase todo problema do Claude Code é de um de dois tipos, e as soluções são completamente diferentes:

- **Sua configuração está errada** — um plugin, um servidor MCP, um hook, um arquivo de configurações, um binário ausente. A solução é de *configuração*.
- **A sessão está sob pressão** — a janela de contexto está cheia, um arquivo enorme estourou a memória, o terminal não consegue renderizar. A solução é de *higiene*.

Adivinhar qual dos dois você tem é onde as pessoas perdem uma tarde. A tabela abaixo dispensa o palpite.

:::tip[Outro tipo de "estranho"?]
Esta página trata da **ferramenta** se comportando mal: não inicia, trava, a busca não encontra nada. Se quem está se comportando mal é o **modelo** — inventou um fato, esqueceu uma instrução, recusou algo razoável —, é outra página: [Por que o Claude fez isso?](/docs/contribute/troubleshooting)
:::

## Comece aqui: sintoma → para onde ir

Encontre o seu sintoma. Não leia o resto da página.

| Sintoma | Para onde ir |
|---|---|
| `command not found`, falha na instalação, `EACCES`, erros de PATH ou TLS | [Oficial: instalação e login](https://code.claude.com/docs/en/troubleshoot-install) |
| Loops de login, erros de OAuth, `403 Forbidden`, "organization disabled" | [Oficial: login e autenticação](https://code.claude.com/docs/en/troubleshoot-install#login-and-authentication) |
| Configurações que não se aplicam, hooks que não disparam, servidores MCP que não carregam | [Isole sua configuração](#isole-sua-configuração) abaixo |
| `API Error: 5xx`, `529 Overloaded`, `429`, erros de validação | [Erros e limites de taxa](/docs/api/errors-and-rate-limits) |
| `model not found` / "you may not have access to it" | [Modelos atuais e preços](/docs/whats-new/models-and-pricing) |
| VS Code ou JetBrains não detecta o Claude | [Integrações com IDEs](/docs/claude-code/ide-integrations) |
| CPU ou memória altas | [Memória e CPU](#memória-e-cpu) abaixo |
| Travamentos, congelamentos, sem resposta | [Travamentos e congelamentos](#travamentos-e-congelamentos) abaixo |
| `Autocompact is thrashing` | [Thrashing da compactação](#thrashing-da-compactação) abaixo |
| Busca, `@file`, agentes ou skills não encontram arquivos | [A busca não encontra nada](#a-busca-não-encontra-nada) abaixo |
| Quadrados, borrões ou glifos errados em um terminal de IDE | [Texto ilegível no terminal](#texto-ilegível-no-terminal) abaixo |

## Os dois comandos para executar primeiro

Antes de depurar à mão, execute a verificação integrada. Ela diagnostica sua instalação, configurações, extensões e uso do contexto — e propõe correções que pode aplicar após a sua confirmação.

<Steps items={[{title: "Execute a verificação de dentro de uma sessão", body: "/doctor (o alias é /checkup) inspeciona sua instalação, configurações, extensões e uso do contexto, e depois se oferece para aplicar as correções possíveis. Só isso resolve a maioria das reclamações de configuração."}, {title: "Se o Claude Code nem inicia, execute pelo shell", body: "claude doctor faz a mesma verificação de fora de uma sessão, de modo que uma configuração quebrada não consiga bloquear a ferramenta que a diagnosticaria."}, {title: "Se o problema cheira a ferramenta ou conector, verifique o MCP separadamente", body: "/mcp mostra o status em tempo real de cada servidor MCP configurado — a forma mais rápida de ver se um servidor falhou ao carregar em vez de se comportar mal."}]} />

<PromptCard title="Diagnosticar uma configuração quebrada">{`# inside a session
/doctor

# if the session won't start at all
claude doctor

# check MCP server status
/mcp`}</PromptCard>

## Isole sua configuração

Se as configurações não se aplicam, os hooks não disparam ou algo simplesmente está *estranho*, a pergunta nunca é "o que está quebrado", mas **qual das suas personalizações está quebrada**. Responda removendo todas de uma vez.

`--safe-mode` inicia o Claude Code com todas as personalizações desativadas: sem plugins, sem servidores MCP, sem hooks.

<PromptCard title="Testar com uma configuração limpa">{`claude --safe-mode`}</PromptCard>

Isso dá um resultado binário claro:

```mermaid
flowchart TD
  A[Problem appears in normal mode] --> B{Still there in --safe-mode?}
  B -->|Yes| C[Not your config.<br/>It's Claude Code, the model, or your environment]
  B -->|No| D[One of your customizations causes it.<br/>Re-enable them one at a time]
  D --> E[Plugin? MCP server? Hook?]
```

Depois de saber que é uma personalização, faça bisseção: reative-as em grupos até o problema voltar. Os suspeitos, em ordem aproximada de frequência, são os [servidores MCP](/docs/claude-code/mcp), os [hooks](/docs/claude-code/hooks), os [plugins](/docs/claude-code/plugins-marketplaces) e as [configurações](/docs/claude-code/settings).

<Callout type="tip" items={["--safe-mode também é o primeiro passo certo para lentidão misteriosa, não só para quebras evidentes. Um servidor MCP tagarela é uma causa muito comum de ambas."]} />

## Memória e CPU

O Claude Code funciona na maioria dos ambientes, mas pode consumir recursos reais em bases de código grandes. Siga estes passos em ordem — estão ordenados do mais barato ao mais caro.

<Steps items={[{title: "Compacte regularmente", body: "Execute /compact para reduzir o contexto. Uma janela de contexto inchada é a causa mais comum de uma sessão pesada. Veja /docs/claude-code/context-management."}, {title: "Reinicie entre tarefas grandes", body: "Feche e reinicie o Claude Code ao mudar para um trabalho sem relação, em vez de deixar um único processo acumular o estado de uma tarde inteira."}, {title: "Oculte diretórios de build grandes", body: "Adicione saída de build, caches e dependências vendorizadas ao .gitignore para que nunca entrem em uma busca ou leitura."}, {title: "Descarte suas personalizações", body: "Reinicie com claude --safe-mode. Se o uso cair, um plugin, servidor MCP ou hook é a origem — faça bisseção a partir daí."}, {title: "Se a memória continuar alta, capture evidências", body: "Execute /heapdump para gravar um snapshot do heap do JavaScript mais um detalhamento de memória em ~/Desktop (ou no seu diretório pessoal no Linux sem pasta Desktop). Ele fica oculto no menu de comandos, então digite o nome completo."}]} />

Se o heap de uma sessão passar de 2,5 GB, o Claude Code mostra um aviso crítico de uso de memória. A solução é reiniciar e executar `claude --continue`, que retoma a conversa em um processo novo; fora da renderização em tela cheia, `/compact` também libera memória. O aviso some quando o uso volta a ficar abaixo de 2,5 GB.

O detalhamento do `/heapdump` informa o tamanho do conjunto residente, o heap de JS, os buffers de arrays e a memória nativa não contabilizada. Essa divisão é a parte útil: ela diz se o crescimento está em objetos JavaScript ou mais embaixo, no código nativo. Para inspecionar o que está mantendo a memória ocupada, abra o arquivo `.heapsnapshot` no Chrome DevTools, em **Memory → Load**.

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
`/heapdump` grava `<session-id>.heapsnapshot` e `<session-id>-diagnostics.json` em `~/Desktop`, recorrendo ao diretório pessoal em sistemas Linux sem pasta Desktop. Ao relatar um problema de memória, anexe **somente** o arquivo `-diagnostics.json`: o `.heapsnapshot` contém todas as strings do processo, incluindo sua conversa inteira e credenciais, então nunca o publique em uma issue pública.
</VerifyNote>

## Travamentos e congelamentos

Se o Claude Code parar de responder:

<Steps items={[{title: "Cancele a operação atual", body: "Pressione Ctrl+C. Isso interrompe o que estiver em execução sem encerrar a sessão."}, {title: "Se ainda não responder, encerre o terminal", body: "Feche o terminal e reinicie. Parece destrutivo, mas não é."}, {title: "Retome de onde parou", body: "Execute claude --resume no MESMO diretório. Reiniciar não perde sua conversa — a transcrição sobrevive ao processo."}]} />

<Callout type="tip" items={["O medo de perder uma conversa longa é o motivo pelo qual as pessoas esperam um travamento passar em vez de encerrar. Não faça isso — claude --resume no mesmo diretório traz a sessão de volta."]} />

## Thrashing da compactação

Esse erro parece alarmante e na verdade é uma *proteção*:

```
Autocompact is thrashing: the context refilled to the limit...
```

Significa que a compactação automática **teve sucesso** — e então um arquivo ou a saída de uma ferramenta voltou a encher imediatamente toda a janela de contexto, várias vezes seguidas. O Claude Code para de tentar de novo em vez de queimar chamadas de API em um laço que não avança.

A causa é quase sempre uma única coisa superdimensionada sendo lida inteira. Escolha a solução que corresponde à sua situação:

| Situação | Solução |
|---|---|
| Um único arquivo enorme é o problema | Peça ao Claude para ler um intervalo de linhas ou uma só função em vez do arquivo inteiro |
| O contexto tem uma saída grande de que você não precisa mais | `/compact` com um foco que a descarte |
| A leitura grande é realmente necessária | Mova-a para um [subagente](/docs/claude-code/subagents) para que gaste uma janela de contexto separada |
| `/autocompact` mostra `auto (400k tokens)` em um modelo de contexto 1M | Execute `/autocompact 1M` para ampliar a janela de autocompactação e reenvie seu prompt |
| A conversa anterior não importa mais | `/clear` |

<PromptCard title="Compactar com um foco que descarta o excesso">{`/compact keep only the plan and the diff`}</PromptCard>

A opção do subagente é a que as pessoas esquecem, e muitas vezes é a melhor: um subagente lê o arquivo gigante no *seu* contexto e devolve ao seu apenas a conclusão. Veja [Gerenciamento de contexto](/docs/claude-code/context-management) e [Subagentes](/docs/claude-code/subagents).

## A busca não encontra nada

Se a ferramenta de busca, as menções `@file`, os agentes personalizados ou as skills personalizadas não encontram arquivos que você sabe que existem, provavelmente o binário `ripgrep` incluído não consegue rodar no seu sistema. A solução é instalar o `ripgrep` da sua plataforma e dizer ao Claude Code para usá-lo.

<Steps items={[{title: "Instale o ripgrep para a sua plataforma", body: "macOS: brew install ripgrep — Ubuntu/Debian: sudo apt install ripgrep — Alpine: apk add ripgrep — Arch: pacman -S ripgrep — Windows: winget install BurntSushi.ripgrep.MSVC"}, {title: "Diga ao Claude Code para parar de usar o binário incluído", body: "Defina USE_BUILTIN_RIPGREP=0 no seu ambiente. Sem esse passo, instalar o ripgrep não muda nada."}, {title: "Verifique", body: "Repita a busca ou a menção @file que estava falhando. Execute /doctor se continuar vazia."}]} />

<PromptCard title="Corrigir a busca no macOS">{`brew install ripgrep
export USE_BUILTIN_RIPGREP=0`}</PromptCard>

### A exceção do WSL

No WSL, resultados de busca incompletos geralmente **não** são um binário quebrado. Ler através da fronteira entre os sistemas de arquivos do Windows e do Linux acarreta uma penalidade de desempenho do disco, então a busca retorna menos correspondências do que o esperado. A busca continua funcionando — só rende menos.

<Callout type="warning" items={["No WSL, claude doctor informa que a busca está OK mesmo quando os resultados estão incompletos. Uma verificação toda verde não descarta isso — e é exatamente isso que o torna difícil de diagnosticar."]} />

Três saídas, a melhor primeiro: mover o projeto para o sistema de arquivos do Linux (`/home/`) em vez de `/mnt/c/`; executar o Claude Code nativamente no Windows em vez de via WSL; ou restringir suas buscas para que menos arquivos sejam varridos — "Procure a lógica de validação de JWT no pacote auth-service" é melhor do que "encontre o código de autenticação".

## Texto ilegível no terminal

Caracteres que aparecem como quadrados, borrões ou glifos errados no terminal integrado do VS Code, Cursor ou Devin Desktop são um problema do **renderizador de GPU**, não de fonte nem de codificação.

<PromptCard title="Corrigir glifos ilegíveis em um terminal de IDE">{`/terminal-setup`}</PromptCard>

Isso define `terminal.integrated.gpuAcceleration` como `"off"`. Você pode defini-lo manualmente nas configurações do editor e recarregar a janela — mesmo resultado.

## Tabelas grandes são cortadas

Uma tabela Markdown com mais de 200 linhas é exibida com as primeiras 200 seguidas de uma linha `… N more rows not shown`. Isso é **apenas um limite de exibição** — a tabela completa continua na conversa, e `/copy` copia todas as linhas. Para uma tabela grande demais para ler em um terminal, peça ao Claude que a grave em um arquivo.

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
O limite de exibição de 200 linhas chegou no Claude Code v2.1.208. Antes disso, todas as linhas eram renderizadas, então retomar uma sessão com uma tabela muito grande podia travar durante a nova renderização.
</VerifyNote>

## Como fazer um bom relatório de bug

Se nada aqui se encaixa, relate — mas traga evidências. Um relatório que diz "está lento" não vai a lugar nenhum; um com um detalhamento do `/heapdump` e um resultado do `--safe-mode` é corrigido.

<Steps items={[{title: "Execute /doctor e /mcp", body: "Registre o que a verificação diz e quais servidores MCP estão realmente carregados. Metade dos bugs relatados é respondida aqui."}, {title: "Registre se --safe-mode muda alguma coisa", body: "Esse único fato diz a quem mantém o projeto se deve olhar o Claude Code ou as suas personalizações. É a linha mais valiosa do seu relatório."}, {title: "Anexe artefatos em problemas de recursos", body: "Em problemas de memória, anexe apenas o arquivo -diagnostics.json gravado pelo /heapdump. Mantenha o .heapsnapshot privado: ele contém sua conversa inteira e quaisquer credenciais em memória."}, {title: "Envie", body: "Use /feedback dentro do Claude Code para relatar diretamente à Anthropic, ou confira antes github.com/anthropics/claude-code por um problema conhecido."}]} />

<Callout type="takeaways" items={["Execute /doctor (alias /checkup) primeiro — como claude doctor pelo shell se a sessão não iniciar. Ele diagnostica instalação, configurações, extensões e uso do contexto, e pode aplicar correções.", "claude --safe-mode desativa todas as personalizações de uma vez. Se o problema sobrevive a ele ou não é o fato mais informativo que você pode reunir.", "Memória alta: /compact, reiniciar entre tarefas, diretórios de build no .gitignore, depois --safe-mode e depois /heapdump como evidência.", "Um travamento não é uma conversa perdida — Ctrl+C, depois reinicie o terminal, depois claude --resume no mesmo diretório.", "O thrashing do autocompact significa que uma única leitura superdimensionada volta a encher a janela. Leia em partes, use /compact com um foco ou delegue a leitura a um subagente.", "Se a busca não encontra nada, geralmente o ripgrep incluído não consegue rodar: instale o ripgrep da sua plataforma E defina USE_BUILTIN_RIPGREP=0. No WSL é, em vez disso, uma penalidade da fronteira entre sistemas de arquivos — e o claude doctor ainda informa que a busca está OK."]} />

<Quiz title="Teste-se" questions={[{q: "Os hooks não disparam e as configurações parecem ignoradas. Qual é a coisa mais informativa a tentar?", options: ["Reinstalar o Claude Code", "Executar claude --safe-mode e ver se o problema sobrevive", "Apagar seu CLAUDE.md"], answer: 1, explain: "--safe-mode desativa todas as personalizações de uma vez. Se o problema some, um dos seus plugins, servidores MCP ou hooks o causa e você pode fazer bisseção. Se sobrevive, sua configuração não é a causa — o que é igualmente útil saber."}, {q: "O Claude Code trava no meio de uma tarefa e Ctrl+C não ajuda. Você fecha o terminal. O que acontece com sua conversa?", options: ["Ela se perde — por isso é melhor esperar os travamentos passarem", "Ela sobrevive — execute claude --resume no mesmo diretório", "Só é salva se você executou /compact antes"], answer: 1, explain: "Reiniciar não perde sua conversa. Execute claude --resume no MESMO diretório para retomar a sessão. O medo de perder a transcrição é exatamente o motivo pelo qual as pessoas esperam travamentos desnecessariamente."}, {q: "Você vê 'Autocompact is thrashing: the context refilled to the limit...'. O que realmente aconteceu?", options: ["A compactação falhou e o contexto está corrompido", "A compactação teve sucesso, mas um arquivo ou a saída de uma ferramenta voltou a encher a janela imediatamente várias vezes seguidas", "Seu plano ficou sem tokens"], answer: 1, explain: "A compactação teve sucesso — depois algo superdimensionado encheu o contexto repetidamente. O Claude Code para de tentar de novo para não queimar chamadas de API em um laço que não avança. Corrija a leitura superdimensionada: leia em partes, use /compact com um foco ou mova-a para um subagente."}, {q: "Você instalou o ripgrep com brew porque as menções @file não encontravam nada, mas a busca continua quebrada. O que você deixou passar?", options: ["Você precisa reiniciar a máquina", "Você também deve definir USE_BUILTIN_RIPGREP=0 para que o Claude Code use o seu binário em vez do incluído", "O brew instala a versão errada — use apt"], answer: 1, explain: "Instalar o ripgrep sozinho não muda nada. Você precisa definir USE_BUILTIN_RIPGREP=0 no seu ambiente para dizer ao Claude Code que use o binário da sua plataforma em vez do incluído, que não conseguia rodar."}, {q: "No WSL, a busca retorna menos correspondências do que o esperado, mas claude doctor informa que a busca está OK. O que está acontecendo?", options: ["O doctor está mentindo — o binário do ripgrep está quebrado", "Ler através da fronteira entre os sistemas de arquivos do Windows e do Linux acarreta uma penalidade de disco, então a busca rende menos embora funcione", "Seu projeto é grande demais para indexar"], answer: 1, explain: "No WSL, as penalidades de leitura entre sistemas de arquivos fazem a busca retornar menos resultados do que em um sistema de arquivos nativo. Ela continua funcionando, por isso o doctor informa que está OK — e é isso que a torna difícil de perceber. Mova o projeto para /home/, execute nativamente no Windows ou faça buscas mais restritas."}]} />

## Próximos passos

- [A CLI claude: flags que mudam os resultados](/docs/claude-code/cli-flags) — como `--safe-mode`, `--bare` e `--restricted` diferem, e qual isola o quê
- [Por que o Claude fez isso?](/docs/contribute/troubleshooting) — solução de problemas do comportamento do *modelo* em vez da ferramenta
- [Gerenciamento de contexto](/docs/claude-code/context-management) — `/compact` versus `/clear`, e como manter as sessões enxutas
- [Erros e limites de taxa](/docs/api/errors-and-rate-limits) — `429`, `529` e estratégia de repetição na API
- [Custo de tokens do MCP](/docs/claude-code/mcp-token-cost) — quando um servidor conectado é, silenciosamente, o problema

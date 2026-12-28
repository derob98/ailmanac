# Acompanhamento de descontinuações e migrações

> Source: https://derob98.github.io/ailmanac/pt-BR/docs/whats-new/deprecations · AILmanac (CC BY 4.0) · last verified 2026-11-30

Modelos aposentados, flags renomeadas e mudanças incompatíveis, com notas de migração.

<LevelBadge level="intermediate" />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/about-claude/model-deprecations">
Os cronogramas de descontinuação e os detalhes de migração vêm da Anthropic e mudam — confirme sempre datas e substitutos na documentação oficial antes de migrar.
</VerifyNote>

Modelos são aposentados, parâmetros são renomeados, comportamentos mudam. Esta página acompanha as **mudanças incompatíveis** para que as atualizações não peguem você de surpresa. Se você desenvolve sobre a API, dê uma olhada de tempos em tempos.

## Por que isso importa

Um ID de modelo fixado vai, cedo ou tarde, ser **descontinuado (deprecated)** e depois **removido**. O código que o escreve direto quebra. Um pouco de higiene evita sustos às 2 da manhã.

## Regras de sobrevivência

- **Leia os IDs de modelo da configuração**, nunca espalhe literais pelo código — assim a migração vira uma mudança de uma linha.
- **Acompanhe os anúncios** de datas de descontinuação e substitutos recomendados.
- **Rode de novo suas [avaliações](/docs/foundations/evals)** ao trocar de modelo — o comportamento pode mudar mesmo num modelo "mais novo e melhor".
- **Teste antes do prazo**, não depois da remoção.

## Tipos comuns de mudança

| Mudança | Exemplo | O que fazer |
|---|---|---|
| Modelo aposentado | Um ID de modelo antigo para de funcionar | Migrar para o sucessor recomendado; reavaliar |
| Parâmetro substituído | Um controle de raciocínio/orçamento trocado por `effort` | Atualizar as chamadas; ver [Thinking e Effort](/docs/api/thinking-and-effort) |
| Mudança de padrão | Um novo modelo/comportamento padrão | Fixar de forma intencional; verificar se os prompts ainda funcionam |
| Atualização de endpoint/SDK | Nova versão major do SDK | Ler o guia de migração; atualizar de forma deliberada |

## Acompanhamento atual

O cronograma oficial está na [página oficial de descontinuação de modelos](https://platform.claude.com/docs/en/about-claude/model-deprecations) — confirme as datas lá antes de migrar. A Anthropic avisa com pelo menos 60 dias de antecedência antes de aposentar um modelo lançado publicamente.

### Modelos descontinuados

Dois modelos Claude lançados publicamente têm data de aposentadoria no calendário (verificado em 30 de novembro de 2026):

| ID do modelo | Descontinuado | Aposentado em | Substituto recomendado pela Anthropic |
|---|---|---|---|
| `claude-sonnet-4-5-20250929` | 30 de setembro de 2026 | **30 de novembro de 2026** | `claude-sonnet-5-5` |
| `claude-opus-4-5-20251101` | 23 de novembro de 2026 | **22 de janeiro de 2027** | `claude-opus-5-5` |

Dois detalhes fáceis de passar batido:

- **Os nomes curtos também saem.** Os avisos da Anthropic dizem que cada aposentadoria inclui o ID sem data do mesmo modelo, então `claude-sonnet-4-5` e `claude-opus-4-5` não são uma saída.
- **A data do Sonnet 4.5 é o próprio 30 de novembro de 2026.** Quando esta página foi verificada nesse dia, a tabela de status ainda dizia *Deprecated*. Trate qualquer ID fixado que sobrar como quebrado, em vez de esperar o rótulo mudar. Essas datas valem para as plataformas operadas pela Anthropic; [plataformas operadas por parceiros definem as suas](https://platform.claude.com/docs/en/about-claude/model-deprecations#overview).

Nenhuma das duas migrações é uma simples troca de ID: os substitutos rejeitam várias coisas que os modelos 4.5 aceitavam. Siga os guias oficiais [Opus 4.5 → Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide#migrating-from-claude-opus-45) e [Sonnet 4.5 → Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide#migrating-from-sonnet-45).

Também descontinuado: o `claude-mythos-preview`, só por convite (descontinuado em 9 de junho de 2026, data de aposentadoria a anunciar) — migre para o modelo atual com verificação obrigatória, que desde 9 de novembro de 2026 é o `claude-mythos-5-2`. (`claude-mythos-5` e `claude-mythos-5-1` ainda estão Active, mas cada um tem seu próprio guia de migração apontando mais adiante na cadeia, então migrar duas vezes é trabalho perdido.)

### Recém-superados: Fable 5.1 e Mythos 5.1

**Em 9 de novembro de 2026 foram lançados `claude-fable-5-2` e `claude-mythos-5-2`**, e as duas páginas oficiais agora descrevem os antecessores de forma diferente. A [visão geral dos modelos](https://platform.claude.com/docs/en/models/overview) lista `claude-fable-5-1` em **"Legacy models (still available)"**; a [tabela de status](https://platform.claude.com/docs/en/about-claude/model-deprecations#model-status) ainda o lista como **Active**, sem descontinuação anunciada e com piso de aposentadoria não antes de 1º de setembro de 2027. As duas leituras são coerentes com o vocabulário da própria Anthropic — *Legacy* significa "não recebe mais atualizações e pode ser descontinuado no futuro", um degrau antes de *Deprecated* —, mas as páginas não dizem a mesma coisa, então cite a tabela de status quando uma data importar.

Caso incomum: não há argumento de custo para esperar. **O Fable 5.2 é mais barato que o Fable 5.1** (US$ 8/US$ 40 contra US$ 10/US$ 50), a primeira versão intermediária de um carro-chefe do Claude em que isso acontece. Também não é uma simples troca de ID: a verificação do prefixo dos blocos de thinking, que no Fable 5.1 só dava erro em contas criadas a partir de 31 de agosto de 2026, agora retorna **400 em todas as contas**. Um harness que edita o histórico da conversa pode rodar limpo hoje e falhar logo depois da troca. Veja [Claude Fable 5.2: o guia de campo da migração](/docs/models/fable-5-2-field-guide) para as quatro mudanças incompatíveis e a ordem de migração.

`claude-haiku-4-5-20251001` é o próximo ID a observar, e o único modelo ainda **Active** **depois** da sua data mínima possível de aposentadoria: esse piso era **15 de outubro de 2026**, e já passou. O Haiku 4.5 também está entre os **modelos legacy** da visão geral, com sucessor direto no `claude-haiku-5-5` (lançado em 7 de outubro de 2026). Em 30 de novembro de 2026, a tabela de status oficial ainda o lista como **Active**, sem descontinuação anunciada, então as duas leituras não se contradizem: no vocabulário de ciclo de vida da Anthropic, "legacy" significa *não recebe mais atualizações e pode ser descontinuado no futuro*, um degrau antes de "deprecated". Uma data "não antes de" que chega é um sinal para planejar, não uma queda — a Anthropic se compromete com pelo menos 60 dias de aviso, e essa contagem começa quando o aviso sai, não quando a data-piso passa. Os dois modelos 4.5 são os exemplos práticos: o piso do Sonnet 4.5 era 29 de setembro de 2026, o aviso saiu em 30 de setembro e a aposentadoria veio dois meses depois; o aviso do Opus 4.5 saiu em 23 de novembro, um dia *antes* do piso de 24 de novembro, com aposentadoria 60 dias após o aviso. Se você fixa esse ID, a migração agora merece ser agendada, não só observada — e não é uma simples troca de ID: veja [Claude Haiku 5.5: o precipício de preço dos 100K](/docs/models/haiku-5-5-the-100k-price-cliff) para as cinco mudanças que retornam 400 e as seis que retornam 200. Confirme na [tabela oficial de status dos modelos](https://platform.claude.com/docs/en/about-claude/model-deprecations#model-status) antes de migrar.

### Aposentados recentemente

- `claude-opus-4-1-20250805` (Opus 4.1) foi **aposentado em 5 de agosto de 2026** — migre para `claude-opus-4-8` (ou direto para `claude-opus-5`).
- `claude-opus-4-20250514` (Opus 4) e `claude-sonnet-4-20250514` (Sonnet 4) foram **aposentados em 15 de junho de 2026** — os substitutos indicados pela Anthropic agora são `claude-opus-4-8` e `claude-sonnet-5-5`, respectivamente. A coluna de substitutos na página oficial é atualizada a cada novo modelo, então releia-a em vez de confiar num substituto anotado meses atrás.

Chamadas a qualquer ID aposentado agora retornam um erro de API. Se o seu código ainda fixa um deles, é a primeira coisa a corrigir.

### Descontinuação de parâmetros

Os parâmetros de amostragem `temperature`, `top_p` e `top_k` estão de saída, e **agora existem duas regras diferentes, dependendo da versão da API que você envia.**

- **Com `anthropic-version: 2023-06-01`** (o que toda versão major de SDK lançada antes de 21 de outubro de 2026 envia): nos **modelos da geração Claude 4.7 em diante** — Opus 4.7, Opus 4.8, Opus 5, Opus 5.5, Sonnet 5, Sonnet 5.5, Haiku 5.5, Fable 5, Fable 5.1, Fable 5.2, Mythos 5, Mythos 5.1, Mythos 5.2 — **e no Claude Mythos Preview**, definir qualquer um deles com um valor **diferente do padrão** retorna **erro 400**. Valores padrão são aceitos, e modelos mais antigos ainda aceitam valores não padrão. Atente aos números de versão, não aos nomes: o **Haiku 5.5 rejeita** valores de amostragem não padrão, enquanto o mais antigo **Haiku 4.5 ainda os aceita**, assim como o Opus 4.6 e o Sonnet 4.6.
- **Com `anthropic-version: 2026-10-21`**: os três parâmetros foram **removidos**. Enviar um deles retorna **400 em todos os modelos, mesmo com o valor padrão do parâmetro**. As majors mais recentes dos SDKs e a CLI `ant` os retiraram dos tipos de requisição e das flags.

Nos dois casos a correção é a mesma: omita os três e guie o comportamento com [prompting](/docs/prompting/prompting-claude) e [Thinking e Effort](/docs/api/thinking-and-effort). O único caso sem substituto é uma temperatura *deliberadamente reduzida* num modelo mais antigo que ainda a respeita — as opções documentadas pela Anthropic são parar de enviar o parâmetro ou manter essa requisição em `2023-06-01`. O detalhamento completo de qual versão você usa e o que mais muda com ela: [API Version 2026-10-21](/docs/api/api-version-2026-10-21).

Confirme sempre seus IDs de modelo na tabela [Modelos e preços atuais](/docs/whats-new/models-and-pricing); se você usa um ID antigo, planeje uma migração.

## Próximos passos

- [Erros, limites de taxa e confiabilidade](/docs/api/errors-and-rate-limits)
- [Modelos e preços atuais](/docs/whats-new/models-and-pricing)
- [Avaliando a qualidade da IA (Evals)](/docs/foundations/evals)

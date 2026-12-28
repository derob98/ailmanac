# Reflect e Focus

> Source: https://derob98.github.io/ailmanac/pt-BR/docs/claude-app/reflect-and-focus · AILmanac (CC BY 4.0) · last verified 2026-12-20

O resumo mensal do Claude, os lembretes de pausa e os horários de silêncio — o que mostram, como dependem da memória e a troca de privacidade que vale entender.

<LevelBadge level="beginner" />

<VerifyNote lastVerified="2026-12-20" source="https://support.claude.com/en/articles/15672559-see-your-monthly-recap">
O resumo mensal está disponível para todos, mas os lembretes de pausa e os horários de silêncio ainda estão em beta, e o layout das Configurações está mudando. Os caminhos exatos, a disponibilidade por plano e o que o resumo mostra podem mudar — confira as Configurações e a central de ajuda para ver o comportamento atual.
</VerifyNote>

<Callout type="objectives" items={["Entender o que o Claude Reflect mostra no seu resumo mensal — e o que não mostra", "Ver por que ele depende de a memória estar ativada", "Configurar lembretes de pausa e horários de silêncio em Settings → Wellbeing", "Pesar a troca real de privacidade antes de ativá-lo", "Saber ler os insights de uso sem se deixar empurrar por eles"]} />

Em **9 de julho de 2026**, o Claude adicionou em beta dois recursos discretamente pessoais: o **Reflect** (um resumo mensal de como você usa o Claude) e os **lembretes de pausa e horários de silêncio**. O resumo passou a estar disponível para todos em **24 de novembro de 2026**, quando também chegou aos apps de iPhone e Android. Têm pouca superfície, mas vale entendê-los, porque se apoiam na sua **memória** e definem quanto do seu uso o Claude analisa.

## O que o Reflect mostra

O Reflect fica em **Settings → Wellbeing → Reflect** (selecione "View"); no layout antigo das Configurações é **Settings → Reflect**. Uma vez por mês ele mostra:

- os **assuntos em que você passou tempo**,
- seu **dia mais ativo e horário de pico**, e
- **observações sobre como você trabalha** com o Claude.

Está disponível nos planos **Free, Pro, Max e Ultra** — não em Team nem Enterprise — na **web, no Claude Desktop e nos apps de iOS e Android**. Está sendo liberado aos poucos, então nem toda conta o vê ainda.

Nem tudo conta: o trabalho que roda apenas no seu próprio computador, como as sessões locais do Claude Code, não é incluído, nem as conversas anônimas ou as que usaram uma integração de saúde.

<Callout type="warning">
O Reflect **exige que a [memória](/docs/claude-app/memory) esteja ativada.** Essa é a dependência principal: o resumo é gerado a partir do que o Claude retém sobre suas conversas. Sem memória, sem resumo — e ativar a memória para obtê-lo significa que o Claude também carrega fatos sobre você de um chat para outro. Decida primeiro sobre a troca da memória; o resumo vem depois dela.
</Callout>

## Lembretes de pausa e horários de silêncio

Separadamente, **Settings → Wellbeing** (**Settings → Time and focus** no layout antigo) permite configurar **lembretes de pausa opcionais** e **horários de silêncio** para gerenciar seus próprios padrões de trabalho. Estão **em beta em Free, Pro, Max e Ultra**. Você os define na web ou no Claude Desktop, e valem para web, Desktop e celular.

- Um **lembrete de pausa** avisa quando você atinge o tempo diário que escolheu; é possível parar, adiar ou dispensar.
- Os **horários de silêncio** cobrem os dias e os horários de início e fim que você escolher. Abrir o Claude nessa janela mostra um lembrete de que você reservou esse tempo, e você pode escolher "Continue".

Nenhum dos dois é um bloqueio rígido, e ambos são independentes dos limites de uso do seu plano. Desativar o resumo não os apaga.

<Steps items={[{title: "Ative a memória (se quiser o Reflect)", body: "O Reflect é gerado a partir da memória, então ative-a primeiro — ou dispense o Reflect e use só os lembretes de pausa e os horários de silêncio."}, {title: "Abra Settings → Wellbeing → Reflect", body: "Na web, no Claude Desktop ou nos apps de celular, abra seu resumo mensal (Settings → Reflect no layout antigo)."}, {title: "Leia seu primeiro resumo com senso crítico", body: "Trate os assuntos, o horário de pico e as «observações» como um espelho, não como um placar."}, {title: "Defina lembretes de pausa e horários de silêncio", body: "Em Settings → Wellbeing, adicione lembretes de pausa e horários de silêncio que combinem com a forma como você realmente quer trabalhar."}]} />

## A troca que vale nomear

Recursos de insights de uso são úteis e também, por projeto, **voltados ao engajamento**: um resumo que celebra seu «dia mais ativo» é um espelho, mas também pode ser um empurrão para voltar. A cobertura do lançamento do Reflect o descreveu como um incentivo *discreto* a usar mais IA. Isso não é motivo para evitá-lo — é motivo para lê-lo com critério.

<Callout type="tip">
Uma forma saudável de usar o Reflect: percorra os *assuntos* para notar para onde sua atenção realmente foi, ignore o enquadramento de sequências e picos, e deixe os horários de silêncio — não um resumo — decidirem quando você para. O valor está no insight; a gamificação é opcional.
</Callout>

## Como isso se relaciona com outros recursos de memória

Não confunda as diferentes coisas que o Claude chama de «próximas da memória»:

| Recurso | O que faz | Precisa da memória ativada? |
|---|---|---|
| [Memória](/docs/claude-app/memory) | Leva fatos sobre você de um chat para outro | — (é a própria memória) |
| **Reflect** | Resumo mensal de assuntos, horário de pico e observações de trabalho | **Sim** |
| **Lembretes de pausa e horários de silêncio** | Avisos opcionais, definidos em Settings → Wellbeing | Não |
| [Projetos](/docs/claude-app/projects) | Contexto delimitado para um conjunto de trabalho | Não |

<Quiz title="Teste-se" questions={[{q: "Por que o Claude Reflect exige que a memória esteja ativada?", options: ["A memória deixa o app mais rápido", "O resumo é gerado a partir do que o Claude retém sobre suas conversas", "É uma restrição arbitrária"], answer: 1, explain: "O Reflect resume assuntos, horários de pico e padrões de trabalho — tudo extraído da memória. Com a memória desativada, não há nada para analisar."}, {q: "Qual recurso NÃO depende de a memória estar ativada?", options: ["O resumo mensal do Reflect", "Os lembretes de pausa e os horários de silêncio", "Ambos dependem da memória"], answer: 1, explain: "Os lembretes de pausa e os horários de silêncio são avisos opcionais simples; só o resumo do Reflect é gerado a partir da memória."}, {q: "Qual é a forma equilibrada de ler um resumo do Reflect?", options: ["Tratar o «dia mais ativo» como uma meta a superar", "Usar os assuntos como espelho da sua atenção e ignorar o enquadramento de sequências", "Desativar todos os insights"], answer: 1, explain: "O detalhamento por assuntos é realmente informativo; o enquadramento de picos e sequências é voltado ao engajamento. Fique com o insight, pule a gamificação."}]} />

<Callout type="takeaways" items={["O Reflect (Settings → Wellbeing → Reflect) oferece um resumo mensal de assuntos, dia mais ativo, horário de pico e observações de trabalho — disponível para todos em Free, Pro, Max e Ultra na web, no Desktop e no celular.", "Exige que a memória esteja ativada, porque o resumo é construído a partir do que o Claude retém sobre você.", "Os lembretes de pausa e os horários de silêncio (ainda em beta) são independentes e não precisam de memória.", "Resumos de uso são voltados ao engajamento por projeto — leia os assuntos como um espelho e deixe os horários de silêncio, não as sequências, governarem suas pausas."]} />

## Fontes e leituras adicionais

- [See your monthly recap — Claude Help Center](https://support.claude.com/en/articles/15672559-see-your-monthly-recap) — onde fica o resumo, disponibilidade por plano e o que ele mostra.
- [Set break reminders and quiet hours — Claude Help Center](https://support.claude.com/en/articles/15672868-set-break-reminders-and-quiet-hours) — as configurações de Wellbeing, passo a passo.
- [Monthly recap is now available on mobile — Claude changelog](https://claude.com/changelog/monthly-recap-comes-to-phones) — a entrada de disponibilidade geral de 24 de novembro de 2026.
- [See a monthly recap of how you use Claude — Claude changelog](https://claude.com/changelog/monthly-recap-and-break-reminders) — o lançamento em beta de 9 de julho de 2026.
- [Anthropic's new Claude feature is quietly selling you on AI — TechCrunch](https://techcrunch.com/2026/07/09/anthropics-new-claude-feature-is-quietly-selling-you-on-ai/) — a reportagem que enquadrou o ângulo de engajamento do Reflect.
- Relacionados no AILmanac: [Memory Across Chats](/docs/claude-app/memory), [Projects](/docs/claude-app/projects) e [Privacy](/docs/foundations/privacy).


## Próximo

- [Artifacts: Live, Runnable Outputs](/docs/claude-app/artifacts)

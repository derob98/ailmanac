# AI Gateways: LiteLLM, OpenRouter, Portkey, Vercel

> Source: https://derob98.github.io/ailmanac/pt-BR/docs/models/ai-gateways-litellm-openrouter-portkey · AILmanac (CC BY 4.0) · last verified 2026-07-27

Um AI gateway de produção é o roteador que falta entre o seu app e cada modelo — Claude, GPT, Gemini, Llama. Compare LiteLLM, OpenRouter, Portkey e Vercel AI Gateway e conecte o Claude Code pelo seu próprio proxy.

<LevelBadge level="intermediate" />

Assim que o seu produto conversa com mais de um modelo, a abordagem de SDK direto começa a rachar. Cada provedor tem a própria chave, os próprios limites de taxa, o próprio calendário de quedas e a própria fatura. Um **AI gateway** é a pequena peça de infraestrutura que fica entre o seu código e cada modelo — Claude, GPT, Gemini, Llama, Kimi, DeepSeek, o seu Ollama local — e transforma “N integrações frágeis” em “um único endpoint que você controla”. Esta página compara os quatro gateways que de fato vão para produção em 2026 — **LiteLLM, OpenRouter, Portkey e Vercel AI Gateway** — e mostra o fluxo matador: apontar o **Claude Code** para o seu próprio gateway, para que um único proxy cuide de roteamento, orçamentos, logs e fallback para o time inteiro.

<Callout type="objectives" items={[
  "Entender o que é um AI gateway e os cinco problemas que ele resolve (muitos provedores, uma API; fallback; chaves virtuais; tetos de gasto; observabilidade)",
  "Comparar LiteLLM, OpenRouter, Portkey e Vercel AI Gateway em latência, preço, possibilidade de auto-hospedagem e onde cada um brilha",
  "Conectar o Claude Code pelo seu próprio proxy LiteLLM com ANTHROPIC_BASE_URL e uma chave virtual, para o time ter limites e logs compartilhados",
  "Configurar o fallback do OpenRouter para que uma queda do Claude promova silenciosamente GPT ou Gemini em vez de mostrar um 5xx aos usuários",
  "Entender o incidente de cadeia de suprimentos do LiteLLM de março de 2026 e como fixar versões com segurança em produção",
]} />

## O problema: um SDK direto por provedor não escala

A primeira integração com o Claude é uma mudança de duas linhas: `pip install anthropic`, definir `ANTHROPIC_API_KEY`, pronto. A segunda — digamos que você queira fazer fallback para o GPT-5.4 quando a Anthropic limitar as requisições — é onde a abstração quebra. Agora você tem dois SDKs com formatos de requisição diferentes, dois painéis, duas faturas, duas rotinas de rotação de chaves de API e dois conjuntos de lógica de retry. Acrescente um terceiro para o Gemini e um quarto para o seu Ollama local, e cada decisão de produto (“limitar este time a US$ 500/mês”, “registrar todo prompt para revisão”, “deixar o cliente usar a própria chave”) vira N implementações em vez de uma.

Um AI gateway concentra esse encanamento em um só lugar. Concretamente, um gateway de produção oferece:

- **Um único formato de requisição para todos os provedores.** A maioria dos gateways fala a API Chat Completions da OpenAI (ou Anthropic Messages, ou ambas) e traduz para o provedor real por baixo.
- **Fallback e roteamento.** Tente o Claude primeiro; em caso de 429 ou 5xx, repita no GPT ou no Gemini sem quem chamou saber. O mesmo vale para tetos de latência e recusas de moderação de conteúdo.
- **Chaves virtuais.** Emita uma chave por usuário ou serviço que mapeia para um subconjunto de modelos, com orçamento e limite de taxa próprios — assim um script descontrolado não esvazia a conta inteira.
- **Tetos de gasto e logs.** Toda requisição é marcada, precificada e armazenada. Você revoga uma chave sem mexer na Anthropic ou na OpenAI e consegue provar ao compliance o que foi enviado para onde.
- **Cache.** O cache de prompt (correspondência exata) e o cache semântico (correspondência aproximada) transformam tráfego repetido em acertos gratuitos.

Nem todo time precisa dos cinco. Mas no momento em que dois deles entram no seu roadmap, rodar um gateway sai mais barato que reinventá-los para cada provedor.

---

## Os quatro gateways que vão para produção

Não existe um “vencedor” único — os quatro líderes ocupam cantos diferentes do espaço de projeto (auto-hospedado vs. hospedado, código aberto vs. proprietário, minimalista vs. painel de controle).

| Gateway | Implantação | Modelo de preço | Melhor em | Não é para |
|---|---|---|---|---|
| **LiteLLM** | Auto-hospedado (Docker) ou SDK | Grátis (OSS); plano Enterprise para SSO/auditoria | Proxy de time com chaves virtuais, orçamentos, sem acréscimo por token, funciona com mais de 100 provedores via uma configuração | Times sem DevOps para operar Postgres + Redis |
| **OpenRouter** | Somente hospedado | Preço do provedor + taxa de ~5,5% na compra de créditos, sem acréscimo por requisição | Acesso sem operação a mais de 300 modelos com uma chave; ideal para produtos em que o usuário escolhe o modelo | Empresas com exigências de compliance que precisam de auto-hospedagem ou residência de dados |
| **Portkey** | Gateway OSS (npx) ou nuvem hospedada | OSS grátis; a nuvem tem faixas por uso | Latência de gateway abaixo de um milissegundo, cache semântico, guardrails, testes canary — o ângulo “painel de controle” | Times que só querem o agregador de chaves mais simples possível |
| **Vercel AI Gateway** | Somente hospedado | Preço do provedor, sem acréscimo por token; grátis nos planos da Vercel | Devs já na Vercel que querem unificar AI SDK v5/v6 + Anthropic Messages + APIs OpenAI Responses | Infraestrutura fora da Vercel ou implantações isoladas da rede |

O eixo mais importante para escolher primeiro: **auto-hospedado vs. hospedado**. Se os seus dados não podem sair da sua VPC (setores regulados, residência na UE, revisões corporativas de privacidade), você precisa de um gateway auto-hospedável — LiteLLM ou Portkey OSS. Se prefere pagar alguém para operar, OpenRouter ou Vercel AI Gateway resolve em um clique.

O segundo eixo: **quanto de plano de controle você realmente precisa**. Se você é um produto de uma pessoa só que quer testar Kimi K3, Claude e Grok lado a lado sem três cadastros, o OpenRouter é a história toda. Se você é uma organização de 20 pessoas em que o financeiro quer o gasto mensal por time, a segurança quer chaves virtuais com rotação e a plataforma quer métricas no Grafana, você vai construir sobre LiteLLM ou Portkey.

<VerifyNote lastVerified="2026-07-27" source="https://docs.litellm.ai/docs/simple_proxy">
Recursos e preços dos gateways mudam rápido. Dois exemplos medidos na data da verificação: o OpenRouter cobra uma **taxa de plataforma de 5,5% na compra de créditos** (não por requisição), e o gateway OSS da Portkey anuncia **overhead abaixo de 1 ms**, enquanto o OpenRouter hospedado costuma adicionar **100–150 ms**. Confirme na página atual de preços e de status de cada fornecedor antes de se comprometer. A categorização acima (auto-hospedado vs. hospedado, minimalista vs. painel de controle) é estável; os números exatos por trás dela, não.
</VerifyNote>

---

## Fluxo matador: aponte o Claude Code para o seu próprio proxy LiteLLM

O segredo mais bem guardado do Claude Code é que ele respeita `ANTHROPIC_BASE_URL` e `ANTHROPIC_AUTH_TOKEN`. Aponte-as para o seu gateway e o Claude Code para de falar diretamente com `api.anthropic.com` — passa a falar com o *seu* proxy, que encaminha para a Anthropic (ou qualquer outro lugar) com a autenticação que *você* controla. Para um time, isso muda três coisas de uma vez:

- **Uma chave virtual compartilhada por desenvolvedor.** Você emite e revoga chaves na interface do proxy. Nada de credenciais raiz compartilhadas em arquivos `.env`.
- **Orçamentos e logs por desenvolvedor.** O proxy marca cada requisição, então “quem gastou os US$ 300 ontem” é uma consulta ao banco, não um incidente.
- **Apelidos de modelo.** Você pode fixar `claude-sonnet-4-6` no proxy para que a descontinuação de um modelo seja uma mudança de uma linha na configuração, não um grep no repositório inteiro.

Suba um proxy mínimo em três passos:

<Steps items={[
  {title: "Instale o LiteLLM com o extra proxy", body: "Em um venv novo ou via uv: uv tool install 'litellm[proxy]'. Isso traz o servidor do gateway (FastAPI + interface de administração) junto com o SDK cliente."},
  {title: "Escreva um config.yaml listando os modelos Claude que quer expor", body: "Os IDs de modelo à esquerda são o ALIAS que os chamadores veem (o que você quiser); o litellm_params.model à direita é a rota REAL do provedor. Coloque a sua ANTHROPIC_API_KEY no ambiente, não no arquivo."},
  {title: "Inicie o proxy e aponte o Claude Code para ele", body: "Rode litellm --config config.yaml (porta padrão 4000). Depois defina ANTHROPIC_BASE_URL com a URL do proxy e ANTHROPIC_AUTH_TOKEN com uma chave virtual. O Claude Code vai rotear toda chamada pelo proxy sem saber."},
]} />

O arquivo de configuração que faz isso funcionar:

<PromptCard title="config.yaml — Claude Sonnet/Opus/Haiku atrás do LiteLLM">
{`model_list:
  - model_name: claude-opus-4-7
    litellm_params:
      model: anthropic/claude-opus-4-7
      api_key: os.environ/ANTHROPIC_API_KEY
  - model_name: claude-sonnet-4-6
    litellm_params:
      model: anthropic/claude-sonnet-4-6
      api_key: os.environ/ANTHROPIC_API_KEY
  - model_name: claude-haiku-4-5-20251001
    litellm_params:
      model: anthropic/claude-haiku-4-5-20251001
      api_key: os.environ/ANTHROPIC_API_KEY

litellm_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
  # Optional: enable exact-match prompt caching
  cache: true
  cache_params:
    type: redis
    host: os.environ/REDIS_HOST`}
</PromptCard>

Depois, no shell de qualquer desenvolvedor:

<PromptCard title="Aponte o Claude Code para o proxy (.env por desenvolvedor)">
{`export ANTHROPIC_BASE_URL="https://llm.internal.example.com"
export ANTHROPIC_AUTH_TOKEN="sk-team-alice-9f4c..."   # a VIRTUAL key issued by the proxy

# now every Claude Code call goes through YOUR gateway
claude --model claude-sonnet-4-6`}
</PromptCard>

O ganho não óbvio é a **chave virtual**. A chave mestra é só de administração e nunca vai para os notebooks. Cada desenvolvedor recebe uma chave virtual que mapeia *apenas para os modelos que você permite*, tem *o próprio orçamento mensal* e pode ser *revogada em segundos* sem rotacionar a chave da Anthropic por trás. Se um notebook se perder, você apaga uma linha no Postgres — não o acesso do time inteiro.

> **Cuidado:** as mesmas variáveis de ambiente funcionam com as integrações Bedrock e Vertex da Anthropic, mas há casos de borda com recursos beta experimentais. Para implantações no Bedrock, a documentação do LiteLLM recomenda definir `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` em `~/.claude/settings.json` para evitar problemas de compatibilidade de cabeçalhos.

---

## Fluxo matador nº 2: fallback silencioso com o OpenRouter

Se você não quer hospedar nada, o array de fallback do OpenRouter é o caminho mais curto para “tentar silenciosamente outro modelo quando o Claude devolver 429”. Você envia uma lista ordenada; o OpenRouter percorre de cima para baixo e retorna o primeiro modelo que respondeu.

<PromptCard title="Fallback Claude → GPT → Gemini em uma requisição (OpenRouter)">
{`import openai

client = openai.OpenAI(
    api_key="YOUR_OPENROUTER_KEY",
    base_url="https://openrouter.ai/api/v1",
)

response = client.chat.completions.create(
    model="anthropic/claude-sonnet-5.5",
    extra_body={
        # Ordered fallback. If the first model 429s, is down, or is
        # rejected by moderation, OpenRouter tries the next one.
        "models": [
            "anthropic/claude-sonnet-5.5",
            "openai/gpt-5.4",
            "google/gemini-2.5-pro",
        ],
    },
    messages=[{"role": "user", "content": "Explain B-trees in one paragraph."}],
)

# 'model' in the response tells you which one actually answered.
print(response.model, "->", response.choices[0].message.content)`}
</PromptCard>

Três coisas que passam batido na primeira tentativa:

- **A cobrança segue o modelo que respondeu**, não o que você pediu. Se o Claude falhar e o GPT-5.4 responder, você paga a tarifa do GPT-5.4 no OpenRouter por aquela requisição.
- **O fallback dispara com mais do que 5xx.** Limite de taxa, queda do provedor, erros de validação de tamanho de contexto e recusas de moderação de conteúdo promovem todos para o próximo modelo. O último é a aresta mais afiada — uma recusa de “moderação” de um provedor pode rotear silenciosamente para outro mais permissivo, o que pode ou não ser o que você quer. Revise a lista de fallback com o mesmo cuidado de uma ACL.
- **Não dá para misturar `models` com `fallbacks`.** O endpoint Messages no formato Anthropic usa um array `fallbacks` diferente. Enviar as duas chaves na mesma requisição retorna 400. Escolha o formato que o seu cliente fala e fique nele.

---

## O incidente de cadeia de suprimentos do LiteLLM de março de 2026: o que fazer de fato

Em **24 de março de 2026**, às 10:39 UTC, duas versões maliciosas do LiteLLM no PyPI — **v1.82.7 e v1.82.8** — foram publicadas por um atacante depois de roubar as credenciais PyPI do mantenedor por meio de um comprometimento anterior do **Trivy**, um scanner de segurança que rodava no pipeline de CI/CD do LiteLLM. O PyPI colocou os pacotes em quarentena às 13:38 UTC (cerca de três horas depois). Durante a janela de exposição houve dezenas de milhares de downloads. A carga era um infostealer com mecanismo de persistência (um arquivo `litellm_init.pth` que rodava a cada invocação do Python, coletava credenciais e instalava um backdoor no systemd). A atribuição é a um grupo rastreado como **TeamPCP**, que também comprometeu o Trivy e o Checkmarx KICS.

Se você roda LiteLLM em qualquer ambiente, aplique isto uma vez e depois mantenha no playbook da sua plataforma:

<Steps items={[
  {title: "Fixe uma versão sabidamente segura", body: "v1.82.6 e anteriores estão limpas. v1.83.0 e posteriores (publicadas pelo pipeline CI/CD v2 reconstruído do LiteLLM) estão limpas. Qualquer coisa no meio deve ser desinstalada e o ambiente considerado contaminado. A imagem Docker oficial (ghcr.io/berriai/litellm) NÃO foi comprometida — o incidente foi só no PyPI."},
  {title: "Procure o arquivo de persistência", body: "Faça grep em site-packages por litellm_init.pth. Se existir, trate a máquina como comprometida: rotacione toda credencial que estava em variáveis de ambiente ou em disco (Anthropic, OpenAI, nuvem, banco, SSH, tokens do K8s) e faça varredura forense atrás do backdoor no systemd."},
  {title: "Verifique as assinaturas das imagens Docker com cosign", body: "A partir de v1.83.0-nightly, o LiteLLM assina as imagens. Verificar com cosign antes do rollout pega uma repetição deste incidente na camada de contêiner."},
  {title: "Prefira a imagem de contêiner a pip install em produção", body: "A imagem Docker escapou do ataque; o wheel do PyPI não. Esse é um sinal duradouro: para um serviço em rede que guarda chaves de API, rodar o contêiner fixado é mais seguro que um venv instalado com pip em um host compartilhado."},
  {title: "Adicione alertas de tráfego de saída", body: "O malware se comunicava com models.litellm[.]cloud e checkmarx[.]zone — nenhum dos dois é legítimo. Allowlists de egress nos proxies de LLM em produção pegam essa classe de ataque cedo."},
]} />

A lição maior não é “não use LiteLLM” — é “presuma que toda dependência da sua stack de IA, inclusive scanners de segurança, pode ser um vetor de entrega”. Fixe versões, assine imagens e coloque o gateway em um segmento de rede que só alcance os provedores de modelos.

<VerifyNote lastVerified="2026-07-27" source="https://docs.litellm.ai/blog/security-update-march-2026">
A orientação sobre versões seguras foi verificada na data acima com o post oficial do incidente do LiteLLM e o relatório de incidente do PyPI. Antes de instalar ou atualizar o LiteLLM em produção, confira de novo as versões seguras atuais e eventuais CVEs posteriores na página de segurança do fornecedor.
</VerifyNote>

---

## Escolha o gateway certo para a sua situação

<Steps items={[
  {title: "Quantos provedores, e quem opera a infra?", body: "Um ou dois provedores com um time pequeno → pule o gateway; SDKs diretos bastam. Três ou mais provedores OU um time em que importa 'quem tem a chave' → gateway. Se você tem DevOps e requisitos de privacidade, auto-hospede LiteLLM ou Portkey OSS. Se prefere pagar alguém para operar, OpenRouter (só hospedado) ou Vercel AI Gateway (ótimo se você já faz deploy lá)."},
  {title: "Você precisa de chaves virtuais, orçamentos e gasto por time?", body: "Sim → LiteLLM (nativo, maduro) ou Portkey (nativo, mais cache semântico). Não → OpenRouter ou Vercel AI Gateway são mais leves."},
  {title: "Precisa rotear entre provedores em UMA requisição?", body: "O models[] do OpenRouter e os fallbacks via provider-options do Vercel AI Gateway são o caminho mais curto. O LiteLLM também faz via fallbacks: na configuração, mas a escrita se parece mais com um motor de regras do que com um array de uma linha."},
  {title: "O Claude Code é o principal consumidor?", body: "Então o LiteLLM ganha de longe — é o único gateway com documentação de primeira para o padrão ANTHROPIC_BASE_URL + chave virtual, então um time de dez usuários de Claude Code atrás de um proxy simplesmente funciona."},
  {title: "Você é regulado ou isolado da rede?", body: "Só auto-hospedado: contêiner do proxy LiteLLM ou Portkey OSS via npx @portkey-ai/gateway. Restrinja a saída do proxy aos provedores que ele está autorizado a alcançar."},
]} />

Combinações comuns que vão para produção:

- **Dev solo / protótipo:** OpenRouter direto. Uma chave, mais de 300 modelos, pronto.
- **Time pequeno, Claude primeiro:** proxy LiteLLM com Anthropic + um provedor de fallback, chaves virtuais por engenheiro, cache de prompt no Redis.
- **Produto nativo da Vercel:** Vercel AI Gateway com o AI SDK; adicione OpenRouter como fallback em `provider-options` para modelos exóticos.
- **Regulado / UE:** LiteLLM ou Portkey OSS auto-hospedado na VPC, com mascaramento de PII via Presidio na frente (veja [Claude + modelos locais](/docs/models/claude-plus-local-models) para o padrão de redação de dados).
- **Produto de IA com muito tráfego repetido:** Portkey (o cache semântico costuma gerar 30–50% de redução de custo em cargas de chat, segundo os próprios estudos de caso da Portkey — verifique no seu tráfego antes de acreditar nos números de manchete).

---

## O que um gateway NÃO resolve

Gateways são middleware — mudam *como* você chega aos modelos, não *qual* modelo é o certo. Duas coisas ainda exigem trabalho de verdade:

- **Portabilidade de prompts.** Claude, GPT e Gemini respondem de formas diferentes ao mesmo prompt, e as convenções de system prompt variam. O gateway não reescreve o seu prompt para o provedor de fallback — para isso existem [Portando prompts entre modelos](/docs/models/porting-prompts-across-models) e [Tradução entre IAs](/docs/prompting/cross-ai-translation).
- **Evals.** O gateway facilita um A/B de dois modelos na mesma requisição. Ele não sabe dizer qual foi realmente melhor na SUA tarefa. Rode um eval de verdade (veja [Evals](/docs/power-user/evals)) antes de trocar os padrões.

Um erro comum é instalar um gateway e considerar o “multimodelo” resolvido. O gateway é a camada de transporte; portabilidade e evals são a camada de produto.

---

<Quiz title="Teste-se" questions={[
  {q: "Qual é o principal motivo para colocar um AI gateway entre o seu app e os provedores de modelos, quando você usa mais de dois?", options: ["Modelos de fronteira são mais baratos via gateway do que direto", "Gateways tornam chaves virtuais, orçamentos, fallbacks e logs unificados uma implementação em vez de N, uma por provedor", "Gateways aceleram a geração de tokens em mais de 20%"], answer: 1, explain: "Um gateway concentra as preocupações transversais (auth/chaves virtuais, orçamentos, fallback, logs, cache) em um lugar para você não reimplementá-las por SDK. Ele geralmente NÃO muda o custo por token (o OpenRouter tem uma pequena taxa na compra de créditos; a maioria dos outros não tem acréscimo por token) e NÃO acelera a inferência do modelo em si."},
  {q: "Você aponta o Claude Code para um proxy LiteLLM com ANTHROPIC_BASE_URL. O que deve ser ANTHROPIC_AUTH_TOKEN?", options: ["A chave de API raiz da Anthropic, encaminhada como está", "A chave mestra do proxy (credencial de administração)", "Uma chave virtual emitida pelo proxy, limitada aos modelos permitidos e com orçamento próprio"], answer: 2, explain: "Você quer uma chave virtual por desenvolvedor para poder revogar, orçar e registrar por usuário sem mexer nas credenciais compartilhadas da Anthropic. A chave mestra é só de administração e nunca deve ir para notebooks; a chave real da Anthropic fica no proxy, não nas máquinas dos desenvolvedores."},
  {q: "O array de fallback do OpenRouter passa para o próximo modelo quando o primeiro falha. Em qual destes casos ele DE FATO dispara?", options: ["Somente em erros de rede 5xx", "Erros 5xx, limites de taxa, indisponibilidade, erros de tamanho de contexto E recusas de moderação de conteúdo", "Somente em limites de taxa (429)"], answer: 1, explain: "O OpenRouter trata uma recusa de moderação também como gatilho de fallback, o que costuma surpreender. Um provedor mais rígido pode passar silenciosamente para um mais permissivo. Revise a lista de fallback com o mesmo cuidado de uma ACL."},
  {q: "Você precisa instalar o LiteLLM em produção. Quais versões são seguras após o incidente de março de 2026?", options: ["Qualquer versão, o PyPI já limpou tudo", "v1.82.6 e anteriores, OU v1.83.0 e posteriores (v1.82.7 e v1.82.8 estão comprometidas)", "Somente versões após v2.0.0"], answer: 1, explain: "Só v1.82.7 e v1.82.8 eram maliciosas (enviadas durante uma janela de ~3 horas em 24 de março de 2026, antes de o PyPI colocá-las em quarentena). v1.82.6 e anteriores estão limpas; v1.83.0+ saem do pipeline CI/CD v2 reconstruído do LiteLLM e estão limpas. A imagem Docker oficial nunca foi afetada."},
  {q: "Você é um dev solo na Vercel que quer testar Claude, GPT e Gemini em uma tarde. O que se encaixa melhor?", options: ["LiteLLM auto-hospedado com Postgres e Redis", "Vercel AI Gateway ou OpenRouter — hospedados, uma chave, zero infra", "Criar o próprio agregador com LangChain"], answer: 1, explain: "Para um dev solo sem carga de operação, um gateway hospedado é a história toda. O Vercel AI Gateway é nativo se você já faz deploy lá; o OpenRouter é a opção universal (mais de 300 modelos com uma chave). LiteLLM auto-hospedado é exagero até você precisar de chaves virtuais e orçamentos por time."},
]} />

<Flashcards title="AI gateways em um relance" cards={[
  {front: "AI gateway (definição)", back: "Middleware entre o seu app e os provedores de modelos. Um formato de requisição, N provedores por trás, mais chaves virtuais, orçamentos, fallback, logs e cache."},
  {front: "LiteLLM", back: "Proxy OSS auto-hospedado (ou SDK). Grátis, mais de 100 provedores, chaves virtuais e orçamentos nativos, a melhor integração com o Claude Code via ANTHROPIC_BASE_URL. Precisa de Postgres + Redis em produção."},
  {front: "OpenRouter", back: "Agregador somente hospedado, uma chave para mais de 300 modelos, taxa de ~5,5% na compra de créditos, fallback de primeira via array models[]. Ideal para produtos sem operação em que o usuário escolhe o modelo."},
  {front: "Portkey", back: "Gateway OSS (npx) OU nuvem hospedada. Overhead abaixo de 1 ms, cache semântico, guardrails, canary. O ângulo 'painel de controle'."},
  {front: "Vercel AI Gateway", back: "Somente hospedado, sem acréscimo por token, unifica Anthropic Messages + OpenAI Responses + OpenAI Chat Completions. Nativo em deploys na Vercel."},
  {front: "Chave virtual", back: "Chave emitida pelo gateway, limitada aos modelos permitidos, com orçamento por usuário e revogável independentemente da chave do provedor. Nunca entregue a um notebook a chave mestra ou a chave de API raiz."},
  {front: "Fallback models[] do OpenRouter", back: "Array ordenado em extra_body; o OpenRouter percorre e retorna o primeiro modelo que respondeu. Dispara em 5xx, limites de taxa, indisponibilidade, erros de contexto E recusas de moderação. Você paga o modelo que realmente respondeu."},
  {front: "LiteLLM v1.82.7/1.82.8 (mar. 2026)", back: "Versões no PyPI comprometidas por um ataque à cadeia de suprimentos (TeamPCP). Versões seguras: v1.82.6 e anteriores, ou v1.83.0+. A imagem Docker ghcr.io/berriai/litellm não foi afetada. Faça grep por litellm_init.pth para detectar o arquivo de persistência."},
  {front: "O que um gateway NÃO resolve", back: "Portabilidade de prompts (Claude / GPT / Gemini preferem enquadramentos diferentes) e evals (o gateway faz A/B, mas não julga qual modelo é melhor para a sua tarefa)."},
]} />

<Callout type="takeaways" items={[
  "Um AI gateway é o roteador que falta entre o seu app e cada modelo — existe para que chaves virtuais, orçamentos, fallback, logs e cache sejam uma única implementação em vez de N, uma por provedor",
  "Escolha primeiro por DOIS eixos: auto-hospedado vs. hospedado (LiteLLM/Portkey OSS vs. OpenRouter/Vercel) e minimalista vs. painel de controle (OpenRouter/Vercel vs. LiteLLM/Portkey)",
  "O fluxo matador do Claude Code: aponte ANTHROPIC_BASE_URL para o seu próprio proxy LiteLLM e emita chaves virtuais por desenvolvedor — o time ganha limites e logs compartilhados e revogação em um clique sem tocar na chave raiz da Anthropic",
  "O array models[] do OpenRouter é o caminho mais curto para o fallback silencioso Claude → GPT → Gemini, mas note que recusas de moderação também disparam o fallback — revise a lista como uma ACL",
  "Depois do ataque à cadeia de suprimentos do LiteLLM de março de 2026, fixe v1.82.6 ou anterior, ou v1.83.0+; prefira a imagem Docker assinada ao pip; restrinja a saída do proxy com allowlist",
  "Um gateway é transporte, não produto — portabilidade de prompts e evals ainda exigem trabalho de verdade, não importa quantos modelos você agora alcance",
]} />

## Fontes e leitura adicional

- [LiteLLM — GitHub (BerriAI/litellm)](https://github.com/BerriAI/litellm) — o repositório do código e as notas de versão atuais
- [LiteLLM Proxy — documentação oficial](https://docs.litellm.ai/docs/simple_proxy) — instalação, config.yaml, chaves virtuais, orçamentos
- [Claude Code via LiteLLM — guia rápido oficial](https://docs.litellm.ai/docs/tutorials/claude_responses_api) — configuração de ANTHROPIC_BASE_URL, curl de verificação, notas de segurança
- [Documentação do provedor Anthropic no LiteLLM](https://docs.litellm.ai/docs/providers/anthropic) — modelos Claude suportados e opções
- [Security Update: Suspected Supply Chain Incident (March 2026) — blog do LiteLLM](https://docs.litellm.ai/blog/security-update-march-2026) — post oficial do incidente, versões seguras, remediação
- [Incident Report: LiteLLM/Telnyx supply-chain attacks — blog do PyPI](https://blog.pypi.org/posts/2026-04-02-incident-report-litellm-telnyx-supply-chain-attack/) — linha do tempo e mitigações do PyPI
- [LiteLLM compromised on PyPI — Datadog Security Labs](https://securitylabs.datadoghq.com/articles/litellm-compromised-pypi-teampcp-supply-chain-campaign/) — análise do malware (litellm_init.pth, domínios de saída)
- [OpenRouter — documentação de fallbacks de modelos](https://openrouter.ai/docs/guides/routing/model-fallbacks) — o array models[], gatilhos, regras de cobrança
- [OpenRouter — preferências de provedor](https://openrouter.ai/docs/features/provider-routing) — controles avançados de roteamento
- [Portkey AI Gateway — documentação oficial](https://portkey.ai/docs/product/ai-gateway) — cache semântico, guardrails, canary
- [Portkey Gateway — GitHub (OSS)](https://github.com/Portkey-AI/gateway) — gateway de código aberto auto-hospedável
- [Vercel AI Gateway — documentação oficial](https://vercel.com/docs/ai-gateway) — modelos, provedores, BYOK, observabilidade
- [Vercel AI Gateway — compatibilidade com a API Anthropic Messages](https://vercel.com/docs/ai-gateway/sdks-and-apis/anthropic-messages-api) — usando o SDK da Anthropic pelo Vercel AI Gateway

Relacionado neste site: [O backdoor .pth: LiteLLM 1.107.0](/docs/security/pth-backdoor-litellm-supply-chain) — o segundo comprometimento, em **outubro de 2026**, o mecanismo `.pth` por trás dos dois e por que registrar corpos de resposta em um gateway cria um depósito de credenciais · [Padrões de roteamento de modelos](/docs/models/model-routing-patterns) — o guia editorial dos *padrões* que o seu gateway executa · [Claude + modelos locais: padrões híbridos](/docs/models/claude-plus-local-models) · [Portando prompts entre modelos](/docs/models/porting-prompts-across-models) · [Tradução entre IAs](/docs/prompting/cross-ai-translation) · [Evals](/docs/power-user/evals) · [Quanto a IA custa em cada provedor](/docs/models/what-ai-costs-across-providers) · [Proxies de IA do mercado cinza (“Poison Claude”)](/docs/security/gray-market-ai-proxies) — o mesmo mecanismo de roteamento, transformado em arma


## A seguir

- [Agentes de código locais (e como combiná-los com o Claude)](/docs/models/local-coding-agents)
- [O backdoor .pth: LiteLLM 1.107.0 e o código que roda antes do seu import](/docs/security/pth-backdoor-litellm-supply-chain) — antes de rodar um gateway em produção, leia o que aconteceu duas vezes em 2026 e quais controles realmente seguraram

# AI Gateways: LiteLLM, OpenRouter, Portkey, Vercel

> Source: https://derob98.github.io/ailmanac/hi/docs/models/ai-gateways-litellm-openrouter-portkey · AILmanac (CC BY 4.0) · last verified 2026-07-27

प्रोडक्शन AI gateway आपके ऐप और हर मॉडल — Claude, GPT, Gemini, Llama — के बीच का वह router है जिसकी कमी थी। LiteLLM, OpenRouter, Portkey और Vercel AI Gateway की तुलना करें, फिर Claude Code को अपने proxy से जोड़ें।

<LevelBadge level="intermediate" />

जैसे ही आपका प्रोडक्ट एक से ज़्यादा मॉडल से बात करता है, सीधे SDK वाला तरीका दरकने लगता है। हर provider की अपनी key, अपनी rate limits, अपने outage और अपना बिल होता है। **AI gateway** इंफ़्रास्ट्रक्चर का वह छोटा हिस्सा है जो आपके कोड और हर मॉडल — Claude, GPT, Gemini, Llama, Kimi, DeepSeek, आपका लोकल Ollama — के बीच बैठता है और “N नाज़ुक इंटीग्रेशन” को “आपके नियंत्रण वाले एक endpoint” में बदल देता है। यह पेज 2026 में वास्तव में प्रोडक्शन में तैनात होने वाले चार gateways — **LiteLLM, OpenRouter, Portkey और Vercel AI Gateway** — की तुलना करता है और सबसे दमदार workflow दिखाता है: **Claude Code** को अपने gateway पर पॉइंट करें ताकि एक proxy पूरी टीम के लिए routing, budgets, logging और fallback संभाले।

<Callout type="objectives" items={[
  "समझें कि AI gateway क्या है और वह कौन-सी पाँच समस्याएँ हल करता है (कई providers, एक API; fallback; virtual keys; खर्च की सीमा; observability)",
  "latency, कीमत, self-hosting और हर एक की खूबी के आधार पर LiteLLM, OpenRouter, Portkey और Vercel AI Gateway की तुलना करें",
  "ANTHROPIC_BASE_URL और virtual key से Claude Code को अपने LiteLLM proxy से जोड़ें ताकि टीम को साझा limits और logs मिलें",
  "OpenRouter fallback कॉन्फ़िगर करें ताकि Claude के outage में users को 5xx दिखाने के बजाय चुपचाप GPT या Gemini आ जाए",
  "मार्च 2026 की LiteLLM supply-chain घटना और प्रोडक्शन में versions सुरक्षित रूप से pin करना समझें",
]} />

## समस्या: हर provider के लिए एक सीधा SDK स्केल नहीं करता

पहला Claude इंटीग्रेशन दो लाइन का बदलाव है: `pip install anthropic`, `ANTHROPIC_API_KEY` सेट करें, हो गया। दूसरा — मान लीजिए Anthropic के throttle करने पर आप GPT-5.4 पर fallback चाहते हैं — वहीं abstraction टूटता है। अब आपके पास अलग request आकार वाले दो SDK, दो dashboards, दो बिल, API keys के दो rotation चक्र और retry logic के दो सेट हैं। Gemini के लिए तीसरा और लोकल Ollama के लिए चौथा जोड़ें, और हर प्रोडक्ट निर्णय (“इस टीम को $500/महीना पर सीमित करो”, “हर prompt को समीक्षा के लिए log करो”, “ग्राहक को अपनी key लाने दो”) एक के बजाय N implementations बन जाता है।

AI gateway इस सारी प्लंबिंग को एक जगह समेटता है। ठोस रूप में, प्रोडक्शन gateway आपको देता है:

- **हर provider के लिए एक request आकार।** ज़्यादातर gateways OpenAI Chat Completions API (या Anthropic Messages, या दोनों) बोलते हैं और अंदर ही अंदर असली provider के लिए अनुवाद करते हैं।
- **Fallback और routing।** पहले Claude आज़माएँ; 429 या 5xx पर caller को पता चले बिना GPT या Gemini पर retry करें। latency सीमा और content-moderation अस्वीकृति के लिए भी यही।
- **Virtual keys।** हर user या service के लिए key जारी करें जो कुछ चुनिंदा मॉडलों से जुड़ी हो, जिसका अपना budget और rate limit हो — ताकि कोई बेकाबू script पूरा account खाली न कर सके।
- **खर्च सीमा और logging।** हर request पर tag, कीमत और रिकॉर्ड। Anthropic या OpenAI को छुए बिना key रद्द करें, और compliance को साबित करें कि क्या कहाँ भेजा गया।
- **Caching।** Prompt caching (exact-match) और semantic caching (near-match) दोहराए ट्रैफ़िक को मुफ़्त hits में बदल देते हैं।

हर टीम को पाँचों की ज़रूरत नहीं होती। पर जैसे ही इनमें से दो आपके roadmap पर आएँ, हर provider के लिए इन्हें दोबारा बनाने से gateway चलाना सस्ता पड़ता है।

---

## प्रोडक्शन में चलने वाले चार gateways

कोई एक “विजेता” नहीं है — चारों अग्रणी डिज़ाइन के अलग-अलग कोनों में हैं (self-hosted बनाम hosted, open-source बनाम proprietary, minimalist बनाम control-panel)।

| Gateway | Deploy | कीमत मॉडल | किसमें सबसे अच्छा | किसके लिए नहीं |
|---|---|---|---|---|
| **LiteLLM** | Self-hosted (Docker) या SDK | मुफ़्त (OSS); SSO/audit के लिए Enterprise tier | virtual keys और budgets वाला टीम proxy, per-token markup नहीं, एक config से 100+ providers | ऐसी टीमें जिनके पास Postgres + Redis चलाने के लिए DevOps नहीं |
| **OpenRouter** | केवल hosted | Provider कीमत + ~5.5% credit-खरीद शुल्क, per-request markup नहीं | एक key से 300+ मॉडल, बिना ops; उन प्रोडक्ट्स के लिए आदर्श जहाँ user मॉडल चुनता है | compliance वाली संस्थाएँ जिन्हें self-hosting या data residency चाहिए |
| **Portkey** | OSS gateway (npx) या hosted cloud | OSS मुफ़्त; cloud में usage tiers | sub-ms gateway latency, semantic caching, guardrails, canary testing — “control panel” वाला नज़रिया | टीमें जिन्हें बस सबसे सरल key aggregator चाहिए |
| **Vercel AI Gateway** | केवल hosted | Provider कीमत, token markup नहीं; Vercel plans के साथ मुफ़्त | पहले से Vercel पर मौजूद devs जो AI SDK v5/v6 + Anthropic Messages + OpenAI Responses APIs एक साथ चाहते हैं | गैर-Vercel इंफ़्रास्ट्रक्चर या air-gapped deployments |

सबसे पहले चुनने वाली धुरी: **self-hosted बनाम hosted**। अगर आपका डेटा आपके VPC से बाहर नहीं जा सकता (विनियमित उद्योग, EU residency, enterprise privacy reviews), तो आपको self-host होने वाला gateway चाहिए — LiteLLM या Portkey OSS। अगर किसी और को चलाने के पैसे देना बेहतर लगे, तो OpenRouter या Vercel AI Gateway एक क्लिक का काम है।

दूसरी धुरी: **आपको वास्तव में कितना control plane चाहिए**। अगर आप एक-व्यक्ति का प्रोडक्ट हैं जो तीन signups के बिना Kimi K3, Claude और Grok साथ-साथ आज़माना चाहता है, तो OpenRouter ही पूरी कहानी है। अगर आप 20 लोगों की संस्था हैं जहाँ finance को टीम-वार मासिक खर्च, security को rotation वाली virtual keys और platform को Grafana metrics चाहिए, तो आप LiteLLM या Portkey पर निर्माण कर रहे हैं।

<VerifyNote lastVerified="2026-07-27" source="https://docs.litellm.ai/docs/simple_proxy">
Gateway की features और कीमतें तेज़ी से बदलती हैं। सत्यापन तिथि पर मापे गए दो उदाहरण: OpenRouter **credit खरीद पर 5.5% platform शुल्क** लेता है (प्रति request नहीं), और Portkey का OSS gateway **1ms से कम overhead** बताता है जबकि hosted OpenRouter आमतौर पर **100–150ms** जोड़ता है। तय करने से पहले हर vendor के मौजूदा pricing और status पेज से पुष्टि करें। ऊपर का वर्गीकरण (self-hosted बनाम hosted, minimalist बनाम control-panel) स्थिर है; उसके पीछे के सटीक आँकड़े नहीं।
</VerifyNote>

---

## दमदार workflow: Claude Code को अपने LiteLLM proxy पर पॉइंट करें

Claude Code का सबसे कम चर्चित रहस्य यह है कि वह `ANTHROPIC_BASE_URL` और `ANTHROPIC_AUTH_TOKEN` का पालन करता है। इन्हें अपने gateway पर सेट करें और Claude Code सीधे `api.anthropic.com` से बात करना बंद कर देता है — वह *आपके* proxy से बात करता है, जो *आपके* नियंत्रण वाले auth के साथ Anthropic (या कहीं और) को आगे भेजता है। टीम के लिए इससे तीन चीज़ें एक साथ बदलती हैं:

- **हर developer के लिए एक virtual key।** आप proxy UI में keys जारी और रद्द करते हैं। `.env` फ़ाइलों में साझा root credentials नहीं।
- **हर developer के budgets और logs।** proxy हर request पर tag लगाता है, इसलिए “कल $300 किसने खर्च किए” एक database query है, कोई incident नहीं।
- **Model aliasing।** आप proxy पर `claude-sonnet-4-6` pin कर सकते हैं ताकि मॉडल deprecation एक लाइन का config बदलाव हो, पूरे repo में grep नहीं।

तीन चरणों में एक न्यूनतम proxy शुरू करें:

<Steps items={[
  {title: "proxy extra के साथ LiteLLM इंस्टॉल करें", body: "नए venv में या uv से: uv tool install 'litellm[proxy]'. इससे client SDK के साथ gateway server (FastAPI + admin UI) भी आ जाता है।"},
  {title: "config.yaml लिखें जिसमें वे Claude मॉडल हों जिन्हें आप उपलब्ध कराना चाहते हैं", body: "बाईं ओर के model ID वह ALIAS हैं जो callers देखते हैं (जो चाहें); दाईं ओर litellm_params.model असली provider route है। अपनी ANTHROPIC_API_KEY env में रखें, फ़ाइल में नहीं।"},
  {title: "proxy शुरू करें और Claude Code को उस पर पॉइंट करें", body: "litellm --config config.yaml चलाएँ (default port 4000)। फिर ANTHROPIC_BASE_URL को proxy URL पर और ANTHROPIC_AUTH_TOKEN को virtual key पर सेट करें। Claude Code बिना जाने हर call proxy से भेजेगा।"},
]} />

यह काम करने वाली config फ़ाइल:

<PromptCard title="config.yaml — LiteLLM के पीछे Claude Sonnet/Opus/Haiku">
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

फिर किसी भी developer के shell से:

<PromptCard title="Claude Code को proxy पर पॉइंट करें (हर developer की .env)">
{`export ANTHROPIC_BASE_URL="https://llm.internal.example.com"
export ANTHROPIC_AUTH_TOKEN="sk-team-alice-9f4c..."   # a VIRTUAL key issued by the proxy

# now every Claude Code call goes through YOUR gateway
claude --model claude-sonnet-4-6`}
</PromptCard>

जो फ़ायदा तुरंत नहीं दिखता वह है **virtual key**। master key केवल admin के लिए है और कभी laptops पर नहीं जाती। हर developer को ऐसी virtual key मिलती है जो *केवल आपके अनुमत मॉडलों* से जुड़ती है, जिसका *अपना मासिक budget* है, और जिसे नीचे की Anthropic key rotate किए बिना *सेकंडों में रद्द* किया जा सकता है। laptop खो जाए तो आप Postgres की एक row हटाते हैं — पूरी टीम की पहुँच नहीं।

> **सावधान:** यही env vars Anthropic के Bedrock और Vertex integrations के साथ भी काम करते हैं, पर experimental beta features में कुछ edge cases हैं। Bedrock deployments के लिए LiteLLM docs header-compatibility समस्याओं से बचने हेतु `~/.claude/settings.json` में `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` सेट करने की सलाह देते हैं।

---

## दमदार workflow #2: OpenRouter के साथ चुपचाप fallback

अगर आप कुछ भी host नहीं करना चाहते, तो “Claude के 429 देने पर चुपचाप दूसरा मॉडल आज़माओ” का सबसे छोटा रास्ता OpenRouter की fallback array है। आप एक क्रमबद्ध सूची भेजते हैं; OpenRouter ऊपर से नीचे जाता है और जवाब देने वाले पहले मॉडल का परिणाम लौटाता है।

<PromptCard title="एक request में Claude → GPT → Gemini fallback (OpenRouter)">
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

पहली कोशिश में लोग तीन बातें चूक जाते हैं:

- **बिलिंग जवाब देने वाले मॉडल की होती है**, माँगे गए की नहीं। Claude विफल हो और GPT-5.4 जवाब दे, तो उस request के लिए आप OpenRouter की GPT-5.4 दर चुकाते हैं।
- **fallback सिर्फ़ 5xx पर नहीं होता।** rate-limiting, provider downtime, context-length validation errors और content-moderation अस्वीकृति — सब अगले मॉडल पर ले जाते हैं। आखिरी वाली सबसे तीखी धार है — एक provider का “moderation” इनकार चुपचाप किसी ज़्यादा उदार provider पर भेज सकता है, जो आप चाहें या न चाहें। अपनी fallback सूची को ACL जितनी सावधानी से जाँचें।
- **आप `models` को `fallbacks` के साथ नहीं मिला सकते।** Anthropic-format Messages endpoint एक अलग `fallbacks` array इस्तेमाल करता है। एक ही request में दोनों keys भेजने पर 400 मिलता है। जो format आपका client बोलता है उसे चुनें और उसी पर टिके रहें।

---

## मार्च 2026 की LiteLLM supply-chain घटना: वास्तव में क्या करें

**24 मार्च 2026** को 10:39 UTC पर एक हमलावर ने LiteLLM के दो दुर्भावनापूर्ण PyPI releases — **v1.82.7 और v1.82.8** — प्रकाशित किए। उसने LiteLLM की CI/CD pipeline में चलने वाले security scanner **Trivy** के पहले हुए compromise के ज़रिए maintainer के PyPI credentials चुराए थे। PyPI ने 13:38 UTC (लगभग तीन घंटे बाद) पर packages को quarantine किया। उस अवधि में हज़ारों-हज़ार downloads हुए। payload persistence mechanism वाला एक infostealer था (एक `litellm_init.pth` फ़ाइल जो हर Python invocation पर चलती, credentials बटोरती और systemd backdoor लगाती थी)। इसका श्रेय **TeamPCP** नाम से ट्रैक किए जा रहे समूह को दिया जाता है, जिसने Trivy और Checkmarx KICS को भी compromise किया।

अगर आप किसी भी environment में LiteLLM चलाते हैं, तो इसे एक बार लागू करें और फिर अपनी platform playbook में रखें:

<Steps items={[
  {title: "ज्ञात-सुरक्षित version पर pin करें", body: "v1.82.6 और उससे पहले के साफ़ हैं। v1.83.0 और बाद के (LiteLLM की नई CI/CD v2 pipeline से प्रकाशित) साफ़ हैं। बीच का कुछ भी uninstall करें और environment को दूषित मानें। आधिकारिक Docker image (ghcr.io/berriai/litellm) compromise नहीं हुई थी — घटना केवल PyPI तक थी।"},
  {title: "persistence फ़ाइल जाँचें", body: "site-packages में litellm_init.pth खोजें। मिले तो मशीन को compromised मानें: env vars या disk पर मौजूद हर credential rotate करें (Anthropic, OpenAI, cloud, DB, SSH, K8s tokens) और systemd backdoor के लिए forensic scan करें।"},
  {title: "cosign से Docker image signatures सत्यापित करें", body: "v1.83.0-nightly से LiteLLM अपनी images sign करता है। rollout से पहले cosign से सत्यापन container स्तर पर इस घटना की पुनरावृत्ति पकड़ लेता है।"},
  {title: "प्रोडक्शन में pip install के बजाय container image चुनें", body: "Docker image हमले से बच गई; PyPI wheel नहीं। यह एक टिकाऊ संकेत है: API keys रखने वाली networked service के लिए pinned container चलाना साझा host पर pip से बने venv से ज़्यादा सुरक्षित है।"},
  {title: "outbound egress alerting जोड़ें", body: "malware models.litellm[.]cloud और checkmarx[.]zone से संपर्क करता था — दोनों वैध नहीं हैं। प्रोडक्शन LLM proxies पर egress allowlists इस तरह के हमले को जल्दी पकड़ लेती हैं।"},
]} />

बड़ा सबक “LiteLLM मत इस्तेमाल करो” नहीं है — सबक है “मानकर चलो कि आपके AI stack की हर dependency, security scanners समेत, हमले का ज़रिया हो सकती है।” versions pin करें, images sign करें, और gateway को ऐसे network segment में रखें जो केवल model providers तक पहुँचे।

<VerifyNote lastVerified="2026-07-27" source="https://docs.litellm.ai/blog/security-update-march-2026">
सुरक्षित-version मार्गदर्शन ऊपर की तारीख को LiteLLM की आधिकारिक incident पोस्ट और PyPI incident report से सत्यापित किया गया। प्रोडक्शन में LiteLLM इंस्टॉल या upgrade करने से पहले vendor के security पेज से मौजूदा सुरक्षित versions और बाद के CVEs दोबारा जाँचें।
</VerifyNote>

---

## अपनी स्थिति के लिए सही gateway चुनें

<Steps items={[
  {title: "कितने providers, और infra कौन चलाएगा?", body: "छोटी टीम के साथ एक-दो providers → gateway छोड़ें; सीधे SDK ठीक हैं। तीन या अधिक providers, या ऐसी टीम जहाँ 'key किसके पास है' मायने रखता है → gateway। DevOps और privacy ज़रूरतें हों तो LiteLLM या Portkey OSS self-host करें। किसी और से चलवाना हो तो OpenRouter (केवल hosted) या Vercel AI Gateway (अगर आप वहीं deploy करते हैं तो बढ़िया)।"},
  {title: "क्या virtual keys, budgets और टीम-वार खर्च चाहिए?", body: "हाँ → LiteLLM (native, परिपक्व) या Portkey (native, साथ में semantic caching)। नहीं → OpenRouter या Vercel AI Gateway हल्के हैं।"},
  {title: "क्या एक ही request में providers के बीच routing चाहिए?", body: "OpenRouter का models[] और Vercel AI Gateway के provider-options fallbacks सबसे छोटा रास्ता हैं। LiteLLM भी config में fallbacks: से यह करता है, पर उसका लिखना एक-लाइन array से ज़्यादा rules engine जैसा है।"},
  {title: "क्या Claude Code मुख्य उपभोक्ता है?", body: "तब LiteLLM काफ़ी आगे है — ANTHROPIC_BASE_URL + virtual-key pattern के लिए first-class docs वाला यह एकमात्र gateway है, इसलिए एक proxy के पीछे दस Claude Code users की टीम बस चलती है।"},
  {title: "क्या आप विनियमित / air-gapped हैं?", body: "केवल self-hosted: LiteLLM proxy container या npx @portkey-ai/gateway से Portkey OSS। proxy का egress केवल अधिकृत providers तक allowlist करें।"},
]} />

प्रोडक्शन में चलने वाले आम संयोजन:

- **अकेला dev / prototype:** सीधा OpenRouter। एक key, 300+ मॉडल, बस।
- **छोटी टीम, Claude-first:** Anthropic + एक fallback provider वाला LiteLLM proxy, हर engineer की virtual key, Redis prompt caching।
- **Vercel-native प्रोडक्ट:** AI SDK के साथ Vercel AI Gateway; दुर्लभ मॉडलों के लिए OpenRouter को `provider-options` fallback के रूप में जोड़ें।
- **विनियमित / EU:** VPC के अंदर self-hosted LiteLLM या Portkey OSS, आगे Presidio PII masking (redaction pattern के लिए [Claude + लोकल मॉडल](/docs/models/claude-plus-local-models) देखें)।
- **भारी दोहराव ट्रैफ़िक वाला AI प्रोडक्ट:** Portkey (Portkey की अपनी case studies के अनुसार chat जैसे workloads पर semantic caching से अक्सर 30–50% लागत घटती है — बड़े आँकड़ों पर भरोसा करने से पहले अपने ट्रैफ़िक पर जाँचें)।

---

## gateway क्या हल नहीं करता

gateways middleware हैं — वे बदलते हैं कि आप मॉडलों तक *कैसे* पहुँचते हैं, यह नहीं कि *कौन-सा* मॉडल सही है। दो चीज़ों पर अब भी असली मेहनत चाहिए:

- **Prompt portability।** Claude, GPT और Gemini एक ही prompt का अलग जवाब देते हैं, और system-prompt की परंपराएँ भी अलग हैं। gateway fallback provider के लिए आपका prompt नहीं बदलता — उसके लिए [मॉडलों के बीच prompts पोर्ट करना](/docs/models/porting-prompts-across-models) और [Cross-AI translation](/docs/prompting/cross-ai-translation) हैं।
- **Evals।** gateway एक ही request पर दो मॉडलों का A/B आसान बनाता है। पर वह यह नहीं बता सकता कि आपके अपने काम पर कौन वास्तव में बेहतर था। defaults बदलने से पहले असली eval चलाएँ ([Evals](/docs/power-user/evals) देखें)।

आम गलती है gateway लगाकर “multi-model” को पूरा मान लेना। gateway transport layer है; portability और evals product layer हैं।

---

<Quiz title="खुद को जाँचें" questions={[
  {q: "दो से ज़्यादा providers इस्तेमाल करने पर ऐप और model providers के बीच AI gateway रखने का मुख्य कारण क्या है?", options: ["frontier मॉडल सीधे की तुलना में gateway से सस्ते होते हैं", "gateway virtual keys, budgets, fallbacks और एकीकृत logging को हर provider के लिए N के बजाय एक implementation बना देता है", "gateway token generation को 20% से ज़्यादा तेज़ करता है"], answer: 1, explain: "gateway साझा ज़रूरतों (auth/virtual keys, budgets, fallback, logging, caching) को एक जगह समेटता है ताकि हर SDK के लिए दोबारा न बनानी पड़ें। यह आमतौर पर per-token लागत नहीं बदलता (OpenRouter का छोटा credit-खरीद शुल्क है; बाकी ज़्यादातर में token markup शून्य है) और मॉडल inference को तेज़ नहीं करता।"},
  {q: "आप ANTHROPIC_BASE_URL से Claude Code को LiteLLM proxy पर पॉइंट करते हैं। ANTHROPIC_AUTH_TOKEN क्या होना चाहिए?", options: ["Anthropic की root API key, जस की तस आगे भेजी हुई", "proxy की master key (admin credential)", "proxy द्वारा जारी virtual key, अनुमत मॉडलों तक सीमित और अपने budget के साथ"], answer: 2, explain: "आपको हर developer की virtual key चाहिए ताकि साझा Anthropic credentials को छुए बिना हर user को रद्द, budget और log कर सकें। master key केवल admin के लिए है और laptops पर कभी नहीं जानी चाहिए; असली Anthropic key proxy पर रहती है, developer मशीनों पर नहीं।"},
  {q: "पहला मॉडल विफल होने पर OpenRouter की fallback array अगले पर जाती है। इनमें से किस पर यह सचमुच trigger होती है?", options: ["केवल network 5xx errors पर", "5xx errors, rate limits, downtime, context-length errors और content-moderation अस्वीकृति पर", "केवल rate limits (429) पर"], answer: 1, explain: "OpenRouter moderation इनकार को भी fallback trigger मानता है, जो अक्सर चौंकाता है। सख्त provider से request चुपचाप ज़्यादा उदार provider पर जा सकती है। अपनी fallback सूची को ACL जितनी सावधानी से जाँचें।"},
  {q: "आपको प्रोडक्शन में LiteLLM इंस्टॉल करना है। मार्च 2026 की घटना के बाद कौन-से versions सुरक्षित हैं?", options: ["कोई भी version, PyPI ने सब साफ़ कर दिया है", "v1.82.6 और पहले के, या v1.83.0 और बाद के (v1.82.7 और v1.82.8 compromised हैं)", "केवल v2.0.0 के बाद के versions"], answer: 1, explain: "केवल v1.82.7 और v1.82.8 दुर्भावनापूर्ण थे (24 मार्च 2026 को लगभग 3 घंटे की अवधि में upload हुए, फिर PyPI ने quarantine किया)। v1.82.6 और पहले के साफ़ हैं; v1.83.0+ LiteLLM की नई CI/CD v2 pipeline से आते हैं और साफ़ हैं। आधिकारिक Docker image कभी प्रभावित नहीं हुई।"},
  {q: "आप Vercel पर अकेले dev हैं और एक दोपहर में Claude, GPT और Gemini आज़माना चाहते हैं। सबसे उपयुक्त?", options: ["Postgres और Redis के साथ self-hosted LiteLLM", "Vercel AI Gateway या OpenRouter — hosted, एक key, शून्य infra", "LangChain से अपना aggregator बनाना"], answer: 1, explain: "बिना ops बोझ वाले अकेले dev के लिए hosted gateway ही पूरी कहानी है। अगर आप पहले से वहाँ deploy करते हैं तो Vercel AI Gateway native है; OpenRouter सार्वभौमिक विकल्प है (एक key से 300+ मॉडल)। जब तक virtual keys और टीम-वार budgets न चाहिए, self-hosted LiteLLM ज़रूरत से ज़्यादा है।"},
]} />

<Flashcards title="AI gateways एक नज़र में" cards={[
  {front: "AI gateway (परिभाषा)", back: "आपके ऐप और model providers के बीच का middleware। एक request आकार, पीछे N providers, साथ में virtual keys, budgets, fallback, logging और caching।"},
  {front: "LiteLLM", back: "Self-hosted OSS proxy (या SDK)। मुफ़्त, 100+ providers, native virtual keys और budgets, ANTHROPIC_BASE_URL से बेहतरीन Claude Code integration। प्रोडक्शन में Postgres + Redis चाहिए।"},
  {front: "OpenRouter", back: "केवल hosted aggregator, 300+ मॉडलों के लिए एक key, ~5.5% credit-खरीद शुल्क, models[] array से first-class fallback। बिना ops वाले उन प्रोडक्ट्स के लिए सर्वश्रेष्ठ जहाँ user मॉडल चुनता है।"},
  {front: "Portkey", back: "OSS gateway (npx) या hosted cloud। 1ms से कम overhead, semantic caching, guardrails, canary। 'control panel' वाला नज़रिया।"},
  {front: "Vercel AI Gateway", back: "केवल hosted, token markup नहीं, Anthropic Messages + OpenAI Responses + OpenAI Chat Completions एकीकृत। Vercel deploys के लिए native।"},
  {front: "Virtual key", back: "gateway द्वारा जारी key जो अनुमत मॉडलों तक सीमित है, हर user का budget रखती है और provider key से स्वतंत्र रूप से रद्द हो सकती है। laptop को कभी master या root API key न दें।"},
  {front: "OpenRouter models[] fallback", back: "extra_body में क्रमबद्ध array; OpenRouter उसे क्रम से आज़माता है और जवाब देने वाले पहले मॉडल को लौटाता है। 5xx, rate limits, downtime, context errors और moderation इनकार पर trigger। भुगतान उसी मॉडल का जिसने वास्तव में जवाब दिया।"},
  {front: "LiteLLM v1.82.7/1.82.8 (मार्च 2026)", back: "supply-chain हमले (TeamPCP) से compromised PyPI releases। सुरक्षित: v1.82.6 और पहले के, या v1.83.0+। Docker image ghcr.io/berriai/litellm प्रभावित नहीं हुई। persistence फ़ाइल पकड़ने के लिए litellm_init.pth खोजें।"},
  {front: "gateway क्या ठीक नहीं करता", back: "Prompt portability (Claude / GPT / Gemini को अलग framing पसंद है) और evals (gateway A/B कर सकता है पर यह तय नहीं कर सकता कि आपके काम के लिए कौन-सा मॉडल बेहतर है)।"},
]} />

<Callout type="takeaways" items={[
  "AI gateway आपके ऐप और हर मॉडल के बीच का वह router है जिसकी कमी थी — इसका मक़सद virtual keys, budgets, fallback, logging और caching को हर provider के लिए N के बजाय एक implementation बनाना है",
  "पहले दो धुरियों पर चुनें: self-hosted बनाम hosted (LiteLLM/Portkey OSS बनाम OpenRouter/Vercel), और minimalist बनाम control-panel (OpenRouter/Vercel बनाम LiteLLM/Portkey)",
  "Claude Code का दमदार workflow: ANTHROPIC_BASE_URL को अपने LiteLLM proxy पर पॉइंट करें और हर developer को virtual key दें — टीम को साझा limits, logs और root Anthropic key छुए बिना एक क्लिक में revoke मिलता है",
  "OpenRouter की models[] array चुपचाप Claude → GPT → Gemini fallback का सबसे छोटा रास्ता है, पर ध्यान रहे कि moderation इनकार भी fallback trigger करते हैं — सूची को ACL की तरह जाँचें",
  "मार्च 2026 के LiteLLM supply-chain हमले के बाद v1.82.6 या पहले, या v1.83.0+ पर pin करें; pip के बजाय signed Docker image चुनें; proxy का egress allowlist करें",
  "gateway transport है, product नहीं — आप अब कितने भी मॉडलों तक पहुँच सकें, prompt portability और evals पर असली काम फिर भी चाहिए",
]} />

## स्रोत और आगे पढ़ें

- [LiteLLM — GitHub (BerriAI/litellm)](https://github.com/BerriAI/litellm) — source repo और मौजूदा release notes
- [LiteLLM Proxy — आधिकारिक docs](https://docs.litellm.ai/docs/simple_proxy) — install, config.yaml, virtual keys, budgets
- [LiteLLM के ज़रिए Claude Code — आधिकारिक quickstart](https://docs.litellm.ai/docs/tutorials/claude_responses_api) — ANTHROPIC_BASE_URL setup, सत्यापन curl, security notes
- [LiteLLM के Anthropic provider docs](https://docs.litellm.ai/docs/providers/anthropic) — समर्थित Claude मॉडल और विकल्प
- [Security Update: Suspected Supply Chain Incident (March 2026) — LiteLLM blog](https://docs.litellm.ai/blog/security-update-march-2026) — आधिकारिक incident पोस्ट, सुरक्षित versions, सुधार के कदम
- [Incident Report: LiteLLM/Telnyx supply-chain attacks — PyPI blog](https://blog.pypi.org/posts/2026-04-02-incident-report-litellm-telnyx-supply-chain-attack/) — PyPI की timeline और बचाव
- [LiteLLM compromised on PyPI — Datadog Security Labs](https://securitylabs.datadoghq.com/articles/litellm-compromised-pypi-teampcp-supply-chain-campaign/) — malware विश्लेषण (litellm_init.pth, egress domains)
- [OpenRouter — model fallbacks documentation](https://openrouter.ai/docs/guides/routing/model-fallbacks) — models[] array, triggers, billing नियम
- [OpenRouter — provider preferences](https://openrouter.ai/docs/features/provider-routing) — उन्नत routing controls
- [Portkey AI Gateway — आधिकारिक docs](https://portkey.ai/docs/product/ai-gateway) — semantic caching, guardrails, canary
- [Portkey Gateway — GitHub (OSS)](https://github.com/Portkey-AI/gateway) — self-host होने वाला open-source gateway
- [Vercel AI Gateway — आधिकारिक docs](https://vercel.com/docs/ai-gateway) — models, providers, BYOK, observability
- [Vercel AI Gateway — Anthropic Messages API compatibility](https://vercel.com/docs/ai-gateway/sdks-and-apis/anthropic-messages-api) — Vercel AI Gateway के ज़रिए Anthropic SDK का उपयोग

इस साइट पर संबंधित: [.pth Backdoor: LiteLLM 1.107.0](/docs/security/pth-backdoor-litellm-supply-chain) — **अक्टूबर 2026** का दूसरा compromise, दोनों के पीछे का `.pth` mechanism, और gateway पर response-body logging क्यों credential store बन जाती है · [Model Routing Patterns](/docs/models/model-routing-patterns) — आपके gateway द्वारा चलाए जाने वाले *patterns* की संपादकीय गाइड · [Claude + लोकल मॉडल: Hybrid Patterns](/docs/models/claude-plus-local-models) · [मॉडलों के बीच prompts पोर्ट करना](/docs/models/porting-prompts-across-models) · [Cross-AI translation](/docs/prompting/cross-ai-translation) · [Evals](/docs/power-user/evals) · [अलग-अलग providers पर AI की लागत](/docs/models/what-ai-costs-across-providers) · [Gray-market AI proxies ("Poison Claude")](/docs/security/gray-market-ai-proxies) — वही routing mechanism, हथियार के रूप में


## आगे

- [लोकल कोडिंग एजेंट (और वे Claude के साथ कैसे जोड़ी बनाते हैं)](/docs/models/local-coding-agents)
- [.pth Backdoor: LiteLLM 1.107.0 और आपके import से पहले चलने वाला कोड](/docs/security/pth-backdoor-litellm-supply-chain) — प्रोडक्शन में gateway चलाने से पहले पढ़ें कि 2026 में दो बार क्या हुआ और कौन-से controls वास्तव में टिके

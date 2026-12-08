# MCP और टूल्स से जुड़ना

> Source: https://derob98.github.io/ailmanac/hi/docs/api/mcp · AILmanac (CC BY 4.0) · last verified 2026-11-30

Messages API से सीधे रिमोट MCP सर्वर कॉल करें — रिक्वेस्ट का आकार, allowlist और denylist, deferred loading, और वे सीमाएँ जो प्रोडक्शन में चुभती हैं।

<LevelBadge level="advanced" />

**Model Context Protocol (MCP)** AI को बाहरी टूल्स और डेटा से जोड़ने का खुला मानक है। API पर आपको कोई MCP क्लाइंट चलाने की ज़रूरत ही नहीं: **MCP connector** से आप अपनी रिक्वेस्ट में एक रिमोट सर्वर का नाम देते हैं और Claude सामान्य agent loop के भीतर उसके टूल्स कॉल करता है। रिक्वेस्ट के दो फ़ील्ड पूरी इंटीग्रेशन लेयर की जगह ले लेते हैं।

<Callout type="objectives" items={[
  "कब MCP connector हाथ से परिभाषित टूल्स से बेहतर है — और कब नहीं",
  "रिक्वेस्ट का सटीक आकार: कनेक्शन के लिए mcp_servers, पॉलिसी के लिए mcp_toolset",
  "Allowlist, denylist और प्रति-टूल कॉन्फ़िग — और तीनों कॉन्फ़िग परतें कैसे मिलती हैं",
  "वे response blocks जिन्हें संभालना ज़रूरी है: mcp_tool_use और mcp_tool_result",
  "असली सीमाएँ: सिर्फ़ HTTPS, सिर्फ़ टूल्स, प्लेटफ़ॉर्म की कमियाँ, और कोई ZDR कवरेज नहीं",
]} />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/agents-and-tools/mcp-connector">
Connector बीटा में है और उसका header बदलता रहता है: `mcp-client-2025-11-20` हर उस प्लेटफ़ॉर्म पर काम करता है जहाँ connector है, नया `mcp-client-2026-09-15` उनमें से दो पर tool-list pinning जोड़ता है, और `mcp-client-2025-04-04` **deprecated** है। फ़ील्ड के नाम, प्लेटफ़ॉर्म उपलब्धता और बीटा स्थिति बदलती रहती हैं — शिप करने से पहले आधिकारिक पेज और [modelcontextprotocol.io](https://modelcontextprotocol.io) पर पुष्टि करें।
</VerifyNote>

:::info[नीचे का प्रोटोकॉल अभी-अभी बदला है]
MCP ने खुद लॉन्च के बाद का अपना सबसे बड़ा संशोधन जारी किया है — **stateless [2026-07-28 spec](/docs/api/mcp-2026-07-28-stateless)** — और अपना पहला आधिकारिक extension, **[MCP Apps](/docs/api/mcp-apps-interactive-uis)**, जिससे सर्वर एक sandboxed HTML UI दे सकता है जिसे क्लाइंट टूल कॉल के भीतर रेंडर कर सके। इस पेज पर connector की रिक्वेस्ट का आकार अपरिवर्तित है; जो बदल रहा है वे *सर्वर* हैं जिनसे आप जुड़ते हैं।
:::

## MCP बनाम हाथ से परिभाषित टूल्स

| | [टूल उपयोग](/docs/api/tool-use) (कस्टम) | MCP connector |
|---|---|---|
| आप क्या परिभाषित करते हैं | हर टूल का schema, और उसे आप ही चलाते हैं | ऐसे सर्वर से कनेक्शन जो टूल्स *प्रकाशित* करता है |
| टूल कौन चलाता है | आपका कोड, आपके loop में | Anthropic की तरफ़ से रिमोट सर्वर कॉल होता है |
| किसके लिए बेहतर | आपके ऐप के कुछ खास functions | मौजूदा इंटीग्रेशन दोबारा इस्तेमाल करना (GitHub, डेटाबेस, ब्राउज़र, SaaS) |
| Auth | आपका कोड | एक OAuth bearer token जो आप हर सर्वर के लिए देते हैं |

दोनों साथ रह सकते हैं। अपने ऐप के खास टूल्स सीधे परिभाषित करें, और तैयार क्षमताएँ MCP से लाएँ।

```mermaid
flowchart LR
  A[Your request] --> B["mcp_servers<br/>where + auth"]
  A --> C["tools: mcp_toolset<br/>which tools, how"]
  B --> D[Claude calls the server]
  C --> D
  D --> E["mcp_tool_use +<br/>mcp_tool_result blocks"]
```

## रिक्वेस्ट का आकार

दो हिस्से हैं, और जानबूझकर अलग रखे गए हैं: **`mcp_servers`** बताता है *सर्वर कहाँ है और authenticate कैसे करें*; `tools` array की **`mcp_toolset`** एंट्री बताती है *आप उसके कौन-से टूल्स किस तरह उपलब्ध कराना चाहते हैं*।

<Steps items={[
  {title: "बीटा header भेजें", body: "anthropic-beta: mcp-client-2025-11-20 — इसके बिना mcp_servers फ़ील्ड स्वीकार नहीं होता। SDKs में यह beta.messages.create कॉल की betas list है।"},
  {title: "mcp_servers में सर्वर घोषित करें", body: "उसे type url, एक https url और एक अनूठा name दें। अगर सर्वर को OAuth चाहिए तो authorization_token जोड़ें — OAuth flow आप खुद चलाते हैं और मिला access token पास करते हैं।"},
  {title: "tools में मेल खाता mcp_toolset जोड़ें", body: "mcp_server_name को वही नाम दें जो आपने अभी इस्तेमाल किया। और कोई कॉन्फ़िग न हो तो उस सर्वर का हर टूल डिफ़ॉल्ट के साथ चालू रहता है।"},
  {title: "नए response blocks संभालें", body: "Claude के जवाब में mcp_tool_use और mcp_tool_result content blocks हो सकते हैं। उन्हें टूल blocks की तरह रेंडर या लॉग करें — यह न मानें कि response सादा टेक्स्ट है।"},
]} />

<PromptCard title="न्यूनतम MCP connector कॉल (cURL)">{`curl https://api.anthropic.com/v1/messages \\
  -H "Content-Type: application/json" \\
  -H "X-API-Key: $ANTHROPIC_API_KEY" \\
  -H "anthropic-version: 2023-06-01" \\
  -H "anthropic-beta: mcp-client-2025-11-20" \\
  -d '{
    "model": "MODEL_ID",
    "max_tokens": 1000,
    "messages": [{"role": "user", "content": "What tools do you have available?"}],
    "mcp_servers": [
      {"type": "url", "url": "https://example.com/sse", "name": "example-mcp", "authorization_token": "YOUR_TOKEN"}
    ],
    "tools": [
      {"type": "mcp_toolset", "mcp_server_name": "example-mcp"}
    ]
  }'`}</PromptCard>

:::tip[मॉडल को कभी hard-code न करें]
ऊपर `MODEL_ID` जानबूझकर placeholder है। मौजूदा ID [वर्तमान मॉडल और कीमतें](/docs/whats-new/models-and-pricing) से पढ़ें और कॉन्फ़िग में रखें, ताकि मॉडल अपग्रेड एक लाइन का बदलाव रहे।
:::

API सख़्त जोड़ी लागू करता है: `mcp_servers` के हर सर्वर का संदर्भ **ठीक एक** toolset से होना चाहिए, और हर toolset का `mcp_server_name` किसी घोषित सर्वर से मेल खाना चाहिए। बेमेल होने पर validation error आता है, चुपचाप कुछ न होना नहीं।

## चुनें कि Claude वास्तव में क्या कर सके

ज़्यादातर इंटीग्रेशन यहीं गलती करते हैं। toolset एक `default_config` लेता है जो हर टूल पर लागू होता है, और `configs` जिसमें प्रति-टूल overrides होते हैं। प्राथमिकता, ऊँची से नीची: **प्रति-टूल `configs` → सेट-स्तर का `default_config` → सिस्टम डिफ़ॉल्ट**।

**Denylist** — सब चालू करें, फिर ख़तरनाक वाले बंद करें। तब ठीक है जब आपको व्यापकता चाहिए पर कोई destructive write नहीं:

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "calendar-mcp",
  "configs": {
    "delete_all_events": { "enabled": false },
    "share_calendar_publicly": { "enabled": false }
  }
}
```

**Allowlist** — डिफ़ॉल्ट रूप से बंद करें, फिर बचने वालों के नाम दें। यह least-privilege रवैया है, और डिफ़ॉल्ट रूप से यही अपनाना चाहिए:

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "calendar-mcp",
  "default_config": { "enabled": false },
  "configs": {
    "search_events": { "enabled": true },
    "create_event": { "enabled": true }
  }
}
```

:::warning[Denylist सिर्फ़ वही रोकती है जो आपने सोचा था]
सर्वर टूल्स जोड़ सकते हैं। Denylist आपके लिखने के बाद आए हर टूल को चुपचाप अनुमति दे देती है; allowlist उन्हें चुपचाप *अनदेखा* करती है। ग्राहक डेटा या पैसे को छूने वाली किसी भी चीज़ के लिए allowlist रखें। यह भी ध्यान दें कि `configs` में ऐसे टूल का नाम देना जो सर्वर पर है ही नहीं, backend पर warning लॉग करता है पर error **नहीं** देता — यानी allowlist की एक टाइपो चुपचाप उस टूल को बंद कर देती है जिसे आप चालू करना चाहते थे। सर्वर की live tool list से जाँचें।
:::

### टूल सूची को pin करें

Allowlist *नामों* को नियंत्रित करती है। वह सर्वर को पहले से अनुमत टूल का description या schema दोबारा लिखने से नहीं रोकती। इसके लिए Claude API या Claude Models on Google Cloud (Anthropic managed) पर `mcp-client-2025-11-20` की **जगह** `mcp-client-2026-09-15` बीटा header भेजें (इसमें पुराने वाले की हर चीज़ शामिल है)।

इसके साथ, जब API किसी सर्वर से उसके टूल्स पूछता है, तो response एक `mcp_tool_listing` block से शुरू होता है जो दर्ज करता है कि क्या वापस आया। assistant message को बिना बदले वापस भेजें, header भेजते रहें, और बाद की रिक्वेस्ट उसी दर्ज सूची को दोबारा इस्तेमाल करती हैं। इसे खुद pin करने के लिए block के `tools` को toolset में कॉपी करें:

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "example-mcp",
  "tools": [
    {
      "name": "echo",
      "description": "Returns the text it receives.",
      "input_schema": { "type": "object", "properties": { "text": { "type": "string" } }, "required": ["text"] }
    }
  ]
}
```

तब API सर्वर से उसके टूल्स पूछता ही नहीं; Claude को ठीक वही एंट्रियाँ मिलती हैं, जिनके ऊपर `default_config` और `configs` लागू होते हैं।

:::caution[यह आपके text block को खिसका देता है]
इस header के साथ `content[0]` एक `mcp_tool_listing` block हो सकता है। जो कोड पहले block को जवाब मानकर पढ़ता है, उसे इसे छोड़ना होगा।
:::

## schemas को अपने context से बाहर रखें

हर चालू टूल का description रिक्वेस्ट के साथ जाता है, इसलिए भारी catalog हर turn पर टैक्स लगाता है। Connector का जवाब है `defer_loading: true`: description शुरुआती context से बाहर रहता है, और Claude ज़रूरत पड़ने पर Tool Search Tool से उसे लाता है।

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "calendar-mcp",
  "default_config": { "defer_loading": true },
  "configs": {
    "search_events": { "defer_loading": false }
  }
}
```

इसे ऐसे पढ़ें: *उस एक टूल को छोड़कर जिससे यह काम शुरू होता है, बाकी सब को defer करो*। toolset `cache_control` भी स्वीकार करता है, ताकि स्थिर catalog हर turn पर दोबारा बिल होने के बजाय [prompt caching](/docs/api/prompt-caching) breakpoint के पीछे रहे। इसके पीछे के आँकड़े — और यह कि टूल्स defer करने से selection accuracy घटने के बजाय *बढ़ी* क्यों — [MCP का token टैक्स](/docs/claude-code/mcp-token-cost) में देखें। जब context को definitions नहीं बल्कि *results* भर रहे हों, तो [Programmatic Tool Calling](/docs/api/programmatic-tool-calling) अपनाएँ।

## वापस क्या आता है

दो content-block प्रकार जिन्हें संभालना ज़रूरी है (साथ में `mcp-client-2026-09-15` header पर `mcp_tool_listing`, [ऊपर देखें](#टूल-सूची-को-pin-करें)):

```json
{ "type": "mcp_tool_use", "id": "mcptoolu_...", "name": "echo",
  "server_name": "example-mcp", "input": { "param1": "value1" } }

{ "type": "mcp_tool_result", "tool_use_id": "mcptoolu_...", "is_error": false,
  "content": [ { "type": "text", "text": "Hello" } ] }
```

use block के `server_name` पर ध्यान दें: कई सर्वर जुड़े हों तो इसी से आप किसी कॉल का स्रोत पहचानते हैं — लॉगिंग और यह debug करने के लिए ज़रूरी कि कौन-सा इंटीग्रेशन गड़बड़ कर रहा है। और `is_error` एक फ़ील्ड है, exception नहीं: विफल MCP टूल एक *result* के रूप में लौटता है, इसलिए आपके loop को सफलता मान लेने के बजाय उसे जाँचना होगा।

## चुभने वाली सीमाएँ

<Callout type="warning" items={[
  "सिर्फ़ टूल्स। MCP spec में से connector फ़िलहाल tool calls सपोर्ट करता है — prompts या resources नहीं। वे चाहिए? अपना क्लाइंट चलाएँ और SDK के MCP helpers इस्तेमाल करें।",
  "सिर्फ़ रिमोट HTTPS। सर्वर HTTP (Streamable HTTP या SSE transports) पर सार्वजनिक रूप से पहुँच योग्य होना चाहिए। लोकल stdio सर्वर इस तरह नहीं जुड़ सकता — यह काम Claude Code और डेस्कटॉप ऐप्स करते हैं।",
  "प्लेटफ़ॉर्म की कमियाँ। Messages API connector Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed) और Microsoft Foundry पर बीटा में है। Amazon Bedrock और Google-managed Claude on Google Cloud सूची में नहीं हैं। नया mcp-client-2026-09-15 header सिर्फ़ Claude API और Google Cloud (Anthropic managed) पर स्वीकार होता है।",
  "Zero-data-retention नहीं। MCP सर्वरों के साथ आदान-प्रदान हुआ डेटा — टूल definitions और execution results — मानक retention के तहत आता है, ZDR के तहत नहीं।",
  "OAuth आपकी ज़िम्मेदारी है। API एक authorization_token लेता है; उसे पाना और expire होने से पहले refresh करना आपका काम है।",
]} />

## एक ही मानक, तीन सतहें

- **API** (यह पेज) — connector के ज़रिए URL से रिमोट सर्वर।
- **[Claude Code](/docs/claude-code/mcp)** — आपके dev sessions में लोकल और रिमोट सर्वर।
- **[ऐप्स](/docs/claude-app/connectors)** — Connectors MCP पर चलते हैं।

प्रोटोकॉल एक बार सीखें; वह हर जगह काम आता है। फ़र्क़ सिर्फ़ wiring का है।

## भरोसा

:::warning[MCP सर्वर यानी कोड और access]
सिर्फ़ भरोसेमंद सर्वर जोड़ें, allowlist से उन्हें least privilege तक सीमित करें, और याद रखें कि सर्वर का लौटाया content अविश्वसनीय input है जिसमें [prompt injection](/docs/security/prompt-injection) हो सकता है। थर्ड-पार्टी सर्वर जोड़ने से पहले उनकी समीक्षा करें — [थर्ड-पार्टी कोड की समीक्षा](/docs/security/reviewing-third-party-code) और [MCP सर्वर सुरक्षित करना](/docs/security/securing-mcp-servers)।
:::

<Flashcards title="MCP connector की शब्दावली" cards={[
  {front: "MCP connector", back: "अपना MCP क्लाइंट रखे बिना Messages API से सीधे रिमोट MCP सर्वर कॉल करना।"},
  {front: "mcp_servers", back: "कनेक्शन रखने वाला रिक्वेस्ट फ़ील्ड: type, https url, अनूठा name, वैकल्पिक authorization_token।"},
  {front: "mcp_toolset", back: "tools array की एक एंट्री जो बताती है कि सर्वर के कौन-से टूल्स कैसे चालू हैं। mcp_server_name से सर्वर की ओर इशारा करती है।"},
  {front: "default_config बनाम configs", back: "पूरे सेट के डिफ़ॉल्ट बनाम प्रति-टूल overrides। configs, default_config पर भारी पड़ता है, और वह सिस्टम डिफ़ॉल्ट पर।"},
  {front: "defer_loading", back: "जब तक Claude खोज न करे, टूल का description शुरुआती context से बाहर रखता है — फूले हुए tool catalog का इलाज।"},
  {front: "tool result पर is_error", back: "विफल MCP टूल is_error true वाला result block लौटाता है — exception नहीं। अपने loop में इसे जाँचें।"},
]} />

<Quiz title="खुद को परखें" questions={[
  {q: "आप चाहते हैं कि Claude कैलेंडर सर्वर से सिर्फ़ search_events और create_event इस्तेमाल करे। toolset का सही आकार क्या है?", options: ["सर्वर definition पर allowed_tools array में उन्हें लिखें", "default_config.enabled को false करें, फिर configs में उन दोनों को चालू करें", "बाकी हर टूल पर defer_loading true करें"], answer: 1, explain: "allowed_tools deprecated mcp-client-2025-04-04 header का हिस्सा है। मौजूदा versions में allowlist बनाने के लिए default_config में डिफ़ॉल्ट रूप से बंद करते हैं और configs में खास टूल्स चालू करते हैं। defer_loading context की लागत पर असर डालता है, अनुमति पर नहीं।"},
  {q: "एक MCP tool call विफल होती है। वह कहाँ दिखती है?", options: ["Messages रिक्वेस्ट पर HTTP error के रूप में", "is_error true वाले mcp_tool_result content block के रूप में", "response चुपचाप tool call को छोड़ देता है"], answer: 1, explain: "विफलताएँ response के अंदर is_error true वाले result block के रूप में लौटती हैं। सफलता मान लेने वाला कोड विफल कॉल को खुशी-खुशी तथ्य की तरह दिखा देगा।"},
  {q: "आपको Claude से एक लोकल stdio सर्वर के MCP resources पढ़वाने हैं। क्या connector यह कर सकता है?", options: ["हाँ — mcp_servers में type को stdio करें", "नहीं — connector सिर्फ़ रिमोट HTTPS और tool calls के लिए है; SDK के MCP helpers के साथ अपना क्लाइंट चलाएँ", "हाँ, पर सिर्फ़ Bedrock पर"], answer: 1, explain: "Connector सार्वजनिक रूप से पहुँच योग्य HTTPS सर्वरों पर tool calls सपोर्ट करता है। लोकल stdio सर्वर, MCP prompts और MCP resources के लिए आपका अपना क्लाइंट चाहिए, जिसके लिए SDKs helpers देते हैं।"},
  {q: "आपका tool catalog चार सर्वरों में फैला है और हर turn पर context window पर हावी रहता है। सबसे सस्ता पहला कदम?", options: ["बड़े context वाले मॉडल पर जाएँ", "default_config.defer_loading true करें और सिर्फ़ उन टूल्स को un-defer करें जिनसे काम शुरू होता है", "काम को चार अलग रिक्वेस्ट में बाँटें"], answer: 1, explain: "Deferred loading तब तक descriptions को context से बाहर रखता है जब तक Claude उन्हें खोजे नहीं। यह कोई क्षमता खोए बिना प्रति-turn schema टैक्स घटाता है — और अक्सर tool selection भी सुधारता है, क्योंकि context में कम टूल्स की भीड़ होती है।"},
]} />

<Callout type="takeaways" items={[
  "Connector एक MCP क्लाइंट की जगह दो रिक्वेस्ट फ़ील्ड देता है — पर सिर्फ़ रिमोट HTTPS सर्वरों के लिए, और सिर्फ़ tool calls के लिए।",
  "mcp_servers कनेक्शन है; tools में mcp_toolset पॉलिसी है। हर सर्वर की जोड़ी ठीक एक toolset से होनी चाहिए।",
  "Allowlist (default_config.enabled false और स्पष्ट configs) denylist से बेहतर है: बाद में सर्वर पर जुड़े टूल्स अनदेखे रहते हैं, अनुमत नहीं होते।",
  "जब tool schemas context window खाने लगें, तो defer_loading और cache_control आपके औज़ार हैं।",
  "mcp_tool_use और mcp_tool_result blocks संभालें — is_error सहित, जो एक फ़ील्ड है, exception नहीं।",
  "शिप करने से पहले बीटा header जाँचें: mcp-client-2025-11-20 हर उस जगह काम करता है जहाँ connector है, mcp-client-2026-09-15 दो प्लेटफ़ॉर्म पर tool-list pinning जोड़ता है, mcp-client-2025-04-04 deprecated है।",
]} />

## स्रोत और आगे पढ़ें

- [MCP connector — Anthropic docs](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector) — फ़ील्ड का आधिकारिक संदर्भ और migration guide।
- [Model Context Protocol specification](https://modelcontextprotocol.io) — खुद खुला मानक, authorization सहित।

## आगे

- [टूल उपयोग / Function Calling](/docs/api/tool-use)
- [API पर agents बनाना](/docs/api/building-agents)
- [MCP का token टैक्स](/docs/claude-code/mcp-token-cost)
- [अपना पहला MCP सर्वर बनाएँ और जोड़ें](/docs/walkthroughs/first-mcp-server)
- [MCP कॉन्फ़िग बिल्डर](/docs/tools/mcp-config-builder)

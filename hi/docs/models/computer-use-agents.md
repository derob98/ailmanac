# कंप्यूटर-उपयोग एजेंटों की तुलना

> Source: https://derob98.github.io/ailmanac/hi/docs/models/computer-use-agents · AILmanac (CC BY 4.0) · last verified 2026-11-30

Claude, GPT और Gemini अब सब स्क्रीन चला सकते हैं — पर हर एक का action space, निर्देशांक अनुबंध और सुरक्षा गेट अलग है। असल में क्या टूटता है, और ऐसा loop कैसे बनाएँ जो उसे झेल सके।

<LevelBadge level="advanced" />

अब हर बड़ी लैब ऐसा मॉडल देती है जो स्क्रीन देखकर उस पर क्लिक कर सकता है। Anthropic का computer use टूल, OpenAI का `computer` टूल और Google का `computer_use` टूल एक ही आकार की समस्या हल करते हैं — स्क्रीनशॉट लो, action तय करो, उसे चलाओ, फिर स्क्रीनशॉट लो — और तीनों *एक-दूसरे से wire स्तर पर ऐसे असंगत हैं कि यह तब तक पता नहीं चलता जब तक आपके क्लिक 40 पिक्सल इधर-उधर न गिरने लगें*।

यह पेज harness-स्तर की गाइड है, leaderboard नहीं। Leaderboard हर महीने बदलता है; नीचे बताए failure modes पहले preview से अब तक वही हैं।

:::caution[संबंधित सुरक्षा पठन]
जब एजेंट जो स्क्रीन चलाता है वह *ब्राउज़र* हो, तो एजेंट उस सीमा के भी ऊपर पहुँच जाता है जिस पर वेब 30 साल से भरोसा करता आया है — Atlas, Comet, Gemini in Chrome और Claude for Chrome पर UW के निष्कर्षों के लिए [Agentic browsers same-origin policy तोड़ते हैं](/docs/security/agentic-browsers-same-origin) देखें।
:::

:::tip[संबंधित पैटर्न]
*साझा-लॉगिन* वाले रूप में — ऐसा एजेंट जो [ego lite](/docs/models/browser-agents-shared-login) और उसके ego-browser skill के ज़रिए आपकी cookies विरासत में लिए असली Chromium सेशन चलाता है — ऊपर वाला loop सिमटकर हर turn में एक JavaScript वाले मॉडल में बदल जाता है और सुरक्षा स्थिति उलट जाती है (डिज़ाइन से ही एजेंट के पास आपके अधिकार होते हैं)।
:::

<Callout type="objectives" items={[
  "वह agent loop समझना जो तीनों प्रदाता साझा करते हैं — और वे तीन जगहें जहाँ वे अलग होते हैं",
  "निर्देशांक वाली वह बग ठीक करना जो ज़्यादातर पहली कोशिशें तोड़ती है (Retina, downscaling और इमेज आकार सीमाएँ)",
  "हर प्रदाता का सुरक्षा गेट जानना, क्योंकि वह protocol का हिस्सा है, वैकल्पिक add-on नहीं",
  "OSWorld को ईमानदारी से पढ़ना: मानव baseline का असली अर्थ क्या है",
  "reasoning effort सही चुनना — सबसे सस्ती सेटिंग वह नहीं जो आप सोचेंगे",
]} />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool">
इस क्षेत्र में मॉडल के नाम, beta headers, पिक्सल सीमाएँ और benchmark स्कोर तेज़ी से बदलते हैं। Anthropic के `computer_toolset_20260801` को किसी beta header की ज़रूरत नहीं, जबकि उसके पुराने `computer_2025…` टूल संस्करण अब भी beta में हैं। नीचे दी गई *कार्यप्रणाली* टिकाऊ है; रिलीज़ से पहले कोई भी विशिष्ट संख्या, header या model id Sources में दिए प्रदाता दस्तावेज़ों से दोबारा जाँचें।
</VerifyNote>

## वह loop जो सब साझा करते हैं

ब्रांडिंग हटा दें तो तीनों एक ही state machine हैं:

<Steps items={[
  {title: "कार्य और एक स्क्रीनशॉट भेजें", body: "मॉडल को आपका निर्देश और मौजूदा स्क्रीन की इमेज मिलती है। कुछ प्रदाता मौजूदा URL या हाल के actions का छोटा इतिहास भी चाहते हैं।"},
  {title: "मॉडल action लौटाता है, परिणाम नहीं", body: "(x, y) पर क्लिक करो। यह टाइप करो। यहाँ scroll करो। यह आपके कोड से कुछ करवाने का अनुरोध है — मॉडल खुद मशीन को छू नहीं सकता।"},
  {title: "आपका harness उसे चलाता है", body: "यह आपकी ज़िम्मेदारी है। Anthropic साफ़ कहता है: टूल आपके application को चलाना होगा; Claude उसे सीधे नहीं चला सकता। स्क्रीनशॉट लेना, माउस और कीबोर्ड आप implement करते हैं।"},
  {title: "फिर स्क्रीनशॉट लें और वापस दें", body: "नई स्क्रीन tool result के रूप में वापस जाती है। मॉडल अपने action का नतीजा देखता है — पूरा feedback signal यही है।"},
  {title: "तब तक दोहराएँ जब तक कोई action न लौटे", body: "समाप्ति का संकेत किसी और action अनुरोध का न होना है, 'done' flag नहीं। आपके loop को अपनी step सीमा और अटकाव पहचान चाहिए।"},
]} />

वह नतीजा जो लोग चूक जाते हैं: **दुनिया के बारे में मॉडल की एकमात्र अनुभूति वह इमेज है जो आप भेजते हैं।** नीचे की हर विफलता असल में उस इमेज की, या उससे निकलने वाले निर्देशांक क्षेत्र की विफलता है।

## तीनों कहाँ अलग होते हैं

अंतर यह नहीं कि "कौन ज़्यादा होशियार है"। अंतर *अनुबंध* का है।

| | Anthropic (Claude) | OpenAI (GPT) | Google (Gemini) |
|---|---|---|---|
| **Action space** | 17 डेस्कटॉप primitives, हर एक `computer_toolset_20260801` का अपना member tool: `screenshot`, `zoom`, `left_click`, `left_click_drag`, `type`, `key`, `scroll`, `hold_key`, `wait`… | संरचित UI actions: `click`, `double_click`, `scroll`, `type`, `keypress`, `drag`, `move`, `wait`, `screenshot` | हर environment के लिए एक सेट: browser में `navigate`, `go_back`, `go_forward` जुड़ते हैं; mobile में `open_app`, `list_apps`, `long_press`; desktop में OS-स्तर के माउस और कीबोर्ड कमांड |
| **निर्देशांक** | आपके लौटाए स्क्रीनशॉट के पिक्सल। toolset display के आयाम नहीं लेता | पिक्सल; स्क्रीनशॉट छोटा करें तो निर्देशांक वापस आप map करते हैं | स्क्रीन का आकार जो भी हो, **1000×1000 grid पर normalized** (हर अक्ष पर 0–999)। हर action में `intent` field भी होता है |
| **Loop की plumbing** | अक्सर एक turn में कई `tool_use` blocks; क्रम से चलाएँ, **हर एक** का जवाब दें, `toolset_name` वापस भेजें | क्रमबद्ध `actions` array वाला `computer_call` → `call_id` से जुड़ा `computer_call_output`; `previous_response_id` इतिहास ढोता है, दोबारा भेजना नहीं पड़ता | Function call → नए स्क्रीनशॉट के साथ `function_result` |
| **सुरक्षा गेट** | टूल जो लौटाता है उसे injection classifiers अपने-आप जाँचते हैं | `pending_safety_checks` जिन्हें आपको स्पष्ट रूप से स्वीकार करना होता है | policy श्रेणियों वाला `safety_decision` |
| **सबसे मज़बूत क्षेत्र** | सामान्य डेस्कटॉप / OS-स्तर का नियंत्रण | डेस्कटॉप और browser, साथ में code-execution का रास्ता | Browser, Android mobile और desktop, हर request में चुना जाता है |

Architecture का फ़ैसला action space वाली पंक्ति करती है। Google के browser और mobile सेट **semantic** हैं — `go_back` ऐसी अवधारणा है जिसे मॉडल नाम लेकर कह सकता है। Anthropic का computer use **यांत्रिक** है — पीछे जाने के लिए मॉडल को back बटन ढूँढकर क्लिक करना होगा, या सही key combination दबाना होगा। Semantic actions वहीं होते हैं जहाँ environment उन्हें परिभाषित करे; यांत्रिक primitives कहीं भी चलते हैं। (जो काम वेबपेजों के भीतर ही रहता है, उसके लिए Anthropic अब अलग [browser use टूल](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool) सुझाता है, जिसके members सीधे पेज पर काम करते हैं।)

इसलिए: computer-use एजेंट को एक प्रदाता से दूसरे पर ले जाना मॉडल बदलना **नहीं** है। यह harness का action executor दोबारा लिखना है। बजट उसी हिसाब से रखें। (वही सबक जो [Coding Agent CLIs की तुलना](/docs/models/coding-agent-clis-compared) में है: आप असल में मॉडल से नहीं, harness से बँधते हैं।)

## निर्देशांक की वह बग जो आपका पहला हफ़्ता खा जाती है

इस पेज की सबसे कीमती बात यही है, क्योंकि लगभग हर कोई इसमें फँसता है और लक्षण ऐसा लगता है कि "मॉडल क्लिक करने में खराब है"।

**वह क्लिक करने में खराब नहीं है। आपकी इमेज और आपका निर्देशांक क्षेत्र मेल नहीं खाते।**

तीन स्वतंत्र कारण, जो एक-दूसरे पर जुड़ते जाते हैं:

### 1. Retina / HiDPI आपकी इमेज दोगुनी कर देता है

macOS के Retina डिस्प्ले device pixel ratio 2 पर स्क्रीनशॉट लेते हैं — इमेज का resolution स्क्रीन के logical निर्देशांकों से *दोगुना* होता है। उसे वैसे ही भेजें तो मॉडल 2880 चौड़ी इमेज पर सोचता है जबकि आपका click executor 1440 चौड़े logical points में। हर क्लिक लगातार, एक ही दिशा में, लगभग आधी जगह पर गिरता है।

उपाय: भेजने से पहले 2 से छोटा करें, **या** मॉडल के लौटाए निर्देशांक आधे करें। दोनों नहीं।

### 2. बहुत बड़ी इमेज: नए toolset पर अस्वीकार, बाकी जगह चुपचाप छोटी

मॉडलों की इमेज आकार सीमाएँ होती हैं — और वे *एक ही लैब के मॉडलों के बीच भी* अलग होती हैं। Claude Opus 4.7 और बाद के मॉडल, जिनमें `computer_toolset_20260801` वाले सभी शामिल हैं, लंबी भुजा पर **2,576 पिक्सल** तक *और* कुल **4,784 visual tokens** (`⌈width / 28⌉ × ⌈height / 28⌉`, लगभग 3.75 megapixels) स्वीकार करते हैं। पुराने Claude मॉडल **1,568 पिक्सल** और लगभग 1.15 megapixels लेते हैं। दोनों सीमाएँ जाँचें: स्क्रीनशॉट लंबी भुजा की कसौटी पास करके भी कुल token सीमा पार कर सकता है।

सीमा से ऊपर क्या होगा, यह अब टूल पर निर्भर है:

- **`computer_toolset_20260801` ज़ोर से fail होता है।** API आपके लिए इमेज छोटी नहीं करता; बहुत बड़ा स्क्रीनशॉट या zoom इमेज validation error के साथ अस्वीकार होता है।
- **बाकी जगह जाल खामोश है।** साधारण image inputs **आपके लिए छोटे कर दिए जाते हैं**, जिस पर पुराने computer-tool integrations निर्भर थे। तब मॉडल उस इमेज के क्षेत्र में निर्देशांक लौटाता है जो *उसने* देखी, और आपको scale factor कभी पता नहीं चलता। OpenAI भी यही खतरा दर्ज करता है: `detail: "original"` भी मॉडल की सीमा से बड़ी इमेज का आकार बदल सकता है।

दोनों हालत में इलाज एक ही है: **हमेशा client-side पर resize करें**, factor याद रखें और लौटे निर्देशांक खुद वापस scale करें। केवल पुराने Claude टूल संस्करण यह भी चाहते हैं कि `display_width_px`/`display_height_px` में वही आयाम हों जो आपने सच में भेजे — toolset इन fields को **अस्वीकार** करता है।

### 3. Detail सेटिंग्स और aspect ratio

OpenAI के टूल पर स्क्रीनशॉट के लिए `detail: "original"` को प्राथमिकता दें: OpenAI के अनुसार यह resolution बचाता है और क्लिक की सटीकता बढ़ाता है, बदले में ज़्यादा input tokens लगते हैं। Gemini पर रूपांतरण याद रखें: `x / 1000 * screen_width`। और अगर आप aspect ratio बचाए बिना resize करते हैं, तो क्लिक सही *क्षेत्र* में गिरते हैं पर *लक्ष्य* चूक जाते हैं।

<PromptCard title="निर्देशांक scaling — समाधान का ढाँचा">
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

### लक्षण → कारण की चीट शीट

| लक्षण | लगभग पक्का कारण |
|---|---|
| क्लिक लगातार एक दिशा में खिसके हुए | स्क्रीनशॉट के pixel क्षेत्र के निर्देशांक बिना scale किए अलग आकार के display पर लगाए जा रहे हैं |
| क्लिक सही इलाके में पर छोटे लक्ष्य चूकते हैं | downscaling में बारीकी खोई, या resize में aspect ratio बिगड़ा |
| हर जगह सटीकता खराब | resolution बहुत *कम* है — कम से कम 1280x720 आज़माएँ |
| मॉडल बारीक टेक्स्ट गलत पढ़ता है (tab शीर्षक, फ़ाइल नाम, line numbers) | उसे zoom चाहिए, और आपने `zoom` बंद किया या implement ही नहीं किया |

**Resolution पर खुद vendors की सलाह:** Anthropic सामान्य डेस्कटॉप के लिए 1024x768 या 1280x720, वेब ऐप्स के लिए 1280x800 या 1366x768 सुझाता है, और साफ़ कहता है कि 1920x1080 से ऊपर न जाएँ। OpenAI के मौजूदा उदाहरण 1440x900 viewport इस्तेमाल करते हैं। बड़ा *बेहतर नहीं* होता — आप पिक्सलों के लिए tokens चुकाते हैं और फिर downscale में बारीकी फेंक देते हैं।

### Zoom का आपात निकास

`computer_toolset_20260801` में `zoom` 17 members में से एक है और **default रूप से चालू** है: इसे implement करें, या `"configs": {"zoom": {"enabled": false}}` से रोक लें। (पुराने `computer_20251124` में यह `enable_zoom: true` सेट करने तक बंद रहता था।) चालू होने पर, जब Claude को ऐसा छोटा टेक्स्ट पढ़ना हो जो स्क्रीनशॉट के मूल resolution पर साफ़ न हो — sidebar के फ़ाइल नाम, tab शीर्षक, status-bar टेक्स्ट, line numbers, बटन लेबल — तो वह उस क्षेत्र पर zoom करता है।

एक अस्पष्ट-सी व्यावहारिक बात: अगर आपकी अपेक्षा के समय Claude zoom *नहीं* कर रहा, तो आमतौर पर इलाज पूरी स्क्रीन के बजाय **किसी खास क्षेत्र या element** के बारे में पूछना है।

### `computer_20251124` से हटना

Claude Fable 5.2, Mythos 5.2, Opus 5.5, Sonnet 5.5 और Haiku 5.5 computer use को `{"type": "computer_toolset_20260801"}` से लेते हैं और जिन टूल संस्करणों को वे स्वीकार नहीं करते, उन पर **400** लौटाते हैं, जैसे Claude API पर `computer_20251124`। (Amazon Bedrock पर ये मॉडल इसे अब भी स्वीकार करते हैं।) उलटी दिशा में, Opus 4.7, Opus 4.6 और Sonnet 4.6 *केवल* `computer_20251124` को support करते हैं, `computer-use-2025-11-24` beta header के पीछे। सिर्फ़ type string बदलना काफ़ी नहीं:

<Steps items={[
  {title: "पुराने fields हटाएँ", body: "beta header हटाएँ, और tools entry से name, display_width_px, display_height_px, display_number और enable_zoom मिटाएँ। toolset इनमें से हर field को अस्वीकार करता है।"},
  {title: "name और toolset_name पर dispatch करें", body: "अब input.action नहीं है। action ही tool_use block का name है, और block में toolset_name: computer होता है। हर tool_result पर वही toolset_name वापस भेजें।"},
  {title: "batches संभालें", body: "Claude अक्सर एक turn में कई actions लौटाता है। उन्हें क्रम से चलाएँ और पहली विफलता पर रुकें। हर block को परिणाम चाहिए: छोड़े गए blocks का जवाब is_error true और ठीक यही पाठ देकर दें: 'Not executed: an earlier computer action in this turn failed.' एक भी अनुत्तरित रहा तो request fail होगी। अगर अभी batches नहीं चला सकते, तो tool_choice में disable_parallel_tool_use सेट करें।"},
  {title: "हर turn नहीं, हर block से पहले पुष्टि लें", body: "एक batch एक ही turn में कई चरणों वाला काम पूरा कर सकता है। अगर गंभीर actions को इंसान मंज़ूरी देता है, तो हर block चलने से पहले जाँचें।"},
  {title: "key के repeat का पालन करें", body: "key member 1 से 100 तक का वैकल्पिक repeat लेता है। अनजान fields को अनदेखा करने वाला handler key सिर्फ़ एक बार दबाएगा।"},
  {title: "पुराने स्क्रीनशॉट काटना बंद करें", body: "Fable 5.2, Fable 5.1, Mythos 5.2, Mythos 5.1, Opus 5.5, Sonnet 5.5 और Haiku 5.5 पर पहले का कोई स्क्रीनशॉट हटाने से इतिहास के बाद वाले सभी thinking blocks अमान्य हो जाते हैं। एक request में 20 से अधिक इमेज होने पर सब पर प्रति-इमेज आकार की सख़्त सीमा लगती है, इसलिए काटने के बजाय इमेज छोटी करें।"},
]} />

## सुरक्षा गेट protocol का हिस्सा हैं

इसे ऊपर से जोड़ी हुई चीज़ न समझें। तीनों APIs में सुरक्षा तंत्र आपके loop का आकार बदलता है।

**Anthropic** ने मॉडल को prompt injection का प्रतिरोध करना सिखाया है *और* computer-use टूल इस्तेमाल होने पर आपके prompts पर classifiers अपने-आप चलाता है। जब कोई classifier **टूल के लौटाए पदार्थ में, जैसे स्क्रीनशॉट में**, संभावित injection पकड़ता है, तो वह मॉडल को कार्रवाई से पहले यह जाँचने की ओर ले जाता है कि निर्देश सच में user से आया था या नहीं। इंसान मौजूद हो तो यह बढ़िया है, पर बिना निगरानी वाली pipeline के लिए ठीक नहीं बैठता — इसीलिए opt-out है, जो support से संपर्क करने पर मिलता है।

**OpenAI** `pending_safety_checks` सामने रखता है जिन्हें loop आगे बढ़ने से पहले आपके कोड को स्पष्ट रूप से स्वीकार करना होता है (`acknowledged_safety_checks`)। गेट आपके हाथ में है, और उसे छोड़ना कोड में लिया गया आपका फ़ैसला है।

**Google** `safety_decision` लौटाता है — अनुमत, `require_confirmation`, या अवरुद्ध — जो `FINANCIAL_TRANSACTIONS`, `COMMUNICATION_TOOL`, `ACCOUNT_CREATION`, `SENSITIVE_DATA_MODIFICATION` और `LEGAL_TERMS_AND_AGREEMENTS` जैसी policy श्रेणियों पर आधारित है। कुछ श्रेणियाँ आप override कर सकते हैं, पर Google चेताता है कि मॉडल फिर भी पूछ सकता है, इसलिए फ़ैसले को हमेशा संभालें। स्क्रीनशॉट की prompt-injection जाँच opt-in के रूप में उपलब्ध है।

खतरा असली और ठोस है: **स्क्रीनशॉट अविश्वसनीय input है।** वेबपेज पर, इमेज में, एजेंट द्वारा खोली PDF में दिखता टेक्स्ट — सब उसी रास्ते से मॉडल तक पहुँचता है जिससे आपके निर्देश। Anthropic के अपने दस्तावेज़ बताते हैं कि कुछ परिस्थितियों में Claude सामग्री में मिले निर्देशों का पालन कर लेगा, भले वे आपके निर्देशों से टकराएँ। हर प्रदाता का बचाव तीन ही नियमों पर आकर मिलता है: environment को अलग-थलग रखें, उच्च-प्रभाव वाले actions पर इंसान रखें, और स्क्रीन की हर चीज़ को शत्रुतापूर्ण मानें।

अगर एजेंट को लॉगिन करना पड़े, तो यह जोखिम तेज़ी से बढ़ता है — credentials और inject हो सकने वाली सामग्री इस क्षेत्र का सबसे बुरा मेल है। बचाव की रणनीति के लिए [Local और hybrid एजेंटों को सुरक्षित करना](/docs/models/securing-local-and-hybrid-agents) और [Prompt Injection](/docs/security/prompt-injection) देखें।

## OSWorld को ईमानदारी से पढ़ना

**OSWorld** साझा पैमाना है, और अच्छा है क्योंकि इसे धोखा देना कठिन है: यह एजेंट को असली applications वाले असली OS में छोड़ता है और **execution-आधारित** सत्यापन से अंक देता है — एक script जाँचती है कि फ़ाइल सच में save हुई या नहीं, न कि एजेंट ने ऐसा कहा या नहीं। Benchmark में **369 कार्य** हैं (मानक मूल्यांकन सेट में 361, क्योंकि Google Drive के कुछ कार्यों को हाथ से setup करना पड़ता है) और **134 execution-आधारित evaluation functions**। OSWorld-Verified इसका साफ़ किया संस्करण है, जिसमें community के बताए टूटे उदाहरण ठीक किए गए और AWS पर मूल्यांकन समय लगभग एक घंटे तक घटाया गया।

दो संख्याएँ साथ रखने लायक हैं:

- **मानव baseline ~72.4% है।** 100% नहीं। ये कार्य सच में झंझट भरे हैं, इंसान भी चूकते हैं।
- **OSWorld के लॉन्च पर सबसे अच्छे मॉडल का स्कोर 12.24% था।**

Frontier एजेंट अब 70 और उससे ऊपर के स्कोर बताते हैं — यानी "एजेंट computer use में इंसानी स्तर पर पहुँच गए" वाली सुर्खी *गणित से बचाई जा सकती है और व्यवहार में भ्रामक है*। Benchmark स्कोर **model + harness + scaffold** का साझा परिणाम होता है, ठीक coding benchmark की तरह (देखें [क्षमता–विश्वसनीयता का अंतर](/docs/frontiers/the-capability-reliability-gap))। आपका harness उनका harness नहीं है। और एकल कार्यों पर 75% सफलता बेरहमी से compound होती है: आठ चरणों का workflow, जिसमें हर चरण 95% भरोसेमंद हो, लगभग 66% बार ही सफल होता है।

OSWorld को इस बात का सबूत मानें कि *क्षमता* मौजूद है, और अपने eval set को इस बात का इकलौता सबूत कि आपका *product* काम करता है।

## Reasoning effort का वह नतीजा जिसकी किसी को उम्मीद नहीं

Anthropic की आंतरिक benchmarking ऐसी सलाह देती है जो आम अंदाज़े को उलट देती है। यह केवल पुराने `computer_20251124` टूल वाले मॉडलों के लिए प्रकाशित है, इसलिए नए मॉडलों पर इसे परखने लायक परिकल्पना मानें (वैसे भी उनमें से कई thinking बंद नहीं कर सकते):

- **Opus 4.7:** default के तौर पर `high` effort; अधिक throughput या लागत-संवेदनशील काम के लिए `low` पर उतरें।
- **Sonnet 4.6 और Opus 4.6:** सटीकता-बनाम-लागत में `medium` सबसे अच्छा है। **`max` से बचें** — UI कार्यों पर यह सटीकता बढ़ाए बिना token लागत बढ़ाता है।
- उलटी लगने वाली बात: इन मॉडलों पर **`low` effort, thinking पूरी तरह बंद करने से *कम* output tokens लेता है।** थोड़ा सोचना गलतियाँ रोकता है, गलतियाँ retries करवाती हैं — और retries में सोचने से कहीं ज़्यादा tokens लगते हैं।

इसलिए इन मॉडलों पर computer use के लिए "पैसे बचाने को thinking बंद करो" अक्सर गलत होता है।

मॉडल चुनने की एक और बारीकी, फिर `computer_20251124` वाले मॉडलों में: क्लिक की यांत्रिक सटीकता और बुद्धिमत्ता एक ही धुरी नहीं हैं। Sonnet 4.6 क्लिक करने में Opus 4.6 से यांत्रिक रूप से *ज़्यादा* सटीक है, और स्क्रीनशॉट बहुत छोटे किए जाने पर अधिक मज़बूत भी। Opus 4.7 यह अंतर घटाता है और pixel सीमा बढ़ाता है, इसलिए उसे शुरू से ही कम downscaling चाहिए।

<Flashcards cards={[
  {front: "Mac पर क्लिक लक्ष्य की आधी जगह पर क्यों गिरते हैं?", back: "Retina device pixel ratio 2 पर capture करता है — स्क्रीनशॉट logical निर्देशांक क्षेत्र का 2x होता है। इमेज को 2 से छोटा करें, या लौटे निर्देशांक आधे करें। दोनों नहीं।"},
  {front: "Server-side इमेज downscaling जाल क्यों है?", back: "मॉडल अपनी देखी इमेज के क्षेत्र में निर्देशांक लौटाता है, और आपको scale factor पता नहीं चलता। computer_toolset_20260801 अब इसके बजाय बहुत बड़े स्क्रीनशॉट को validation error से अस्वीकार करता है। हमेशा client-side पर resize करें।"},
  {front: "computer use के लिए Claude की इमेज सीमाएँ", back: "Opus 4.7 और बाद के: लंबी भुजा पर 2,576 px और 4,784 visual tokens। पुराने मॉडल: 1,568 px और ~1.15 MP। computer_toolset_20260801 के साथ सीमा से ऊपर की हर चीज़ अस्वीकार होती है।"},
  {front: "OSWorld मानव baseline", back: "~72.4% — 100% नहीं। कार्य सच में कठिन हैं, और शुरुआती सबसे अच्छा मॉडल स्कोर 12.24% था।"},
  {front: "Claude computer use के लिए सबसे सस्ता reasoning effort", back: "'बंद' नहीं। Sonnet 4.6 / Opus 4.6 पर `low`, thinking बंद करने से कम output tokens लेता है, क्योंकि कम गलतियाँ मतलब कम retries। UI कार्यों पर `max` से बचें।"},
  {front: "Gemini बनाम Anthropic का action space", back: "Gemini हर environment के लिए सेट चुनता है, browser (navigate, go_back) और mobile (open_app) में semantic actions और 0–999 normalized निर्देशांकों के साथ। Claude computer use स्क्रीनशॉट पिक्सल में यांत्रिक डेस्कटॉप primitives है।"},
  {front: "safety_decision / pending_safety_checks", back: "Google policy श्रेणी के अनुसार safety_decision (अनुमत / require_confirmation / अवरुद्ध) लौटाता है; OpenAI pending_safety_checks लौटाता है जिन्हें आगे बढ़ने से पहले आपके कोड को स्वीकार करना होता है। गेट loop के भीतर है, उसके इर्द-गिर्द नहीं।"},
]} />

## ऐसा harness जो असली दुनिया झेल ले

<Steps items={[
  {title: "हमेशा पहले sandbox", body: "ऐसा container या VM जिसमें कुछ कीमती न हो। हर प्रदाता यह कहता है और सब गंभीर हैं: एजेंट कभी न कभी ऐसी चीज़ पर क्लिक करेगा जो आपका इरादा न थी।"},
  {title: "निर्देशांक क्षेत्र पक्का करें", body: "capture करें, client-side पर अपने मॉडल की सीमा तक resize करें और scale factor रखें (या Gemini की 0–999 grid से रूपांतरण करें)। इसे एक बार लिखें और फिर कभी न सोचें।"},
  {title: "loop पर सीमा लगाएँ", body: "समाप्ति का अर्थ है 'और कोई action नहीं लौटा' — अगर एजेंट ऐसे modal में फँसा है जिसे बंद नहीं कर सकता, तो यह कभी नहीं होगा। max-step बजट और stall detector (लगातार N बार एक-से स्क्रीनशॉट) जोड़ें।"},
  {title: "सुरक्षा गेट नीति स्पष्ट रूप से तय करें", body: "या तो इंसान loop में हो, या opt-out और छोटे नुकसान-दायरे के साथ बिना निगरानी। यह संयोग से तब न पता चले जब कोई confirmation prompt आपका cron job अटका दे।"},
  {title: "दूसरी सुविधा से पहले दस कार्यों वाला eval बनाएँ", body: "OSWorld की तरह execution से सत्यापित: जाँचें कि दुनिया बदली, न कि एजेंट ने कहा कि बदली। आपके सिस्टम के बारे में यही एकमात्र संख्या मायने रखती है।"},
  {title: "जहाँ हो सके, पिक्सल के बजाय API चुनें", body: "सबसे भरोसेमंद computer-use एजेंट वह है जिसे computer इस्तेमाल ही न करना पड़े। अगर लक्ष्य के पास API, MCP server या CLI है, तो वह रास्ता तेज़, सस्ता और कई गुना भरोसेमंद है। स्क्रीन विकल्प के तौर पर है, लक्ष्य नहीं।"},
]} />

आखिरी कदम रणनीतिक है। Computer use बिना API वाले software का सार्वभौमिक adapter है — पुराने डेस्कटॉप ऐप, vendor portals, लॉगिन के पीछे की कोई भी चीज़ जिसका integration का रास्ता न हो। यह शानदार जुगाड़ है, पर है जुगाड़ ही। पहले [MCP और असली टूल](/docs/models/claude-mcp-local-tools) आज़माएँ।

<Quiz questions={[
  {
    q: "आपके computer-use एजेंट के क्लिक लगातार एक ही दिशा में खिसके रहते हैं। सबसे संभावित कारण क्या है?",
    options: [
      "मॉडल UI कार्यों के लिए पर्याप्त बुद्धिमान नहीं है",
      "स्क्रीनशॉट के pixel क्षेत्र के निर्देशांक बिना scale किए अलग आकार के display पर लगाए जा रहे हैं",
      "application के लिए स्क्रीन resolution बहुत ऊँचा है",
      "आपको extended thinking चालू करनी होगी"
    ],
    answer: 1,
    explain: "एक दिशा में लगातार खिसकना निर्देशांक क्षेत्रों के बेमेल की पहचान है — आम तौर पर Retina 2x capture, या ऐसा स्क्रीनशॉट जिसे आपने resize किया पर लौटे निर्देशांक वापस scale नहीं किए। client-side पर resize करें और factor रखें।"
  },
  {
    q: "जहाँ API बहुत बड़े स्क्रीनशॉट अपने-आप छोटे करता है, वहाँ उस पर निर्भर रहना सुविधा के बजाय बग क्यों है?",
    options: [
      "इससे request धीमी होती है",
      "इससे मॉडल के लिए ज़रूरी रंग जानकारी हट जाती है",
      "मॉडल छोटी की गई इमेज के क्षेत्र में निर्देशांक लौटाता है, और वापस map करने का scale factor आपको कभी पता नहीं चलता",
      "इससे request अस्वीकार हो जाती है"
    ],
    answer: 2,
    explain: "Resize server-side पर होता है, इसलिए आपके कोड के पास scale factor नहीं होता। मॉडल के निर्देशांक सही हैं — उस इमेज के लिए जो आपने कभी देखी ही नहीं। client-side पर resize करें ताकि factor आपके पास रहे। (Claude का computer_toolset_20260801 इसके बजाय बहुत बड़े स्क्रीनशॉट अस्वीकार करता है।)"
  },
  {
    q: "Sonnet 4.6 पर Claude computer use में कौन-सी reasoning-effort सेटिंग आमतौर पर सबसे कम output tokens लेती है?",
    options: [
      "thinking पूरी तरह बंद",
      "low",
      "max",
      "सबकी लागत एक-सी है"
    ],
    answer: 1,
    explain: "उलटा लगता है पर दर्ज है: `low`, thinking बंद करने से कम output tokens लेता है, क्योंकि थोड़ा तर्क गलतियाँ रोकता है, और गलतियों से होने वाले retries सोचने से कहीं महँगे पड़ते हैं। `max` UI कार्यों पर सटीकता बढ़ाए बिना लागत बढ़ाता है।"
  },
  {
    q: "OSWorld का मानव baseline लगभग 72% है। 75% स्कोर वाले एजेंट के बारे में इसका क्या अर्थ है?",
    options: [
      "एजेंट इंसान से बेहतर है और किसी भी UI कार्य के लिए production-ready है",
      "benchmark टूटा हुआ है और उसे अनदेखा करना चाहिए",
      "उसने औसत एकल कार्यों पर कठिन मानक पार किया — पर स्कोर model+harness का परिणाम है, और कई चरणों की विश्वसनीयता compound होकर गिरती है",
      "इसका मतलब है कि एजेंट आपके workflow पर 75% बार सफल होगा"
    ],
    answer: 2,
    explain: "संख्या असली है पर वह model, harness और scaffold की जोड़ी है — कहीं भी ले जाने लायक मॉडल स्कोर नहीं। और प्रति-चरण सफलता compound होती है: 95% वाले आठ चरण शुरू से अंत तक सिर्फ़ ~66% देते हैं। अपना execution-verified eval बनाएँ।"
  },
  {
    q: "स्क्रीनशॉट को अविश्वसनीय input क्यों माना जाता है?",
    options: [
      "स्क्रीनशॉट इमेज encoding में malware ले जा सकते हैं",
      "स्क्रीन पर दिखता टेक्स्ट उसी रास्ते से मॉडल तक पहुँचता है जिससे आपके निर्देश, इसलिए पेज की सामग्री injected निर्देश की तरह काम कर सकती है",
      "स्क्रीनशॉट API के लिए हमेशा बहुत बड़े होते हैं",
      "मॉडल इमेज में टेक्स्ट भरोसे से नहीं पढ़ सकता"
    ],
    answer: 1,
    explain: "यह पिक्सलों के ज़रिए prompt injection है। Anthropic के दस्तावेज़ बताते हैं कि Claude कभी-कभी सामग्री में मिले निर्देश मान लेगा, भले वे आपके निर्देशों से टकराएँ। इसीलिए स्वचालित स्क्रीनशॉट classifiers, Google का safety_decision और OpenAI के pending_safety_checks हैं — गेट protocol में ही बना है।"
  }
]} />

## स्रोत और आगे पढ़ें

- [Anthropic — Computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) — member tools, batch actions, `computer_20251124` से migration, इमेज सीमाएँ, निर्देशांक scaling, injection classifiers।
- [OpenAI — Computer use guide](https://developers.openai.com/api/docs/guides/tools-computer-use) और [integration recipes](https://developers.openai.com/api/docs/guides/tools-computer-use-integration) — `computer_call` / `computer_call_output` loop, सुरक्षा जाँच, स्क्रीनशॉट detail।
- [Google — Gemini computer use](https://aistudio.google.com/docs/computer-use) — browser, mobile और desktop के action सेट और normalized निर्देशांक; `safety_decision` की policy श्रेणियाँ।
- [OSWorld](http://osworld-v1.xlang.ai/) और [xlang-ai/OSWorld](https://github.com/xlang-ai/OSWorld) — benchmark, उसका execution-आधारित सत्यापन और मानव baseline।
- [anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts) — `computer-use-demo` reference implementation (container, virtual display, agent loop)।
- [openai/openai-cua-sample-app](https://github.com/openai/openai-cua-sample-app) — OpenAI का reference computer-use harness।
- [browser-use/browser-use](https://github.com/browser-use/browser-use) — खूब इस्तेमाल होने वाला, model-agnostic browser-agent harness, अगर आपको loop खुद बनाए बिना browser वाला मामला चाहिए।


## आगे

- [AI एजेंटों के लिए साझा-लॉगिन ब्राउज़र: ego lite पैटर्न](/docs/models/browser-agents-shared-login)
- [बिना पिक्सल वाले डेस्कटॉप एजेंट](/docs/models/desktop-agents-accessibility-tree) — बिल्कुल दूसरी architecture: स्क्रीन के बजाय OS का accessibility tree पढ़ें, और ऊपर वाली निर्देशांक बग्स खत्म हो जाती हैं। इसमें ref अनुबंध, fail-closed resolution, और delivered बनाम not-delivered वाला retry नियम शामिल है, जिसकी इस पेज के हर loop को भी ज़रूरत है

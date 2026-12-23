# ChatGPT से Claude पर स्विच करना

> Source: https://derob98.github.io/ailmanac/hi/docs/models/claude-for-chatgpt-users · AILmanac (CC BY 4.0) · last verified 2026-12-23

शुरू से शुरू किए बिना ChatGPT से Claude पर जाना: क्या साथ आता है (मेमोरी, निर्देश, Projects, Custom GPTs, चैट इतिहास), क्या हाथ से दोबारा बनाना पड़ता है, मेमोरी इम्पोर्ट का आधिकारिक तरीका, और एक घंटे की माइग्रेशन योजना।

<LevelBadge level="beginner" />

आप एक साल या उससे ज़्यादा समय से ChatGPT इस्तेमाल कर रहे हैं। उसे आपका काम, आपका लहजा और वे प्रोजेक्ट पता हैं जिन पर आप बार-बार लौटते हैं। स्विच करने पर लगता है कि यह सब खो जाएगा। ज़्यादातर नहीं खोएगा। **कुछ हिस्सा** आधिकारिक इम्पोर्ट से आ जाता है, कुछ आप लगभग दस मिनट में दोबारा बना लेते हैं, और एक चीज़ (आपका पूरा चैट इतिहास) बिल्कुल नहीं आती। कौन-सी चीज़ किस श्रेणी में है, यह जानना ही पूरा माइग्रेशन है।

<Callout type="objectives" items={[
  "जानें कि ChatGPT की कौन-सी चीज़ें अपने आप आती हैं, कौन-सी दोबारा बनानी पड़ती हैं और कौन-सी पीछे रह जाती हैं",
  "Claude का आधिकारिक मेमोरी इम्पोर्ट चलाएँ और जाँचें कि उसने असल में क्या रखा",
  "अपने कस्टम निर्देश, Projects और Custom GPTs को Claude के समकक्षों में बदलें",
  "कुछ भी रद्द करने से पहले अपने पूरे ChatGPT इतिहास का बैकअप लें",
]} />

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
Anthropic का हेल्प सेंटर वेब और Claude Desktop पर Free, Pro, Max, Ultra, Team और Enterprise प्लान के लिए मेमोरी इम्पोर्ट सूचीबद्ध करता है, सिवाय उन Enterprise संगठनों के जो अभी पुराने मेमोरी अनुभव पर हैं। Anthropic इम्पोर्ट को **प्रायोगिक** कहता है: Claude "may not always successfully incorporate imported memories" (इम्पोर्ट की गई यादों को हमेशा सफलतापूर्वक शामिल नहीं कर पाता)। मेनू के नाम अपडेटेड Settings लेआउट (**Settings → Your Claude**) और पुराने लेआउट (**Settings → Memory**) में अलग-अलग हैं। प्लान और मेनू बदलते रहते हैं, इसलिए भरोसा करने से पहले लिंक किया गया पेज देखें।
</VerifyNote>

## माइग्रेशन का नक्शा

ChatGPT की हर चीज़ तीन श्रेणियों में से किसी एक में आती है:

| ChatGPT में आपके पास क्या है | Claude में कहाँ जाता है | कैसे जाता है |
| --- | --- | --- |
| **मेमोरी** (ChatGPT ने आपके बारे में जो सीखा) | Claude की [मेमोरी](/docs/claude-app/memory) | **आधिकारिक इम्पोर्ट**: ChatGPT में एक्सपोर्ट प्रॉम्प्ट चलाएँ, Claude में पेस्ट करें |
| **कस्टम निर्देश** | Settings → Your Claude में **Instructions** ([कस्टम निर्देश](/docs/claude-app/custom-instructions)) | **कॉपी-पेस्ट**: लगभग 2 मिनट |
| **Projects** (फ़ाइलें + निर्देश) | Claude के [Projects](/docs/claude-app/projects) (नॉलेज + प्रोजेक्ट निर्देश) | **दोबारा बनाएँ**: फ़ाइलें फिर से अपलोड करें, निर्देश पेस्ट करें |
| **Custom GPTs** | एक Claude **Project** (संदर्भ फ़ाइलों वाले पर्सोना के लिए) या एक **Skill** (दोहराई जा सकने वाली प्रक्रिया के लिए) | **दोबारा बनाएँ**: GPT के निर्देश पेस्ट करें, उसकी नॉलेज फ़ाइलें फिर से अपलोड करें |
| **GPT Actions** (बाहरी APIs को कॉल) | [कनेक्टर](/docs/claude-app/connectors) (MCP) | **दोबारा बनाएँ**: उसी सेवा के लिए कनेक्टर खोजें या सेट अप करें |
| **Canvas** | [Artifacts](/docs/claude-app/artifacts) | कुछ ले जाना नहीं है: विचार वही है |
| **पूरा चैट इतिहास** | इम्पोर्ट नहीं होता | **पीछे रह जाता है**: बैकअप के रूप में एक्सपोर्ट करके रखें |

यानी इम्पोर्ट सिर्फ़ पहली पंक्ति को कवर करता है। बाकी सब आपका काम है, और ज़्यादातर कॉपी-पेस्ट है।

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

## चरण 0: कुछ भी छूने से पहले ChatGPT का बैकअप लें

यह सबसे पहले करें, भले ही आपको लगे कि आप इसे कभी नहीं देखेंगे। आपकी पुरानी चैट्स वह इकलौती चीज़ हैं जिसे कोई इम्पोर्ट नहीं ले जाता, और अकाउंट डिलीट करने के बाद आप उन्हें वापस नहीं पा सकते।

<Steps items={[
  {title: "एक्सपोर्ट का अनुरोध करें", body: "वेब पर: प्रोफ़ाइल मेनू → Settings → Data controls → Export data के नीचे Export चुनें, फिर Confirm export। iOS और Android ऐप्स में Data controls के तहत यही विकल्प है।"},
  {title: "ईमेल का इंतज़ार करें (इसमें दिन लग सकते हैं)", body: "OpenAI के अनुसार एक्सपोर्ट आने में 7 दिन तक लग सकते हैं, और डाउनलोड लिंक मिलने के 24 घंटे बाद समाप्त हो जाता है। जैसे ही आए, उसी अकाउंट में साइन इन रहते हुए तुरंत डाउनलोड करें।"},
  {title: "जाँचें कि ZIP खुलता है", body: "आपकी बातचीतें ZIP के अंदर JSON में रखी जाती हैं, और बड़े एक्सपोर्ट उन्हें कई क्रमांकित फ़ाइलों में बाँट देते हैं। अगर ZIP नहीं खुलता, तो OpenAI अपने Privacy Portal से डेटा माँगने का सुझाव देता है।"},
  {title: "इसे निजी रखें", body: "एक्सपोर्ट में वह सब है जो आपने कभी ChatGPT में टाइप किया। इसे पासवर्ड फ़ाइल की तरह रखें, किसी साझा फ़ोल्डर में नहीं।"},
]} />

<VerifyNote lastVerified="2026-12-23" source="https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data">
OpenAI का हेल्प सेंटर: सेल्फ़-सर्विस एक्सपोर्ट ChatGPT Free, Go, Plus, Pro और पात्र Edu वर्कस्पेस पर उपलब्ध है, लेकिन ChatGPT Business, Enterprise या ChatGPT for Healthcare वर्कस्पेस पर **नहीं**, जहाँ आपको वर्कस्पेस के मालिक से कहना होगा। एक्सपोर्ट उन चैट्स को वापस नहीं ला सकता जिन्हें आप पहले ही डिलीट कर चुके हैं।
</VerifyNote>

:::tip[आपका इतिहास Claude में भी काम का है, पर चुनिंदा तौर पर]
Claude में "मेरी सारी चैट्स इम्पोर्ट करो" जैसा कोई बटन नहीं है। लेकिन कुछ पुरानी बातचीतें बहुत काम की हो सकती हैं: वह लंबा थ्रेड जिसमें आपने अपनी कीमतें तय कीं, या वह जिसमें आपके एडिटिंग नियम हैं। उन्हें एक टेक्स्ट फ़ाइल में कॉपी करें और संबंधित Claude Project की नॉलेज में जोड़ दें। पूरा एक्सपोर्ट अपलोड न करें। पुरानी चैट्स का विशाल ढेर Claude को बहुत शोर और बहुत कम संकेत देता है।
:::

## चरण 1: अपनी मेमोरी इम्पोर्ट करें (5 मिनट)

Claude में इसके लिए एक बिल्ट-इन तरीका है। एक्सपोर्ट प्रॉम्प्ट आपको खुद नहीं लिखना है: Claude एक देता है, जो दूसरे असिस्टेंट से कहता है कि उसने आपके बारे में जो कुछ सहेजा है, वह एक कोड ब्लॉक में सूचीबद्ध करे।

<Steps items={[
  {title: "Claude में इम्पोर्ट प्रवाह खोलें", body: "Settings → Your Claude (या पुराने लेआउट में Settings → Memory) → Import। यह Anthropic का सुझाया एक्सपोर्ट प्रॉम्प्ट और एक टेक्स्ट बॉक्स दिखाता है।"},
  {title: "वह प्रॉम्प्ट ChatGPT में चलाएँ", body: "इसे एक नई ChatGPT चैट में पेस्ट करें। कॉपी करने से पहले आउटपुट पढ़ें: यह संवेदनशील या पुरानी चीज़ें हटाने का मौका है, जैसे कोई पुरानी नौकरी या आपका घर का पता।"},
  {title: "नतीजा वापस Claude में पेस्ट करें", body: "टेक्स्ट बॉक्स में पेस्ट करें और Add to memory चुनें। Claude मुख्य जानकारी निकालकर उसे अलग-अलग मेमोरी प्रविष्टियों के रूप में सहेजता है, जिन्हें आप मेमोरी पैनल में देख सकते हैं।"},
  {title: "जाँचें कि उसने असल में क्या रखा", body: "See what Claude learned about you चुनें, या नई चैट में पूछें: \"I updated my memory. What did you learn about me?\" जवाब की तुलना उससे करें जो आपने पेस्ट किया था।"},
]} />

जाँच से क्या उम्मीद करें:

- **काम से जुड़ी बातें टिकती हैं, निजी छोटी-मोटी बातें शायद नहीं।** Anthropic के अनुसार Claude की मेमोरी काम से जुड़े विषयों पर केंद्रित है, इसलिए Claude वे निजी ब्योरे छोड़ सकता है जिनका काम से कोई संबंध नहीं। यह जानबूझकर है, बग नहीं।
- **कोई ज़रूरी चीज़ गायब है?** उसे हाथ से जोड़ें: Settings → Your Claude में Claude की मेमोरी के पास Open चुनें और "Tell Claude what to change" बॉक्स इस्तेमाल करें, या बस चैट में Claude से कह दें।
- **इम्पोर्ट कुछ चूक भी सकता है।** यह सुविधा प्रायोगिक के रूप में चिह्नित है। अगर ChatGPT से कोई सुधार अहम है ("वित्तीय सारांश में संख्याओं को कभी राउंड मत करो"), तो मेमोरी पर भरोसा न करें कि वह उसे ले आएगी। उसे अपने निर्देशों (चरण 2) में रखें, जहाँ वह हर चैट पर लागू होता है।

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
वही हेल्प आर्टिकल उल्टी दिशा को भी कवर करता है। आप Claude से कह सकते हैं कि वह आपके बारे में अपनी यादें शब्दशः लिख दे, या वेब और Claude Desktop पर उन्हें Settings → Your Claude → Export memory से Markdown फ़ाइलों के .zip के रूप में डाउनलोड कर सकते हैं। Team और Enterprise प्लान में यह विकल्प तभी दिखता है जब संगठन सदस्यों को अपना डेटा एक्सपोर्ट करने की अनुमति देता है। यानी आप बँधे नहीं हैं: यह बदलाव दोनों दिशाओं में काम करता है।
</VerifyNote>

## चरण 2: अपने कस्टम निर्देश ले जाएँ (2 मिनट)

ChatGPT के कस्टम निर्देश Claude के अकाउंट-व्यापी **Instructions** से मेल खाते हैं: Settings → Your Claude → Instructions (पुराने लेआउट में "Instructions for Claude")। Anthropic के अनुसार, आप वहाँ जो भी रखते हैं वह Claude के साथ आपकी सभी बातचीतों पर लागू होता है।

आँख मूँदकर पेस्ट न करें। ChatGPT के लिए लिखे निर्देशों में अक्सर ChatGPT की आदतों के जुगाड़ होते हैं जिनकी शायद आपको अब ज़रूरत न हो, और हर फ़ालतू नियम बाकी नियमों का पालन कठिन बनाता है। पहले Claude से सफ़ाई करवा लें:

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

`<chatgpt_instructions>` टैग में कोई जादू नहीं है। वे बस साफ़ चिह्नित करते हैं कि आपका पेस्ट किया हुआ टेक्स्ट कहाँ शुरू और कहाँ खत्म होता है, एक आदत जो Claude पर अच्छी चलती है ([XML टैग](/docs/prompting/xml-tags))।

## चरण 3: Projects और Custom GPTs दोबारा बनाएँ (हर एक के लिए 10 मिनट)

### ChatGPT का Project → Claude का Project

ये लगभग एक ही चीज़ हैं: अपनी फ़ाइलों, निर्देशों और चैट्स वाला एक वर्कस्पेस। एक Claude Project बनाएँ, वही फ़ाइलें उसकी नॉलेज में अपलोड करें, और Project के निर्देश **Set project instructions** में पेस्ट करें। जानने लायक एक अंतर: Anthropic बताता है कि Claude Project में संदर्भ **चैट्स के बीच साझा नहीं होता** जब तक वह प्रोजेक्ट नॉलेज में न हो, इसलिए जो कुछ कोई चैट पता लगाए और अगली चैट को चाहिए, वह एक नॉलेज फ़ाइल में जाना चाहिए।

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/9517075-what-are-projects">
Projects सभी प्लान पर उपलब्ध हैं, Free सहित, जहाँ आप पाँच तक बना सकते हैं। एक नया डिज़ाइन किया गया संस्करण (एक बातचीत जो काम को समानांतर क्लाउड थ्रेड्स में बाँटती है) Pro, Max और Ultra पर बीटा में धीरे-धीरे जारी हो रहा है, और Team व Enterprise के मालिक तय करते हैं कि वह चालू है या नहीं। इस पेज के चरण क्लासिक Projects का वर्णन करते हैं। दोनों संस्करणों के लिए [Projects](/docs/claude-app/projects) देखें।
</VerifyNote>

### Custom GPT → एक Project या एक Skill

एक Custom GPT तीन चीज़ों को बाँधता है: निर्देश, नॉलेज फ़ाइलें, और कभी-कभी Actions। Claude में ये इस पर निर्भर करते हुए बँटते हैं कि GPT *किस काम के लिए* था:

- **संदर्भ सामग्री वाला पर्सोना** ("हमारा ब्रांड-वॉइस एडिटर जो हमारी स्टाइल गाइड जानता है") → एक **Project**। GPT के निर्देश प्रोजेक्ट निर्देश बन जाते हैं; उसकी नॉलेज फ़ाइलें प्रोजेक्ट नॉलेज बन जाती हैं।
- **दोहराई जा सकने वाली प्रक्रिया** ("मीटिंग नोट्स को हमारे मानक सारांश प्रारूप में बदलना") → एक **Skill**। Anthropic स्किल्स को निर्देशों, स्क्रिप्ट्स और संसाधनों के फ़ोल्डर बताता है, जिन्हें Claude तब लोड करता है जब वे काम के लिए प्रासंगिक हों। इसके लिए कोई ख़ास चैट नहीं खोलनी पड़ती: Claude उसे अपने आप उठा लेता है। देखें [Skills और प्लगइन](/docs/power-user/skills-and-plugins)।
- **बाहरी API को कॉल करने वाले Actions** → एक [कनेक्टर](/docs/claude-app/connectors)। कोई स्वचालित रूपांतरण नहीं है। अगर उसी सेवा के लिए कनेक्टर मौजूद है, तो उसका इस्तेमाल करें। वरना यह डेवलपर का काम है ([MCP](/docs/api/mcp))।

अगर GPT आपने खुद बनाया है, तो उसके निर्देश GPT एडिटर के Configure टैब में हैं। सब्सक्रिप्शन रद्द करने से पहले उन्हें कॉपी कर लें। (OpenAI वैसे भी Custom GPTs को प्लगइन के पक्ष में बंद कर रहा है, देखें [Claude उपयोगकर्ताओं के लिए ChatGPT](/docs/models/chatgpt-for-claude-users)।)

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

## चरण 4: जो आदतें बदलती हैं

आपके प्रॉम्प्टिंग कौशल ज़्यादातर साथ आते हैं: स्पष्ट संदर्भ, उदाहरण और बताया गया आउटपुट प्रारूप हर मॉडल पर काम करते हैं। [पोर्टिंग गाइड](/docs/models/porting-prompts-across-models) ब्योरे बताती है। पहले हफ़्ते में कुछ बातें अलग लगेंगी:

- **मॉडल नाम से नहीं, काम से चुनें।** Claude के ऐप में अपना मॉडल सेलेक्टर है, और लाइनअप बदलता रहता है। "ChatGPT में जो मॉडल मैं इस्तेमाल करता था" को किसी Claude नाम से जोड़ने के बजाय [मुझे कौन-सा Claude इस्तेमाल करना चाहिए?](/docs/start-here/which-claude) और [मॉडल और कीमतें](/docs/whats-new/models-and-pricing) देखें।
- **उसे पूरा दस्तावेज़ दें।** अगर आप ChatGPT के लिए लंबी फ़ाइलों को टुकड़ों में बाँटते थे, तो पहले पूरी चीज़ पेस्ट या अपलोड करके देखें। उसे कैसे व्यवस्थित करें, इसके लिए [लंबा संदर्भ](/docs/prompting/long-context) देखें।
- **आर्टिफ़ैक्ट माँगें।** जहाँ आप Canvas खोलते, वहाँ Claude से दस्तावेज़, पेज या छोटा ऐप माँगें और वह एक [आर्टिफ़ैक्ट](/docs/claude-app/artifacts) के रूप में खुलता है जिसे आप दोहराकर सुधार सकते हैं।
- **उपयोग सीमाएँ अलग तरह से काम करती हैं।** Claude प्लान उपयोग को अपने तरीके से मापते हैं, इसलिए ChatGPT की भारी दिनचर्या अलग बिंदुओं पर सीमा छू सकती है। देखें [प्लान और बिलिंग](/docs/claude-app/plans-and-billing)।

## आपकी एक घंटे की माइग्रेशन चेकलिस्ट

<Steps items={[
  {title: "मिनट 0: ChatGPT डेटा एक्सपोर्ट का अनुरोध करें", body: "इसके आने में दिन लग सकते हैं, इसलिए इसे सबसे पहले शुरू करें और काम जारी रखें।"},
  {title: "मिनट 5: मेमोरी इम्पोर्ट करें", body: "Settings → Your Claude → Import, ChatGPT में प्रॉम्प्ट चलाएँ, जाँचें और संवेदनशील हिस्से हटाएँ, वापस पेस्ट करें, फिर Claude से पूछें कि उसने क्या सीखा।"},
  {title: "मिनट 15: कस्टम निर्देश ले जाएँ", body: "ऊपर के प्रॉम्प्ट से उन्हें साफ़ करें और Instructions में पेस्ट करें।"},
  {title: "मिनट 20: अपने सबसे ज़्यादा इस्तेमाल होने वाले दो-तीन Projects या GPTs दोबारा बनाएँ", body: "सब नहीं। वे बनाएँ जो आपने पिछले हफ़्ते खोले थे। बाकी तब तक रुक सकते हैं जब तक आपको सच में उनकी कमी न खले।"},
  {title: "हफ़्ता 1: दोनों साथ-साथ चलाएँ", body: "ChatGPT को एक हफ़्ता रखें। जब भी Claude कुछ ग़लत करे जो ChatGPT सही करता था, छूटा हुआ निर्देश, फ़ाइल या मेमोरी खोजकर जोड़ दें।"},
  {title: "जब एक्सपोर्ट आए: 24 घंटे के भीतर डाउनलोड करें", body: "जाँचें कि वह खुलता है और उसे निजी रूप से रखें। उसके बाद ही ChatGPT की तरफ़ कुछ रद्द या डिलीट करें।"},
]} />

<Quiz questions={[
  {q: "Claude का आधिकारिक इम्पोर्ट प्रवाह ChatGPT की कौन-सी चीज़ लाता है?", options: ["आपका पूरा चैट इतिहास", "आपकी मेमोरी: असिस्टेंट ने आपके बारे में जो सीखा", "आपके Custom GPTs", "आपके Projects और उनकी फ़ाइलें"], answer: 1, explain: "बिल्ट-इन इम्पोर्ट सिर्फ़ मेमोरी को कवर करता है। निर्देश, Projects और Custom GPTs कॉपी-पेस्ट से दोबारा बनाए जाते हैं, और चैट इतिहास आपके ChatGPT डेटा एक्सपोर्ट में रहता है।"},
  {q: "आप मेमोरी इम्पोर्ट करते हैं और Claude आपके पुरानी साइकिलें सुधारने के शौक़ का ज़िक्र नहीं करता। इसकी संभावित वजह क्या है?", options: ["इम्पोर्ट विफल हो गया और उसे दोहराना होगा", "Claude की मेमोरी काम से जुड़े विषयों पर केंद्रित है, इसलिए वह असंबंधित निजी ब्योरे न रखे", "मुफ़्त प्लान मेमोरी इम्पोर्ट नहीं कर सकते", "मेमोरी 30 दिन बाद ही अपडेट होती है"], answer: 1, explain: "Anthropic के अनुसार Claude की मेमोरी काम के विषयों पर केंद्रित रहने के लिए बनी है और काम से असंबंधित इम्पोर्ट किए गए निजी ब्योरे न रखे। अगर वह मायने रखता है तो हाथ से जोड़ें।"},
  {q: "एक Custom GPT मीटिंग नोट्स को आपकी टीम के मानक सारांश प्रारूप में बदलता है। Claude में इसका सबसे अच्छा समकक्ष क्या है?", options: ["एक मेमोरी प्रविष्टि", "एक Skill, क्योंकि यह दोहराई जा सकने वाली प्रक्रिया है", "एक स्टाइल", "एक कनेक्टर"], answer: 1, explain: "चरण-दर-चरण दोहराई जा सकने वाली प्रक्रिया Skill के लिए सही बैठती है, जिसे Claude तब लोड करता है जब काम को उसकी ज़रूरत हो। संदर्भ फ़ाइलों वाला पर्सोना Project के ज़्यादा अनुकूल है।"},
]} />

<Callout type="takeaways" items={[
  "सबसे पहले ChatGPT डेटा एक्सपोर्ट शुरू करें। यह आपके चैट इतिहास की इकलौती प्रति है, आने में दिन लग सकते हैं, और लिंक 24 घंटे बाद समाप्त हो जाता है।",
  "मेमोरी आधिकारिक इम्पोर्ट से आती है। पेस्ट करने से पहले एक्सपोर्ट जाँचें और संवेदनशील हिस्से हटाएँ, फिर Claude से पूछें कि उसने क्या सीखा।",
  "कस्टम निर्देश, Projects और Custom GPTs कॉपी-पेस्ट और एक सफ़ाई प्रॉम्प्ट से आते हैं। सिर्फ़ वही दोबारा बनाएँ जो आप सच में इस्तेमाल करते हैं।",
  "जो कुछ हमेशा लागू होना चाहिए, वह Instructions या प्रोजेक्ट निर्देशों में रखें, इम्पोर्ट की गई मेमोरी में नहीं, जो प्रायोगिक है।",
]} />

## स्रोत

- [Import and export your memory from Claude — Claude Help Center](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude): प्लान, इम्पोर्ट के चरण, काम पर केंद्रित होने की चेतावनी, और मेमोरी एक्सपोर्ट।
- [Use Claude's personalization features — Claude Help Center](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features): अकाउंट-व्यापी Instructions बनाम प्रोजेक्ट निर्देश बनाम स्किल्स।
- [What are projects? — Claude Help Center](https://support.claude.com/en/articles/9517075-what-are-projects): हर प्लान पर Projects, प्रोजेक्ट नॉलेज, और बीटा रीडिज़ाइन।
- [What are skills? — Claude Help Center](https://support.claude.com/en/articles/12512176-what-are-skills): स्किल क्या है और Claude उसे कैसे लोड करता है।
- [Exporting your ChatGPT history and data — OpenAI Help Center](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data): एक्सपोर्ट के चरण, 7 दिन और 24 घंटे की समय-सीमाएँ, और कौन-से प्लान एक्सपोर्ट कर सकते हैं।

## आगे

- **बदलाव को टिकाऊ बनाएँ** → [कस्टम निर्देश](/docs/claude-app/custom-instructions) · [Projects](/docs/claude-app/projects) · [चैट्स के पार मेमोरी](/docs/claude-app/memory)
- **अपने प्रॉम्प्ट भी साथ लाएँ** → [मॉडलों के बीच प्रॉम्प्ट पोर्ट करना](/docs/models/porting-prompts-across-models)
- **अभी भी दोनों इस्तेमाल कर रहे हैं?** → [Claude उपयोगकर्ताओं के लिए ChatGPT](/docs/models/chatgpt-for-claude-users), वही नक्शा दूसरी दिशा से पढ़ा हुआ

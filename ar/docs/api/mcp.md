# MCP والاتصال بالأدوات

> Source: https://derob98.github.io/ailmanac/ar/docs/api/mcp · AILmanac (CC BY 4.0) · last verified 2026-11-30

استدعِ خوادم MCP البعيدة مباشرةً من Messages API: شكل الطلب، وقوائم السماح والحظر، والتحميل المؤجل، والحدود التي تؤلم في بيئة الإنتاج.

<LevelBadge level="advanced" />

**Model Context Protocol (MCP)** هو المعيار المفتوح لربط الذكاء الاصطناعي بالأدوات والبيانات الخارجية. في الـ API لا تحتاج إلى تشغيل عميل MCP إطلاقًا: يتيح لك **موصل MCP** تسمية خادم بعيد في طلبك، فيستدعي Claude أدواته داخل حلقة الوكيل المعتادة. حقلان في الطلب يحلان محل طبقة تكامل كاملة.

<Callout type="objectives" items={[
  "متى يتفوق موصل MCP على تعريف الأدوات يدويًا، ومتى لا يتفوق",
  "شكل الطلب بدقة: mcp_servers للاتصال، وmcp_toolset للسياسة",
  "قائمة السماح وقائمة الحظر والإعداد لكل أداة، وكيف تندمج طبقات الإعداد الثلاث",
  "كتل الاستجابة التي يجب أن تعالجها: mcp_tool_use وmcp_tool_result",
  "الحدود الفعلية: HTTPS فقط، والأدوات فقط، وثغرات المنصات، ولا تغطية ZDR",
]} />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/agents-and-tools/mcp-connector">
الموصل في مرحلة تجريبية وترويسته تتغير باستمرار: `mcp-client-2025-11-20` تعمل على كل منصة يتوفر فيها الموصل، والأحدث `mcp-client-2026-09-15` تضيف تثبيت قائمة الأدوات على منصتين منها، أما `mcp-client-2025-04-04` فهي **مهجورة**. أسماء الحقول وتوفر المنصات وحالة التجربة كلها تتغير، فتأكد من الصفحة الرسمية ومن [modelcontextprotocol.io](https://modelcontextprotocol.io) قبل الإطلاق.
</VerifyNote>

:::info[البروتوكول الأساسي تغيّر للتو]
أصدر MCP نفسه للتو أكبر مراجعة منذ إطلاقه — **[مواصفة 2026-07-28](/docs/api/mcp-2026-07-28-stateless) عديمة الحالة** — وأول امتداد رسمي له، **[MCP Apps](/docs/api/mcp-apps-interactive-uis)**، الذي يسمح للخادم بتقديم واجهة HTML معزولة في صندوق رمل يستطيع العميل عرضها داخل استدعاء أداة. شكل طلب الموصل في هذه الصفحة لم يتغير؛ ما يتغير هو *الخوادم* التي تتصل بها.
:::

## MCP مقابل الأدوات المعرّفة يدويًا

| | [استخدام الأدوات](/docs/api/tool-use) (مخصص) | موصل MCP |
|---|---|---|
| ما الذي تعرّفه | مخطط كل أداة، وأنت من ينفذها | اتصالًا بخادم *ينشر* الأدوات |
| من يشغّل الأداة | شيفرتك، في حلقتك | جانب Anthropic يستدعي الخادم البعيد |
| الأنسب لـ | بضع دوال مفصلة لتطبيقك | إعادة استخدام تكاملات قائمة (GitHub، قواعد البيانات، المتصفحات، SaaS) |
| المصادقة | شيفرتك | رمز OAuth من نوع bearer تقدمه لكل خادم |

الاثنان يتعايشان. عرّف أدوات تطبيقك الخاصة مباشرةً، واستقدم القدرات الجاهزة عبر MCP.

```mermaid
flowchart LR
  A[Your request] --> B["mcp_servers<br/>where + auth"]
  A --> C["tools: mcp_toolset<br/>which tools, how"]
  B --> D[Claude calls the server]
  C --> D
  D --> E["mcp_tool_use +<br/>mcp_tool_result blocks"]
```

## شكل الطلب

جزآن مفصولان عن قصد: **`mcp_servers`** يقول *أين الخادم وكيف تتم المصادقة*؛ ومدخل **`mcp_toolset`** في مصفوفة `tools` يقول *أي أدواته تقبل إتاحتها وكيف*.

<Steps items={[
  {title: "أرسل ترويسة النسخة التجريبية", body: "anthropic-beta: mcp-client-2025-11-20 — من دونها لا يُقبل الحقل mcp_servers. في حزم SDK هي قائمة betas في استدعاء beta.messages.create."},
  {title: "صرّح بالخادم في mcp_servers", body: "أعطه type url وعنوان url بصيغة https واسمًا name فريدًا. أضف authorization_token إذا كان الخادم يتطلب OAuth — أنت من يشغّل تدفق OAuth ثم تمرر رمز الوصول الناتج."},
  {title: "أضف mcp_toolset المطابق إلى tools", body: "اضبط mcp_server_name على الاسم الذي استخدمته للتو. من دون إعداد إضافي تُفعّل كل أدوات ذلك الخادم بالقيم الافتراضية."},
  {title: "عالج كتل الاستجابة الجديدة", body: "قد يحتوي رد Claude على كتل محتوى mcp_tool_use وmcp_tool_result. اعرضها أو سجّلها مثل كتل الأدوات — لا تفترض أن الاستجابة نص عادي."},
]} />

<PromptCard title="أبسط استدعاء لموصل MCP (cURL)">{`curl https://api.anthropic.com/v1/messages \\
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

:::tip[لا تكتب النموذج في الشيفرة أبدًا]
`MODEL_ID` أعلاه عنصر نائب عن قصد. اقرأ المعرّف الحالي من [النماذج والأسعار الحالية](/docs/whats-new/models-and-pricing) واحفظه في الإعدادات، ليكون ترقية النموذج تغيير سطر واحد.
:::

تفرض الـ API اقترانًا صارمًا: يجب أن يشير **toolset واحد بالضبط** إلى كل خادم في `mcp_servers`، وأن يطابق `mcp_server_name` في كل toolset خادمًا مصرّحًا به. عدم التطابق خطأ تحقق، وليس عملية صامتة بلا أثر.

## اختر ما يستطيع Claude فعله حقًا

هذا هو الجزء الذي تخطئ فيه معظم التكاملات. يقبل الـ toolset إعداد `default_config` يطبَّق على كل أداة، إضافةً إلى `configs` بتعديلات لكل أداة. الأولوية من الأعلى: **`configs` لكل أداة ← `default_config` على مستوى المجموعة ← افتراضيات النظام**.

**قائمة الحظر** — فعّل كل شيء ثم أوقف الخطير. معقولة حين تريد الاتساع دون عمليات كتابة مدمرة:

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

**قائمة السماح** — عطّل افتراضيًا ثم سمِّ الأدوات الناجية. هذا هو موقف أقل الصلاحيات، وهو الذي ينبغي أن تلجأ إليه افتراضيًا:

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

:::warning[قائمة الحظر لا تمنع إلا ما خطر ببالك]
يمكن للخوادم إضافة أدوات. قائمة الحظر تمنح بصمت كل أداة تُنشر بعد كتابتك لها، أما قائمة السماح *فتتجاهلها* بصمت. لأي شيء يمس بيانات العملاء أو المال، استخدم قائمة السماح. انتبه أيضًا إلى أن تسمية أداة في `configs` غير موجودة على الخادم تسجّل تحذيرًا في الخلفية لكنها **لا** تعطي خطأ — فخطأ مطبعي في قائمة السماح يعطّل بهدوء الأداة التي أردت تفعيلها. تحقق مقابل قائمة الأدوات الحية على الخادم.
:::

### ثبّت قائمة الأدوات

قائمة السماح تتحكم في *الأسماء*. لكنها لا تمنع الخادم من إعادة كتابة وصف أو مخطط أداة سمحت بها بالفعل. لذلك أرسل ترويسة التجربة `mcp-client-2026-09-15` **بدلًا من** `mcp-client-2025-11-20` (فهي تتضمن كل ما تفعله الأقدم) على Claude API أو Claude Models on Google Cloud (Anthropic managed).

معها، حين تطلب الـ API من خادم أدواته، تبدأ الاستجابة بكتلة `mcp_tool_listing` تسجّل ما عاد. أعد إرسال رسالة المساعد دون تغيير، واستمر في إرسال الترويسة، فتعيد الطلبات اللاحقة استخدام القائمة المسجلة. ولتثبيتها بنفسك انسخ `tools` من الكتلة إلى الـ toolset:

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

عندئذٍ لا تطلب الـ API من الخادم أدواته إطلاقًا؛ يحصل Claude على تلك المدخلات بالضبط، مع تطبيق `default_config` و`configs` فوقها.

:::caution[إنها تزيح كتلة النص لديك]
مع هذه الترويسة قد تكون `content[0]` كتلة `mcp_tool_listing`. الشيفرة التي تقرأ الكتلة الأولى بوصفها الإجابة يجب أن تتخطاها.
:::

## أبقِ المخططات خارج سياقك

يُرسل وصف كل أداة مفعّلة مع الطلب، فالفهرس الضخم يفرض ضريبة على كل دور. جواب الموصل هو `defer_loading: true`: يبقى الوصف خارج السياق الأولي، ويسحبه Claude عند الحاجة عبر Tool Search Tool.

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

اقرأها هكذا: *أجّل كل شيء ما عدا الأداة التي تبدأ بها هذه المهمة*. يقبل الـ toolset أيضًا `cache_control`، فيمكن أن يقع الفهرس المستقر خلف نقطة توقف [التخزين المؤقت للمطالبات](/docs/api/prompt-caching) بدل أن تُحاسب عليه من جديد في كل دور. للأرقام وراء ذلك — ولماذا *رفع* تأجيل الأدوات دقة الاختيار بدل أن يخفضها — راجع [ضريبة رموز MCP](/docs/claude-code/mcp-token-cost). وحين تكون *النتائج* لا التعريفات هي ما يغرق سياقك، فالجأ إلى [Programmatic Tool Calling](/docs/api/programmatic-tool-calling).

## ما الذي يعود

نوعان من كتل المحتوى يجب أن تعالجهما (إضافةً إلى `mcp_tool_listing` مع ترويسة `mcp-client-2026-09-15`، [انظر أعلاه](#ثبّت-قائمة-الأدوات)):

```json
{ "type": "mcp_tool_use", "id": "mcptoolu_...", "name": "echo",
  "server_name": "example-mcp", "input": { "param1": "value1" } }

{ "type": "mcp_tool_result", "tool_use_id": "mcptoolu_...", "is_error": false,
  "content": [ { "type": "text", "text": "Hello" } ] }
```

لاحظ `server_name` في كتلة الاستخدام: مع اتصال عدة خوادم، به تنسب كل استدعاء — وهو أساسي للتسجيل ولتحديد التكامل الذي أساء التصرف. و`is_error` حقل لا استثناء: أداة MCP الفاشلة تعود بوصفها *نتيجة*، فيجب أن تفحصها حلقتك بدل افتراض النجاح.

## الحدود التي تؤلم

<Callout type="warning" items={[
  "الأدوات فقط. من مواصفة MCP يدعم الموصل حاليًا استدعاءات الأدوات — لا المطالبات ولا الموارد. تحتاجها؟ شغّل عميلك الخاص واستخدم مساعدات MCP في الـ SDK.",
  "HTTPS البعيد فقط. يجب أن يكون الخادم متاحًا علنًا عبر HTTP (نقل Streamable HTTP أو SSE). لا يمكن وصل خادم stdio محلي بهذه الطريقة — فذلك ما يفعله Claude Code وتطبيقات سطح المكتب.",
  "ثغرات المنصات. موصل Messages API في مرحلة تجريبية على Claude API وClaude Platform on AWS وClaude Models on Google Cloud (Anthropic managed) وMicrosoft Foundry. أما Amazon Bedrock وClaude المُدار من Google على Google Cloud فليسا في القائمة. والترويسة الأحدث mcp-client-2026-09-15 لا تُقبل إلا على Claude API وGoogle Cloud (Anthropic managed).",
  "لا يوجد عدم احتفاظ بالبيانات. البيانات المتبادلة مع خوادم MCP — تعريفات الأدوات ونتائج التنفيذ — تخضع لسياسة الاحتفاظ القياسية لا ZDR.",
  "OAuth مسؤوليتك. تأخذ الـ API رمز authorization_token؛ والحصول عليه وتجديده قبل انتهائه عملك أنت.",
]} />

## المعيار نفسه، ثلاثة أسطح

- **API** (هذه الصفحة) — خوادم بعيدة عبر العنوان، بواسطة الموصل.
- **[Claude Code](/docs/claude-code/mcp)** — خوادم محلية وبعيدة في جلسات التطوير.
- **[التطبيقات](/docs/claude-app/connectors)** — يشغّل MCP ميزة Connectors.

تعلّم البروتوكول مرة واحدة فينتقل معك. وحده التوصيل يختلف.

## الثقة

:::warning[خادم MCP هو شيفرة إضافةً إلى صلاحية وصول]
لا تصل إلا الخوادم التي تثق بها، وقيّدها بأقل الصلاحيات عبر قائمة سماح، وتذكّر أن المحتوى الذي يعيده الخادم مُدخل غير موثوق قد يحمل [حقن المطالبات](/docs/security/prompt-injection). راجع خوادم الأطراف الثالثة قبل توصيلها — [مراجعة شيفرة الأطراف الثالثة](/docs/security/reviewing-third-party-code) و[تأمين خوادم MCP](/docs/security/securing-mcp-servers).
:::

<Flashcards title="مفردات موصل MCP" cards={[
  {front: "موصل MCP", back: "استدعاء خادم MCP بعيد مباشرةً من Messages API دون عميل MCP خاص بك."},
  {front: "mcp_servers", back: "حقل الطلب الذي يحمل الاتصال: type وعنوان https واسم name فريد وauthorization_token اختياري."},
  {front: "mcp_toolset", back: "مدخل في مصفوفة tools يحدد أي أدوات الخادم مفعّلة وكيف. يشير إلى الخادم عبر mcp_server_name."},
  {front: "default_config مقابل configs", back: "افتراضيات المجموعة كلها مقابل التعديلات لكل أداة. تغلب configs على default_config، التي تغلب افتراضيات النظام."},
  {front: "defer_loading", back: "يُبقي وصف الأداة خارج السياق الأولي حتى يبحث عنه Claude — علاج فهرس الأدوات المتضخم."},
  {front: "is_error في نتيجة الأداة", back: "أداة MCP الفاشلة تعيد كتلة نتيجة فيها is_error بقيمة true — لا استثناءً. افحصها في حلقتك."},
]} />

<Quiz title="اختبر نفسك" questions={[
  {q: "تريد أن يستخدم Claude فقط search_events وcreate_event من خادم تقويم. ما الشكل الصحيح للـ toolset؟", options: ["سردهما في مصفوفة allowed_tools في تعريف الخادم", "ضبط default_config.enabled على false ثم تفعيل هاتين الاثنتين في configs", "ضبط defer_loading على true في كل أداة أخرى"], answer: 1, explain: "تنتمي allowed_tools إلى الترويسة المهجورة mcp-client-2025-04-04. في الإصدارات الحالية تبني قائمة السماح بالتعطيل الافتراضي في default_config وتفعيل أدوات محددة في configs. أما defer_loading فيؤثر في كلفة السياق لا في الإذن."},
  {q: "فشل استدعاء أداة MCP. أين يظهر ذلك؟", options: ["كخطأ HTTP على طلب Messages", "ككتلة محتوى mcp_tool_result مع is_error بقيمة true", "تحذف الاستجابة استدعاء الأداة بصمت"], answer: 1, explain: "تعود الإخفاقات داخل الاستجابة ككتلة نتيجة فيها is_error بقيمة true. الشيفرة التي تفترض النجاح ستعرض بكل سرور استدعاءً فاشلًا على أنه حقيقة."},
  {q: "تحتاج إلى أن يقرأ Claude موارد MCP من خادم stdio محلي. هل يستطيع الموصل ذلك؟", options: ["نعم — اضبط type على stdio في mcp_servers", "لا — الموصل لـ HTTPS البعيد واستدعاءات الأدوات فقط؛ شغّل عميلك الخاص بمساعدات MCP في الـ SDK", "نعم، لكن على Bedrock فقط"], answer: 1, explain: "يدعم الموصل استدعاءات الأدوات على خوادم HTTPS المتاحة علنًا. خوادم stdio المحلية ومطالبات MCP وموارد MCP تحتاج إلى عميل خاص بك، وتوفر حزم SDK مساعدات له."},
  {q: "فهرس أدواتك يمتد على أربعة خوادم ويطغى على نافذة السياق في كل دور. ما أرخص خطوة أولى؟", options: ["الانتقال إلى نموذج بسياق أكبر", "ضبط default_config.defer_loading على true وإلغاء التأجيل فقط عن الأدوات التي تبدأ بها المهمة", "تقسيم العمل على أربعة طلبات منفصلة"], answer: 1, explain: "التحميل المؤجل يبقي الأوصاف خارج السياق حتى يبحث عنها Claude. يخفض ضريبة المخططات في كل دور دون خسارة أي قدرة — ويميل إلى تحسين اختيار الأدوات لأن عددًا أقل منها يزاحم السياق."},
]} />

<Callout type="takeaways" items={[
  "يستبدل الموصل عميل MCP بحقلين في الطلب — لكن لخوادم HTTPS البعيدة فقط ولاستدعاءات الأدوات فقط.",
  "mcp_servers هو الاتصال؛ وmcp_toolset في tools هو السياسة. يجب أن يقترن كل خادم بـ toolset واحد بالضبط.",
  "قائمة السماح (default_config.enabled بقيمة false مع configs صريحة) تتفوق على قائمة الحظر: الأدوات المضافة لاحقًا إلى الخادم تُتجاهل ولا تُمنح.",
  "defer_loading وcache_control هما أداتاك حين تبدأ مخططات الأدوات بالتهام نافذة السياق.",
  "عالج كتل mcp_tool_use وmcp_tool_result — بما فيها is_error، وهو حقل لا استثناء.",
  "تحقق من ترويسة التجربة قبل الإطلاق: mcp-client-2025-11-20 تعمل حيثما وُجد الموصل، وmcp-client-2026-09-15 تضيف تثبيت قائمة الأدوات على منصتين، وmcp-client-2025-04-04 مهجورة.",
]} />

## المصادر وقراءات إضافية

- [موصل MCP — وثائق Anthropic](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector) — المرجع المعتمد للحقول ودليل الترحيل.
- [مواصفة Model Context Protocol](https://modelcontextprotocol.io) — المعيار المفتوح نفسه، بما فيه التفويض.

## التالي

- [استخدام الأدوات / استدعاء الدوال](/docs/api/tool-use)
- [بناء الوكلاء على الـ API](/docs/api/building-agents)
- [ضريبة رموز MCP](/docs/claude-code/mcp-token-cost)
- [ابنِ أول خادم MCP لك وصِله](/docs/walkthroughs/first-mcp-server)
- [أداة بناء إعدادات MCP](/docs/tools/mcp-config-builder)

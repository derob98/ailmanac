# الانتقال من ChatGPT إلى Claude

> Source: https://derob98.github.io/ailmanac/ar/docs/models/claude-for-chatgpt-users · AILmanac (CC BY 4.0) · last verified 2026-12-23

الانتقال من ChatGPT إلى Claude دون البدء من الصفر: ما الذي ينتقل معك (الذاكرة، التعليمات، Projects، Custom GPTs، سجل المحادثات)، وما الذي يجب إعادة بنائه يدويًا، ومسار استيراد الذاكرة الرسمي، وخطة انتقال في ساعة واحدة.

<LevelBadge level="beginner" />

تستخدم ChatGPT منذ سنة أو أكثر. يعرف عملك ونبرتك والمشاريع التي تعود إليها باستمرار. ويبدو أن الانتقال يعني فقدان كل ذلك. في معظم الحالات لن تفقده. **جزء منه** ينتقل عبر استيراد رسمي، وجزء تعيد بناءه في نحو عشر دقائق، وجزء واحد (سجل محادثاتك الكامل) لا ينتقل إطلاقًا. معرفة أيّها أيّ هي الانتقال كله.

<Callout type="objectives" items={[
  "اعرف أي أصول ChatGPT تنتقل تلقائيًا، وأيّها تعيد بناءه، وأيّها يبقى خلفك",
  "شغّل مسار استيراد الذاكرة الرسمي في Claude وتحقق مما احتفظ به فعلًا",
  "حوّل تعليماتك المخصصة وProjects وCustom GPTs إلى ما يقابلها في Claude",
  "احتفظ بنسخة احتياطية من سجل ChatGPT الكامل قبل إلغاء أي شيء",
]} />

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
يذكر مركز مساعدة Anthropic أن استيراد الذاكرة متاح لخطط Free وPro وMax وUltra وTeam وEnterprise على الويب وClaude Desktop، باستثناء مؤسسات Enterprise التي ما زالت على تجربة الذاكرة القديمة. تصف Anthropic الاستيراد بأنه **تجريبي**: Claude "may not always successfully incorporate imported memories" (قد لا يدمج الذكريات المستوردة بنجاح دائمًا). تختلف أسماء القوائم بين تخطيط الإعدادات المحدّث (**Settings → Your Claude**) والتخطيط الأقدم (**Settings → Memory**). الخطط والقوائم تتغير، فتحقق من الصفحة المرتبطة قبل الاعتماد عليها.
</VerifyNote>

## خريطة الانتقال

كل أصل من أصول ChatGPT يقع في إحدى ثلاث فئات:

| ما لديك في ChatGPT | أين يذهب في Claude | كيف ينتقل |
| --- | --- | --- |
| **الذاكرة** (ما تعلّمه ChatGPT عنك) | [ذاكرة](/docs/claude-app/memory) Claude | **استيراد رسمي**: موجّه تصدير في ChatGPT، ثم لصقه في Claude |
| **التعليمات المخصصة** | **Instructions** في Settings → Your Claude ([التعليمات المخصصة](/docs/claude-app/custom-instructions)) | **نسخ ولصق**: نحو دقيقتين |
| **Projects** (ملفات + تعليمات) | [Projects](/docs/claude-app/projects) في Claude (المعرفة + تعليمات المشروع) | **إعادة بناء**: أعد رفع الملفات والصق التعليمات |
| **Custom GPTs** | **Project** في Claude (لشخصية بملفات مرجعية) أو **Skill** (لإجراء قابل للتكرار) | **إعادة بناء**: الصق تعليمات الـ GPT وأعد رفع ملفات معرفته |
| **GPT Actions** (استدعاءات واجهات برمجة خارجية) | [الموصلات](/docs/claude-app/connectors) (MCP) | **إعادة بناء**: ابحث عن موصّل لنفس الخدمة أو أعدّه |
| **Canvas** | [Artifacts](/docs/claude-app/artifacts) | لا شيء لنقله: الفكرة نفسها |
| **سجل المحادثات الكامل** | لا يُستورد | **يبقى خلفك**: صدّره كنسخة احتياطية واحتفظ به |

إذن الاستيراد يغطي الصف الأول فقط. كل ما عداه عليك، وهو في معظمه نسخ ولصق.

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

## الخطوة 0: انسخ ChatGPT احتياطيًا قبل أن تلمس أي شيء

افعل هذا أولًا، حتى لو ظننت أنك لن تنظر فيه أبدًا. محادثاتك القديمة هي الأصل الوحيد الذي لا ينقله أي استيراد، ولا يمكنك استعادتها بعد حذف الحساب.

<Steps items={[
  {title: "اطلب التصدير", body: "على الويب: قائمة الملف الشخصي ← Settings ← Data controls ← تحت Export data اختر Export ثم Confirm export. تطبيقا iOS وAndroid فيهما الخيار نفسه ضمن Data controls."},
  {title: "انتظر البريد الإلكتروني (قد يستغرق أيامًا)", body: "تقول OpenAI إن التصدير قد يستغرق حتى 7 أيام ليصل، وينتهي رابط التنزيل بعد 24 ساعة من استلامه. نزّله فور وصوله وأنت مسجّل الدخول إلى الحساب نفسه."},
  {title: "تحقق من أن ملف ZIP يُفتح", body: "تُخزَّن محادثاتك بصيغة JSON داخل ملف ZIP، وتقسّمها التصديرات الأكبر إلى عدة ملفات مرقّمة. إذا تعذّر فك ضغط ZIP، تقترح OpenAI طلب البيانات عبر بوابة الخصوصية Privacy Portal الخاصة بها."},
  {title: "أبقِه خاصًا", body: "يحتوي التصدير على كل ما كتبته في ChatGPT. احفظه كما تحفظ ملف كلمات المرور، لا في مجلد مشترك."},
]} />

<VerifyNote lastVerified="2026-12-23" source="https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data">
مركز مساعدة OpenAI: التصدير الذاتي متاح في ChatGPT Free وGo وPlus وPro ومساحات عمل Edu المؤهلة، لكنه **غير** متاح في مساحات عمل ChatGPT Business أو Enterprise أو ChatGPT for Healthcare، حيث تطلبه من مالك مساحة العمل. لا يمكن للتصدير استعادة محادثات حذفتها بالفعل.
</VerifyNote>

:::tip[سجلك لا يزال مفيدًا في Claude، لكن بانتقائية]
لا يوجد في Claude زر "استورد كل محادثاتي". لكن حفنة من المحادثات القديمة قد تكون ذات قيمة كبيرة: الخيط الطويل الذي حدّدت فيه أسعارك، أو الذي يضم قواعد التحرير لديك. انسخها إلى ملف نصي وأضفه إلى معرفة Project المناسب في Claude. لا ترفع التصدير بأكمله. كومة ضخمة من المحادثات القديمة تعطي Claude الكثير من الضوضاء وقدرًا ضئيلًا جدًا من الإشارة.
:::

## الخطوة 1: استورد ذاكرتك (5 دقائق)

لدى Claude مسار مدمج لهذا. لست بحاجة إلى كتابة موجّه التصدير بنفسك: يقدّم Claude واحدًا يطلب من المساعد الآخر سرد كل ما خزّنه عنك في كتلة شيفرة واحدة.

<Steps items={[
  {title: "افتح مسار الاستيراد في Claude", body: "Settings ← Your Claude (أو Settings ← Memory في التخطيط الأقدم) ← Import. يعرض موجّه التصدير الموصى به من Anthropic ومربع نص."},
  {title: "شغّل هذا الموجّه في ChatGPT", body: "الصقه في محادثة جديدة في ChatGPT. اقرأ المخرجات قبل نسخها: هذه فرصتك لحذف أي شيء حساس أو قديم، مثل وظيفة سابقة أو عنوان منزلك."},
  {title: "الصق النتيجة في Claude", body: "الصقها في مربع النص واختر Add to memory. يستخرج Claude المعلومات الرئيسية ويحفظها كمدخلات ذاكرة فردية يمكنك مراجعتها في لوحة الذاكرة."},
  {title: "تحقق مما احتفظ به فعلًا", body: "اختر See what Claude learned about you، أو اسأل في محادثة جديدة: \"I updated my memory. What did you learn about me?\" قارن الإجابة بما لصقته."},
]} />

ما تتوقعه من التحقق:

- **تفاصيل العمل تبقى، أما الطرائف الشخصية فقد لا تبقى.** تقول Anthropic إن ذاكرة Claude تركّز على الموضوعات المتعلقة بالعمل، لذا قد يُسقط Claude التفاصيل الشخصية التي لا علاقة لها بالعمل. هذا مقصود وليس خللًا.
- **ينقص شيء مهم؟** أضفه يدويًا: في Settings ← Your Claude اختر Open بجوار ذاكرة Claude واستخدم مربع "Tell Claude what to change"، أو اطلب ذلك من Claude في المحادثة.
- **قد يفوّت الاستيراد أشياء أيضًا.** الميزة موسومة بأنها تجريبية. إذا كان تصحيح قادم من ChatGPT مهمًا ("لا تقرّب الأرقام أبدًا في الملخصات المالية")، فلا تعتمد على الذاكرة لنقله. ضعه في تعليماتك (الخطوة 2)، حيث يسري على كل محادثة.

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
تغطي مقالة المساعدة نفسها الاتجاه المعاكس. يمكنك أن تطلب من Claude كتابة ذكرياته عنك حرفيًا، أو تنزيلها على الويب وClaude Desktop كملف .zip من ملفات Markdown من Settings ← Your Claude ← Export memory. في خطتي Team وEnterprise يظهر الخيار فقط إذا كانت المؤسسة تسمح للأعضاء بتصدير بياناتهم. فأنت لست محبوسًا: الانتقال يعمل في الاتجاهين.
</VerifyNote>

## الخطوة 2: انقل تعليماتك المخصصة (دقيقتان)

تقابل التعليمات المخصصة في ChatGPT **Instructions** على مستوى الحساب في Claude: Settings ← Your Claude ← Instructions (تُسمّى "Instructions for Claude" في التخطيط الأقدم). تقول Anthropic إن كل ما تضعه هناك يسري على جميع محادثاتك مع Claude.

لا تلصق بلا تمحيص. التعليمات المكتوبة لـ ChatGPT كثيرًا ما تتضمن حلولًا التفافية لعادات ChatGPT قد لا تحتاجها بعد الآن، وكل قاعدة غير ضرورية تجعل اتباع القواعد الأخرى أصعب. اطلب من Claude أولًا جولة تنظيف:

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

وسوم `<chatgpt_instructions>` ليست سحرًا. إنها فقط تحدد بوضوح أين يبدأ نصك الملصوق وأين ينتهي، وهي عادة تنجح جيدًا مع Claude ([وسوم XML](/docs/prompting/xml-tags)).

## الخطوة 3: أعد بناء Projects وCustom GPTs (10 دقائق لكل منها)

### Project في ChatGPT ← Project في Claude

هما الشيء نفسه تقريبًا: مساحة عمل بملفاتها وتعليماتها ومحادثاتها. أنشئ Project في Claude، وارفع الملفات نفسها إلى معرفته، والصق تعليمات الـ Project في **Set project instructions**. هناك اختلاف يجب معرفته: تشير Anthropic إلى أن السياق **لا يُشارَك بين المحادثات** في Project في Claude ما لم يكن في معرفة المشروع، لذا فكل ما تكتشفه محادثة وتحتاجه التالية يجب أن يوضع في ملف معرفة.

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/9517075-what-are-projects">
تتوفر Projects على جميع الخطط، بما فيها Free حيث يمكنك إنشاء خمسة منها. يجري طرح نسخة مُعاد تصميمها (محادثة واحدة تقسّم العمل إلى خيوط سحابية متوازية) بصيغة تجريبية على Pro وMax وUltra، ويتحكم مالكو Team وEnterprise في تفعيلها. تصف الخطوات في هذه الصفحة Projects الكلاسيكية. راجع [Projects](/docs/claude-app/projects) للنسختين.
</VerifyNote>

### Custom GPT ← Project أو Skill

يجمع الـ Custom GPT ثلاثة أشياء: التعليمات وملفات المعرفة وأحيانًا Actions. في Claude تتوزع بحسب *الغرض* من الـ GPT:

- **شخصية بمواد مرجعية** ("محرر صوت علامتنا التجارية الذي يعرف دليل أسلوبنا") ← **Project**. تصبح تعليمات الـ GPT تعليمات المشروع، وتصبح ملفات معرفته معرفة المشروع.
- **إجراء قابل للتكرار** ("حوّل ملاحظات الاجتماع إلى صيغة الملخص القياسية لدينا") ← **Skill**. تصف Anthropic الـ skills بأنها مجلدات من التعليمات والنصوص البرمجية والموارد يحمّلها Claude عندما تكون ذات صلة بالمهمة. لا تفتح محادثة خاصة لواحدة منها: يلتقطها Claude تلقائيًا. راجع [Skills والإضافات](/docs/power-user/skills-and-plugins).
- **Actions التي تستدعي واجهة برمجة خارجية** ← [موصّل](/docs/claude-app/connectors). لا يوجد تحويل تلقائي. إذا وُجد موصّل للخدمة نفسها فاستخدمه. وإلا فهذه مهمة للمطورين ([MCP](/docs/api/mcp)).

إذا بنيت الـ GPT بنفسك، فتعليماته في تبويب Configure بمحرر الـ GPT. انسخها قبل إلغاء اشتراكك. (تُنهي OpenAI Custom GPTs لصالح الإضافات على أي حال، راجع [ChatGPT لمستخدمي Claude](/docs/models/chatgpt-for-claude-users).)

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

## الخطوة 4: العادات التي تتغير

تنتقل معظم مهاراتك في كتابة الموجّهات: السياق الواضح والأمثلة وصيغة المخرجات المحددة تعمل على كل نموذج. يغطي [دليل النقل](/docs/models/porting-prompts-across-models) التفاصيل. بعض الأشياء ستبدو مختلفة في الأسبوع الأول:

- **اختر النموذج حسب المهمة لا حسب الاسم.** لتطبيق Claude محدد نماذج خاص به، والتشكيلة تتغير. راجع [أي Claude أستخدم؟](/docs/start-here/which-claude) و[النماذج والأسعار](/docs/whats-new/models-and-pricing) بدلًا من مطابقة "النموذج الذي كنت أستخدمه في ChatGPT" باسم في Claude.
- **أعطِه المستند كاملًا.** إذا كنت تقسّم الملفات الطويلة لـ ChatGPT، فجرّب أولًا لصق الكل أو رفعه. راجع [السياق الطويل](/docs/prompting/long-context) لمعرفة كيفية تنظيمه.
- **اطلب الـ artifact.** حيث كنت ستفتح Canvas، اطلب من Claude مستندًا أو صفحة أو تطبيقًا صغيرًا فيُفتح كـ[artifact](/docs/claude-app/artifacts) يمكنك تطويره تكراريًا.
- **حدود الاستخدام تعمل بشكل مختلف.** تقيس خطط Claude الاستخدام بطريقتها، لذا قد يبلغ روتين مكثف في ChatGPT الحدود عند نقاط مختلفة. راجع [الخطط والفوترة](/docs/claude-app/plans-and-billing).

## قائمة الانتقال في ساعة واحدة

<Steps items={[
  {title: "الدقيقة 0: اطلب تصدير بيانات ChatGPT", body: "قد يستغرق أيامًا ليصل، فابدأ به أولًا وواصل العمل."},
  {title: "الدقيقة 5: استورد الذاكرة", body: "Settings ← Your Claude ← Import، شغّل الموجّه في ChatGPT، راجع واحجب ما يلزم، ألصق، ثم اسأل Claude عمّا تعلّمه."},
  {title: "الدقيقة 15: انقل التعليمات المخصصة", body: "نظّفها بالموجّه أعلاه والصقها في Instructions."},
  {title: "الدقيقة 20: أعد بناء اثنين أو ثلاثة من أكثر Projects أو GPTs استخدامًا", body: "ليس كلها. أعد بناء ما فتحته الأسبوع الماضي. الباقي يمكن أن ينتظر حتى تفتقده فعلًا."},
  {title: "الأسبوع 1: شغّل الاثنين جنبًا إلى جنب", body: "احتفظ بـ ChatGPT أسبوعًا. في كل مرة يخطئ فيها Claude في شيء أصاب فيه ChatGPT، اعثر على التعليمة أو الملف أو الذاكرة الناقصة وأضفها."},
  {title: "عند وصول التصدير: نزّله خلال 24 ساعة", body: "تحقق من أنه يُفتح واحفظه بشكل خاص. وبعد ذلك فقط ألغِ أو احذف أي شيء في جانب ChatGPT."},
]} />

<Quiz questions={[
  {q: "أي أصل من أصول ChatGPT يجلبه مسار الاستيراد الرسمي في Claude؟", options: ["سجل محادثاتك الكامل", "ذاكرتك: ما تعلّمه المساعد عنك", "Custom GPTs الخاصة بك", "Projects الخاصة بك وملفاتها"], answer: 1, explain: "الاستيراد المدمج يغطي الذاكرة فقط. تُعاد بناء التعليمات وProjects وCustom GPTs بالنسخ واللصق، ويبقى سجل المحادثات في تصدير بيانات ChatGPT."},
  {q: "تستورد ذاكرتك فلا يذكر Claude هوايتك في ترميم الدراجات القديمة. ما السبب المرجّح؟", options: ["فشل الاستيراد ويجب تكراره", "تركّز ذاكرة Claude على الموضوعات المتعلقة بالعمل، لذا قد لا تحتفظ بالتفاصيل الشخصية غير ذات الصلة", "الخطط المجانية لا تستطيع استيراد الذاكرة", "لا تتحدث الذاكرة إلا بعد 30 يومًا"], answer: 1, explain: "تقول Anthropic إن ذاكرة Claude مصممة للتركيز على موضوعات العمل وقد لا تحتفظ بالتفاصيل الشخصية المستوردة التي لا علاقة لها بالعمل. أضفها يدويًا إن كانت مهمة."},
  {q: "يحوّل Custom GPT ملاحظات الاجتماعات إلى صيغة الملخص القياسية لفريقك. ما أفضل مقابل له في Claude؟", options: ["مدخل ذاكرة", "Skill، لأنه إجراء قابل للتكرار", "أسلوب", "موصّل"], answer: 1, explain: "الإجراء المتكرر خطوة بخطوة يناسب Skill، وهي ما يحمّله Claude عندما تتطلبها المهمة. أما الشخصية ذات الملفات المرجعية فتناسبها Project أكثر."},
]} />

<Callout type="takeaways" items={[
  "ابدأ بتصدير بيانات ChatGPT أولًا. إنه النسخة الوحيدة من سجل محادثاتك، وقد يستغرق أيامًا ليصل، وينتهي الرابط بعد 24 ساعة.",
  "تنتقل الذاكرة عبر الاستيراد الرسمي. راجع التصدير واحجب ما يلزم قبل اللصق، ثم اسأل Claude عمّا تعلّمه.",
  "تنتقل التعليمات المخصصة وProjects وCustom GPTs بالنسخ واللصق مع موجّه تنظيف. أعد بناء ما تستخدمه فعلًا فقط.",
  "كل ما يجب أن يسري دائمًا مكانه Instructions أو تعليمات المشروع، لا الذاكرة المستوردة التي هي تجريبية.",
]} />

## المصادر

- [Import and export your memory from Claude — Claude Help Center](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude): الخطط وخطوات الاستيراد وتنبيه التركيز على العمل وتصدير الذاكرة.
- [Use Claude's personalization features — Claude Help Center](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features): Instructions على مستوى الحساب مقابل تعليمات المشروع وskills.
- [What are projects? — Claude Help Center](https://support.claude.com/en/articles/9517075-what-are-projects): Projects في كل خطة ومعرفة المشروع وإعادة التصميم التجريبية.
- [What are skills? — Claude Help Center](https://support.claude.com/en/articles/12512176-what-are-skills): ما الـ skill وكيف يحمّله Claude.
- [Exporting your ChatGPT history and data — OpenAI Help Center](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data): خطوات التصدير ومهلتا 7 أيام و24 ساعة والخطط التي تستطيع التصدير.

## التالي

- **ثبّت الانتقال** ← [التعليمات المخصصة](/docs/claude-app/custom-instructions) · [Projects](/docs/claude-app/projects) · [الذاكرة عبر المحادثات](/docs/claude-app/memory)
- **انقل موجّهاتك أيضًا** ← [نقل الموجّهات بين النماذج](/docs/models/porting-prompts-across-models)
- **ما زلت تستخدم الاثنين؟** ← [ChatGPT لمستخدمي Claude](/docs/models/chatgpt-for-claude-users)، الخريطة نفسها مقروءة في الاتجاه الآخر

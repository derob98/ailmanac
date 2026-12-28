# Переход с ChatGPT на Claude

> Source: https://derob98.github.io/ailmanac/ru/docs/models/claude-for-chatgpt-users · AILmanac (CC BY 4.0) · last verified 2026-12-23

Как перейти с ChatGPT на Claude, не начиная с нуля: что переносится (память, инструкции, Projects, Custom GPTs, история чатов), что придётся перестроить вручную, официальный импорт памяти и план миграции на один час.

<LevelBadge level="beginner" />

Вы пользуетесь ChatGPT год или дольше. Он знает вашу работу, ваш тон, проекты, к которым вы постоянно возвращаетесь. Кажется, что при переходе всё это пропадёт. По большей части нет. **Часть** переносится официальным импортом, часть вы перестроите минут за десять, а одно (полная история чатов) не переносится вообще. Понять, что из этого что, и есть вся миграция.

<Callout type="objectives" items={[
  "Понять, какие ресурсы ChatGPT переносятся автоматически, какие нужно перестроить, а какие остаются позади",
  "Запустить официальный импорт памяти Claude и проверить, что он на самом деле сохранил",
  "Превратить свои пользовательские инструкции, Projects и Custom GPTs в их аналоги в Claude",
  "Сделать резервную копию всей истории ChatGPT, прежде чем что-либо отменять",
]} />

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
Справочный центр Anthropic указывает, что импорт памяти доступен на тарифах Free, Pro, Max, Ultra, Team и Enterprise в вебе и в Claude Desktop, кроме организаций Enterprise, которые всё ещё используют прежнюю версию памяти. Anthropic помечает импорт как **экспериментальный**: Claude "may not always successfully incorporate imported memories" (может не всегда успешно учитывать импортированные воспоминания). Названия меню различаются между обновлённым макетом настроек (**Settings → Your Claude**) и старым (**Settings → Memory**). Тарифы и меню меняются, поэтому проверьте страницу по ссылке, прежде чем на них полагаться.
</VerifyNote>

## Карта миграции

Каждый ресурс ChatGPT попадает в одну из трёх групп:

| Что у вас в ChatGPT | Куда это идёт в Claude | Как переносится |
| --- | --- | --- |
| **Память** (что ChatGPT узнал о вас) | [Память](/docs/claude-app/memory) Claude | **Официальный импорт**: промпт экспорта в ChatGPT, вставка в Claude |
| **Пользовательские инструкции** | **Instructions** в Settings → Your Claude ([пользовательские инструкции](/docs/claude-app/custom-instructions)) | **Копирование и вставка**: около 2 минут |
| **Projects** (файлы + инструкции) | [Projects](/docs/claude-app/projects) в Claude (знания + инструкции проекта) | **Перестроить**: заново загрузить файлы, вставить инструкции |
| **Custom GPTs** | **Project** в Claude (для персонажа со справочными файлами) или **Skill** (для повторяемой процедуры) | **Перестроить**: вставить инструкции GPT, заново загрузить его файлы знаний |
| **GPT Actions** (вызовы внешних API) | [Коннекторы](/docs/claude-app/connectors) (MCP) | **Перестроить**: найти или настроить коннектор для того же сервиса |
| **Canvas** | [Artifacts](/docs/claude-app/artifacts) | Переносить нечего: та же идея |
| **Полная история чатов** | Не импортируется | **Остаётся позади**: экспортируйте как резервную копию и сохраните |

Итак, импорт покрывает только первую строку. Всё остальное на вас, и это в основном копирование и вставка.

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

## Шаг 0: сделайте резервную копию ChatGPT, прежде чем что-то трогать

Сделайте это первым, даже если думаете, что никогда в неё не заглянете. Старые чаты — единственное, что не переносит ни один импорт, и после удаления аккаунта вернуть их нельзя.

<Steps items={[
  {title: "Запросите экспорт", body: "В вебе: меню профиля → Settings → Data controls → под Export data выберите Export, затем Confirm export. В приложениях для iOS и Android та же опция есть в Data controls."},
  {title: "Дождитесь письма (может занять дни)", body: "OpenAI сообщает, что экспорт может идти до 7 дней, а ссылка для скачивания истекает через 24 часа после получения. Скачайте сразу, как только придёт, оставаясь в том же аккаунте."},
  {title: "Проверьте, что ZIP открывается", body: "Ваши разговоры хранятся в ZIP в виде JSON, а большие экспорты делят их на несколько пронумерованных файлов. Если ZIP не распаковывается, OpenAI советует запросить данные через свой Privacy Portal."},
  {title: "Храните в тайне", body: "Экспорт содержит всё, что вы когда-либо вводили в ChatGPT. Храните его как файл с паролями, а не в общей папке."},
]} />

<VerifyNote lastVerified="2026-12-23" source="https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data">
Справочный центр OpenAI: самостоятельный экспорт доступен в ChatGPT Free, Go, Plus, Pro и подходящих рабочих пространствах Edu, но **не** в рабочих пространствах ChatGPT Business, Enterprise и ChatGPT for Healthcare, где нужно обратиться к владельцу рабочего пространства. Экспорт не может восстановить чаты, которые вы уже удалили.
</VerifyNote>

:::tip[История всё равно полезна в Claude, но выборочно]
В Claude нет кнопки «импортировать все мои чаты». Но несколько старых разговоров могут стоить многого: длинная ветка, где вы выработали расценки, или та, где записаны ваши правила редактуры. Скопируйте их в текстовый файл и добавьте в знания нужного Project в Claude. Не загружайте весь экспорт. Огромная куча старых чатов даёт Claude много шума и очень мало сигнала.
:::

## Шаг 1: импортируйте память (5 минут)

В Claude для этого есть встроенный процесс. Писать промпт экспорта самому не нужно: Claude предоставляет такой, который просит другого ассистента перечислить всё, что он сохранил о вас, в одном блоке кода.

<Steps items={[
  {title: "Откройте процесс импорта в Claude", body: "Settings → Your Claude (или Settings → Memory в старом макете) → Import. Он покажет рекомендованный Anthropic промпт экспорта и текстовое поле."},
  {title: "Запустите этот промпт в ChatGPT", body: "Вставьте его в новый чат ChatGPT. Прочитайте вывод, прежде чем копировать: это возможность удалить всё чувствительное или устаревшее, например прежнее место работы или домашний адрес."},
  {title: "Вставьте результат обратно в Claude", body: "Вставьте в текстовое поле и выберите Add to memory. Claude извлечёт ключевую информацию и сохранит её как отдельные записи памяти, которые можно просмотреть в панели памяти."},
  {title: "Проверьте, что он на самом деле сохранил", body: "Выберите See what Claude learned about you или спросите в новом чате: \"I updated my memory. What did you learn about me?\" Сравните ответ с тем, что вы вставили."},
]} />

Чего ждать от проверки:

- **Рабочие детали остаются, личные мелочи могут не остаться.** Anthropic сообщает, что память Claude сосредоточена на рабочих темах, поэтому Claude может отбросить личные детали, не связанные с работой. Это задумано, а не баг.
- **Не хватает чего-то важного?** Добавьте вручную: в Settings → Your Claude выберите Open рядом с памятью Claude и используйте поле «Tell Claude what to change», либо просто попросите Claude в чате.
- **Импорт тоже может что-то пропустить.** Функция помечена как экспериментальная. Если правка из ChatGPT важна («никогда не округляй числа в финансовых сводках»), не рассчитывайте, что память её перенесёт. Поместите её в инструкции (шаг 2), где она действует в каждом чате.

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
Та же справочная статья описывает обратное направление. Можно попросить Claude выписать дословно его воспоминания о вас или, в вебе и Claude Desktop, скачать их как .zip с файлами Markdown в Settings → Your Claude → Export memory. На тарифах Team и Enterprise эта опция появляется, только если организация разрешает участникам экспортировать свои данные. Так что вы не заперты: переход работает в обе стороны.
</VerifyNote>

## Шаг 2: перенесите пользовательские инструкции (2 минуты)

Пользовательские инструкции ChatGPT соответствуют **Instructions** Claude, действующим на весь аккаунт: Settings → Your Claude → Instructions (в старом макете «Instructions for Claude»). Anthropic сообщает, что всё, что вы там укажете, применяется ко всем вашим разговорам с Claude.

Не вставляйте вслепую. Инструкции, написанные для ChatGPT, часто содержат обходные приёмы для его привычек, которые вам могут быть уже не нужны, а каждое лишнее правило мешает выполнять остальные. Сначала пусть Claude наведёт порядок:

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

Теги `<chatgpt_instructions>` не волшебные. Они лишь чётко отмечают, где начинается и заканчивается вставленный текст, а это привычка, которая хорошо работает с Claude ([XML-теги](/docs/prompting/xml-tags)).

## Шаг 3: перестройте Projects и Custom GPTs (по 10 минут)

### Project в ChatGPT → Project в Claude

Это почти одно и то же: рабочее пространство со своими файлами, инструкциями и чатами. Создайте Project в Claude, загрузите те же файлы в его знания и вставьте инструкции Project в **Set project instructions**. Одно отличие, которое стоит знать: Anthropic отмечает, что контекст **не разделяется между чатами** в Project Claude, если его нет в знаниях проекта, поэтому всё, что выяснил один чат и что нужно следующему, должно попасть в файл знаний.

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/9517075-what-are-projects">
Projects доступны на всех тарифах, включая Free, где можно создать до пяти. Переработанная версия (один разговор, который делит работу на параллельные облачные потоки) выкатывается в бете на Pro, Max и Ultra, а владельцы Team и Enterprise решают, включена ли она. Шаги на этой странице описывают классические Projects. Обе версии см. в разделе [Projects](/docs/claude-app/projects).
</VerifyNote>

### Custom GPT → Project или Skill

Custom GPT объединяет три вещи: инструкции, файлы знаний и иногда Actions. В Claude они распределяются в зависимости от того, *для чего* был GPT:

- **Персонаж со справочным материалом** («наш редактор голоса бренда, знающий наш стайлгайд») → **Project**. Инструкции GPT становятся инструкциями проекта, его файлы знаний — знаниями проекта.
- **Повторяемая процедура** («превратить заметки встречи в наш стандартный формат сводки») → **Skill**. Anthropic описывает скиллы как папки с инструкциями, скриптами и ресурсами, которые Claude загружает, когда они относятся к задаче. Открывать для скилла отдельный чат не нужно: Claude подхватывает его автоматически. См. [Skills и плагины](/docs/power-user/skills-and-plugins).
- **Actions, вызывающие внешний API** → [коннектор](/docs/claude-app/connectors). Автоматической конверсии нет. Если для того же сервиса есть коннектор, используйте его. Иначе это задача для разработчика ([MCP](/docs/api/mcp)).

Если вы создали GPT сами, его инструкции находятся на вкладке Configure в редакторе GPT. Скопируйте их, прежде чем отменять подписку. (OpenAI всё равно сворачивает Custom GPTs в пользу плагинов, см. [ChatGPT для пользователей Claude](/docs/models/chatgpt-for-claude-users).)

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

## Шаг 4: привычки, которые меняются

Ваши навыки промптинга в основном переносятся: ясный контекст, примеры и заданный формат вывода работают на любой модели. Подробности — в [руководстве по переносу](/docs/models/porting-prompts-across-models). В первую неделю кое-что покажется другим:

- **Выбирайте модель по задаче, а не по названию.** В приложении Claude свой выбор моделей, и линейка меняется. Смотрите [Какой Claude мне использовать?](/docs/start-here/which-claude) и [модели и цены](/docs/whats-new/models-and-pricing), а не подбирайте «ту модель, что была в ChatGPT» к названию Claude.
- **Дайте ему документ целиком.** Если вы раньше резали длинные файлы для ChatGPT, сначала попробуйте вставить или загрузить всё целиком. О том, как его структурировать, см. [длинный контекст](/docs/prompting/long-context).
- **Просите артефакт.** Там, где вы открыли бы Canvas, попросите Claude о документе, странице или небольшом приложении, и оно откроется как [артефакт](/docs/claude-app/artifacts), который можно дорабатывать.
- **Лимиты использования работают иначе.** Тарифы Claude считают использование по-своему, поэтому интенсивная рутина из ChatGPT может упираться в лимиты в других местах. См. [тарифы и оплата](/docs/claude-app/plans-and-billing).

## Ваш чек-лист миграции на один час

<Steps items={[
  {title: "Минута 0: запросите экспорт данных ChatGPT", body: "Он может идти днями, поэтому начните с него и продолжайте работать."},
  {title: "Минута 5: импортируйте память", body: "Settings → Your Claude → Import, запустите промпт в ChatGPT, просмотрите и вычеркните лишнее, вставьте обратно, затем спросите Claude, что он узнал."},
  {title: "Минута 15: перенесите пользовательские инструкции", body: "Приведите их в порядок промптом выше и вставьте в Instructions."},
  {title: "Минута 20: перестройте два-три самых используемых Projects или GPT", body: "Не все. Перестройте те, что открывали на прошлой неделе. Остальные могут подождать, пока вы по ним действительно не заскучаете."},
  {title: "Неделя 1: пользуйтесь обоими параллельно", body: "Оставьте ChatGPT на неделю. Каждый раз, когда Claude ошибается там, где ChatGPT справлялся, найдите недостающую инструкцию, файл или запись памяти и добавьте."},
  {title: "Когда придёт экспорт: скачайте его в течение 24 часов", body: "Проверьте, что он открывается, и храните в тайне. Только после этого отменяйте или удаляйте что-либо на стороне ChatGPT."},
]} />

<Quiz questions={[
  {q: "Какой ресурс ChatGPT переносит официальный процесс импорта Claude?", options: ["Вашу полную историю чатов", "Вашу память: что ассистент узнал о вас", "Ваши Custom GPTs", "Ваши Projects и их файлы"], answer: 1, explain: "Встроенный импорт охватывает только память. Инструкции, Projects и Custom GPTs перестраиваются копированием и вставкой, а история чатов остаётся в вашем экспорте данных ChatGPT."},
  {q: "Вы импортируете память, а Claude не упоминает ваше хобби — реставрацию винтажных велосипедов. Какова вероятная причина?", options: ["Импорт не удался и его нужно повторить", "Память Claude сосредоточена на рабочих темах, поэтому она может не сохранять несвязанные личные детали", "На бесплатных тарифах нельзя импортировать память", "Память обновляется только через 30 дней"], answer: 1, explain: "Anthropic сообщает, что память Claude рассчитана на рабочие темы и может не сохранять импортированные личные детали, не связанные с работой. Если это важно, добавьте вручную."},
  {q: "Custom GPT превращает заметки встреч в стандартный формат сводки вашей команды. Каков его лучший аналог в Claude?", options: ["Запись в памяти", "Skill, потому что это повторяемая процедура", "Стиль", "Коннектор"], answer: 1, explain: "Повторяемая пошаговая процедура подходит для Skill, который Claude загружает, когда задача этого требует. Персонаж со справочными файлами лучше подходит для Project."},
]} />

<Callout type="takeaways" items={[
  "Начните с экспорта данных ChatGPT. Это единственная копия вашей истории чатов, он может идти днями, а ссылка истекает через 24 часа.",
  "Память переносится официальным импортом. Просмотрите и вычеркните лишнее в экспорте перед вставкой, затем спросите Claude, что он узнал.",
  "Пользовательские инструкции, Projects и Custom GPTs переносятся копированием и вставкой плюс промпт для наведения порядка. Перестраивайте только то, чем реально пользуетесь.",
  "Всё, что должно действовать всегда, относится к Instructions или инструкциям проекта, а не к импортированной памяти, которая экспериментальна.",
]} />

## Источники

- [Import and export your memory from Claude — Claude Help Center](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude): тарифы, шаги импорта, оговорка о рабочем фокусе и экспорт памяти.
- [Use Claude's personalization features — Claude Help Center](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features): Instructions аккаунта, инструкции проекта и скиллы.
- [What are projects? — Claude Help Center](https://support.claude.com/en/articles/9517075-what-are-projects): Projects на всех тарифах, знания проекта и бета-редизайн.
- [What are skills? — Claude Help Center](https://support.claude.com/en/articles/12512176-what-are-skills): что такое скилл и как Claude его загружает.
- [Exporting your ChatGPT history and data — OpenAI Help Center](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data): шаги экспорта, сроки в 7 дней и 24 часа и тарифы, которые могут экспортировать.

## Дальше

- **Закрепите переход** → [Пользовательские инструкции](/docs/claude-app/custom-instructions) · [Projects](/docs/claude-app/projects) · [Память между чатами](/docs/claude-app/memory)
- **Перенесите и свои промпты** → [Перенос промптов между моделями](/docs/models/porting-prompts-across-models)
- **Всё ещё пользуетесь обоими?** → [ChatGPT для пользователей Claude](/docs/models/chatgpt-for-claude-users), та же карта, прочитанная в обратном направлении

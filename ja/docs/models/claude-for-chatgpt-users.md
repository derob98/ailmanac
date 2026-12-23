# ChatGPT から Claude への乗り換え

> Source: https://derob98.github.io/ailmanac/ja/docs/models/claude-for-chatgpt-users · AILmanac (CC BY 4.0) · last verified 2026-12-23

ゼロからやり直さずに ChatGPT から Claude へ移る方法。引き継げるもの（メモリ、指示、Projects、Custom GPTs、チャット履歴）、手作業で作り直すもの、公式のメモリインポートの流れ、1時間の移行プランをまとめます。

<LevelBadge level="beginner" />

ChatGPT を1年以上使ってきたなら、あなたの仕事、口調、繰り返し戻ってくるプロジェクトを覚えているはずです。乗り換えるとそれをすべて失う気がするでしょう。でも、ほとんどは失いません。**一部**は公式のインポートで移り、一部は10分ほどで作り直せ、ひとつ（チャット履歴の全体）だけは移せません。どれがどれかを知ることが、移行のすべてです。

<Callout type="objectives" items={[
  "ChatGPT の資産のうち、自動で移るもの、作り直すもの、置いていくものを把握する",
  "Claude の公式メモリインポートを実行し、実際に何が保持されたかを確認する",
  "カスタム指示、Projects、Custom GPTs を Claude の対応する機能に置き換える",
  "解約する前に ChatGPT の全履歴をバックアップする",
]} />

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
Anthropic のヘルプセンターによると、メモリのインポートは Web と Claude Desktop 上の Free、Pro、Max、Ultra、Team、Enterprise プランで利用できます。ただし、従来のメモリ機能のままの Enterprise 組織は除きます。Anthropic はこのインポートを**実験的**と位置づけており、Claude は "may not always successfully incorporate imported memories"（インポートしたメモリを常にうまく取り込めるとは限らない）としています。メニュー名は、新しい設定レイアウト（**Settings → Your Claude**）と古いレイアウト（**Settings → Memory**）で異なります。プランやメニューは変わるため、頼る前にリンク先のページを確認してください。
</VerifyNote>

## 移行マップ

ChatGPT の資産は、次の3つのどれかに当てはまります。

| ChatGPT にあるもの | Claude での移行先 | 移し方 |
| --- | --- | --- |
| **メモリ**（ChatGPT があなたについて学んだこと） | Claude の[メモリ](/docs/claude-app/memory) | **公式インポート**：ChatGPT でエクスポート用プロンプトを実行し、Claude に貼り付け |
| **カスタム指示** | Settings → Your Claude の **Instructions**（[カスタム指示](/docs/claude-app/custom-instructions)） | **コピー＆ペースト**：約2分 |
| **Projects**（ファイル＋指示） | Claude の [Projects](/docs/claude-app/projects)（ナレッジ＋プロジェクト指示） | **作り直し**：ファイルを再アップロードし、指示を貼り付け |
| **Custom GPTs** | Claude の **Project**（参考ファイル付きのペルソナ向け）または **Skill**（繰り返し使う手順向け） | **作り直し**：GPT の指示を貼り付け、ナレッジファイルを再アップロード |
| **GPT Actions**（外部 API 呼び出し） | [コネクタ](/docs/claude-app/connectors)（MCP） | **作り直し**：同じサービス用のコネクタを探すか設定 |
| **Canvas** | [Artifacts](/docs/claude-app/artifacts) | 移すものはなし：同じ考え方 |
| **チャット履歴の全体** | インポートされない | **置いていく**：バックアップとしてエクスポートして保管 |

つまり、インポートが対象にするのは最初の行だけです。ほかはすべて自分で行いますが、ほとんどはコピー＆ペーストです。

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

## ステップ 0：何かに触れる前に ChatGPT をバックアップする

最初にこれを行ってください。見返すことはないと思っていても同じです。古いチャットは、どのインポートでも引き継げない唯一の資産で、アカウントを削除したあとは取り戻せません。

<Steps items={[
  {title: "エクスポートを申請する", body: "Web では、プロフィールメニュー → Settings → Data controls → Export data の下で Export を選び、Confirm export を押します。iOS と Android のアプリにも Data controls に同じ項目があります。"},
  {title: "メールを待つ（数日かかることも）", body: "OpenAI によると、エクスポートが届くまで最大7日かかることがあり、ダウンロードリンクは受信から24時間で失効します。届いたらすぐ、同じアカウントにサインインしたままダウンロードしてください。"},
  {title: "ZIP が開けるか確認する", body: "会話は ZIP 内に JSON として保存され、大きなエクスポートでは番号付きの複数ファイルに分割されます。ZIP が展開できない場合、OpenAI は Privacy Portal からデータを請求することを勧めています。"},
  {title: "非公開で保管する", body: "エクスポートには、ChatGPT に入力したすべての内容が含まれます。共有フォルダではなく、パスワードファイルと同じように保管してください。"},
]} />

<VerifyNote lastVerified="2026-12-23" source="https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data">
OpenAI のヘルプセンターによると、セルフサービスのエクスポートは ChatGPT Free、Go、Plus、Pro と対象の Edu ワークスペースで利用できますが、ChatGPT Business、Enterprise、ChatGPT for Healthcare のワークスペースでは**利用できず**、ワークスペースの管理者に依頼します。すでに削除したチャットはエクスポートでは復元できません。
</VerifyNote>

:::tip[履歴は Claude でも役に立ちます。ただし選んで使います]
Claude には「すべてのチャットをインポート」ボタンはありません。ただし、価格設定を詰めた長いスレッドや編集ルールを決めたスレッドなど、少数の古い会話には大きな価値があります。それらをテキストファイルにコピーし、該当する Claude の Project のナレッジに追加してください。エクスポート全体はアップロードしないでください。古いチャットの山は、Claude にとってノイズが多くシグナルがほとんどありません。
:::

## ステップ 1：メモリをインポートする（5分）

Claude にはこのための組み込みの流れがあります。エクスポート用プロンプトを自分で書く必要はありません。Claude が用意するプロンプトで、もう一方のアシスタントに、あなたについて保存している内容をすべて1つのコードブロックにまとめて出力させます。

<Steps items={[
  {title: "Claude でインポートの画面を開く", body: "Settings → Your Claude（古いレイアウトでは Settings → Memory）→ Import。Anthropic 推奨のエクスポート用プロンプトとテキストボックスが表示されます。"},
  {title: "そのプロンプトを ChatGPT で実行する", body: "新しい ChatGPT のチャットに貼り付けます。コピーする前に出力を読んでください。古い勤務先や自宅の住所など、機密や古くなった内容を削除する機会です。"},
  {title: "結果を Claude に貼り戻す", body: "テキストボックスに貼り付け、Add to memory を選びます。Claude が重要な情報を抽出し、メモリのパネルで確認できる個別のメモリ項目として保存します。"},
  {title: "実際に何が保持されたかを確認する", body: "See what Claude learned about you を選ぶか、新しいチャットで次のように尋ねます：\"I updated my memory. What did you learn about me?\" 返ってきた答えを、貼り付けた内容と見比べます。"},
]} />

確認時に想定しておくこと：

- **仕事の詳細は残り、個人的な雑多な情報は残らないことがあります。** Anthropic によると、Claude のメモリは仕事関連のトピックを中心にしているため、仕事と無関係な個人的な詳細は落とされることがあります。これは仕様であり、不具合ではありません。
- **大事なものが抜けていたら？** 手作業で追加します。Settings → Your Claude で Claude のメモリの横にある Open を選び、「Tell Claude what to change」ボックスを使うか、チャットで Claude に頼みます。
- **インポートが取りこぼすこともあります。** この機能は実験的とされています。ChatGPT で行った重要な訂正（「財務サマリーでは数値を丸めない」など）は、メモリが引き継ぐと期待しないでください。すべてのチャットに適用される指示（ステップ 2）に入れておきます。

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
同じヘルプ記事は逆方向も扱っています。Claude に自分についてのメモリをそのまま書き出してもらうことも、Web と Claude Desktop では Settings → Your Claude → Export memory から Markdown ファイルの .zip としてダウンロードすることもできます。Team と Enterprise プランでは、組織がメンバー自身のデータのエクスポートを許可している場合にのみ、このオプションが表示されます。つまり囲い込まれることはなく、移行は双方向で可能です。
</VerifyNote>

## ステップ 2：カスタム指示を移す（2分）

ChatGPT のカスタム指示は、Claude のアカウント全体に適用される **Instructions**（Settings → Your Claude → Instructions。古いレイアウトでは "Instructions for Claude"）に対応します。Anthropic によると、ここに入れた内容は Claude とのすべての会話に適用されます。

そのまま貼り付けないでください。ChatGPT 向けに書いた指示には、もう不要かもしれない ChatGPT の癖への対策が含まれていることが多く、不要なルールが1つ増えるごとに他のルールが守られにくくなります。まず Claude に整理させましょう。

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

`<chatgpt_instructions>` タグに魔法はありません。貼り付けたテキストの始まりと終わりをはっきり示すだけで、Claude ではよく効く習慣です（[XML タグ](/docs/prompting/xml-tags)）。

## ステップ 3：Projects と Custom GPTs を作り直す（各10分）

### ChatGPT の Project → Claude の Project

この2つはほぼ同じものです。ファイル、指示、チャットを備えたワークスペースです。Claude の Project を作成し、同じファイルをそのナレッジにアップロードし、Project の指示を **Set project instructions** に貼り付けます。知っておくべき違いが1つあります。Anthropic によると、Claude の Project ではコンテキストは**チャット間で共有されません**。プロジェクトのナレッジにあるものだけが共有されるため、あるチャットで分かったことで次のチャットにも必要なものは、ナレッジファイルに入れてください。

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/9517075-what-are-projects">
Projects はすべてのプランで利用でき、Free でも最大5つまで作成できます。再設計された版（1つの会話が作業を並列のクラウドスレッドに分ける）は、Pro、Max、Ultra でベータとして順次提供されており、Team と Enterprise では管理者が有効にするかを決めます。このページの手順は従来の Projects を説明しています。両方の版については [Projects](/docs/claude-app/projects) を参照してください。
</VerifyNote>

### Custom GPT → Project または Skill

Custom GPT は、指示、ナレッジファイル、場合によっては Actions の3つをまとめたものです。Claude では、その GPT が*何のためのものか*によって分かれます。

- **参考資料を持つペルソナ**（「スタイルガイドを知っている自社のブランドボイス編集者」）→ **Project**。GPT の指示はプロジェクト指示に、ナレッジファイルはプロジェクトのナレッジになります。
- **繰り返し使う手順**（「会議メモを自社の標準フォーマットの要約にする」）→ **Skill**。Anthropic は、スキルを、タスクに関係するときに Claude が読み込む指示、スクリプト、リソースのフォルダだと説明しています。専用のチャットを開く必要はなく、Claude が自動で使います。[Skills とプラグイン](/docs/power-user/skills-and-plugins)を参照してください。
- **外部 API を呼び出す Actions** → [コネクタ](/docs/claude-app/connectors)。自動変換はありません。同じサービス用のコネクタがあればそれを使い、なければ開発者の作業になります（[MCP](/docs/api/mcp)）。

自分で GPT を作った場合、その指示は GPT エディタの Configure タブにあります。サブスクリプションを解約する前にコピーしてください。（OpenAI は Custom GPTs をプラグインに置き換えて廃止する方向です。[Claude ユーザーのための ChatGPT](/docs/models/chatgpt-for-claude-users) を参照。）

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

## ステップ 4：変わる習慣

プロンプトの技術はほとんどそのまま使えます。明確なコンテキスト、例、出力形式の指定は、どのモデルでも有効です。詳細は[ポーティングガイド](/docs/models/porting-prompts-across-models)にあります。最初の1週間は、いくつか違和感があるでしょう。

- **名前ではなく仕事でモデルを選ぶ。** Claude のアプリには独自のモデルセレクタがあり、ラインナップは変わります。「ChatGPT で使っていたモデル」を Claude のどれかに当てはめるのではなく、[どの Claude を使うべき？](/docs/start-here/which-claude)と[モデルと料金](/docs/whats-new/models-and-pricing)を確認してください。
- **ドキュメントを丸ごと渡す。** ChatGPT 向けに長いファイルを分割していたなら、まず全体を貼り付けるかアップロードしてみてください。構成のしかたは[長いコンテキスト](/docs/prompting/long-context)を参照。
- **アーティファクトを頼む。** Canvas を開く場面では、Claude にドキュメント、ページ、小さなアプリを頼むと、反復できる[アーティファクト](/docs/claude-app/artifacts)として開きます。
- **使用量の上限の仕組みが違う。** Claude のプランは独自の方法で使用量を計測するため、ChatGPT でよく使っていた習慣では、別のタイミングで上限に達することがあります。[プランと請求](/docs/claude-app/plans-and-billing)を参照してください。

## 1時間の移行チェックリスト

<Steps items={[
  {title: "0分：ChatGPT のデータエクスポートを申請", body: "届くまで数日かかることがあるので、最初に始めて作業を続けましょう。"},
  {title: "5分：メモリをインポート", body: "Settings → Your Claude → Import で、ChatGPT でプロンプトを実行し、確認と伏せ字処理をして貼り戻し、Claude に何を学んだか尋ねます。"},
  {title: "15分：カスタム指示を移す", body: "上のプロンプトで整理し、Instructions に貼り付けます。"},
  {title: "20分：よく使う Projects や GPT を2〜3個作り直す", body: "全部ではありません。先週開いたものを作り直しましょう。残りは、本当に必要になるまで待てます。"},
  {title: "第1週：両方を並行して使う", body: "ChatGPT を1週間残します。ChatGPT ができたことを Claude が間違えるたびに、足りない指示、ファイル、メモリを見つけて追加します。"},
  {title: "エクスポートが届いたら：24時間以内にダウンロード", body: "開けることを確認し、非公開で保管します。それから初めて、ChatGPT 側の解約や削除を行いましょう。"},
]} />

<Quiz questions={[
  {q: "Claude の公式インポートが ChatGPT から取り込む資産はどれですか？", options: ["チャット履歴の全体", "メモリ：アシスタントがあなたについて学んだこと", "Custom GPTs", "Projects とそのファイル"], answer: 1, explain: "組み込みのインポートが対象とするのはメモリだけです。指示、Projects、Custom GPTs はコピー＆ペーストで作り直し、チャット履歴は ChatGPT のデータエクスポートに残ります。"},
  {q: "メモリをインポートしたのに、Claude がヴィンテージ自転車のレストアという趣味に触れません。考えられる理由は？", options: ["インポートに失敗したので再実行が必要", "Claude のメモリは仕事関連のトピックを中心にしているため、無関係な個人情報は保持されないことがある", "無料プランではメモリをインポートできない", "メモリは30日後にしか更新されない"], answer: 1, explain: "Anthropic によると、Claude のメモリは仕事のトピックを中心にするよう設計されており、仕事と無関係なインポートされた個人情報は保持しないことがあります。重要なら手作業で追加してください。"},
  {q: "ある Custom GPT が、会議メモをチームの標準の要約フォーマットに変換します。Claude での最適な対応物は？", options: ["メモリの項目", "Skill。繰り返し使う手順だから", "スタイル", "コネクタ"], answer: 1, explain: "繰り返し使うステップごとの手順は Skill に向いており、Claude はタスクが必要とするときにそれを読み込みます。参考ファイル付きのペルソナは Project のほうが向いています。"},
]} />

<Callout type="takeaways" items={[
  "まず ChatGPT のデータエクスポートを始めましょう。これがチャット履歴の唯一のコピーで、届くまで数日かかることがあり、リンクは24時間で失効します。",
  "メモリは公式インポートで移ります。貼り付ける前にエクスポートを確認して伏せ字処理をし、貼ったあとで Claude に何を学んだか尋ねましょう。",
  "カスタム指示、Projects、Custom GPTs は、コピー＆ペーストと整理用プロンプトで移します。実際に使っているものだけを作り直しましょう。",
  "常に適用すべき内容は、実験的なインポートされたメモリではなく、Instructions かプロジェクト指示に入れましょう。",
]} />

## 出典

- [Import and export your memory from Claude — Claude Help Center](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude)：プラン、インポートの手順、仕事中心という注意点、メモリのエクスポート。
- [Use Claude's personalization features — Claude Help Center](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features)：アカウント全体の Instructions、プロジェクト指示、スキルの違い。
- [What are projects? — Claude Help Center](https://support.claude.com/en/articles/9517075-what-are-projects)：全プランの Projects、プロジェクトのナレッジ、ベータの再設計。
- [What are skills? — Claude Help Center](https://support.claude.com/en/articles/12512176-what-are-skills)：スキルとは何か、Claude がどう読み込むか。
- [Exporting your ChatGPT history and data — OpenAI Help Center](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data)：エクスポートの手順、7日と24時間のタイミング、エクスポートできるプラン。

## 次のステップ

- **移行を定着させる** → [カスタム指示](/docs/claude-app/custom-instructions) · [Projects](/docs/claude-app/projects) · [チャットをまたぐメモリ](/docs/claude-app/memory)
- **プロンプトも持っていく** → [モデル間でのプロンプトの移植](/docs/models/porting-prompts-across-models)
- **まだ両方使っている？** → [Claude ユーザーのための ChatGPT](/docs/models/chatgpt-for-claude-users)。同じマップを逆方向から読んだものです

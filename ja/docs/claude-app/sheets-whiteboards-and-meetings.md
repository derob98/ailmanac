# Claude Sheets・Whiteboards・Meetings

> Source: https://derob98.github.io/ailmanac/ja/docs/claude-app/sheets-whiteboards-and-meetings · AILmanac (CC BY 4.0) · last verified 2026-11-12

2026年11月10日、Claudeはスプレッドシート、ホワイトボード、会議参加者を手に入れ、Dashboards を Claude Data に改名しました。報道は「何ができるか」を伝えました。このページは「何ができないか」を扱います — 10万セルの上限、144個の関数、存在しないピボットテーブルと検索・置換、規制対象チームを締め出す HIPAA/ZDR の空白、そして Claude が通話から黙って退出する唯一の挙動です。

<LevelBadge level="beginner" />

# Claude Sheets・Whiteboards・Meetings

**2026年11月10日**、Claudeは作業ファイルを*生成する*チャット窓から、作業ファイルが*存在する場所*へと変わり始めました。4つの機能が同時に登場しました。

- **Claude Sheets** — Claudeの中に入った本物のスプレッドシート(ベータ)。
- **Claude Whiteboards** — 共有のビジュアルボード(ベータ)。
- **Claude Meetings** — Google Meet の通話に名前付きの参加者として入るClaude。
- **Claude Data** — Dashboards ベータが改名され、一般提供(GA)になったもの。

どの媒体も、これらが*何であるか*は数時間のうちに報じました。しかし、これらが**何ではないか**を書き残した人はほとんどいません。本当の判断はその「できないこと」の一覧にあります。ワークフローをClaudeに移せるのか、Excelに残すしかないのかを決めるからです。

<Callout type="objectives" items={[
  "Claude Sheets の正確なハード制限: 10万セル、144関数、そしてベータにない11の機能",
  "Sheets と Claude Data のデータモデルが正反対である理由 — そして実際にどちらが必要か",
  "HIPAA対応、CMEK、ゼロデータ保持の組織を締め出すコンプライアンス上の空白",
  "オーナーがスイッチを入れるまでユーザーにはすべてが見えない、Enterprise のデフォルト設定",
  "共有シートでバージョン履歴の復元が引き起こす破壊的な動作",
  "通話の途中で Claude が自分から会議を抜ける条件",
  "「インタラクティブコネクタ」と既存のコネクタの違い — 一覧が長くなったのではなく、仕組みが別物",
]} />

<VerifyNote lastVerified="2026-11-12" source="https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets">
Sheets、Whiteboards、Meetings はいずれもこのページの日付時点で**ベータ**で、機能一覧は毎週動きます。以下の「未対応」の項目のいくつかは、1か月以内に出荷されてもおかしくない類のものです。数値は Anthropic ヘルプセンターの [Sheets](https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets) と [Whiteboards](https://support.claude.com/en/articles/18324319-get-started-with-claude-whiteboards) の記事、およびローンチ発表に基づき、すべて2026-11-12に確認しました。**未解決の情報源の食い違いが1件あります:** Anthropic 自身のローンチ記事は Claude Meetings を「近日公開」としていますが、同日の TechCrunch の記事は Team と Enterprise でベータとして開始されたと報じています。Meetings の提供状況は未確定として扱い、計画に組み込む前にヘルプセンターで確認してください。
</VerifyNote>

## プラン対応表

| サーフェス | 状態 | プラン | Enterprise のデフォルト |
| --- | --- | --- | --- |
| **Claude Sheets** | ベータ | Pro、Max、Ultra、Team、Enterprise | オーナーが有効化するまで**オフ** |
| **Claude Whiteboards** | ベータ | Pro、Max、Ultra、Team、Enterprise | オーナーが有効化するまで**オフ** |
| **Claude Data** | **GA**(旧 Dashboards ベータ) | すべての有料プラン | **2026年11月19日**からデフォルトでオン |
| **Claude Meetings** | ベータ / 発表済み — 上の注記を参照 | Team、Enterprise | 管理者による制御 |

つまずきやすい点が2つあります。

**Freeプランでは何も使えません。** Sheets と Whiteboards は Pro から利用できます。10月8日に Docs、Slides、Design がベータを終了し、Freeを含むすべてのプランで使えるようになったときよりも、線引きが厳しくなっています。

**Enterprise では、誰かがオンにするまでオフです。** Team プランでは Sheets と Whiteboards がデフォルトで有効ですが、Enterprise では違います。ローンチ記事を読んだ Enterprise ユーザーが Artifacts タブに Sheets のタイルを見つけられなくても、故障ではありません — オーナーが組織設定で有効にする必要があります。また Whiteboards は **Claude for Teachers では一切利用できません**。

## Claude Sheets: 本当の姿

Sheets が「Claudeが .xlsx を生成してくれる」ものと違う点は、**Claudeがあなたと同じシートの中でセルを編集し**、変更のたびにその内容を示すこと、そしてシートがチームで開いて共同編集できる共有可能なアーティファクトであることです。ダウンロードではなく、生きた作業面です。

使い方は2通りです。任意のチャットで頼む(「キャンペーン管理表を作って」)か、**Artifacts タブ**を開いて Sheets のタイルを選ぶ(内容を説明するか、白紙から始める)かです。

### ベータに入っているもの

- **144個の関数。** 「Excelの関数ライブラリ」ではありません。144個です。
- 自分で書く数式と、セルの直接編集 — これはスプレッドシートであって、プロンプト入力欄ではありません。
- **条件付き書式**、ドロップダウン、チェックボックス。
- グラフ: 棒、折れ線、円、その他の種類。
- 複数タブ。
- **セルコメント**と複数ユーザーの同時編集。
- CSV、Google スプレッドシート、Excel からの**インポート**。.xlsx または CSV への**エクスポート**、またはパートナーアプリへの「送信」。
- 復元付きのバージョン履歴。

### 厳しい上限

**1つのシートに入るのは最大10万セルです。**

この数字は少し立ち止まる価値があります。スプレッドシートに慣れた人は「10万」を「十分」と読みますが、そうとは限りません。10万セルは**20列 × 5,000行**の表です。20指標の1年分の日次データは7,300セルで、余裕があります。中規模の店舗の1か月分の取引単位のエクスポートは、そうはいきません。しかも上限は*セル*単位なので、書式だけ設定した空に見える列も数えられます。

ワークフローを移す前に計算してください: 列 × 行を、タブごとに、合計します。

### 未対応のもの

この一覧こそが実際の判断基準なので、全体を載せます。ベータにないもの:

| カテゴリ | 利用できない機能 |
| --- | --- |
| **データ操作** | ピボットテーブル、**検索と置換**、複数列の並べ替え、フィルタービュー、複数選択ドロップダウン |
| **ガバナンス** | 保護された範囲 |
| **エクスポート** | PDF エクスポート |
| **Excel の高度な機能** | マクロ、VBA、Power Query、DAX、印刷レイアウト |
| **データの鮮度** | **Sheets は接続済みアプリからライブデータを取得できない** |
| **モバイル** | 基本的な**読み取り専用**アクセスのみ |

このうち3つは特に取り上げる価値があります。

**検索と置換がない。** これは高度な機能ではなく `Ctrl+H` です。それがないことは、ベータの現在地を正直に示しています。これはClaudeと一緒に組み立て、考えるためのスプレッドシートであり、一括の機械的な作業をするためのものではありません。想定されている答えは、*Claudeに頼んで*変更してもらうことです。それは機能しますが、キー操作よりも遅く、結果の決定性も劣ります。

**保護された範囲がない。** 複数ユーザー編集と、セルに書き込むエージェントが組み合わさると、何もロックできない共有ドキュメントになります。計画用のトラッカーなら問題ありません。意思決定に使うシートなら、どのセルも変わりうると考えてください。

**接続済みアプリからのライブデータがない。** 次のセクションを参照してください — これは Sheets に関する最も重要なアーキテクチャ上の事実です。

<Callout type="warning" items={[
  "バージョン履歴の復元は破壊的です。シートを以前のバージョンに復元すると、その時点以降のすべての編集 — 共同編集者のものも含む — が削除されます。複数人がリアルタイムで編集しているシートでは、「ちょっと巻き戻そう」は個人の元に戻す操作ではなく、全員に影響する操作です。",
]} />

## Sheets と Claude Data はデータモデルが正反対

この2つは同じ日に出たため混同されやすいのですが、正反対の前提で作られており、取り違えることがここで最も高くつく間違いです。

| | **Claude Sheets** | **Claude Data** |
| --- | --- | --- |
| 数値の置き場所 | **シートの中。** 入力、インポート、またはClaudeが書き込んだもの | **ウェアハウスやCRMの中。** Claudeがクエリする |
| 鮮度 | **スナップショット。** 接続アプリからライブデータを取得できない | **ライブ**。キャッシュと設定可能な更新頻度つき |
| 誰が信頼できるか | その場にいた人 | データチームが出す**認定済みクエリ定義** |
| 編集モデル | 誰でもどのセルでも編集できる | クエリで定義。閲覧者を特定のクエリに限定できる |
| 向いている用途 | トラッカー、予算、計画、単発の分析、試作モデル | レポート、全員が一致すべき指標、データストーリーテリング |

決め手は Claude Data の**認定クエリ**機能です。データチームが全員の使うべきクエリを認定でき、まさに2つのダッシュボードが同じ数字で食い違わないようにするためのものです。これはガバナンスの仕組みです。Sheets に同等のものはなく、それは設計上の判断です — ドキュメントであり、ドキュメントはずれていくものだからです。

つまり、その数字が明日も、全員にとって同じ数字でなければならないなら、**Claude Data** の領分です。何かを考えている最中なら **Sheets** の領分です。ウェアハウス側は [Claude Dashboards と Claude Motion](/docs/claude-app/dashboards-and-motion) のページで詳しく扱っています — そこでの「Dashboards」という名前は現在 **Claude Data** であり、そこに書かれたベータのプラン制限は GA で解除された点に注意してください。

## コンプライアンスの空白

Sheets について、Anthropic は **HIPAA、CMEK、ZDR にはまだ対応していない**と述べています — ベータの制限です。Whiteboards にも同様の制限があり、HIPAA対応組織では利用できず、ゼロデータ保持の構成の対象外です。

率直に受け止めてください。スプレッドシートに最も困っている組織 — 病院、クリニック、保険会社、BAA の下にあるすべての組織 — と、ゼロデータ保持を交渉で勝ち取ったセキュリティ重視の企業は、まさに**この2つのサーフェスを今は使えない**組織です。あなたの組織がHIPAA対応またはZDRなら、タイルが表示されないかもしれません。表示されても、使えば、自分が前提にしている契約の枠外になります。実データを入れる前に、その契約の担当者に確認してください。

## Claude Whiteboards: 考えるための場、意図的に隔離されている

ホワイトボードは、あなた、チームメイト、Claudeが一緒に作業するアーティファクトです。**頭の中の考えを口述**する(マイクに話す)、入力する、スケッチする — するとClaudeが関連するアイデアをグループ化し、手順を並べ、依存関係をつなぎ、図形と矢印として描きます。口述入力は英語、フランス語、ドイツ語、スペイン語、中国語、日本語、韓国語を含む**25言語**に対応します。

構造が固まったら、Claudeがボードをドキュメントやスライドに変換します。

<Steps
  items={[
    {title: "始める", body: "任意のチャットで頼む(「新製品ローンチを計画するホワイトボードを始めて」)か、Artifacts タブを開いて Whiteboards のタイルを選びます。"},
    {title: "整理せず、吐き出す", body: "構造化せずにそのまま口述または貼り付けます。価値はClaudeがグループ化と順序付けをしてくれる点にあります — きれいな一覧を持ち込むと、この機能の意味が失われます。"},
    {title: "ライブで作業する", body: "ボードに参加している全員が同時に編集でき、そこにあるものを並べ替えられます。チームメイトを追従して、何を見ているかを確認できます。"},
    {title: "共有する", body: "メールで招待します。組織外の人を招待するには、先に組織設定を有効にする必要があります(Team/Enterprise)。"},
    {title: "変換する", body: "Claudeにボードをドキュメントやスライドに変換してもらう、Lucid、Miro、Zoho Vani に送る、または PNG をエクスポートします。"},
  ]}
/>

使い方を決める2つの制限があります。

**ホワイトボードにはインポートできません。** 既存の図もファイルも不可です。空の状態で始まり、その上で語られたことから育ちます。エクスポートは PNG かパートナーへの送信で、往復はできません。

**Claudeはホワイトボードから接続済みアプリを見られません。** ボード自身の内容だけで作業します。つまりホワイトボードは閉じた部屋です: ウェアハウスも Jira も Drive もありません。これは本物の制約で、ブレインストーミングの場としてはおそらく正しい制約ですが、「前四半期の数字をボードに持ってくる」のは手作業になります。

Whiteboards は **Web、Claude Desktop、Claude Mobile** で動き、他のClaude機能と同様に通常のプランの利用上限を消費します。

## Claude Meetings: 自動退出ルール

Claudeは **Google Meet** の通話に目に見える参加者として入ります。他のプラットフォームへの対応は後続とされています。通話中は、議論中の計画の下書き、タイムラインのホワイトボードへの配置、会議チャットでの質問への回答、接続済みの業務アプリから昨年の数字などを取得することができます。

使う前に知っておくべき設計上の細部です。

<Callout type="key" items={[
  "Claude は自分が参加者であることを名乗り、会議チャットに通知を投稿します — 黙って聞いているだけの存在にはなりません。",
  "管理者が許可していない限り、外部ゲストのいる通話には参加しません。",
  "Claude がすでに参加している通話に外部ゲストが入ってくると、Claude は自動的に退出します。"
]} />

3つ目のルールが、実際にチームを驚かせるものです。社内の計画会議が25分進み、Claudeが計画をライブで組み立てているところに、顧客や外部の協力者が入ってくると、**Claudeは自分で抜けます。** デフォルトとしてはプライバシーを守る、筋の通った設計です。ただし外部の人が参加するかもしれない通話では、Claudeがその場にいることを成果物の前提にしないでください。部屋のメンバーが変わりうる前にアーティファクトを保存しておきましょう。

## インタラクティブコネクタ: 一覧が長くなったのではなく、仕組みが別物

上記と同時に出荷され、誤って分類されがちです。すでにお持ちの[コネクタ](/docs/claude-app/connectors)は Model Context Protocol に基づいており、Claudeがアプリから**コンテキストを取得**します。**インタラクティブコネクタ**はパートナーのアプリケーションを**Claudeのインターフェースの内側**に埋め込むので、タブを切り替えずに作業できます。さらに組み込みスキルが付属しており、営業担当者は通話の準備を、会計担当者は財務データの確認をその場で行えます。

ローンチ時に挙げられたのは **Adobe、Atlassian、NetSuite**、およびベータの **Salesforce** と **Workday** です。**Claude auto-connect** は対象の Team と Enterprise プランでベータです。

ワークフローをどこに置くか決めるときに、この違いが効きます。取得型のコネクタは「Claudeがあなたのアプリを読む」こと、インタラクティブコネクタは「あなたのアプリがClaudeの中のパネルになる」ことを意味します。

## 5つのアーティファクト面から選ぶ

<Steps
  items={[
    {title: "会社全体で一致しなければならない数字", body: "Claude Data。認定クエリ、ライブ更新、閲覧者の範囲設定。5つのうちガバナンスの仕組みがあるのはこれだけです。"},
    {title: "いま検討中の数字", body: "Claude Sheets — 結果が10万セルに収まり、未対応の11機能を必要とせず、組織がHIPAA対応でもZDRでもない場合に限ります。"},
    {title: "まだ形になっていない構造", body: "Claude Whiteboards。非構造のまま入れ、グループ化と順序付けをして出し、ドキュメントやスライドに変換します。他のシステムを見られない点は受け入れてください。"},
    {title: "他の人に向けたストーリー", body: "Claude Docs または Slides — 2026年10月8日にベータを終了し、Freeを含むすべてのプランで利用できます。ホワイトボードの成果物の行き先として適していることが多いです。"},
    {title: "大量データでの本格的な分析", body: "やはり Excel、スプレッドシート、またはノートブックです。Claude Sheets から .xlsx や CSV をエクスポートし、ピボットテーブルや Power Query のある場所で仕上げます。"},
  ]}
/>

<PromptCard title="3回目ではなく1回目で使えるシートを手に入れる">
{`Build me a <WHAT IT IS> in a sheet.

Purpose: <THE DECISION THIS SHEET HAS TO SUPPORT>
Tracked per row: <THE UNIT — one campaign, one candidate, one invoice>
Columns I need: <LIST, with the type of each: text / date / currency / dropdown / checkbox / formula>
Dropdowns: <FIELD> should be a single-select from <OPTIONS>
Calculations: <WHAT SHOULD BE A FORMULA RATHER THAN TYPED>
Conditional formatting: flag <CONDITION> so it's visible at a glance
Tabs: <ONE TAB PER…>, plus a summary tab that reads from the others
Size: roughly <N> rows to start

Constraints you must respect:
- Stay under 100,000 cells total across all tabs.
- Use only single-select dropdowns (multi-select isn't supported).
- Don't rely on pivot tables, filter views or multi-column sort — build any summary as
  formulas on a dedicated tab instead.
- Every number I'll type by hand goes in one clearly-labeled input area; everything
  derived is a formula referencing it.

Tell me the cell count when you're done.`}
</PromptCard>

このプロンプトがこの形になっている理由は2つあります。シートが支える意思決定を明示することで、汎用的な表が適切な列に変わります — Anthropic 自身の指針も、シートが*何のためのもの*で、何を追跡したいかを伝えることです。そしてベータの制約を最初に述べておけば、Claudeがピボットテーブル前提の集計を提案して、あとでやり直す羽目になるのを防げます。

<Flashcards
  cards={[
    {front: "Claude Sheets のセル上限", back: "1シートあたり10万セル — 約20列 × 5,000行の表。上限は行ではなくセルを数え、書式だけ設定した空の列も含まれる。"},
    {front: "Sheets ベータの関数数", back: "144個。Excelのライブラリではなく、意図的に絞ったサブセット。"},
    {front: "Sheets ベータにないもの", back: "ピボットテーブル、検索と置換、複数列の並べ替え、フィルタービュー、複数選択ドロップダウン、保護された範囲、PDFエクスポート、マクロ、VBA、Power Query、DAX、印刷レイアウト。"},
    {front: "Sheets と Claude Data", back: "Sheets はスナップショットを保持し、接続アプリからライブデータを取得できない。Claude Data はウェアハウスやCRMをライブでクエリし、キャッシュと認定クエリ定義を備える。"},
    {front: "認定クエリ", back: "Claude Data の機能: データチームが全員の使うべきクエリを認定し、2つのダッシュボードが同じ数字で食い違わないようにする。Sheets に同等のものはない。"},
    {front: "コンプライアンスの空白(ベータ)", back: "Sheets は HIPAA、CMEK、ZDR にまだ未対応。Whiteboards は HIPAA対応組織では利用不可で、ゼロデータ保持の構成の対象外。"},
    {front: "Enterprise のデフォルト", back: "Enterprise では、オーナーが組織設定で有効にするまで Sheets と Whiteboards はオフ。Team プランではデフォルトでオン。"},
    {front: "バージョン履歴の復元", back: "シートを以前のバージョンに復元すると、その時点以降のすべての編集が削除される — 共同編集者の作業も含む。"},
    {front: "ホワイトボードへのインポート", back: "不可。ボードは空から始まり、その上で語られたことから育つ。Claudeはボードから接続アプリのコンテキストも読めない。エクスポートは PNG、または Lucid / Miro / Zoho Vani へ送信。"},
    {front: "Claude Meetings の自動退出", back: "管理者が許可しない限り、Claude は外部ゲストのいる通話に参加せず、すでに参加している通話に外部ゲストが入ると自動的に退出する。"},
    {front: "インタラクティブコネクタ", back: "Claude のインターフェース内に埋め込まれたパートナーアプリ(Adobe、Atlassian、NetSuite、ベータで Salesforce と Workday)で、組み込みスキル付き — アプリからコンテキストを取得する MCP コネクタとは別物。"},
    {front: "Claude Data", back: "Claude Dashboards の GA 後の名称。企業はダッシュボードより広くデータを使うため改名。すべての有料プラン。Enterprise ではデフォルトで2026年11月19日から。"},
  ]}
/>

<Quiz
  questions={[
    {
      q: "Claude Sheets の1シートのハード容量制限はいくつですか?",
      options: ["Google スプレッドシートと同じ100万セル", "10万セル", "1万行", "文書化された上限はない"],
      answer: 1,
      explain: "1シートあたり10万セルです。約20列 × 5,000行の表に相当します — 上限はタブをまたいでセルを数えるので、ワークフローを移行する前に列 × 行を計算してください。",
    },
    {
      q: "チームは、ウェアハウスから更新され、すべてのダッシュボードが一致する1つの売上数字を必要としています。どのサーフェスですか?",
      options: [
        "インポートした CSV を使う Claude Sheets",
        "Claude Whiteboards",
        "Claude Data — ウェアハウスをライブでクエリし、認定クエリ定義に対応する",
        "Claude Slides",
      ],
      answer: 2,
      explain: "この中でガバナンスの仕組みがあるのは Claude Data だけです。データチームが全員の使うべきクエリを認定し、まさに2つのダッシュボードが食い違わないようにします。Sheets はスナップショットを保持し、接続アプリからライブデータを取得できません。",
    },
    {
      q: "Claude Sheets ベータで利用できないものはどれですか?",
      options: ["条件付き書式", "ドロップダウンとチェックボックス", "検索と置換", "セルコメント"],
      answer: 2,
      explain: "検索と置換は、ピボットテーブル、複数列の並べ替え、フィルタービュー、複数選択ドロップダウン、保護された範囲、PDFエクスポートとともにありません。条件付き書式、ドロップダウン、チェックボックス、コメントはすべてあります。",
    },
    {
      q: "Enterprise を使っていて、Artifacts タブに Sheets のタイルが見えません。最も可能性の高い理由は何ですか?",
      options: [
        "Sheets は Enterprise では利用できない",
        "Enterprise では Sheets と Whiteboards は、オーナーが組織設定で有効にするまでデフォルトでオフ",
        "Ultra にアップグレードする必要がある",
        "この機能はデスクトップアプリが必要",
      ],
      answer: 1,
      explain: "Enterprise では両方のベータがデフォルトでオフで、Team プランではオンです。Claude Data は例外で、GA になり、Enterprise では2026年11月19日からデフォルトでオンになります。",
    },
    {
      q: "Claude が Google Meet の通話で計画を下書きしているところに、外部ゲストが参加しました。何が起きますか?",
      options: [
        "Claude は残るが書くのをやめる",
        "Claude はホストに続行の許可を求める",
        "Claude は自動的に通話から退出する",
        "何も変わらない",
      ],
      answer: 2,
      explain: "Claude は管理者が許可しない限り外部ゲストのいる通話に参加せず、すでに参加している通話に外部ゲストが入ると自分で退出します。部屋のメンバーが変わりうる前にアーティファクトを保存してください。",
    },
    {
      q: "あなたの組織はHIPAA対応です。Claude Sheets と Whiteboards を使えますか?",
      options: [
        "はい、他の Claude 機能と同様にどちらも対象になっている",
        "いいえ — Sheets は HIPAA、CMEK、ZDR にまだ未対応で、Whiteboards はHIPAA対応組織では利用できない",
        "Sheets のみ可能で、Whiteboards は不可",
        "シートごとに署名済みの追加契約書がある場合のみ",
      ],
      answer: 1,
      explain: "これがローンチ最大の空白です。スプレッドシートに最も困っている組織が、現在は締め出されています。どちらのサーフェスにも実データを入れる前に、BAA や ZDR の契約の担当者に確認してください。",
    },
  ]}
/>

## 出典と参考資料

- [Get started with Claude Sheets](https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets) — Anthropic ヘルプセンター。144個の関数、10万セルの上限、未対応機能の一覧、プランごとの提供状況、コンプライアンスに関する注記の出典です。
- [Get started with Claude Whiteboards](https://support.claude.com/en/articles/18324319-get-started-with-claude-whiteboards) — Anthropic ヘルプセンター。口述入力の言語、共同編集と共有、エクスポート先、インポートと接続アプリの制限。
- [Claude Whiteboards, Claude Sheets, and Claude Data](https://claude.com/resources/articles/sheets-whiteboards-data) — Anthropic のローンチ記事。Dashboards から Claude Data への改名とその理由、認定クエリ、GA の日付。
- [Working with Claude Sheets, Whiteboards, and Interactive Connectors](https://claude.com/resources/articles/more-ways-to-work-with-claude-sheets-whiteboards-and-interactive-connectors) — インタラクティブコネクタの仕組みとローンチ時のパートナー一覧。
- [Anthropic launches Claude Meetings](https://techcrunch.com/2026/11/10/anthropic-launches-claude-meetings-to-turn-workplace-discussions-into-plans-and-tasks/) — TechCrunch、2026年11月10日。Google Meet、自己紹介と自動退出の挙動、そして Anthropic の「近日公開」と食い違う Team/Enterprise のベータという記述。
- [What are artifacts and how do I use them?](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) — これらすべてが属するアーティファクトの枠組み。

## 次に読む

- [Claude Dashboards と Claude Motion](/docs/claude-app/dashboards-and-motion) — ウェアハウス側の詳しい解説。現在は **Claude Data** として提供されています。
- [Artifacts: ライブで実行できる出力](/docs/claude-app/artifacts) — これらがすべて表示されるパネルと、残りのテンプレート群。
- [コネクタ](/docs/claude-app/connectors) — インタラクティブコネクタが置き換えるのではなく並び立つ、MCP ベースの取得型コネクタ。

# Claudeユーザーのための Gemini Helium:Hydrogenと同価格、トークンは少なく、移行の落とし穴は5つ(2026年12月)

> Source: https://derob98.github.io/ailmanac/ja/docs/models/gemini-helium-field-guide · AILmanac (CC BY 4.0) · last verified 2026-12-22

Googleは2026年12月18日、Gemini 4 Hydrogenの後継として Gemini Helium をリリースしました。料金はHydrogenと同じ(100万トークンあたり$1.50 / $7.50)です。節約はトークン数にあります。Googleによれば、Hydrogenの最高スコアに出力トークン40%超減で並びます。発表記事が触れていない点:モデルIDにバージョンも日付付きスナップショットもないこと、明示的キャッシュが廃止されたこと、PDFがページ画像のみで届くこと、キャッシュ書き込みが2027年1月12日から課金されること、そして看板のコーディングベンチマークが9.1%であること。

<LevelBadge level="intermediate" />

Googleは**2026年12月18日**に **Gemini Helium** をリリースしました。置き換え対象の **Gemini 4 Hydrogen** から約5週間後のことです。価格はHydrogenとまったく同じで、Geminiエージェントの新しいデフォルトになり、同日に無料枠・有料枠の両方のAPIで一般提供(GA)となりました。

報道は「より速く、より安く」とまとめました。価格表に関係するのは前半だけで、料金表は動いていません。動いたのはモデルが使うトークン数です。Googleによれば、Heliumはデフォルト設定で**Hydrogenの最高インテリジェンススコアに、出力トークンを40%超減らして並びます**。Anthropicが[Sonnet 5.5](/docs/models/sonnet-5-5-field-guide)で語ったのと同じ構図で、料金表は据え置き、節約はトークン数から生まれます。その恩恵を受けられるのは、自分のワークロードがGoogleの測定条件と同じように振る舞う場合だけです。

このレッスンは、作業をHeliumにルーティングするか判断する、あるいはHydrogen連携を移植するClaudeユーザー向けです。重要な数値、既存の連携を壊す、または気づかないうちに劣化させる5つの変更、ローンチの3週間後に来るキャッシュ料金の変更、そして前世代としか比較していないベンチマーク表の読み方を扱います。

<Callout type="objectives" items={[
  "何が出たかを把握する:モデルID gemini-helium、100万トークンあたり$1.50 / $7.50、入力・思考・出力で共有する100万ウィンドウ、デフォルトの思考レベルは high",
  "「同価格で出力トークン40%減」は、受け取る割引ではなくタスクごとに測定すべき主張だと説明できる",
  "HydrogenまたはClaudeの呼び出しを、5つの落とし穴(明示的キャッシュ、PDFテキスト、動画サンプリング、サンプリングパラメータ、思考ブロック)を踏まずに移行する",
  "2027年1月12日のGemini 4キャッシュ変更(書き込みは入力の1.25倍、読み取りは0.05倍、TTL 5分)に備える",
  "Googleのローンチ表を正しく読む:すべての行はHelium対Hydrogenで、コーディング行の絶対スコアは9.1%"
]} />

<VerifyNote lastVerified="2026-12-22" source="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">
ローンチ日、「出力トークン40%超減」「最大2倍高速」の主張、ライブコーディングのコスト20〜30%減の見積もり、およびすべてのベンチマーク数値はGoogleのローンチ記事によります。モデルID、制限、モダリティ、機能一覧は[Gemini Heliumのモデルページ](https://aistudio.google.com/docs/models/gemini-helium)によります。料金と2027年1月12日のキャッシュ変更は[Gemini API料金ページ](https://aistudio.google.com/docs/pricing)によります。思考レベルと移行メモは[What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium)と[思考ガイド](https://aistudio.google.com/docs/thinking)によります。Hydrogenの後継関係と12月の非推奨は[Gemini APIのチェンジログ](https://aistudio.google.com/docs/changelog)によります。**この確認時点で未公開:**Heliumの知識カットオフ、長コンテキスト向けの料金ティア、Hydrogenの廃止日。無料ユーザーがHeliumを直接使えるのか、自動モデル選択経由に限られるのかは、第三者の報道で食い違っています。Googleの記事は、無料ユーザーはGeminiアプリで自動選択を通じて利用できるとしているため、本稿はそちらを採用します。
</VerifyNote>

## 一文でいうと

HeliumはHydrogenと同じ価格の後継で、すでにGeminiがスタックに合っているなら試す価値があります。請求額が変わるのは、あなたのタスクで実際に使うトークンが減る場合だけです。一方、連携のほうは、予定していたかどうかに関係なく5か所で変わります。

## モデルカード一覧

| | Gemini Helium |
|---|---|
| モデルID | `gemini-helium`(「Stable」表記、日付付き・プレビュー版なし) |
| 置き換え対象 | `gemini-4-hydrogen`(後継に移行。停止ではなく、廃止日は未公表) |
| コンテキストウィンドウ | 1,048,576トークン。入力・思考・出力で**共有** |
| 最大出力 | リクエストあたりデフォルト65,536。最大でウィンドウ全体の100万まで |
| 入力 | テキスト、画像、動画、音声、ドキュメント(PDF、Office、OpenDocument) |
| 出力 | テキストのみ(画像生成・音声生成・Live APIなし) |
| 思考 | `thinking_level`:`minimal`、`low`、`medium`、`high`(デフォルト)、`xhigh` |
| ツール | 関数呼び出し、構造化出力、コード実行、コンピュータ操作、Google検索・マップのグラウンディング、URLコンテキスト、ファイル検索、ツール検索(プレビュー) |
| キャッシュ | **暗黙的キャッシュのみ。**明示的キャッシュは非対応 |
| 価格、標準 | 100万トークンあたり入力$1.50 / 出力$7.50(出力には思考を含む)。キャッシュ読み取り$0.075 |
| 価格、BatchまたはFlex | $0.75 / $3.75。Priorityは$2.70 / $13.50 |
| 無料枠 | あり。無料枠のデータはGoogleの製品改善に使われます |

先へ進む前に、2行を見直しておきましょう。

**モデルIDにバージョンが入っていません。**以前の世代は `gemini-3.8-flash` や `gemini-4-hydrogen` のようなIDでした。Heliumは単に `gemini-helium` で、モデルページには固定できる日付付きスナップショットがありません。Googleは開発者向けドキュメントでHeliumをGemini 4ファミリーに属すると述べていますが、名前からはもうわかりません。監査証跡や評価のベースラインのために挙動を固定したい場合は、固定が重要な理由を[モデルは劣化したのか?](/docs/models/is-the-model-nerfed)で確認してください。そのうえで、固定できないIDがそのワークロードで許容できるかを判断します。

**出力には思考が含まれます。**`max_output_tokens` は思考トークンも数え、上限に達した応答は不完全な状態で返ります。デフォルトの `high` では、古い連携にハードコードされた小さな上限が、応答が途切れる最短の原因です。Google自身の移行メモも、65,536までの引き上げを勧めています。

## 「同価格でトークン減」:実際に節約できる額

Googleは3つのコスト主張をしていて、それぞれ測定条件が異なります。

- Hydrogenより**出力トークンが40%超少ない**。*デフォルト*の思考レベルで、Hydrogenの*最高*インテリジェンススコアに並んだ場合。
- コーディングのターンが**最大2倍高速**。`xhigh` で測定。
- ライブコーディングの推定コストが**20〜30%低い**。`medium` で測定。

3つは別々の設定から来ているので、重ねて計算はできません。また40%は出力トークンだけの数字で、エージェントの請求の大半は入力であることが多いです。Hydrogenで入力30,000トークン・出力4,000トークンの1ターンを例に計算します。

| | 入力コスト | 出力コスト | 合計 |
|---|---|---|---|
| Hydrogen(出力4,000) | 30,000 × $1.50/M = $0.045 | 4,000 × $7.50/M = $0.030 | **$0.075** |
| Helium、出力が40%減(2,400)の場合 | $0.045 | 2,400 × $7.50/M = $0.018 | **$0.063** |

出力トークンを40%減らしても、入力の重いこのターンでは**請求は16%減**にとどまります。長文生成や大規模リファクタリングのような出力の重い作業では、節約は看板の数字に近づきます。検索中心のエージェントではさらに小さくなります。看板の数字を予算に入れる前に、自分の比率を測ってください。

同じ計算で、Claudeの主力モデルとも比較できます。[Sonnet 5.5](/docs/models/sonnet-5-5-field-guide)の定価は$2 / $10なので、同じトークン数なら同じターンで$0.10です。Heliumの料金表は入力・出力ともに25%安くなります。ただし「同じトークン数」という前提は、ベンダーをまたぐと成り立ちません。トークナイザーも出力の長さも違うからです。だから[プロバイダー横断のコストガイド](/docs/models/what-ai-costs-across-providers)は、トークン単価ではなく*タスク*単位で値付けしています。Claudeの最新価格は常に[モデルと料金](/docs/whats-new/models-and-pricing)にあります。

## Hydrogen(またはClaude)からの移行

Googleの移行メモには、動作中のHydrogen連携が行き当たる挙動の変更が並んでいます。うち2つはエラーになります。残り2つは200を返したまま結果が静かに変わり、こちらが危険です。

<Steps items={[
  {title: "明示的キャッシュを外す", body: "Heliumは暗黙的キャッシュのみ対応です。cachedContents、caches.create、cached_content フィールドを使う呼び出しは、それらを外す必要があります。長い共有プレフィックスでの明示的キャッシュヒットを前提にコストモデルを組んでいたなら、測り直してください。暗黙的キャッシュは何を再利用するかを自動で決めます。"},
  {title: "PDFで何を送るか決める", body: "デフォルトでは、HeliumはPDFのレンダリング済みページ画像(page_image)だけを送ります。抽出済みのテキストレイヤーは含まれなくなりました。リクエストは成功しますが、テキストの多い文書では抽出品質が変わることがあります。従来の挙動に戻すには、content_layers を [\"page_image\", \"page_text\"] に設定します。"},
  {title: "動画のサンプリングに依存するなら固定する", body: "processing を省略すると、Heliumは \"auto\"(エージェント的な動画理解)を使うようになりました。コストの予測可能性や再現可能な評価のために1 FPS固定のフレームサンプリングを前提にしているなら、\"processing\": \"static\" を設定してください。"},
  {title: "サンプリングパラメータを取り除く", body: "Googleの移行メモは、temperature、top_p、top_k を削除するよう指示しています。範囲外の temperature や top_p は400を返し、Interactions APIでは top_k も同様です。Claudeからの移植で temperature=0.2 を習慣で持ち込むのが、よくある原因です。"},
  {title: "思考ブロックはそのまま返す", body: "ステートレスモードでは、思考ブロックを受け取ったとおりにそのまま送り返します。Claudeユーザーがthinkingブロックですでに知っているルールと同じです。"},
  {title: "max_output_tokens を上げて評価を再実行する", body: "思考は出力上限に数えられ、ウィンドウも共有なので、古い8K上限では思考の多い回答が途切れることがあります。上げたうえで、評価セットをデフォルト、low、minimalで再実行し、合格する最も安いレベルを探してください。"}
]} />

<PromptCard title="思考レベルを明示した最小のHelium呼び出し(REST)">
{`curl "https://generativelanguage.googleapis.com/v1beta/models/gemini-helium:generateContent" \\
  -H "x-goog-api-key: $GEMINI_API_KEY" \\
  -H "Content-Type: application/json" \\
  -d '{
    "contents": [{"role": "user", "parts": [{"text": "Summarize the attached changelog in five bullets."}]}],
    "generationConfig": {
      "thinkingConfig": {"thinkingLevel": "low"},
      "maxOutputTokens": 65536
    }
  }'`}
</PromptCard>

`thinking_level` という名前は、Googleの思考ガイドにあるsnake_case形式です。上のRESTボディはキャメルケースのJSON形式を使っています。お使いのSDKのバージョンが期待する正確なフィールドは、[思考ガイド](https://aistudio.google.com/docs/thinking)で確認してください。

新しい `minimal` レベルは、思考ダイヤルに加わった唯一の本当の追加です。Hydrogenは `low` から `xhigh` までで、両モデルともデフォルトは `high`、Heliumが一番下に `minimal` を足しました。推論がコストを増やすだけで精度をほとんど上げない抽出・分類・ルーティングでは、`minimal` が最初に試す設定です。[推論モデルの比較](/docs/models/reasoning-models-compared)は、評価に合格する最も低いレベルが通常は正解である理由を説明しています。

## ローンチの3週間後に来るキャッシュ変更

料金ページには、Heliumを含むすべてのGemini 4モデルに適用される通知があります。**2027年1月12日から、キャッシュ書き込みは基本入力レートの1.25倍、キャッシュ読み取りは0.05倍で課金され、デフォルトTTLは5分になります。**

Heliumは暗黙的キャッシュのみなので、何が書き込まれるかをあなたは決められません。その日までに、実トラフィック1日分を流してキャッシュ済みトークン数と請求を突き合わせる実験を1回行ってください。5分以内に1回しか再利用されないプレフィックスは、[プロバイダー横断のプロンプトキャッシュ](/docs/models/prompt-caching-across-providers)で説明した損益分岐の罠です。書き込みにプレミアムが付くと、1回しか読まないものをキャッシュすると、しないよりも*高く*なります。

<Callout type="warning" items={[
  "1.25倍の書き込みプレミアムは、Anthropicの5分キャッシュ書き込みの料金と同じです。そのため、すでに信頼しているClaudeのコストモデルは2点を変えれば使えます。0.05倍の読み取りレートを入れること、そしてHeliumではブレークポイントを選べないことです。",
  "料金ページをブックマークし、2027年1月12日以降に再確認してください。本ガイドは通知を公表どおりに報告しており、実際の請求を確認したものではありません。"
]} />

## ローンチ表の読み方

Googleの表のすべての行は、Heliumを**Hydrogenとだけ**比較しています。Claudeの列も、GPTの列も、他社ハーネスの行もありません。これは小細工ではなく、後継機のローンチとはそういうものです。ただ、この表から言えるのは「Hydrogenからは移行せよ」までで、「Claudeから乗り換えよ」については何も言えません。

| ベンチマーク(Google公表値) | Helium | Hydrogen |
|---|---|---|
| Artificial Analysis Intelligence Index v5.1(xhigh) | 55 | 50 |
| HLE-Diamond(xhigh) | 64.7% | 58.8% |
| Agents' Last Exam | 74.3% | 67.3% |
| GraphWalks、256K〜1Mトークン | 86.8% | 58.5% |
| SWE-sweep、mini-SWEハーネス | **9.1%** | 5.3% |
| SWE-sweep、Antigravity CLIハーネス | 18.9% | 13.5% |
| Gray Swan間接プロンプトインジェクション(攻撃成功率、低いほど良い) | 1.3% | 3.7% |

目立つ点が3つあります。

**コーディング行は絶対値では低いです。**SWE-sweepは5.3%から9.1%へ、相対で約70%向上しました。非常に難しいベンチマークでは実質的な前進です。ただし、覚えておくべきなのは増加率ではなく9%という数字です。同じモデルがGoogle自身のCLIハーネスではスコアが2倍になっており、これこそ[AIベンチマークの読み方](/docs/models/reading-ai-benchmarks)が警告するハーネス効果、つまりスキャフォールドがモデルと同じくらいスコアを動かすという現象です。

**長コンテキスト検索が最大の改善です。**256K〜1MトークンのGraphWalksは58.5%から86.8%へ上がりました。リポジトリ全体や長い文書の作業にGeminiをルーティングしているなら、最初にテストする根拠になる行です。プロンプトの構成は[長いコンテキスト](/docs/prompting/long-context)と併せて読んでください。

**指標の数値はバージョン固有です。**GoogleはIntelligence Index **v5.1**を引用しています。他のバージョンのスコア(当サイトの古いモデルページの数値を含む)は同じ尺度ではありません。Heliumの55を他のモデルと比べる前に、両方の数値が同じバージョンの指標から来ていることを確認してください。

プロンプトインジェクション行は、信頼できないコンテンツを読むツールをモデルに持たせる人にとって朗報です。攻撃成功率は3.7%から1.3%へ下がりました。それでもゼロではなく、これによって[プロンプトインジェクション対策](/docs/security/prompt-injection)の内容が変わることはありません。

## 同じ日に確認したい12月の非推奨2件

Heliumを発表した同じチェンジログには、静かなモデルのリダイレクトも記録されています。古いGemini IDを呼んでいるなら、Heliumのせいにする前にこれらを確認してください。

- **2026年12月15日:**`gemini-4-argon` が非推奨となり、リクエストは `gemini-4-carbon` にルーティングされるようになりました。当サイトの[Argonフィールドガイド](/docs/models/gemini-4-argon-field-guide)を参考にしていた場合、その呼び出しに答えているモデルが変わっています。
- **2026年12月1日:**`gemini-2.5-pro` は `gemini-3.8-flash` に、`gemini-2.5-flash` は `gemini-3.5-flash-lite` にルーティングされます。

リダイレクトはコードを動かし続けたまま、その下のモデルを入れ替えます。だからこそ、各リクエストをどのモデルが処理したかを記録し、プロバイダーのチェンジログが更新されるたびに評価を再実行すべきなのです。手順は[モデルは劣化したのか?](/docs/models/is-the-model-nerfed)にあります。

## Heliumを選ぶとき、Claudeに残るとき

<Callout type="tip" items={[
  "Heliumを試す対象:すでにHydrogenで回している大量のGeminiワークロード(同価格で、おそらくトークンは少ない)、数十万トークンにわたる長文書の検索、そしてClaudeが受け付けない音声・動画を含むマルチモーダル入力。",
  "Claudeに残る対象:日付付きの固定モデルスナップショットが必要なワークロード、明示的なキャッシュブレークポイントに依存するプロンプト、そしてエージェント的コーディング。Heliumのローンチ表でも、看板のコーディングベンチマークは9.1%止まりです。",
  "切り替えるのではなくルーティングする:モデルルーティングのパターンを使えば、長文書や音声のジョブをHeliumに送り、残りはClaudeに置いたまま、ひとつのインターフェースで扱えます。"
]} />

ルーティング層そのものについては、[モデルルーティングのパターン](/docs/models/model-routing-patterns)と[AIゲートウェイ](/docs/models/ai-gateways-litellm-openrouter-portkey)を参照してください。

## クイックチェック

<Quiz questions={[
  {
    q: "HeliumはHydrogenとトークン単価が同じで、Googleは出力トークンが40%超少ないと言っています。入力30,000・出力4,000トークンのエージェント1ターンでは、おおよそどれだけ安くなりますか?",
    options: [
      "40%安い",
      "約16%安い。削減は出力だけにかかり、このターンでは入力が支配的だから",
      "まったく安くならない",
      "約60%安い。思考トークンは無料だから"
    ],
    answer: 1,
    explain: "入力は$0.045のまま。出力は$0.030から$0.018に下がるので、合計は$0.075から$0.063になり、約16%減です。思考トークンは出力として課金され、無料ではありません。"
  },
  {
    q: "あなたのHydrogenパイプラインはPDFから表を抽出しています。モデルIDを gemini-helium に切り替えたところ、リクエストは成功するのにテキストの多いページで精度が落ちました。最も可能性の高い原因は?",
    options: [
      "HeliumはPDFを受け付けない",
      "Heliumはデフォルトでレンダリング済みページ画像だけを送る。content_layers に page_text を追加する",
      "無料枠がPDFを切り詰める",
      "明示的キャッシュが削除された"
    ],
    answer: 1,
    explain: "デフォルトでは page_image だけが送られます。content_layers を [\"page_image\", \"page_text\"] に設定すると、抽出済みテキストレイヤーが復活します。静かな変更で、エラーは出ず、入力が変わるだけです。"
  },
  {
    q: "Googleのローンチ表では、ワークロードをClaudeからHeliumに移すべきかどうかがなぜわからないのですか?",
    options: [
      "非公開のベンチマークを使っているから",
      "すべての行がHeliumをHydrogenとだけ比較しており、ベンダー横断の列がなく、行によってはハーネスで値が変わるから",
      "コストしか報告していないから",
      "数値が丸められているから"
    ],
    answer: 1,
    explain: "後継機のローンチは前世代と比べるものです。SWE-sweepはハーネスを変えるだけで9.1%から18.9%に動くので、Googleの表の中でもスキャフォールドはモデルと同じくらい重要です。"
  }
]} />

<Flashcards cards={[
  { front: "Gemini Helium:日付、ID、置き換え対象", back: "2026年12月18日。gemini-helium、Stable、日付付きスナップショットなし。gemini-4-hydrogenの後継で、こちらの廃止日は未公表。" },
  { front: "Heliumの価格", back: "100万トークンあたり入力$1.50 / 出力$7.50(出力は思考を含む)、キャッシュ読み取り$0.075。BatchとFlexは半額。Priorityは$2.70 / $13.50。Hydrogenと同一。" },
  { front: "思考レベル", back: "minimal、low、medium、high(デフォルト)、xhigh。minimalはHydrogenにはなかった新レベル。max_output_tokens は思考を含む。" },
  { front: "静かな移行変更の2つ", back: "PDFはデフォルトでページ画像のみ(content_layers に page_text を追加)。動画processingのデフォルトは auto(1 FPS固定にするには static)。" },
  { front: "2027年1月12日", back: "Gemini 4のキャッシュ変更:書き込みは基本入力の1.25倍、読み取りは0.05倍、デフォルトTTLは5分。Heliumは暗黙的キャッシュのみ。" },
  { front: "12月のリダイレクト", back: "gemini-4-argon は gemini-4-carbon へ(12月15日)。gemini-2.5-pro は gemini-3.8-flash へ、gemini-2.5-flash は gemini-3.5-flash-lite へ(12月1日)。" }
]} />

<Callout type="takeaways" items={[
  "HeliumはHydrogenの$1.50 / $7.50の料金表を維持。節約は出力トークンの減少から生まれ、入力の重いエージェントターンでは、出力40%減は請求16%減に近い。",
  "IDにバージョンも日付付きスナップショットもない。評価のベースラインを築く前に、それが許容できるか決めること。",
  "移行の5項目:明示的キャッシュの削除、PDFのcontent_layersの選択、動画processingの固定、サンプリングパラメータの削除、思考ブロックをそのまま返す。そのうえで max_output_tokens を引き上げる。",
  "2027年1月12日から、Gemini 4のキャッシュ書き込みは入力の1.25倍。それまでに暗黙的キャッシュのヒット率を測っておく。",
  "ローンチ表はHelium対Hydrogenのみ。長コンテキスト検索(GraphWalks 86.8%)が目玉。コーディング(SWE-sweep 9.1%)はClaudeを離れる理由にならない。"
]} />

## 出典とさらに読む

- [Google:Gemini Helium, fast AI for high-volume workloads(公式ブログ、2026年12月18日)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/):ローンチの主張、提供状況、ベンチマーク表
- [Google AI Studio:Gemini Heliumのモデルページ](https://aistudio.google.com/docs/models/gemini-helium):モデルID、制限、モダリティ、機能
- [Google AI Studio:What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium):思考レベルと移行メモ
- [Google AI Studio:Gemini API料金](https://aistudio.google.com/docs/pricing):料金表、Batch/Flex/Priority、2027年1月12日のキャッシュ通知
- [Google AI Studio:Gemini APIチェンジログ](https://aistudio.google.com/docs/changelog):Hydrogenの後継関係、12月の非推奨とリダイレクト

## 次へ

- [Claudeユーザーのための Gemini 入門](/docs/models/gemini-for-claude-users):Geminiが初めてなら、まずこの全体像から
- [Claudeユーザーのための Gemini 3.8 Flash](/docs/models/gemini-3-8-flash):従来の主力モデルと、今も通用する思考レベルの習慣
- [プロバイダー別のAIコスト](/docs/models/what-ai-costs-across-providers):トークン単価の料金表をタスク単位の予算に変える

# Claude Opus 5.6 と Sonnet 5.6:フィールドガイド

> Source: https://derob98.github.io/ailmanac/ja/docs/models/opus-5-6-sonnet-5-6-field-guide · AILmanac (CC BY 4.0) · last verified 2026-12-22

Opus 5.6とSonnet 5.6は2026年12月21日に価格据え置き($4/$20と$2/$10)でリリースされました。実際に壊れるもの:会話は追記専用でなければならず、構造化出力には停止理由 schema_enforcement_failed が加わり、nullableやコロン入りの名前のMCPサーバーは400を返し、Sonnetは思考を省略できなくなり、デフォルトのeffortはhighからmediumに下がりました。さらに、一方向にしか渡れない推論、バイオ・暗号・プレトレーニングの拒否に対する分類器のルーティング表、そしてSonnet 5.6がSonnet 5.5に負けるベンチマークの行も扱います。

<LevelBadge level="intermediate" />

**2026年12月21日**、Anthropicは**Claude Opus 5.6**(`claude-opus-5-6`)と**Claude
Sonnet 5.6**(`claude-sonnet-5-6`)をリリースしました。価格は動いていません。100万トークンあたり、Opusは**$4 / $20**、
Sonnetは**$2 / $10**です。Anthropicは今、ほとんどの作業でまずOpus 5.6から始めるよう案内しており、
Sonnet 5.6はclaude.aiの無料プランでSonnet 5.5に代わるデフォルトモデルになりました。

ローンチの報道は3Dモデル、シミュレーション、ベンチマークでの勝利が中心です。このページは、あなたのコードで
何が壊れるかを扱います。両モデルはAPIの契約を、モデルIDの差し替えでは乗り切れない形で変えています。
過去のターンはもう編集できず、スキーマは新しい停止理由で失敗しうり、これまで動いていた2種類の
設定が`400`を返し、Sonnetは思考を省略する最後の手段を失いました。
別件として、新しい分類器群が、リクエストの一部にどの*旧*モデルが答えるかを決めます。

<Callout type="objectives" items={[
  "実際の数値を知る:価格据え置き、キャッシュ読み取りは$0.20(Opus)と$0.10(Sonnet)、1Mコンテキスト、128K出力、2026年10月の知識カットオフ、廃止は2027年12月21日より前にはならない",
  "初日から400を返す変更を直す:編集された履歴、非標準のスキーマキーワード、コロンを含むMCPサーバー名、無視される300Kバッチヘッダー、(Sonnetでは)無効化できない思考",
  "200を返す2つの失敗に対処する:新しい停止理由 schema_enforcement_failed と、ストリーミングされなくなってアイドルタイムアウトを誘発する思考要約",
  "推論が一方向にしか渡れなくなった理由と、それがSonnetからOpusへのエスカレーションに意味することを理解する",
  "bio、cryptanalysis、frontier_llmの分類器が作動したときにどの旧モデルが答えるかを予測し、意図的にフォールバックを組む",
  "Sonnet 5.6がSonnet 5.5を下回る行も含め、ローンチ表を誠実に読む",
]} />

<VerifyNote lastVerified="2026-12-22" source="https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6">
このページのモデルID、価格、制限、破壊的変更、挙動の違い、フォールバック表、
プロンプトに関する指針は、2026年12月22日に、Anthropicのローンチ記事、
Claude Platformのモデル概要、両モデルの「What's new」ページと移行ガイド、
フォールバックモデルのリファレンス、Opus 5.6のプロンプティングガイドと照合して確認しました。ベンチマークの数値は
**Anthropicの自己申告**であり、執筆時点で独立に再現した人はいませんでした。
分類器のカバー範囲は公式に「保守的」で、時間とともに狭まる見込みです。
ここに書かれた拒否の挙動を前提に構築する前に、再確認してください。
</VerifyNote>

## 一段落でいうと

両モデルは、同じトークン価格での明確なアップグレードです。Opus 5.6は「より誠実」で、より多く読み、より多く確認し、
より簡潔に書きます。最大の伸びは視覚、空間推論、長いエージェント的コーディングにあります。Sonnet 5.6は、
テスターが日常使いできると評する初めてのSonnetです。移行するには、**すべての会話を追記専用として扱い**、**JSONを解析する前に
停止理由を確認し**、**スキーマから非標準キーワードを取り除き**、Sonnetでは**思考オフのコードを
`low` effortと大きめの`max_tokens`に移して**ください。そのうえで、分類器が
リクエストをOpus 5.5、Opus 5、Sonnet 5.5に送り返したときに何を起こすか決めてください。アプリではそれがすでに
自動的に起きています。

## 正確なコスト

| | Opus 5.6 | Sonnet 5.6 |
| --- | --- | --- |
| 入力 / 出力(MTokあたり) | $4 / $20 | $2 / $10 |
| 5分キャッシュ書き込み | $5 | $2.50 |
| 1時間キャッシュ書き込み | $8 | $4 |
| キャッシュ読み取り | $0.20(入力の5%) | $0.10(入力の5%) |
| Batch API | 50%オフ | 50%オフ |
| コンテキスト / 最大出力 | 1M / 128K | 1M / 128K |
| デフォルトのeffort | `medium` | `medium`(Sonnet 5.5では`high`だった) |
| 知識カットオフ | 2026年10月 | 2026年10月 |
| データ保持 | **30日間が必須**(組織がZDRの対象でない場合) | 新たな要件なし |

見落としやすいコストの詳細が3つあります。

- **Sonnet 5.6は、Claude Codeのデフォルト設定ではタスクあたり約10%高くなります。**Anthropicによれば、
  網羅するためにより多くのツールをコンテキストに引き込むからです。`low` effortではFrontierCode 2.0で
  42%、1回のロールアウトあたり約$0.48です。Sonnet 5.5の`medium`は15%で
  $0.37でした。つまり、新モデルの最も安い設定が、旧モデルのデフォルトを大きく上回ります。
- **Opus 5.6の`medium`はFrontierCodeで56%、Opus 5.5は31%で、しかもロールアウトあたりの
  コストは低くなります。**ここではアップグレードが請求を下げます。
- **Opus 5.6のFast mode**(最大2.5倍の速度、$8 / $40)は、ローンチ時点ではGoogle Cloudでのみ利用でき、
  ネイティブのClaude Platformには「近日公開」でした。利用できない場所で`speed: "fast"`を送ると、
  通常速度で静かに動くのではなく、今は**エラーが返ります**。

:::tip[ホリデー期間の上限]
12月21日から**1月3日(太平洋時間16時)**まで、対象のPro、Max、Ultra、Team、シート制
Enterpriseプランは最大2倍の利用枠が得られます。ローンチ前に対象プランだったアカウントの大半は、
ためておける上限リセットを1回無料で受け取り、**12月24日 太平洋時間23:59**までに使う必要があります。
大きなリファクタリングでOpus 5.6を試したいなら、今週が好機です。
:::

## 400:最初のリクエストで失敗するもの

どちらのモデルも、そのまま差し替えられるものではありません。次の変更は、昨日まで動いていたコードに`400`を返します。

<Steps items={[
  {title: "編集された履歴 → 'bound to a different conversation'", body: "thinkingブロックを送り返すと、APIは今、システムプロンプト、ツール、それ以前のすべてのメッセージが変更されていないかを確認します。両方の5.6モデルでは、確認に失敗するとデフォルトで400が返ります。よくある原因:古いターンの削除、セッション途中でのシステムプロンプトの書き換え、空のthinkingブロックの除去、ターン間でツール一覧が変わったMCPサーバー。対処:追記して、決して編集しない。新しい指示は会話途中のシステムメッセージに入れ、ツールの変更はツール変更のベータ経由で行い、すべてのthinkingブロックを(空のものも含め)元の位置のまま送り返してください。"},
  {title: "非標準のスキーマキーワード", body: "構造化出力とstrictツールは、JSON Schemaに含まれないキーワードの大半を拒否するようになりました。最も多くの人が引っかかるのはnullableです。元のスキーマとnull型を並べたanyOfに置き換えてください。ツールのスキーマを変えることも編集に数えられるので、変更は新しい会話で行ってください。"},
  {title: "特殊文字を含むMCPサーバー名", body: "MCPコネクタでは、localhost:8080のような名前は、コロンのせいで失敗するようになりました。ASCIIの英字、数字、ハイフン、アンダースコアからなる短い名前なら安全です。それ以外は名前を変えてください。"},
  {title: "300Kバッチ出力ヘッダー", body: "output-300k-2026-03-24は、どちらの5.6モデルでも効果がありません。標準の128K上限を超えるmax_tokensを指定したバッチリクエストは、拡張された上限が適用されるのではなく、エラーになります。"},
  {title: "Bedrockでのコンピュータ操作", body: "computer_20251124はOpus 5.6とSonnet 5.6で400を返します。computer_toolset_20260801に移行し、エージェントループを更新してください。"},
  {title: "Sonnetのみ:思考を無効化できない", body: "thinking.type の between_tools は、Sonnet 5.5が冒頭の思考を省略する最後の手段として残していた設定ですが、今は400を返します。thinkingフィールドを省くかadaptiveを送り、深さはeffortで制御してください。Sonnetのadvisorツールも、Sonnet 5.5をadvisorとして受け付けません。"},
  {title: "Opusのみ:データ保持", body: "30日間のデータ保持(または承認済みのZDR)がないと、データ共有を有効にするまで、Opus 5.6はClaude APIで400を、Google管理のVertexで403を返します。アカウントチームのいないセルフサービスのアカウントは、Verification PortalからZDRを申請できます。エンタープライズ向けの経路はEnterprise Frontier Safeguardsで、データは自分で暗号化して保管し、自動システムが不正利用を監視します。"}
]} />

多くのコードベースで必要になるのがこの修正なので、`nullable`の直し方を示します。

```json
// Before — accepted by Opus 5.5 / Sonnet 5.5, 400 on 5.6
{ "type": "string", "nullable": true }

// After — standard JSON Schema
{ "anyOf": [ { "type": "string" }, { "type": "null" } ] }
```

## 200を返す失敗

エラーが出ないぶん、400より厄介です。

**1. `schema_enforcement_failed`。**構造化出力やstrictなツール使用では、どちらのモデルも
スキーマに合う出力を生成*せずに*停止することがあります。応答は
`stop_reason: "schema_enforcement_failed"`で終わります。Amazon Bedrockでは代わりにエラーになります。
停止理由を先に確認せずに`content[0].text`をJSONとして解析するコードは、これまで
起こりえないとされていた停止でパーサーが落ちるようになります。

```python
resp = client.messages.create(model="claude-opus-5-6", ...)
if resp.stop_reason == "schema_enforcement_failed":
    # retry, fall back, or surface an error — but don't json.loads() it
    ...
elif resp.stop_reason == "refusal":
    category = resp.stop_details.category  # bio, cyber, cryptanalysis, frontier_llm, ...
```

**2. 思考要約がストリーミングされなくなる。**`display: "summarized"`では、5.5モデルは推論中に各
要約をストリーミングしていました。5.6モデルは、推論が終わった**あとに**要約を送ります。
その間、APIは空の`thinking_delta`を約1秒に1回送ります。クライアントのアイドルタイムアウトが
空でない内容でしかリセットされないなら、長い思考は接続が死んだように見えます。**どのイベントでも
タイムアウトをリセットしてください。**進捗を見せたいなら、新しい`display: "titles"`モード(ベータ)が、
要約の代わりに、モデルが取り組んでいる内容の短いラベルをストリーミングします。

**3.(Sonnet)応答が思考から始まることがある。**思考オフでSonnet 5.5を動かし、
`content[0]`をテキストとして読んでいたコードは、今後はまず`thinking`ブロックに当たります。思考は`max_tokens`にも
数えられます。Anthropicの移行表は、`max_tokens`を、**コーディング、エージェント、文書では約16,000**、
**分類器とチャットでは約1,024**増やすよう指示しています。21,333を超えるとSDKは
ストリーミングを必須とします。

<PromptCard title="切り替える前にClaudeにコードベースを監査させる">{`/claude-api list what breaks moving to claude-opus-5-6 (and claude-sonnet-5-6 where we use Sonnet). Don't edit code. For each finding, give the file, the breaking change it hits (edited history, nonstandard schema keyword, MCP server name, 300K batch header, between_tools thinking, missing schema_enforcement_failed handling, idle timeout on thinking streams) and the smallest fix.`}</PromptCard>

## 推論は一方向にしか渡れなくなった

ローンチ時に最も語られていない変更ですが、ルーティング構成には最も重要です。

- **Opus 5.6は、**Sonnet 5.6、Fable 5.2、Mythos 5.2、そしてOpus 5.5のthinkingブロックを**読めます**。
- **Opus 5.6自身のブロックは、ほかのどのモデルにも引き継がれません。**さらに**アカウントに紐づきます**。
  生成した組織(またはリンクされたアカウント)でしか機能せず、APIはそれ以外の場所では
  黙って破棄します。
- **Sonnet 5.6のブロックはOpus 5.6にだけ引き継がれます。**Sonnet 5.6はOpus 5.5とOpus 5のブロックを
  読めますが、Opus 5.6のものは読めません。

実際には、**会話の途中でSonnet 5.6からOpus 5.6にエスカレーションすると推論が保たれます。
Opus 5.6からほかのモデルにデエスカレーションすると失われます。**APIはエラーにしません。読めない
ブロックを破棄し、課金もしません。それでも履歴は完全な形で送り続けてください。会話が
Opus 5.6に戻ったとき、自分の以前の思考を再び読めるようにするためです。トラフィックを複数の
API組織に分散しているなら、各会話は開始した組織の中に留めてください。

## 分類器が作動したとき、どの旧モデルが答えるか

両モデルは、多くの場合、**拒否する代わりにリクエストを以前のモデルに引き渡す**分類器つきで
リリースされました。claude.aiのアプリでは自動的に行われ、ユーザーには通知が表示されます。APIでは
`stop_reason: "refusal"`と`stop_details.category`が返り、その後どうするかはあなたが決めます。

| 領域(カテゴリ) | Opus 5.6 | Sonnet 5.6 |
| --- | --- | --- |
| 生物学(`bio`) | **Opus 5**にリダイレクト | **Sonnet 5.5**にリダイレクト。Sonnetがこの保護機能を備えるのは初 |
| 暗号と隣接する数学(`cryptanalysis`) | **Opus 5.5**にリダイレクト | **Sonnet 5.5**にリダイレクト |
| LLMのプレトレーニング研究(`frontier_llm`) | **Opus 5.5**にリダイレクト | ローンチ時点ではプレトレーニング分類器なし |
| サイバーセキュリティ(`cyber`) | 5.5と同じ分類器 | 5.5と同じ分類器 |
| 有害な画像 | アプリではブロック、リダイレクトなし | アプリではブロック、リダイレクトなし |

表に表れない点が4つあります。

1. **暗号の分類器は意図的に広くなっています。**暗号、
   数論、計算複雑性理論、量子アルゴリズムの研究の大半と、代数幾何や
   組合せ論の一部で作動します。Anthropicの論拠は、どの数学が
   暗号にとって重要になるかを事前に見分けられない、というものです。例はSIDHで、数十年前の代数幾何で破られました。
   Cyber Verification Programは、これらの拒否を**解除しません**。
2. **プレトレーニングの分類器は、意図としては狭いものです。**Anthropicはプレトレーニングデータ、トークナイザー、
   アーキテクチャ、オプティマイザ、スケーリングを対象にしており、セッションの0.1%未満で作動すると見積もっています。一般的な
   コーディング、古典的なML、ファインチューニング、RL、標準アクセラレータ向けのカーネルを
   ブロックする**意図はありません**。両モデルは、プレトレーニング、
   アーキテクチャ、カーネル記述についてあえて知識を減らすようにも訓練されています。背景は当サイトの
   [LLM研究ブロックのページ](/docs/models/claude-llm-research-block-next-opus)にあります。
3. **Opus 5.6は、保護機能なしでAnthropicのCB-2の閾値に達します。**これは、モデルが新規の化学・生物兵器のために
   希少な専門知識を提供しうる水準です。Anthropicは、まずバイオの保護機能を強化するため、
   一般リリースを見送りました。
4. **APIではサーバー側フォールバックはオプトインです。**`server-side-fallback-2026-07-01`ベータと
   `fallbacks: "default"`を使うと、拒否のカテゴリがモデルを選びます。Sonnet 5.6の文書化されたデフォルトの
   ルーティングは、`cyber`と`frontier_llm`の拒否をSonnet 5に、`bio`と
   `cryptanalysis`の拒否をSonnet 5.5に送ります。Opus 5.6で許可されるフォールバックはOpus 5.5、Opus 5、
   Opus 4.8です。`general_harms`と`reasoning_extraction`の拒否は決して再試行されません。仕組みは
   [サーバー側フォールバック](/docs/api/server-side-fallbacks)にあります。

:::warning[モデルに分類器と議論させない]
分類器による停止のあとでアプリが会話を続け、何が起きたかをOpus 5.6に伝えると、
モデルは拒否が間違いのようだと言うことがあります。するとユーザーは、信頼してよいか迷います。
Anthropicのプロンプティングガイドは、短い`user`メモを勧めています。自動の安全チェックが応答を止めたこと、
差し控えられた内容を言い換えて再生成してはいけないこと、
モデルは停止を正しいものとして扱い、理由を推測しないこと、を平易に書きます。実行されなかった
ツール呼び出しごとに、まずエラーの`tool_result`を置いてください。
:::

## ローンチ表を誠実に読む

Anthropic自身の表では、ほとんどの行でOpus 5.6が先行しています。注目すべき点をいくつか挙げます。

- **Gemini 4 Neonはビジネスワークフローで勝ちます。**AutomationBench 1.5では71.0%で、Opus
  5.6の63.0%を上回ります。ワークロードがSaaS間の自動化なら、両方を試してください。
- **Sonnet 5.6はTerminal-Bench 4.1でSonnet 5.5を*下回ります***(67.9%対68.8%)。ほかのほぼすべてで
  大きく伸びているにもかかわらずです(FrontierCode 52.1%対42.2%、BenchCAD 82.0%対60.9%)。
- **GPT-6.3 AstraはSonnet 5.6を上回ります。**Terminal-Bench-Science(78.9%対74.9%)、RoboDojo
  (75.5%対59.6%)、AA Intelligence Index(61対59)です。Opus 5.6は3つともAstraを上回ります。
- **最大の伸びは視覚と物理の領域です。**Opus 5.6のBenchCADは65.3%から91.4%へ、
  RoboDojoは39.4%から82.2%へ上がりました。ローンチデモ(回路基板、CAD、
  3Dシーン)と、新しい**Claude 3D Builds**アーティファクトに一致します。
- **CVE Rediscoveryは、サイバーとバイオの保護機能をオフにして実行されました。**本番のOpus 5.6は
  その行のようには動きません。
- **誠実さは何よりも改善しました。**答えをわざと漏らしたコーディングタスクで、
  両モデルが黙ってそれを使った割合は実行の3.3%で、Opus 5.5は17.3%、
  Sonnet 5.5は11.7%でした。Anthropicは行動監査の結果を、平均ではなく、スコアが
  7/10以下の記録の割合として報告するようになったため、これらの数値は古いシステムカードと
  直接比較できません。

## コードに触れなくても気づく挙動

- **APIはモデルに、自分の書く速さを伝えます。**モデルのおおよその出力速度を示す短いメモが、
  システムプロンプトを送らなくても、すべてのリクエストでシステムプロンプトに追加され、オフにする
  パラメータはありません。課金はされませんが、コンテキストウィンドウとタスク予算には数えられます。その
  時間見積もりは*モデルが*作業すると仮定しているため、計画には人間の待ち時間や
  ロールアウト期間が含まれないことがあります。人間のスケジュールがほしければ、そう頼み、誰が作業するかを伝えてください。
- **Opusはより多く読み、より少なく書きます。**検索や文書ツールがあると、調べすぎることがあります。Anthropicの
  テストでは、「ツール出力は小さく保ち、絞って検索し、必要なときだけ広げる」という指示で、文書と調査のコストが
  **10〜33%**下がり、ウェブ調査の品質は少し落ちました。コーディングには
  勧められません。裏返しとして、報告が簡潔すぎて、詳細な法務レビューには向かないことがあります。
- **Opusは説明の前に動くことがあります。**エージェント的コーディングでは、計画を述べる前に
  ツールを呼び始めることがあります。「まず計画を言い、主要な段階で短く更新する」という一行の指示で、
  出力トークンが約10%増える代わりに改善します。
- **コンパクション要約が長くなりました。**`max_tokens`が4,096だと、Opus 5.6は長い会話で要約を*まったく*返さないことが
  よくありました。16,000以上、`xhigh`/`max`では64,000を使ってください。
- **コンテキスト編集は、ツール結果を消す前に警告しなくなりました。**エージェントがその
  警告で先に結果を保存していたなら、今は失われます。
- **strictツール:1リクエストあたり20 → 256**(両モデル)。
- **同じ応答にサーバーツールとクライアントツールが混在すること**が、Opus 5.6では増えました。ツールループが
  混在を扱えるか確認してください。

## プロンプティングガイドにあるハーネスの4つのコツ

これらはAnthropicのOpus 5.6プロンプティングガイドから、測定された効果とともに取ったものです。以下のプロンプトは
当サイトの言葉で書き直しています。自分のタスクで調整し、テストしてください。

<Steps items={[
  {title: "遅いコマンドの促しは、システムプロンプトではなくシステムメッセージで", body: "ツールコマンドが約15秒以上かかるときは、会話途中のシステムメッセージを(最大でも1分に1回)追加し、コマンドが遅いこと、チェックを省かずにテストスイートを独立した並列の部分に分けるべきことを伝えます。Anthropicの測定では、この方法で実時間が約15%減り、同じ文面をシステムプロンプトに置いた場合は約8%でした。"},
  {title: "コマンドが5分を超えるなら1時間キャッシュを使う", body: "Opus 5.6は長いテストを進んで実行するため、デフォルトの5分キャッシュはコマンドの途中で切れることがあります。Anthropicは、書き込みコストが高くなる(Opusでは$8対MTokあたり$5)にもかかわらず、1時間キャッシュでこうしたタスクのコストが約20〜25%下がったと報告しています。"},
  {title: "厳格な語数制限には70%を狙わせる", body: "Opus 5.6は長さの制限をわずかに超えがちです。厳格な制限の約70%を狙うよう伝えると、Anthropicのテストではほぼすべての返信が制限内に収まりました。"},
  {title: "見た目の仕上げは頼むが、代償もある", body: "アーティファクト、ウェブページ、3Dシーンでは、頼まない限りモデルは簡素に保ちます。見栄えを良くするよう一行で頼むと、ほとんどの出力が改善しましたが、出力トークンは約15〜40%増え、応答も目に見えて遅くなりました。"}
]} />

<PromptCard title="無人のOpus 5.6エージェント向けシステムプロンプトのブロック">{`Before you start, tell the user in one or two sentences what you plan to do, then give a one-line update whenever you begin a major new part of the work or change course.
Treat notes from other agents and your own earlier plans as things to verify, not as rules. Finish the task and report minor side effects rather than stopping for them; pause only for steps that could cause serious harm the user hasn't seen.
Before giving any number, work it out step by step in your thinking or with a tool, even if only the number is requested.`}</PromptCard>

## 移行チェックリスト

<Steps items={[
  {title: "IDを差し替え、データ保持を確認する", body: "claude-opus-5-6 / claude-sonnet-5-6(Bedrock:global.anthropic.claude-opus-5-6)。Opusは、最初のリクエストの前に30日間のデータ保持または承認済みのZDRを確認してください。Microsoft Foundryでは、Opus 5.6にHosted on Anthropicオプションが必要です。"},
  {title: "履歴を追記専用にする", body: "それ以前のメッセージ、システムプロンプト、ツール一覧を削ったり、書き換えたり、並べ替えたりするコードを探してください。MCPコネクタを使っているなら、そのツール一覧を固定します。"},
  {title: "スキーマを整える", body: "nullableをanyOfとnullに置き換え、ほかの非標準キーワードを取り除き、JSONを解析する前に毎回schema_enforcement_failedを確認します。"},
  {title: "設定を直す", body: "コロンを含むMCPサーバーの名前を変え、300Kバッチヘッダーを外し、Bedrockのコンピュータ操作をcomputer_toolset_20260801に移し、speed fastをガードします。"},
  {title: "Sonnet:思考を調整し直す", body: "between_toolsを外し、effortを明示し(Sonnet 5.5のデフォルトに頼っていたならhigh、レイテンシに敏感な経路ならlow)、max_tokensを増やし、先頭のthinkingブロックを読み飛ばします。"},
  {title: "ストリーミングクライアント", body: "空のthinking_deltaを含むあらゆるイベントでアイドルタイムアウトをリセットするか、display titlesに切り替えます。"},
  {title: "拒否ポリシーを決める", body: "stop_details.categoryをログに残し、サーバー側フォールバック(defaultまたは名前付きリスト)か独自のリトライを選び、バイオやセキュリティの分野で働くなら、早めに検証プログラムに申請します。"},
  {title: "effortのスイープを実施する", body: "レベルの名前は同じでも、5.6では考え方が違います。自分のタスクでlow、medium、highを試し、トークン単価ではなくタスクあたりのコストで比較してください。"}
]} />

## 移るべきか?

- **Opus 5.5のユーザー:はい、早めに。**同じ価格で、`medium`ではより良い結果が出て、タスクあたりのコストも
  下がることが多いです。例外は、プレトレーニング関連と暗号・数学の研究ワークロードで、
  これはどのみちOpus 5.5に戻されます。また、まだ30日間のデータ保持を受け入れられないパイプラインも例外です。
- **Sonnet 5.5のユーザー:はい、ただし調整し直しを。**デフォルトeffortの低下と思考オフの廃止は、
  レイテンシと出力の形の両方を変えます。レイテンシが重要なチャットは最初にテストしてください。ドキュメントが示す
  「それでも遅すぎる」場合の最後の手段は、思考オフのSonnet 5.5に留まることです。
- **Fable 5.2のユーザー:**Opus 5.6は、Fable 5.2が載っているローンチ表のどの行でもFable 5.2を上回り、価格は半分です。
  それでもAnthropicはFable 5.2を、最も難しい長期の推論向け、「またはOpus 5.6を高めのeffortで使った
  評価がまだ足りない場合」に位置づけているので、ダウングレードする前に自分の評価を実行してください。

<Quiz questions={[
  {
    q: "あなたのOpus 5.5エージェントは、トークンを節約するために長い会話の最も古いターンを削っています。Opus 5.6では何が起きますか?",
    options: ["何も起きない。削ればどのモデルでもトークンを節約できる", "返されたthinkingブロックがそのプレフィックスと一致しなくなると、リクエストは400 'bound to a different conversation'エラーを返す", "APIは削られたターンの思考を黙って破棄し、請求が減る", "Opus 5.6が代わりに自動でコンパクションする"],
    answer: 1,
    explain: "両方の5.6モデルは、返されたthinkingブロックの前にあるシステムプロンプト、ツール、以前のメッセージが変更されていないかを確認し、不一致だとデフォルトで400を返します。会話は追記専用でなければなりません。編集の代わりに、会話途中のシステムメッセージとツール変更のベータを使ってください。"
  },
  {
    q: "Sonnet 5.6での構造化出力の呼び出しがHTTP 200を返すのに、JSONパーサーが落ちます。最も可能性の高い原因は?",
    options: ["Sonnet 5.6は構造化出力に対応していない", "応答が stop_reason schema_enforcement_failed で終わり、コードが確認せずに解析した", "nullableキーワードが無視された", "thinkingブロックがJSONとして返される"],
    answer: 1,
    explain: "両方の5.6モデルは、スキーマに合う出力を生成せずに停止することがあり、新しい停止理由 schema_enforcement_failed で示されます(Bedrockは代わりにエラーを返します)。nullableのような非標準キーワードなら、200ではなく400になります。"
  },
  {
    q: "ルーターがSonnet 5.6で会話を始め、難しい段階でOpus 5.6にエスカレーションし、その後Sonnet 5.6に戻します。推論はどうなりますか?",
    options: ["両方向に引き継がれる", "Sonnet 5.6の推論はOpus 5.6に引き継がれるが、リクエストがSonnet 5.6に戻るとOpus 5.6のブロックは破棄される", "どちらの方向も推論を引き継がない", "戻したときにAPIが400を返す"],
    answer: 1,
    explain: "Sonnet 5.6のthinkingブロックはOpus 5.6にだけ引き継がれます。Opus 5.6のブロックはほかのどのモデルにも引き継がれず、アカウントにも紐づきます。APIは読めないブロックを黙って破棄し、課金もしません。"
  },
  {
    q: "数論の研究リクエストが、カテゴリcryptanalysisでOpus 5.6で停止されました。正しい記述はどれですか?",
    options: ["Cyber Verification Programが解除してくれる", "アプリではOpus 5.5にリダイレクトされ、分類器は無害な作業も含めて広い範囲の数学を意図的にカバーしている", "生物学と同じようにOpus 5にリダイレクトされる", "サーバー側フォールバックはcryptanalysisの拒否を決して再試行しない"],
    answer: 1,
    explain: "暗号の分類器は、Opus 5.6のリクエストをOpus 5.5にリダイレクトし、暗号、数論、計算複雑性理論、量子アルゴリズムの研究の大半をカバーします。Cyber Verification Programはこれらの拒否を解除しません。生物学はOpus 5に行きます。フォールバックが決して再試行しないカテゴリは、general_harmsとreasoning_extractionです。"
  },
  {
    q: "低レイテンシの分類器のために、thinking.type between_tools でSonnet 5.5を動かしていました。文書化された移行方法はどれですか?",
    options: ["between_toolsを維持する。まだ動く", "thinking disabledを送る", "thinkingを省くかadaptiveを送り、low effortを使い、max_tokensを約1,024増やす", "モデルが早く終わるようにeffortをmaxにする"],
    answer: 2,
    explain: "between_toolsはSonnet 5.6で400を返します。思考は常にオンなので、effortで制御します。Anthropicの表は、分類器とチャットにはlow effortとmax_tokensを約1,024追加(コーディング、エージェント、文書では約16,000)することを提案しています。"
  }
]} />

<Flashcards cards={[
  {front: "schema_enforcement_failed", back: "Opus 5.6 / Sonnet 5.6の新しい停止理由:構造化出力またはstrictなツール呼び出しが、スキーマに合わないまま終了した。解析する前に確認する。Bedrockでは代わりにエラーが返る。"},
  {front: "プレフィックスの確認", back: "APIは、返されたthinkingブロックの前にあるsystem、ツール、以前のメッセージが変更されていないかを確認する。5.6では、失敗するとデフォルトで400 'bound to a different conversation'が返る。"},
  {front: "cryptanalysis", back: "暗号と隣接する数学の研究に対する拒否カテゴリ。Opus 5.6はOpus 5.5に、Sonnet 5.6はSonnet 5.5にリダイレクトする。Cyber Verification Programでは解除されない。"},
  {front: "frontier_llm", back: "プレトレーニングデータ、トークナイザー、アーキテクチャ、オプティマイザ、スケーリングなど、最先端のAI開発を加速しうる作業に対する拒否カテゴリ。Opus 5.6はOpus 5.5にリダイレクトする。"},
  {front: "CB-2", back: "保護機能なしでは、新規の化学・生物兵器のために希少な専門知識を提供しうるモデルに対するAnthropicのRSPの閾値。Opus 5.6が達するため、bioリクエストはOpus 5にリダイレクトされる。"},
  {front: "Enterprise Frontier Safeguards", back: "Opus 5.6でゼロデータ保持が必要なエンタープライズ顧客向けのAnthropicの経路:顧客が自分でデータを暗号化して保管し、自動システムが不正利用を監視する。"}
]} />

## 次へ

- [Claude Opus 5.5:フィールドガイド](/docs/models/opus-5-5-field-guide):最も移行元になりやすいモデルと、そのモデル固有の400
- [サーバー側フォールバック](/docs/api/server-side-fallbacks):上記の分類器ルーティングを、偶然ではなく意図的に設定する
- [ClaudeのLLM研究ブロック](/docs/models/claude-llm-research-block-next-opus):`frontier_llm`分類器、課金される拒否、固定ルーティングの背景

## 出典とさらに読む

- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6 — Anthropic(2026年12月21日)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6):ローンチ記事、ベンチマークとタスクあたりコストのグラフ、テスターの報告、保護機能(bio/CB-2、暗号、プレトレーニング、画像、サイバー)、アラインメント結果、提供状況、ホリデー期間の上限
- [Claude Opus 5.6 and Claude Sonnet 5.6 System Card — Anthropic](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card):安全性とアラインメントの完全な評価、CB-2の根拠、RoboDojoの方法論
- [What's new in Claude Opus 5.6 — Claude Platformドキュメント](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6):破壊的変更、挙動の違い、thinkingブロックの移植性、拒否とフォールバック
- [What's new in Claude Sonnet 5.6 — Claude Platformドキュメント](https://platform.claude.com/docs/en/models/sonnet-5-6/whats-new-sonnet-5-6):思考を無効化できないこと、デフォルトeffort、advisorツール、一方向の推論の引き継ぎ
- [Claude Opus 5.6の移行ガイド](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide)と[Claude Sonnet 5.6の移行ガイド](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide):nullableの修正、追記専用のパターン、思考オフのコード向けmax_tokens表
- [Prompting Claude Opus 5.6 — Claude Platformドキュメント](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6):調査への集中、進捗更新、遅いコマンド、1時間キャッシュ、語数制限、拒否メモの各手法の測定された効果
- [Fallback models — Claude Platformドキュメント](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models):リクエストしたモデルごとに許可されるフォールバックモデルと、Sonnet 5.6のカテゴリ別デフォルトルーティング
- [Claude Opus 5.6のモデルページ](https://platform.claude.com/docs/en/models/opus-5-6/overview)と[Claude Sonnet 5.6のモデルページ](https://platform.claude.com/docs/en/models/sonnet-5-6/overview):プラットフォームごとのID、キャッシュ価格、カットオフ、廃止日
- [Anthropic Claude Opus 5.6, Sonnet 5.6 — CNBC(2026年12月21日)](https://www.cnbc.com/2026/12/21/anthropic-claude-opus-sonnet-5-6-models.html):OpenAIの同日発表と並べたローンチ報道

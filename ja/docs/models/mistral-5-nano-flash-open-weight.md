# Mistral 5 NanoとFlash:読まなければならないライセンス付きのオープンウェイト(2026年12月)

> Source: https://derob98.github.io/ailmanac/ja/docs/models/mistral-5-nano-flash-open-weight · AILmanac (CC BY 4.0) · last verified 2026-12-22

Mistralは2026年12月17日、Mistral 5 Nano(総計95B、アクティブ6.7B)とMistral 5 Flash(総計422B、アクティブ24B)をパブリックプレビューで公開しました。オープンウェイト、1Mコンテキスト、256K出力、テキストと画像入力で、100万トークンあたり$0.105 / $0.30と$0.21 / $0.60です。構築前に押さえるべき点:「改変MIT」ライセンスは、他者にモデルを提供する場合、または会社の年間売上が10億ドルを超える場合、あらゆる利用について別途商用契約を求めます。FlashはインデックスでDeepSeek V4.1 Flashと並びますが、出力トークン単価は半分です。そして「プレビュー」はレッドチーミングがまだ続いていることを意味します。

<LevelBadge level="intermediate" />

Mistralは**2026年12月17日**に**Mistral 5**世代を始動し、**パブリックプレビュー**で2つのモデル、**Mistral 5 Nano**と**Mistral 5 Flash**を公開しました。どちらもNemotron Coalitionを通じてNVIDIAと構築したMixture-of-Expertsモデルです。どちらもHugging Faceで重みをダウンロードでき、**100万トークンのコンテキストウィンドウ**、**最大出力256K**、テキストと画像の入力に対応しています。どちらもMistralのAPIで提供され、現行のClaude、GPT、Geminiの主力ティアよりかなり低い価格です。

ただし、誤読しやすいライセンスも付いています。重みは「改変MIT」ライセンスの下にあり、その改変が大きな意味を持ちます。このレッスンでは、2つのモデルの正体、ホスト利用とセルフホスト利用のコスト、コードを書く前に行うべきライセンステスト、そしてClaudeと並べたときの位置づけを扱います。

<Callout type="objectives" items={[
  "2つのモデルを見分ける:Nano(総計95B、アクティブ6.7B、GPU 1枚)とFlash(総計422B、アクティブ24B、マルチGPUノード)",
  "ライセンステストを適用する:Model-as-a-Service条項または売上10億ドル条項により「オープン」の外に出ないか?",
  "Claude Haiku 5.5およびDeepSeek V4.1 Flashと誠実に価格比較する。Haikuとの比較が逆転する10万トークンの境目も含めて",
  "Mistralが公開している設定で重みを提供する:MistralのvLLMフォーク、reasoningとツール呼び出しのパーサー、reasoning_effort、推奨サンプリング",
  "「パブリックプレビュー」を正しく読む:まだ何が欠けているか、Mistral自身のどの警告を真剣に受け止めるべきか"
]} />

<VerifyNote lastVerified="2026-12-22" source="https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview">
リリース日、プレビューの状態、コンテキストと出力の上限はMistralのリリースノートによります。モデルID、エイリアス、機能は[Mistral 5 Nano](https://docs.mistral.ai/models/mistral-5-nano)と[Mistral 5 Flash](https://docs.mistral.ai/models/mistral-5-flash)のモデルページによります。価格は[Mistralの料金ページ](https://docs.mistral.ai/inference/pricing)によります。正確なパラメータ数、精度、必要なハードウェア、推論レベル、推奨サンプリング、サービング用フラグ、既知の制限、ベンチマーク表は、[Nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)と[Flash](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)のHugging Faceモデルカードによります。ライセンス条項は[NanoのLICENSE.md](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md)によります。Flashのモデルカードも同じライセンス名と条項を記していますが、Flashのライセンスファイル自体は読んでいません。**未解決:**ドキュメントのモデルページには複数の出力モダリティのアイコンがある一方、Hugging Faceのカードは「text out」としています。出力はテキストのみとして扱います。確認時点で料金ページにBatch価格は載っていませんでした。ベンチマークはMistral自身の表で、Artificial Analysisの指標を引用したものです。この確認時点で独立した検証結果は公開されていません。
</VerifyNote>

## 一文でいうと

Nanoはデータセンター向けGPU 1枚で動く安価な長コンテキストモデルで、FlashはDeepSeekのピーク時出力価格の半額で使えるDeepSeekクラスのオープンモデルです。推論を販売する場合や大企業に勤めている場合、どちらもMITの意味での「オープン」ではないので、まずライセンスを読んでください。

## 2つのモデル一覧

| | Mistral 5 Nano | Mistral 5 Flash |
|---|---|---|
| APIのID(エイリアス) | `mistral-5-nano`(`mistral-5-0-nano`) | `mistral-5-flash`(`mistral-5-0-flash`) |
| Hugging Faceリポジトリ | `mistralai/NemoChonk-Nano-95B-A7B-Preview` | `mistralai/NemoChonk-Flash-422B-A24B-Preview` |
| パラメータ、総計 / アクティブ | 95.2B / 6.7B | 422.1B / 24.1B |
| コンテキスト / 最大出力 | 1M / 256K | 1M / 256K |
| 入力 / 出力 | テキスト+画像 / テキスト | テキスト+画像 / テキスト |
| Mistralの狙い | 大量処理、レイテンシとコストに敏感な作業 | エージェントとコーディングの作業 |
| API価格(100万トークンあたり、入力 / キャッシュ / 出力) | $0.105 / $0.0125 / $0.30 | $0.21 / $0.025 / $0.60 |
| 必要なハードウェア(モデルカード) | H100 ×1 または H200 ×1 | H100 ×8、H200 ×4、B200 ×2、またはB300 ×2 |
| 推論の強度 | `low`、`high`(デフォルト)、`max` | `low`、`high`(デフォルト)、`max` |
| 状態 | パブリックプレビュー | パブリックプレビュー |

Mistralは料金ページに**リージョン内推論は+10%**とも記載しています。データを特定リージョンに留める必要があるなら、見出しの価格ではなくその列で見積もってください。

名前でつまずきやすい点があります。Hugging Faceのリポジトリ名はNanoを「A7B」としていますが、モデルカードのアクティブパラメータは**6.7B**です。リポジトリ名は丸めてあり、正確な数値はモデルカードにあります。

## ライセンステスト:何よりも先に実行する

重みは**Mistral 5 Ecosystem Open-Weight License**の下で提供されます。ライセンスファイルは自らを「MITライセンスの改変版」と説明しており、その改変がほかのすべての前に立つ関門です。平易に言うと(これは当サイトの解釈であり、法的助言ではありません):

- **Model-as-a-Serviceの事業**を行う場合、つまり、API、ホスト型エンドポイント、その他の経路を問わず、推論やポストトレーニングのために第三者にモデルまたは派生物へのアクセスを与える場合、**または**
- あなたの組織の売上が**連続する任意の12か月で10億米ドルを超える**場合、

**あらゆる目的でモデルまたはその派生物を使う前に、Mistralから別途商用ライセンスを取得する**必要があります。

ライセンスには例外もあります。モデルをエンドユーザー向け製品に組み込む場合や、単にリクエストを中継する場合は、Model-as-a-Serviceに数えられません。社内での一時的なテストとベンチマークは免除され、Mistral自身の製品を通じた利用も免除です。

<Steps items={[
  {title: "まず売上を確認する", body: "会社の売上がいずれかの12か月間で10億ドルを超えるなら、そこで止まってください。社内の本番利用を含め、あらゆる利用の前に商用契約が必要です。社内テストの免除が対象とするのは一時的な評価で、デプロイではありません。"},
  {title: "次に、何を出荷するかを確認する", body: "モデルまたはそのファインチューンを公開し、組織の外の誰かがプロンプトを送って補完を受け取れるようにしていますか?それがModel-as-a-Serviceのケースで、こちらも別途ライセンスが必要です。"},
  {title: "次に、適用除外を確認する", body: "モデルが組み込み部品である製品、たとえばアプリ内の機能で、ユーザーがモデルに直接話しかけないものは、Model-as-a-Serviceの定義から除外されます。それに当てはまり、売上が基準未満なら、MIT風の条項が適用されます。"},
  {title: "著作権表示を残す", body: "MITと同様、ライセンスはコピーに著作権表示を含めることを求めます。再配布する重みやファインチューンには、LICENSEファイルを付けておいてください。"},
  {title: "迷ったらAPIを使う", body: "Mistral自身のホストAPIを呼ぶことは、Mistralの製品を通じた利用にあたり、免除されます。ライセンスの扱いが不明で、セルフホストの必要がないなら、APIなら問題を避けられます。"}
]} />

純粋なMITである[DeepSeek-V4.1-Flash](/docs/models/deepseek-v4-1-flash-open-weight-1m)や、Apache 2.0である[Qwen4-35B-A3B](/docs/models/qwen4-35b-a3b-open-weight-local)と比べてみてください。「オープンウェイト」という言葉はライセンスについて何も語りません。ダウンロード可能なチェックポイントが名前から想像されるものと異なりうる、ほかの形は[オープンウェイトにおける能力の削除](/docs/security/capability-redaction-open-weights)で扱っています。

## コスト:ClaudeとDeepSeekとの比較

**NanoとClaude Haiku 5.5。**[Haiku 5.5](/docs/models/haiku-5-5-the-100k-price-cliff)の定価は、100,000トークンまでのプロンプトで100万トークンあたり$0.10 / $0.50、それを超えると$0.50 / $2.50で、リクエスト全体が再計算されます。境目より下では、入力価格はほぼ同じで、Nanoの出力は40%安くなります。上では、Nanoの単一料金により、**入力は約5倍、出力は約8倍安い**計算です。10万〜100万トークンの長文書ジョブでは、この差がNanoを試す最大の理由です。自分のタスクで成り立つかは評価でしか答えが出ません。[エージェントの評価](/docs/playbooks/evaluating-agents)を参照してください。

**FlashとDeepSeek V4.1 Flash。**Mistral自身の表が引用するArtificial Analysis Intelligence Index v5.0.2では、Flashが**40.4**、DeepSeek V4.1 Flash 1214が**40.6**で、実質的に同点です。当サイトの[V4.1-Flashのページ](/docs/models/deepseek-v4-1-flash-open-weight-1m)にあるピーク時料金($0.30 / $1.20)では、Flashは入力が30%安く、**出力は半額**です。オフピークにはDeepSeekが価格を$0.15 / $0.60に半減するので、入力は安く、出力は同じになります。ジョブをオフピークに回せるなら、価格面の優位は消えます。決める前に、1214アップデートに対するDeepSeekの現行料金を再確認してください。どちらも1Mコンテキストのオープンウェイトで、本当の違いはライセンスです。

どちらの比較も、これらのモデルをClaudeの代替にするものではありません。Mistralの指標スコアはv5.0.2のものです。他の指標バージョンで引用されたスコア、たとえばGoogleが[Gemini Helium](/docs/models/gemini-helium-field-guide)で出したv5.1の数値とは、直接比較できません。Claudeの最新価格は[モデルと料金](/docs/whats-new/models-and-pricing)にあります。

## Mistralのベンチマーク表を注意して読む

| Mistralの数値(Artificial Analysis、Max強度) | Nano | Flash |
|---|---|---|
| Intelligence Index v5.0.2 | 35.6 | 40.4 |
| Coding Agent Index v2.1 | 31.1 | 43.1 |
| Terminal-Bench 4.1 | 32.8 | 44.4 |
| HLE-Diamond | 24.6 | 32.7 |
| Cyber Index v1(暫定) | 64.4 | 65.0 |

読み方の注意が2つあります。第一に、これらはデフォルトの`high`ではなく**Max**の推論強度での値なので、デフォルトではスコアが下がり、トークンも減ると考えてください。第二に、各モデルは手で選んだ比較対象と並べられています。Nanoは小型オープンモデル(Inkling 2 Small、Qwen4 35B A3B、Qwen3.8-Flash-Next)、FlashはDeepSeek V4.1 Flash 1214とGLM-5.3です。妥当な選択ですが、Claude、GPT、Geminiとの比較ではありません。比較対象の集合が主張の一部である理由は、[AIベンチマークの読み方](/docs/models/reading-ai-benchmarks)が説明しています。

## 重みを動かす

Mistralのモデルカードは、MistralトークナイザーとreasoningおよびTool呼び出し用パーサーを含む**Mistral管理のvLLMフォーク**を指しています。標準のvLLMで提供したり、汎用のチャットテンプレートを重みの前に置いたりすると、reasoningやツール呼び出しが正しく解析されないことがあります。アップストリームの対応が確認されるまでは、フォークを使ってください。

<PromptCard title="公開パーサーでMistral 5 Nanoを提供する(vLLMフォーク)">
{`# From Mistral's vLLM fork (linked from the Hugging Face model card)
vllm serve mistralai/NemoChonk-Nano-95B-A7B-Preview \\
  --reasoning-parser mistral \\
  --tool-call-parser mistral

# Per request: reasoning_effort = low | high (default) | max
# Recommended sampling from the model card:
#   temperature=1.0, top_p=1.0, min_p=0.005`}
</PromptCard>

ハードウェアを計画する前に、次の点を念頭に置いてください。

- **量子化はチェックポイントから自動検出されます。**`--quantization`フラグは不要です。NanoのカードはMXFP4精度を挙げながら、要件として「H100 ×1またはH200 ×1(FP8)」も示しており、2つの形式が混在しています。ハードウェアは小さいほうの形式ではなく、記載された要件に合わせてサイズを決めてください。
- **おおまかなメモリ計算(Mistralではなく当サイトの推定):**MXFP4は1パラメータあたり約4.25ビットなので、Nanoの95.2Bパラメータは、KVキャッシュとアクティベーションを除いて約50 GBの重みになります。だから80 GBのH100 1枚で足ります。同時に、64 GBのコンシューマ機は良くてもぎりぎりだとわかります。同じ計算でFlashはMXFP4で約224 GBの重みとなり、マルチGPUの仕事です。
- **どちらのチェックポイントも3トークンのMTP投機的デコーディングを備えています。**他のモデルのスループット数値は持ち越せません。自分で測ってください。
- **サードパーティ製の量子化が存在します**(Nanoには数百)。Mistralのものではありません。コミュニティのGGUFは、[GGUFマルウェア](/docs/security/gguf-chat-template-malware)に書かれているとおり扱い、実行前にチャットテンプレートを確認してください。

ローカル運用の一般的な流れは[Ollamaでモデルをローカル実行する](/docs/models/run-models-locally-ollama)から始めてください。そもそもセルフホストする価値があるかの判断は[ローカルモデルかClaudeか?](/docs/models/local-or-claude-agent)を参照してください。

## ここでの「パブリックプレビュー」の意味

Mistralは欠けている部分を隠していません。モデルカードは**外部のレッドチーミングが継続中**で、結果は入手でき次第公開するとしています。Nanoの既知の制限も挙げています。「攻撃的なサイバー能力ではトップクラスではない」こと、そして「プロンプトの書式に敏感なことがある」ことです。実務では後者が最も重要です。Claudeで調整したプロンプトは、ここでは通常より手直しが必要かもしれません。使うべきチェックリストは[モデル間でのプロンプト移植](/docs/models/porting-prompts-across-models)です。

Mistralは、一般提供の前に何が変わりうるのか、それがいつなのかを公開していません。プレビューのIDや重みは、気づかないうちに変わる可能性があります。セルフホストするならHugging Faceの正確なリビジョンを固定し、Mistralがリリースノートを更新したら評価を再実行してください。

<Callout type="tip" items={[
  "Nanoを試す対象:大量の抽出・分類と、10万トークンを超える長文書の作業。ここではHaiku 5.5の長いプロンプト向け料金が適用され、Nanoの単一料金は数倍安くなります。",
  "Flashを試す対象:本来ならDeepSeek V4.1 Flashを使うはずで、ライセンス条項が自分に合うオープンウェイトのエージェント・コーディング作業。",
  "Claudeに残る対象:難度の高いエージェント的コーディング、安全性評価が完了していることを今すぐ必要とするもの、書式への敏感さに合わせて再調整する余裕のないプロンプト。"
]} />

## クイックチェック

<Quiz questions={[
  {
    q: "売上10億ドル未満のスタートアップが、Mistral 5 Flashのファインチューンを提供する公開APIエンドポイントを用意したいと考えています。ライセンスは何を求めますか?",
    options: [
      "何も求めない。MITライセンスだから",
      "Mistralからの別途商用ライセンス。第三者に推論アクセスを与えることはModel-as-a-Serviceのケースだから",
      "APIドキュメントでの帰属表示だけ",
      "売上が10億ドルを超えたときに初めてライセンスが必要"
    ],
    answer: 1,
    explain: "Model-as-a-Service条項は売上に関係なく適用されます。たとえばAPIを通じて、第三者にモデルまたは派生物への推論アクセスを与える場合は、あらゆる利用の前に別途契約が必要です。"
  },
  {
    q: "300,000トークンのプロンプトで、Mistral 5 Nanoの定価はClaude Haiku 5.5と比べてどうですか?",
    options: [
      "ほぼ同じ",
      "Nanoは入力が約5倍、出力が約8倍安い。Haiku 5.5は10万トークンを超えるリクエストを再計算するから",
      "Haiku 5.5のほうが安い",
      "Nanoは300,000トークンのプロンプトを受け付けられない"
    ],
    answer: 1,
    explain: "10万トークンを超えるとHaiku 5.5は$0.50 / $2.50で課金されます。Nanoの定価は$0.105 / $0.30で、ウィンドウは1Mです。10万トークン未満では入力価格はほぼ同じです。"
  },
  {
    q: "Mistral 5 Flashの指標スコア40.4を、他のモデルの公表された指標スコアと比べるとき、なぜ注意が必要ですか?",
    options: [
      "Mistralが数値を丸めているから",
      "Max強度・指標v5.0.2での測定であり、他の指標バージョンや強度の数値は同じ尺度ではないから",
      "Artificial Analysisはオープンモデルをテストしないから",
      "Flashには推論モードがないから"
    ],
    answer: 1,
    explain: "Mistralの表はMax強度とIntelligence Index v5.0.2を使っています。たとえばGoogleはGemini Heliumをv5.1で引用しています。比較は同条件のものどうしに限ってください。"
  }
]} />

<Flashcards cards={[
  { front: "Mistral 5 Nano", back: "mistral-5-nano。総計95.2B / アクティブ6.7BのMoE。コンテキスト1M、出力256K、テキスト+画像入力。100万トークンあたり$0.105 / $0.30(キャッシュ入力$0.0125)。H100またはH200 1枚。" },
  { front: "Mistral 5 Flash", back: "mistral-5-flash。総計422.1B / アクティブ24.1BのMoE。1M / 256K。100万トークンあたり$0.21 / $0.60(キャッシュ入力$0.025)。H100 ×8、H200 ×4、B200 ×2、またはB300 ×2。" },
  { front: "ライセンスの関門", back: "Mistral 5 Ecosystem Open-Weight License、改変MIT。Model-as-a-Service事業、または任意の12か月で売上10億ドル超なら、あらゆる利用に別途商用ライセンスが必要。社内の一時的テストとMistral製品経由の利用は免除。" },
  { front: "サービング設定", back: "MistralのvLLMフォークに --reasoning-parser mistral と --tool-call-parser mistral。reasoning_effort は low / high(デフォルト)/ max。temperature 1.0、top_p 1.0、min_p 0.005。" },
  { front: "プレビューの注意点", back: "外部レッドチーミングはまだ継続中。Nanoはプロンプトの書式に敏感。GA日や変更点の一覧は未公開。" }
]} />

<Callout type="takeaways" items={[
  "オープンウェイトのMoEが2つ、どちらも1Mコンテキスト:Nanoはデータセンター向けGPU 1枚で動き、Flashはマルチ GPUノードが必要。",
  "「改変MIT」には本物の関門がある:Model-as-a-Service、または売上10億ドル超なら、あらゆる利用に別途商用ライセンスが必要。コードを書く前にライセンステストを。",
  "NanoのHaiku 5.5に対する最大の強みは10万トークン超。FlashはインデックスでDeepSeek V4.1 Flashと並び、ピーク時の出力価格は半分。ただしDeepSeekのオフピーク料金がその優位を消す。",
  "MistralのvLLMフォークとパーサーを使う。汎用テンプレートではreasoningとツール呼び出しの解析が壊れることがある。",
  "これはプレビュー:リビジョンを固定し、更新のたびに評価を再実行し、書式への敏感さに合わせたプロンプト再調整を覚悟する。"
]} />

## 出典とさらに読む

- [Mistral:Mistral 5 NanoとMistral 5 Flashがパブリックプレビューに(リリースノート、2026年12月17日)](https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview)
- [Mistralドキュメント:Mistral 5 Nano](https://docs.mistral.ai/models/mistral-5-nano)と[Mistral 5 Flash](https://docs.mistral.ai/models/mistral-5-flash)のモデルページ
- [Mistralドキュメント:料金](https://docs.mistral.ai/inference/pricing)
- [Hugging Face:NemoChonk-Nano-95B-A7B-Previewのモデルカード](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)と[ライセンス](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md)
- [Hugging Face:NemoChonk-Flash-422B-A24B-Previewのモデルカード](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)

## 次へ

- [Mistral Large 4(Le Chonk)](/docs/models/mistral-large-4-le-chonk):Mistralの1.05Tフラッグシップと段階的リリース
- [DeepSeek-V4.1-Flash](/docs/models/deepseek-v4-1-flash-open-weight-1m):インデックスでFlashと並ぶ、MITライセンスのオープンウェイト
- [ローカルモデルかClaudeか?](/docs/models/local-or-claude-agent):セルフホストが割に合うとき

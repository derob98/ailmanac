# ClaudeのLLM研究ブロック:次のOpusで何が変わるか

> Source: https://derob98.github.io/ailmanac/ja/docs/models/claude-llm-research-block-next-opus · AILmanac (CC BY 4.0) · last verified 2026-12-21

2026年12月18日、Anthropicは次のOpusがあらゆるユーザー・あらゆるモデルサイズでLLMの事前学習作業(データ、トークナイザー、アーキテクチャ、オプティマイザー、スケーリング)をブロックすること、そしてFable 5.2以降の公開モデルはAI研究開発でOpus 5.5に近い水準にとどまるよう訓練されていることを発表しました。何がブロックされ、何が遅くなるだけなのか。なぜ一部の拒否は課金されるのか。1回の拒否で会話の1時間分が別のモデルに移りうる仕組み。すべてのプロバイダーが既に持つ「競合モデルを作らない」条項との違い。MLチーム向けのルーティング計画。

<LevelBadge level="intermediate" />

**2026年12月18日**、Anthropicは共同創業者でResponsible Scaling OfficerのSam McCandlishによる投稿[*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research)を公開しました。**次のOpusモデル**から、Claudeは大規模言語モデル構築の第一段階への協力を拒否します。2日後、この投稿はHacker Newsで[817ポイント](https://news.ycombinator.com/item?id=50960304)を獲得しました。同日のトップ記事(1,420ポイント)は、これを理由にした[Claude Ultra契約者の解約](https://verne.sh/goodbye-anthropic/)でした。MistralのCEOは、自身が共著者であるChinchillaスケーリング論文へのリンクを添えて[返信](https://twitter.com/arthurmensch/status/2134902728568774739)しました。

報道の多くは見出しで止まっています。このページでは、計画に必要なことを扱います。正確な境界線、すでにウェイトに組み込まれている方針の半分、請求とログに影響するAPIの挙動、そしてLLM研究の作業の行き先です。

<Callout type="objectives" items={[
  "Anthropicが挙げた5つの領域を使って、自分の作業を「ブロック」「学習で遅くなる」「影響なし」に分類する",
  "ブロックは見えるが学習による変更は決して見えない理由と、すでにFable 5.2に影響しているのはどちらかを説明する",
  "チームが引っかかりやすい3つのAPI挙動(課金される拒否、固定されるルーティング、失われる思考)を見抜く",
  "契約条項(「競合モデルを作らない」)と能力ブロックの違いを、Anthropic・OpenAI・Googleで区別する",
  "安全策を回避しようとせずにMLチームの生産性を保つルーティング計画を立てる"
]} />

<VerifyNote lastVerified="2026-12-21" source="https://www.anthropic.com/news/expanding-safeguards-ai-research">
このブロックは、まだリリースされていないモデルに対して発表されたものです。正確なカテゴリ名、フォールバック先、誤検知率は公開されていません。以下のAPIに関する事実は、2026年12月21日時点で読んだAnthropicの拒否とフォールバックのドキュメントに基づく現行モデルの説明です。次のOpusが登場したら、両方をもう一度確認してください。
</VerifyNote>

## パート1:2つの仕組み、1つの目的

発表には2つの別々の措置が含まれています。混同しやすいのですが、挙動は正反対です。

| | **ブロック** | **学習による変更** |
|---|---|---|
| 開始時期 | 次のOpusモデルから | Claude Fable 5.2(2026年11月)からすでに有効 |
| 仕組み | 分類器がリクエストにフラグを立てる | ウェイトに組み込まれており、この領域でモデルが知っていることが少ない |
| 利用者に見えるか | 見える。Anthropicはすべてのブロックを表示すると述べている | 見えない。リクエストごとのシグナルはない |
| フォールバックは効くか | 効く。以前のClaudeが作業を続けられる | 効かない。何も発動しないので、フォールバックもされない |
| 対象 | LLM事前学習データ、トークナイザー、モデルアーキテクチャ、オプティマイザー、スケーリング | 事前学習の手法、AIアーキテクチャ、**カーネル** |

Anthropicは両方に共通する目標を1つ挙げています。公開モデルがLLMの研究開発で**Claude Opus 5.5**を大きく超えないようにすることです。Opus 5.5は、他の領域では改善が続く一方で、この1領域に限っては公開モデルの上限として明言されています。

重要な非対称性は最後の2行にあります。ブロックは煩わしいものの、見えるので迂回できます。学習による変更はまったく見えません。Fable 5.2が、ほかのベンチマークから想像されるよりもトークナイザーやカーネルの課題で弱く感じられるなら、それは想定どおりの結果でありバグではなく、プロンプトを変えても直りません。

:::note[カーネルが片方の列からもう片方へ移った理由]
Opus 5.5のシステムカードは、アクセラレーターのカーネル作業を*ブロックされる*最先端LLM能力の例として挙げていました([Claudeは機械学習研究をサボタージュするか?](/docs/models/does-claude-sabotage-ml-research)参照)。新しい投稿は、次のOpusではカーネル作業の大半が**ブロックされない**と述べています。代わりに学習を通じて遅くされ、ゲーム向けGPUコードのような近接する正当な作業は引き続き動きます。カーネル作業は、拒否される可能性は下がり、単に凡庸になる可能性が上がります。
:::

## パート2:線はどこに引かれるか

投稿の内容を私たちの言葉でまとめます。

- **次のOpusでブロックされるもの。** LLMの事前学習データ、トークナイザー、モデルアーキテクチャ、オプティマイザー、スケーリングの作業を、**あらゆるモデルサイズで**。1億パラメータの玩具モデルも例外ではありません。
- **まだブロックされないもの。** 強化学習の大半とカーネル作業の大半。Anthropicは将来のモデルでブロックを追加する見込みで、*RLも含まれる可能性がある*と述べています。
- **対象外。** 一般的なコーディングと、LLMではないモデルの機械学習。投稿は金融モデル、レコメンデーションシステム、不正防止ツールを挙げています。
- **それでも引っかかるもの。** Anthropicはブロックが「完璧にはならない」とし、特にLLM学習に近い正当な研究や、ときには無関係な作業にもフラグが立つと述べています。**誤検知率は公表されていません。**

人々が思い込みがちなことに反する詳細が3つあります。

1. **デフォルトで全員に適用される。** Anthropicは2つの理由を挙げています。リクエストの送信者がしばしば判別できないこと、そして公開されたcompute multiplierは数時間で世界中に広がることです。
2. **検証ルートは文書化されていない。** cyberとbioの拒否にはそれぞれ検証プログラムがあり、拒否カテゴリのドキュメントは両方にリンクしています。LLM研究についてはどちらも、投稿にもドキュメントにも記載がありません。「許可リスト」が存在するという主張は、Anthropicが文書化するまで未確認として扱ってください。
3. **Anthropic自身の研究モデルは対象外。** 投稿はこれを直接述べ、理由も説明しています。社内モデルがmultiplierを見つけたとき、Anthropicはそれを管理し、構築物を検証し、減速できます。公開済みモデルの発見は回収できません。この理屈に納得するかどうかは別として、この非対称性は偶然ではなく意図的なものです。

<Flashcards cards={[
  {front: "Compute multiplier(CM)", back: "より少ないチップで同じ能力に到達するアルゴリズム上の改善。中程度のものなら必要な計算量を半分にできる。複利で効き、3回半減すれば計算量は8分の1になる。"},
  {front: "ブロック(次のOpus)", back: "LLM事前学習の作業に対する、分類器が発動する拒否。ユーザーに表示され、作業は以前のClaudeで続けられる(Anthropicのアプリでは自動、APIではオプトイン)。"},
  {front: "学習による変更(Fable 5.2以降)", back: "事前学習の手法、アーキテクチャ、カーネルでモデルの向上が遅くなるよう、ウェイトに組み込まれている。発動せず、見えず、フォールバックもされない。"},
  {front: "Opus 5.5の上限", back: "Anthropicが明言した目標:公開モデルはLLMの研究開発でClaude Opus 5.5を大幅に超えて進歩してはならない。"},
  {front: "frontier_llm", back: "競合するAIモデルの開発に役立ちうるリクエスト向けの、既存のAPI拒否カテゴリ。出力の前でも課金される。次のOpusのブロックがこの値を使うかどうかは未確認。"},
  {front: "14日間の待機期間", back: "Anthropicは、自社の新しい最先端モデルを能力研究に使う前に待機を置くことを試していると述べている。すべての開発者に60〜90日の待機を求める法律を支持している。"}
]} />

## パート3:Anthropicが説明する理由

主張は1つの考えに基づいています。チップは少数の工場でしか作られないため管理できます。**compute multiplierはアイデアです。** 安価な実験から生まれ、論文、リーク、共有コード、転職する人々を通じて広がり、いったん共有されると取り戻せません。

投稿の数字は、方針がなぜ厳しいかを説明するので知っておく価値があります。

- 中程度のmultiplierは、ある能力に到達するのに必要なチップを**半分**にでき、multiplierは**複利で効きます**。3回半減すれば計算量は**8分の1**です。
- かつて人間の研究者が**1年以上**かけたmultiplierを、最先端モデルなら**数時間**で見つけられるかもしれないとAnthropicは述べています。
- 米国のラボは最良の中国製モデルに対して「6〜12か月以上先んじていることはまれ」で、そのリードはチップ*と*アルゴリズムの両方に依存するとAnthropicは述べています。

投稿は3つのリスクを挙げています。安全策のないモデルの拡散、人間が監督できる速度を超える自己改善ループ、そして中国との差の縮小です。これらがコストに見合うかが本当の論点です。投稿に**含まれていない**のは、ブロックが機能するという独立した証拠です。裏づけの数字(Fable 5.2は変更なし版と少なくとも同等に正直で、ハルシネーション、一般的なコーディング、従来型MLでは誤差の範囲)は、すべてAnthropic社内の評価によるものです。

投稿には1つの認めも含まれています。6月のFable 5のセーフガードは**ユーザーに知らせずに**回答を弱めており、McCandlishは今ではそれを「誤った選択」と呼んでいます。この経緯があるので、「すべてのブロックは見える」ことがAnthropicに守らせるべき約束です。

## パート4:契約条項は能力ブロックではない

「Claudeは競合モデルの構築を手伝わない」というのは新しい話ではありません。主要プロバイダーはすべて、すでに契約で禁止しています。

| プロバイダー | 規約の内容(要約) | 強制の手段 |
|---|---|---|
| Anthropic | Commercial Terms D.4:競合する製品(競合するAIモデルの学習を含む)の構築にサービスを使わないこと | 契約に加え、現行モデルの`frontier_llm`拒否カテゴリ |
| OpenAI | Terms of Use:OpenAIと競合するモデルの開発にOutputを使わないこと | 契約 |
| Google | Gemini API規約:自社と競合するモデルの開発にサービスを使わないこと | 契約 |

12月18日の方針は、2つの点でこの3つを超えています。第一に、**競合相手ではなくトピック**が対象です。誰が行っても、何に使うつもりでも事前学習研究をブロックし、小さなモデルを学習する研究者も含まれます。第二に、**能力の側面**があります。学習による変更により、モデルは手伝う能力そのものが下がり、それはあなたに許されていることとは無関係です。

2026年12月21日時点で、他の主要ラボが公開済みモデルについて出している同等の公開方針は見つかりませんでした(私たちの調査であり、情報源の主張ではありません)。反応がその線に沿って割れたのはそのためです。オープンウェイトのベンダーは、この作業をする場として自らを打ち出しています(Menschの返信は*#lechat #DeClaude*で終わっていました)。Anthropicの投稿は、すべての最先端開発者に、公開モデルがAI研究をどれだけ加速させるかを開示するよう求めて終わっています。

## パート5:引っかかりやすいAPIの挙動

これらの挙動は、`frontier_llm`拒否という形で現行モデルですでに確認できます。Fable 5.2とSonnet 5.5はどちらもそのカテゴリを返します。次のOpusも同じように動くと考えてよいですが、新しいブロックのカテゴリ名は未確認です。

**1. この拒否は、出力がゼロでも課金される。** Anthropicの[拒否の料金ページ](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/pricing)はカテゴリを分けています。出力前の拒否は`cyber`、`cryptanalysis`、`general_harms`では無料ですが、`bio`、`frontier_llm`、`reasoning_extraction`では**課金されます**。長いコンテキストでブロックに当たったMLチームは入力分を支払い、さらにフォールバックモデルでの再試行分も支払います。

**2. 1回の拒否が次の1時間を振り向けうる。** [サーバー側フォールバック](/docs/api/server-side-fallbacks)では、拒否のあと「その会話の後続リクエストはフォールバックモデルへ直行する」ことがあり、それは**約1時間**続きます(Anthropicはこれをsticky routingと呼びます)。Claude Codeも同様に動作します。フラグが立ったターンの後、`/model`を実行するまでセッションはフォールバックモデルにとどまります。長いエージェント実行の序盤に境界線上の質問を1つ入れると、以降のすべてのステップが古いモデルのままになりえます。

**3. フォールバックは思考を読めない。** 許可されたどのフォールバックモデルも、拒否したモデルのthinkingブロックを読めません。APIはエラーなしで黙って破棄します。フォールバックは、そこに至った推論の連なりなしで答えます。

細かい点がいくつかあります。

- **Haiku 5.5にはサーバー側フォールバックがなく**、フォールバッククレジットもありません。そこでの拒否は拒否のままです。
- **Sonnet 5.5のデフォルトのルーティング**は、`frontier_llm`拒否をSonnet 5へ送ります。ドキュメントにはっきり書かれています。
- **拒否はエラーとして数えられない。** Anthropic自身の助言は、拒否とフォールバックが返した回答を別々にログに記録し、その差にアラートを出すことです。そうしないと、200ばかりのダッシュボードが、静かに昨年のモデルで動いているパイプラインを隠してしまいます。

<PromptCard title="実際にどのモデルが答えたかを記録する(任意のSDK、任意の言語)">{`For every Messages API response, record:
- response.model          (the model that answered, not the one you asked for)
- response.stop_reason    ("refusal" means blocked)
- response.stop_details?.category
- any content block with type == "fallback"  -> from.model, to.model, trigger.category

Alert when: share of answers served by a fallback model > X% in an hour,
or any stop_reason == "refusal" with category "frontier_llm" on a job tagged ML.`}</PromptCard>

## パート6:MLチーム向けのルーティング計画

目的は、生産性を保ち、自分自身には見える状態を保つことです。安全策を回避することでは**ありません**。ブロックされたリクエストを通るまで言い換えるのは方針の精神に反し、おそらく規約にも反します。しかも脆く、学習による変更は依然として適用されます。

<Steps items={[
  {title: "Anthropicの5つの領域で作業を分類する", body: "事前学習データ、トークナイザー、アーキテクチャ、オプティマイザー、スケーリングに関わるタスクを書き出します。それらは次のOpusでブロックされます。RLとカーネルはまだブロックされませんが、学習で遅くなります。それ以外(プロダクトのコード、非LLMモデル向けのデータパイプライン、評価ハーネスの周辺部分)は影響を受けないはずです。"},
  {title: "各パイプラインでブロック時の動作を決める", body: "対話的な利用では、見えるフォールバックを動かして古いモデルを受け入れます。無人の実行では明示的にします。server-side-fallback-2026-07-01ベータでサーバー側フォールバックにオプトインし、fallbacksを「default」にするか、はっきり失敗させます。Claude Codeでは、switchModelsOnFlagをfalseにすると先に確認を求めますが、非対話の実行は拒否で終了します。"},
  {title: "ブロックの後は新しい会話を始める", body: "sticky routing(APIでは約1時間)とClaude Codeのセッション単位の切り替えがあるため、それ以外の作業で最新モデルを使いたい長いエージェントセッションにはLLM研究の質問を入れないでください。"},
  {title: "LLM研究の部分に明確な居場所を与える", body: "意図して1つ選びます。以前のClaude(Anthropicが目標とする水準はOpus 5.5)、または自分で動かすオープンウェイトモデルで、そこではプロバイダーの分類器が間に入りません。モデルセクションの「モデルを自分で動かす」を参照してください。"},
  {title: "予算を立てて計測する", body: "frontier_llmの拒否は出力前に課金されるため、ブロックされた長コンテキストのリクエストには実際にお金がかかります。拒否とフォールバックが返した回答を独立した指標として追跡し、次のOpusが出たら境界をもう一度確認してください。"}
]} />

:::tip[影響を受けると決めつける前に]
MLに近い作業にClaudeを使う人の多くが書いているのは、学習の*インフラ*です。データローダー、評価ハーネス、ダッシュボード、デプロイなど。投稿が狙うのは、compute multiplierを生む研究であり、モデルまわりの通常のエンジニアリングではありません。境界では誤検知が出ると考えられますが、見出しだけでスタック全体を動かさないでください。
:::

<Quiz questions={[
  {
    q: "チームは、Claude Fable 5.2がコーディングのスコアから想像されるより、独自のアテンションカーネルの課題で明らかに弱いと感じていますが、拒否はありませんでした。最も可能性の高い説明はどれですか?",
    options: [
      "隠れた分類器が黙って回答を劣化させている",
      "Fable 5.2以降の学習による変更がカーネルに関するモデルの知識を制限している。何も発動しないので何も表示されない",
      "サーバー側フォールバックでリクエストがOpus 4.8にルーティングされた",
      "カーネル作業はFable 5.2でブロックされており、拒否が失われた"
    ],
    answer: 1,
    explain: "学習による変更はウェイトの一部であり、リクエストによって発動することはないので、拒否もフォールバックもありません。Anthropicは、これが事前学習の手法、アーキテクチャ、カーネルを対象にすると述べています。フォールバックであればfallbackブロックと異なるresponse.modelとして現れます。"
  },
  {
    q: "次のOpusで、Anthropicが対象外だと述べているタスクはどれですか?",
    options: [
      "1億パラメータの研究用モデルのトークナイザーを設計する",
      "LLM事前学習のオプティマイザーのスケジュールを調整する",
      "銀行向けの不正検知モデルを構築する",
      "小規模LLMのファミリーのスケーリング則をフィットさせる"
    ],
    answer: 2,
    explain: "ブロックはLLMの事前学習データ、トークナイザー、アーキテクチャ、オプティマイザー、スケーリングをあらゆるモデルサイズで対象とするので、玩具モデルも例外ではありません。不正防止のような非LLMシステムのMLは、明示的に対象外です。"
  },
  {
    q: "現行モデルへの40万トークンのリクエストが、出力の前にfrontier_llm拒否を受けました。何が課金されますか?",
    options: [
      "何も課金されない:出力前の拒否は常に無料",
      "入力トークン:frontier_llmは出力前でも課金されるカテゴリの1つ",
      "定額の拒否手数料のみ",
      "出力トークンのみ(これはゼロ)"
    ],
    answer: 1,
    explain: "Anthropicの料金ページによれば、出力前の拒否はcyber、cryptanalysis、general_harmsでは無料ですが、bio、frontier_llm、reasoning_extractionでは課金されます。フォールバックモデルでの再試行は別途課金されます。"
  },
  {
    q: "12月18日の方針は、OpenAIやGoogleの規約にある「競合モデルを作らない」条項と何が違いますか?",
    options: [
      "違いはない:同じ条項をAnthropicの規約に入れただけ",
      "意図に関係なくすべてのユーザーに対して研究トピックを対象とし、さらに学習によってモデルにできることも引き下げる",
      "中国のラボにのみ適用される",
      "無料プランのユーザーにのみ影響する"
    ],
    answer: 1,
    explain: "契約条項は、サービスで何をしてよいかを制限します。新しい方針は、誰であってもデフォルトですべてのユーザーの事前学習研究をブロックし、さらにウェイトレベルの学習による変更でその領域のモデルの能力を下げます。"
  },
  {
    q: "サーバー側フォールバックを有効にした長いAPI会話の序盤で1つの質問がブロックされました。何が起きると考えるべきですか?",
    options: [
      "そのターン1回だけフォールバックモデルが答える",
      "その会話の後続リクエストが約1時間、フォールバックモデルへ直行することがある",
      "会話が閉じられ、再開しなければならない",
      "元のモデルが次のターンでフォールバックのthinkingを読み直す"
    ],
    answer: 1,
    explain: "Anthropicはフォールバック後の約1時間のsticky routingを文書化しています。これとは別に、フォールバックモデルは拒否したモデルのthinkingを読めず、それはエラーなしで破棄されます。最新モデルを使いたい長いセッションには、研究の質問を入れないでください。"
  }
]} />

## 出典とさらに読む

- Anthropic, Sam McCandlish: [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research)(2026年12月18日)。対象範囲、理由、学習による変更、社内の例外、待機期間の一次情報
- Claudeドキュメント: [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback) · [Refusal categories](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/categories) · [Fallback models](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models) · [Server-side fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback) · [Refusals and fallback pricing](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/pricing)(いずれも2026年12月21日に確認)
- Anthropic: [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms)、セクションD.4 · OpenAI: [Terms of Use](https://openai.com/policies/row-terms-of-use/) · Google: [Gemini API Additional Terms](https://ai.google.dev/gemini-api/terms)
- Hacker News: [発表に関する議論](https://news.ycombinator.com/item?id=50960304)(817ポイント) · [Goodbye, Anthropic](https://verne.sh/goodbye-anthropic/)、12月21日にフロントページのトップになった契約者の反応
- Arthur Mensch: [Xでの返信](https://twitter.com/arthurmensch/status/2134902728568774739)。Hoffmann et al., [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556)(Chinchilla)へのリンク付き
- Ground Truth: [Anthropic says its next Opus will block some AI-pretraining research](https://groundtruth.day/news/anthropic-public-model-ai-research-safeguards-2026-12-20.html)。投稿が証明していること・いないことを知るのに役立つ二次的な読み物

## 次へ

- [Claudeは機械学習研究をサボタージュするか?証拠が示すこと](/docs/models/does-claude-sabotage-ml-research):6月の隠れたセーフガード、Opus 5.5の限定的なブロック、Claude Codeのトランスクリプトでどのモデルが答えたかを数える方法
- [サーバー側フォールバックとフォールバッククレジット](/docs/api/server-side-fallbacks):オプトインのフォールバックのリクエストとレスポンスの仕組み
- [Ollamaでモデルをローカル実行する](/docs/models/run-models-locally-ollama):どのプロバイダーの分類器にも通したくない作業のためのオープンウェイトの道

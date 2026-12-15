# Claude ユーザーのための Grok

> Source: https://derob98.github.io/ailmanac/ja/docs/models/grok-for-claude-users · AILmanac (CC BY 4.0) · last verified 2026-12-06

Claude には慣れているが、xAI の Grok が必要? 重要な違い — リアルタイムの X/ウェブ検索、OpenAI 互換 API、そして Grok Build コーディングエージェント — と、そのまま活かせるすべて。

<LevelBadge level="beginner" />

あなたはすでに Claude の考え方が身についている。ところが同僚が、*今まさに*起きていることを尋ねるなら **Grok** だと熱く語る。あるいは X/Twitter に直結したアシスタントが必要なプロジェクトが出てくる。または、OpenAI 形式のコードベースを渡され、代わりに xAI に向けてほしいと頼まれる。朗報だ — あなたの知識のほぼすべてはそのまま活かせる。しかも一点(API)については、乗り換えはほぼ無料に近い。このページは、あなたの Claude のメンタルモデルを **xAI の Grok** に対応づけ、本当に動作が異なる数少ない点に注意を促し、Grok のほうが優れた選択になりがちな場面を示す。

<Callout type="objectives" items={[
  "Claude の概念を Grok の対応物に翻訳する(Grok アプリ、xAI API + コンソール、モデルの各バリアント、Grok Build)",
  "あなたの Claude のプロンプト習慣のうち、そのまま通用するものを知る(ほぼすべて)",
  "Grok の 2 つの本質的な差別化要素を理解する:ネイティブなリアルタイム X/ウェブ検索と OpenAI 互換 API",
  "Grok が輝きやすい場面を知る — ライブ/時事的な作業と、OpenAI からのドロップイン移行",
]} />

<VerifyNote lastVerified="2026-12-06" source="https://docs.grok.com/developers/models">
正確なモデル名、バージョン番号、コンテキストウィンドウのサイズ、プラン階層、価格は xAI で**絶えず変化する**(Grok は 2026 年だけで複数のポイントリリースを出している)。このページは、色あせないメンタルモデルと概念対応づけを教えるものだ。具体的な名前・上限・価格については、ここに書かれた数値を鵜呑みにせず、xAI 自身の最新ドキュメント(Sources にリンク)を確認してほしい。
</VerifyNote>

## 60 秒の概念マップ

一節だけ読むなら、ここを読んでほしい。あなたが Claude で知っていることが、Grok の世界でどう対応するかを示す:

| Claude での呼び名… | Grok の世界では… | 同じ考え方? |
| --- | --- | --- |
| Claude.ai(チャットアプリ) | **Grok アプリ**(grok.com、X アプリ、モバイル) | はい — 消費者/アシスタント向けの窓口 |
| モデルセレクター(Opus / Sonnet / Haiku) | Grok のモデル一覧(**Grok 4.7** のようなフラッグシップ、以前の 4.x リリース、**reasoning** と **non-reasoning** のバリアント、さらに画像・動画・音声の専用モデル) | はい — 同じ考え方、名前が違う |
| Claude Code(ターミナルでのエージェント型コーディング) | **Grok Build**(xAI のコーディングエージェント CLI) | 近い — 下記参照 |
| コンソール / API とワークベンチ | **xAI API**(`https://api.x.ai/v1`)と xAI コンソール | はい — プロトタイプ作成とキー取得のための開発窓口 |
| ツール使用 / 関数呼び出し(API) | **関数呼び出し**(OpenAI 互換の形式) | はい — 同じループ、しかもここでは JSON まで見覚えがある |
| ウェブ検索 / 引用 | モデルに組み込まれた**ネイティブなリアルタイム X + ウェブ検索** | 近い — ただし明らかに「ライブ」寄り |

要点:学ぶべき*新しい概念*はほとんどない。すでに理解しているものの**名称変更と配置換え**がほとんどだ — プラス、Grok が Claude より一歩踏み込んでいる 2 つの領域がある:**X/ウェブデータへのリアルタイムアクセス**と、**ドロップイン可能な OpenAI 互換 API** だ。

## API はドロップイン — 開発者にとってこれが最大の点

開発者にとって最も大きく変わる違いはこれだ:**xAI API は OpenAI の API 仕様に従う。** ベース URL は `https://api.x.ai/v1` なので、すでに OpenAI 互換クライアントと通信するコードがあるなら、移行はしばしば*ベース URL を変えてキーを差し替えるだけ*だ。<VerifyNote lastVerified="2026-12-06" source="https://docs.grok.com/developers/quickstart">xAI は自社 API を、ベース URL `https://api.x.ai/v1` の OpenAI 互換として文書化している。正確な互換範囲(どのパラメータやエンドポイントがきれいに対応するか)は進化するため、xAI の最新クイックスタートで確認すること。</VerifyNote>

Claude ユーザーにとってこれは腑に落としておく価値がある。というのも Claude の Messages API は*独自の*形式(独自のリクエスト/レスポンス形式、独自の `tool_use`/`tool_result` ブロック)を持つからだ。Claude から来たなら、反射をこう調整しよう:

<Steps items={[
  {title: "Anthropic ではなく OpenAI の SDK に向ける", body: "Grok は OpenAI 形式のクライアント経由で到達する。第三の方言に翻訳するのではなく、あなた(またはライブラリ)がすでに知っている OpenAI のリクエスト形式を再利用する。"},
  {title: "ベース URL + キーを変える", body: "ベース URL を https://api.x.ai/v1 に設定し、xAI のキーを使う。既存の OpenAI 互換の配管の多くはそのまま動き続ける。"},
  {title: "ツール呼び出しの JSON をほぼそのまま再利用する", body: "形式が OpenAI 互換なので、関数呼び出しの定義は Claude と OpenAI の間よりもはるかに直接的に移せる — 罠ではなく、正真正銘の便利さだ。"},
  {title: "それでもモデル ID は確認する", body: "唯一正しく設定しなければならないのはモデル名(例:最新の grok-4.x の ID)だ。モデル ID は最も動きの速い詳細 — ライブのモデルページを確認しよう。"},
]} />

<PromptCard title="ドロップイン移行(Python、OpenAI SDK)">
{`from openai import OpenAI

client = OpenAI(
    api_key="YOUR_XAI_KEY",          # an xAI key, not an OpenAI key
    base_url="https://api.x.ai/v1",  # the only structural change
)

resp = client.chat.completions.create(
    model="grok-4.7",                # confirm the current id in xAI docs
    messages=[{"role": "user", "content": "Summarize today's top AI headline."}],
)
print(resp.choices[0].message.content)`}
</PromptCard>

<Callout type="warning" items={[
  "ドロップイン ≠ 同一の挙動。ワイヤ形式は OpenAI 互換だが、モデルは Grok だ — その性格、拒否の境界、リアルタイムの知識は異なる。評価を再実行すること。Claude(や GPT)向けに調整したプロンプトが同じ性能を出すと決めつけてはいけない。",
  "ライブの API キーをプロンプト、リポジトリ、チャットに貼り付けてはならない。Anthropic キーと同じく、環境変数とシークレット管理を使うこと。",
]} />

## リアルタイムの X + ウェブ検索こそ真の目玉

ここが、あなたの Claude の習慣から最も大きく分岐する点だ。Grok は xAI によって、**X(Twitter)とウェブの情報へのネイティブでリアルタイムなアクセス**を備えて作られており、xAI はライブ検索をモデルの回答方法の第一級の一部と位置づけている。<VerifyNote lastVerified="2026-12-06" source="https://docs.grok.com/developers/tools/overview">xAI は Web Search と X Search を、関数呼び出しと並ぶ API の組み込みツールとして文書化している。正確な取得の挙動、鮮度、プランごとの制限は変わるため、xAI の現行の製品ページで確認すること。</VerifyNote>

Claude ユーザーにとっての意識の切り替えはこうだ:Claude では、*最新の*情報が必要なとき、検索ツール・取得パイプライン・コネクタに手を伸ばし、知識のカットオフについて慎重に考える。Grok では、「今 X で / ウェブで何が起きているか」が組み込みのデフォルトに近い。それにより Grok は、**ライブ、時事、社会の空気感**を問う質問での自然な選択肢になる — そして*何を疑うべきか*も変わる:ライブの結果でも、あらゆるウェブコンテンツに適用するのと同じ出典確認の規律が依然として必要だ。

<Callout type="tip" items={[
  "鮮度の軸では Grok に頼ろう:速報、話題の議論、『今日みんなが何と言っているか』。構造的にそこが強みだ。",
  "検証については Claude の勘を保とう:リアルタイム ≠ 権威。出典を求め、バズった投稿は事実ではなく確認すべき主張として扱うこと。",
  "鮮度には半減期がある。長く使えるリファレンス資料では、ライブ検索の回答は古びたり、最も声の大きい最近の意見に偏ったりしうる — 下記の注記を参照。",
]} />

なぜ新しさと真実は同じではないのか、というより深い考え方については、[Freshness & Half-Life](/docs/frontiers/freshness-half-life) と [Hallucinations](/docs/foundations/hallucinations) を参照 — どちらも、あらゆるリアルタイム検索アシスタントに直接当てはまる。

## Grok Build は xAI 版の Claude Code

あなたが **Claude Code** に住んでいるなら、xAI の **Grok Build** が最も近い対応物だ:Claude Code や OpenAI の Codex CLI と同じレーンで競うコーディングエージェントである。ターミナルでは `grok` コマンドとして(対話的に、またはスクリプトや CI 向けに `grok -p` でヘッドレスに)動き、デスクトップアプリ **Agents Window** としても使える。独自のコンテキストを持つサブエージェントを起動し、バックグラウンドタスクを実行し、上位プランでは Cloud Agents を提供する。別立てのコーディングモデルを選ぶ必要はない:xAI はコードにはフラッグシップの Grok 4.7 を推奨しており、Grok Build は他社のフロンティアモデルも実行できる。<VerifyNote lastVerified="2026-12-06" source="https://docs.grok.com/build/overview">xAI は Grok Build を、ターミナル UI(`grok` コマンド、ヘッドレスモード対応)とデスクトップの Agents Window として文書化しており、The X Subscription の一部として販売している。プラン階層、含まれるモデル、機能は素早く動くため、具体的な内容は時期依存として扱い、確認すること。</VerifyNote>

概念は Claude Code からほぼ一対一で移る:

| Claude Code の考え方 | Grok Build の対応物 | 備考 |
| --- | --- | --- |
| ターミナルからのエージェント型編集 | 同じ — CLI コーディングエージェント | 中核ループ(読む → 計画 → 編集 → 実行)はこのカテゴリ全体で共有される形 |
| サブエージェント / 並列作業 | サブエージェント(独自のコンテキストを持つ子セッション) | どちらも大きな作業を助手に分割する。オーケストレーションの詳細は異なる |
| バックグラウンド実行とクラウド実行 | バックグラウンドタスク、さらに上位プランの Cloud Agents | 大きめの実装を引き渡し、あなた抜きで走らせる |

色あせない要点:**エージェント型コーディング CLI を駆動するスキルは持ち運び可能だ。** 明確なタスクを書くこと、コンテキストを引き締めること、差分をレビューすること、チェックポイントで舵取りすることは、エージェントが Claude Code でも Codex でも Grok Build でも同じ規律だ。メンタルモデルは [What Is Claude Code?](/docs/claude-code/what-is-claude-code) を、より広い分野は [Local Coding Agents](/docs/models/local-coding-agents) を参照。

## 実際に調整が必要なこと

あなたの Claude のノウハウのほとんどは移る。本当に異なるものの短いリストはこれだ:

- **API の方言(あなたに有利)。** Grok は Anthropic Messages ではなく OpenAI 互換を話す。Claude の API から来たなら、OpenAI のリクエスト/レスポンス形式に切り替える — そして OpenAI 互換エンドポイント向けにすでに作られたものを簡単に再利用できる。
- **デフォルトでリアルタイム。** 時事のグラウンディングは Grok ではより組み込み寄りだ。手を伸ばすタイミングを調整し — そして出典の検証を続けること。
- **性格と境界。** Grok の声とコンテンツの境界は Claude とは異なる調整だ。Claude のスタイルに合わせたシステムプロンプトが同じトーンや同じ拒否を生むと決めつけてはいけない。
- **移ろいやすい具体値。** モデル名、バリアント、コンテキスト上限、価格は素早く動く(Grok は 2026 年に複数のリリースを出した)。出典で確認する習慣をつけること — Claude についてもそうすべきなのと同じだ。

## Grok が輝きやすい場面

どちらも有能な汎用アシスタントで、あるタスクでの差はしばしば小さく変動する — だからこれを法則ではなく*傾向*として扱い、[自分のデータでの評価](/docs/models/choosing-a-model)に決めさせよう:

- **ライブと時事の作業。**「今何が起きているか」、話題のトピック、社会の空気感を問う質問は、Grok のネイティブなリアルタイム X/ウェブ検索の得意分野だ。
- **ドロップインの OpenAI 移行。** すでに OpenAI 互換のコードがあるなら、それを xAI に向けるのはこの分野で最も摩擦の少ない乗り換えの一つだ。
- **ターミナル優先のコーディングの引き渡し。** Claude Code / Codex のワークフローが好きなら、Grok Build は自分のタスクで A/B する自然な第三の選択肢だ。

ほとんどの場合の正直な答え:**あなた(またはチーム)がすでにセットアップされているほう、そして重要なタスクの評価で勝つほう。** スキルは持ち運び可能で、セットアップコストこそが本当の乗り換えコストだ。プロバイダー中立の選び方については、[Choosing a Model](/docs/models/choosing-a-model) と [What AI Costs Across Providers](/docs/models/what-ai-costs-across-providers) を参照。

<Flashcards title="Grok から Claude への語彙" cards={[
  {front: "Grok アプリ(grok.com / X 内)", back: "xAI の消費者/アシスタント向け窓口。X と密結合。≈ Claude.ai。"},
  {front: "xAI API(api.x.ai/v1)", back: "OpenAI 互換のエンドポイント。OpenAI 互換コードはベース URL + キーを変えて移行。Claude の Messages API とは形式が異なる。"},
  {front: "リアルタイム X + ウェブ検索", back: "Grok に組み込まれた、X/ウェブデータでのライブなグラウンディング。Claude との最大の本質的差 — 鮮度では手を伸ばすが、出典は依然として検証する。"},
  {front: "Grok Build", back: "xAI のコーディングエージェント:`grok` ターミナル UI とデスクトップアプリで、サブエージェントとバックグラウンドタスクを備える。≈ Claude Code / OpenAI Codex CLI。"},
  {front: "Grok のモデル(例:Grok 4.7、reasoning / non-reasoning バリアント)", back: "Grok 版のモデルピッカー。≈ Opus/Sonnet/Haiku — 能力、速度、コストで選ぶ。"},
  {front: "関数呼び出し", back: "Grok のツール使用、OpenAI 互換 JSON で。Claude のツール使用と同じ 宣言→呼び出し→実行→返却 のループ — しかもここでは JSON がより直接的に移る。"},
]} />

<Quiz title="理解度チェック" questions={[
  {q: "すでに OpenAI 互換クライアントに対して書かれたサービスがあり、Grok を試したい。色あせない、最も摩擦の少ない一手は?", options: ["まずすべてを Claude の Messages API 形式に書き換える", "ベース URL を https://api.x.ai/v1 に変え、xAI キーを差し込み、最新の Grok モデル ID を設定する", "できない — xAI は完全に独自の API 方言を持つ"], answer: 1, explain: "xAI の API はベース URL https://api.x.ai/v1 の OpenAI 互換なので、OpenAI 形式の統合はふつうベース URL・キー・モデル ID を変えるだけで移行できる。(それでも評価は再実行を — 同じワイヤ形式でも別モデルだ。)"},
  {q: "タスクが『今日の発表について X で人々が何と言っているかをまとめる』だ。なぜ Grok が自然な選択になりうるのか — そしてどの規律が依然として当てはまるか?", options: ["Grok は常に Claude より正確なので、確認は不要", "Grok のネイティブなリアルタイム X/ウェブ検索はライブ/時事の質問に適するが、それでも出典を検証し、バズった投稿を主張として扱うべき", "ウェブにアクセスできるのは Claude だけなので、これはひっかけ問題"], answer: 1, explain: "リアルタイムの X/ウェブグラウンディングは鮮度における Grok の構造的な強みだ。しかしライブ ≠ 権威 — あなたの Claude 作業と同じ出典確認とハルシネーションの規律が依然として当てはまる。"},
  {q: "Claude Code のワークフローが大好きだ。Grok Build を正しく捉える見方は?", options: ["一から学び直さねばならない、まったく別のパラダイム", "同じエージェント型コーディング CLI のカテゴリ — 駆動スキルは移り、オーケストレーションの詳細とモデルだけが異なる", "ターミナルワークフローのない GUI 専用ツール"], answer: 1, explain: "Grok Build は xAI のコーディングエージェント(サブエージェントとバックグラウンドタスクを備えたターミナル UI と、デスクトップアプリ)で、Claude Code / Codex のカテゴリに真っ直ぐ属する。それを駆動する規律 — 明確なタスク、引き締めたコンテキスト、差分レビュー — はそのまま移る。"},
]} />

<Callout type="takeaways" items={[
  "新しい概念はほとんどない:Grok アプリ ≈ Claude.ai、Grok のバリアント ≈ Opus/Sonnet/Haiku、Grok Build ≈ Claude Code、関数呼び出し ≈ ツール使用。",
  "API が際立った違い — OpenAI 互換(ベース URL api.x.ai/v1)なので、OpenAI 形式のコードはベース URL + キーの差し替えで移行でき、Claude 独自の Messages API とは異なる。",
  "リアルタイム X/ウェブ検索は Grok ではより組み込み寄り — 鮮度と時事では手を伸ばすが、Claude の出典確認の規律は保つこと。",
  "Grok Build は Claude Code / Codex のレーンにあるターミナルコーディングエージェント。エージェント型 CLI を駆動するスキルは持ち運び可能だ。",
  "名前、バリアント、コンテキスト上限、価格は xAI で素早く古びる — Claude と同じく、具体値は xAI のドキュメントで確認すること。",
]} />

## 出典とさらに読む

- [Models | xAI Docs](https://docs.grok.com/developers/models) — Grok のモデル、コンテキストウィンドウ、価格の、正典であり最新のリスト。
- [Quickstart | xAI Docs](https://docs.grok.com/developers/quickstart) — OpenAI 互換のベース URL と初回呼び出しのセットアップ。
- [Structured Outputs | xAI Docs](https://docs.grok.com/developers/model-capabilities/text/structured-outputs) — スキーマ強制の出力サポート。
- [Tools Overview | xAI Docs](https://docs.grok.com/developers/tools/overview) — 関数呼び出しとネイティブツール(ウェブ/X 検索、コード)。
- [Grok 4 | xAI](https://spacexsi.com/news/grok-4) — フラッグシップモデル、ネイティブなツール使用、リアルタイム検索についての xAI 自身の説明。
- [API: Frontier Models | xAI](https://x.ai/api) — 開発者向け製品の概要と位置づけ。

## 次へ

- プロバイダー中立の選び方 → [Choosing a Model](/docs/models/choosing-a-model)
- 他の大手アシスタントからも来ている? → [ChatGPT for Claude Users](/docs/models/chatgpt-for-claude-users) · [Gemini for Claude Users](/docs/models/gemini-for-claude-users)
- なぜリアルタイム ≠ 真実か → [Freshness & Half-Life](/docs/frontiers/freshness-half-life) · [Hallucinations](/docs/foundations/hallucinations)
- ツールをまたぐターミナルコーディング → [What Is Claude Code?](/docs/claude-code/what-is-claude-code) · [Local Coding Agents](/docs/models/local-coding-agents)
- どこでも通用する習慣 → [Prompting Basics](/docs/prompting/basics) · [Tool Use](/docs/api/tool-use)

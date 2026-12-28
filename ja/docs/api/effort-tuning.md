# effort のチューニング：5 段階、モデル別デフォルト、キャッシュの罠

> Source: https://derob98.github.io/ailmanac/ja/docs/api/effort-tuning · AILmanac (CC BY 4.0) · last verified 2026-12-27

2026 年 7 月の effort パラメータには low・medium・high・xhigh・max の 5 段階があり、トップレベルではなく output_config の中に置きます。思考だけでなくツール呼び出しにも影響し、会話の途中で変更するとプロンプトキャッシュが無効になり、推奨される出発点もモデルごとに異なります。実践的なチューニングガイドです。

<LevelBadge level="intermediate" />

**2026 年 7 月 22 日**、Anthropic は `effort` を Claude Managed Agents のモデル設定に組み込みました。Messages API がひそかに 5 段階へ拡張してきた制御が、これで一周したことになります。2026 年初めのブログ記事から `messages.create` のトップレベルに `effort="high"` をコピーしているなら、リクエストは有効に見えても、Claude が意図したフィールドを尊重していない可能性があります。パラメータは現在 `output_config` の中にあり、API が適用するのはモデルカードに記載されたレベルだけです。

これは実践的なチューニングガイドです。`effort` がリクエストのどこに入るのか、5 つのレベルが実際に何をするのか（思考の深さだけでなくツール呼び出し回数が変わります）、意外なモデル別デフォルト、そして支出をひそかに膨らませる唯一の落とし穴、つまり会話の途中で effort を変えるとプロンプトキャッシュが無効になる点を扱います。

<Callout type="objectives" items={[
  "effort フィールドを正しい場所に置く — Messages API では output_config の中、Managed Agents では model オブジェクトの中、Claude Code では /effort または CLAUDE_CODE_EFFORT_LEVEL",
  "モデルごとに出発点を選ぶ — high はほとんどのモデルでの API デフォルトだが Opus 5.6、Opus 5.5、Sonnet 5.6、Haiku 5.5 は medium がデフォルトで、推奨される開始 effort もさらに異なる（Sonnet 5.5 はエージェント的コーディングで medium、Sonnet 4.6 は medium、Opus 4.7/4.8 は xhigh、Fable 5.1 は high）",
  "effort はテキスト、ツール呼び出し、（有効な場合の）思考を含むすべてのトークンに影響することを理解する — effort を下げると冗長さだけでなくツール呼び出し回数も減る",
  "キャッシュの罠を避ける — 1 つの会話内で effort を変えるとプロンプトキャッシュが無効になり、請求額がひそかに 2 倍になりうる",
  "Claude Code の effort まわりの機能を知る — /effort、ultrathink（1 ターンのみ）、ultracode（xhigh + マルチエージェントの常時許可）、環境変数 CLAUDE_CODE_EFFORT_LEVEL による上書き",
]} />

<VerifyNote lastVerified="2026-12-27" source="https://platform.claude.com/docs/en/build-with-claude/effort">
Anthropic 公式の effort ドキュメントで検証済みです。モデル別デフォルト、`xhigh`/`max` が使えるモデルの一覧、メッセージ単位 effort のベータ状況と対応モデルはリリースごとに変わります。本番で挙動を固定する前に、必ず原典を再確認してください。
</VerifyNote>

## 5 つのレベル（そして「ultracode」の位置づけ）

2026 年 7 月 22 日時点の effort スケールで、API が受け付ける値は **5 つ** です。

| レベル | 何をするか | 使いどころ |
|---|---|---|
| `low` | 最も効率的。能力は多少下がるが、トークンを大幅に節約。ツール呼び出しが少なく、確認は簡潔で、前置きなし。 | 単純な分類、大量処理、チャット、レイテンシに敏感な UX、範囲の限られた作業をするサブエージェント |
| `medium` | バランス型。high に比べてトークンを適度に節約。 | 速度・コスト・品質のバランスが必要なエージェント的タスク。high からコストを意識して一段下げたいとき |
| `high` | 高い能力。**パラメータを省略した場合と同じ — ただし Opus 5.6、Opus 5.5、Sonnet 5.6、Haiku 5.5 を除くすべてのモデルで。この 2 つのデフォルトは `medium`。** | 複雑な推論、難しいコーディング、速度より品質が重要なエージェント的タスク |
| `xhigh` | 長期的な作業向けの拡張された能力。high よりトークン使用量が大幅に増える見込み。 | 長時間（30 分以上）のエージェント的・コーディング作業、数百万トークン規模の予算、複数ファイルにわたる深いリファクタリング |
| `max` | 絶対的な最大能力で、トークン支出に制約なし。 | 本当にフロンティアな問題のみ。構造化出力タスクでは考えすぎることがある。 |

`max` も `xhigh` も全モデル共通ではありません。出荷前にモデルごとにレベルを確認してください。`xhigh` は **Claude 4.7 以降のすべてのモデル**（Fable 5.2、Mythos 5.2、Fable 5.1、Mythos 5.1、Fable 5、Mythos 5、Opus 5.6、Opus 5.5、Opus 5、Opus 4.8、Opus 4.7、Sonnet 5.6、Sonnet 5.5、Sonnet 5、Haiku 5.5）で使えます。`max` はそれらに加えて **Mythos Preview、Opus 4.6、Sonnet 4.6** でも使えます。Opus 4.5 は effort に対応していますが、上位 2 レベルはどちらも使えません。Anthropic の言葉では、"Not every model that supports `max` supports `xhigh`."

<Callout type="tip" items={[
  "effort をモデル自身のデフォルトに設定すると、パラメータを省略した場合とまったく同じ挙動になります — ほとんどのモデルでは 'high'、Opus 5.6、Opus 5.5、Sonnet 5.6、Haiku 5.5 では 'medium' です。キャッシュ済みの会話では「念のため明示する」目的で設定しないでください。一部のリクエストでフィールドを書き、他では書かないとキャッシュが無効になります。",
  "'ultracode' は 6 番目のレベルではありません。xhigh に加えて、会話途中のシステムメッセージで与えられる、Claude Code がマルチエージェントワークフローを起動する常時許可です。API が受け付けるのは 5 つの値です。",
]} />

## 多くのブログ記事が間違えるフィールド構造

2026 年初めの effort パラメータの解説では、トップレベルのフィールドが示されています。

```python
# WRONG on current models — silently ignored or 400
client.messages.create(
    model="claude-opus-4-8",
    effort="medium",
    ...
)
```

現在の API では `effort` は `output_config` オブジェクトの中に置き、`messages`/`model` と同じ階層で渡します。

<PromptCard title="effort の正しい配置 — Messages API">
{`import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=4096,
    output_config={"effort": "medium"},
    messages=[{
        "role": "user",
        "content": "Analyse the trade-offs between microservices and monoliths."
    }],
)

print(response.content[0].text)`}
</PromptCard>

Claude Managed Agents（2026 年 7 月 22 日の変更）では、`effort` はエージェント作成時に `model` オブジェクトの中へ入れます。設定するのはセッションではなく、エージェントのバージョンです。

<PromptCard title="effort の正しい配置 — Managed Agents (POST /v1/agents)">
{`# Effort travels with the versioned agent config,
# not the per-run session. Every session pinned to
# this agent version runs at xhigh.

POST https://api.anthropic.com/v1/agents
{
  "name": "code-reviewer",
  "model": {
    "id": "claude-opus-4-8",
    "effort": "xhigh"
  },
  "system_prompt": "You review pull requests for security issues.",
  "tools": [...],
  "mcp_servers": [...]
}`}
</PromptCard>

## effort は思考の制御ではない

これが 2 つ目の大きな誤解です。effort は、思考が有効かどうかに**関係なく**働き、思考ではない部分のレスポンスで Claude が使うトークンを変えます。

- **ツール呼び出し。** effort が低いほど呼び出しが減ります。Claude は複数の操作を 1 回の呼び出しにまとめ、任意の探索を省き、前置きなしで行動に移ります。
- **テキストの長さ。** effort が低いほど出力が簡潔になります。ツール呼び出しの後は詳細な要約ではなく短い確認だけになり、コードコメントも減ります。
- **思考の深さ**（思考が有効な場合）。effort が低いほど、簡単なプロンプトでは思考を完全に省き、本当に難しいものでは思考するものの量が減ります。

最後の点が重要です。`low` effort でも、証明問題では課題がそれを要求するため Claude は思考します。effort は厳密なトークン予算ではなく*行動のシグナル*です。ハードな上限を期待しないでください。

`thinking` パラメータと `effort` パラメータは別の問いに答えます。`thinking` は Claude が思考ブロックを生成するかどうかを決めます。`effort` は、アダプティブ思考が有効なときに Claude がどのくらいの頻度で、どのくらい深く思考するかを含め、レスポンス全体にどれだけの労力をかけるかを決めます。`effort="adaptive"` を渡すのはよくある間違いです。`adaptive` は*思考モード*であり、effort のレベルではありません。

<Callout type="tip">
<strong>Opus 4.5</strong> — effort に対応する唯一の拡張思考専用モデル — では、effort <em>と</em> `budget_tokens` を併せて設定します。タスクに合った effort レベルを選び、次に推論の深さに合わせて思考トークン予算を決めます。それ以外の effort 対応モデルはすべてアダプティブ思考を使い、`budget_tokens` を受け付けません。
</Callout>

## チームを驚かせるモデル別の出発点

API のデフォルトは、effort に対応するほとんどのモデルで `high` です — **ただしすべてではありません。Opus 5.6、Opus 5.5、Sonnet 5.6、Haiku 5.5 のデフォルトは `medium` です。** さらに、Anthropic の*推奨開始 effort* はモデルごとに異なり、このズレがコストの過不足を生む原因になります。

<Steps items={[
  {title: "Opus 5.6 — デフォルトの medium から始める", body: "Opus 5.6 は 5 つのレベルすべてに対応し、Opus 5.5 と同じく medium がデフォルトです。ただし同じレベルでも Opus 5.5 と同じ量の思考にはならないため、effort を明示的に指定して再テストしてください。アダプティブ思考は常にオンなので、effort が主な制御手段です。思考も max_tokens に含まれます。エージェント的なコーディングでは 128,000（上限）に、xhigh や max でのそれ以外の作業では 64,000 から始め、ストリーミングを使ってください。"},
  {title: "Sonnet 5.6 — medium が新しいデフォルト", body: "Sonnet 5.6 のデフォルトは medium で、Sonnet 5.5 およびそれ以前の effort 対応 Sonnet より 1 段階低く、各レベルは Sonnet 5.5 に対して再調整されています。medium から始めてください。low ではトークンは減りますが、自分の作業の確認は減ります。medium で足りなければ、max の前に high と xhigh を試してください（max は成果に見合わず大量のトークンを使うことがあります）。思考はオフにできません。thinking の type が 'disabled' や 'between_tools' だとどのレベルでも 400 が返ります。フィールドを省略し、low から始めてください。"},
  {title: "Opus 5.5 — デフォルトは high ではなく medium", body: "Opus 5.5 は medium をデフォルトにした最初の Opus です。そのため effort を省略したリクエストは、Opus 5 で同じコードを動かしたときより一段「低い」レベルで動きます。移行後に品質が落ちたなら、まずここを確認してください。アダプティブ思考は常にオンで無効にできず（thinking: {type: 'disabled'} はどのレベルでも 400 を返す）、そのため推論量とリクエストのコストを左右できるのは effort だけです。設定を引き継がず、effort を改めて掃引してください。同じレベルでも、Opus 5 よりターンあたりの思考量が多くなります。"},
  {title: "Haiku 5.5 — こちらも medium がデフォルト、節約レベルは low", body: "同じく medium がデフォルトのモデルで、effort に対応した最初の Haiku です。エージェント的コーディングを含むほとんどの作業は medium から始めます。最も安く速い low は、チャット、短いツールタスク、単純な大量リクエストに使いますが、トレードオフがあります。長いエージェントプロンプトでは、low だと検索を飛ばしたり、早く止まったり、確認を省いたりしやすくなります。知識労働、より長いエージェントタスク、厳密な指示遵守では high に上げます。確定する前に、xhigh/max のコストと速度を Sonnet 5.5 と比較してください。"},
  {title: "Fable 5.1 と Sonnet 5.5 — デフォルトは引き続き high", body: "どちらも high がデフォルトで、5 つのレベルすべてに対応します。Fable 5.1 では high から始め、能力への要求が最も高いエージェント的・コーディング作業では xhigh/max に上げ、評価で品質が保たれると確認できたら medium/low に下げます。Sonnet 5.5 のレベルは Sonnet 5 に対して再較正されています — 同じレベルでも得られる思考量はもう同じではないので、掃引し直してください。Sonnet 5.5 のエージェント的コーディングでは、仕様がはっきりしたタスクは medium から始め、難しいものは high に上げます。エージェント的コーディングでは max_tokens をモデルの上限である 128,000 に設定し、ストリーミングしてください。"},
  {title: "Sonnet 5 — high（デフォルト）から始める", body: "Sonnet 5 は API でも Claude Code でも high がデフォルトで、推奨も同じです。xhigh に上げるのは最も難しいコーディングとエージェント的タスクだけにします。コスト削減として medium に下げることもできます — Sonnet 5 の medium は Sonnet 4.6 の high に匹敵します。チャットやコーディング以外のレイテンシに敏感な用途には low を使います。"},
  {title: "Sonnet 4.6 — medium から始め、デフォルトを上書きする", body: "Sonnet 4.6 のデフォルトは high ですが、Anthropic 自身のガイダンスは、エージェント的コーディングを含むほとんどのアプリケーションで medium をバランスの取れたデフォルトとして推奨しています。effort='medium' を明示的に設定してください。そうしないと high を引き継ぎ、求めていないレイテンシの代償を払うことになります。"},
  {title: "Opus 4.7 と 4.8 — コーディングは xhigh、それ以外は high から始める", body: "デフォルトは high ですが、コーディングとエージェント的な作業での推奨は xhigh です。知能が重要なワークロードでは high を最低ラインにします。評価で品質が保たれると確認できた場合にのみ medium に下げます。max は本当にフロンティアな問題のために取っておきます — ほとんどのワークロードでは、max は小さな品質向上のために大きなコストを加え、構造化出力タスクでは考えすぎることがあります。"},
  {title: "Opus 4.7 は low/medium をより厳密に守る — 深さが必要ならプロンプトで求める", body: "Opus 4.7（と 4.8）は、Opus 4.6 より low/medium で作業範囲をより狭く絞ります。low で複雑なプロンプトに対して浅い推論が見られたら、プロンプトで回避するのではなく effort を上げてください。レイテンシの都合で low に留まる必要があるなら、'This task involves multistep reasoning. Think carefully before responding.' のような的を絞った一文を加えます。"},
  {title: "Fable 5 と Mythos 5 — 主な制御は high", body: "Fable 5 では、effort が知能・レイテンシ・コストの主要な調整手段です。high（デフォルト）から始め、能力への要求が最も高い作業には xhigh を使い、日常的なタスクには medium か low に下げます — Fable 5 の低いレベルでも、以前のモデルの xhigh を上回ります。max_tokens は思考とレスポンステキストの合計を制限するため、high/xhigh では大きな値に設定してください。"},
  {title: "xhigh または max の Opus 4.7/4.8 — max_tokens を 64k 以上に上げる", body: "どちらのモデルも、xhigh/max ではサブエージェントとツール呼び出しにまたがって大量に消費することがあります。Anthropic は max_tokens を 64k から始めて調整することを推奨しています。4096 のままにすると、有望な出だしの後に stop_reason='max_tokens' で切り詰められたレスポンスになります。"},
]} />

## キャッシュの罠 — 請求額をひそかに倍にする

プロンプトキャッシュでは、キャッシュ読み取りが標準の入力価格の何分の一かで済みます（ほとんどのモデルで 10 分の 1、最新モデルではさらに安い — [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) を参照）。同じ会話内でリクエスト間に**トップレベル**の `output_config.effort` を変えると、モデルを切り替えたときと同様に**キャッシュが無効になります**。トップレベルの effort はレンダリングされるプロンプトの形を決めるため、値が変われば一致するキャッシュ済みプレフィックスはなくなります。長いコンテキストでは、以後のすべてのフォローアップターンで履歴全体を定価で読み直すことになります。

### 抜け道：メッセージ単位の effort（ベータ）

最新のモデルでは、キャッシュを失わずに effort を変更できます。`content` が空で、`output_config.effort` に新しいレベルを持つ `role: "system"` のメッセージを追加すれば、それより前の部分はバイト単位で同一のままなので、キャッシュ済みプレフィックスは引き続き一致します。

<PromptCard title="キャッシュミスなしで会話の途中で effort を変更する">
{`# Beta header required:
#   anthropic-beta: mid-conversation-output-config-2026-07-01

{
  "model": "claude-fable-5-1",
  "max_tokens": 4096,
  "output_config": {"effort": "high"},
  "messages": [
    {"role": "user", "content": "Plan a migration from SQLite to PostgreSQL."},
    {"role": "assistant", "content": "1. Export... 2. Create schema... 3. Import."},
    {"role": "system", "content": [], "output_config": {"effort": "low"}},
    {"role": "user", "content": "Summarize the plan in one sentence."}
  ]
}`}
</PromptCard>

2026 年 12 月 27 日時点の対応状況：Claude API と Google Cloud では **Fable 5.2、Mythos 5.2、Fable 5.1、Mythos 5.1、Opus 5.6、Opus 5.5、Opus 5、Sonnet 5.6、Sonnet 5.5、Haiku 5.5** で動作します。その他のプラットフォームはそれぞれ対応範囲が小さく、内容も異なります（たとえば Amazon Bedrock の Messages API が挙げるのは **Fable 5.1、Mythos 5.1、Opus 5.5** のみ）。頼る前に[プラットフォーム別の表](https://platform.claude.com/docs/en/build-with-claude/effort-per-message#feature-availability)を確認してください。ベータヘッダー `mid-conversation-output-config-2026-07-01` が必要で、これがないとメッセージ単位の `output_config` は `400 messages.N.output_config: Extra inputs are not permitted` を返します。ヘッダーがあっても非対応のモデル（Fable 5 を含む）では `400 output_config.effort requires a model that supports per-turn effort; this model does not` になります。

思考がオフの場合にターンごとの effort 変更を拒否するモデルが 3 つあります。**`thinking: {"type": "between_tools"}` の Sonnet 5.5**、そして **`thinking: {"type": "disabled"}` の Opus 5 と Haiku 5.5** は、メッセージ単位のレベルが現在有効なものと異なると 400 を返します。これらで effort を変えるにはアダプティブ思考を使ってください。

それ以外では従来のルールが引き続き適用されます — レベルを選んで保ち続けてください。

<Callout type="tip" items={[
  "メッセージ単位の effort がないモデルでは、キャッシュ済みの会話の「中」ではなく、ワークロードの「間」で effort を変えます。会話の開始時にレベルを決め、/clear するまで一定に保ちます。",
  "両方が使える場合でも、トップレベルの変更よりメッセージ単位の effort を優先してください。Fable 5.1 では、トップレベルを切り替えるとモデルの誘導も不安定になります。以前の返信が古いレベルで書かれており、それらと一貫した状態を保とうとするためです。",
  "Claude Code では、セッション途中の /effort はモデルの切り替えに相当します — 次のターンで大きなキャッシュミスが起きると考えてください。",
  "1 ターンだけ深さを上げたい場合は、/effort xhigh ではなく Claude Code の 'ultrathink'（1 ターンだけ推論を深める）を使います。セッションの設定を変えずに済みます。",
  "セッションの残りで上げる必要があるなら、早めに行ってください。ターン 3 での切り替えは安上がりですが、ターン 30 では 30 ターン分のコンテキストを定価で読み直すことになります。",
]} />

その帰結として、キャッシュ済みリクエストの一部で `effort="high"` を明示し、他では省略した場合も、同じようにキャッシュが無効になります。両者は*挙動としては*同等でも*テキストとしては*異なるためです。1 つの規約（常に設定する、または常に省略する）を選んで守ってください。

## Claude Code — CLI での使い方

Claude Code は effort を、対話コマンド、起動フラグ、環境変数として提供します（優先度は逆順で、環境変数が最優先）。

```bash
# In-session (interactive slider, or direct)
/effort
/effort xhigh
/effort auto           # reset to model default

# At launch
claude --effort low

# Environment (overrides everything else)
CLAUDE_CODE_EFFORT_LEVEL=high claude
```

effort のレベルではないものの、近い振る舞いをするため知っておく価値のあるコマンドが 2 つあります。

- **`ultrathink`** — セッションの effort を変えずに、1 ターンだけ推論を深める後押しです。後続のすべてのターンでキャッシュを無効にせずに、次のターンだけもっと深く考えさせたいときに使います。
- **`ultracode`** — セッション全体を `xhigh` に設定し、**さらに** Claude Code にマルチエージェントワークフローを起動する常時許可を与えます（会話途中のシステムメッセージ経由）。API に `ultracode` という値はなく、`xhigh` とオーケストレーション許可を組み合わせた CLI の便宜機能です。

覚えておくべき永続化のルール：`low`、`medium`、`high`、`xhigh` は一度設定すれば Claude Code のセッションをまたいで保持されます。`max` は現在のセッションのみ有効で、次回は再適用が必要です。

## チューニングの実演 — 1 つのプロンプトを 3 つの effort で

感覚を掴むため、*同じ*プロンプトを 3 つのレベルで実行し、出力の形を比べてみましょう。

<PromptCard title="チューニング較正用プロンプト（low、high、xhigh で実行）">
{`Task: Review this pull request for security issues.

<pr_diff>
[paste a real diff — 300+ lines, multi-file, at least one auth-touching change]
</pr_diff>

Report: severity-tagged findings + a one-line fix per finding.
Do not restate what the diff does.`}
</PromptCard>

おおよそ次のようになります。

- **low** — 明らかな重大度の高い問題（SQL 文字列連結、ヘッダー内の未検証のユーザー入力）は見つけます。微妙なロジックのバグは見逃します。ツールがあれば 1〜2 回の呼び出し。出力は短く、高速です。
- **high** — 完全な分析。微妙なものを含むほとんどの脆弱性を見つけます。関連ファイルを読むための的を絞ったツール呼び出しが複数回。構造化された所見。多くのチームがここで止まります。
- **xhigh** — 網羅的。新しい攻撃手法や多層防御まで検討します。low/high が触れなかった隣接ファイルも読みます。ツール呼び出しがはるかに多く、トークン使用量も大幅に増えます。

評価で `high` と `xhigh` がコードベースに対して同じ所見を出すなら、`high` で出荷してください。xhigh の価値が出るのは、タスクが繰り返しのツール呼び出しと詳細な探索の恩恵を受けるときであり、まさに Anthropic が推奨する場面です。

## Sonnet 5 は較正をずらした — レベルをそのまま移植しない

Sonnet 4.6 を `high` で動かしていて Sonnet 5 に移行した場合、同じレベルのままだと Sonnet 5 は Sonnet 4.6 が `max` で使っていた量に近い量を消費します。Sonnet 5 の effort スケールは*ずれて*います。Anthropic 自身のガイダンスは **Sonnet 5 medium ≈ Sonnet 4.6 high** です。effort を調整せずにトラフィックを再生したなら、リクエスト単価の大きな差を確認する価値があります。移行の詳細は [Sonnet 5 フィールドガイド](/docs/models/sonnet-5-field-guide) を参照してください。

## 定着させる

<Flashcards cards={[
  {front: "Messages API で effort フィールドはどこに置く？", back: "messages.create のトップレベルにある output_config オブジェクトの中 — output_config: {effort: 'medium'}。トップレベルの effort 引数ではありません。"},
  {front: "effort の 5 つのレベルは？", back: "low、medium、high、xhigh、max。high はほとんどのモデルのデフォルトですが、Opus 5.6、Opus 5.5、Sonnet 5.6、Haiku 5.5 のデフォルトは medium です。"},
  {front: "high ではなく medium がデフォルトのモデルは？", back: "Opus 5.6、Opus 5.5、Sonnet 5.6、Haiku 5.5。Opus 5 から Opus 5.5 や 5.6 へ、あるいは Sonnet 5.5 から Sonnet 5.6 へ移したコードは、effort を明示しない限り 1 段階低いレベルで動きます。"},
  {front: "effort は思考以外にも影響する？", back: "はい — レスポンスのすべてのトークンに影響します：テキスト、ツール呼び出し（effort が低いほど呼び出しが減る）、有効な場合の思考。"},
  {front: "会話の途中で effort を変えるとどうなる？", back: "トップレベルの変更は、モデルを切り替えるのと同じくプロンプトキャッシュを無効にします。メッセージ単位の形式（content が空で新しい output_config.effort を持つ role:'system' メッセージを、ベータヘッダー mid-conversation-output-config-2026-07-01 付きで送る）なら、対応モデルでキャッシュが保たれます。Claude API では Fable 5.2、Mythos 5.2、Fable 5.1、Mythos 5.1、Opus 5.6、Opus 5.5、Opus 5、Sonnet 5.6、Sonnet 5.5、Haiku 5.5 です。"},
  {front: "'ultracode' は 6 番目の effort レベル？", back: "いいえ。Ultracode は xhigh を設定し、同時にマルチエージェントのオーケストレーションを常時許可する Claude Code CLI の便宜機能です。API が受け付けるのは文書化された 5 つのレベルだけです。"},
  {front: "コーディングタスクでの Opus 4.7/4.8 の推奨 effort は？", back: "xhigh — そして max_tokens を 64k 以上に上げ、サブエージェントをまたいで推論しツールを呼ぶ余地をモデルに与えます。"},
  {front: "Sonnet 5 の effort スケールは Sonnet 4.6 とどう違う？", back: "ずれています。Sonnet 5 の medium は Sonnet 4.6 の high とほぼ同等です。移行時に effort レベルを 1 対 1 でそのまま移さないでください。"},
  {front: "Claude Managed Agents で effort はどこに置く？", back: "エージェント作成時（POST /v1/agents）のバージョン管理されたエージェント設定の model オブジェクトの中 — セッション単位ではありません。2026 年 7 月 22 日に提供開始。"},
]} />

<Quiz title="理解度チェック" questions={[
  {q: "Messages API の effort の値として有効でないものはどれ？", options: ["low", "medium", "adaptive", "xhigh"], answer: 2, explain: "'adaptive' は思考モードであり、effort のレベルではありません。有効な 5 つの値は low、medium、high、xhigh、max です。"},
  {q: "キャッシュ済みの 20 ターンの会話で、ターン 21 にトップレベルの effort を high から xhigh に切り替えました。何が起こる？", options: ["何も起きない — effort はキャッシュに触れない実行時のヒントである", "Claude がより多く思考するため、次のリクエストが少し高くなる", "次のリクエストでキャッシュが無効になり、以前の 20 ターンすべてを入力の定価で読み直す", "会話の途中で effort は変更できないため API が 400 を返す"], answer: 2, explain: "トップレベルの effort はレンダリングされるプロンプトの形を決めるため、変更するとモデルを切り替えたときのようにプロンプトキャッシュが無効になります。長い履歴では、次のターンの入力コストが 10 倍になりうります。メッセージ単位の形式（ベータ mid-conversation-output-config-2026-07-01 付きの role:'system' メッセージ）なら、最新モデルでこれを避けられます。"},
  {q: "Opus 5.5 を使っていて、effort パラメータをまったく指定しません。どのレベルで動く？", options: ["high — すべてのモデルでの API デフォルト", "medium — Opus 5.5 は medium がデフォルトのモデルの 1 つ", "low — effort を省略すると支出が最小になる", "xhigh — Opus モデルはコーディングで xhigh がデフォルト"], answer: 1, explain: "Opus 5.6、Opus 5.5、Sonnet 5.6、Haiku 5.5 は medium がデフォルトで、effort に対応するそれ以外のモデルは high がデフォルトです。そのため Opus 5 から移したコードは、effort を明示しない限り以前より 1 段階低いレベルで動きます。"},
  {q: "Claude Code で、セッションの effort 設定には触れずに「次の」ターンだけもっと深く推論させたい。最善の方法は？", options: ["/effort max にして、ターンの後に /effort auto に戻す", "その 1 ターンだけ ultrathink を使う", "--effort xhigh で Claude Code を再起動する", "サブシェルで CLAUDE_CODE_EFFORT_LEVEL=max を設定する"], answer: 1, explain: "ultrathink はまさにこのためのものです。セッションの effort を変えずに 1 ターンだけ推論を深める後押しなので、後続のターンでキャッシュが無効になりません。"},
  {q: "Opus 4.8 で effort='xhigh' のとき、長い思考の後にレスポンスが stop_reason='max_tokens' で切り詰められ続けます。最も可能性の高い対処は？", options: ["effort を high に下げる", "max_tokens を 64k 以上に上げる", "思考をオフにする", "Opus 4.7 に切り替える"], answer: 1, explain: "max_tokens は思考とレスポンステキストの合計を制限します。xhigh では Anthropic は max_tokens を 64k から始めることを推奨しています。「答えだけ」を想定した上限では、内部推論が重いレスポンスが切り詰められます。"},
  {q: "Claude Managed Agents のエージェントを作成するとき（2026 年 7 月の更新）、effort はどこに置く？", options: ["POST /v1/sessions の各セッションに", "POST /v1/agents のトップレベルフィールドとして", "POST /v1/agents の model オブジェクトの中に", "会話途中のシステムメッセージの中に"], answer: 2, explain: "2026 年 7 月 22 日の更新で、エージェント作成時に model オブジェクトの中へ 'effort' を渡せるようになりました。セッションは固定されたエージェントバージョンの effort を継承します — 実行ごとに設定するものではありません。"},
  {q: "Sonnet 5 の 'medium' が Sonnet 4.6 の 'high' に最も近い挙動になるのは、どの変化のため？", options: ["Sonnet 5 のコンテキストウィンドウが小さいから", "2 つのモデルの間で effort スケールがずれたから", "Sonnet 5 は medium でツール使用を無効にするから", "Sonnet 5 で medium の名前が変わったから"], answer: 1, explain: "Anthropic 自身のガイダンス：Sonnet 5 medium ≈ Sonnet 4.6 high。移行時に effort レベルを 1 対 1 でそのまま移さないでください。"}
]} />

## 出典と参考資料

- [Anthropic — Effort (build-with-claude/effort)](https://platform.claude.com/docs/en/build-with-claude/effort) — 5 つのレベル、`output_config.effort`、モデル別推奨の権威ある資料
- [Anthropic — Thinking (build-with-claude/thinking)](https://platform.claude.com/docs/en/build-with-claude/thinking) — effort とアダプティブ思考の関係、どちらの制御を使うべきか
- [Anthropic Platform リリースノート — 2026 年 7 月 22 日の項目](https://platform.claude.com/docs/en/release-notes/overview) — Managed Agents の `effort` 提供と、同日に出荷された webhook・セッションシーディングの変更
- [Prompting Claude Sonnet 5 — effort と思考の深さの較正](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5) — Sonnet 5 の effort スケールのずれと、xhigh を使うべき場面
- [Anthropic — Task budgets](https://platform.claude.com/docs/en/build-with-claude/task-budgets) — エージェントループ全体に対する助言的なトークン予算。長時間の実行で effort を補完する
- [AILmanac — Extended Thinking & Effort](/docs/api/thinking-and-effort) — このページが前提とする入門的な枠組み
- [AILmanac — Claude Sonnet 5: フィールドガイド](/docs/models/sonnet-5-field-guide) — 移行と再較正の経緯
- [AILmanac — Prompt caching](/docs/api/prompt-caching) — 会話途中の effort 変更をこれほど高くつくものにするキャッシュの経済性


## 次へ

- [コード劣化：長期的なコーディングで高い effort が実際に何をもたらすか](/docs/frontiers/code-erosion-slopcodebench) — 仮定ではなく測定結果です。合格したチェックポイントあたりのコストでは、medium のどのキャンペーンも xhigh のどのキャンペーンにも勝ち、xhigh の Opus 5.5 はよりきれいなコードを書きましたが、通ったテストは少なくなりました
- [アドバイザーツール：Sonnet が作業し、Fable が考える](/docs/api/advisor-tool)

# プロバイダー間のツール呼び出し

> Source: https://derob98.github.io/ailmanac/ja/docs/models/tool-calling-across-providers · AILmanac (CC BY 4.0) · last verified 2026-11-11

主要なプロバイダーはどこも関数呼び出しに対応していますが、フィールド名が1つも一致しません。4つの方言を並べて比較し、あらゆる移植を壊す「arguments が文字列」バグ、相関IDがまったくない唯一のプロバイダー、そしてツールの強制がいま Claude の最新モデルでだけ失敗するパターンである理由を解説します。

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "同じツール定義を4つのワイヤー方言 — Anthropic、OpenAI Chat Completions、OpenAI Responses、Gemini — で読み、フィールド名を推測せずに相互に変換する",
  "最もよくある移植バグを避ける: arguments が、あるプロバイダーでは JSON 文字列、別のプロバイダーではパース済みのオブジェクトとして届く",
  "相関IDがまったくないプロバイダーはどれか、そしてどう対処するかを知る",
  "ツール呼び出しの強制が、Claude の最新モデル「以外」のあらゆる場所で移植可能な理由を理解する — 多くの人の想定とは逆である",
  "3つのスキーマ方言を見分ける: 素の JSON Schema、OpenAI の strict モードのサブセット、そして独自の拒否上限を持つ Gemini の OpenAPI サブセット",
  "ベンダーごとにエージェントのループを書き直すのではなく、実際に異なる5つの点を切り離すプロバイダーアダプタを設計する",
]} />

<VerifyNote lastVerified="2026-11-11" source="https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools">
このページのすべてのフィールド名と列挙値は、上記の日付にプロバイダー自身の最新のドキュメントから読み取ったものです。ワイヤー形式は動きます — Google は関数呼び出しのドキュメントを新しい API に移行し、従来の形式を「Legacy」と表示するようになりました — そのため出荷する前に各ベンダーを再確認してください: [Anthropic](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools) · [OpenAI](https://developers.openai.com/api/docs/guides/function-calling) · [Google](https://aistudio.google.com/docs/function-calling) · [Mistral](https://docs.mistral.ai/capabilities/function_calling) · [vLLM](https://docs.vllm.ai/en/latest/features/tool_calling/) · [Ollama](https://github.com/ollama/ollama/blob/main/docs/api.md).
</VerifyNote>

ツール呼び出しは、エージェント開発で最も移植しやすい発想であり、最も移植しにくい*コード*です。概念はどこでも同じです: JSON スキーマで関数を記述し、モデルが1つを要求して返答し、あなたがそれを実行して結果を返し、ループが続きます。4つのプロバイダー、1つの概念 — それなのに往復のなかで**共通するフィールド名は1つもありません**。

このページは変換レイヤーです。Anthropic の形を深く知りたいなら — 400を返す3つのメッセージ形式のルール、`strict: true`、サーバーツール — [ツール使用 / 関数呼び出し](/docs/api/tool-use)を参照してください。ここでは、乗り換えるときに何が変わるかだけを扱います。

## 同じツール、4つの方言

1つのツール `get_weather` を4通りに書いています。一致する行ではなく、異なる3つの行を読んでください。

| | Anthropic Messages | OpenAI Chat Completions | OpenAI Responses | Gemini(従来) |
|---|---|---|---|---|
| **ツールを置く場所** | `tools: [...]` | `tools: [...]` | `tools: [...]` | `tools: [{functionDeclarations: [...]}]` |
| **定義の形** | フラット: `name`、`description`、`input_schema` | ネスト: `{type: "function", function: {...}}` | フラット: `{type: "function", name, ...}` | フラット、`functionDeclarations` の内側 |
| **スキーマのキー** | `input_schema` | `parameters` | `parameters` | `parameters` |
| **モデルのリクエスト** | `tool_use` コンテンツブロック | メッセージ上の `tool_calls[]` | `function_call` アイテム | `functionCall` パート |
| **引数のフィールド** | `input` — **オブジェクト** | `function.arguments` — **文字列** | `arguments` — **文字列** | `args` — **オブジェクト** |
| **相関ID** | `id` | `id` | `call_id` | `id` |
| **あなたの返信** | `tool_result` ブロック | `role: "tool"` のメッセージ | `function_call_output` アイテム | `functionResponse` パート |
| **返信上のIDフィールド** | `tool_use_id` | `tool_call_id` | `call_id` | `id` |
| **結果のペイロード** | `content`(文字列*または*型付きブロック) | `content`(文字列) | `output`(文字列) | `response`(構造化オブジェクト) |
| **エラーの通知** | 結果に `is_error: true` | 専用フィールドなし | 専用フィールドなし | 専用フィールドなし |

Mistral は OpenAI Chat Completions の列とまったく同じです — ネストした `function` オブジェクト、`id` を持つ `tool_calls`、そして `name`、`content`、`tool_call_id` を持つ `role: "tool"` の返信。

:::tip[1日を費やしがちな3つの行]
`input_schema` 対 `parameters`、`input` 対 `arguments`、そして `tool_use_id` 対 `tool_call_id` 対 `call_id` 対 `id`。その表の他はすべて見た目の違いです。この3つが、移植が黙って終わらないループを生み出す場所です。
:::

## arguments が文字列であるバグ

これはプロバイダー間で最もよくある欠陥で、型エラーでそれと知らせてはくれません。

<Steps items={[
  {title: "Anthropic と Gemini では、引数はすでにパース済み", body: "Anthropic の tool_use ブロックは input を JSON オブジェクトとして運びます。Gemini の functionCall パートは args をオブジェクトとして運びます。フィールドを直接読んで先へ進めます。"},
  {title: "OpenAI と Mistral では、引数は JSON エンコードされた文字列", body: "Chat Completions は function.arguments を、Responses API は arguments を返します — どちらも JSON を含む文字列です。使う前にパースしなければなりません。"},
  {title: "なぜバグが隠れるのか", body: "動的言語では、文字列にキーを取りに行っても期待する場所で例外にはならず、undefined になるか、ハンドラの深いところで例外になり、ペイロードが完璧だったのに、モデルが「不正な引数を幻覚した」と責められます。見分けるサインは、同じプロンプトで、あるプロバイダーでは動くのに、別のプロバイダーでは空に近い値を返すツールです。"},
  {title: "修正はハンドラではなく、アダプタの1行", body: "境界で正規化します: 文字列を送るプロバイダーではパースし、オブジェクトを送るプロバイダーではそのまま通し、下流のすべてのツールハンドラはパース済みのオブジェクトを前提にします。パースをハンドラに散らしてはいけません — それが、ツールの半分が半分のプロバイダーでしか動かないコードベースを生むやり方です。"},
  {title: "パース失敗は、例外ではなくツール結果として扱う", body: "制約付きデコードのモードを使っていない限り、その文字列に不正な JSON が入ることはありえます。捕捉して、モデルが再試行できるようにツール結果としてエラーを返してください — ループをクラッシュさせてもモデルには何も伝わりません。"}
]} />

<PromptCard title="4つの方言を1つの内部形式にまとめる正規化関数">{`// One adapter, four dialects. Every tool handler downstream sees {id, name, args}.
function normalizeToolCalls(providerResponse, provider) {
  switch (provider) {
    case "anthropic":
      // stop_reason === "tool_use"; arguments are ALREADY an object
      return providerResponse.content
        .filter((b) => b.type === "tool_use")
        .map((b) => ({ id: b.id, name: b.name, args: b.input }));

    case "openai-chat":
    case "mistral": {
      const calls = providerResponse.choices[0].message.tool_calls ?? [];
      // .arguments is a STRING — parse it exactly here and nowhere else
      return calls.map((c) => ({
        id: c.id,
        name: c.function.name,
        args: parseOrError(c.function.arguments),
      }));
    }

    case "openai-responses":
      return providerResponse.output
        .filter((i) => i.type === "function_call")
        .map((i) => ({
          id: i.call_id,                      // note: call_id, not id
          name: i.name,
          args: parseOrError(i.arguments),    // also a STRING
        }));

    case "gemini": {
      const parts = providerResponse.candidates[0].content.parts ?? [];
      return parts
        .filter((p) => p.functionCall)
        // Gemini echoes an id you must send back on the functionResponse
        .map((p) => ({ id: p.functionCall.id, name: p.functionCall.name, args: p.functionCall.args }));
    }
  }
}

function parseOrError(s) {
  try { return JSON.parse(s); } catch { return { __parseError: s }; }
}`}</PromptCard>

### Ollama には相関IDがない

独立した見出しに値します。あなたのアダプタがほぼ確実に組み込んでいる前提を壊すからです。Ollama の `/api/chat` は OpenAI 風の `tools` フィールドを受け付け、`name` と `arguments` を持つ `function` を含む `tool_calls` を返しますが、文書化されているツール結果のメッセージには **`tool_call_id` フィールドがありません**。対応づけは、IDではなく、位置とツール名で行われます。

モデルが同時に2つのツールを要求した瞬間に、これが問題になります: 照合するIDがないので、結果を順不同では返せず、*同じ*ツールを異なる引数で2回呼んだ場合は、配列内の位置でしか区別できません。同じエージェントをホスト型のプロバイダーとローカルの Ollama モデルの両方で動かす場合 — [Claude とローカルモデル](/docs/models/claude-plus-local-models)で説明している、コスト削減のためによくある構成 — は、アダプタでインデックスに基づくIDをローカルで合成し、配列の順序を厳密に保ってください。Ollama は OpenAI 互換の `/v1` エンドポイントも公開しており、クライアントがすでに OpenAI の形で書かれているなら、そちらのほうが簡単な接続先です。

## ツールの強制: 誰も予期しない移植性の罠

どのプロバイダーにも「ツールを必ず呼べ」という設定があります。ほとんど一致していて — そこで Claude の最新モデルがパターンを破ります。Anthropic が移植の基準になるという、いつもの話の逆です。

| プロバイダー | 値 | 特定のツールを強制する |
|---|---|---|
| Anthropic | `auto`(ツールありのデフォルト)、`any`、`tool`、`none` | `{"type": "tool", "name": "..."}` |
| OpenAI | `"auto"`(デフォルト)、`"required"`、`"none"` | `{"type": "function", "name": "..."}`、または `allowed_tools` |
| Gemini(従来) | `VALIDATED`、`AUTO`、`ANY`、`NONE` | `ANY` と `allowed_function_names` |
| Mistral | `auto`(デフォルト)、`any`、`none` | — |

<Callout type="warning" items={[
  "Claude Fable 5.2 と 5.1、Mythos 5.2 と 5.1、Opus 5.5、Sonnet 5.5 では、tool_choice の any と tool の値は400エラーを返します。アダプタの中で移植可能に見えるその1行が、最新のモデル — つまり最も使いたいモデル — でだけ失敗します。",
  "Anthropic の指針は、代わりに auto と strict なツール使用を併用することです。none はどこでも引き続き使えます。"
]} />

その表には、見落としやすい非対称性がさらに2つあります。

- **Gemini の `VALIDATED` は他にないモードです。** 組み込みツールや構造化出力も有効なときにデフォルトになり、出力を関数呼び出しか、*スキーマに従った*テキストに制約します — 「自由に決める」と「何かを必ず呼ぶ」の中間の設定です。
- **Gemini の `ANY` モードにはスキーマの複雑さの上限があります。** ドキュメントは、`ANY` モードでは非常に大きい、または深くネストしたスキーマが拒否されることがあると明記しています。スキーマは状態、分岐、ネストに上限のあるステートマシンにコンパイルされ、超えると `400 INVALID_ARGUMENT` になります。他のプロバイダーでは単に冗長なだけのスキーマが、ここでは*無効*になりえます。

Claude でツールの強制が廃止されつつある理由と、それが担っていた2つの無関係な役割については、[ツール使用 / 関数呼び出し](/docs/api/tool-use)を参照してください。

## スキーマの方言は1つではなく3つ

誰もが「JSON Schema」と言います。本当にそうなのは一部だけです。

<Steps items={[
  {title: "素の JSON Schema — Anthropic、OpenAI(非 strict)、Mistral、Ollama", body: "普通の JSON Schema オブジェクトを渡すと、モデルはそれを指針として扱います。未対応のキーワードは拒否されず無視されがちで、リクエスト時には寛容でも、デバッグ時には役に立ちません: プロバイダーが黙って捨てた制約は、モデルが無視した場合と見分けがつきません。"},
  {title: "OpenAI の strict モード — 意図的に絞ったサブセット", body: "ツールに strict: true を設定すると構造上の要件が加わります: すべてのオブジェクトに additionalProperties: false、すべてのプロパティを required に列挙(省略せず null との union で任意のフィールドを表現)、そしてルートが素の配列やプリミティブではなくオブジェクトであること。対応する範囲は、基本型、items を持つ array、properties を持つ object、enum、再帰のための $ref/$defs です。OpenAI のドキュメントは一部のキーワードが未対応だと述べていますが、網羅的な除外リストは公開していないので、見慣れないキーワードは、リクエストで確かめるまで未対応として扱ってください。"},
  {title: "Gemini — JSON Schema ではなく、OpenAPI スキーマのサブセット", body: "ドキュメントは parameters の形式を OpenAPI スキーマのサブセットと説明しています。実際には、他所から移植したスキーマを最も拒否しやすい方言で、おもちゃのスキーマではなく、実際のスキーマでテストすべき方言です。"},
  {title: "移植しやすい方法: 動く最も単純なスキーマを書く", body: "フラットなオブジェクト、プリミティブと enum のプロパティ、浅い配列、明示的な required、additionalProperties: false、凝った合成はなし。OpenAI の strict モードを満たし、Gemini の ANY モードに対して十分に浅いスキーマは、どこでも受理されます — しかもモデルは単純なスキーマのほうが確実に従うので、失うものはほとんどありません。"}
]} />

Anthropic 自身の `strict: true` は[ツール使用](/docs/api/tool-use)で、(ツール呼び出しではなく)スキーマ制約付きの*応答*の経路は[構造化出力](/docs/api/structured-output)で扱っています。

## 結果に含められるもの

マルチモーダルなエージェントにとって重要な形で、非対称です。

- **Anthropic** — `tool_result.content` は、単純な文字列*または*型付きコンテンツブロックの配列(`text`、`image`、`document`、`search_result`)を受け取ります。ツールがスクリーンショットを返せば、Claude はそれを見ます。
- **Gemini** — `functionResponse.response` は、素の文字列ではなく、設計上、構造化オブジェクトです。
- **OpenAI** — Chat Completions の `tool` メッセージの `content` と Responses API の `function_call_output.output` は文字列フィールドとして文書化されているので、構造化データは自分で JSON エンコードします。

したがって移植可能な最小公倍数は「JSON 文字列」で、それを採用する代償は、ツールから画像を返せる Anthropic の能力を手放すことです。エージェントがスクリーンショットを撮る、スクレイピングする、描画するなら、それは小さな損失ではありません — 平坦化して失わせるのではなく、機能フラグの背後にプロバイダー固有の機能として残してください。

## オープンウェイト: パーサーはデプロイの一部

オープンウェイトのモデルを動かしても、ツール呼び出しが自動で付いてくるわけではありません。ワイヤーの形は OpenAI 互換ですが、モデルの生のテキストからツール呼び出しを*抽出する*のは、設定しなければならないサーバー側の問題です。

- **vLLM** は `/v1/chat/completions` で OpenAI 互換の `tools`/`tool_calls` の形を提供しますが、`--enable-auto-tool-choice` と、モデル固有のパーサーを指定する `--tool-call-parser` が必要です(同梱のものには `llama3_json`、`mistral`、`hermes`、`granite`、`jamba`、`deepseek_v3`、`pythonic` などがあり、`--tool-parser-plugin` でカスタムパーサーを登録できます)。
- パーサーが読み込まれていないと、名前付きの `tool_choice` を指定したリクエストは **HTTP 400** を返します。名前付きの選択を初めて使うときは、一度だけステートマシンのコンパイル遅延も発生します。
- 正直な注意書きは vLLM 自身のドキュメントにあります: 一部の Mistral 形式のモデルでは、ツール選択を強制しても呼び出しが**保証されません**。エージェントが「強制は強制だ」という契約の上に作られているなら、ここにはフォールバックの経路が必要です。

<PromptCard title="ツール呼び出しが動くオープンウェイトモデルを提供する(vLLM)">{`# The two flags are not optional: without them a named tool_choice returns 400.
vllm serve <model-id> \\
  --enable-auto-tool-choice \\
  --tool-call-parser hermes          # must match the model's tool-call format

# Then point any OpenAI-shaped client at it:
#   base_url = "http://localhost:8000/v1"
# Your adapter's "openai-chat" branch works unchanged — but keep a fallback
# for the documented case where a forced call does not arrive.`}</PromptCard>

周辺のセットアップについては、[Ollama でローカルにモデルを動かす](/docs/models/run-models-locally-ollama)と[ローカルのコーディングエージェント](/docs/models/local-coding-agents)を参照してください。

## Google はドキュメントを — そして API を — 移した

単独で取り上げるのにふさわしいタイムリーな話題です。どの形に対して書くべきかが変わるからです。Google の関数呼び出しのドキュメントは移行しました: `ai.google.dev` のページはデフォルトで**新しい Interactions API** を提供して AI Studio にリダイレクトし、従来の Generate Content の形 — `functionDeclarations`、`functionCall`、`functionResponse`、`tool_config.function_calling_config.mode` — は**明示的に「Legacy」と表示**されています。

新しい Interactions API は、OpenAI に近いフラットなツールの形を使います: `{type: "function", name, description, parameters}`。モデルのリクエストは `name` と `arguments` を持つ `FunctionCallStep` として届き、モードは `generation_config` 内の `tool_choice` で `auto`、`any`、`none` を使って設定し、呼び出せるツールを制限するには `allowed_tools` を使います。

戦略的な読み方: **業界は OpenAI のフラットな形に収束しつつあり**、Google もそちらへ動いたということです。それで問題が消えるわけではなく — 引数のエンコーディングの違いと ID フィールドの違いは収束しても残ります — ただし、今日書く新しい連携はフラットな形を対象にすべきで、上の表の従来の Gemini の列は、新しい作業ではなく保守作業になったということです。

## 移植性のチェックリスト

<Steps items={[
  {title: "4つの方言を、今日のうちに1つのアダプタの背後に置く", body: "2つの関数: 内部のツール一覧をプロバイダーの定義の形に変換するものと、プロバイダーの応答を {id, name, args} に正規化するもの。プロバイダー名がコードベースのほかの場所に現れるなら、2回移植することになります。"},
  {title: "引数のエンコーディングの正規化は、ちょうど1回だけ行う", body: "プロバイダーが文字列を送るところではパースし、オブジェクトを送るところではそのまま通し、パース失敗は例外ではなくツール結果にします。"},
  {title: "相関IDがあると決めつけない", body: "プロバイダーが提供しないときはインデックスに基づくIDを合成し、位置による照合が今後も機能するよう配列の順序を厳密に保ちます。"},
  {title: "ツールの強制は設定ではなく、機能として扱う", body: "機能検出を行います。Claude の最新モデルでは未対応で、vLLM では一部のモデル形式で信頼できず、Gemini の ANY モードではスキーマの複雑さに制限があります。auto が正しいツールを選ぶようプロンプトを設計し、強制は最適化として残します。"},
  {title: "最も狭い方言を満たすスキーマを1つ書く", body: "フラット、浅い、明示的な required、additionalProperties: false、特殊なキーワードなし。OpenAI の strict モードを通り、Gemini の OpenAPI サブセットでも生き残り、モデルもよりよく従います。"},
  {title: "何を手放すかを意識的に決める", body: "ツールから画像を返すこと、特定のツールの強制、Gemini の VALIDATED モードは、いずれも最小公倍数では残らない本物の機能です。プロバイダーが同一であるふりをせず、フラグの背後に残してください。"},
  {title: "呼び出しではなく、ループをテストする", body: "ツール呼び出しが1回成功しても、ほとんど何も証明されません。バグは往復の中にあります: 2ターン目、同時の2つの呼び出し、エラーを返すツール、そして単純な文字列ではない結果。"}
]} />

<Flashcards title="覚えておく価値のあるフィールド名" cards={[
  {front: "Anthropic: スキーマのキー、リクエストのブロック、返信のブロック", back: "ツール上の input_schema。id、name、input(オブジェクト)を持つ tool_use コンテンツブロック。tool_use_id、content、任意の is_error を持つ tool_result ブロック。最上位の stop_reason は \"tool_use\"。"},
  {front: "OpenAI Chat Completions: 3つのフィールド名", back: "ネストした function オブジェクト上の parameters。アシスタントのメッセージ上の tool_calls[] で、function.arguments は JSON の文字列。role が \"tool\" で tool_call_id を持つ返信メッセージ。"},
  {front: "OpenAI Responses: Chat Completions からの変更点", back: "ツール定義はフラットになる — {type: \"function\", name, parameters, strict}。リクエストは function_call アイテムとして届き、返信は function_call_output アイテムで、ID フィールドは tool_call_id ではなく call_id。"},
  {front: "Gemini(従来): 4つの名前", back: "tools: [{functionDeclarations: [...]}]。name、args(オブジェクト)、id を持つ functionCall パート。name、response(構造化オブジェクト)、対応する id を持つ functionResponse パート。"},
  {front: "arguments を文字列で送るプロバイダーは?", back: "OpenAI(両方の API)と Mistral は、パースが必要な JSON エンコードされた文字列を送る。Anthropic の input と Gemini の args はすでにオブジェクト。これがプロバイダー間で最もよくあるバグで、黙って失敗する。"},
  {front: "相関IDがないプロバイダーは?", back: "Ollama の文書化されたツール結果のメッセージには tool_call_id がなく、対応づけは位置とツール名による。アダプタでインデックスに基づく ID を合成し、結果の順序を決して入れ替えない。"},
  {front: "tool_choice の対応関係", back: "Anthropic: auto / any / tool / none。OpenAI: \"auto\" / \"required\" / \"none\"。Gemini: VALIDATED / AUTO / ANY / NONE。Mistral: auto / any / none。強制は Claude の最新モデルで未対応で、400を返す。"},
  {front: "3つのスキーマ方言", back: "素の JSON Schema(Anthropic、OpenAI 非 strict、Mistral、Ollama)。OpenAI の strict モードの絞ったサブセット(additionalProperties false、すべてのプロパティが required、ルートはオブジェクト)。Gemini の OpenAPI スキーマのサブセット — 移植したスキーマを最も拒否しやすい。"},
  {front: "vLLM の2つの必須フラグ", back: "--enable-auto-tool-choice と、モデルの形式に合う --tool-call-parser <name>。これらがないと、名前付きの tool_choice は HTTP 400 を返す。さらに一部の Mistral 形式のモデルでは、強制しても呼び出しは保証されないとドキュメントに書かれている。"},
]} />

<Quiz questions={[
  {
    q: "エージェントが Claude で動いていて、それを OpenAI に移植しました。ツールは動くものの空のフィールドを受け取り、どこにも型エラーはありません。最初に確認すべきことは何ですか?",
    options: [
      "ツールのスキーマが未対応の JSON Schema キーワードを使っていないか",
      "OpenAI が JSON 文字列として送る function.arguments をパースしたか(Anthropic の input はすでにオブジェクト)",
      "tool_choice が auto に設定されているか",
      "モデルが並列のツール呼び出しに対応しているか"
    ],
    answer: 1,
    explain: "Anthropic の tool_use.input と Gemini の functionCall.args はオブジェクトで届き、OpenAI の function.arguments と Responses API の arguments は JSON の文字列で届きます。文字列にキーを取りに行っても動的言語では静かに失敗するので、モデルが不正な引数を送ったように見えるのです。エンコーディングはアダプタの境界で一度だけ正規化してください。"
  },
  {
    q: "ベンダー間で同じに見えたので、特定のツールを強制する tool_choice を設定した1つのアダプタを書きました。どこで失敗しますか?",
    options: [
      "特定のツールを強制する方法がない Gemini",
      "required を削除した OpenAI",
      "Claude の最新モデル — any と tool は400を返す",
      "どこでも失敗しない。強制は唯一、完全に移植可能な設定"
    ],
    answer: 2,
    explain: "いつもの予想の逆です。Claude Fable 5.2 と 5.1、Mythos 5.2 と 5.1、Opus 5.5、Sonnet 5.5 では、tool_choice の any と tool は400を返し、指針は代わりに auto と strict なツール使用を併用することです。OpenAI の required と Gemini の ANY はどちらも引き続き動き、Gemini は allowed_function_names で名前付きのツールに制限することさえできます。"
  },
  {
    q: "同じエージェントをホスト型のプロバイダーとローカルの Ollama モデルの両方で動かしています。モデルが1ターンで2つのツールを要求し、結果が間違った呼び出しに紐づいてしまいます。なぜですか?",
    options: [
      "Ollama は並列のツール呼び出しにまったく対応していない",
      "Ollama のツール結果のメッセージには tool_call_id がなく、対応づけは位置と名前で行われる",
      "Ollama は --tool-call-parser フラグを必要とする",
      "Ollama は引数を文字列で返し、そのパースが順序を入れ替えた"
    ],
    answer: 1,
    explain: "Ollama の文書化されたツール結果のメッセージには tool_call_id フィールドがありません — Anthropic の tool_use_id、OpenAI の tool_call_id / call_id、Gemini の id とは違います。照合するIDがないので、結果を順不同では返せず、同じツールの2つの呼び出しは位置でしか区別できません。アダプタでインデックスに基づく ID を合成し、順序を保ってください。(パーサーのフラグは vLLM の話で、Ollama のものではありません。)"
  },
  {
    q: "Anthropic では問題なく動くスキーマが、ANY モードの Gemini で 400 INVALID_ARGUMENT で拒否されます。最も可能性の高い原因は何ですか?",
    options: [
      "Gemini はすべてのオブジェクトに additionalProperties: false を要求する",
      "スキーマが大きすぎる、または深くネストしている — ANY モードは上限のあるステートマシンにコンパイルする",
      "Gemini は enum のプロパティに対応していない",
      "スキーマのルートが配列ではなくオブジェクトである"
    ],
    answer: 1,
    explain: "Gemini のドキュメントは、ANY モードでは非常に大きい、または深くネストしたスキーマが拒否されることがあると述べています。スキーマは状態、分岐、ネストに上限のあるステートマシンにコンパイルされるからです。他所では単に冗長なだけのスキーマが、ここでは無効になりえます — だから、仕事をこなす最もフラットなスキーマを書くのが主な論拠になります。"
  }
]} />

<Callout type="takeaways" items={[
  "概念は1つ、方言は4つ: 本当に違う行は、スキーマのキー(input_schema 対 parameters)、引数のフィールド、相関IDの名前だけ。",
  "引数は OpenAI と Mistral では JSON の文字列、Anthropic と Gemini ではパース済みのオブジェクト — アダプタの境界で、ちょうど1回だけ正規化する。",
  "Ollama は相関IDを提供しない。1つ合成し、ツール結果の順序を決して入れ替えない。",
  "ツール呼び出しの強制は Claude の最新モデル「以外」のあらゆる場所で移植可能で、最新モデルは any と tool で400を返す — 想定せず、機能検出する。",
  "スキーマの方言は3つなので、最も狭いものに合わせて書く: フラット、浅い、明示的な required、additionalProperties false、特殊なキーワードなし。",
  "オープンウェイトにはサーバー側の設定が必要 — vLLM は --enable-auto-tool-choice と対応する --tool-call-parser を要求し、すべてのモデル形式で強制した呼び出しを保証するわけではない。",
  "Google は従来の Gemini の形を Legacy と表示し、新しい API は OpenAI のフラットな形を使う — 新しいものはフラットな形を対象にする。",
]} />

## 次に読む

- [ツール使用 / 関数呼び出し](/docs/api/tool-use) — 400を返す3つのメッセージ形式のルールを含む、Anthropic の形の詳細
- [モデル間でのプロンプトの移植](/docs/models/porting-prompts-across-models) — ワイヤー形式より上の層で、何が移り、何が壊れるか
- [プロバイダー間のプロンプトキャッシュ](/docs/models/prompt-caching-across-providers) — 移植しやすそうに見える最適化が、静かに逆転するもう1つの場所
- [AI ゲートウェイ: LiteLLM、OpenRouter、Portkey](/docs/models/ai-gateways-litellm-openrouter-portkey) — アダプタ層を、自分で書くより買うべきとき

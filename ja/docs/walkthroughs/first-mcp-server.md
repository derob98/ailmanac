# 最初の MCP サーバーを作って接続する

> Source: https://derob98.github.io/ailmanac/ja/docs/walkthroughs/first-mcp-server · AILmanac (CC BY 4.0) · last verified 2026-12-07

ガイド付きの MCP 構築で、Claude をあなたのデータにつなぎます。

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "約10行の Python で、ツールを1つ持つ動作する MCP サーバーを書く",
  "プロジェクトレベルの .mcp.json で Claude Code に宣言する",
  "ツールが実際に呼び出されていることを確認し、呼び出されないときはデバッグする",
  "攻撃対象領域を広げずに、おもちゃのツールを本物の機能に置き換える"
]} />

<VerifyNote lastVerified="2026-12-07" source="https://py.sdk.modelcontextprotocol.io/v2/migration/#fastmcp-renamed-to-mcpserver">
MCP SDK の API と設定は変化します — 公式の MCP ドキュメントと Claude Code の MCP ドキュメントで確認してください。
</VerifyNote>

小さな [MCP](/docs/claude-code/mcp) サーバーを作って接続し、独自のツールを Claude に公開しましょう。*配線*がはっきり分かるよう最小限に保ち、そのあとで本物のロジックに差し替えます。

## 作るもの

Claude が呼び出せるツール `word_count` を1つだけ持つ、stdio サーバーです。同じパターンは「自分の DB に問い合わせる」「チケットを開く」などにも広がります。

```mermaid
flowchart LR
  CC[Claude Code] -- call word_count --> S[Your MCP server]
  S -- result --> CC
```

## ステップ1 — サーバー

`server.py`(Python。TypeScript 版は [MCP スキャフォールド](/docs/templates/mcp-config)にあります):

```python
from mcp.server import MCPServer

mcp = MCPServer("text-tools")

@mcp.tool()
def word_count(text: str) -> int:
    """Count the words in a piece of text."""
    return len(text.split())

if __name__ == "__main__":
    mcp.run()  # stdio transport
```

これは現行（2.x）の Python SDK で、高レベルのサーバークラスは `MCPServer` です。古いチュートリアルは `mcp.server.fastmcp` から `FastMCP` をインポートしていますが、このクラスは SDK 2.0 で名称が変わったため、新規に `pip install mcp` した環境では古いインポートが `ModuleNotFoundError: No module named 'mcp.server.fastmcp'` で失敗します。上記のようにインポートを切り替えるか、v1 のコードを動かし続ける場合は `mcp<2` に固定してください（[移行ガイド](https://py.sdk.modelcontextprotocol.io/v2/migration/#fastmcp-renamed-to-mcpserver)）。

docstring は飾りではありません — モデルが呼び出すかどうかを決めるために読むツールの説明です。docstring があいまいなら、ツールは使われません。

## ステップ2 — 宣言する

リポジトリのルートの `.mcp.json` に追加します。

```json
{ "mcpServers": {
  "text-tools": { "command": "python", "args": ["server.py"] }
} }
```

## ステップ3 — 接続してテストする

<Steps items={[
  {
    title: "リポジトリで Claude Code を起動する",
    body: "サーバーはプロジェクトのルートで宣言されているので、作業ディレクトリが重要です — .mcp.json があるのと同じ場所から起動してください。"
  },
  {
    title: "ツールを名前で指定して頼む",
    body: "最初のリクエストでサーバー名を指定すると、モデルが呼び出さないことを*選んだ*のか、そもそも*見えなかった*のかという曖昧さがなくなります。"
  },
  {
    title: "呼び出しが実際に起きたことを確認する",
    body: "もっともらしい答えではなく、ツールの呼び出しそのものを見たいのです。モデルは4語くらい自分で数えられます — それでは配線について何も証明されません。"
  },
  {
    title: "ツールが見えないときは、問題を二分して調べる",
    body: "まずサーバーを単体で実行します: 問題なく起動し、動き続けるはずです。それが動くなら、原因は .mcp.json にあります — たいていは相対パスの誤りか、PATH 上の誤ったインタープリタです。"
  }
]} />

<PromptCard title="検証用プロンプト">
{`Use the text-tools server to count the words in: "the quick brown fox".`}
</PromptCard>

Claude は `word_count` を呼び出し、`4` と報告するはずです。

## ステップ4 — 本物にする

`word_count` を、本当に必要な機能 — DB への問い合わせ、社内 API の呼び出し、ファイル操作 — に置き換えます。入力の検証を加え、エラーは結果として返します。

例外を投げるのではなくエラーを*結果として*返すことで、モデルは立て直せます: `"no such project: foo"` のようなメッセージなら、修正した引数での再試行につながりますが、クラッシュしたサーバーはセッションからただ消えてしまいます。

## セキュリティのチェックリスト

:::warning[サーバーはコード + アクセス権]
- **最小権限** — 必要なデータと操作だけ([エージェントの保護](/docs/security/securing-agents))。
- モデルが送ってくる**入力を検証する**。
- 返す信頼できないデータには、[プロンプトインジェクション](/docs/security/prompt-injection)が含まれうる。
- サードパーティ製のサーバーは、接続する前に**レビューする**。
:::

<Quiz questions={[
  {
    q: "Claude は「4」と答えましたが、ツールの呼び出しは一度も見えません。何を証明したことになりますか?",
    options: [
      "サーバーは動いている — 答えが正しいから",
      "配線については何も証明されていない。モデルは4語くらい自力で数えられる",
      "stdio トランスポートの設定が間違っている",
      "docstring が長すぎる"
    ],
    answer: 1,
    explain: "正しい答えは、ツールが呼び出された証拠にはなりません。常に呼び出しそのものを確認してください — だから、おもちゃのツールは、モデルが推測できるものではなく、実際に起きるのが目に見えるものであるべきなのです。"
  },
  {
    q: "ツールは宣言したのに、Claude から見えません。最初に何を確認しますか?",
    options: [
      "ツールの docstring を書き直す",
      "トランスポートを stdio から HTTP に切り替える",
      "サーバーを単体で実行する — 問題なく起動し、動き続けるはず",
      ".mcp.json をホームディレクトリに移す"
    ],
    answer: 2,
    explain: "二分して調べます: サーバーが単体で問題なく動くなら、原因は .mcp.json にあります(よくあるのは相対パスか、誤ったインタープリタ)。動かないなら、配線のバグではなく、サーバーのバグです。"
  },
  {
    q: "例外を投げるのではなく、エラーをツールの結果として返すのはなぜですか?",
    options: [
      "MCP の仕様で例外は許されていないから",
      "返されたエラーはモデルが読めて、修正した引数で再試行できるから",
      "サーバーが速くなるから",
      "入力の検証が不要になるから"
    ],
    answer: 1,
    explain: "モデルが読める結果は、回復可能なステップになります。クラッシュはサーバーをセッションから取り除くので、モデルはその機能を完全に失い、たいていは理由を伝えることもできません。"
  }
]} />

<Callout type="takeaways" items={[
  "ツール1つ、stdio トランスポート、プロジェクトレベルの .mcp.json — それが最小限の実用的なサーバーのすべて",
  "docstring は、いつあなたのツールを呼ぶべきかについてモデルが持つ唯一の手がかり。API の契約のように書く",
  "答えではなく呼び出しを検証する。さもなければ、一度も実行されていない配線を出荷することになる",
  "結果として返したエラーは回復できるが、例外は黙ってその機能を取り除く"
]} />

## 次に読む

- [Claude Code の MCP サーバー](/docs/claude-code/mcp)
- [MCP の設定とサーバーのスキャフォールド](/docs/templates/mcp-config)
- [ツール使用 / 関数呼び出し](/docs/api/tool-use)

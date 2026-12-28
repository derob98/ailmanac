# MCP で Claude をローカルのツールやエージェントに接続する

> Source: https://derob98.github.io/ailmanac/ja/docs/models/claude-mcp-local-tools · AILmanac (CC BY 4.0) · last verified 2026-12-08

Model Context Protocol を使えば、Claude は自分のマシン上でプライベートに動くツール・データ・エージェントをオーケストレーションできます — Claude を頭脳に、ローカルの能力を手足にする相乗効果。ローカル MCP サーバーを追加するか、自分で構築しましょう。

<LevelBadge level="intermediate" />

あなたは Claude を**頭脳**に、自分のマシンを**手足**にしたいと考えています — ファイルを読み、データベースに問い合わせ、スクリプトを実行し、さらにはローカルモデルやローカルエージェントを呼び出すことまで、すべてをデータがラップトップから出ることなく行いたい。その相乗効果には、すでに標準が存在します。それが **Model Context Protocol（MCP）** です。一言で言えば、MCP は AI クライアントが **MCP サーバー** と呼ばれる小さなプログラムを通じて外部のツールやデータを呼び出せるようにするオープンな標準です — そして、それらのサーバーは自分のマシン上でプライベートに、ローカルで動かせます。このページでは、MCP とは何か、ローカルアーキテクチャがどう組み合わさるか、ローカルサーバーを Claude に**追加**する方法、そして自分で小さなサーバーを**構築**する方法を示します。

<Callout type="objectives" items={[
  "MCP を一文で説明する — AI クライアントが MCP サーバーを介して外部のツールやデータを呼び出せるオープンな標準",
  "ローカルアーキテクチャを見る：MCP クライアント（Claude Code / Claude Desktop）が stdio 経由でローカル MCP サーバーと対話する",
  "なぜこれがあなたの求める「Claude を頭脳に + ローカルの能力を手足に」する相乗効果なのかを理解する",
  "ローカル MCP サーバーを 1 つのコマンドで Claude に追加する",
  "ツールを 1 つ公開する小さな MCP サーバーを構築する",
  "信頼境界を知る — MCP サーバーはあなたの権限で動くので、信頼できるものだけをインストールする",
]} />

## MCP とは（一言で）

**MCP は AI アプリケーションを外部システムに接続するためのオープンな標準です。** AI クライアント（Claude など）は 1 つのプロトコルを話します。そのプロトコルを話す **MCP サーバー** なら何でも接続でき、クライアントに新しい能力を提供できます。公式の例えは **AI のための USB-C ポート** です。ツールごとに専用の統合を作る代わりに、1 つのコネクタに合わせて作れば、どこでも動きます。

Anthropic は MCP を導入してオープンソース化し、初日から **ローカル MCP サーバーのサポート** を備えて出荷しました。これにより Claude は、自分のマシン上で動く内部システムやデータセットに接続できます。

<VerifyNote lastVerified="2026-12-08" source="https://modelcontextprotocol.io/">
導入数、仕様の改訂日、ガバナンス（MCP のスチュワードシップ）、そして MCP をサポートするクライアントの正確な顔ぶれは頻繁に変わります。具体的な数値はすべて生もの（陳腐化しやすいもの）として扱い、<a href="https://modelcontextprotocol.io/">modelcontextprotocol.io</a> と Anthropic の発表で確認してください。変わりにくい事実 — MCP はオープンな標準であり、クライアント ↔ サーバー、サーバーはローカルで動かせる、多くのクライアントで広く採用されている — は安定しています。
</VerifyNote>

MCP サーバーは、クライアントに対して 3 種類のものを公開できます。

- **ツール（Tools）** — モデルが呼び出せるアクション（ファイルを読む、クエリを実行する、API を叩く）。これはモデルのネイティブな [tool use](/docs/api/tool-use) と同じ形をしています。型付き入力を持つ名前付きの能力です。
- **リソース（Resources）** — クライアントが読み取れるデータ（ファイル、レコード、ドキュメント）。
- **プロンプト（Prompts）** — サーバーが提供する、再利用可能でパラメータ化されたプロンプトテンプレート。

このページでの主役は **ツール** です。ローカル MCP サーバーは、Claude に新しいプライベートな能力を渡す手段です。

## なぜこれがあなたの求める相乗効果なのか

「Claude を頭脳に、自分のコンピュータを体に」と人々が言うとき、それはまさに MCP のクライアント／サーバーの分割を指しています。

- **Claude はオーケストレーター。** あなたのゴールを読み、どのツールを呼ぶか決め、それを呼び、結果を読み、次のステップを決めます。
- **ローカル MCP サーバーは能力。** それぞれが、*あなた* が *あなたの* マシン上で動かす小さなプログラムです。ファイルシステムサーバー、データベースサーバー、ローカルスクリプトのラッパー、さらには [ローカルモデル](/docs/models/local-ai-agents) を呼び出したり、ローカルエージェントに作業を渡したりするサーバーまで。

サーバーがローカルで動き、Claude が自分のマシンの標準入出力を介してそれと対話するため、**あなたのデータとアクションはあなたのハードウェアにとどまります** — モデルはオーケストレーションしますが、ファイルの読み取り、SQL、スクリプトの実行はローカルで起こります。これがプライバシーを守るエージェント的作業のあり方です。頭脳はクラウド（あるいはローカルでも）、手足は厳密にあなたの箱の中で。

そして MCP は **多くのクライアントで採用された 1 つのオープンな標準** なので、あなたが構築したサーバーは単一のアプリに縛られません。[Claude Code](/docs/claude-code/what-is-claude-code) に組み込んだのと同じローカルサーバーを、他の MCP を話すクライアントでも使えます — 一度作れば、どこでも再利用できます。

## ローカルアーキテクチャ

最も小さくて有用な絵は、2 つのパーツと 1 つのチャネルで成り立ちます。

- **MCP クライアント（ホスト）。** AI アプリ — たとえば [Claude Code](/docs/claude-code/what-is-claude-code) や Claude Desktop。モデルを保持し、どのツールを呼ぶかを決めます。
- **MCP サーバー。** ツール／リソース／プロンプトを広告し、求められたときにそれらを実行する、別個のプロセス。
- **トランスポート。** ローカルサーバーの場合、クライアントはサーバーをサブプロセスとして起動し、JSON-RPC メッセージを使って **stdio**（標準入出力）でやり取りします。ネットワークなし、ポートなし — ただマシン上の 2 つのプロセス間のローカルなパイプだけです。（HTTP 経由のリモートサーバーも存在しますが、このページはローカルの stdio のケースについてです。）

```
┌─────────────────────────┐         stdio (JSON-RPC)        ┌──────────────────────────┐
│  MCP CLIENT / HOST       │ ──── launches as subprocess ──▶ │  LOCAL MCP SERVER         │
│  Claude Code / Desktop   │ ◀── tools/resources/prompts ─── │  filesystem · db · script │
│  (the model = the brain) │                                 │  · local model / agent    │
└─────────────────────────┘                                  └──────────────────────────┘
                                                              runs on YOUR machine, YOUR data
```

モデルがあなたのディスクに直接触れることはありません — モデルはローカルサーバーに頼み、サーバー（あなたの権限で動いている）が作業を行って結果を返します。

## ローカル MCP サーバーを Claude に追加する

最速の経路は Claude Code の `claude mcp add` コマンドです。これは、クライアントが stdio 経由で起動するサーバーを登録します。一般的な形は、名前、その後にサーバーを起動するコマンドです。

<Steps items={[
  {title: "信頼できるサーバーを選ぶ", body: "公式のリファレンスサーバー（例：filesystem サーバー）から始めて、挙動が分かっている状態にします。MCP のステアリンググループが、ローカルで実行できる少数のリファレンス MCP サーバーを保守しています — filesystem、git、memory、fetch、time など数種類です。"},
  {title: "クライアントに登録する", body: "`claude mcp add <name> -- <command...>` を使います。`--` の後の部分は、Claude Code がサーバーをローカルのサブプロセスとして起動するために実行する、まさにそのコマンドです。それと stdio 経由でやり取りします。"},
  {title: "読み込まれたことを確認する", body: "`claude mcp list` を実行して登録済みのサーバーを確認し、セッションを開始して Claude にどんなツールが使えるようになったか尋ねます。サーバーのツールが呼び出し可能な能力として現れるはずです。"},
  {title: "タスクで使う", body: "新しい能力を必要とするゴールを Claude に与えます（「./notes 配下のファイルを読んで要約して」）。Claude はサーバーのツールを呼び、作業はローカルで起こります。"},
]} />

ローカルの filesystem サーバー向けの最小限の `claude mcp add`（`--` の後はすべて起動コマンド）。

<PromptCard title="ローカルの filesystem MCP サーバーを Claude Code に追加する">{`claude mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /path/to/allowed/dir`}</PromptCard>

設定を直接編集する方が好みなら、stdio サーバーはそれを起動するコマンドによって宣言されます。形はこんな感じです。

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/dir"]
    }
  }
}
```

<VerifyNote lastVerified="2026-12-08" source="https://modelcontextprotocol.io/">
正確な `claude mcp` のサブコマンド、設定スコープ、設定ファイルの場所、リファレンスサーバーの正確なパッケージ名は進化します。特定のフラグやパッケージ名に依存する前に、現在の構文を <a href="/docs/claude-code/mcp">Claude Code MCP ガイド</a> とリファレンスサーバーのリポジトリで確認してください。
</VerifyNote>

## 小さな MCP サーバーを構築する

サーバーとは、MCP SDK を使い、ツールを宣言し、それを stdio で提供するだけのプログラムです。v2 SDK（`@modelcontextprotocol/server`）を使った TypeScript で全体像を示します — 2 つの数値を足す 1 つのツールです（本体を「自分のスクリプトを実行」「自分の DB に問い合わせ」「自分のローカルモデルを呼び出す」に差し替えてください）。

```bash
npm install @modelcontextprotocol/server zod
```

```ts
import { McpServer } from "@modelcontextprotocol/server";
import { serveStdio } from "@modelcontextprotocol/server/stdio";
import { z } from "zod";

// serveStdio may build more than one instance, so return a fresh server each call.
function createServer() {
  const server = new McpServer({ name: "my-local-tools", version: "0.1.0" });

  // Declare ONE tool. Inputs are typed; the body runs locally with your privileges.
  server.registerTool(
    "add",
    {
      description: "Add two numbers",
      inputSchema: z.object({ a: z.number(), b: z.number() }),
    },
    async ({ a, b }) => ({
      content: [{ type: "text", text: String(a + b) }],
    }),
  );

  return server;
}

// Talk to the client over stdio — this is what makes it a LOCAL server.
serveStdio(createServer);
```

`serveStdio` はクライアントごとにプロトコルのリビジョンをネゴシエートするため、サーバーは現行（2026-07-28）のクライアントにも古いクライアントにも応答します。v1 のパターン `server.connect(new StdioServerTransport())` は今もコンパイルできますが、その方法で接続したサーバーは 2025 年世代のクライアントにしか対応しません。まず JavaScript にコンパイルし（`npx tsc`）、ビルドされたファイルを Claude に指定してください。

他のどんな stdio サーバーともまったく同じように Claude に登録します — 起動コマンドを自分のファイルに向けるだけです。

<PromptCard title="自分のローカルサーバーを Claude Code に追加する">{`claude mcp add my-local-tools -- node /abs/path/to/server.js`}</PromptCard>

これが一連の流れのすべてです。Claude（頭脳）が新しいツールを見て、関連があるときにそれを呼び、あなたのコード（手足）がローカルで動いて結果を返します。同じオープンなプロトコルを話すので、このサーバーは変更なしで他の MCP クライアントでも動きます。

<Callout type="warning" items={["MCP サーバーはあなたの権限で動き、実際のアクションを取れます — 信頼できるサーバーだけをインストールし、ツール結果を介したプロンプトインジェクションに注意してください。"]} />

## 理解度チェック

<Quiz title="理解度チェック" questions={[{q: "一文で、MCP とは何ですか？", options: ["新しい Claude のモデル", "AI クライアントが MCP サーバーを介して外部のツールやデータを呼び出せるオープンな標準", "プロンプト用のクラウド専用データベース"], answer: 1, explain: "MCP はオープンな標準であり、AI アプリケーション（クライアント）が、ツール・リソース・プロンプトを公開する MCP サーバーを通じて外部システムに接続できるようにします。"}, {q: "ローカル MCP サーバーの場合、クライアントは通常どうやってそれと対話しますか？", options: ["公開された HTTPS エンドポイント経由", "サブプロセスとして起動し、stdio 経由で JSON-RPC をやり取りすることで", "ファイルを Anthropic にアップロードすることで"], answer: 1, explain: "ローカルサーバーはクライアントによってサブプロセスとして起動されます。両者は stdio（標準入出力）でやり取りします — ネットワークなし、データはあなたのマシンにとどまります。"}, {q: "なぜ MCP サーバーを 1 つ構築すると、ツール横断で報われるのですか？", options: ["各クライアントは独自のカスタムプロトコルを必要とするから", "MCP は多くのクライアントが採用する 1 つのオープンな標準なので、構築したサーバーはそれらを横断して動くから", "サーバーは Claude Desktop の中でしか動かないから"], answer: 1, explain: "MCP はクライアント横断で広く採用されています。オープンな標準に合わせてサーバーを一度作れば、MCP を話す複数のクライアントがそれを使えます。"}, {q: "サーバーをインストールする前に精査する主な理由は何ですか？", options: ["遅いかもしれないから", "MCP サーバーはあなたの権限で動いて実際のアクションを取れる上、ツール結果がプロンプトインジェクションを運びうるから", "サーバーは呼び出しごとに課金されるから"], answer: 1, explain: "ローカル MCP サーバーはあなたの権限で実行され、あなたのマシン上で行動できます。信頼できないサーバー — あるいはツール結果として返される悪意あるコンテンツ — は現実のリスクです。"}]} />

<Flashcards cards={[{front: "MCP を一言で？", back: "AI クライアント（Claude）が MCP サーバーを通じて外部のツールやデータを呼び出せるオープンな標準。"}, {front: "ローカル構成では何がどこで動く？", back: "モデル／頭脳が MCP クライアント。能力はローカル MCP サーバー — あなたのマシン上の小さなプログラムで、クライアントが起動して stdio 経由で対話する。"}, {front: "サーバーは何を公開できる？", back: "ツール（呼び出せるアクション）、リソース（読み取れるデータ）、プロンプト（再利用可能なテンプレート）。Claude に新しいローカル能力を与える主役はツール。"}, {front: "なぜこれが「Claude を頭脳に + ローカルの手足」の相乗効果なのか？", back: "Claude がオーケストレーションし、ローカルサーバーがファイルの読み取り／SQL／スクリプト／ローカルモデル呼び出しをあなたのハードウェア上で行うので、データとアクションがあなたのマシンにとどまる。"}, {front: "ローカルサーバーを Claude Code に追加するには？", back: "claude mcp add <name> -- <サーバーを起動するコマンド> — `--` の後のコマンドはローカルのサブプロセスとして実行され、stdio 経由で対話される。"}, {front: "構築する — 3 つのパーツは？", back: "MCP SDK を使い、型付き入力スキーマを持つ registerTool(...) を呼び、StdioServerTransport を connect する。ツール本体はあなたのローカルコード。"}, {front: "一度作って、どこで再利用？", back: "MCP を話すどんなクライアントでも — MCP は広く採用されているので、サーバーは 1 つのアプリに縛られない。"}, {front: "信頼のルールは？", back: "サーバーはあなたの権限で動いて実際のアクションを取れる。信頼できるものだけをインストールし、ツール結果経由で届くプロンプトインジェクションに用心する。"}]} />

<Callout type="takeaways" items={["MCP は AI クライアントが MCP サーバーを介して外部のツールやデータを呼び出せるオープンな標準 — Anthropic は最初からローカルサーバーのサポートとともに導入した。", "ローカルアーキテクチャはシンプル：MCP クライアント（Claude Code / Desktop）がローカル MCP サーバーをサブプロセスとして起動し、stdio 経由で対話する — データはあなたのマシンにとどまる。", "これが「Claude を頭脳に + ローカルの能力を手足に」する相乗効果：Claude がオーケストレーションし、ローカルサーバー（filesystem、DB、スクリプト、さらにはローカルモデルやエージェント）が手足を提供する。", "サーバーは 1 つのコマンドで追加（claude mcp add ... -- <起動コマンド>）、構築は MCP SDK でツールを登録して stdio トランスポートを接続するだけ。", "MCP は広く採用されているので、あなたが構築したローカルサーバーは多くのクライアントを横断して動く — 一度作れば、どこでも再利用。", "サーバーはあなたの権限で行動する：信頼できるものだけをインストールし、ツール結果を起こりうるプロンプトインジェクションのベクトルとして扱う。"]} />

## 次に

- 日々ターミナルから MCP を使う → [Claude Code: MCP](/docs/claude-code/mcp)
- オーケストレーターとは何か → [Claude Code とは](/docs/claude-code/what-is-claude-code)
- MCP ツールが従うツール呼び出しの形 → [Tool use](/docs/api/tool-use)
- サーバーがラップできるローカルモデルやエージェントを動かす → [ローカル AI エージェント](/docs/models/local-ai-agents)

## ソースと参考資料

- [Model Context Protocol — 公式サイト](https://modelcontextprotocol.io/)
- [MCP のアーキテクチャと概念](https://modelcontextprotocol.io/docs/learn/architecture)
- [MCP サーバーを構築する（公式ガイド）](https://modelcontextprotocol.io/docs/develop/build-server)
- [Model Context Protocol の紹介 — Anthropic](https://www.anthropic.com/news/model-context-protocol)
- [リファレンス MCP サーバー（filesystem、git、fetch、…）](https://github.com/modelcontextprotocol/servers)
- [Model Context Protocol — Wikipedia（概要と採用状況）](https://en.wikipedia.org/wiki/Model_Context_Protocol)

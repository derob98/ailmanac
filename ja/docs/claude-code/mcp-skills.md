# MCP 経由のスキル：サーバーが配信するスキル

> Source: https://derob98.github.io/ailmanac/ja/docs/claude-code/mcp-skills · AILmanac (CC BY 4.0) · last verified 2026-11-30

MCP サーバーはツールだけでなくスキルも提供できるようになりました。Claude Code がスキルをどう命名・承認・ブロックし、問題をどう切り分けるか（v2.1.331+）、io.modelcontextprotocol/skills 拡張が保証すること、そして新しい PreSkillShellCommand フック。

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "スキルがディスク上のフォルダではなく MCP サーバーから届くと何が変わるのかを理解する",
  "MCP スキルを server:skill という名前で呼び出し、コネクタやプラグインのサーバーに付く名前を予測する",
  "1 つのサーバーのスキルをブロック、確認、事前承認する権限ルールを書く",
  "MCP スキルを使えないセッション、モデル、接続を知る — 「表示されない」ときのよくある原因",
  "スキルの読み込み中に実行されるシェルコマンドを PreSkillShellCommand フックで保護する"
]} />

<VerifyNote lastVerified="2026-11-30" source="https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers">
このページの Claude Code に関する事実は、公式ドキュメントの [MCP スキル](https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers)、[スキル](https://code.claude.com/docs/en/skills#skills-from-mcp-servers)、[PreSkillShellCommand フック](https://code.claude.com/docs/en/hooks#preskillshellcommand)、および[変更履歴](https://code.claude.com/docs/en/changelog)（v2.1.332、2026 年 11 月 25 日）によるものです。プロトコルに関する事実は modelcontextprotocol.io の [Skills 拡張の概要](https://modelcontextprotocol.io/extensions/skills/overview) によるものです。MCP スキルは**パブリックベータ**であり、要件と制限は最も変わりやすい部分です。
</VerifyNote>

これまで[スキル](/docs/claude-code/skills)はフォルダでした。`SKILL.md` とスクリプトが `~/.claude/skills/`、プロジェクトの `.claude/skills/`、またはプラグインに置かれていたのです。[MCP サーバー](/docs/claude-code/mcp)は Claude に**ツール**を与えられましたが、そのツールを上手に*使う*ためのノウハウ（チェックリスト、呼び出しの順序、参照ドキュメント）は別に配布し、手作業で同期し続ける必要がありました。

**MCP 経由のスキル**はこのギャップを埋めます。サーバーがツールと並んでスキルも提供できるようになり、ワークフローが、それが説明するサービスと一緒に届きます。Claude Code は v2.1.331 でこれをベータとして追加し、2026 年 11 月 25 日に v2.1.332 のリリースノートに掲載しました。これは公式の MCP 拡張の上に作られているため、Claude だけの仕組みではなく、どの MCP ホストでも実装できます。

## 1 分でわかるプロトコル

拡張は `io.modelcontextprotocol/skills` で、SEP-2640（ステータス：Final）で仕様化され、Skills Over MCP Working Group によって保守されています。2 つのメソッドを追加し、MCP がすでに持っていた 1 つを再利用します。

| メソッド | 役割 |
|---|---|
| `skills/list` | 完全なフロントマターと**ファイルマニフェスト**（各ファイルの URI、SHA-256 ダイジェスト、バイトサイズ）を添えてスキルを一覧する |
| `skills/get` | 一覧に載っていなくても、URI で 1 つのスキルエントリを取得する |
| `resources/read` | `SKILL.md` と補助ファイルを読む — スキルは既存の Resources プリミティブで配信される |

この方法で提供されるスキルも、通常の [Agent Skill](https://agentskills.io/specification)、つまり `SKILL.md` と任意のファイルを含むディレクトリです。サーバーは `skill://` URI を使う**べき**です。あなたにとって最も重要な設計上の選択はマニフェストです。

```mermaid
sequenceDiagram
    participant Model
    participant Host as Host (Claude Code)
    participant Server as MCP server
    Host->>Server: skills/list
    Server-->>Host: names, descriptions, file manifest + digests
    Model->>Host: load "code-review"
    Host->>Host: approval? (mode + rules)
    Host->>Server: resources/read SKILL.md
    Server-->>Host: content
    Host->>Host: verify size + SHA-256 + frontmatter
    Host->>Model: verified instructions, tagged with server origin
```

仕様は、ホストに対して、検証に失敗したコンテンツを拒否すること、ファイルの読み取りをマニフェスト内の URI に限定すること、そして**ファイルが変更・追加・削除されたら保存済みの承認を取り消すこと**を求めています。この最後のルールが、[ラグプル](/docs/security/mcp-tool-poisoning-and-rug-pulls)に対するプロトコルの答えです。サーバーはいつでもスキルを変更できますが、以前のバージョンに与えた承認の下でこっそり変更することはできません。

:::warning[ダイジェストが証明するのは整合性であり、安全性ではない]
SHA-256 が一致しても、サーバーが列挙したバイト列を受け取ったことが証明されるだけです。その指示が信頼できるかどうかについては何も語りません。仕様ははっきり述べています。ホストはスキルの内容を**信頼できない入力**として扱わなければなりません。スキルは Claude にコードを実行させることができます。信頼できるサーバーだけを追加してください。
:::

## Claude Code で MCP スキルを使う

<Steps items={[
  {title: "サポート対象の環境か確認する", body: "Claude Code v2.1.331 以降、Fable モデルまたは Claude Opus 4.8、Sonnet 5、Haiku 5.5 以降、そして Anthropic への直接接続とフィーチャーフラグの取得が有効であること。使えない環境の完全な一覧は次のセクションにあります。"},
  {title: "スキルを見つける", body: "プロンプトで `/` を入力する（ターミナル、VS Code、または Desktop アプリの Code タブ）か、ターミナルまたは VS Code で `/skills` を実行します。MCP スキルは `server:skill` として表示され、自分のスキルは通常の名前のままです。"},
  {title: "実行する", body: "Claude に普通の言葉で頼んでスキルを選ばせるか、名前をコマンドとして入力します。`docs` というサーバーに `pdf` スキルがある場合：`/docs:pdf report.pdf`。自分でコマンドを入力する場合、承認は不要です。"},
  {title: "承認に答える — またはルールを設定する", body: "auto モード（デフォルト）ではプロンプトは出ません。スキルを読み込むかどうかは、内容を読まずに分類器が判断します。Manual または acceptEdits モードではプロンプトが出ます。「Allow this version」を選ぶと、サーバーがスキルのファイルを変更するまでスキップされます。"},
  {title: "表示されない場合はトラブルシューティング", body: "`/status` の Features 行に DISABLE_TELEMETRY のような変数名がないか、サーバーの `/mcp` ページの Protocol 行、そして `claude --debug=mcp` を確認します。"}
]} />

### 名前の付き方

| サーバーの由来 | スキル名 |
|---|---|
| 自分で追加した、`docs` という名前のサーバー | `docs:pdf` |
| "Docs" という名前の claude.ai コネクタ | `claude_ai_Docs:pdf` |
| プラグイン `my-plugin` に同梱された `docs` サーバー | `plugin_my-plugin_docs:pdf` |

サーバー名の部分では、`-` 以外のスペースと句読点は `_` になります。

### ブロック、確認、事前承認のルール

`/permissions` で、または設定ファイルに追加します。例では `docs` という名前のサーバーを使います。

| 目的 | リスト | ルール |
|---|---|---|
| 入力されたコマンドを含め、そのスキルをすべてブロックする | `deny` | `Skill(mcp__docs__*)` |
| `pdf` スキルだけをブロックする | `deny` | `Skill(docs:pdf)` |
| スキル**と**ツールの両方をブロックする | `deny` | `mcp__docs` |
| Claude が読み込むたびに確認する | `ask` | `Skill(mcp__docs__*)` |
| そのスキルのあらゆるバージョンを承認する | `allow` | `Skill(mcp__docs__*)` |

```json title=".claude/settings.json — block one server's skills, prompt for another's"
{
  "permissions": {
    "deny": ["Skill(mcp__scratch__*)"],
    "ask":  ["Skill(mcp__docs__*)"]
  }
}
```

つまずきやすい点が 3 つあります。

- **`ask` ルールはどのモードよりも優先されます。** `ask` ルールがあると、auto や `bypassPermissions` モードでも、Claude はスキルを読み込むたびに承認が必要です。
- **`allow` が効くのは一部の場所だけです。** ユーザー設定または管理設定に置いてください。ユーザーまたはローカルスコープで追加されたサーバーと管理対象サーバーは対象ですが、コネクタ、`.mcp.json` のサーバー、プラグインのサーバーは**対象外**です。スキル名に対する `allow` ルールでもプロンプトは省略できません。ルールはサーバーに設定してください。
- **Deny はリソースの読み取りを止めません。** `deny` ルールがあっても、サーバーからの通常のリソース読み取りは機能します。許可されたスキルの補助ファイルを含め、あらゆるサーバーのリソースを Claude が読めないようにするには、`ReadMcpResourceTool` を deny します。

ディスク上のスキルとのもう 1 つの違い：MCP スキルには **`allowed-tools` の付与がありません**。フロントマターに何が書かれていても、そのツール呼び出しは通常の権限を通ります。

## MCP スキルが「表示されない」理由

これはベータで最も混乱を招くところです。次のいずれかに当てはまる場合、MCP スキルは**サポートされません**。

| カテゴリ | 非対応 |
|---|---|
| セッション | クラウドセッション、`claude -p`、`claude remote-control` のサーバーモード、GitHub Actions、Agent SDK |
| Desktop アプリのサーバー | コネクタ、Desktop 拡張機能、`claude_desktop_config.json` のサーバー |
| 接続 | クラウドプロバイダー、カスタムの `ANTHROPIC_BASE_URL`、`apiKeyHelper`、`ANTHROPIC_AUTH_TOKEN` |
| コンプライアンス | HIPAA やゼロデータ保持などの設定がある組織（コネクタの場合は、顧客管理の暗号化キーも） |

プランとログインによる違い：

- **Pro、Max、Ultra で `/login`** — 有効。
- **Team または Enterprise で `/login`** — 組織が有効にするまで無効（Owner がコネクタ向けに **Skills over MCP** を有効にします。その他のサーバーは、管理設定で `disableDirectMcpSkills: false`）。
- これらのプランのいずれかの**長期トークン** — 有効。
- **API キーまたは Console ログイン** — 順次展開中（展開が届くまで無効）。トークン、キー、Console ログインでは claude.ai コネクタが読み込まれないため、スキルを提供できるのはその他の MCP サーバーだけです。

最初の表は、MCP スキルが今のところ**対話型**の機能であることを意味します。ヘッドレスの `claude -p` パイプラインからは見えません。無人ジョブがスキルに依存する場合は、代わりにリポジトリ内のファイルまたはプラグインとして配布してください。

その他の制限：サーバーごとに表示されるスキルは最大 100 個。スキャン対象のスキルは、テキストファイル 1 つあたり 100 KB、スキル全体で 400 KB まで。アーカイブやその他の非対応バイナリ（WebP や OTF など）を含むスキルは読み込まれません。サーバーは MCP リビジョン 2026-07-28 以降をサポートしている必要があります（[MCP 2026-07-28: Stateless](/docs/api/mcp-2026-07-28-stateless) を参照）。また、起動に 3 秒以上かかる stdio サーバーは、`npx` 経由ではなくインストール済みのプログラムとして起動してください。

### 何を誰がスキャンするか

Anthropic は、**claude.ai で追加するサードパーティの Directory コネクタ**のスキルと、Enterprise 組織が「Skill and plugin security scanning」を有効にしている間の**カスタムコネクタ**のスキルをスキャンします。バージョンはスキャンに合格して初めて読み込まれます。Anthropic は、`claude mcp add` で追加した Directory サーバーを含め、その他のサーバーのスキルは**スキャンしません**。それらの審査はあなたの役割です。[Vetting Agent Skills You Install](/docs/security/vetting-agent-skills) を参照してください。

## スキルのシェルコマンドを守る：PreSkillShellCommand

スキルには**インジェクトされたコマンド**を含められます。インラインの `` !`git status` `` や、```` ```! ```` で始まるフェンスブロックがそれで、スキルの*読み込み*中に実行され、その出力がプロンプトに入ります。新しいフックが解決する落とし穴はここです。**`PreToolUse` フックはインジェクトされたコマンドでは発火しません。** Claude 自身の Bash 呼び出し向けに書いたガードは、それらを一度も見ていなかったのです。

`PreSkillShellCommand`（v2.1.332+）は、各インジェクトコマンドの前に、そのコマンドに対する権限チェックの後で実行され、`bypassPermissions` モードでも動作します。**ブロックしかできません**。承認や書き換えはできません。強化するには、ドキュメントのレシピに従います。

```json title=".claude/settings.json (macOS/Linux)"
{
  "hooks": {
    "PreSkillShellCommand": [
      {
        "matcher": "Bash|PowerShell",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.sh",
            "args": [],
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

- **マッチャー `Bash|PowerShell`** は、インジェクトコマンドを実行する両方のツールをカバーします。
- **非同期でない `command`、`http`、`mcp_tool` フック。** このイベントでは `prompt` や `agent` フックは実行できず、Claude Code は一致するすべてのコマンドをブロックします。
- **スキル自身のフロントマターではなく、設定またはプラグインで定義します。** セッションでのスキルの初回読み込み時、サブエージェント内、フォークされたスキルでは、スキル自身のフロントマターのフックは適用されません。
- **`onFailure: "block"`** にして、クラッシュやタイムアウトしたフックがコマンドを素通りさせないようにします。
- **スクリプトは `PreToolUse` にも残します。** auto モードでは、承認が必要なコマンドは読み込み時に実行されません。Claude が後で通常のツール呼び出しとして実行することがあり、その場合に発火するのはこのイベントではなく `PreToolUse` です。

フックの入力には `command_name`（読み込み中のスキル）、`command_source`（`userSettings`、`projectSettings`、`plugin`、`builtin` など）、`invoked_by`（`user`、`claude`、`other`）が追加されます。exit 2 または `permissionDecision: "deny"` を返すと、スキルは読み込まれますが、Claude は出力の代わりに `[not run: blocked by hook: <reason>]` を読みます。`continue: false` を返すと、スキル全体の読み込みを止められます。

:::caution[追加する前にアップデートを]
Claude Code v2.1.331 以前は、このフックを呼び出さずにインジェクトコマンドを実行します。さらに、このフックを指定した設定ファイルがあると、対話セッションの開始のたびに `Unknown hook event` の警告が出ます。先にアップグレードしてください。チーム全体に強制するには `requiredMinimumVersion` 設定を使います。スキルにシェルコマンドを一切実行させたくない場合は、管理設定で `"disableSkillShellExecution": true` にすると、プレースホルダーに置き換えられます（組み込みスキルと管理対象スキルは対象外）。
:::

ドキュメントが勧める方法で安全にテストします。下の 1 行だけを含む `.claude/skills/hook-test/SKILL.md` を作成し、`/hook-test` と入力します。`echo` は何も削除しません。`rm` をブロックするスクリプトがインストールされていれば、`Not run in /hook-test` という行が表示されるはずです。

<PromptCard title=".claude/skills/hook-test/SKILL.md の内容">{"!`echo 'rm -rf'`"}</PromptCard>

## Claude 以外：ほかに対応しているのは誰か

これは MCP 拡張なので、スキルを提供するサーバーは特定のアシスタントに縛られません。コミュニティが保守する[拡張サポートマトリクス](https://modelcontextprotocol.io/extensions/client-matrix)で、どのホストが実装しているかを追跡できます。このページを検証した時点では、**ChatGPT** が*部分的*サポートとして載っており、MCP Inspector（サーバーのスキルを検証できる）や fast-agent などのツールも挙がっていました。サポートは急速に進んでいます。このページを含め、固定的な一覧を信じるのではなく、マトリクスを確認してください。自分で作るには、[ext-skills 仕様](https://github.com/modelcontextprotocol/ext-skills)から始め、[Build Your First MCP Server](/docs/walkthroughs/first-mcp-server) も参照してください。

## よくある間違い

- **CI で MCP スキルを期待する。** `claude -p`、GitHub Actions、Agent SDK では使えません。パイプライン用のスキルはリポジトリに置きましょう。
- **`PreToolUse` のガードに頼る。** スキルの読み込み時のシェルコマンドは見えません。`PreSkillShellCommand` も追加してください。
- **コネクタに `allow` を書く。** `allow` ルールはコネクタ、`.mcp.json` のサーバー、プラグインのサーバーをカバーしません。
- **すべてのサーバーで「スキャンに合格した」を信じる。** スキャンされるのは特定のコネクタだけで、`claude mcp add` のサーバーはされません。
- **一度の承認が永遠に続くと考える。** 「Allow this version」は文字どおりの意味です。スキルのファイルが変更されると、プロンプト（または分類器）が戻ってきます。

<Quiz questions={[
  {q: "PreToolUse フックで `rm -rf` をブロックしています。あるスキルの SKILL.md に、`rm -rf` を実行する `!` のインジェクトコマンドが含まれています。v2.1.332 の新しいフックを設定する前は、何が起きますか？", options: ["PreToolUse がいつもどおりブロックする", "PreToolUse はインジェクトコマンドでは発火しないため、そのフックでは捕捉されない", "Claude Code ではインジェクトコマンドは実行されない", "スキルが読み込みを拒否する"], answer: 1, explain: "フックのドキュメントには、PreToolUse フックはインジェクトコマンドでは発火しないと書かれています。だから PreSkillShellCommand が存在します。（権限ルールは引き続きチェックされます。）"},
  {q: "`docs` というサーバーが、\"Docs\" という claude.ai コネクタから来ています。その `pdf` スキルの名前は何ですか？", options: ["docs:pdf", "mcp__docs__pdf", "claude_ai_Docs:pdf", "plugin_docs:pdf"], answer: 2, explain: "コネクタのサーバーにはプレフィックスが付きます：claude_ai_Docs:pdf。自分で追加したサーバーなら docs:pdf です。"},
  {q: "あるスキルを「Allow this version」で承認しました。その後、サーバーが補助ファイルの 1 つを編集しました。何が起きますか？", options: ["何も起きない — 承認はスキル名に対して有効", "新しいバージョンを承認するまで、承認は適用されなくなる", "スキルが永久にブロックされる", "Claude Code が古いキャッシュのコピーをこっそり読み込む"], answer: 1, explain: "Claude Code の承認は、サーバーがスキルのファイルを変更するまで続きます。また MCP 仕様は、ファイルの変更・追加・削除によって永続化された承認を取り消すことを求めています。"}
]} />

<Callout type="takeaways" items={[
  "MCP サーバーは、公式拡張 io.modelcontextprotocol/skills（SEP-2640、Final）を通じて、ツールと並んでスキルを提供できるようになった",
  "Claude Code ではパブリックベータ（v2.1.331+）で、server:skill という名前、対話型のみ — claude -p、GitHub Actions、Agent SDK では使えない",
  "サーバーごとに Skill(mcp__name__*) ルールで制御する。ask ルールは auto や bypass モードでも確認を求める",
  "承認は正確なファイルマニフェストに結び付いている — どんな変更でも再び確認される",
  "PreToolUse はスキルの読み込み時のシェルコマンドを見られなかった。PreSkillShellCommand（v2.1.332+）ならブロックできる"
]} />

## 次へ

- [Vetting Agent Skills You Install](/docs/security/vetting-agent-skills) — どこから来たスキルでも、信頼する前に何を読むべきか
- [フック](/docs/claude-code/hooks) — このイベントが組み込まれるフックのライフサイクル全体
- [MCP Tool Poisoning & Rug Pulls](/docs/security/mcp-tool-poisoning-and-rug-pulls) — マニフェストの固定が和らげようとしている攻撃の種類

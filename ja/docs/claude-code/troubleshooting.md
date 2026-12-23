# Claude Code のトラブルシューティング

> Source: https://derob98.github.io/ailmanac/ja/docs/claude-code/troubleshooting · AILmanac (CC BY 4.0) · last verified 2026-12-21

フリーズ、高メモリ使用、検索の不具合、コンパクションのスラッシング、ターミナルの文字化けを、症状から解決策へ。

<LevelBadge level="intermediate" />

<Callout type="objectives" items={["症状表を使って、Claude Code のあらゆる問題を一手で解決策にたどり着かせる", "手作業でデバッグする前に、セットアップの問題の大半を解決する 2 つの診断コマンドを実行する", "原因がプラグイン、MCP サーバー、フックのどれなのかを切り分ける", "代表的な 4 つの実行時障害（高メモリ、フリーズ、コンパクションのスラッシング、検索が何も見つけない）を直す", "バグ報告を出す前に、適切な証拠を集める"]} />

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
このページのコマンド、フラグ、環境変数は、Claude Code 公式のトラブルシューティング文書で確認済みです。診断機能はリリースごとに変わります。正確なフラグに頼る前に、公式文書で確認してください。
</VerifyNote>

## 大きな考え方

Claude Code の問題はほぼすべて 2 種類のどちらかで、直し方はまったく違います。

- **セットアップが間違っている** — プラグイン、MCP サーバー、フック、設定ファイル、見つからないバイナリ。直すのは*設定*です。
- **セッションに負荷がかかっている** — コンテキストウィンドウが満杯、巨大なファイルでメモリが膨らんだ、ターミナルが描画できない。直すのは*衛生管理*です。

どちらなのかを推測するところで、人は午後を丸ごと失います。下の表なら推測は要りません。

:::tip[別の種類の「おかしさ」？]
このページは**ツール**の不調（起動しない、フリーズする、検索が何も見つけない）を扱います。**モデル**の不調（事実をでっち上げた、指示を忘れた、妥当な依頼を断った）は別のページです: [Claude はなぜそうしたのか？](/docs/contribute/troubleshooting)
:::

## まずここから: 症状 → 行き先

自分の症状を探してください。ページの残りは読まなくて構いません。

| 症状 | 行き先 |
|---|---|
| `command not found`、インストール失敗、`EACCES`、PATH や TLS のエラー | [公式: インストールとログイン](https://code.claude.com/docs/en/troubleshoot-install) |
| ログインのループ、OAuth エラー、`403 Forbidden`、「organization disabled」 | [公式: ログインと認証](https://code.claude.com/docs/en/troubleshoot-install#login-and-authentication) |
| 設定が反映されない、フックが動かない、MCP サーバーが読み込まれない | 下の[設定を切り分ける](#設定を切り分ける) |
| `API Error: 5xx`、`529 Overloaded`、`429`、バリデーションエラー | [エラーとレート制限](/docs/api/errors-and-rate-limits) |
| `model not found` / "you may not have access to it" | [現行モデルと料金](/docs/whats-new/models-and-pricing) |
| VS Code や JetBrains が Claude を検出しない | [IDE 連携](/docs/claude-code/ide-integrations) |
| CPU やメモリの使用量が高い | 下の[メモリと CPU](#メモリと-cpu) |
| ハング、フリーズ、応答なし | 下の[ハングとフリーズ](#ハングとフリーズ) |
| `Autocompact is thrashing` | 下の[コンパクションのスラッシング](#コンパクションのスラッシング) |
| 検索、`@file`、エージェント、スキルがファイルを見つけない | 下の[検索が何も見つけない](#検索が何も見つけない) |
| IDE のターミナルで四角、にじみ、誤ったグリフが出る | 下の[ターミナルの文字化け](#ターミナルの文字化け) |

## 最初に実行する 2 つのコマンド

手作業でデバッグする前に、組み込みのチェックアップを実行してください。インストール、設定、拡張機能、コンテキスト使用量を診断し、確認後に適用できる修正を提案します。

<Steps items={[{title: "セッション内からチェックアップを実行する", body: "/doctor（エイリアスは /checkup）が、インストール、設定、拡張機能、コンテキスト使用量を調べ、適用できる修正を提案します。これだけでセットアップの不具合の大半が解決します。"}, {title: "Claude Code がそもそも起動しないなら、シェルから実行する", body: "claude doctor は、セッションの外から同じチェックアップを行います。壊れた設定が、それを診断するツールを妨げることはありません。"}, {title: "ツールやコネクタが怪しいなら、MCP を別に確認する", body: "/mcp は、設定済みのすべての MCP サーバーの現在の状態を表示します。サーバーが誤動作しているのではなく、読み込みに失敗したのかを見分ける最速の方法です。"}]} />

<PromptCard title="壊れたセットアップを診断する">{`# inside a session
/doctor

# if the session won't start at all
claude doctor

# check MCP server status
/mcp`}</PromptCard>

## 設定を切り分ける

設定が反映されない、フックが動かない、あるいは単に何かが*おかしい*とき、問うべきは「何が壊れているか」ではなく、**自分のカスタマイズのどれが壊れているか**です。答えを出すには、すべてを一度に外します。

`--safe-mode` は、あらゆるカスタマイズを無効にして Claude Code を起動します。プラグインなし、MCP サーバーなし、フックなしです。

<PromptCard title="クリーンな設定でテストする">{`claude --safe-mode`}</PromptCard>

これではっきりした二択の結果が得られます。

```mermaid
flowchart TD
  A[Problem appears in normal mode] --> B{Still there in --safe-mode?}
  B -->|Yes| C[Not your config.<br/>It's Claude Code, the model, or your environment]
  B -->|No| D[One of your customizations causes it.<br/>Re-enable them one at a time]
  D --> E[Plugin? MCP server? Hook?]
```

カスタマイズが原因とわかったら、二分探索します。問題が再発するまで、グループ単位で再び有効にしていきます。原因になりやすい順におよそ、[MCP サーバー](/docs/claude-code/mcp)、[フック](/docs/claude-code/hooks)、[プラグイン](/docs/claude-code/plugins-marketplaces)、[設定](/docs/claude-code/settings)です。

<Callout type="tip" items={["--safe-mode は、明らかな故障だけでなく、原因不明の遅さにも最初に試すべき手です。おしゃべりな MCP サーバーは、どちらの原因としても非常によくあります。"]} />

## メモリと CPU

Claude Code はほとんどの環境で動作しますが、大きなコードベースでは実際にかなりのリソースを消費することがあります。コストの低い順に並べてあるので、上から順に試してください。

<Steps items={[{title: "こまめにコンパクトする", body: "/compact を実行してコンテキストを縮めます。セッションが重くなる最も一般的な原因は、膨れ上がったコンテキストウィンドウです。/docs/claude-code/context-management を参照してください。"}, {title: "大きな作業の合間に再起動する", body: "無関係な作業に移るときは Claude Code を閉じて再起動し、1 つのプロセスに午後いっぱいの状態を溜め込ませないようにします。"}, {title: "大きなビルドディレクトリを隠す", body: "ビルド出力、キャッシュ、vendor した依存関係を .gitignore に追加し、検索や読み込みの対象にそもそも入らないようにします。"}, {title: "自分のカスタマイズを除外する", body: "claude --safe-mode で再起動します。使用量が下がるなら、原因はプラグイン、MCP サーバー、フックのどれかです。そこから二分探索してください。"}, {title: "それでもメモリが高いなら、証拠を取る", body: "/heapdump を実行すると、JavaScript ヒープのスナップショットとメモリの内訳が ~/Desktop（Desktop フォルダのない Linux ではホームディレクトリ）に書き出されます。コマンドメニューには表示されないので、完全な名前を入力してください。"}]} />

セッションのヒープが 2.5GB を超えると、Claude Code はメモリ使用量の重大警告を表示します。対処は、再起動して `claude --continue` を実行することです。会話は新しいプロセスで再開されます。フルスクリーン描画でない場合は、`/compact` でもメモリが解放されます。使用量が 2.5GB を下回ると警告は消えます。

`/heapdump` の内訳には、常駐セットサイズ、JS ヒープ、配列バッファ、計上されないネイティブメモリが載ります。この区分が役に立つ部分で、増えているのが JavaScript オブジェクトなのか、その下のネイティブコードなのかがわかります。メモリを保持しているものを調べるには、`.heapsnapshot` ファイルを Chrome DevTools の **Memory → Load** で開きます。

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
`/heapdump` は `<session-id>.heapsnapshot` と `<session-id>-diagnostics.json` を `~/Desktop` に書き出します。Desktop フォルダのない Linux ではホームディレクトリになります。メモリの問題を報告するときは、`-diagnostics.json` ファイル**だけ**を添付してください。`.heapsnapshot` には、会話全体や認証情報を含む、プロセス内のすべての文字列が入っています。公開の issue には絶対に投稿しないでください。
</VerifyNote>

## ハングとフリーズ

Claude Code が応答しなくなったら:

<Steps items={[{title: "実行中の操作をキャンセルする", body: "Ctrl+C を押します。セッションを終了させずに、実行中のものを中断します。"}, {title: "それでも応答しないなら、ターミナルを終了する", body: "ターミナルを閉じて再起動します。乱暴に感じますが、そうではありません。"}, {title: "中断したところから再開する", body: "同じディレクトリで claude --resume を実行します。再起動しても会話は失われません。トランスクリプトはプロセスより長く残ります。"}]} />

<Callout type="tip" items={["長い会話を失う不安があるから、人はハングを待ってしまいます。待たないでください。同じディレクトリで claude --resume を実行すれば、セッションが戻ってきます。"]} />

## コンパクションのスラッシング

このエラーは不穏に見えますが、実際には*保護機能*です。

```
Autocompact is thrashing: the context refilled to the limit...
```

これは、自動コンパクションが**成功した**あと、ファイルまたはツールの出力がコンテキストウィンドウ全体を即座に埋め直す、ということが何度も続けて起きたという意味です。進展しないループで API 呼び出しを無駄にしないよう、Claude Code は再試行をやめます。

原因はほぼ必ず、1 つの巨大なものを丸ごと読んでいることです。状況に合った対処を選んでください。

| 状況 | 対処 |
|---|---|
| 巨大な 1 ファイルが原因 | ファイル全体ではなく、行範囲か 1 つの関数だけを読むよう Claude に頼む |
| コンテキストに、もう要らない大きな出力がある | それを捨てるフォーカスを付けて `/compact` する |
| その大きな読み込みが本当に必要 | [サブエージェント](/docs/claude-code/subagents)に移し、別のコンテキストウィンドウを消費させる |
| 1M コンテキストのモデルで `/autocompact` が `auto (400k tokens)` と表示する | `/autocompact 1M` で自動コンパクトのウィンドウを広げ、プロンプトを送り直す |
| それ以前の会話はもう関係ない | `/clear` |

<PromptCard title="不要な部分を捨てるフォーカス付きでコンパクトする">{`/compact keep only the plan and the diff`}</PromptCard>

サブエージェントの選択肢は忘れられがちですが、たいてい最善です。サブエージェントは巨大なファイルを*自分の*コンテキストで読み、結論だけをあなたのコンテキストに返します。[コンテキスト管理](/docs/claude-code/context-management)と[サブエージェント](/docs/claude-code/subagents)を参照してください。

## 検索が何も見つけない

検索ツール、`@file` メンション、カスタムエージェント、カスタムスキルが、存在するとわかっているファイルを見つけない場合、同梱の `ripgrep` バイナリがおそらくお使いのシステムで動作できません。対処は、お使いのプラットフォームの `ripgrep` をインストールし、それを使うよう Claude Code に伝えることです。

<Steps items={[{title: "お使いのプラットフォーム用の ripgrep をインストールする", body: "macOS: brew install ripgrep — Ubuntu/Debian: sudo apt install ripgrep — Alpine: apk add ripgrep — Arch: pacman -S ripgrep — Windows: winget install BurntSushi.ripgrep.MSVC"}, {title: "同梱のバイナリを使わないよう Claude Code に伝える", body: "環境に USE_BUILTIN_RIPGREP=0 を設定します。この手順がないと、ripgrep をインストールしても何も変わりません。"}, {title: "確認する", body: "失敗していた検索や @file メンションをやり直します。それでも空なら /doctor を実行してください。"}]} />

<PromptCard title="macOS で検索を直す">{`brew install ripgrep
export USE_BUILTIN_RIPGREP=0`}</PromptCard>

### WSL の例外

WSL で検索結果が不完全なとき、原因はたいてい壊れたバイナリでは**ありません**。Windows と Linux のファイルシステムの境界をまたいで読むとディスク性能が落ちるため、検索の一致件数が期待より少なくなります。検索は動作していますが、成果が少ないのです。

<Callout type="warning" items={["WSL では、結果が不完全なときでも claude doctor は検索を OK と報告します。チェックアップが緑でも、この問題は否定できません。それが診断を難しくしている点です。"]} />

対処は 3 つあり、おすすめ順です。プロジェクトを `/mnt/c/` ではなく Linux のファイルシステム（`/home/`）に移す。WSL を介さず Windows 上でネイティブに Claude Code を実行する。スキャンされるファイルが減るよう検索を絞る。たとえば「認証コードを探して」より「auth-service パッケージで JWT 検証ロジックを検索して」のほうが効きます。

## ターミナルの文字化け

VS Code、Cursor、Devin Desktop の統合ターミナルで、文字が四角、にじみ、誤ったグリフとして表示されるのは、フォントや文字コードではなく **GPU レンダラー**の問題です。

<PromptCard title="IDE ターミナルの文字化けを直す">{`/terminal-setup`}</PromptCard>

これは `terminal.integrated.gpuAcceleration` を `"off"` に設定します。エディタの設定で手動で設定してウィンドウを再読み込みしても、結果は同じです。

## 大きな表が途中で切られる

200 行を超える Markdown の表は、最初の 200 行のあとに `… N more rows not shown` という行が付いて表示されます。これは**表示上の上限にすぎません**。表全体は会話に残っており、`/copy` はすべての行をコピーします。ターミナルでは読み切れないほど大きな表は、Claude にファイルへ書き出してもらってください。

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
200 行の表示上限は Claude Code v2.1.208 で導入されました。それ以前はすべての行が描画されていたため、非常に大きな表を含むセッションを再開すると、再描画中に止まることがありました。
</VerifyNote>

## よいバグ報告の書き方

ここに当てはまるものがなければ報告してください。ただし、証拠を添えて。「遅い」だけの報告では何も進みません。`/heapdump` の内訳と `--safe-mode` の結果が付いた報告は、直ります。

<Steps items={[{title: "/doctor と /mcp を実行する", body: "チェックアップの出力と、実際に読み込まれている MCP サーバーを記録します。報告されるバグの半分は、ここで答えが出ます。"}, {title: "--safe-mode で何か変わるかを記録する", body: "この一点で、メンテナは Claude Code を見るべきか、あなたのカスタマイズを見るべきかがわかります。報告の中で最も価値のある 1 行です。"}, {title: "リソースの問題には成果物を添付する", body: "メモリの問題では、/heapdump が書き出した -diagnostics.json ファイルだけを添付します。.heapsnapshot は非公開にしてください。会話全体と、メモリ内にある認証情報が含まれています。"}, {title: "送信する", body: "Claude Code 内で /feedback を使うと、Anthropic に直接報告できます。先に github.com/anthropics/claude-code で既知の問題がないか確認してもかまいません。"}]} />

<Callout type="takeaways" items={["まず /doctor（エイリアス /checkup）を実行する。セッションが起動しないなら、シェルから claude doctor を実行する。インストール、設定、拡張機能、コンテキスト使用量を診断し、修正を適用できる。", "claude --safe-mode はすべてのカスタマイズを一度に無効にする。それでも問題が残るかどうかは、集められる最も有益な事実である。", "高メモリ: /compact、作業の合間の再起動、ビルドディレクトリを .gitignore、次に --safe-mode、最後に証拠として /heapdump。", "ハングは会話の消失ではない。Ctrl+C、ターミナルの再起動、同じディレクトリで claude --resume。", "オートコンパクトのスラッシングは、1 つの巨大な読み込みがウィンドウを埋め直しているということ。分割して読む、フォーカス付きで /compact する、またはサブエージェントに読み込みを任せる。", "検索が何も見つけないのは、たいてい同梱の ripgrep が動作できないから。お使いのプラットフォームの ripgrep をインストールし、かつ USE_BUILTIN_RIPGREP=0 を設定する。WSL ではファイルシステム境界の性能低下が原因で、claude doctor は検索を OK と報告し続ける。"]} />

<Quiz title="理解度チェック" questions={[{q: "フックが動かず、設定も無視されているようです。最も有益な確認は何ですか？", options: ["Claude Code を再インストールする", "claude --safe-mode を実行して、問題が残るかを確かめる", "CLAUDE.md を削除する"], answer: 1, explain: "--safe-mode はすべてのカスタマイズを一度に無効にします。問題が消えるなら、原因はプラグイン、MCP サーバー、フックのどれかで、二分探索できます。残るなら、原因はあなたの設定ではありません。それを知ることも同じくらい有益です。"}, {q: "Claude Code が作業の途中でハングし、Ctrl+C も効きません。ターミナルを閉じました。会話はどうなりますか？", options: ["失われる。だからハングは待つべきだ", "残る。同じディレクトリで claude --resume を実行する", "先に /compact を実行していた場合にだけ保存される"], answer: 1, explain: "再起動しても会話は失われません。同じディレクトリで claude --resume を実行すればセッションに戻れます。トランスクリプトを失う不安こそ、人が不必要にハングを待ってしまう理由です。"}, {q: "'Autocompact is thrashing: the context refilled to the limit...' と表示されました。実際に何が起きましたか？", options: ["コンパクションが失敗し、コンテキストが壊れた", "コンパクションは成功したが、ファイルまたはツールの出力がウィンドウを何度も続けて即座に埋め直した", "プランのトークンを使い切った"], answer: 1, explain: "コンパクションは成功し、その後に巨大な何かがコンテキストを繰り返し埋め直しました。進展しないループで API 呼び出しを無駄にしないよう、Claude Code は再試行をやめます。巨大な読み込みを直してください: 分割する、フォーカス付きで /compact する、サブエージェントに移す。"}, {q: "@file メンションが何も見つけなかったので brew で ripgrep をインストールしましたが、検索はまだ壊れています。何を見落としましたか？", options: ["マシンを再起動する必要がある", "同梱のバイナリではなく自分のバイナリを Claude Code に使わせるため、USE_BUILTIN_RIPGREP=0 も設定する必要がある", "brew は誤ったバージョンをインストールする。apt を使う"], answer: 1, explain: "ripgrep をインストールしただけでは何も変わりません。動作できなかった同梱のバイナリではなくプラットフォームのバイナリを使うよう Claude Code に伝えるため、環境に USE_BUILTIN_RIPGREP=0 を設定する必要があります。"}, {q: "WSL で検索の一致件数が期待より少ないのに、claude doctor は検索を OK と報告します。何が起きていますか？", options: ["doctor が嘘をついている。ripgrep のバイナリが壊れている", "Windows と Linux のファイルシステム境界をまたぐ読み込みにディスクの性能低下があり、検索は動作しつつも成果が少なくなる", "プロジェクトが大きすぎてインデックスできない"], answer: 1, explain: "WSL では、ファイルシステムをまたぐ読み込みの性能低下により、ネイティブなファイルシステムより検索結果が少なくなります。検索自体は機能するので doctor は OK と報告し、それが発見を難しくしています。プロジェクトを /home/ に移す、Windows 上でネイティブに実行する、またはより絞った検索をしてください。"}]} />

## 次へ

- [claude CLI: 結果を変えるフラグ](/docs/claude-code/cli-flags) — `--safe-mode`、`--bare`、`--restricted` の違いと、それぞれが何を切り分けるか
- [Claude はなぜそうしたのか？](/docs/contribute/troubleshooting) — ツールではなく*モデル*の挙動のトラブルシューティング
- [コンテキスト管理](/docs/claude-code/context-management) — `/compact` と `/clear` の違い、セッションを軽く保つ方法
- [エラーとレート制限](/docs/api/errors-and-rate-limits) — API の `429`、`529`、リトライ戦略
- [MCP のトークンコスト](/docs/claude-code/mcp-token-cost) — 接続したサーバーが静かに問題の原因になっているとき

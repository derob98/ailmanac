# Claude Code Review:PRレビュー、REVIEW.md、/code-review

> Source: https://derob98.github.io/ailmanac/ja/docs/claude-code/code-review · AILmanac (CC BY 4.0) · last verified 2026-12-07

Claudeがプルリクエストをレビューする方法:マネージドのCode Review、ローカルの/code-review、ultrareviewの違い、nitを減らし実際に守られるREVIEW.mdの書き方、コメントコマンド、CIからのマージ制御、レビュー費用を予測可能に保つ方法。

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Claudeのレビューを受ける正しい方法を選ぶ:マネージドのCode Review、ローカルの/code-review、ultrareview、自分のCI",
  "重大度を調整し、nitに上限を設け、生成ファイルを飛ばすREVIEW.mdを書き、黙って無視される理由も理解する",
  "@claude reviewのコメントコマンドでプルリクエストからレビューを操作する",
  "「判定なし」を「バグなし」と取り違えずに、スクリプトでImportantの指摘をもとにマージを制御する",
  "自動レビューを展開する前に費用を見積もり、上限を設ける"
]} />

<VerifyNote lastVerified="2026-12-07" source="https://code.claude.com/docs/en/code-review">
このページの事実は、Claude Codeの公式ドキュメントに基づきます:[Code Review](https://code.claude.com/docs/en/code-review)、[Customize Code Review](https://code.claude.com/docs/en/code-review-customize)、[Read and request reviews on a pull request](https://code.claude.com/docs/en/code-review-pull-requests)、[Code Review costs and usage](https://code.claude.com/docs/en/code-review-costs)、[Review locally with /code-review](https://code.claude.com/docs/en/code-review-local)、[Claude Codeのchangelog](https://code.claude.com/docs/en/changelog)(v2.1.334、2026年12月1日)。プラン、制限、フラグは頻繁に変わるため、展開前に再確認してください。
</VerifyNote>

多くのリポジトリで、コードのかなりの部分をエージェントが書くようになり、ボトルネックはレビューに移りました([なぜ重要か](/docs/frontiers/the-verification-bottleneck))。Anthropicはほぼ同じ名前の**2つの異なるレビュアー**を提供しており、これを混同することが「ルールが無視される」の最も多い原因です。

- **Code Review**(マネージドサービス):GitHubのプルリクエストをAnthropicのインフラでレビューし、インラインコメントを投稿します。TeamとEnterpriseプラン向けで、Ownerが有効にします。
- **`/code-review`**(スラッシュコマンド):どのプランでも、自分のClaude Codeセッション内でブランチをレビューします。`/review`はエイリアスです。

2つは**読む指示ファイルが異なり**、課金も報告方法も異なります。このページではultrareviewと自分のCIも含めて並べて比較し、そのあとチームがつまずく部分、`REVIEW.md`を詳しく見ます。

## どのレビュアーを使うべきか

| 選択肢 | 開始のきっかけ | 実行場所 | 利用できる人 | 読むもの |
|---|---|---|---|---|
| **Code Review**(マネージド) | PRのオープン/プッシュ(リポジトリ設定による)、または`@claude review`コメント | Anthropicのインフラ | Ownerが有効にしたGitHub上のTeam・Enterprise組織 | `CLAUDE.md` + `REVIEW.md` |
| **`/code-review`** | 自分で入力(またはClaudeにレビューを依頼) | 自分のClaude Codeセッション | 誰でも、どのプランでも | `CLAUDE.md`(下のREVIEW.mdの注を参照) |
| **Ultrareview**(`/code-review ultra`) | Claude Codeから開始 | クラウドのサンドボックス | claude.aiへのサインインが必要 | デフォルトブランチと比較した自分のブランチ |
| **CI内のClaude** | パイプラインのイベント | 自分のランナー | APIキーやクラウド認証情報を持つ人 | ワークフローが渡すもの |
| **自作のレビュアー** | 自分かClaudeが[サブエージェント](/docs/claude-code/subagents)や[スキル](/docs/claude-code/skills)を呼び出す | Claude Codeが動くどこでも | 作った人なら誰でも | 与えたもの |

表から導ける目安:**プッシュ前は`/code-review`、プッシュ後はCode Review。** ローカルコマンドは、自分のコンテキストで安く直せるうちにバグを捕まえます。マネージドサービスは、すべてのPRが通る共有の一貫した関門です。

:::caution[どこでも使えるわけではありません]
マネージドサービスは、Zero Data RetentionやHIPAA構成の組織では利用できず、AnthropicのBAAの対象外で、顧客管理の暗号鍵にはまだ対応していません。UltrareviewはAmazon Bedrock、Google CloudのAgent Platform、Microsoft Foundryでは利用できず、そこでは`/code-review ultra`はローカルレビューに切り替わります。どちらかを前提に計画する前に、公式の提供状況を確認してください。
:::

## マネージドレビューの仕組み

```mermaid
flowchart LR
    PR["Pull request<br/>opened / pushed / @claude review"] --> F["Find<br/>several agents read the diff<br/>+ surrounding code in parallel"]
    F --> V["Verify<br/>candidate findings checked<br/>against the code"]
    V --> R["Rank<br/>deduplicate + sort<br/>by severity"]
    R --> P["Post<br/>inline comments, summary,<br/>'Claude Code Review' check run"]
    RM["REVIEW.md + CLAUDE.md<br/>(from the base/default branch)"] -.-> F
    RM -.-> V
    RM -.-> R
```

このパイプラインの4つの性質が、使い方を左右します。

- **読むだけで実行しません。** レビューは差分と周辺コードから行われ、何もビルドも実行もしません。振る舞いを証明するのは今もテストスイートです。[エージェントが書くコードのCI](/docs/playbooks/ci-for-agent-written-code)を参照してください。
- **それ自体ではブロックしません。** チェックランはneutral(またはskipped)で終わり、GitHubは必須チェックでこれを合格と数えます。指摘でマージを止めたいなら、自分で行う([CIからマージを制御する](#ciからマージを制御する)を参照)か、Claude Approvalsのポリシーを使います。
- **モデルは選べません。** モデルはCode Reviewが選びます。制御できるのは**レビューレベル**(Quick、Standard(既定)、Deep)で、組織ごとに設定し、リポジトリごとに上書きできます。
- **レビュー内のアクセスは読み取り専用です。** コミットはプッシュしません。PRにはコメントとチェックランを投稿し、自分の以前のスレッドを解決します。

### 指摘の読み方

| 記号 | 重大度 | 意味 |
|---|---|---|
| 🔴 | Important | マージ前に直すべきバグ |
| 🟡 | Nit | 直す価値のある軽微な問題 |
| 🟣 | Pre-existing | このPR以前からコードにあったバグ |

指摘を解消するには、そのスレッドを解決するか修正をプッシュします。次のレビューは、直ったと判断すれば自分の以前のスレッドを解決します。同意できない場合はコメントに**返信**してください。次のレビューは以前の指摘への返信を読みます。同じ種類の誤った指摘が繰り返されるなら、PRごとに議論するのではなく、`REVIEW.md`にルールを追加する合図です。

## REVIEW.md:指摘内容を調整する

マネージドレビュアーを導くファイルは2つです。

- **`CLAUDE.md`**:[プロジェクトの指示](/docs/claude-code/claude-md)。レビューはルートのファイルと、変更された各ファイルの親ディレクトリにある`CLAUDE.md`を読み、それに反する変更を指摘できます。
- **`REVIEW.md`**:レビュー専用の指示。何をどの重大度で指摘し、何を飛ばすか。リポジトリのルートに置く自由形式のMarkdownです。レビューが*何を*見つけて報告するかを変えるもので、レビューの形式は変えません。

一般的なプロジェクトの文脈は`CLAUDE.md`に(ローカルの`/code-review`を含め、すべてのタスクが読みます)、レビュー専用のルールは`REVIEW.md`に置きます。

### 出発点となるREVIEW.md

以下の各節は、公式ドキュメントが挙げる症状の1つに対応します:誤ったものがImportantになる、nitが多すぎる、生成コードやCIが既に検査するものへのコメント、確認されないチームのルール、誤りと判明する指摘。

<PromptCard title="REVIEW.md — バックエンドサービスのひな形(パスは調整する)">{`# Review instructions

## What Important means here

Important is reserved for findings that would break behavior, leak data,
or block a rollback: incorrect logic, queries not scoped to the caller's
tenant, PII in logs or error messages, migrations that aren't backward
compatible. Style, naming and refactoring suggestions are Nit at most.

## Cap the nits

Report at most five Nits per review.

## Do not report

- Anything CI already enforces: lint, formatting, type errors, spelling
- Generated code under \`src/gen/\`, any \`*.lock\` file, vendored code
- In \`scripts/\`, only report if near-certain and severe

## Always check

- Every new API route has an integration test
- Log lines never include email addresses, user IDs or request bodies

## Evidence bar

Behavior claims need a file:line citation in the source,
not an inference from a function's name.`}</PromptCard>

### REVIEW.mdが無視される理由

ほとんどきちんと文書化されていない部分で、「Claudeがルールを無視した」という報告の大半はここが原因です。

**1. PRではなくベースブランチから読まれます。** Code Reviewは`REVIEW.md`をプルリクエストのベースブランチかデフォルトブランチから読み、プルリクエスト自身の変更からは読みません。`REVIEW.md`を*追加する*PRは、そのファイルではレビューされません。先にファイルをマージしてください。(これはセキュリティ上の性質でもあります。PRは自分を判定するルールを書き換えられません。)

**2. 緩和ルールには保護ブランチが必要です。** 指摘の重大度を下げる、パスや問題の種類を除外する、nitに上限を設ける、といった指示は、ルートのファイルが**保護された**デフォルトブランチから読まれる場合にのみ守られます。保護と見なされるもの:デフォルトブランチでは従来型のbranch protectionルールかruleset、それ以外のブランチではrulesetのみ。rulesetは、更新を制限する場合、または1件以上の承認を必須とするプルリクエストを要求し、*かつ*新しいプッシュで古い承認を破棄する(または最後のプッシュより後の承認を必須とする)場合に数えられます。

| ブランチの構成 | 読まれるコピー | 読まれるファイル |
|---|---|---|
| デフォルトブランチが保護済み。PRはそこ(または未保護ブランチ)が対象 | デフォルトブランチ | ルートのファイル、そのinclude、大半のサブディレクトリのファイル |
| PRの対象がrulesetで保護された別のブランチ | そのベースブランチ | ルートのファイル、そのinclude、大半のサブディレクトリのファイル |
| デフォルトブランチが未保護で、ベースブランチも保護なし | デフォルトブランチ | ルートのファイルのみ |
| Code Reviewが保護を確認できない(例:未保護のデフォルト+従来型ルールだけのベース) | **なし** | **なし** |

最後の行が落とし穴です。この構成では`REVIEW.md`がまったく適用されません。

**3. includeには厳格なルールがあります。** ルールをファイルに分け、`@file.md`だけを書いた行で取り込めます。

```markdown
# Review instructions

Report at most five Nits per review.

@review-security.md
@review-api.md
@.claude/skills/api-review/SKILL.md
```

- 取り込むファイルは`REVIEW.md`と同じ**リポジトリのルート**に置く必要があります。`@docs/rules.md`は取り込まれません。唯一の例外は`.claude/skills/<folder>/SKILL.md`の形で書くスキルです。
- 名前は大文字小文字まで完全一致し、空白を含んではいけません。一致しない名前はただのテキストのまま残り、チェックランはスキップとして報告**しません**。
- includeは1階層だけです。取り込まれたファイル内の`@`行はただのテキストです。
- 取り込めるファイルは最大**8個**。`REVIEW.md`とincludeの合計は**150,000バイト**未満(上限を超えるファイルは丸ごとスキップ)。スキルファイルは最大**30,000バイト**。
- `REVIEW.md`とincludeにリポジトリ内ファイルへのMarkdownリンクが合計**64**個を超えてあると、レビューはルートの`REVIEW.md`を**丸ごと**スキップします(http/https/mailtoと`#`アンカーのリンクは数えません)。
- includeは保護ブランチでのみ展開されます。未保護のデフォルトブランチでは`@`行はテキストのままです。

**4. 取り込んだスキルは本文だけが使われます。** Code Reviewはfrontmatterを読まず、`!`で注入するコマンドを実行せず、`$ARGUMENTS`は書かれたまま残し、スキルの本文にある除外やnitの上限は受け付けません。それらは`REVIEW.md`かその隣のファイルに書いてください。

**5. 一部のサブディレクトリはスキップされます。** 保護ブランチでは、サブディレクトリ(例:`services/billing/REVIEW.md`)に`REVIEW.md`を置いて、その配下の変更に検査を追加できます。ただしtests、fixtures、examples、`generated`、`vendor`、`node_modules`などの名前のディレクトリ内やその配下のファイルはスキップされるので、それらのルールはルートのファイルに書きます。1つのPRに適用されるサブディレクトリのファイルは、合計150,000バイト未満に保ってください。

:::tip[チェックランでデバッグする]
`REVIEW.md`の内容が適用されなかったときは、PRの**Checks**タブ → **Claude Code Review**を開きます。チェックランはスキップされたinclude行を報告し、指示が適用されなかった場合も知らせます。ただし前述のとおり、黙って起きるケースのすべてが表示されるわけではありません。
:::

## プルリクエストからレビューを操作する

これらは**新しいトップレベルのPRコメント**として投稿し、1行目にはコマンドだけを書きます(後に他の文章を続けられます)。差分のインラインコメント、レビュー本文、編集したコメントは対象外です。write、maintain、adminのいずれかの権限が必要で、botのコメントは無視され、PRはオープンである必要があります。

<PromptCard title="コメントコマンド">{`@claude review          # one review now
@claude review always   # review now + review every future push on this PR
@claude review stop     # end the push subscription (also: off, pause)`}</PromptCard>

ドラフトとフォークからのPRは自動レビューでスキップされるため、コメントで依頼します。`always`や`stop`の綴りを間違えると、単なる`@claude review`と解釈されます。また**After every push**に設定したリポジトリでは、`stop`はプッシュ時のレビューを止めません。PRをドラフトに変えれば止まります。

PRが追加・削除する行を変えないプッシュ(空のコミット、ベースのきれいなマージ、きれいなrebase)の後は、Code Reviewが再レビューせず以前の結果を維持することがあります。その場合、チェックランは**"Code review skipped — no new changes"**または**"Code review not repeated — earlier findings still open"**と表示します。新しいレビューを強制するには、`@claude review`とコメントするか**Re-run**をクリックします。

## CIからマージを制御する

チェックランはneutralなので、Importantの指摘でマージを止めるのはあなたの仕事です。チェックランのDetailsテキストは、機械可読な行で終わります。

```text
<!-- bughunter-severity: {"nit":1,"normal":2,"pre_existing":0} -->
```

`normal`は**Important**の指摘の件数です。ドキュメントが示す順序どおりのゲートスクリプト:

```bash
# CHECK_RUN_ID = id of the "Claude Code Review" run on the PR head commit:
#   gh api repos/OWNER/REPO/commits/<sha>/check-runs --jq '.check_runs[] | {id, name}'
TITLE=$(gh api repos/OWNER/REPO/check-runs/$CHECK_RUN_ID --jq .output.title)

case "$TITLE" in
  "Code review not repeated"*) echo "Earlier Important findings still open"; exit 1 ;;
  *"no new changes")           echo "No open Important findings";        exit 0 ;;
esac

IMPORTANT=$(gh api repos/OWNER/REPO/check-runs/$CHECK_RUN_ID --jq '
  (.output.text | split("\n") | last
    | scan("^<!-- bughunter-severity: (.*) -->$")[0] | fromjson)?
  // error("no severity line") | .normal') || { echo "No verdict"; exit 1; }

[ "$IMPORTANT" -eq 0 ] || { echo "$IMPORTANT Important finding(s)"; exit 1; }
```

成否を分ける点は2つです。

- **最後の行だけを解析する。** それより上の行にはPRのファイル名が含まれることがあり、信頼できない投稿者のPRなら攻撃者が操れるテキストです。
- **行がないのは「判定なし」であって「指摘ゼロ」ではない。** 失敗(または手動確認)として扱い、合格にはしないでください。

件数には、スレッドがまだ開いている以前のレビューの指摘も含まれるため、ゲートを通すにはスレッドを解決するか修正します。

## 60秒でわかるローカルの/code-review

<PromptCard title="/code-review — 覚えておきたいコマンド">{`/code-review                      # your branch + uncommitted changes
/code-review main...my-feature    # one branch against another
/code-review 1234                 # a pull request by number
/code-review src/auth             # a path
/code-review low                  # fewer, higher-confidence findings
/code-review --fix                # apply findings to the working tree
/code-review --comment 1234       # post findings as inline PR comments
/code-review ultra --fix          # deeper cloud review, then apply fixes`}</PromptCard>

- ターミナルのセッションでは、独自のコンテキストを持つ**バックグラウンドのサブエージェント**として動くため、会話を埋めません。
- **努力レベルは記憶されます。** レベルを指定しないと、最後に入力したレベルを再利用します(`low`は指摘が少なく確度が高い。`medium`〜`max`は範囲が広がる)。`ultra`はこの記憶を使わず、更新もしません。
- **`--fix`とrewind:** バックグラウンドレビューの`--fix`による編集は、セッションの[チェックポイント](/docs/claude-code/checkpoints-and-rewind)の外で行われるため、`/rewind`では戻せません。gitを使ってください。実行前にコミットしましょう。
- **入力はできるまま、Claudeが勝手に起動するのを止める**には、設定ファイルで`"skillOverrides": { "code-review": "user-invocable-only" }`を指定します。

:::note[REVIEW.mdとローカルコマンド — 情報源が食い違っています]
公式の[`/code-review`のページ](https://code.claude.com/docs/en/code-review-local)は、ローカルコマンドは`CLAUDE.md`に従い、**`REVIEW.md`は読まない**としています。一方、[v2.1.334のchangelog](https://code.claude.com/docs/en/changelog)(2026年12月1日)は、「`/code-review`にフォルダ単位のREVIEW.md対応を追加した。ローカルレビューも、コミットされた変更より上のフォルダにあるREVIEW.mdに従う」としています。ドキュメントが追いつくまでは、**両方の**レビュアーに適用したいものは`CLAUDE.md`に書き、ローカルの挙動は自分のバージョン(`claude --version`)で確かめてください。
:::

## 費用を予測可能に保つ

マネージドサービスには**レビュー1回あたりの定額料金はありません**。トークン使用量に応じて、プランに含まれる利用枠とは別の利用クレジットで課金され、組織に請求されます。1回の費用は、レビューレベル、変更の大きさ、周辺コードの複雑さ、検証が必要な指摘候補の数で増えます。レビュー回数はリポジトリごとの**Review runs**設定で決まり、新しく追加したリポジトリは最も高くつく**After every push**で始まります。

<Steps items={[
  {title: "まず利用上限を設定する", body: "claude.ai/admin-settings/usageでClaude Code Reviewサービスの月間上限を設定します。その上限、組織の上限、クレジット残高のいずれかが尽きると、レビューはスキップされます(原因を示すPRコメント付き)。残りが1回分の想定費用を下回る場合も同様です。"},
  {title: "代表的な少数のリポジトリで試行する", body: "Review runsを既定のAfter every pushではなく、「Once after PR creation」か「Manual (@claude review)」にしてCode Reviewを有効にします。"},
  {title: "実際の平均を読む", body: "何回かレビューしたら、Organization settings → Claude Shipを開き、各リポジトリの行のEditをクリックして1回あたりの平均費用を確認します。"},
  {title: "計算する", body: "平均費用×月に開くPR数。After every pushを使う予定なら、さらにPRあたりの典型的なプッシュ回数を掛けます。"},
  {title: "拡大する前に調整する", body: "定型的なリポジトリはQuick、重要なものだけDeepにします。リポジトリ全体ではなく、高リスクの個別PRに@claude review alwaysを使ってプッシュ時レビューを有効にします。"}
]} />

利用状況は`claude.ai/analytics/code-review`で追跡します。そこに出るリポジトリの費用は定価ベースの推定で、投稿されたレビューのみが対象です。正となるのはAnthropicの請求書です。

## よくあるミス

- **適用させたいPR自体に`REVIEW.md`を追加する。** ベースブランチから読まれるので、先にマージします。
- **デフォルトブランチを未保護のまま**にして、nitの上限や除外が効かないと不思議がる。
- **`REVIEW.md`に`@docs/review-rules.md`と書く。** 取り込まれるのはルートのファイル(と`.claude/skills/<folder>/SKILL.md`)だけです。
- **緑のチェックを「バグなし」と扱う。** チェックは設計上neutralで、指摘がないレビューはコードが正しい・安全だという意味ではありません。
- 試行も利用上限もなしに**After every push**で展開する。
- **未コミットの作業に`/code-review --fix`を実行し**、`/rewind`で戻せると期待する。

<Quiz questions={[
  {q: "PRでnitを3件に制限するREVIEW.mdを追加したのに、そのPRに11件のnitが付きました。なぜですか?", options: ["REVIEW.mdは5件以上の上限にしか対応していない", "Code ReviewはREVIEW.mdをベースかデフォルトのブランチから読み、PR自身の変更からは読まない", "nitの上限はCLAUDE.mdに書く必要がある", "レビューレベルがDeepだった"], answer: 1, explain: "REVIEW.mdはベース/デフォルトブランチから読まれます。先にマージし、nitの上限は保護ブランチからのみ守られるので、そのブランチを保護してください。"},
  {q: "CIのゲートスクリプトが、チェックランにbughunter-severityの行を見つけられません。どうすべきですか?", options: ["合格にする。行がなければ指摘ゼロ", "判定なしとして扱い、失敗にするか手動確認を求める", "Details全体からImportantという単語を探し直す", "PRを自動で承認する"], answer: 1, explain: "ドキュメントによれば、行がないのは指摘ゼロではなく判定なしです。また上の行にはPRのファイル名が含まれうるので、最後の行だけを解析します。"},
  {q: "Proプランで、管理者の設定なしに、すべてのPRをClaudeにレビューさせたい。どれが合いますか?", options: ["マネージドのCode Reviewサービス", "プッシュ前にローカルの/code-reviewを実行する", "Review runsをManualにしたCode Review", "Proには選択肢がない"], answer: 1, explain: "マネージドサービスはTeamとEnterprise組織向けで、Ownerによる有効化が必要です。/code-reviewはどのプランでも自分のClaude Codeセッションで使えます。"}
]} />

<Callout type="takeaways" items={[
  "レビュアーは2つ、ルールファイルも2つ:マネージドサービスはCLAUDE.md + REVIEW.mdを読む。ローカルの/code-reviewはCLAUDE.mdを読むと文書化されているので、共有ルールはそこに書く",
  "REVIEW.mdはベースブランチから読まれ、緩和ルールにはブランチ保護が必要:マージしてからブランチを保護する",
  "チェックランはそれ自体ではブロックしない:最後の行の'normal'件数でマージを制御し、行がなければ判定なしとする",
  "拡大前に利用上限と'Once after PR creation'で試行する:新しいリポジトリはAfter every pushで始まる"
]} />

## 次へ

- [エージェントが書くコードのCI](/docs/playbooks/ci-for-agent-written-code):コードを読むだけのレビュアーでは代替できないテストと検査
- [Open Code Review:ハイブリッドAIレビュアー](/docs/models/open-code-review-hybrid-ai-reviewer):作者のコンテキストを共有しない別モデルのレビュアー
- [CLAUDE.md](/docs/claude-code/claude-md):両方のレビュアーが従うプロジェクトルールを書く

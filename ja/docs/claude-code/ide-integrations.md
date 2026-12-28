# IDE 連携

> Source: https://derob98.github.io/ailmanac/ja/docs/claude-code/ide-integrations · AILmanac (CC BY 4.0) · last verified 2026-07-16

VS Code と JetBrains の拡張機能、インライン差分、共有される設定。

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "エディタ連携がターミナルに加えて提供するもの：インライン差分とエディタのコンテキスト",
  "サポートされているエディタと、インストール元",
  "CLAUDE.md、権限、フック、設定がそのまま引き継がれる理由",
  "IDE を使うべき場面と、CLI のほうが向いている場面"
]} />

<VerifyNote lastVerified="2026-07-16" source="https://code.claude.com/docs/en/vs-code">
サポート対象の IDE とセットアップ手順は変わることがあります。公式の IDE 連携ドキュメントで確認してください。
</VerifyNote>

ターミナルの中だけで作業する必要はありません。Claude Code はエディタと連携し、変更を **コードを書いているその場で差分として** レビューできます。

## できること

- **インライン差分。** 提案された編集は、ターミナル上のテキストだけでなく、エディタ内でレビュー可能な差分として表示されます。
- **エディタのコンテキスト。** 開いているファイル、選択範囲、プロジェクトが Claude から利用できます。
- **同じ頭脳。** 同じ Claude Code なので、[CLAUDE.md](/docs/claude-code/claude-md)、[権限](/docs/claude-code/permissions)、[フック](/docs/claude-code/hooks)、[設定](/docs/claude-code/settings) は CLI と IDE のどちらでも同じように適用されます。一度設定すれば、どこでも使えます。

## サポートされているエディタ

- **VS Code**（および VS Code ベースのエディタ）：拡張機能を使用。
- **JetBrains IDE**（IntelliJ IDEA、PyCharm、WebStorm、PhpStorm、GoLand、Android Studio）：[プラグイン](https://code.claude.com/docs/en/jetbrains) を使用。

エディタのマーケットプレイスからインストールして認証します。最新の手順は [公式ドキュメント](https://code.claude.com/docs/en/vs-code) を参照してください。

<Steps items={[
  {title: "エディタのマーケットプレイスからインストールする", body: "VS Code（および VS Code ベースのエディタ）は拡張機能を、JetBrains IDE はプラグインを使います。"},
  {title: "認証する", body: "求められたらサインインします。各エディタの最新の手順は公式ドキュメントに記載されています。"},
  {title: "編集を差分としてレビューする", body: "提案された変更がエディタ内でレビュー可能な差分として表示され、開いているファイルと選択範囲がコンテキストとして Claude に渡されます。"}
]} />

## CLI と IDE、どちらを選ぶ？

どちらも同じツールです。好みとタスクに合わせて選びましょう。

| IDE が向いているのは… | CLI が向いているのは… |
|---|---|
| 差分を視覚的にレビューしたいとき | スクリプトや [ヘッドレス](/docs/claude-code/headless-and-agent-sdk) モードで使うとき |
| すでにエディタでコーディングしているとき | サーバー / SSH 上にいるとき |
| エディタのコンテキストが組み込まれているのが好きなとき | 最大限の制御とパイプが欲しいとき |

:::tip[設定は共有されます]
CLI と IDE は同じ設定を読み込むため、[CLAUDE.md](/docs/claude-code/claude-md) と [権限](/docs/claude-code/permissions) を一度設定すれば、どちらの間でも引き継がれます。
:::

<Quiz questions={[
  {q: "CLI で権限と CLAUDE.md を設定しました。IDE 拡張機能を開くとどうなりますか？", options: ["IDE でもう一度設定し直す必要がある", "同じように適用される — CLI と IDE は同じ設定を読み込む", "CLAUDE.md だけが引き継がれる", "IDE はフックを無視する"], answer: 1, explain: "同じ Claude Code なので、CLAUDE.md、権限、フック、設定は CLI と IDE のどちらでも同じように適用されます。"},
  {q: "SSH 経由でリモートサーバー上で作業していて、出力をスクリプトにパイプしたいとします。最も適しているのはどれですか？", options: ["IDE 拡張機能", "CLI", "どちらでもない — Claude Code は SSH では動作しない"], answer: 1, explain: "サーバーや SSH 上、スクリプト／ヘッドレス利用、パイプや最大限の制御が欲しいときは CLI が向いています。"}
]} />

<Callout type="takeaways" items={[
  "IDE 連携は同じ Claude Code に、インライン差分とエディタのコンテキストが加わったもの",
  "VS Code（および VS Code ベースのエディタ）は拡張機能、JetBrains IDE はプラグイン",
  "一度設定すれば完了：CLAUDE.md、権限、フック、設定は CLI と IDE の間で引き継がれる",
  "視覚的な差分レビューには IDE、ヘッドレス・SSH・スクリプト作業には CLI を選ぶ"
]} />

## 次へ

- [CLAUDE.md とメモリファイル](/docs/claude-code/claude-md)
- [Plan モード](/docs/claude-code/plan-mode)
- [settings.json](/docs/claude-code/settings)

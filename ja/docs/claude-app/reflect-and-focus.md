# Reflect と Focus

> Source: https://derob98.github.io/ailmanac/ja/docs/claude-app/reflect-and-focus · AILmanac (CC BY 4.0) · last verified 2026-12-20

Claude の月次リキャップ、休憩リマインダー、クワイエットアワー — 何が表示されるのか、メモリとどう関係するのか、理解しておくべきプライバシー上のトレードオフ。

<LevelBadge level="beginner" />

<VerifyNote lastVerified="2026-12-20" source="https://support.claude.com/en/articles/15672559-see-your-monthly-recap">
月次リキャップは一般提供されていますが、休憩リマインダーとクワイエットアワーはまだベータ版で、設定画面のレイアウトも変わりつつあります。正確なパス、対象プラン、リキャップに表示される内容は変わる可能性があります — 最新の動作は設定画面とヘルプセンターで確認してください。
</VerifyNote>

<Callout type="objectives" items={["Claude Reflect が月次リキャップで何を示し、何を示さないかを理解する", "なぜメモリがオンであることに依存するのかを知る", "Settings → Wellbeing で休憩リマインダーとクワイエットアワーを設定する", "オンにする前に、プライバシー上の本当のトレードオフを見極める", "利用状況のインサイトに流されずに読む方法を身につける"]} />

**2026年7月9日**、Claude はさりげなく個人的な2つの機能をベータ版で追加しました。**Reflect**（Claude の使い方の月次リキャップ）と、**休憩リマインダーとクワイエットアワー**です。リキャップは **2026年11月24日**に一般提供となり、同時に iPhone と Android アプリにも対応しました。表面積は小さいものの、あなたの**メモリ**の上に成り立ち、Claude があなたの利用をどこまで分析するかを左右するため、理解しておく価値があります。

## Reflect が見せてくれるもの

Reflect は **Settings → Wellbeing → Reflect**（「View」を選択）にあります。旧レイアウトでは **Settings → Reflect** です。月に一度、次の内容が表示されます。

- **時間を費やしたトピック**、
- **最も活発だった日とピーク時間**、
- Claude との**仕事の進め方についての観察**。

**Free、Pro、Max、Ultra** プランで利用でき（Team と Enterprise は対象外）、**Web、Claude Desktop、iOS・Android アプリ**で使えます。段階的に展開されているため、まだ表示されないアカウントもあります。

すべてがカウントされるわけではありません。ローカルの Claude Code セッションなど自分のコンピューター上だけで動く作業は含まれず、シークレットチャットやヘルス連携を使った会話も含まれません。

<Callout type="warning">
Reflect は**[メモリ](/docs/claude-app/memory)が有効であることを必要とします。**これが最大の依存関係です。リキャップは Claude があなたの会話について保持している内容から生成されます。メモリがなければリキャップもありません。そしてリキャップのためにメモリをオンにすると、Claude はチャットをまたいであなたに関する事実も持ち歩くことになります。まずメモリのトレードオフを判断してください。リキャップはその下流にあります。
</Callout>

## 休憩リマインダーとクワイエットアワー

別機能として、**Settings → Wellbeing**（旧レイアウトでは **Settings → Time and focus**）で、自分の働き方を整えるための**任意の休憩リマインダー**と**クワイエットアワー**を設定できます。**Free、Pro、Max、Ultra でベータ版**です。Web または Claude Desktop で設定し、Web、Desktop、モバイルのすべてに適用されます。

- **休憩リマインダー**は、選んだ1日あたりの利用時間に達すると知らせてくれます。停止、スヌーズ、閉じるが選べます。
- **クワイエットアワー**は、選んだ曜日と開始・終了時刻をカバーします。その時間帯に Claude を開くと、その時間を確保したことを知らせるリマインダーが表示され、「Continue」を選べます。

どちらも強制ロックではなく、プランの利用上限とは別のものです。リキャップをオフにしても、これらは消えません。

<Steps items={[{title: "メモリをオンにする（Reflect を使う場合）", body: "Reflect はメモリから生成されるため、先に有効にしましょう。Reflect を使わず、休憩リマインダーとクワイエットアワーだけを使う手もあります。"}, {title: "Settings → Wellbeing → Reflect を開く", body: "Web、Claude Desktop、モバイルアプリで月次リキャップを開きます（旧レイアウトでは Settings → Reflect）。"}, {title: "最初のリキャップを批判的に読む", body: "トピック、ピーク時間、「観察」は成績表ではなく鏡として扱いましょう。"}, {title: "休憩リマインダーとクワイエットアワーを設定する", body: "Settings → Wellbeing で、実際にそう働きたい形に合わせて休憩リマインダーとクワイエットアワーを追加します。"}]} />

## 名指ししておきたいトレードオフ

利用状況のインサイト機能は有用ですが、設計上**エンゲージメントを形づくる**ものでもあります。「最も活発だった日」を称えるリキャップは鏡ですが、戻ってくるよう促す後押しにもなり得ます。Reflect のローンチを報じた記事は、AI の利用を*さりげなく*促すものだと位置づけました。避ける理由にはなりませんが、意識して読む理由にはなります。

<Callout type="tip">
Reflect の健全な使い方：*トピック*にざっと目を通して注意が実際にどこに向かったかに気づき、連続記録やピークの見せ方は無視し、いつ席を立つかはリキャップではなくクワイエットアワーに決めさせましょう。価値はインサイトにあり、ゲーミフィケーションは任意です。
</Callout>

## 他のメモリ関連機能との関係

Claude が「メモリに近い」と呼ぶ、別々のものを混同しないようにしましょう。

| 機能 | できること | メモリのオンが必要？ |
|---|---|---|
| [メモリ](/docs/claude-app/memory) | チャットをまたいであなたに関する事実を持ち越す | —（それ自体がメモリ） |
| **Reflect** | トピック、ピーク時間、仕事の観察の月次リキャップ | **はい** |
| **休憩リマインダーとクワイエットアワー** | Settings → Wellbeing で設定する任意のリマインダー | いいえ |
| [プロジェクト](/docs/claude-app/projects) | 一連の作業に絞ったコンテキスト | いいえ |

<Quiz title="理解度チェック" questions={[{q: "Claude Reflect がメモリの有効化を必要とするのはなぜですか？", options: ["メモリがアプリを高速にするから", "リキャップが、Claude があなたの会話について保持している内容から生成されるから", "恣意的な制限だから"], answer: 1, explain: "Reflect はトピック、ピーク時間、仕事のパターンを要約しますが、すべてメモリから得られます。メモリがオフなら、分析する対象がありません。"}, {q: "メモリのオンに依存しない機能はどれですか？", options: ["Reflect の月次リキャップ", "休憩リマインダーとクワイエットアワー", "どちらもメモリに依存する"], answer: 1, explain: "休憩リマインダーとクワイエットアワーは単純なオプトインの通知です。メモリから生成されるのは Reflect のリキャップだけです。"}, {q: "Reflect のリキャップを冷静に読むには？", options: ["「最も活発だった日」を超えるべき目標として扱う", "トピックを自分の注意の鏡として使い、連続記録風の見せ方は無視する", "インサイトをすべてオフにする"], answer: 1, explain: "トピックの内訳は本当に有益ですが、ピークや連続記録の見せ方はエンゲージメントを形づくります。インサイトだけ受け取り、ゲーミフィケーションは無視しましょう。"}]} />

<Callout type="takeaways" items={["Reflect（Settings → Wellbeing → Reflect）は、トピック、最も活発だった日、ピーク時間、仕事の観察の月次リキャップを提供する — Free、Pro、Max、Ultra で Web、Desktop、モバイルにわたり一般提供。", "リキャップは Claude があなたについて保持しているものから作られるため、メモリが有効である必要がある。", "休憩リマインダーとクワイエットアワー（まだベータ版）は別個で、メモリを必要としない。", "利用リキャップは設計上エンゲージメントを形づくる — トピックを鏡として読み、休憩は連続記録ではなくクワイエットアワーに委ねよう。"]} />

## 出典とさらに読む

- [See your monthly recap — Claude Help Center](https://support.claude.com/en/articles/15672559-see-your-monthly-recap) — リキャップの場所、対象プラン、表示内容。
- [Set break reminders and quiet hours — Claude Help Center](https://support.claude.com/en/articles/15672868-set-break-reminders-and-quiet-hours) — Wellbeing 設定の手順。
- [Monthly recap is now available on mobile — Claude changelog](https://claude.com/changelog/monthly-recap-comes-to-phones) — 2026年11月24日の一般提供のエントリ。
- [See a monthly recap of how you use Claude — Claude changelog](https://claude.com/changelog/monthly-recap-and-break-reminders) — 2026年7月9日のベータ版ローンチ。
- [Anthropic's new Claude feature is quietly selling you on AI — TechCrunch](https://techcrunch.com/2026/07/09/anthropics-new-claude-feature-is-quietly-selling-you-on-ai/) — Reflect のエンゲージメント面を位置づけた報道。
- AILmanac の関連ページ：[Memory Across Chats](/docs/claude-app/memory)、[Projects](/docs/claude-app/projects)、[Privacy](/docs/foundations/privacy)。


## 次へ

- [Artifacts: Live, Runnable Outputs](/docs/claude-app/artifacts)

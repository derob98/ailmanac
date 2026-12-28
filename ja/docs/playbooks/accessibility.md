# アクセシビリティ：支援ツールとしての Claude

> Source: https://derob98.github.io/ailmanac/ja/docs/playbooks/accessibility · AILmanac (CC BY 4.0)

ディスレクシア、ロービジョン、ニューロダイバーシティ、語学学習に Claude を活用する方法。

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Claude が支援ツールになる5つの場面を挙げられる：読む負担、ロービジョン、集中、語学学習、書くことへの不安",
  "文章を自分のペース・形式・言語に合わせる、すぐ使える3つのプロンプトをコピーする",
  "限界を知る：あくまで補助であって医療の専門家ではなく、何を共有するかは自分で決める"
]} />

AI の最も意義ある使い方のひとつでありながら、最も注目されていないのが**支援ツール**としての利用です。Claude は情報を*あなた*に合わせて調整できます。あなたのペース、形式、言語に合わせられるので、本当の意味で条件を対等にしてくれます。

## 役立つ場面

- **ディスレクシア・読む負担** — 「短くてシンプルな文に書き直して」「要点をまとめて」「やさしい言葉で説明して」。
- **ロービジョン** — [音声モード](/docs/claude-app/voice-mode)と組み合わせて、聞く・口述する。スクリーンリーダーで扱いやすい、すっきりと構造化されたテキストを頼みましょう。CLI を使う場合、Claude Code には専用の[スクリーンリーダーモードとアクセシビリティ設定](/docs/claude-code/accessibility)があります。
- **ニューロダイバーシティ・集中（ADHD など）** — 「これをチェックリストに分けて」「次にやる1つのことは？」。文章の壁を明確な計画に変えたり、手が止まっているメールの下書きを作ったりできます。
- **語学学習者** — 翻訳、平易化、慣用句の説明、会話練習、同じ内容を異なる難易度で読むことができます。
- **書くことへの不安** — 批判されない最初の下書きをもらって反応することで、書き始めるハードルが下がります。

## 試してみるプロンプト

波かっこの部分を自分のテキストに置き換えてください。

<PromptCard title="読みやすくする">{`Rewrite this so it's easy to read: short sentences, simple words, one idea per
line. Keep all the meaning. Text: {paste}`}</PromptCard>

<PromptCard title="チェックリストにする">{`Turn this into a step-by-step checklist with the single most important step
marked. {paste}`}</PromptCard>

<PromptCard title="自分の言語で学ぶ">{`Explain this in {your language}, then give me 3 phrases to practice.`}</PromptCard>

## 心に留めておくこと

- **補助であって、医療の専門家ではありません。** 健康・医療・法律に関する判断は専門家に相談し、重要なことは必ず確認してください（[責任ある利用](/docs/security/responsible-use)）。
- **音声とモバイル**で、どこにいても使えます（[音声モード](/docs/claude-app/voice-mode)、[モバイル](/docs/claude-app/mobile)）。
- **あなたのデータはあなたのものです** — 抵抗なく共有できるものだけを共有しましょう（[プライバシー](/docs/foundations/privacy)）。

:::tip[このサイト自体について]
AILmanac もアクセシブルであることを目指しています。わかりやすい言葉、レベルバッジ、キーボード操作、十分なコントラストです。アクセシビリティの問題を見つけたら、[お知らせください](/docs/contribute/contribute-in-10-minutes)。
:::

<Quiz title="理解度チェック" questions={[
  {q: "あなたはロービジョンで、主にターミナルで Claude Code を使っています。このページが案内しているのは何ですか？", options: ["何もない：CLI はアクセシブルではない", "Claude Code 専用のスクリーンリーダーモードとアクセシビリティ設定、そして聞く・口述するための音声モード", "モバイルアプリだけ"], answer: 1, explain: "このページは音声モードと、スクリーンリーダーで扱いやすいすっきりしたテキストを組み合わせ、CLI ユーザー向けに Claude Code のスクリーンリーダーモードとアクセシビリティ設定へのリンクを示しています。"},
  {q: "文章の壁のせいでタスクに取りかかれません。このページのプロンプトの型で最も適しているのはどれですか？", options: ["もっと長く詳しい版を頼む", "チェックリストに分けて、次にやる1つを示すように Claude に頼む", "別の言語に翻訳するように Claude に頼む"], answer: 1, explain: "集中やニューロダイバーシティについて、このページは「これをチェックリストに分けて」と「次にやる1つのことは？」を提案しています。"},
  {q: "Claude が医療上の判断に関する手紙をわかりやすくしてくれました。行動する前に何をすべきですか？", options: ["そのまま行動する：平易化しても意味はすべて保たれる", "重要なことは専門家に確認する：Claude は補助であって医療の専門家ではない", "Claude に自分の回答を確認させる"], answer: 1, explain: "このページは明言しています。健康・医療・法律の判断は専門家に相談し、重要なことは必ず確認してください。"}
]} />

<Callout type="takeaways" items={[
  "Claude は情報をあなたのペース・形式・言語に合わせられるので、本当に条件を対等にする支援ツールになります。",
  "必要な形を頼みましょう：短い文、次の一歩がわかるチェックリスト、難易度や言語を変えた同じ内容。",
  "音声モードと Claude Code のスクリーンリーダーモードはロービジョンに対応し、モバイルならどこでも使えます。",
  "補助であって医療の専門家ではありません。重要な判断は確認し、共有するのは抵抗のないものだけにしましょう。"
]} />

## 次に読む

- [Claude と話す（音声モード）](/docs/claude-app/voice-mode)
- [Claude Code のアクセシビリティ（スクリーンリーダーモード）](/docs/claude-code/accessibility)
- [学習と勉強](/docs/playbooks/learning)
- [日常の生産性](/docs/playbooks/productivity)

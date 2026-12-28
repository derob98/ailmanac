# 画像・動画モデルのプロンプト:公式ガイドが一致する点(と分かれる点)

> Source: https://derob98.github.io/ailmanac/ja/docs/models/prompting-image-and-video-models · AILmanac (CC BY 4.0) · last verified 2026-12-28

OpenAI、Google、Black Forest Labs の公式ドキュメントをもとにした、画像・動画生成のためのベンダー横断プロンプトガイド。共通の構成、言葉では置き換えられないパラメータ、ネガティブプロンプト、画像内のテキスト、編集、参照画像、動画のタイミング。

<LevelBadge level="intermediate" />

チャットモデルへのプロンプトの書き方はご存じでしょう。画像・動画モデルはプロンプトの読み方が違います。API パラメータとしてしか効かない設定があり、ネガティブプロンプト用のフィールドがそもそも無いベンダーもあり、説明が詳しすぎる編集プロンプトは残したかった部分まで変えてしまいます。このページでは OpenAI、Google、Black Forest Labs(FLUX)の公式プロンプトガイドを並べ、一致している点を押さえ、食い違う点を示します。

<Callout type="objectives" items={[
  "すべてのベンダーガイドが推奨する構成でメディア用プロンプトを書く",
  "どの制御が言葉ではなく API パラメータなのかを知る(サイズ、長さ、透過、出力数)",
  "ガイドの意見が割れる「X を含めない」の扱いを、ベンダーごとに正しく処理する",
  "画像や動画に読みやすい文字を入れる",
  "副作用なく編集し、参照画像を番号と役割で指定する",
  "動画を制御する:ワンショットかカット割りか、タイミング、音声、セリフ",
]} />

<VerifyNote lastVerified="2026-12-28" source="https://developers.openai.com/api/docs/guides/image-generation">
出典に挙げた公式ガイドを 2026-12-28 に読んで作成しました。OpenAI の画像生成ガイドと GPT-Image-2.6 プロンプトのクックブック、Google の Nano Banana 画像生成ページ、Gemini Omni Flash の動画ページ、Imagen のプロンプトガイド(Vertex AI)、Black Forest Labs の FLUX 3 Image プロンプトガイドです。**メディアAIではモデル名や制限が毎月変わります。** 2026年の例を2つ挙げます。OpenAI は Sora 2 Videos API を 2026-09-24 に終了し、一対一の後継はありません([OpenAI の廃止予定ページ](https://developers.openai.com/api/docs/deprecations)による)。また Google の Gemini API は Veo 3.1 Preview を Gemini Omni Flash に置き換えました([Gemini API の動画ページ](https://aistudio.google.com/docs/video)による)。以下の手法は長く通用する部分です。現行のモデル ID や数値は各ベンダーのページで確認してください。Midjourney と Runway のヘルプセンターは自動読み取りをブロックしているため、ここでは引用していません。
</VerifyNote>

## 言葉、パラメータ、参照画像のどれか?

どんな制御でも、最初の判断は*どこに*置くかです。ガイドはこの点で一貫しており、ここを間違えるのが「良い」プロンプトが失敗する最も多い原因です。

```mermaid
flowchart TD
    A[Something you want to control] --> B{Is it a setting?<br/>size, aspect ratio, duration,<br/>transparency, number of outputs}
    B -- yes --> P[Set the API parameter.<br/>Prose alone won't do it]
    B -- no --> C{Can you show it?<br/>a face, a product, a style}
    C -- yes --> R[Attach a reference image<br/>and name its role in the prompt]
    C -- no --> D{Is this an edit<br/>of an existing output?}
    D -- yes --> E[Short prompt: change only X,<br/>keep everything else the same]
    D -- no --> W[Describe it in words:<br/>subject, setting, style, light, camera]
```

ガイドからの具体例:

- **長さはパラメータです。** OpenAI の(現在はアーカイブ済みの)Sora ガイドははっきり述べていました。プロンプトに「make it longer」と書いても何も起きず、長さは `seconds` パラメータで決まります。Gemini Omni Flash も長さを `response_format` で受け取ります。
- **透過はパラメータです。** OpenAI も Google も、`background` パラメータを transparent に設定し、被写体だけを記述するよう述べています。言葉で「市松模様」や「透明な背景」を頼むと、*描かれた*市松模様が出てきますが、それはアルファチャンネルではありません。OpenAI は、公開前にデコードしたアルファを確認することも勧めています。
- **アスペクト比はパラメータですが、プロンプトもそれに合わせる必要があります。** FLUX のガイドがその理由を示しています。超ワイドの画面では横幅いっぱいに内容が必要です(「片側に崖、反対側に海」)。同じプロンプトを 9:16 に押し込むと、両側を置く場所がありません。
- **枚数はパラメータです。** Google の制限事項によれば、Nano Banana は文章で頼んだ枚数を必ずしも出力しません。リクエストに枚数の設定があればそれを使います(OpenAI では `n`)。

## すべてのガイドが推奨する構成

ベンダーのブランドを取り除くと、推奨される構成は同じです。**何であるか、何が写っているか、どう見えるか、何のためか。**

| 要素 | 書く内容 | 理由(ガイドより) |
| --- | --- | --- |
| まず媒体 | 「白黒フィルム写真」「フラットなベクターイラスト」「3Dレンダリング」 | FLUX のローンチ時のキャプションは媒体とスタイルを先頭に置いています。OpenAI は、望むなら「photorealistic」や「real photograph」と明示するよう述べています |
| 被写体と配置 | 誰または何か、そして各要素が*どこに*あるか | FLUX:誰が何を持ち、何の後ろに何があるかといった関係は文で表します |
| 場面設定 | 場所、時間帯、背景 | Google の Imagen ガイド:被写体、状況と背景、スタイルから始めます |
| 光 | 光源、方向、柔らかいか硬いか | 3つのガイドすべてが照明を主要な制御として扱っています |
| カメラ | ショットの種類、アングル、レンズ | Google と FLUX はどちらもショットやレンズの言葉を使います。OpenAI はカメラ仕様を厳密な物理ではなく見た目の手がかりとして扱います |
| 目的 | 「高級ミニマルスキンケアブランドのロゴ」 | Google の Nano Banana のベストプラクティス:意図を説明すると出力が変わります |

反対に聞こえて、そうではない2つのルール:

- **短いプロンプトは有効です。** FLUX 3 Image は短いプロンプトを自分で詳細なキャプションに展開します。アーカイブ済みの Sora ガイドも、短いプロンプトはモデルに創造の自由を与えると述べていました。
- **詳細は制御をもたらします。** Google のベストプラクティスは、極めて具体的に書くよう述べています。両者を調和させる考え方を FLUX は直接述べています。**制御したい細部についてだけ多く書く。** 書かなかった部分はモデルが決めます。

称賛の言葉は省きます。FLUX のガイドは、詳細なキャプションに「beautiful」「iconic」「masterpiece」が含まれないことを指摘しています。どの表現も、画面内で指させる何かを名指ししています。

<PromptCard title="構造化された画像プロンプト(3社どれでも使えます)">{`Medium: Photorealistic product photograph, studio lighting.
Subject: A matte black ceramic coffee mug on a pale oak table,
handle facing right, steam rising from the coffee.
Setting: Plain warm-gray backdrop in one color, morning window light from the left.
Camera: 45-degree angle, 85mm lens look, shallow depth of field.
Purpose: Hero image for an online shop product page.
Text: The mug's side reads "SLOW MORNING" in small white sans-serif capitals.
No other text anywhere in the image.

API settings (not prose): aspect ratio 4:5, one output per request, PNG.`}</PromptCard>

## ネガティブプロンプト:ガイドの意見は割れています

ベンダー横断のアドバイスが間違えやすいのはここです。各情報源が実際に述べていることは次のとおりです。

| 情報源 | ネガティブプロンプト用フィールドはあるか | ガイドの助言 |
| --- | --- | --- |
| FLUX 3 Image | なし | 否定形を、そこにあるべきものに置き換える:「人混みなし」ではなく「誰もいない遊歩道」 |
| Gemini 画像(Nano Banana) | 専用フィールドなし | 「セマンティック・ネガティブプロンプト」:場面を肯定的に記述する。たとえば「誰もいない、閑散とした通り」 |
| Imagen(Vertex AI プロンプトガイド) | あり | ネガティブ用フィールドには、不要なものを「no」や「don't」を付けずに素直に列挙する(「wall, frame」) |
| Gemini Omni Flash(動画) | なし。パラメータは非対応 | *プロンプト内*の短い否定が有効:「No dialogue」「No extra sound effects」 |
| OpenAI GPT Image | なし | 重要な箇所では明示的な除外を使う:「no extra text」。編集では、ロゴや透かしなど、現れてはいけないものを明記する |

**5つすべてに通用するルール:** *場面の内容*については、見たくないものではなく見たいものを記述します(誰もいない部屋、晴れた空、下ろした髪)。明示的な「no X」は、モデルが勝手に足しがちな*個別の余計なもの*、つまり余分なテキスト、セリフ、効果音、透かしのために残します。そして、専用のネガティブフィールドに「no」という語を送ってはいけません。

## テキストを正しく出す

テキストの描画は大きく改善しましたが、どのガイドも今なお最もリスクの高い要素として扱っています。

<Steps items={[
  {title: "正確な文言を引用する", body: "OpenAI も FLUX も、描画したいテキストを引用符で囲むよう述べています。これでモデルは、印字する語と周囲の説明を区別できます。"},
  {title: "場所と見た目を伝える", body: "位置(上部中央、看板の上、マグカップの上)に加え、書体(太字のサンセリフ、手描き文字)とサイズ。Imagen のガイドは、配置は正確ではないため、記述はしても頼り切らないよう付け加えています。"},
  {title: "余計なものを禁じる", body: "OpenAI は「no extra text」の追加を勧めています。動画では、Google は背景の看板やナンバープレートに何と書くかを定義するよう勧めています。そうしないとモデルが文字を創作します。"},
  {title: "短くし、珍しい名前は綴りを示す", body: "Imagen のガイドは25文字以内、せいぜい2〜3フレーズを勧めています。OpenAI は、珍しいブランド名を一文字ずつ綴ること、小さな文字には medium か high の品質を使うことを勧めています。"},
  {title: "すべての文字を確認する", body: "OpenAI のガイドは、生成された文字、ラベル、数字を確認するよう述べています。Google は、Gemini はまずテキストを生成し、次にそれを含む画像を頼むとうまくいくと述べています。"},
]} />

## 副作用のない編集

3社とも、同じ編集の作法に収束しています。

- **変更を1つ指定し、残りを守る。** Google の Nano Banana の例:「Update this infographic to be in Spanish. Do not change any other elements of the image.」 OpenAI:「change only X」と書き、保持するもの(同一性、形状、レイアウト、照明、ラベル)を列挙します。
- **編集プロンプトは短く。** Google の Omni Flash ガイドは、説明過多の編集プロンプトが意図しない変更を招くと警告しています。その例では、電話を取り除く長い依頼を「Make the phone invisible. Keep everything else the same.」に書き直しています。
- **やり直さず、会話の往復で改善する。** Google はマルチターンの会話を「推奨される反復方法」と呼んでいます。Google も OpenAI も、再アップロードの代わりに前の出力から連鎖できます(Google の Interactions API では `previous_interaction_id`、OpenAI の Responses API では `previous_response_id`)。
- **ピクセル単位で同一にするには合成が必要。** OpenAI のクックブックは明言しています。プロンプトでは、触れていない領域が同一のままである保証はできません。それが必要なら、承認した編集部分を自分で元画像に合成します。

<PromptCard title="編集プロンプトのパターン">{`Change only: the jacket color, from navy to forest green.
Keep exactly the same: the person's face and pose, the background,
the lighting, the framing, and the text on the sign.`}</PromptCard>

## 参照画像:番号を振り、それぞれに役割を与える

OpenAI のガイドは、すべての参照に番号と役割(被写体、スタイル、服装、背景)を割り当てるよう述べています。FLUX のガイドは、入力を位置で「image 1」「image 2」のように参照するよう述べています。考え方は同じです。モデルは、どの画像が顔でどれが配色なのかを推測できません。

<PromptCard title="複数参照のプロンプト">{`Image 1 is the product: keep its shape, label and color exactly.
Image 2 is the style reference: match its soft pastel palette and paper texture.
Image 3 is the background location.
Create a flat-lay of the product from image 1, on a table in the setting
from image 3, rendered in the style of image 2.`}</PromptCard>

モデルが受け付ける参照数は大きく異なり、リリースごとに変わります(Google の最新の Nano Banana モデルは最大14枚、Gemini Omni Flash は動画で最大6枚と記載)。数字を前提にワークフローを設計する前に、最新のページを確認してください。

## 動画:ショット、タイミング、音

動画には時間、カメラの動き、音声が加わります。現行の Google のガイドと OpenAI のアーカイブ済み Sora ガイドは、技法の面で一致しています。

- **ワンショットかカット割りかを決める。** Gemini Omni Flash は既定で、独自のストーリーを持つ複数のショットを作ります。1シーンにしたいなら依頼が必要です:「single continuous shot」「no scene cuts」。
- **1ショットにつき、カメラ設定1つ、アクション1つ、ライティング1つ。** Sora ガイドのルールです。各ショットのブロックが明確に分かれていれば、複数ショットのプロンプトも構いません。
- **見せ場のタイミングを指定する。** Omni Flash は自然言語(「After 3 seconds, a woman enters」)またはタイムコード付きスクリプトを受け付けます。Sora ガイドは動きをカウントで指定していました(「four steps to the window, pauses」)。
- **音声も指定する。さもないとモデルが選びます。** Omni Flash は既定でサウンドトラックを生成します。望む音楽を記述するか、「No dialogue」と書きます。Sora ガイドはセリフをラベル付きのブロックで短く保っていました。4秒のクリップなら短い1〜2行に収まります。
- **繰り返し登場するキャラクターには同じ文言を再利用する。** Sora ガイドは、わずかな文言の違いでショット間の同一性が変わりうると警告していました。対応している場合は、参照画像のほうが強い固定手段です。
- **短いクリップのほうが指示によく従う。** Sora ガイドは、短いクリップ2本をつなぐほうが長い1本より良い場合があると示唆していました。

<PromptCard title="タイムコード付き動画プロンプト(Gemini Omni Flash 方式)">{`[0-4s] Continuous handheld shot: a cyclist rides through a rain-wet street
at dusk, neon signs reflecting in puddles.
[4-8s] Same shot, no cut: she brakes at a red light and looks up at the sky.
[8-10s] Camera slowly pushes in on her face as the light turns green.
Sound: rain hiss, distant traffic, a soft synth pad. No dialogue.
Single continuous shot, no scene cuts.`}</PromptCard>

## プロンプトは Claude に書かせる

Claude は画像や動画を生成しませんが、それを生成するモデル向けの優れたプロンプトライターです([AIメディア生成](/docs/foundations/ai-media-generation)を参照)。ブリーフとこのページのルールを渡しましょう。

<PromptCard title="Claude に貼り付ける">{`Write a prompt for [image or video] generation on [tool name].
Brief: [what it's for, audience, the scene].

Rules:
- Start with the medium, then subject and placement, setting, light, camera, purpose.
- Describe only things visible in the frame. No praise words like "stunning".
- Describe absent things positively (empty, clear, plain) instead of "no X",
  except a final line forbidding extra text, dialogue or watermarks.
- Quote any text to render and say where it goes and how it looks.
- For video: say single shot or list cuts with [0-4s] timecodes, and describe the audio.
- After the prompt, list the API settings separately: aspect ratio or size,
  duration, transparency, number of outputs.`}</PromptCard>

## よくある間違い

<Callout type="warning" items={[
  "設定を文章に書いてしまう:「20秒にして」「背景は透明で」「4バージョンください」。パラメータを使ってください。",
  "ネガティブ用フィールドのないモデルの画像プロンプトに「no cars」と書く。代わりに誰もいない通りを記述してください。",
  "長く説明的な編集プロンプト。残したかったものまで変わります。変更を1つ指定し、残りを守ってください。",
  "ラベルのない参照画像。番号を振り、それぞれに役割を与えてください。",
  "描画されたテキストや数字を、すべての文字を確認せずに信用する。",
  "ブログ記事からモデル ID をコピーする。2026年だけでも、OpenAI の Sora API と、Google の Gemini API の Veo 3.1 Preview の両方が終了しました。",
]} />

<Quiz title="理解度チェック" questions={[
  {
    q: "16秒のクリップが欲しくて、プロンプトに「make the video 16 seconds long」と書きました。ガイダンスは何と言っていますか?",
    options: [
      "どの動画モデルでも有効",
      "長さは API パラメータであり、文章で書いても設定されない",
      "「please」を付ければ従う",
      "長さをネガティブプロンプトに書く"
    ],
    answer: 1,
    explain: "OpenAI の Sora ガイドは、プロンプトの「make it longer」は何もしないと述べており、Gemini Omni Flash は長さを response_format で受け取ります。設定はパラメータに入れます。"
  },
  {
    q: "FLUX 3 Image で、海辺の場面から人混みを消すのに最も適したプロンプトはどれですか?",
    options: [
      "「A seaside promenade, no crowds」",
      "negative_prompt フィールドに「crowds」を入れる",
      "「An empty seaside promenade at dawn」",
      "「A seaside promenade, don't show people, avoid crowds」"
    ],
    answer: 2,
    explain: "FLUX 3 Image にはネガティブプロンプト用フィールドがなく、ガイドは、その空間を埋めるものを記述するよう述べています。つまり誰もいない遊歩道です。"
  },
  {
    q: "背景が透明なロゴが必要です。OpenAI と Google の双方が勧めていることは何ですか?",
    options: [
      "プロンプトで市松模様の背景を頼む",
      "background パラメータを transparent に設定し、被写体だけを記述する",
      "白い背景を頼み、あとで取り除く",
      "「background」を列挙したネガティブプロンプトを使う"
    ],
    answer: 1,
    explain: "描かれた市松模様はアルファチャンネルではありません。両社とも background パラメータ(PNG または WebP 出力)を使い、被写体だけを記述するよう述べています。"
  },
]} />

<Flashcards cards={[
  { front: "アスペクト比はどこに指定する?", back: "API パラメータに。プロンプトもそれに合わせます。横長の画面には、その幅を埋めるものを与えましょう。" },
  { front: "セマンティック・ネガティブプロンプト", back: "除外するものを列挙する代わりに、望む場面を肯定的に記述する(「誰もいない、閑散とした通り」)ことを指す Google の用語。" },
  { front: "編集プロンプトのパターン", back: "X だけを変える。それ以外は同じに保つ。短いほうが説明的より良い:長い編集プロンプトは意図しない変更を招きます。" },
  { front: "テキスト描画を一言で", back: "正確な文言を引用し、位置と書体を指定し、余計なテキストを禁じ、短くして、すべての文字を確認する。" },
  { front: "参照画像", back: "それぞれに番号を振り、役割を与える:被写体、スタイル、服装、背景。" },
  { front: "Gemini Omni Flash でのワンショット", back: "既定では複数ショットになります。1つにしたいなら「single continuous shot, no scene cuts」を頼みます。" },
]} />

<Callout type="tip" items={[
  "設定はパラメータ。見せられる見た目は参照。それ以外は言葉。",
  "まず媒体、次に被写体と配置、場面設定、光、カメラ、目的。詳細は制御したい箇所だけ。",
  "存在しないものは肯定的に記述する。「no X」は、テキスト、セリフ、透かしなどの余計なもののために取っておく。",
  "編集:変更は1つ、残りを守り、会話の往復で改善する。",
]} />

## 出典

- OpenAI — Image generation guide: https://developers.openai.com/api/docs/guides/image-generation
- OpenAI Cookbook — GPT-Image-2.6 prompting guide: https://developers.openai.com/cookbook/examples/multimodal/image-gen-1.5-prompting_guide
- OpenAI Cookbook — Sora 2 prompting guide(アーカイブ済み): https://developers.openai.com/cookbook/examples/sora/sora2_prompting_guide
- OpenAI — Deprecations(Sora 2 Videos API の終了 2026-09-24): https://developers.openai.com/api/docs/deprecations
- Google — Nano Banana image generation(プロンプトガイド、ベストプラクティス、制限事項): https://aistudio.google.com/docs/image-generation
- Google — Gemini Omni Flash video generation and prompt guide: https://aistudio.google.com/docs/omni
- Google — Video generation in the Gemini API: https://aistudio.google.com/docs/video
- Google Cloud — Imagen prompt and image attribute guide: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/image/img-gen-prompt-guide
- Black Forest Labs — FLUX prompting guide: https://docs.bfl.ai/guides/prompting_summary
- Black Forest Labs — FLUX technical parameters(ネガティブプロンプト、アスペクト比): https://docs.bfl.ml/guides/prompting_unified_technical

## 次へ

- [生成メディア:画像・音声・動画](/docs/models/generative-media-image-audio-video) — ツールの地図、オープンとクローズド、権利と来歴
- [モデル間でプロンプトを移植する](/docs/models/porting-prompts-across-models) — テキストモデル向けの同じ規律
- [AI解説動画:コード駆動のパイプライン](/docs/models/ai-explainer-videos-code-driven) — 生成動画が不適切な道具で、プログラムがフレームを描くべき場合

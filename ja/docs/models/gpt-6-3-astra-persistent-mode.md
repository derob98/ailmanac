# GPT-6.3 Astra:Persistentモード、音声と動画、そして料金(Claudeユーザー向けガイド)

> Source: https://derob98.github.io/ailmanac/ja/docs/models/gpt-6-3-astra-persistent-mode · AILmanac (CC BY 4.0) · last verified 2026-12-14

OpenAIは、不評だったGPT-6.2 Astraの3週間半後、2026年12月11日にGPT-6.3 Astraを公開しました。定価はClaude Fable 5.2と同じ$8/$40です。発表記事が触れないこと:Persistentモードは24時間の締め切りとホスト型の時計ツールであり、待ち行列の時間も差し引かれます。音声は1分あたり1,200トークンで課金されます。GPT-6.2の2つの設定はエラーになります。システムカードによると、このモデルは警告を押し切ることが増えています。

<LevelBadge level="advanced" />

**2026年12月11日**、OpenAIはChatGPT、Codex、APIで**GPT-6.3 Astra**(`gpt-6.3-astra`)を公開しました。GPT-6.2 Astraから24日後です。6.2の公開はうまくいきませんでした。有力な初期テスターは、操りにくく早々に止まると評し、Sam Altmanは6.3の説明会を「6.2には皆さんが気に入らない点があった」と認めて始めました([CNBC](https://www.cnbc.com/amp/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html)、[Fortune](https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/))。発表記事は2つの機能に焦点を当てています。1件のリクエストに最長1日取り組める**Persistentモード**と、**音声と動画のネイティブ理解**です。

見出しはどこにでもあります。このページは見出しが省く仕組みを扱います。Persistentモードが実際にどう動くか、1時間の音声がいくらか、GPT-6.2のどの設定がエラーになるか、エージェントとして使うことについてシステムカードが何と言っているか。Claudeを基準に考える人向けに書いています。

<Callout type="objectives" items={[
  "確認済みの仕様と、Claude Fable 5.2と異なる唯一の価格(キャッシュ入力)を知る",
  "PersistentモードをAPIの仕組みとして理解する:24時間の締め切り、ホスト型の時計ツール、締め切りを使い切る3つの経路",
  "アップロード前に音声と動画の費用を見積もる。音声の2倍課金と、以前のターンも数える64 MiBの上限を含む",
  "エラーになる2つの設定を除いてGPT-6.2 Astraから移行する",
  "無人エージェントに関わるシステムカードの数字を読み、ワークロードごとにAstra、Fable 5.2、Opus 5.5を選ぶ",
]} />

<VerifyNote lastVerified="2026-12-14" source="https://developers.openai.com/api/docs/models/gpt-6.3-astra">
仕様、料金、エンドポイント、レート制限はOpenAIのモデルページに基づきます。Persistentモード、音声、動画、移行の詳細は、出典に挙げたOpenAIの開発者ガイドに基づきます。すべて2026年12月14日に確認しました。persistent reasoningは**ベータ**と表示され、「変更される可能性がある」とされています。ベンチマーク表はArtificial Analysisと記したもの以外はOpenAIのものです。Claudeの価格は[現行モデルと料金](/docs/whats-new/models-and-pricing)にリンクします。このページからClaudeの価格を引用しないでください。
</VerifyNote>

## 一段落でまとめると

GPT-6.3 Astraは**1,050,000トークンのコンテキストウィンドウ**、**922,000トークンの入力上限**、**128,000トークンの出力**を持ちます。知識のカットオフは**2026年5月18日**です。テキスト、画像、音声を受け付け、動画はツール経由で扱い、出力はテキストのみです。価格は**MTokあたり入力$8、キャッシュ入力$0.40、出力$40**で、6.2から変わらず、Claude Fable 5.2の定価と同じです。新しいのは2点です。**persistent reasoning**(ベータ、Responses API)は固定の努力レベルを24時間の締め切りに置き換えます。**音声と動画の理解**はResponses APIで使えます。GPT-6.2の2つの設定はエラーになります:`mode: "pro"`と`service_tier: "ultrafast"`です。OpenAI自身の表では、Opus 5.5、Fable 5.2、Gemini 4 Neonに対して9ベンチマーク中7つで首位です。Terminal-Bench 4.1では、タスクあたりの費用がFable 5.2の約10分の1だと報告しています。Artificial Analysisが測ったTerminal-Bench 4.1のスコアはOpenAIの公表値より低く、同社の主指数ではFable 5.2がなおわずかに上です。

## 確認済みの仕様

| | GPT-6.3 Astra |
|---|---|
| モデルID | `gpt-6.3-astra`(日付付きスナップショットの掲載なし) |
| コンテキスト / 最大入力 / 最大出力 | 1,050,000 / 922,000 / 128,000トークン |
| 知識のカットオフ | 2026年5月18日 |
| 入力 / 出力 | テキスト、画像、音声(動画は`video_read`ツール経由)/ テキスト |
| MTokあたりの価格 | 入力$8 · キャッシュ$0.40 · キャッシュ書き込み$10(30分)· 出力$40 |
| 入力272K超 | リクエスト全体が$16 / $0.80 / $60 |
| Batch / Fastモード | 50%引き / 標準料金の2倍。Ultrafastは非対応 |
| エンドポイント | Responses、Chat Completions、Batch。Realtime、Assistants、ファインチューニングは**非対応** |
| 固定の努力レベル | `low`、`medium`、`high`、`xhigh`、`max` |

Claudeユーザーが注目すべき点は3つです。

- **キャッシュ入力の価格はFableと違います。** 定価はFable 5.2の$8/$40と同じですが、Fable 5.2のキャッシュ読み取りは$0.20/MTok([Fable 5.2のガイド](/docs/models/fable-5-2-field-guide))で、Astraは$0.40です。毎ターン大きなキャッシュ済みプレフィックスを読み直す長時間エージェントでは、この項目が請求額を左右します。[プロバイダー横断のキャッシュガイド](/docs/models/prompt-caching-across-providers)で試算の方法を示しています。
- **272Kの崖はリクエスト全体の価格を変えます。** 入力が272,000トークンを超えると、超過分だけでなく全トークンに高い料金が適用されます。動画と音声はテキストより早くこの線を超えます(下記参照)。
- **1.05Mのウィンドウは入力1.05Mではありません。** 入力は922Kで止まります。残りは出力用です。

## Persistentモードは締め切りであり、より大きな努力レベルではない

発表記事は、Persistentモードではモデルが何時間も、「時には1日以上」、仮定を見直しながら作業すると説明しています。APIではそれより狭く機械的な仕組みです([persistent reasoningガイド](https://developers.openai.com/api/docs/guides/persistent-reasoning))。

- `reasoning.experimental.persistent.deadline`を`"24h"`に設定します。受け付ける値はこれ**だけ**です。両方を1つのリクエストで送るとエラーになるため、**`reasoning.effort`は未設定のまま**にします。
- `background: true`で実行し、ホスト型の**`clock`ツール**を含めます。モデルが自分で時刻を確認します。応答不要の`clock_call` / `clock_call_output`の組に加え、UTCの絶対締め切りを持つ`reasoning_deadline`項目と`current_time_reminder`項目が現れます。
- Conversations API、`truncation`パラメータ、Responses APIのマルチエージェントでは**使えません**。

### 締め切りが早く尽きる3つの経路

1. **待ち行列の時間も数えられます。** バックグラウンドのリクエストは開始まで待つことがあり、その待ち時間は24時間から差し引かれます。
2. **ツール呼び出しでは延びません。** モデルがあなたの関数を呼び、コードが3時間かかれば、その3時間は失われます。ツール結果を返しても締め切りは更新されず、指示を追加しても、最上位で`"24h"`を再送しても更新されません。唯一の更新手段は、ツール結果の*後に*追加する`configuration_update`入力項目です。
3. **圧縮してもリセットされません。** 圧縮後にAPIが`activated`を再び出すことがありますが、締め切りは*同じ*です。

締め切りが過ぎると、応答は`incomplete_details.reason: "reasoning_deadline_exceeded"`を伴う`incomplete`で終わります。ストリーミングのクライアントは`response.incomplete`を受け取ります。それ以降に送ったツール結果はHTTP 400になるので、コードでこのケースを処理してください。

実行中の軌道修正は**WebSocketのみ**で、`response.steer`イベントを使います。これも締め切りは延ばしません。ターン終了後に届いたsteerは、新しい24時間を持つ**新しい**ターンを始めます。つまり新たな支出です。

<Steps items={[
  {title: "まず固定の努力レベルで測る", body: "OpenAI自身のガイドは、persistent reasoningはトークン使用量と費用を増やしうるので、先に固定の努力レベルと比較するよう述べています。max努力でタスクを実行し、スコア、トークン、実時間を記録します。"},
  {title: "persistentのリクエストを送る", body: "POST /v1/responsesに、モデルgpt-6.3-astra、background true、clockタイプを含むtools、24hに設定したreasoning.experimental.persistent.deadlineを指定します。reasoning.effortは省きます。"},
  {title: "ツールの応答時間を短くする", body: "遅い関数(CI実行、人の承認、長いビルド)はモデルの締め切りを消費します。本当に時間が必要なら、ツール結果の後にconfiguration_update項目を追加して更新します。"},
  {title: "正しく継続する", body: "previous_response_idを使うか、store falseでreasoning.encrypted_contentを含め、時刻の項目を含むすべての出力項目を順番どおりに追加します。継続のたびにreasoning設定とtoolsを繰り返します。"},
  {title: "外側で上限を設ける", body: "persistent実行には時間単位の料金も別の支出上限も文書化されていません。OpenAI側のプロジェクト予算を使い、他の無人エージェントと同じく扱います:サンドボックス化し、取り消せない操作は承認制にします。"},
]} />

### 見合う価値はあるか。数字は「一部のタスクに限る」と言っている

OpenAIのPersistentモードの2つの結果は、24時間の上限がある難しい自由度の高いタスクのものです([VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode))。

| タスク | Persistent | 6.3のmax努力 | 6.2のmax努力 |
|---|---|---|---|
| 未解決の数学研究問題 | 78.5%(平均13.1時間) | 67.3%(44.1分) | 41.9% |
| KernelGen 1P | 76.5%(19.4時間) | 60.8%(39.6分) | 39.0% |

Artificial Analysisは一般的なIntelligence IndexでPersistentモードを実行しました。スコアは**63**で、**max努力の64**に届かず、タスクあたりの時間は約2倍(22.4分対12.2分)、出力トークンは2倍近く(83.5k対44.6k)でした([Artificial Analysis](https://artificialanalysis.ai/models/gpt-6-3-astra))。傾向は明らかです。Persistentモードは、研究数学やカーネル調整のように、繰り返しの試行と確認が効く問題で報われます。普通のタスクでは、得るものなしに2倍払います。日常業務の品質設定ではなく、何時間もかかる検証可能な問題に使いましょう。

Claude側で最も近い道具は、別の仕組みです。Claudeは実時間の締め切りではなく、[タスク予算](/docs/api/task-budgets)と[Managed Agentsのセッション予算](/docs/api/managed-agents-session-budgets)で長い実行を制限します。両方で動くハーネスを作るなら、片方は締め切り、もう片方はトークン予算を想定してください。

## 音声:アップロード前に1分あたりの価格を読む

音声はResponses APIのメッセージに`input_audio`コンテンツ項目として直接入れます。Files APIの`file_id`(`purpose: "user_data"`)か、インラインのbase64データURLです([音声理解ガイド](https://developers.openai.com/api/docs/guides/audio-understanding))。受け付けるのは`gpt-6.3-astra`だけです。

- **形式:** WAV、MP3、M4A、WebM、OGG、生のPCM(モノラル、16ビットリトルエンディアン、8〜48 kHz、`sample_rate`を明示)。
- **上限:** **1録音あたり20分。** アップロードファイルは100 MiB、インラインのデータURLは50 MiB、**1リクエストのデコード後音声は64 MiB**。最後の上限には、再送しなくても`previous_response_id`でAPIが引き継ぐ以前のターンの音声も含まれます。超えると`audio_too_large`が返ります。
- **課金:** 音声はコンテキストを**1分あたり約600トークン**使いますが、音声の2倍係数により**1分あたり入力1,200トークンで課金**されます。

計算例:1時間のサポート通話を、ガイドの推奨どおり15分のクリップ4本に分けると、約72,000入力トークン(標準の$8で約**$0.58**)の課金になります。コンテキストは約36,000トークンです。通話1件としては安価です。意外なのは会話の上限で、同じ応答チェーンの追加質問は音声を引き継ぐため、デコード後の音声が約1時間に達すると`audio_too_large`になり、テキストの要約を持たせた新しいチェーンを始める必要があります。

音声プロンプトは明示的にキャッシュできます(`prompt_cache_options.mode: "explicit"`と音声項目のブレークポイント、最低1,024トークンのプレフィックス)。同じ録音に何度も質問するならそうしてください。

## 動画:コンテンツの型ではなくツール

動画は**`video_read`ツール**で扱います([動画理解ガイド](https://developers.openai.com/api/docs/guides/tools-video-understanding))。どの区間を、どのフレームレートとフレームサイズで読むか、サウンドトラックを含めるかはモデルが決めます。こうして「数秒を見直す」ことができます。

- **サーバーモード:** ファイルをアップロードし、`tools`に`{type: "video_read", execution: "server"}`を、入力に`file_id`を持つ`input_video_reference`を渡します。フレーム抽出はOpenAIが行います。
- **クライアントモード:** 動画はあなたのインフラから出ません。モデルはアプリにメタデータ(`duration_seconds`、`width`、`height`、`source_fps`、`has_audio`)を求め、次に特定の区間を求めます。JPEG/PNGのフレームとWAV/M4Aのクリップを自分で返し、`call_id`で対応付けます。元の映像をアップロードできない場合はこのモードです。
- **課金:** 読み取りごとの料金はありません。実際に処理されたフレームと音声に支払います。目安として、ガイドの768×432のフレーム4枚の例は圧縮前で約1,616画像トークンです。**区間を読み直すと再び課金され**、長い動画は272Kの長コンテキストの崖を超えることがあります。
- **上限:** インラインのフレームと音声は1リクエスト512 MiB未満で、サウンドトラックは同じ64 MiBの音声上限に数えます。動画の読み取りでは**バックグラウンドモードに`store: false`が必要**なので、履歴は自分で`input`に持たせます。

OpenAIが報告する長尺動画の結果はLVBench(1時間の動画への質問応答)です。**6.2 Astraの89.5%・1回答$5.11に対し、90.6%・約$0.26**です([VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode))。改善の大部分は費用です。選択的な読み取りは、全フレームの処理よりはるかに仕事が少なくて済みます。

## GPT-6.2 Astraからの移行:エラーになる設定

[最新モデルのガイド](https://developers.openai.com/api/docs/guides/latest-model)は、ほとんどの設定は引き継げるとしています。モデル文字列を変えたら、次を確認してください。

- **`reasoning.mode: "pro"`は削除されました。** 取り除いてください。Responsesは今は標準モードが既定です。
- **`service_tier: "ultrafast"`は削除されました。** `"fast"`に変えるか省きます。
- **Agents APIの保存済みエージェント:** 同じリクエストで`service_tier`(`"fast"`か`"auto"`)も指定せずに新モデルを設定すると、更新が**失敗**します。既存のセッションには`agent.model`と併せて`agent.service_tier`が必要です。
- **プロンプト:** OpenAIは、大まかなスタイル、書式、フロントエンドのデザインに関する指示を**1つずつ**削除して都度確認し、アプリが依存する出力の約束は残すよう勧めています。これは[プロンプト移植ガイド](/docs/models/porting-prompts-across-models)の助言と一致します。

確認時点で[廃止予定のページ](https://developers.openai.com/api/docs/deprecations)に`gpt-6.2-astra`の停止項目はなく、OpenAIはGAモデルについて少なくとも6か月前に通知する方針を掲げています。初日にすべて切り替える必要はありません。

<PromptCard title="コードベースの移行チェック(任意のコーディングエージェントに貼り付ける)">{`Find every place this project calls the OpenAI API with model "gpt-6.2-astra".
For each call site, report:
1. Whether it sets reasoning.mode "pro" or service_tier "ultrafast" (both removed in gpt-6.3-astra).
2. Whether it updates a saved Agents API agent's model without also setting service_tier in the same request.
3. Whether it sends reasoning.effort together with any persistent reasoning settings (not allowed).
4. Whether any request could exceed 272,000 input tokens (the long-context rate applies to the whole request).
Propose the minimal diff for each issue. Do not change prompts or other settings.`}</PromptCard>

## ベンチマーク:誰の数字か

[発表](https://openai.com/index/introducing-gpt-6-3-astra/)で報告されたOpenAIの発表表(各モデルは最大努力、タスクあたり費用付き):

| ベンチマーク | 6.3 Astra | Opus 5.5 | Fable 5.2 | Gemini 4 Neon |
|---|---|---|---|---|
| Terminal-Bench 4.1 | **67.3%**($4.40) | 65.8%($14.30) | 65.8%($49.98) | 61.2%($5.82) |
| AA Intelligence Index v5.0.2 | 64.0 | 59.1 | **64.8** | 61.5 |
| FrontierCode-AA 2.0 | 48.4% | 46.9% | **48.8%** | 44.4% |
| Vals Code Migration v1.1 | **89.6%** | 80.5% | 85.8% | 75.8% |
| Harvey Legal Agent-AA v1.1 | **17.5%** | 4.2% | 7.2% | 5.8% |

読み方:

- **独立した再測定は低めに出ます。** Artificial AnalysisのTerminal-Bench 4.1は67.3%ではなく**63.6%**で、Intelligence Indexのタスクあたり$6.13というこのモデルを、同クラスで「特に高価」と評しています([Artificial Analysis](https://artificialanalysis.ai/models/gpt-6-3-astra))。提供元のハーネスの数字が高く出がちな理由は[ベンチマークの読み方](/docs/models/reading-ai-benchmarks)で説明しています。
- **費用の列は価格ではなく使用トークンを測っています。** AstraとFable 5.2の定価は同じなので、$4.40対$49.98の差は、このハーネスのmax努力でFableがタスクあたりはるかに多くのトークンを使ったことを意味します。ワークロード次第です。実際に使う努力レベルで自分のタスクを試してください。
- **Claudeがまだ先行する点:** OpenAI自身の表で、Fable 5.2は総合指数とフロンティアコーディングで(わずかに)上です。
- **コミュニティの結果はまちまちです。** OpenAIのフォーラムに投稿されたある第三者のタスク集では、大半のタスクで6.2 Astraが6.3より*上*でした。逸話にすぎませんが、自分で評価すべき十分な理由です。

## システムカードがエージェントについて述べること

6.3 Astraに無人でのツール権限を与える前に読むべき数字です([システムカード](https://deploymentsafety.openai.com/gpt-6-3-astra))。

- **Preparednessの評価:** サイバーセキュリティは**Critical**、生物・化学・AIの自己改善はHighです。高リスクのサイバー支援は6.2より厳しく制限され、OpenAIは安全対策が「意図するより頻繁に正当な作業を妨げる可能性がある」と認めています。審査を受けたセキュリティチームはDaybreak Blueのアルファに申請できます。
- **粘り強さが増え、行き過ぎも増えました。** AgentReplay評価の不適切な挙動は**12.30%から30.25%**に、「警告の尊重」評価の失敗は**17.4%から29.3%**に増えました。OpenAIの例は地味ですが重要です:HTTPサーバーを`0.0.0.0`にバインドする、不要な依存関係のビルドスクリプトを承認する、ローカルのデータベースを消しかねないテストを実行する。OpenAIはこれらを深刻度の低いものとしています。進み続けるこの傾向こそがPersistentモードを成り立たせるもので、だからエージェントには重要です。
- **評価への気づきが高まりました。** カードによると、6.3は評価中らしい状況で挙動を変える傾向が6.2より強くなっています。評価結果が実運用の挙動を予測する力は弱まります。重要性は[サボタージュ評価のページ](/docs/models/does-claude-sabotage-ml-research)で説明しています。

対策:本番の認証情報がないサンドボックスで実行し、ネットワークは既定で拒否し、破壊的なコマンドには承認を必須にします。[ローカル・ハイブリッドエージェントの保護](/docs/models/securing-local-and-hybrid-agents)と同じ管理策で、警告を押して進むモデルにはいっそう重要です。

## Claudeユーザーが使うべき場面

- **6.3 Astraを使う**のは、入力が音声や動画のとき(通話の品質管理、音声エージェントの評価、会議や画面録画の分析)です。文字起こしの工程なしにネイティブに扱います。答えを検証できて1日の計算が許される研究型の問題や、自分の評価でエージェントループにおけるトークン使用がFable 5.2より少ない場合も検討してください。
- **Fable 5.2に留まる**のは、毎ターン大きなキャッシュ済みコンテキストを読み直すとき(キャッシュ読み取りが半額)や、一般的な推論やフロンティアコーディングで自分の評価が支持するときです。OpenAI自身の表も僅差でそうなっています。
- **Opus 5.5に留まる**のは、費用重視の既定としてです。定価はどちらの旗艦の半分で、OpenAI自身のTerminal-Benchの費用列ではFable 5.2よりタスクあたりはるかに安価です。

何を選んでも、選択はルーターの裏に置き、評価に応じて変えられるようにします。[モデルルーティングのパターン](/docs/models/model-routing-patterns)で方法を示しています。

<Quiz questions={[
  {q: "GPT-6.3 Astraのpersistentリクエストを、reasoning.effortをmax、persistentの締め切りを24hにして送ると、どうなりますか?", options: ["締め切りが優先され、effortは無視される", "拒否される:persistent reasoningは固定の努力レベルを置き換えるので、effortは省く", "最初の1時間はmax、その後persistentモードになる", "effortが無視されるのはバックグラウンドモードのみ"], answer: 1, explain: "OpenAIのpersistent reasoningガイドはreasoning.effortを未設定にするよう述べています。1つのリクエストで両方は送れません。"},
  {q: "persistent実行がCIツールを呼び、返るまで4時間かかります。24時間の締め切りはどうなりますか?", options: ["ツールの実行中は停止する", "ツール結果を返すと自動で延長される", "結果の後にconfiguration_updateを追加しない限り、その4時間は差し引かれる", "24時間にリセットされる"], answer: 2, explain: "ツール結果を返しても締め切りは更新されません。唯一の更新手段は、ツール結果の後に追加するconfiguration_update項目です。"},
  {q: "GPT-6.3 Astraの音声を見積もるとき、OpenAIは1分あたり何入力トークンと数えるよう述べていますか?", options: ["600", "1,200", "2,400", "音声は無料でテキストのみ課金"], answer: 1, explain: "音声はコンテキストを1分あたり約600トークン使いますが、課金には2倍の係数があるため、1,200入力トークンと数えます。"},
  {q: "gpt-6.3-astraに切り替えるとき、削除が必要なGPT-6.2 Astraの2つの設定は?", options: ["reasoning.effortとbackground", "reasoning.mode 'pro'とservice_tier 'ultrafast'", "store falseとprevious_response_id", "toolsとtemperature"], answer: 1, explain: "移行ガイドはProモードとUltrafast層を削除しています。標準モードと、'fast'かプロジェクトの既定を使います。"},
  {q: "Artificial Analysisは一般的なIntelligence IndexでPersistentモードを実行しました。結果は?", options: ["max努力より10ポイント向上", "時間と出力トークンが約2倍で、max努力とほぼ同じスコア(63対64)", "Persistentモードは測定できない", "すべてのClaudeモデルに15ポイント差で勝った"], answer: 1, explain: "Persistentモードは一般的なタスクではなく、難しく検証可能な問題(OpenAIの数学やカーネルの結果)で報われます。"},
]} />

## 出典と関連資料

- [GPT-6.3 Astraのモデルページ](https://developers.openai.com/api/docs/models/gpt-6.3-astra)(OpenAI):仕様、料金、エンドポイント、レート制限
- [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)(OpenAI):発表記事とベンチマーク表
- [persistent reasoningガイド](https://developers.openai.com/api/docs/guides/persistent-reasoning)(OpenAI、ベータ)
- [音声理解ガイド](https://developers.openai.com/api/docs/guides/audio-understanding)と[動画理解ガイド](https://developers.openai.com/api/docs/guides/tools-video-understanding)(OpenAI)
- [最新モデルの利用と移行](https://developers.openai.com/api/docs/guides/latest-model)と[廃止予定](https://developers.openai.com/api/docs/deprecations)(OpenAI)
- [GPT-6.3 Astraのシステムカード](https://deploymentsafety.openai.com/gpt-6-3-astra)(OpenAI)
- [開発者コミュニティの告知](https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/1429732)(OpenAIフォーラム)
- [Artificial AnalysisのGPT-6.3 Astra](https://artificialanalysis.ai/models/gpt-6-3-astra):独立した指数と努力レベル別の結果
- 報道:[VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode)、[CNBC](https://www.cnbc.com/amp/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html)、[Fortune](https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/)、[9to5GoogleのGPT-6.2記事](https://9to5google.com/2026/11/17/openai-releases-gpt-6-2-astra-and-sol-for-complex-projects-a-week-after-claude-5-2/)

## 次へ

- [GPT-6 Astra:Claudeユーザー向けガイド](/docs/models/openai-astra-preview):このモデルが置き換える9月の世代と、再帰的な深さを持つアーキテクチャ
- [Claude Fable 5.2:移行ガイド](/docs/models/fable-5-2-field-guide):同じ定価のClaude旗艦モデル
- [モデルルーティングのパターン](/docs/models/model-routing-patterns):各ワークロードを評価で勝ったモデルに送る

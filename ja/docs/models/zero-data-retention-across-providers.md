# プロバイダー横断のゼロデータ保持:実際に何をカバーするのか

> Source: https://derob98.github.io/ailmanac/ja/docs/models/zero-data-retention-across-providers · AILmanac (CC BY 4.0) · last verified 2026-12-23

ZDR は、機能ごと・組織ごと・プラットフォームごとの設定であり、切り替えれば済む単一のスイッチではありません。Anthropic、OpenAI、Google Vertex、OpenRouter での意味、対象外なのに成功してしまう機能、静かにオプトアウトされる Web 検索のバージョン、安全上の保持を許可する OpenRouter の既定値、そして OpenRouter の新しい Verified ZDR 監査が加えるもの。

<LevelBadge level="advanced" />

「うちは ZDR です」は、AI の調達で最もよく聞く言葉のひとつであり、最も不正確な言葉のひとつでもあります。
主要なプロバイダーはどこも何らかの**ゼロデータ保持(Zero Data Retention)**を提供しており、その定義はそれぞれ異なります。
さらに、どこも**機能ごと**、**組織またはプロジェクトごと**、**プラットフォームごと**に適用します。ZDR 契約の下でもリクエストは成功し、
エラーを返さないまま、データのコピーがどこかに残ることがあります。

**2026年12月21日**、OpenRouter は **Verified ZDR** を開始しました。これは既存の ZDR ラベルの上位ティアで、
プロバイダーは自社のコードとインフラに対する四半期ごとの独立監査、または大手ベンダー向けのセキュリティ評価に合格する必要があります。
この開始が投げかける問いが、このページの答えるものです。*あなたが頼りにしている ZDR の約束を裏付けているものは何で、どこまでが範囲なのか?*

<Callout type="objectives" items={[
  "ZDR が機能ごと・組織/プロジェクトごと・プラットフォームごとに範囲が決まる理由と、リクエストが成功しても何の証明にもならない理由を説明できる",
  "ZDR の対象外となる Anthropic の機能を見抜く(既定でオプトアウトされる Web 検索・Web フェッチのバージョンと、その1行の修正を含む)",
  "OpenAI の ZDR が強制するもの(store=false)と、なお保持されるもの(ステートフルなエンドポイント、フラグが立った画像、一時的なバックグラウンド状態)を知る",
  "ゼロ保持を望んでも Google Vertex のどの機能がデータを保存するのか、そして直接 API での ZDR 承認がクラウドには引き継がれない理由を知る",
  "OpenRouter で zdr=true が本当に ZDR のみを意味するよう設定し、Verified ZDR が何を上乗せするかを知る",
]} />

<VerifyNote lastVerified="2026-12-23" source="Anthropic 'API and data retention', OpenAI 'Data controls in the OpenAI platform', Google Cloud 'Vertex AI and zero data retention', OpenRouter ZDR docs and the 21 Dec 2026 Verified ZDR announcement" />

## 考え方:ZDR はスイッチではなく行列

プロバイダーごとの詳細に入る前に、3つの事実を押さえてください。以下で扱うすべてのプロバイダーで成り立ちます。

1. **ZDR はアカウントではなく、エンドポイントと機能を対象にします。** 通常の推論呼び出しは、ほぼ常に対象です。
   ステートフルな機能は対象外です。バッチジョブ、ファイル保存、ホスト型コードコンテナ、サーバー側の会話オブジェクト、エージェントセッション。
   これらはデータを保持するために存在するので、保持します。
2. **対象外の機能は、通常ブロックされません。** Anthropic ははっきり述べています。ZDR の下でも
   「API が機能をブロックしてくれると当てにしてはいけない」。対象外の機能を呼ぶと、その機能が扱うデータには
   その機能の通常の保持ポリシーが適用されます。リクエストは `200 OK` を返します。
3. **ZDR は持ち運べません。** 一度に有効になるのは、1つの組織、プロジェクト、またはクラウドプロジェクトです。
   Anthropic は、同じアカウントの新しい組織へ拡張しません。Google は、直接の Anthropic API や OpenAI API での
   ZDR 承認は、同じモデルを Vertex 経由で呼ぶ場合には適用されないと明言しています。

どのプロバイダーもポリシーに書いている4つ目の事実があります。**フラグが立ったコンテンツは例外です。** ZDR が取り除くのは*日常的な*保存です。
不正利用対応のための保持は取り除きません。この側面は
[安全パイプラインの観点](/docs/security/who-reads-your-ai-chats-safety-review-escalation)で詳しく扱っています。このページは機能とルーティングの側面を扱います。

## Anthropic:3つの取り決めと機能表

Anthropic は現在、Claude API のデータ取り扱いについて**3つ**の取り決めを文書化しています。

- **Legacy ZDR。** 応答が返った後、法令遵守や不正対策に必要な場合を除き、プロンプトと応答は保存されません。
  営業担当またはアカウントチーム経由で入手し、組織ごとに有効化されます。
- **Enterprise Frontier Safeguards(EFS ZDR)。** ベータ版です。EFS での「保存されない」は、*Anthropic によって*
  保存されないという意味です。安全関連データは封印され、代わりに**あなた自身の**ストレージに書き込まれます。EFS は、
  Anthropic がデータを保持しない形で一部の Covered Models を使う経路でもあります。
- **HIPAA 対応。** PHI のための、より広い保護措置であり、即時削除ではありません。PHI を扱うなら Anthropic が案内するのはこの取り決めで、
  ZDR も併せて必要というわけではありません。

### ZDR の対象外となる機能

これらの機能はすべて、すでに呼び出している API を使うもので、API は使用を止めません。

| 機能 | ZDR の対象か | 保持されるもの |
| --- | --- | --- |
| Messages、トークン数カウント、プロンプトキャッシュ、引用、インライン PDF、メモリツール(クライアント側)、bash/テキストエディタ/コンピュータ使用(クライアント側) | はい | 応答後は何も保持されない(プロンプトキャッシュの KV データはキャッシュの TTL の間メモリに残る) |
| 構造化出力 / `strict: true` ツール | はい(条件付き) | **JSON スキーマ**が最後の使用から最大24時間キャッシュされる |
| キャッシュ診断 | はい(条件付き) | ハッシュとトークン数推定からなる短命のフィンガープリント |
| Batch API | **いいえ** | 29日間保持 |
| Files API | **いいえ** | ファイルを削除するか期限切れになるまで |
| コード実行 / プログラムによるツール呼び出し | **いいえ** | コンテナのデータは最大30日 |
| MCP コネクタ、Agent Skills | **いいえ** | 標準ポリシー |
| メッセージスレッド | **いいえ** | 暗号化してメモリに保持され、最後の使用から1時間以内に削除 |
| Managed Agents(Anthropic ホスト) | **いいえ** | セッションの記録は削除するまで残る |
| Console / Workbench | **いいえ** | 一切対象外 |

構造化出力の「条件付き」の行は見落としやすい点です。Anthropic の HIPAA ガイダンスによれば、コンパイルされたスキーマはメッセージ内容とは別にキャッシュされ、
**同じ保護を受けません**。機微な値をプロパティ名、`enum` の値、`const` の値、`pattern` の正規表現に入れず、メッセージの中に入れてください。

### Web 検索の落とし穴

Anthropic の新しいサーバーツール、**`web_search_20260209`** と **`web_fetch_20260209`**、およびそれ以降のバージョンは、
**既定では ZDR の対象外**です。理由は動的フィルタリングです。ツールごとに `"allowed_callers": ["direct"]` で無効にでき、
ツールは ZDR の下に戻ります。結果が良いからと新しいツールバージョンに上げた場合、同じ変更で ZDR から外れている可能性があります。

```json
{
  "type": "web_search_20260209",
  "name": "web_search",
  "allowed_callers": ["direct"]
}
```

Anthropic について、知っておくと役立つ細かな点が2つあります。

- **ZDR 組織はブラウザから API を呼べません。** クロスオリジン(CORS)リクエストは拒否されるため、
  自前のバックエンド経由で呼び出してください。
- **Covered Models には保持が必要です。** Fable、Mythos、そして12月21日以降は **Opus 5.6** も、
  組織が ZDR での利用資格を満たさない限り30日間の保持が必要です。それがない ZDR 組織からのリクエストは
  `400 invalid_request_error` を返します(Mythos は `404`)。通常の対処は、30日保持を有効にした別のワークスペースを用意することです。
  モデル側の詳細は [Opus 5.6 フィールドガイド](/docs/models/opus-5-6-sonnet-5-6-field-guide)にあります。

## OpenAI:ZDR と Modified Abuse Monitoring

OpenAI の既定では、プロンプトと応答を含みうる不正利用監視ログが**最大30日間**保持されます。承認された顧客は、
組織全体またはプロジェクトごとに、2つの制御のいずれかを選びます。

- **Modified Abuse Monitoring** は、すべてのエンドポイントで、あなたのコンテンツを不正利用ログに残しません。
  プラットフォームの全機能は引き続き使えます。
- **Zero Data Retention** も同じことを行い、さらに `/v1/responses` と `/v1/chat/completions` で
  リクエストが `store: true` を送っていても **`store` を `false` に強制**します。

OpenAI で ZDR が変えないもの:

- **ステートフルなエンドポイントは状態を保持します。** Conversations、ChatKit スレッド、Assistants/スレッド、ベクトルストア、ファイル、
  ファインチューニング、`/v1/agents` は、すべて ZDR の対象外と明記されています。削除されるまでデータを保持します。
  Assistants のオブジェクトは削除の**30日後**に消去され、削除しなければ**無期限**に保持されます。
- **フラグが立った画像やファイルは保持されます。** すべての画像・ファイル入力は CSAM のスキャンを受け、
  陽性の結果は*ZDR の下でも*人手によるレビューのために保持されます。
- **一部の状態は一時的です。** プロンプトキャッシュは、暗号化された KV テンソルを GPU ローカルのストレージに最大24時間保持することがあります。
  バックグラウンドモードの応答は、取得できるようにおよそ10分間ディスクに書き込まれます。ホスト型コンテナ(コードインタープリタ、ホスト型シェル、
  ホスト型スキル)は、稼働している間、一時的なストレージに書き込みます。
- **プロジェクト設定でオプトアウトできます。** プロジェクトを **None** に設定でき、そのプロジェクトでは組織レベルの制御が無効になります。
  組織だけでなく、プロジェクトの設定も監査してください。

OpenAI は、事前の書面通知のうえで、特定の顧客に対して特定のモデルを ZDR の対象外にする権利も留保しています。
取り決めに応じて「Safety Retention」または「Private Retention with Private Safety Processing」と呼ばれます。
今日あるモデルで ZDR が使えても、すべてのモデルで使えることは保証されません。

## Google Vertex:既定で保存する機能

Vertex と ZDR についての Google のページは、ほとんどが無効化または回避すべきもののリストです。

- **Google 検索によるグラウンディング**は、派生クエリとコンテキストを最大**3日間**保存し、Google はこれを無効にする方法はないと述べています。
  ZDR 向けに推奨される代替は Web Grounding for Enterprise です。
- **Google マップによるグラウンディング**は、プロンプト、コンテキスト、出力を**30日間**保存し、こちらもオプトアウトできません。
- **暗黙的キャッシュは既定で有効で、2つの階層があります。** インメモリキャッシュはデータを最大24時間保持します。
  **永続キャッシュ**は、メモリが満杯になると派生 KV データを暗号化ストレージに**保存(at rest)**として書き出し、やはり24時間以内に削除されます。
  ポリシーで保存データを禁じているなら、プロジェクトごとに永続キャッシュを無効にするか、キャッシュ全体を無効にしてください。
- Live API の**セッション再開**は、有効にするとセッションデータを最大24時間保持します。既定では無効です。
- BigQuery への**リクエスト/レスポンスのログ記録**は、既定では無効です。有効にすれば、設計どおりデータが保存されます。

Vertex 上のパートナーモデルはそれぞれのプロバイダー自身のルールに従い、そのルールは引き継がれません。

- **Claude Opus 5.6、Fable、Mythos モデル**は Advanced AI に指定されています。Google は、それらのプロンプトと応答を既定で最大**30日間**ログに残します。
  Vertex で Fable と Mythos の ZDR を得るには、**Google Cloud プロジェクト**を Anthropic の EFS に登録する必要があります。
  Opus 5.6 については、アカウントチームに問い合わせるよう Google は述べています。
- **Vertex 上の OpenAI フラッグシップモデル**も既定で30日間ログに残ります。Google は、
  **`store: false` を設定してもそこでは ZDR が有効にならない**と明言しています。ZDR はプロジェクトごとに承認を受ける必要があります。

<Callout type="warning" title="同じモデル、別のプラットフォーム、別の保持">
ワークロードを、プロバイダーの直接 API からクラウドマーケットプレイス上の同じモデルへ(あるいはその逆に)移すことは、
データ保持の変更です。保持の再確認は、移行の後ではなく移行作業の一部として行ってください。
</Callout>

## OpenRouter:ティア、既定値、Verified ZDR

ルーターは層をひとつ加えます。ルーティングの判断こそが ZDR が強制される場所です。OpenRouter はすべてのエンドポイントに、次のいずれかのデータポリシーを付けます。

| ティア | 意味 |
| --- | --- |
| **Retention and Training** | プロバイダーのポリシーに従い、保存や学習への利用がありうる |
| **Provisional** | 新しい、または未検証のプロバイダー。ZDR とは見なされず、オプトインしない限りオフ |
| **Safety Retention** | プロンプトと応答を、フラグの有無に*かかわらず*、不正利用防止のためだけに保持することがある。学習には使われない |
| **Standard ZDR** | プロバイダーが保持なしを証明済み。OpenRouter がカナリアとフィンガープリントで継続的にテストする |
| **Verified ZDR** | Standard ZDR に加えて**四半期ごとの独立監査**(大手クラウドと自社ラボは、合格した Stripe のベンダーセキュリティ評価)がある |

OpenRouter がエンドポイントのポリシーを明確に確認できない場合、そのエンドポイントは**保持し、学習に使う**ものと見なします。

### 人を驚かせる既定値

プライバシー設定、ガードレール、またはリクエストの `provider.zdr: true` で ZDR を強制するとき、
**Safety Retention** のエンドポイントを含めるかどうかも選びます。選ばなければ、**セルフサーブのアカウントは Safety Retention を許可**し、
ZDR のみが既定になるのはエンタープライズアカウントだけです。つまりセルフサーブのアカウントでは、`zdr: true` でも
プロンプトの保持が許されたエンドポイントにルーティングされうるのです。これは特に Google で重要です。**2026年10月18日**以降、Google は Vertex 上の自社モデルに
Safety Retention を要求し、分類器にフラグが立ったプロンプトを最大90日間保持します。つまり
**ZDR のみ**にすると、ほとんどの Google モデルが使えなくなります。

<Steps items={[
  {title: "ZDR のみを明示的に選ぶ", body: "OpenRouter のプライバシー設定で、Safety Retention の選択を両グループ(Google とその他すべてのモデル)で ZDR のみにします。ガードレールでは allow_safety_retention_google と allow_safety_retention_other というフィールドです。ガードレールはアカウントより厳しくすることしかできません。"},
  {title: "必要ならモデルグループごとに強制する", body: "アカウントとガードレールの ZDR は、enforce_zdr_* フィールドでグループ(Anthropic、OpenAI、Google、SpaceXSI、その他)ごとに設定できます。従来の enforce_zdr フィールドは非推奨です。"},
  {title: "リクエストのフラグは下限として使う", body: "provider.zdr: true は、アカウントやガードレールの設定との OR です。1つのリクエストで ZDR をオンにはできますが、上位で設定された強制をオフにすることはできません。"},
  {title: "ツールはルーティングの外にあることを忘れない", body: "ZDR の強制は推論のルーティングにのみ適用されます。プラグインや Web 検索などのサーバーツールは、独自の保持ポリシーを持つサードパーティのサービス上で動くことがあります。ZDR を強制すると、Firecrawl エンジンは拒否されます。"},
  {title: "規制対象データには Verified ZDR を有効にする", body: "Verified ZDR は、ルーティングを監査またはベンダー評価のバッジがあるエンドポイントに限定します(初日で127モデル)。使えるモデルの数は少なくなる見込みです。"}
]} />

<PromptCard title="OpenRouter でのリクエスト単位の ZDR 下限">{`{
  "model": "<provider>/<model-slug>",
  "messages": [{ "role": "user", "content": "..." }],
  "provider": { "zdr": true }
}`}</PromptCard>

### Verified ZDR 監査が実際に確認すること

OpenRouter を使わないとしても、最も借りる価値があるのがこの監査の設計です。出発点は、気まずい観察です。プロバイダーは
**誠実に ZDR を証明しながら、うっかりデータを保持してしまう**ことがあります。アクセスログがオンのまま、デバッグモード、クラッシュダンプ、
期限のないキャッシュ、トラフィックのミラーリングなどによって。そのため監査人は次のことを行います。

- 各リクエストをエッジからロードバランサー、ゲートウェイ、プロキシを経て推論エンジンまで追跡し、コンテンツが平文で見える箇所を記録する。
- ソースコードを調べ、コンテンツや**派生データ**がメモリから出ていくあらゆる経路を確認する。ログ、例外トラッカー、コアダンプ、メトリクスのラベル、キュー、
  そしてコンテンツに結び付けられうるハッシュ、埋め込み、トークン数も含む。
- 読み取り専用のクラウドアクセスで、デプロイされた設定をコードと照合する。ログの保持期間、ストレージのライフサイクルルール、スワップ、メモリスナップショットを含む。
- 合意があれば、システムに**カナリア値**を流し、後でそれを探索する。

プロバイダーは監査人に直接支払うため、ステータスを OpenRouter から買うことはできません。監査人は、過去24か月間のプロバイダーとの有償の関係を
開示しなければならず、完全な報告書はプロバイダーに渡されるのと同時に OpenRouter にも渡されます。監査ルートを最初に通過したプロバイダーは **Modal** です。

注意点が2つあります。第一に、監査はスナップショットです。そのため四半期ごとに繰り返し、継続的なカナリアテストで補強されています。
第二に、定義はまだ異なります。OpenRouter はインメモリのプロンプトキャッシュを保持とは見なしませんが、Google の*永続*キャッシュは派生 KV データを at rest で書き出します。
キャッシュを使うエンドポイントが*あなたの*定義を満たすかどうかは、バッジから推測するのではなく、そのプロバイダーに尋ねるべき問いです。
(この最後の点は、2つの文書を比較した私たちの推論です。)

## 自分のスタックの5分間 ZDR 監査

<PromptCard title="監査プロンプト:実際のデータ保持をマッピングする">{`You are auditing the data retention of an AI integration. For each call site in this codebase:
1. Name the provider, the platform (direct API, Bedrock, Vertex, Foundry, OpenRouter) and the endpoint.
2. List every feature used on that call: batch, files, code execution / hosted containers,
   server-side conversation state, MCP connector, web search or fetch (and the tool version),
   structured outputs, background mode, grounding, caching settings.
3. Flag any feature that is NOT eligible for zero data retention on that platform, and any
   sensitive values placed in JSON schemas.
4. Flag places where the same model is reached through two platforms with different retention.
Output a table: call site | platform | feature | ZDR eligible? | what is kept | fix.
Do not assume a 200 OK means the feature is covered.`}</PromptCard>

<Quiz questions={[
  {
    q: "あなたの Anthropic 組織には Legacy ZDR があります。開発者がコスト削減のため Batch API を追加し、すべてのリクエストが成功しました。データはどうなりましたか?",
    options: ["ZDR の下では API がバッチを拒否するはずなので、何も変わらない", "Batch は ZDR の対象外:そのジョブは29日間のバッチ保持ポリシーに従う", "Batch は Messages 形式を使うので ZDR を引き継ぐ", "メタデータだけが保持される"],
    answer: 1,
    explain: "Anthropic は Batch API を ZDR の対象外(29日間保持)としており、対象外の機能を API がブロックしてくれると当てにしないよう警告しています。リクエストの成功は、カバーされている証拠ではありません。"
  },
  {
    q: "ZDR 組織で web_search_20260209 に上げました。ZDR の対象にとどまるために必要なことは?",
    options: ["何も要らない。Web 検索は常に対象", "ツールに \"allowed_callers\": [\"direct\"] を設定して動的フィルタリングを無効にする", "Batch API に切り替える", "HIPAA 対応を有効にする"],
    answer: 1,
    explain: "20260209 以降の Web 検索と Web フェッチのバージョンは、動的フィルタリングのため既定では ZDR の対象外です。allowed_callers: [\"direct\"] でそれをオフにできます。"
  },
  {
    q: "セルフサーブの OpenRouter アカウントで provider.zdr: true を送り、Safety Retention の設定は一度も変更していません。このリクエストを処理できるエンドポイントはどれですか?",
    options: ["Verified ZDR のエンドポイントのみ", "ZDR のエンドポイントのみ", "ZDR のエンドポイントに加え、Safety Retention のエンドポイント", "学習に使わないエンドポイントならどれでも"],
    answer: 2,
    explain: "選ばなければ、セルフサーブのアカウントは Safety Retention を許可し、エンタープライズアカウントは既定で ZDR のみになります。それらを除外するには、ZDR のみを明示的に選びます。"
  },
  {
    q: "Vertex 経由で OpenAI のフラッグシップモデルを呼び、store: false を設定しました。これは ZDR ですか?",
    options: ["はい、store: false が ZDR のスイッチ", "直接の OpenAI 組織に ZDR がある場合に限る", "いいえ:Google は、store: false ではそこで ZDR が有効にならず、ZDR は Google Cloud プロジェクトごとに承認が必要だと述べている", "はい、Google はパートナーモデルを一切ログに残さないから"],
    answer: 2,
    explain: "Vertex 上の Advanced AI モデルは既定で最大30日間ログに残ります。直接 API での ZDR 承認は引き継がれず、store: false でもそれは変わりません。"
  },
  {
    q: "保存をオフにする方法がないのは、Vertex のどの機能ですか?",
    options: ["インメモリの暗黙的キャッシュ", "Google 検索によるグラウンディング(派生クエリを最大3日間)", "セッション再開", "リクエスト/レスポンスのログ記録"],
    answer: 1,
    explain: "Google は、検索グラウンディングのログは無効にできないと述べ、ZDR には Web Grounding for Enterprise を案内しています。キャッシュはオフにでき、セッション再開とリクエスト/レスポンスのログ記録は既定でオフです。"
  }
]} />

<Flashcards title="ZDR の用語" cards={[
  {front: "Modified Abuse Monitoring(OpenAI)", back: "すべてのエンドポイントで、あなたのコンテンツを不正利用ログに残さず、プラットフォームの全機能は動き続ける。ZDR と違い、store=false は強制しない。"},
  {front: "Safety Retention(OpenRouter)", back: "プロンプトと応答は、フラグの有無にかかわらず、不正利用防止のためだけに保持されることがあり、学習には決して使われない。ZDR のみを選ばない限り、セルフサーブのアカウントでは zdr=true の下でも許可される。"},
  {front: "Verified ZDR", back: "2026年12月21日開始の OpenRouter のティア:Standard ZDR に加え、四半期ごとの独立したコードとインフラの監査(大手クラウドとラボは Stripe のベンダー評価)。"},
  {front: "EFS ZDR(Anthropic)", back: "Enterprise Frontier Safeguards:Anthropic はデータを保存せず、封印された安全関連データは顧客所有のストレージへ。Anthropic の保持なしで一部の Covered Models を使う経路。ベータ版。"},
  {front: "Covered Models", back: "組織が ZDR の資格を満たさない限り30日間の保持が必要な Anthropic のモデル:Fable と Mythos 5.x、Opus 5.6。"},
  {front: "永続キャッシュ(Vertex)", back: "メモリが満杯になると派生 KV データを at rest で書き出す暗黙的キャッシュの階層で、24時間以内に削除される。既定で有効、プロジェクトごとにオフにできる。"}
]} />

<Callout type="takeaways" items={[
  "ZDR は機能ごと、組織またはプロジェクトごと、プラットフォームごとに適用される。基本の推論呼び出しは対象で、ステートフルな機能は一般に対象外であり、エラーは返らない",
  "Anthropic では、ツールのバージョンを確認する:20260209 の Web 検索・フェッチツールは、ZDR の下にとどまるために allowed_callers: [\"direct\"] が必要。機微な値は JSON スキーマに入れない",
  "OpenAI では、ZDR が store=false を強制するが、ステートフルなエンドポイント、フラグが立った画像、短命のバックグラウンドやキャッシュの状態は残る",
  "Vertex では、検索とマップのグラウンディングはオプトアウトなしでデータを保存し、永続キャッシュは既定で at rest に書き込む。直接 API の ZDR は引き継がれない",
  "OpenRouter では、ZDR のみを明示的に選ぶ。Verified ZDR は、ZDR の約束がシステムの実際の挙動と一致するかを確かめる、初の公開された繰り返し型の監査である",
]} />

## 出典と参考資料

- [Anthropic — API and data retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention): Legacy ZDR、EFS ZDR、HIPAA 対応、機能の適格性表、Covered Models、Web 検索・フェッチの動的フィルタリングの例外
- [Anthropic — Enterprise Frontier Safeguards overview](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview): 封印された安全関連データの顧客所有ストレージ
- [OpenAI — Data controls in the OpenAI platform](https://developers.openai.com/api/docs/guides/your-data): ZDR と Modified Abuse Monitoring、エンドポイントごとの保持表、CSAM 画像の例外、バックグラウンドモードとキャッシュの状態
- [Google Cloud — Vertex AI and zero data retention](https://cloud.google.com/vertex-ai/generative-ai/docs/vertex-ai-zero-data-retention): グラウンディングの保存、暗黙的キャッシュと永続キャッシュの制御、Claude と OpenAI のパートナーモデルの ZDR
- [OpenRouter — Zero Data Retention docs](https://openrouter.ai/docs/guides/features/zdr): データポリシーのティア、Safety Retention の既定値、モデルグループごと・リクエストごとの強制、キャッシュの扱い、BYOK とプライベートエンドポイント
- [OpenRouter — Introducing Verified ZDR (21 Dec 2026)](https://openrouter.ai/blog/announcements/verified-zdr/): 監査プログラム、監査人がテストする基準となる ZDR の定義、適格性の経路

## 次へ

- [AI チャットを誰が読むのか:安全性レビューとエスカレーション](/docs/security/who-reads-your-ai-chats-safety-review-escalation): ZDR のもう半分。フラグが立ったコンテンツの行き先と、分類が今も動く理由
- [AI ゲートウェイ:LiteLLM、OpenRouter、Portkey、Vercel](/docs/models/ai-gateways-litellm-openrouter-portkey): マルチプロバイダー構成のどこにルーティング層の ZDR 強制が収まるか
- [プロバイダー横断のサーバー側会話状態](/docs/models/server-side-conversation-state): ZDR から外れる最も一般的な原因であるステートフルな機能

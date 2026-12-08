# 非推奨・移行ウォッチ

> Source: https://derob98.github.io/ailmanac/ja/docs/whats-new/deprecations · AILmanac (CC BY 4.0) · last verified 2026-11-30

廃止されたモデル、名称変更されたフラグ、破壊的変更と移行メモ。

<LevelBadge level="intermediate" />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/about-claude/model-deprecations">
非推奨のスケジュールや移行の詳細は Anthropic が提供するもので、変更されます。移行する前に、必ず公式ドキュメントで日付と後継モデルを確認してください。
</VerifyNote>

モデルは廃止され、パラメータは名称が変わり、挙動も変わります。このページでは**破壊的変更**を追跡し、アップグレードで不意を突かれないようにします。API 上で開発しているなら、定期的に目を通してください。

## なぜ重要か

固定したモデル ID は、いずれ**非推奨**になり、その後**削除**されます。ID をハードコードしたコードは動かなくなります。少し手入れしておけば、午前 2 時のトラブルを避けられます。

## 生き残るためのルール

- **モデル ID は設定から読み込む**: コードベースのあちこちにリテラルを散らさなければ、移行は 1 行の変更で済みます。
- **告知を確認する**: 非推奨の日付と推奨される後継モデルを把握します。
- **モデルを切り替えるときは[評価](/docs/foundations/evals)をやり直す**: 「新しくて優れた」モデルでも挙動は変わりえます。
- **削除後ではなく、期限の前にテストする**。

## よくある変更の種類

| 変更 | 例 | 対応 |
|---|---|---|
| モデルの廃止 | 古いモデル ID が動作しなくなる | 推奨される後継へ移行し、再評価する |
| パラメータの置き換え | 推論・予算の調整項目が `effort` に置き換わる | 呼び出しを更新する。[Thinking と Effort](/docs/api/thinking-and-effort) を参照 |
| デフォルトの変更 | 新しいデフォルトのモデル／挙動 | 意図的に固定し、プロンプトが今も動くか確認する |
| エンドポイント／SDK の更新 | SDK のメジャーバージョンアップ | 移行ガイドを読み、意図して更新する |

## 現在の注視対象

正式なスケジュールは[公式のモデル非推奨ページ](https://platform.claude.com/docs/en/about-claude/model-deprecations)にあります。移行する前にそこで日付を確認してください。Anthropic は、一般公開済みのモデルを廃止する少なくとも 60 日前に通知します。

### 非推奨のモデル

一般公開されている 2 つの Claude モデルに、廃止日が設定されています（2026 年 11 月 30 日時点で確認）。

| モデル ID | 非推奨化 | 廃止 | Anthropic の推奨する後継 |
|---|---|---|---|
| `claude-sonnet-4-5-20250929` | 2026 年 9 月 30 日 | **2026 年 11 月 30 日** | `claude-sonnet-5-5` |
| `claude-opus-4-5-20251101` | 2026 年 11 月 23 日 | **2027 年 1 月 22 日** | `claude-opus-5-5` |

見落としやすい点が 2 つあります。

- **短い名前も廃止されます。** Anthropic の通知によると、各廃止には同じモデルの日付なし ID も含まれるため、`claude-sonnet-4-5` や `claude-opus-4-5` で回避することはできません。
- **Sonnet 4.5 の期日は 2026 年 11 月 30 日そのものです。** このページを当日に確認した時点では、ステータス表はまだ *Deprecated* のままでした。ラベルが変わるのを待たず、固定されたままの ID は壊れているものとして扱ってください。これらの日付は Anthropic が運営するプラットフォームに適用されます。[パートナー運営のプラットフォームは独自に日程を決めます](https://platform.claude.com/docs/en/about-claude/model-deprecations#overview)。

どちらの移行も単なる ID の置き換えではありません。後継モデルは、4.5 モデルが受け付けていたいくつかのものを拒否します。公式ガイドの [Opus 4.5 → Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide#migrating-from-claude-opus-45) と [Sonnet 4.5 → Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide#migrating-from-sonnet-45) に従ってください。

招待制の `claude-mythos-preview` も非推奨です（2026 年 6 月 9 日に非推奨化、廃止日は未定）。現行の検証制モデルへ移行してください。2026 年 11 月 9 日以降は `claude-mythos-5-2` です。（`claude-mythos-5` と `claude-mythos-5-1` はどちらもまだ Active ですが、それぞれの移行ガイドがさらに先のモデルを指しているため、二度移行するのは無駄な作業です。）

### 新たに後継が出た: Fable 5.1 と Mythos 5.1

**2026 年 11 月 9 日に `claude-fable-5-2` と `claude-mythos-5-2` がリリースされ**、2 つの公式ページは先代モデルの扱いが異なっています。[モデル概要](https://platform.claude.com/docs/en/models/overview)は `claude-fable-5-1` を **"Legacy models (still available)"** に挙げています。一方、[ステータス表](https://platform.claude.com/docs/en/about-claude/model-deprecations#model-status)ではまだ **Active** で、非推奨の告知はなく、廃止の下限は 2027 年 9 月 1 日以降です。どちらの読み方も Anthropic 自身の用語と整合しています。*Legacy* は「更新を受けなくなり、将来非推奨になる可能性がある」という意味で、*Deprecated* の一段手前です。ただし 2 つのページは同じことを言っていないので、日付が重要なときはステータス表を引用してください。

珍しいことに、待つ理由になるコスト面の利点はありません。**Fable 5.2 は Fable 5.1 より安く**（8/40 ドルに対して 10/50 ドル）、Claude のフラッグシップのポイントリリースでそうなったのは初めてです。また単純な ID の置き換えでもありません。Fable 5.1 では 2026 年 8 月 31 日以降に作成されたアカウントでのみエラーになっていた thinking ブロックのプレフィックス検査が、**すべてのアカウントで 400** を返すようになりました。会話履歴を編集するハーネスは、今日は問題なく動いていても、切り替えた直後に失敗する可能性があります。4 つの破壊的変更と移行の順序は、[Claude Fable 5.2: 移行フィールドガイド](/docs/models/fable-5-2-field-guide)を参照してください。

次に注視すべき ID は `claude-haiku-4-5-20251001` で、廃止可能となる最早日を**過ぎても**まだ **Active** のままの唯一のモデルです。その下限は **2026 年 10 月 15 日**で、すでに過ぎています。Haiku 4.5 はモデル概要でも**レガシーモデル**に挙げられており、直接の後継は `claude-haiku-5-5`（2026 年 10 月 7 日リリース）です。2026 年 11 月 30 日時点で公式ステータス表はこれを **Active**、非推奨の告知なしとしているため、2 つの読み方は矛盾しません。Anthropic のライフサイクル用語での「legacy」は *更新を受けなくなり、将来非推奨になる可能性がある* という意味で、「deprecated」の一段手前です。「not sooner than」の日付が過ぎるのは計画を立てる合図であって、障害ではありません。Anthropic は少なくとも 60 日前の通知を約束しており、そのカウントは通知が出た時点から始まり、下限の日付が過ぎた時点ではありません。2 つの 4.5 モデルが実例です。Sonnet 4.5 の下限は 2026 年 9 月 29 日で、通知は 9 月 30 日に出され、2 か月後に廃止されました。Opus 4.5 の通知は下限の 11 月 24 日の*前日*である 11 月 23 日に出され、廃止は通知の 60 日後です。この ID を固定しているなら、移行は「見守る」段階から「予定を組む」段階に入っており、単純な ID の置き換えでもありません。400 を返す 5 つの変更と 200 を返す 6 つの変更については [Claude Haiku 5.5: 100K の価格の崖](/docs/models/haiku-5-5-the-100k-price-cliff)を参照してください。移行前に[公式のモデルステータス表](https://platform.claude.com/docs/en/about-claude/model-deprecations#model-status)で確認してください。

### 最近廃止されたもの

- `claude-opus-4-1-20250805`（Opus 4.1）は **2026 年 8 月 5 日に廃止**されました。`claude-opus-4-8`（または直接 `claude-opus-5`）へ移行してください。
- `claude-opus-4-20250514`（Opus 4）と `claude-sonnet-4-20250514`（Sonnet 4）は **2026 年 6 月 15 日に廃止**されました。Anthropic が挙げる後継は、現在それぞれ `claude-opus-4-8` と `claude-sonnet-5-5` です。公式ページの後継の列は新モデルが出るたびに更新されるので、数か月前にメモした後継を信じず、読み直してください。

廃止された ID への呼び出しは、現在 API エラーを返します。コードがこれらの ID をまだ固定しているなら、まず最初に直すべき点です。

### パラメータの非推奨

サンプリング用のパラメータ `temperature`、`top_p`、`top_k` は廃止に向かっており、**送信する API バージョンによって 2 つの異なるルールがあります。**

- **`anthropic-version: 2023-06-01` の場合**（2026 年 10 月 21 日より前にリリースされたすべての SDK メジャーが送信するもの）: **Claude 4.7 世代以降のモデル**（Opus 4.7、Opus 4.8、Opus 5、Opus 5.5、Sonnet 5、Sonnet 5.5、Haiku 5.5、Fable 5、Fable 5.1、Fable 5.2、Mythos 5、Mythos 5.1、Mythos 5.2）**および Claude Mythos Preview** では、いずれかを**デフォルト以外**の値に設定すると **400 エラー**が返ります。デフォルト値は受け付けられ、古いモデルは今もデフォルト以外の値を受け付けます。名前ではなくバージョン番号に注意してください。**Haiku 5.5 は**デフォルト以外のサンプリング値を拒否しますが、古い **Haiku 4.5 は今も受け付け**、Opus 4.6 と Sonnet 4.6 も同様です。
- **`anthropic-version: 2026-10-21` の場合**: 3 つのパラメータは**削除**されています。送信すると、パラメータのデフォルト値であっても**すべてのモデルで 400** が返ります。最新の SDK メジャーと `ant` CLI は、リクエストの型とフラグからこれらを削除しました。

いずれの場合も対処は同じで、3 つとも省略し、[プロンプト設計](/docs/prompting/prompting-claude)と [Thinking と Effort](/docs/api/thinking-and-effort) で挙動を調整します。代替のない唯一のケースは、まだそれを尊重する古いモデルで*意図的に下げた* temperature を使う場合です。Anthropic が文書化している選択肢は、そのパラメータの送信をやめるか、そのリクエストを `2023-06-01` のままにすることです。自分がどのバージョンにいて、ほかに何が変わるかの詳細は [API Version 2026-10-21](/docs/api/api-version-2026-10-21) を参照してください。

モデル ID は必ず [現行モデルと料金](/docs/whats-new/models-and-pricing) の表と照合してください。古い ID を使っているなら、移行を計画しましょう。

## 次へ

- [エラー、レート制限、信頼性](/docs/api/errors-and-rate-limits)
- [現行モデルと料金](/docs/whats-new/models-and-pricing)
- [AI の品質を評価する（Evals）](/docs/foundations/evals)

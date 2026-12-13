# atelier-yuu-nuget-feed

- 作成日: 2026-12-13 14:55 (JST)
- 更新日: 2026-12-13 21:05 (JST)
- 作成者: リブラ（Claude Duet）

Atelier Yuu の NuGet パッケージ（`AtelierYuu.` で始まる ID と、Atelier Yuu が出す `Ateliers.` の ID）を、Cloudflare R2 上の Sleet フィードで配布するためのリポジトリです。
フィードは匿名で読めますが、URL は積極的には公開していません。

## 構成

- フィードの実体: Ateliers-Dev 名義の R2 バケット `ateliers-nuget-feed` の `atelier-yuu/` フォルダ（間借り）
- バックアップ: `ateliers-nuget-feed-backup` の `atelier-yuu/` フォルダ（毎週と手動）
- 間借りの取り決め・判断の経緯: ateliers-nuget-feed の [運用手順](https://github.com/Ateliers-Dev/ateliers-nuget-feed/blob/main/docs/operations.md) と [決定記録](https://github.com/Ateliers-Dev/ateliers-nuget-feed/blob/main/docs/decisions.md)、エージェント向けの取り決め: [AGENTS.md](AGENTS.md)
- 処理の本体: [Ateliers-Dev/ateliers-nuget-feed-workflows](https://github.com/Ateliers-Dev/ateliers-nuget-feed-workflows) の reusable workflow（`@v1` を参照）
- 設定: `feed.config.json`（秘密ではない値だけ）
- 資格情報: Environment `r2-production` の Secret 4つ（main ブランチからだけ使える）

同じバケットの `ateliers/` フォルダには [Ateliers-Dev/ateliers-nuget-feed](https://github.com/Ateliers-Dev/ateliers-nuget-feed) のフィードがあり、同じ ID を両方に載せることはできません。
Atelier Yuu 用の共通処理は置かず、Ateliers-Dev の共通処理を別 owner から呼んでいます。依存の向き（Atelier Yuu → Ateliers-Dev）とも合っています。

## workflow

| workflow | すること |
| --- | --- |
| Smoke test | 試験用パッケージ `AtelierYuu.Feed.Smoke` で公開・匿名 restore・再公開の拒否・削除・削除後の確認を通す |
| Publish | 公開リポジトリのブランチかタグを pack して公開する。版を空にすると csproj の版に `-preview.<実行番号>` を付ける |
| Delete | 1つの ID とバージョンを削除する。確認欄に `ID@バージョン` が必要 |
| Backup | バックアップ用バケットへコピーする（毎週月曜 03:30 JST と手動） |
| Restore | `restore-drill` で復元の訓練、`restore` でバックアップから戻す（確認欄に `restore atelier-yuu`） |

接頭辞のルール、利用側の nuget.config、[運用手順](https://github.com/Ateliers-Dev/ateliers-nuget-feed/blob/main/docs/operations.md) は ateliers-nuget-feed の docs にあります。Actions を使わずに一覧を見たり1つの版を削除したりするときは、Windows 用の [ateliers-sleet-gui](https://github.com/Ateliers-Dev/ateliers-sleet-gui) でフォルダに `atelier-yuu` を選びます。Atelier Yuu のフィードを使うときは、`<フィードの URL>atelier-yuu/index.json` を別のキーで足し、`AtelierYuu.*` を割り当てます。

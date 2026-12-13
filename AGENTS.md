# エージェント向けの取り決め

- 作成日: 2026-12-13 20:00 (JST)
- 更新日: 2026-12-13 21:05 (JST)
- 作成者: リブラ（Claude Duet）

このリポジトリは、Atelier Yuu の NuGet フィード（Ateliers-Dev のバケット `ateliers-nuget-feed` の `atelier-yuu/` を間借り）を操作する workflow を持ちます。処理の本体は [Ateliers-Dev/ateliers-nuget-feed-workflows](https://github.com/Ateliers-Dev/ateliers-nuget-feed-workflows) の `@v1` です。間借りの取り決めと判断の経緯は、Ateliers-Dev/ateliers-nuget-feed の docs/operations.md と docs/decisions.md にあります。

## 書くもの

- 文書、コミットメッセージ、PR は日本語で書く。文書の冒頭には作成日・更新日（JST）・作成者を書く。
- 変更は作業ブランチと PR で行う。main へ直接 push しない。
- 外部の action は full commit SHA で固定する。共通処理は `@v1` で呼び、Secret は名前で渡す（別 owner なので `secrets: inherit` は使えない）。

## マージしてよい条件

- ユウさんから作業を任されていて、CI が通っていれば、エージェントは自分の PR をマージしてよい。
- `feed.config.json` の接頭辞やフォルダ、Environment の名前、定期実行の時刻を変える PR は、ユウさんに確認してからマージする。フォルダは `atelier-yuu` 以外にしない。

## 秘密値

- R2 の資格情報と公開 URL は Environment `r2-production` の Secret にだけ置く。値をソース、ログ、PR、Issue、報告に書かない。値をユウさんに尋ねない。
- バケット名は秘密ではない。

## 本番に触る操作

- Smoke test と、Restore の `restore-drill` は、試験用 ID `AtelierYuu.Feed.Smoke` だけを使うので自由に実行してよい。ただし、このリポジトリの workflow はエージェントの作業場所から起動できないことがあり、その場合はユウさんに実行を頼む。
- Publish で実パッケージを出すのは、ユウさんに頼まれたときだけ。
- 実パッケージの削除、Restore の `restore`、バックアップ側の削除は、ユウさんに確かめてから行う。
- `ateliers/` フォルダ（Ateliers-Dev のフィード）には書き込まない。
- 手元の PC から `sleet push` や `sleet delete` で書き込まない。手元から削除するときは [ateliers-sleet-gui](https://github.com/Ateliers-Dev/ateliers-sleet-gui) を使う。エージェントは GUI からも本番のフィードに書き込まない。

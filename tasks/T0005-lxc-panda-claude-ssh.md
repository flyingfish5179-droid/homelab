# T0005 LXC 100（panda）で Claude の SSH 操作を許可する

状態: 完了
開始日: 2026-12-03
完了日: 2026-12-03

## 目的
- LXC 100（panda）で、Claude が SSH で入ってコマンドを実行してよいことにする（README の「8. Claude の使い方」の「サーバーの操作」）。panda の開発（ビルド・テスト・開発用インスタンスの起動）で、Claude がサーバのコマンドを実行するため。
- 終わったときに、`docs/inventory.md` の LXC 100 の「Claude の操作」が「可」になっている。

## タスク

### 1. 決めたこと
- LXC 100 で、Claude が SSH でコマンドを実行することを許可する（ユーザーの指示）。

### 2. docs を更新する
- `docs/inventory.md`：LXC 100 の「Claude の操作」を「不可」から「可」にした。
- `docs/services/panda.md`：関連タスクに T0005 を追加した。

## 結果

| # | タスク | 実施状況 | 備考 |
|---|---|---|---|
| 1 | 決めたこと | 完了 | |
| 2 | docs を更新する | 完了 | |

- docs反映：あり（`docs/inventory.md`：LXC 100 の「Claude の操作」を「可」に変更。`docs/services/panda.md`：関連タスクに T0005 を追加）
- 関連ファイル・関連タスク：T0003（LXC の作成）、T0004（LXC の中の設定）

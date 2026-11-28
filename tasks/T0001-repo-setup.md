# T0001 リポジトリのひな形を作る

状態: 完了

## やりたいこと
- README.md 10章 1 のとおり、`homelab/` を Git で管理し、GitHub の非公開リポジトリをバックアップ先にする
- README.md 5章の構成でひな形を作る（CLAUDE.md、テンプレート、docs の骨組み）

## メモ（planで決めたこと・判断理由）
- タスク番号：ひな形作成を T0001 にし、Proxmox のインストール（README 5章・10章の例では T0001）は T0002 にずらす
- `configs/zabbix/` などサービスごとのフォルダは、README では例なので作らない。サービスを構築するタスクで作る
- `overview.md` / `network.md` / `hardware.md` は中身のない骨組みを作らず、T0002 で `un150p-proxmox` の内容を振り分けるときに作る
- `.gitignore` には `.DS_Store` だけを書く（macOS が自動で作るファイルを push しないため）

## ログ
### 2026-11-28
- README.md 5章のとおりにフォルダを作成：`docs/services/`、`docs/procedure/build/`（`.gitkeep`）、`docs/procedure/ops/`、`configs/`、`tasks/`
- `git init -b main`、`.gitignore` を作成、origin に `https://github.com/flyingfish5179-droid/homelab.git` を設定
- `CLAUDE.md`、`tasks/_template.md`、`docs/inventory.md`（表の枠だけ）を作成
- `[T0001] リポジトリのひな形を作成` をコミット（985b83a）
- push が失敗：`fatal: could not read Username for 'https://github.com': Device not configured`
  - 原因：Mac に GitHub の認証情報がなく、gh も SSH 鍵もなかった
  - 対応：ユーザーが gh をインストールし、`gh auth login` と `gh auth setup-git` を実行
- 再度 push して成功（main → origin/main）
- `tasks/T0001-repo-setup.md`（このファイル）を追加して push
- README.md の番号をメモの番号の振り方に合わせて修正
  - 5章の構成例：`T0001-repo-setup.md` / `T0002-proxmox-install.md` に変更
  - 4章・6章の Zabbix 構築の例：T0002 を T0004 に変更（T0002 の Proxmox と重ならないように）
  - 10章：各項目にタスク番号（T0001 / T0002 / T0003）を付け、インストールの記録先を `T0002-proxmox-install.md` に変更
- ルールを追記（ユーザーの指示）：タスクに伴うドキュメントの修正は、別タスクにせずそのタスクの中でまとめて行う
  - README.md 6章「対象」と CLAUDE.md「原則」に追加

## 結果
- docs反映: あり（`docs/inventory.md` を作成。VMID と IP の付け方は T0002 で決める。README.md と CLAUDE.md のタスク番号とルールを修正）
- 関連ファイル・関連タスク: T0002（Proxmox インストールの記録と docs への振り分け）

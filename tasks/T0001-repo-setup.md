# T0001 リポジトリのひな形を作る

状態: 完了
開始日: 2026-11-28
完了日: 2026-11-28

## 目的
- README.md 10章 1 のとおり、`/Users/alien/Documents/projects/homelab/` を Git で管理し、GitHub の非公開リポジトリ（`https://github.com/flyingfish5179-droid/homelab`）をバックアップ先にする。
- README.md 5章の構成でひな形（フォルダ、CLAUDE.md、タスクのテンプレート、docs の骨組み）を作り、T0002 以降のタスクをこのリポジトリで記録できる状態にする。

## タスク

### 1. フォルダを作る
- README.md 5章の構成のとおりにフォルダを作る
  ```sh
  cd /Users/alien/Documents/projects/homelab
  mkdir -p docs/services docs/procedure/build docs/procedure/ops configs tasks
  touch docs/procedure/build/.gitkeep
  ```
  - `docs/procedure/build/` は README に「最初は空（.gitkeep）」とあるため `.gitkeep` を置く。
  - `configs/zabbix/` などサービスごとのフォルダは、README では例として書かれているだけなので作らない。そのサービスを構築するタスクで作る。

### 2. Git で管理し、GitHub とつなぐ
- main ブランチでリポジトリを作る：`git init -b main`
- `.gitignore` を作り、`.DS_Store` だけを書く（macOS が自動で作るファイルを push しないため）
- リモートを設定する：`git remote add origin https://github.com/flyingfish5179-droid/homelab.git`
- `git ls-remote origin` でリポジトリにアクセスでき、中身が空であることを確かめる
- GitHub の認証を設定する（ユーザーが実施）
  - この Mac には GitHub の認証情報がなく、gh も SSH 鍵もなかったため、最初の push が `fatal: could not read Username for 'https://github.com': Device not configured` で失敗した。
  ```sh
  brew install gh
  gh auth login        # GitHub.com / HTTPS / Login with a web browser
  gh auth setup-git
  ```
- `gh auth status` でログインできていることを確かめ、`git push -u origin main` で push する

### 3. タスク番号の振り方を決める
- ひな形の作成を T0001 にし、Proxmox のインストールの記録（README の例では T0001）を T0002 にずらす
  - README の例では T0001 が `proxmox-install` だったが、ひな形の作成もタスクにするため（README.md 6章「対象」）。
- README.md の番号をこの振り方に合わせる
  - 5章の構成例：`T0001-repo-setup.md` / `T0002-proxmox-install.md` に変更
  - 4章・6章の Zabbix 構築の例：T0002 を T0004 に変更（T0002 の Proxmox と重ならないように）
  - 10章：各項目にタスク番号（T0001 / T0002 / T0003）を付け、インストールの記録先を `tasks/T0002-proxmox-install.md` に変更

### 4. CLAUDE.md を作る
- README.md 8章に書かれた内容で `CLAUDE.md` を作る
  - 作業の前に読むもの、原則、docs / tasks / procedure の使い分け、タスクの書き方、plan の進め方、Git、秘密情報、サーバーの操作
- ルールを追記する（ユーザーの指示）：タスクの作業に伴うドキュメントの修正は、別のタスクにせず、そのタスクの中でまとめて行う
  - README.md 6章「対象」と CLAUDE.md「原則」に追加
- ルールを追記する（ユーザーの指示）：コミットと push は、タスクが完了したときと、ユーザーが指示したときだけ行う
  - Claude が作業の区切りごと、完了したタスクを直すたびに、許可なくコミットと push をしていたため。
  - CLAUDE.md「Git」に追加。完了したタスクに後から修正を加えたときも、ユーザーが指示するまでコミットも push もしない。

### 5. タスクのテンプレートを作る
- `tasks/_template.md` を README.md 6章のテンプレートで作る
- テンプレートを、計画書・手順書・記録を兼ねる形に作り直す（ユーザーの指示）
  - 「やりたいこと」「メモ」「ログ」をやめ、「目的」「作業」「結果」だけにする。
  - 「作業」は表にせず、作業ごとの見出しとチェックリストで、コマンド、変更するファイル、設定値、確認の方法まで細かく書く。決めたことと理由も作業の中に書く。
  - 計画を変えるときは「作業」そのものを書き直す。終わった項目には `[x]` を付ける。
  - `状態: ` の行は、grep で一覧を出すため書き方を変えない。
- このタスクファイルを新しいテンプレートの形に書き直す
- 新しいテンプレートに合わせて README.md を直す
  - 3章：表の tasks の「書き方」「中身」と、「なぜこうしたか」の置き場所を、理由をタスクの「作業」の中に書く形に直す
  - 4章「再構築の流れ」：タスクの「作業」には rebuild ファイルへのリンクと、rebuild ファイルに含まれない作業だけを書く形に直す
  - 5章の構成図：`tasks/` の説明を「計画と実施の記録」に直す
  - 6章「対象」：後から記録するときと、ドキュメントの修正を書く場所を「作業」に直す
  - 6章「テンプレート」：新しいテンプレートに置き換え、書き方の説明を直す。「着手できるだけの内容で十分」と、検証系のタスクの書き方の説明は消す
  - 7章「作業の流れ」：「作業」を手順として使えるところまで細かくし、終わったら `[x]` を付ける流れに直す。問題が起きたら、その作業の項目に書き、直す作業を項目として加える
  - 8章：CLAUDE.md に書く内容のうち、plan の進め方を直す
- 同じ内容で CLAUDE.md の「原則」「docs / tasks / procedure の使い分け」「タスク」「plan のときの進め方」を直す
- `grep -n "ログ\|メモ\|やりたいこと\|追記" README.md CLAUDE.md` で、古い書き方が残っていないことを確かめる
- テンプレートをもう一度直す（ユーザーが変更）
  - 「作業」の節を「タスク」に変え、項目は `### 1. タスクの名前` の見出しだけにする（チェックリストをやめる）。
  - 「結果」に、項目ごとの実施状況の表（# / タスク / 実施状況 / 備考）を入れる。実施状況は `完了` / `未完了` / `中止` のどれか。「完了：すべての作業を終えた / 終えていない」の行は表に置き換えて消す。
  - テンプレートの中のコメントを、「タスク」に書き、実施状況は「結果」の表に書く説明に直す。
- 同じ内容で README.md（3章・4章・6章・7章・8章）と CLAUDE.md（「原則」「docs / tasks / procedure の使い分け」「タスク」「plan のときの進め方」）を直す
  - README.md 6章のテンプレートは `tasks/_template.md` のコメントを除いた内容と同じにする
- このタスクファイルを、「タスク」の節と「結果」の表の形に書き直す
- `grep -n "「作業」\|\[x\]\|チェックリスト" README.md CLAUDE.md tasks/_template.md` で、古い書き方が残っていないことを確かめる

### 6. docs の骨組みを作る
- `docs/inventory.md` を作る（VMID と IP の付け方の節と、ホスト一覧の表の枠だけ）
  - VMID と IP の付け方は T0002 で決める。
- `overview.md` / `network.md` / `hardware.md` は中身のない骨組みを作らず、T0002 で `un150p-proxmox` の内容を振り分けるときに作る

### 7. コミットして push する
- `[T0001] リポジトリのひな形を作成`（985b83a）
- `[T0001] タスクファイルを追加`（9633ffe）
- `[T0001] README のタスク番号を修正し、ドキュメント修正のルールを追記`（af5159f）
- `[T0001] タスクのテンプレートを計画書の形に作り直し、README と CLAUDE.md を合わせる`（ff9a62f）
- `[T0001] テンプレートの結果に実施状況の表を入れ、README と CLAUDE.md を合わせる` をコミットして push する

## 結果

| # | タスク | 実施状況 | 備考 |
|---|---|---|---|
| 1 | フォルダを作る | 完了 | |
| 2 | Git で管理し、GitHub とつなぐ | 完了 | GitHub の認証はユーザーが設定 |
| 3 | タスク番号の振り方を決める | 完了 | |
| 4 | CLAUDE.md を作る | 完了 | |
| 5 | タスクのテンプレートを作る | 完了 | |
| 6 | docs の骨組みを作る | 完了 | `overview.md` / `network.md` / `hardware.md` は T0002 で作る |
| 7 | コミットして push する | 完了 | |

- docs反映：あり（`docs/inventory.md` を作成。README.md と CLAUDE.md のタスク番号、ルール、タスクの書き方を修正）
- 関連ファイル・関連タスク：T0002（Proxmox インストールの記録と docs への振り分け）

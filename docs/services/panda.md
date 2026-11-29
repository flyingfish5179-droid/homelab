# panda

- 構成：LXC 100（→ inventory）
- OS：Debian 13（テンプレート `debian-13-standard_13.6-1_amd64.tar.zst`）
- LXC の設定：非特権、`nesting=1`（Debian 13 の systemd を正しく動かすため）、`onboot 1`、`startup order=10,up=15`、`net0` は `firewall=1`
- IP：固定 `192.168.11.54/24`。ルーターでも予約している（→ network.md）
- 待受：`0.0.0.0:8080`（panda のアプリ。アプリの構築は panda 側で行う）
- 仕様：`/Users/alien/Documents/projects/panda/docs/spec.md`（2.1、12.3）
- 関連タスク：T0003（LXC の作成）

## ログイン方法

- Mac から SSH（公開鍵認証）で root としてログインする。
  ```sh
  ssh -i ~/.ssh/id_ed25519_panda root@192.168.11.54
  ```
- SSH が使えないときは、zoo の Web 管理画面（`https://192.168.11.48:8006`）の **zoo** → **>_ Shell** から入る。
  ```sh
  pct enter 100
  ```
  - Web 管理画面の **100 (panda)** → **Console** から、root とパスワードでもログインできる。
- root での SSH ログインは、panda の構築で `PermitRootLogin no` にして止める（panda の spec.md 11.5、12.4 の 3）。止めたら、ここを管理者ユーザーでのログイン方法に書き直す。

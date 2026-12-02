# panda

- 構成：LXC 100（→ inventory）
- OS：Debian 13.8（テンプレート `debian-13-standard_13.6-1_amd64.tar.zst` から作成）
- LXC の設定：非特権、`nesting=1`（Debian 13 の systemd を正しく動かすため）、`onboot 1`、`startup order=10,up=15`、`net0` は `firewall=1`
- IP：固定 `192.168.11.54/24`。ルーターでも予約している（→ network.md）。ローカル DNS には登録せず、IP で直接アクセスする（→ T0004）
- タイムゾーン：`Asia/Tokyo`
- 追加したパッケージ：`build-essential`、`pkg-config`、`git`、`curl`、`rsync`、`ca-certificates`、`fonts-noto-cjk`、`sudo`
- ユーザー
  - `admin`：管理者。`sudo` と `panda` のグループに入っている。sudo はパスワードを求める。rustup で Rust（stable）を入れてある
  - `panda`：サービス用のシステムユーザー（ホーム `/var/lib/panda`、シェル `/usr/sbin/nologin`）
- SSH：公開鍵認証のみ。パスワード認証と root のログインは無効（`/etc/ssh/sshd_config.d/10-panda.conf`）
  - `ssh.socket` が有効で、22番は systemd が待ち受ける。sshd の設定を変えたら `systemctl restart ssh` で反映する（`reload` は sshd が終了するため使わない。→ T0004）
- systemd：非特権 LXC でも正しく動き、`enable` したサービスは LXC の起動時に自動で起動する（panda の spec.md V-05 は OK。→ T0004）
- ディレクトリ：`/opt/panda`、`/etc/panda`、`/var/lib/panda` を、panda の spec.md 3.5・12.4 の所有者と権限で作ってある。ソースの同期先は `/home/admin/src/panda`
- 待受：`0.0.0.0:8080`（panda のアプリ。アプリの構築は panda 側で行う）
- 仕様：`/Users/alien/Documents/projects/panda/docs/spec.md`（2.1、3.5、12.3、12.4）
- 関連タスク：T0003（LXC の作成）、T0004（LXC の中の設定）、T0005（Claude の SSH 操作の許可）

## ログイン方法

- Mac から SSH（公開鍵認証）で `admin` としてログインする。Mac の `~/.ssh/config` に `Host panda` を登録してある（HostName は LXC 100 の IP（→ inventory）、User `admin`、IdentityFile `~/.ssh/id_ed25519_panda`）。
  ```sh
  ssh panda
  ```
- root の権限が必要な作業は、`admin` で `sudo` を使う。
- SSH が使えないときは、zoo の Web 管理画面（`https://192.168.11.48:8006`）の **zoo** → **>_ Shell** から入る。
  ```sh
  pct enter 100
  ```
  - Web 管理画面の **100 (panda)** → **Console** から、root とパスワードでもログインできる。

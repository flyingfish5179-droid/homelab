# T0004 panda 用の LXC の設定を行う

状態: 完了
開始日: 2026-12-01
完了日: 2026-12-01

## 目的
- LXC 100（panda）の中を、panda の spec.md 12.4 の手順2〜6のとおりに設定する。panda の開発環境の準備（`/Users/alien/Documents/projects/panda/task/phase01-dev-env.md`）の一部として行う。
- あわせて、panda の spec.md V-05（非特権 LXC で systemd とサービスの自動起動が正しく動くか）を確かめる。
- 終わったときに、Mac から `ssh panda`（`admin`、公開鍵認証のみ）で入れて、panda のソースを同期してビルドできる状態になっている。
- Proxmox の自動起動とファイアウォール、`panda.toml`、systemd のユニットは、panda のフェーズ22で扱う。このタスクには含めない。

## タスク

### 1. 決めたこと
- 管理者ユーザーの名前：`admin`
- 名前解決：ルーターのローカル DNS には `panda.home.arpa` を登録しない。IP で直接アクセスする。panda の spec.md（2.1、2.4、4.1、12.1、12.3）と `scripts/upload-csv.sh` の URL を `192.168.11.54` にそろえた。
- sudo：テンプレートに入っていないので入れる。`admin` を `sudo` グループに入れ、sudo はパスワードを求めるようにする。理由：spec.md 12.4 の手順5・6と panda の README は sudo を使う前提のため。spec.md 12.4 の手順2のパッケージに `sudo` を、手順3に「sudo グループに入れてパスワードを設定する」を加えた。

### 2. 今の状態を確かめる
- 最初は LXC に届かなかった（ping が届かず、ARP も解決できない。zoo の 8006 番には届く）。LXC 100 が止まっていたので、ユーザーが Web 管理画面から起動した。
- Mac から root で、読み取りだけのコマンドを実行した（Claude が実行。ユーザーの承認あり）。
  ```sh
  ssh -i ~/.ssh/id_ed25519_panda -o BatchMode=yes root@192.168.11.54 '
    hostname; cat /etc/debian_version; systemd-detect-virt
    nproc; free -h; df -h /
    ip -4 -br addr; ip -4 route show default
    timedatectl show -p Timezone --value
    systemctl is-system-running; systemctl --failed --no-legend
    dpkg-query -W -f="\${Package} \${db:Status-Abbrev}\n" \
      sudo openssh-server build-essential pkg-config git curl \
      rsync ca-certificates fonts-noto-cjk 2>&1
    getent passwd admin panda
    ls /etc/ssh/sshd_config.d/
    sshd -T | grep -Ei "^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin) "
  '
  ```
- 結果
  - `panda`、Debian `13.8`、`lxc`、2コア、メモリ 4.0Gi ＋ スワップ 1.0Gi、ディスク 32G、`192.168.11.54/24`、ゲートウェイ `192.168.11.1`、`Asia/Tokyo`、`running`（失敗したユニットなし）
  - 入っていたのは `ca-certificates` と `openssh-server` だけ。`sudo` も入っていなかった
  - `admin` と `panda` のユーザーはない。`/etc/ssh/sshd_config.d/` は空
  - sshd：`permitrootlogin without-password`、`passwordauthentication yes`

### 3. パッケージ、管理者ユーザー、サービス用ユーザー、ディレクトリ（spec.md 12.4 の手順2・3・5・6）
- 次のスクリプトを Mac に置き、ユーザーが root で実行した。sshd の設定はまだ変えない（`admin` で入れることを確かめてから、タスク 4 で変える。先に root を止めると SSH で入れなくなるため）。
  ```sh
  ssh -i ~/.ssh/id_ed25519_panda root@192.168.11.54 'bash -s' < ct-setup-1.sh
  ```
  ```bash
  #!/usr/bin/env bash
  set -euo pipefail
  export DEBIAN_FRONTEND=noninteractive

  # 手順2: 基本設定
  timedatectl set-timezone Asia/Tokyo
  apt-get update
  apt-get -y -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold full-upgrade
  apt-get -y install build-essential pkg-config git curl rsync ca-certificates fonts-noto-cjk sudo

  # 手順3: 管理者ユーザーと公開鍵
  id admin >/dev/null 2>&1 || useradd -m -s /bin/bash admin
  usermod -aG sudo admin
  install -d -o admin -g admin -m 0700 /home/admin/.ssh
  echo '<~/.ssh/id_ed25519_panda.pub の中身>' > /home/admin/.ssh/authorized_keys
  chown admin:admin /home/admin/.ssh/authorized_keys
  chmod 0600 /home/admin/.ssh/authorized_keys

  # 手順5: サービス用ユーザー
  getent passwd panda >/dev/null || useradd --system --home /var/lib/panda --shell /usr/sbin/nologin panda
  usermod -aG panda admin

  # 手順6: ディレクトリ
  install -d -o root -g root -m 0755 /opt/panda/bin /opt/panda/web
  install -d -o root -g panda -m 0750 /etc/panda
  install -d -o panda -g panda -m 0750 /var/lib/panda /var/lib/panda/config/backup
  install -d -o panda -g panda -m 2770 /var/lib/panda/config
  install -d -o panda -g panda -m 0700 /var/lib/panda/tmp
  install -d -o panda -g panda -m 2775 /var/lib/panda/csv
  ```
- `admin` のパスワード（sudo で使う）は、ユーザーが自分のターミナルで設定した（パスワードはタスクファイルに書かない）。
  ```sh
  ssh -t -i ~/.ssh/id_ed25519_panda root@192.168.11.54 passwd admin
  ```
- Mac の `~/.ssh/config` に次を登録した（権限 600）。`ssh -G panda` で、接続先が `192.168.11.54`、ユーザーが `admin`、鍵が `~/.ssh/id_ed25519_panda` になることを確かめた。
  ```
  Host panda
      HostName 192.168.11.54
      User admin
      IdentityFile ~/.ssh/id_ed25519_panda
  ```
- 確認：`admin` で、公開鍵認証だけで入れることと、設定の結果を確かめた（Claude が実行。ユーザーの承認あり）。
  ```sh
  ssh -o BatchMode=yes -o PreferredAuthentications=publickey panda '
    whoami; id
    timedatectl show -p Timezone --value
    dpkg-query -W -f="\${Package} \${db:Status-Abbrev}\n" \
      sudo build-essential pkg-config git curl rsync ca-certificates fonts-noto-cjk
    apt list --upgradable 2>/dev/null | tail -n +2 | wc -l
    getent passwd panda
    stat -c "%U:%G %a %n" ~/.ssh ~/.ssh/authorized_keys
    stat -c "%U:%G %a %n" /opt/panda/bin /opt/panda/web /etc/panda /var/lib/panda \
      /var/lib/panda/csv /var/lib/panda/config /var/lib/panda/config/backup /var/lib/panda/tmp
  '
  ```
  - `admin` で入れた。グループは `admin`、`sudo`、`panda`
  - パッケージは8つとも `ii`。更新できるパッケージは 0
  - `panda:x:999:991::/var/lib/panda:/usr/sbin/nologin`
  - `~/.ssh` は admin:admin 700、`authorized_keys` は admin:admin 600
  - `/opt/panda/bin`・`/opt/panda/web` は root:root 755、`/etc/panda` は root:panda 750、`/var/lib/panda` は panda:panda 750
  - `/var/lib/panda/csv` は panda:panda 2775、`config` は 2770、`config/backup` は 750、`tmp` は 700（spec.md 3.5 の表と一致）

### 4. sshd を公開鍵認証のみにする（spec.md 12.4 の手順3）
- 次のスクリプトを、ユーザーが root で実行した。
  ```sh
  ssh -i ~/.ssh/id_ed25519_panda root@192.168.11.54 'bash -s' < ct-setup-2.sh
  ```
  ```bash
  #!/usr/bin/env bash
  set -euo pipefail
  cat > /etc/ssh/sshd_config.d/10-panda.conf <<'EOF'
  PubkeyAuthentication yes
  PasswordAuthentication no
  KbdInteractiveAuthentication no
  PermitRootLogin no
  EOF
  chmod 0644 /etc/ssh/sshd_config.d/10-panda.conf
  sshd -t
  systemctl reload ssh
  sshd -T | grep -Ei '^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin) '
  ```
- 問題：`systemctl reload ssh` が失敗した。
  ```text
  Job for ssh.service failed because the control process exited with error code.
  ```
  - `sudo journalctl -u ssh -b` の要点
    ```text
    sshd[113]: Received SIGHUP; restarting.
    sshd[113]: fatal: Cannot bind any address.
    systemd[1]: ssh.service: Main process exited, code=exited, status=255/EXCEPTION
    systemd[1]: Reload failed for ssh.service - OpenBSD Secure Shell server.
    （34秒後、次の接続が来たとき）
    systemd[1]: Starting ssh.service - OpenBSD Secure Shell server...
    sshd[1649]: Server listening on :: port 22.
    sshd-session[1651]: ROOT LOGIN REFUSED FROM 192.168.11.6 port 54435
    ```
  - 原因：テンプレートで `ssh.socket` が有効になっている（`enabled`・`active`、`ListenStream=22`、`Accept=no`。`ssh.service` は `TriggeredBy=ssh.socket`）。22番を `ssh.socket` が持っているので、SIGHUP で起動し直した sshd が自分で 22番を取ろうとしてぶつかり、終了した。次の接続で `ssh.socket` から `ssh.service` が起動し直され、新しい設定が効いた。
  - 決定：`ssh.socket` はそのままにする（理由：テンプレートの既定に手を入れない。restart なら問題なく反映できる）。sshd の設定を変えたときは `systemctl restart ssh` で反映する。
- 確認
  - `sudo sshd -T`（ユーザーが実行）：`permitrootlogin no`、`pubkeyauthentication yes`、`passwordauthentication no`、`kbdinteractiveauthentication no`
  - Mac からの接続（Claude が実行。ユーザーの承認あり）
    - `ssh -o BatchMode=yes panda true`：成功
    - `ssh -o BatchMode=yes -i ~/.ssh/id_ed25519_panda root@192.168.11.54 true`：`Permission denied (publickey)`
    - `ssh -o BatchMode=yes -o PubkeyAuthentication=no -o PreferredAuthentications=password,keyboard-interactive panda true`：`Permission denied (publickey)`（サーバが受け付けるのは公開鍵だけ）

### 5. rustup を入れる（spec.md 12.4 の手順4）
- `admin` で実行した（Claude が実行。ユーザーの承認あり）。対話の確認を飛ばすために `-y` を付けた。
  ```sh
  ssh panda "curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y"
  ```
- 確認：非対話の SSH で `cargo` が使える。
  ```sh
  ssh panda '. ~/.cargo/env && cargo --version && rustc --version && cargo fmt --version && cargo clippy --version'
  ```
  - `cargo 1.100.1`、`rustc 1.100.1`、`rustfmt 1.11.0-stable`、`clippy 0.1.100`
- 導入のときの出力の最後に、`cargo:rerun-if-env-changed=CC_x86_64_unknown_linux_gnu` のような、ビルドスクリプトの出力に似た行が出た。原因は分かっていない。`~/.cargo/registry` はなく（クレートはダウンロードされていない）、ツールチェーンは `stable-x86_64-unknown-linux-gnu` だけだった。

### 6. ソースの同期先を作って同期する
- panda のリポジトリで実行した（Claude が実行。ユーザーの承認あり）。
  ```sh
  ssh panda 'mkdir -p ~/src/panda'
  scripts/sync-src.sh --dry-run
  scripts/sync-src.sh
  ssh panda 'cd ~/src/panda && find . | sort'
  ```
- 確認：サーバの `~/src/panda` が、Mac の `app/` と同じになった。dry-run ではサーバは変わらない。`--delete` で余分なファイルが消え、除外した `target/`・`dev/data/config/`・`dev/data/tmp/` は消えない。

### 7. V-05 を確かめる
- ユーザーが Web 管理画面で LXC 100 を再起動（Reboot）し、再起動の前と後に次のコマンドを実行して比べた（Claude が実行。ユーザーの承認あり）。
  ```sh
  ssh panda 'uptime -s; systemctl is-system-running; systemctl --failed --no-legend; systemctl is-enabled ssh ssh.socket; systemctl is-active ssh ssh.socket; systemctl show ssh -p ExecMainStartTimestamp,ExecMainPID'
  ```

  | 項目 | 再起動前 | 再起動後 |
  |---|---|---|
  | 起動時刻（`uptime -s`） | 2026-12-01 23:17:45 | 2026-12-01 23:49:32 |
  | `systemctl is-system-running` | `running` | `running` |
  | `systemctl --failed` | なし | なし |
  | `ssh` の `is-enabled` / `is-active` | `enabled` / `active` | `enabled` / `active` |
  | `ssh.service` の起動時刻と PID | — | 2026-12-01 23:49:34、PID 107 |

- `ssh.socket` があるので、「再起動の後に SSH で入れた」ことだけでは、`ssh.service` が起動時に自動で起動したのかどうかは分からない。そのため、`ssh.service` の起動時刻で判断した。LXC の起動から2秒後に、起動処理の途中（PID 107）で起動しているので、`enable` によって自動で起動している。
- 再起動の後、ユーザーも Mac から `ssh panda` で入れることを確かめた。
- ユーザーが Web 管理画面で、LXC 100 が非特権で `nesting=1` になっていることを確かめた。
- 結果：OK。記録は panda の `docs/verification.md`。

### 8. docs を更新する
- `docs/services/panda.md`
  - OS を Debian 13.8 にした
  - 名前解決、タイムゾーン、追加したパッケージ、ユーザー、SSH の設定（`ssh.socket` と restart のこと）、systemd（V-05）、ディレクトリを追加した
  - ログイン方法を `admin` での `ssh panda` に書き直した
  - 関連タスクに T0004 を追加した

## 結果

| # | タスク | 実施状況 | 備考 |
|---|---|---|---|
| 1 | 決めたこと | 完了 | |
| 2 | 今の状態を確かめる | 完了 | LXC 100 が止まっていたので、ユーザーが起動した |
| 3 | パッケージ、管理者ユーザー、サービス用ユーザー、ディレクトリ | 完了 | |
| 4 | sshd を公開鍵認証のみにする | 完了 | `systemctl reload ssh` は失敗した（`ssh.socket` のため）。設定は効いている |
| 5 | rustup を入れる | 完了 | 導入のときの出力に出た、ビルドスクリプトに似た行の原因は分かっていない |
| 6 | ソースの同期先を作って同期する | 完了 | |
| 7 | V-05 を確かめる | 完了 | OK |
| 8 | docs を更新する | 完了 | |

- docs反映：あり（`docs/services/panda.md`：OS、名前解決、タイムゾーン、パッケージ、ユーザー、SSH、systemd、ディレクトリ、ログイン方法、関連タスクを更新）
- 関連ファイル・関連タスク：`/Users/alien/Documents/projects/panda/docs/spec.md`、`/Users/alien/Documents/projects/panda/task/phase01-dev-env.md`、`/Users/alien/Documents/projects/panda/docs/verification.md`、T0003（LXC の作成）

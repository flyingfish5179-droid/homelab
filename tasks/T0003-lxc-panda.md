# T0003 panda 用の LXC を作る

状態: 完了
開始日: 2026-11-29
完了日: 2026-11-29

## 目的
- panda（`/Users/alien/Documents/projects/panda`）を動かす LXC を zoo に作る。仕様は `panda/docs/spec.md` 2.1 と 12.3 に従う。
- このタスクの範囲は、LXC を作って起動し、IP を固定し、OS を最新にするところまで。panda のアプリの構築（spec.md 12.4 の 2 のパッケージ導入以降、3〜13）と、Proxmox のファイアウォール（spec.md 11.4）は panda 側の作業とし、このタスクには含めない。
- 終わったときに、inventory などの docs に panda の LXC が載っていて、panda の構築を始められる状態にする。

## タスク

### 1. 仕様を homelab のルールに合わせて決める
spec.md 2.1 の値を使う。homelab のルールと違うところは、次のように決める。

| 項目 | 値 |
|---|---|
| VMID | `100`（LXC は 100番台。最初の LXC → inventory.md） |
| ホスト名 | `panda` |
| 種別 | 非特権 LXC（`unprivileged 1`） |
| テンプレート | `debian-13-standard`（Proxmox 公式） |
| コンテナ機能 | `nesting=1`（非特権コンテナで Debian 13 の systemd を正しく動かすため） |
| CPU | 2コア |
| メモリ | 4096MB ＋ スワップ 1024MB |
| ディスク | `local-lvm` に 32GB（→ services/proxmox.md） |
| ネットワーク | `eth0` を `vmbr0` にブリッジ。IPv4 は固定、IPv6 は設定しない |
| IP | `192.168.11.54/24`、ゲートウェイ `192.168.11.1`。LXC に固定 IP を設定し、ルーターでも同じ IP を MAC アドレスに予約する（zoo と同じ方法。→ inventory.md）。spec.md の例の `192.168.1.50/24` は使わない（理由：homelab のネットワークは `192.168.11.0/24` のため） |
| タイムゾーン | `Asia/Tokyo` |
| 自動起動 | `onboot 1`、`startup order=10,up=15`（spec.md 12.3） |
| Claude の操作 | 不可（zoo と同じ） |

### 2. テンプレートをダウンロードする
- zoo では Claude の SSH 操作が「不可」なので、ユーザーが Web 管理画面の **zoo** → **>_ Shell** で実行する（このタスクのコマンドはすべて同じ）。
  ```sh
  pveam update
  pveam available --section system | grep debian-13
  # 表示されたファイル名で <テンプレート> を置き換える（例：debian-13-standard_13.1-2_amd64.tar.zst）
  pveam download local <テンプレート>
  pveam list local
  ```
- 確認：`pveam list local` に `local:vztmpl/debian-13-standard_...` が表示される。
- 2026-11-29 ユーザーが確認：使ったテンプレートは `local:vztmpl/debian-13-standard_13.6-1_amd64.tar.zst`（123.93MB）

### 3. LXC を作る
- root のパスワードはコマンドに書かない（シェルの履歴に残るため）。作った後にタスク 4 で設定する。
  ```sh
  pct create 100 local:vztmpl/debian-13-standard_13.6-1_amd64.tar.zst \
    --hostname panda \
    --unprivileged 1 \
    --features nesting=1 \
    --cores 2 \
    --memory 4096 \
    --swap 1024 \
    --rootfs local-lvm:32 \
    --net0 name=eth0,bridge=vmbr0,firewall=1,ip=192.168.11.54/24,gw=192.168.11.1 \
    --timezone Asia/Tokyo \
    --onboot 1 \
    --startup order=10,up=15
  ```
- 確認：`pct config 100` で、上の値になっている。
  - `unprivileged: 1`、`features: nesting=1`、`cores: 2`、`memory: 4096`、`swap: 1024`
  - `rootfs: local-lvm:vm-100-disk-0,size=32G`
  - `net0: name=eth0,bridge=vmbr0,firewall=1,gw=192.168.11.1,hwaddr=<MAC>,ip=192.168.11.54/24,type=veth`
  - `timezone: Asia/Tokyo`、`onboot: 1`、`startup: order=10,up=15`
- `net0` の `hwaddr`（MAC アドレス）をここに書く。タスク 5 の DHCP 予約に使う。
- 実際の `pct config 100`（2026-11-29。ユーザーが作成）
  ```text
  arch: amd64
  cores: 2
  features: nesting=1
  hostname: panda
  memory: 4096
  net0: name=eth0,bridge=vmbr0,firewall=1,gw=192.168.11.1,hwaddr=BC:24:11:FE:69:DC,ip=192.168.11.54/24,type=veth
  ostype: debian
  rootfs: local-lvm:vm-100-disk-0,size=32G
  swap: 4096
  unprivileged: 1
  ```
  - MAC アドレス：`BC:24:11:FE:69:DC`
  - 計画と違うところ（タスク 3a で直す）
    - `swap: 4096`：計画は 1024。spec.md 2.1 に合わせて 1024 に直す（ユーザーが決定）
    - `timezone`、`onboot`、`startup` がない
    - `ip=192.168.11.54/24`（固定）：計画は `ip=dhcp` だったが、固定のままにして、ルーターでも予約する（ユーザーが決定。zoo と同じ方法）。計画の値もこれに書き直した。
    - `firewall=1`：計画にはないが、spec.md 11.4 で `net0` は `firewall=1` とするので、このままにする。データセンターのファイアウォールが無効なうちは効かない。

### 3a. 計画と違う設定を直す
  ```sh
  pct set 100 --swap 1024
  pct set 100 --timezone Asia/Tokyo
  pct set 100 --onboot 1 --startup order=10,up=15
  ```
- 確認：`pct config 100` で `swap: 1024`、`timezone: Asia/Tokyo`、`onboot: 1`、`startup: order=10,up=15` になっている。
  - 2026-11-29 ユーザーが実行し、4つとも確認した。

### 4. 起動して root のパスワードを設定する
  ```sh
  pct start 100
  pct enter 100
  passwd                     # root のパスワードを設定する（タスクファイルには書かない）
  ```
- 確認：`pct status 100` が `status: running`。
- 2026-11-29 ユーザーが実施：root のパスワードを設定した。Mac から鍵（`~/.ssh/id_ed25519_panda`）で root としてログインできることも確かめた：`ssh -i ~/.ssh/id_ed25519_panda root@192.168.11.54`
  - root での SSH ログインは、panda の構築で `PermitRootLogin no` にする（spec.md 11.5、12.4 の 3。panda 側の作業）。

### 5. IP をルーターで予約する
- LXC には `192.168.11.54/24` を固定で設定してある（タスク 3）。`.54` はルーターの DHCP の配布範囲（`.2`〜`.65`）の中なので、ほかの端末に配られないように、ルーターでも予約する。
- ユーザーがルーターの管理画面で、`BC:24:11:FE:69:DC` に `192.168.11.54` を手動（固定）で割り当てる。zoo と同じ方法（→ network.md）。
- 確認：ルーターの DHCP 予約の一覧に、`192.168.11.54` / `BC:24:11:FE:69:DC` がある。
  - 2026-11-29 ユーザーが実施し、確認した。

### 6. LXC の中を設定する
`pct enter 100` の中で実行する。
  ```sh
  apt update
  apt full-upgrade
  timedatectl                  # Time zone: Asia/Tokyo になっている
  systemctl is-system-running  # running になっている
  ping -c 3 192.168.11.1       # ルーターに届く
  ping -c 3 deb.debian.org     # 名前解決ができ、インターネットに届く
  ```
- `systemctl is-system-running` が `running` にならないときは、`systemctl --failed` の結果をここに書く（spec.md V-05：非特権 LXC と `nesting=1` で systemd が正しく動くかの確認）。
- 2026-11-29 ユーザーが実施：`apt update` と `apt full-upgrade` を実行した。確認の結果は次のとおり。
  - `timedatectl`：`Time zone: Asia/Tokyo (JST, +0900)`、`System clock synchronized: yes`
    - `NTP service: inactive` は問題ない（LXC はホストの時計をそのまま使うため。zoo の時刻同期に従う）。
  - `systemctl is-system-running`：`running`（spec.md V-05 は問題なし）
  - `ping -c 3 192.168.11.1`：3 packets transmitted, 3 received, 0% packet loss
  - `ping -c 3 deb.debian.org`：名前解決ができ（`debian.map.fastlydns.net`）、3 packets transmitted, 3 received, 0% packet loss

### 7. docs を書く
- `docs/inventory.md`：ホスト一覧に追加する。VMID `100`、種別 LXC、ホスト名 `panda`、IP（タスク 5）、スペック 2コア / メモリ 4GB / ディスク 32GB、用途 panda（→ services/panda.md）、Claude の操作 不可
- `docs/network.md`：「ルーターの DHCP 予約」の表に、panda の IP と MAC アドレス（タスク 3・5）を追加する。
- `docs/services/panda.md`（新規）
  - 構成：LXC 100（→ inventory）
  - OS：Debian 13（テンプレートのファイル名。タスク 2）
  - LXC の設定：非特権、`nesting=1`、`onboot 1`、`startup order=10,up=15`
  - 待受：`0.0.0.0:8080`（panda のアプリ。構築は panda 側で行う）
  - 仕様：`/Users/alien/Documents/projects/panda/docs/spec.md`（2.1、12.3）
  - 関連タスク：T0003（LXC の作成）
  - ログイン方法：Mac から `ssh -i ~/.ssh/id_ed25519_panda root@192.168.11.54`。SSH が使えないときは zoo の Shell で `pct enter 100`、または Web 管理画面の Console（ユーザーの指示で、完了後に追加）
- `docs/overview.md`：構成図の `vmbr0` の下に `LXC 100 panda` を追加する。

### 8. README を合わせる
- README.md 10章 3 のバックアップのタスクを `T0003` から `T0004` に変える（T0003 をこのタスクに使ったため）。
- README.md 11章「バックアップの保存先の媒体」の「決めるとき」は「10章 3 のタスク」のままでよいことを確かめる。

### 9. コミットして push する
- タスクが完了したら、`[T0003]` を付けてコミットし、push する。

## 結果

| # | タスク | 実施状況 | 備考 |
|---|---|---|---|
| 1 | 仕様を homelab のルールに合わせて決める | 完了 | IP とスワップは 3a・5 の決定を反映 |
| 2 | テンプレートをダウンロードする | 完了 | |
| 3 | LXC を作る | 完了 | ユーザーが作成。計画と違う設定は 3a で直す |
| 3a | 計画と違う設定を直す | 完了 | |
| 4 | 起動して root のパスワードを設定する | 完了 | |
| 5 | IP をルーターで予約する | 完了 | |
| 6 | LXC の中を設定する | 完了 | |
| 7 | docs を書く | 完了 | |
| 8 | README を合わせる | 完了 | |
| 9 | コミットして push する | 完了 | |

- docs反映：あり（inventory.md に LXC 100 panda を追加。network.md の DHCP 予約に panda を追加。services/panda.md を新規作成。overview.md の構成図に panda を追加。inventory.md の IP のルールを「固定 IP ＋ルーターでの予約」に直した。README.md 10章 3 のバックアップのタスクを T0004 に変えた）
- 関連ファイル・関連タスク：`/Users/alien/Documents/projects/panda/docs/spec.md`、T0002（Proxmox のセットアップ）、T0004（バックアップ）

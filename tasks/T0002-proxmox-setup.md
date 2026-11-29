# T0002 Proxmox をセットアップし、関連する docs を整える

状態: 完了
開始日: 2026-11-29
完了日: 2026-11-29

## 目的
- MINISFORUM UN150P に Proxmox VE をインストールし、VM / LXC を作れる状態にする。
- 今の構成を docs（inventory / network / hardware / services/proxmox / overview）に書き、VMID と IP の付け方を決める。T0003 以降のタスクが docs を見て作業できる状態にする。

## タスク

### 1. 手順書の置き場所と名前を README に合わせる
- 手順書のファイル名を README の形式（`YYYY-MM-DD-<対象>-...`）に合わせて変える。まだコミットしていないファイルなので `git mv` ではなく `mv` を使う。
  ```sh
  cd /Users/alien/Documents/projects/homelab
  mv docs/procedure/build/20261129-proxmox-un150p-setup.md \
     docs/procedure/build/2026-11-29-proxmox-un150p-setup.md
  ```
- README.md 4章を直す。今は `build/` を「再構築の記録」だけとしているが、初回の構築の手順書も `build/` に置く。
  - ファイル名：初回の構築は `YYYY-MM-DD-<対象>-setup.md`、再構築は `YYYY-MM-DD-<対象>-rebuild.md`
  - 初回の構築の手順書も、構築が終わった後は書き換えない。
  - 「構築手順を前もって作っておくことはしない」方針は変えない（初回の手順書は、実際に作業した手順の記録として残す）。
- README.md 5章の構成図で、`build/` の説明「最初は空（.gitkeep）」を直す。手順書が入るので `docs/procedure/build/.gitkeep` は消す：`rm docs/procedure/build/.gitkeep`
- CLAUDE.md「docs / tasks / procedure の使い分け」の `build/` の説明を、同じ内容に直す。

### 2. Proxmox VE をセットアップする
- `docs/procedure/build/2026-11-29-proxmox-un150p-setup.md` の 0〜8 のとおりに行う。手順の詳細は手順書に書き、このタスクには書かない。
- 終わったら、次のことを確かめる。
  - 作業用 PC のブラウザで `https://192.168.11.48:8006` を開き、`root` でログインできる
  - zoo の Shell で `apt update` を実行し、`401 Unauthorized` が出ない
  - **zoo** → **System** → **Network** で、`vmbr0` の CIDR が `192.168.11.48/24`、Bridge ports が `nic0`
  - 左ツリーの **zoo** 配下に `local` と `local-lvm` がある

### 3. ハードウェアとバージョンを確かめる
- Proxmox ホスト（zoo）では Claude の SSH 操作を「不可」とするので、ユーザーが Web 管理画面の **zoo** → **>_ Shell** で次のコマンドを実行する。
  ```sh
  lscpu          # CPU
  free -h        # メモリ
  lsblk          # ディスクとパーティション
  ip -br link    # NIC
  pveversion     # Proxmox VE のバージョン（full-upgrade 後）
  ```
- 出力（2026-11-29。必要な行だけ）。タスク 5 の hardware.md、inventory.md、services/proxmox.md に使う。
  ```text
  # lscpu
  CPU(s):                      4
  Model name:                  Intel(R) N150
  Thread(s) per core:          1
  Core(s) per socket:          4
  CPU max MHz:                 3600.0000
  CPU min MHz:                 700.0000
  Virtualization:              VT-x

  # free -h
                 total        used        free      shared  buff/cache   available
  Mem:            15Gi       1.6Gi        13Gi        42Mi       1.0Gi        13Gi
  Swap:          8.0Gi          0B       8.0Gi

  # lsblk
  nvme0n1              259:0    0 476.9G  0 disk
  ├─nvme0n1p1          259:1    0  1007K  0 part
  ├─nvme0n1p2          259:2    0     1G  0 part /boot/efi
  └─nvme0n1p3          259:3    0 475.9G  0 part
    ├─pve-swap         252:0    0     8G  0 lvm  [SWAP]
    ├─pve-root         252:1    0    96G  0 lvm  /
    ├─pve-data_tmeta   252:2    0   3.6G  0 lvm
    │ └─pve-data-tpool 252:4    0 348.8G  0 lvm
    │   └─pve-data     252:5    0 348.8G  1 lvm
    └─pve-data_tdata   252:3    0 348.8G  0 lvm
      └─pve-data-tpool 252:4    0 348.8G  0 lvm
        └─pve-data     252:5    0 348.8G  1 lvm

  # ip -br link
  lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
  nic0             UP             84:47:09:5f:0d:c8 <BROADCAST,MULTICAST,UP,LOWER_UP>
  wlp0s20f3        DOWN           54:e4:ed:79:40:b4 <BROADCAST,MULTICAST>
  vmbr0            UP             84:47:09:5f:0d:c8 <BROADCAST,MULTICAST,UP,LOWER_UP>

  # pveversion
  pve-manager/9.2.11/f6997e698c7933ea (running kernel: 7.0.14-12-pve)
  ```

### 4. VMID と IP の付け方を決める
- VMID：LXC は 100番台、VM は 200番台にする（README 3章の例のとおり）。
- IP：VM / LXC の IP は、Proxmox ホストと同じく、ルーターの DHCP 予約で振る。
- ユーザーがルーターの管理画面で、次のことを確かめる。
  - DHCP で配る範囲（開始と終了の IP）
  - UN150P の有線 NIC（`nic0`）の MAC アドレスに `192.168.11.48` が予約されている
    - 2026-11-29 ユーザーが確認済み：ルーターで `84:47:09:5F:0D:C8` に `192.168.11.48` を手動（固定）で割り当てている。予約はこの1件だけ。
  - 2026-11-29 ユーザーが確認：DHCP の配布範囲は `192.168.11.2`〜`192.168.11.65`（64台）。VM / LXC と、iPhone などの無線 LAN の端末が共用する。
- 決めたこと：homelab 用の範囲は分けない。VM / LXC を作るたびに、配布範囲の中の空いている IP を予約し、inventory.md に書く。
  - 理由：予約した IP はほかの端末に配られないので、範囲を分けなくても重ならない。

### 5. docs を書く
- `docs/inventory.md`
  - 「VMID と IP の付け方」に、タスク 4 で決めたことを書く（DHCP の配布範囲と、範囲を分けずに空いている IP を予約すること）。
  - ホスト一覧に Proxmox ホストを追加する：VMID `-`、種別 物理、ホスト名 `zoo`、IP `192.168.11.48`、スペック（タスク 3 の結果）、用途 Proxmox VE ホスト（→ services/proxmox.md）、Claude の操作 不可
- `docs/network.md`（新規）
  - ネットワーク：`192.168.11.0/24`、ゲートウェイと DNS は `192.168.11.1`
  - Proxmox のブリッジ：有線 NIC `nic0` → `vmbr0`。Proxmox の管理、VM、LXC が同じ自宅 LAN につながる。
  - IP はルーターの DHCP 予約で固定する。DHCP の配布範囲は `192.168.11.2`〜`192.168.11.65`（タスク 4）。
  - ルーターの DHCP 予約の一覧（今は zoo の `192.168.11.48` / `84:47:09:5F:0D:C8` の1件だけ）
  - 管理用と VM 用のネットワークは分けない（理由：個人宅では不要。→ T0002）
  - FQDN は `<ホスト名>.home.arpa` にする（`.local` は mDNS で使われるため避ける）。
- `docs/hardware.md`（新規）：UN150P の機種名、CPU、メモリ、ディスク、NIC（MAC アドレスを含む。DHCP 予約に使うため）、ディスクの割り当て（タスク 3 の結果）
- `docs/services/proxmox.md`（新規）
  - ホスト：zoo（→ inventory）
  - バージョン：タスク 3 の `pveversion` の結果
  - リポジトリ：pve-no-subscription（Enterprise の PVE と Ceph は無効にしている）
  - ストレージ：`local`（ISO イメージ、LXC テンプレート、バックアップ）、`local-lvm`（VM のディスク、LXC のルートディスク）。デフォルトのまま使う。
  - VM / LXC を作るときの決まり：Bridge は `vmbr0`、ディスクは `local-lvm`、ISO とテンプレートは `local`
  - 構築手順：`docs/procedure/build/2026-11-29-proxmox-un150p-setup.md`
  - 関連タスク：T0002（構築）
- `docs/overview.md`（新規）：全体の構成図（自宅 LAN — `nic0` — `vmbr0` — Proxmox 管理 / VM / LXC）。VM / LXC はまだないので、Proxmox ホストだけを書く。

### 6. README と CLAUDE.md を合わせる
- README.md 10章 2：名前を `T0002-proxmox-setup` に変え、内容を「手順書に従って Proxmox をセットアップし、docs を書く。VMID と IP の付け方を決める」に直す。
- README.md 5章の構成図と CLAUDE.md の命名の例：`T0002-proxmox-install.md` を `T0002-proxmox-setup.md` に変える。
- README.md 11章：「VMID と IP の具体的な範囲」は、タスク 4 で決まったので表から消す。
- `grep -rn "proxmox-install\|20261129" README.md CLAUDE.md docs tasks/_template.md` で、古い名前が残っていないことを確かめる。

### 7. コミットして push する
- タスクが完了したら、`[T0002]` を付けてコミットし、push する。

## 結果

| # | タスク | 実施状況 | 備考 |
|---|---|---|---|
| 1 | 手順書の置き場所と名前を README に合わせる | 完了 | |
| 2 | Proxmox VE をセットアップする | 完了 | 確認4点をユーザーが確認 |
| 3 | ハードウェアとバージョンを確かめる | 完了 | ユーザーが実施 |
| 4 | VMID と IP の付け方を決める | 完了 | |
| 5 | docs を書く | 完了 | |
| 6 | README と CLAUDE.md を合わせる | 完了 | |
| 7 | コミットして push する | 完了 | |

- docs反映：あり（inventory.md に付け方のルールと zoo を追加。network.md、hardware.md、services/proxmox.md、overview.md を新規作成。README.md と CLAUDE.md の build/ の扱いと T0002 の名前を修正し、README 11章から VMID と IP を消した）
- 関連ファイル・関連タスク：`docs/procedure/build/2026-11-29-proxmox-un150p-setup.md`、T0001（リポジトリのひな形）、T0003（バックアップ）

# MINISFORUM UN150P Proxmox VE 構築手順

## 構成値一覧

| 項目 | 値 |
|---|---|
| 機種 | MINISFORUM UN150P |
| Proxmox VE | 9.2-1（`proxmox-ve_9.2-1.iso`） |
| 作業用PC | Windows |
| USB書き込みツール | Rufus |
| インストール先 | UN150P 内蔵SSD（NVMe） |
| Management Interface | `nic0`（igc / 有線LAN） |
| Hostname (FQDN) | `zoo.home.arpa` |
| IP Address (CIDR) | `192.168.11.48/24` |
| Gateway | `192.168.11.1` |
| DNS Server | `192.168.11.1` |
| ブリッジ | `vmbr0`（Bridge ports: `nic0`） |
| リポジトリ | pve-no-subscription |

---

## 0. 事前準備

### 必要なもの

- Windows PC
- USBメモリ（16GB で実施）
- LANケーブル（UN150P の有線LANをルーター/スイッチに接続）
- UN150P 用のモニター・キーボード

### ルーターでDHCP予約

ルーター側で、UN150P の有線NIC の MACアドレスに対して `192.168.11.48` を予約する。

> 📝 **メモ**
> MACアドレスは、後述のインストーラーのネットワーク設定画面（`nic0-<MAC>(igc)`）でも確認できる。先に分からない場合は、インストール後にルーター側で予約してもよい。

---

## 1. Proxmox VE の ISO をダウンロード

1. Proxmox VE 公式ダウンロードページ（https://www.proxmox.com/en/downloads）を開く
2. **Proxmox VE ISO Installer** の最新版をダウンロードする
   - 今回のファイル：`proxmox-ve_9.2-1.iso`

---

## 2. USBメモリに ISO を書き込む（Rufus）

1. USBメモリを Windows PC に接続する
2. Rufus（https://rufus.ie/）をダウンロードして起動する
3. 以下を設定する

   | 項目 | 設定 |
   |---|---|
   | デバイス | 使用するUSBメモリ |
   | ブートの種類 | `ディスクまたはISOイメージ` |
   | 選択 | `proxmox-ve_9.2-1.iso` |
   | その他 | デフォルトのまま |

4. ISO を選択すると「ISOHybrid イメージが検出されました… **DDイメージモード** が適用されます」というダイアログが表示されるので **OK** を押す
5. メイン画面の状態表示が **準備完了** になっていることを確認する
6. **スタート** を押す
7. USBのデータ消去の警告が表示されたら、デバイスが正しいことを確認して **OK**
8. 書き込み完了（状態表示が **準備完了**）まで待つ

> ⚠️ **注意：パーティション構成が MBR から変更できない**
> Proxmox の ISO は ISOHybrid 形式のため、Rufus は DDイメージモードで書き込む。このとき「パーティション構成」「ターゲットシステム」はグレーアウトし、`MBR` のまま変更できないが **これで正常**。GPT / UEFI に変更する必要はない（ISO がそのまま書き込まれ、UEFI でも起動できる）。

> ⚠️ **注意：デバイス名の表示**
> 「デバイス」欄にはUSBメモリの**以前のボリュームラベル**が表示されることがある（例：`Ubuntu-Server 26.04 amd64 (D:) [16 GB]`）。名前ではなく、ドライブレターと容量で対象のUSBか確認すること。選択を間違えると、そのドライブのデータが消える。

---

## 3. UN150P を USB から起動する（BIOS設定）

1. 作成したUSBメモリを UN150P に挿す
2. 電源を入れ、MINISFORUM のロゴが出たら **F2** を連打して BIOS に入る
3. **Boot** タブを開く
4. **Boot Option #1** を USBメモリ（`UEFI: <USB名>` のような表示）に変更する
5. **Save & Exit**（保存して終了）
6. 再起動後、Proxmox VE のインストーラー画面が表示されれば成功

> ⚠️ **注意：F7（ブートメニュー）では起動できなかった**
> 今回の環境では、電源投入時の F7 連打でブートメニューを出す方法は使えなかった。**F2 で BIOS に入り、Boot Option #1 を変更する**方法で起動すること。

---

## 4. Proxmox VE を内蔵SSDにインストール

### 4-1. インストーラーの起動

1. **Install Proxmox VE (Graphical)** を選択
2. ライセンス（EULA）画面で **I agree**

### 4-2. インストール先ディスク（Target Harddisk）

1. 一覧から **UN150P の内蔵SSD（NVMe）** を選択する
2. Options（ファイルシステム）はデフォルト（`ext4`）のまま
3. **Next**

> ⚠️ **注意：USBメモリを選ばない**
> 一覧には内蔵SSDとUSBメモリの両方が表示される。**容量とディスク名（NVMe等）** で内蔵SSDを確実に選択すること。選択したディスクの内容はすべて消去される。

### 4-3. 地域・時刻・キーボード（Location and Time Zone）

| 項目 | 設定 |
|---|---|
| Country | `Japan` |
| Time zone | `Asia/Tokyo` |
| Keyboard Layout | `Japanese` |

**Next**

### 4-4. 管理者パスワード・メール（Administration Password and Email）

1. Root Password を入力（確認用も同じものを入力）
2. Email を入力
3. **Next**

### 4-5. ネットワーク設定（Management Network Configuration）

| 項目 | 設定 |
|---|---|
| Management Interface | `nic0-<MAC>(igc)` ← **有線LAN** |
| Hostname (FQDN) | `zoo.home.arpa` |
| IP Address (CIDR) | `192.168.11.48/24` |
| Gateway | `192.168.11.1` |
| DNS Server | `192.168.11.1` |

**Next**

> ⚠️ **注意：DHCP の選択肢はない**
> Proxmox VE 9.2 のインストーラーには DHCP を選ぶ項目がない。上記のとおり**固定値を手入力**する。IP アドレスがほかの端末と重複しないよう、ルーター側のDHCP予約（手順0）とそろえておくこと。

> ⚠️ **注意：Wi-Fi は選択しない**
> Management Interface の選択肢には `(igc)`（有線）のほかに `(iw|wifi)`（Wi-Fi）も表示されるが、**有線の `igc` を選択する**。Wi-Fi は Proxmox のブリッジ（vmbr0）に使えず、VM/LXC を自宅LANに直接つなげられない。LANケーブルを接続しておくこと。

> 📝 **メモ：FQDN の形式**
> `<ホスト名>.home.arpa` の形式にする。`home.arpa` は家庭内ネットワーク用に予約されたドメイン。`.local` は mDNS（Bonjour）で使われるため避ける。FQDN は後から変更可能。

### 4-6. 確認・インストール（Summary）

1. 設定内容を確認して **Install**
2. インストール完了後の再起動のタイミングで **USBメモリを抜く**

> ⚠️ **注意：USBを挿したままだとインストーラーが再起動する**
> 手順3で Boot Option #1 を USB にしているため、USBを挿したまま再起動すると再びインストーラーが起動する。その場合は USB を抜いて再起動する（必要に応じて BIOS で Boot Option #1 を内蔵SSDに戻す）。

---

## 5. Web管理画面にログイン

1. 作業用PCのブラウザで以下にアクセスする
   ```
   https://192.168.11.48:8006
   ```
2. 証明書の警告が表示されたら、そのまま続行する（自己署名証明書のため）
3. ログイン
   - User name：`root`
   - Password：4-4 で設定したパスワード
   - Realm：`Linux PAM standard authentication`
4. 「No valid subscription」のダイアログが表示されたら **OK** で閉じる

> 📝 **メモ**
> `zoo.home.arpa` でのアクセスは、ルーターなどのDNSに名前を登録していないと名前解決できない。IPアドレスでのアクセスが確実。

---

## 6. リポジトリを No-Subscription に切り替え

左ツリーの **zoo** → **>_ Shell** を開いて、以下を順に実行する。

> ⚠️ **注意：インストール直後に `apt update` すると 401 Unauthorized になる**
> 初期状態では有償サブスクリプション向けの Enterprise リポジトリ（PVE と Ceph の2つ）が有効になっており、`enterprise.proxmox.com` に対して `401 Unauthorized` のエラーが出る。**アップデートの前に必ずリポジトリを切り替える**こと。

> ⚠️ **注意：Proxmox VE 9 のリポジトリ設定は `.sources` 形式**
> Proxmox VE 9（Debian 13 trixie ベース）では、リポジトリ設定が `.list` ではなく `.sources`（deb822）形式になっている。古い手順にある `sed -i 's/^deb/# deb/' ...` のような行頭コメントアウトでは無効化できない。以下のとおり**ファイル名を変更して無効化**する。

### 6-1. Enterprise リポジトリ（PVE）を無効化

```bash
mv /etc/apt/sources.list.d/pve-enterprise.sources \
   /etc/apt/sources.list.d/pve-enterprise.sources.disabled
```

### 6-2. Enterprise リポジトリ（Ceph）を無効化

```bash
mv /etc/apt/sources.list.d/ceph.sources \
   /etc/apt/sources.list.d/ceph.sources.disabled
```

> 📝 **メモ**
> `ceph.sources` の中身は `URIs: https://enterprise.proxmox.com/debian/ceph-squid` / `Components: enterprise`。Ceph は使用しないため無効化のみでよい。

### 6-3. No-Subscription リポジトリを追加

```bash
cat > /etc/apt/sources.list.d/pve-no-subscription.sources <<'EOF'
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
```

### 6-4. 設定ファイルを確認

```bash
ls -l /etc/apt/sources.list.d/
```

以下の4ファイルになっていればOK。

```
ceph.sources.disabled
debian.sources
pve-enterprise.sources.disabled
pve-no-subscription.sources
```

### 6-5. パッケージ情報を更新

```bash
apt update
```

**期待される結果**（`401 Unauthorized` が出ず、`download.proxmox.com` から取得できている）

```
Hit:1 http://deb.debian.org/debian trixie InRelease
Hit:2 http://security.debian.org/debian-security trixie-security InRelease
Hit:3 http://deb.debian.org/debian trixie-updates InRelease
Get:4 http://download.proxmox.com/debian/pve trixie InRelease [4,357 B]
Get:5 http://download.proxmox.com/debian/pve trixie/pve-no-subscription amd64 Packages [361 kB]
...
131 packages can be upgraded. Run 'apt list --upgradable' to see them.
```

（アップグレード可能なパッケージ数は実施時期によって変わる）

---

## 7. アップデートと再起動

### 7-1. アップデート

```bash
apt full-upgrade
```

確認が表示されたら `Y` で進め、完了まで待つ。

> ⚠️ **注意**
> `apt upgrade` ではなく `apt full-upgrade` を使う（Proxmox はパッケージの依存関係の変更を伴う更新があるため）。

### 7-2. 再起動

```bash
reboot
```

再起動後、`https://192.168.11.48:8006` に再度ログインできることを確認する。

---

## 8. ネットワーク・ストレージの確認

### 8-1. ネットワーク

**zoo** → **System** → **Network** を開き、以下を確認する。

| 項目 | 期待値 |
|---|---|
| `vmbr0` の CIDR | `192.168.11.48/24` |
| `vmbr0` の Bridge ports | `nic0`（有線NIC） |

この構成のままで、Proxmox 管理・VM・LXC を同じ自宅LANで使える。変更は不要。

```
自宅LAN
   │
nic0（有線）
   │
vmbr0 ─┬─ Proxmox管理（192.168.11.48）
       ├─ VM
       └─ LXC
```

> 📝 **メモ：Management と VM のネットワーク分離**
> 個人宅での利用なら分離は不要。セキュリティ上の理由などで分けたくなった場合は、後から VLAN 等で分離できる。

### 8-2. ストレージ

左ツリーの **zoo** 配下に以下の2つが表示されていることを確認する。

| ストレージ | 主な用途 |
|---|---|
| `local` | ISOイメージ、LXCテンプレート、バックアップ |
| `local-lvm` | VMのディスク、LXCのルートディスク |

デフォルト構成のまま使用する。変更は不要。

> ⚠️ **注意：ノード配下に「Storage」タブはない**
> ストレージは左ツリーの `local` / `local-lvm` で確認する（一覧・設定は **Datacenter** → **Storage**）。
> また、**zoo** → **Disks** 配下の `LVM` / `LVM-Thin` / `Directory` / `ZFS` は**新しいストレージを作成するためのメニュー**であり、現在の構成を表示するものではない。ここでは何も操作しない。

---

## 9. VM / LXC 作成時のポイント

- ネットワークデバイスの **Bridge** は `vmbr0` を指定する（自宅LANに直接接続される）
- ディスクの保存先は `local-lvm` を指定する
- ISOイメージ・LXCテンプレートは `local` にアップロード／ダウンロードする

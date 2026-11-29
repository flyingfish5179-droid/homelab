# Proxmox VE

- ホスト：zoo（→ inventory）
- バージョン：pve-manager 9.2.11（カーネル 7.0.14-12-pve）。インストールは 9.2-1 の ISO（2026-11-29 に `pveversion` で確認）
- Web 管理画面：`https://192.168.11.48:8006`（ユーザー `root`、Realm `Linux PAM standard authentication`）
- リポジトリ：pve-no-subscription（Enterprise の PVE と Ceph のリポジトリは無効にしている。理由：サブスクリプションを契約しないため。→ T0002）
- 更新：`apt full-upgrade` を使う（`apt upgrade` は使わない）

## ストレージ

デフォルトの構成のまま使う（→ hardware.md のディスクの割り当て）。

| ストレージ | 用途 |
|---|---|
| `local` | ISO イメージ、LXC テンプレート、バックアップ |
| `local-lvm` | VM のディスク、LXC のルートディスク |

## VM / LXC を作るときの決まり

- VMID は inventory.md の付け方に従う。
- ネットワークデバイスの Bridge は `vmbr0`（→ network.md）
- ディスクは `local-lvm`
- ISO イメージと LXC テンプレートは `local` に置く

## 構築手順

- 初回の構築：`docs/procedure/build/2026-11-29-proxmox-un150p-setup.md`

## 関連タスク

- T0002（構築）

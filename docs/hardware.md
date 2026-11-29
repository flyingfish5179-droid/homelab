# ハードウェア

## zoo（Proxmox VE ホスト）

| 項目 | 値 |
|---|---|
| 機種 | MINISFORUM UN150P |
| CPU | Intel N150（4コア / 4スレッド、700MHz〜3.6GHz）、VT-x あり |
| メモリ | 16GB（OS からは 15GiB と表示） |
| ディスク | 内蔵 NVMe SSD 512GB（`nvme0n1`、476.9GiB） |
| 有線 NIC | `nic0`（igc）、MAC `84:47:09:5f:0d:c8`。`vmbr0` のブリッジに使う |
| 無線 NIC | `wlp0s20f3`、MAC `54:e4:ed:79:40:b4`。使わない（ブリッジに使えないため → network.md） |

### ディスクの割り当て（Proxmox のインストーラーのデフォルト、ext4 + LVM）

| 領域 | サイズ | 用途 |
|---|---|---|
| `nvme0n1p2` | 1GB | `/boot/efi` |
| `pve-root` | 96GB | `/`（Proxmox の OS、ストレージ `local`） |
| `pve-swap` | 8GB | スワップ |
| `pve-data` | 348.8GB | LVM-Thin（ストレージ `local-lvm`） |

- 確かめた日：2026-11-29（`lscpu`、`free -h`、`lsblk`、`ip -br link`。→ T0002）

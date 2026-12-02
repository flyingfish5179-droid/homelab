# inventory

ホスト1台ごとの情報の正本。

## VMID と IP の付け方

- VMID：LXC は 100番台、VM は 200番台（→ T0002）
- IP：ホスト（Proxmox ホスト、VM / LXC）には固定 IP を設定し、ルーターでも同じ IP を MAC アドレスに予約する（DHCP の手動割り当て）。固定 IP が DHCP の配布範囲の中にあるので、ほかの端末に配られないようにするため（→ T0002、T0003）
  - ルーターの DHCP の配布範囲は `192.168.11.2`〜`192.168.11.65`（64台）。VM / LXC と、iPhone などの無線 LAN の端末が共用する。
  - homelab 用の範囲は分けない。VM / LXC を作るたびに、配布範囲の中の空いている IP を予約し、この表に書く（理由：予約した IP はほかの端末に配られないため。→ T0002）

## ホスト一覧

| VMID | 種別 | ホスト名 | IP | スペック | 用途 | Claude の操作 |
|---|---|---|---|---|---|---|
| - | 物理 | zoo | 192.168.11.48 | Intel N150（4コア）/ メモリ 16GB / NVMe 512GB（→ hardware.md） | Proxmox VE ホスト（→ services/proxmox.md） | 不可 |
| 100 | LXC | panda | 192.168.11.54 | 2コア / メモリ 4GB ＋ スワップ 1GB / ディスク 32GB | panda（→ services/panda.md） | 可（→ T0005） |

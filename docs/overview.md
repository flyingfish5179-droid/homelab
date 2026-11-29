# 全体の構成

```
自宅LAN（192.168.11.0/24）
   │
   ├─ ルーター（192.168.11.1）
   │
   └─ zoo（MINISFORUM UN150P / Proxmox VE / 192.168.11.48）
        └─ vmbr0
             └─ VM / LXC：まだない
```

- ホストの一覧：inventory.md
- ネットワーク：network.md
- ハードウェア：hardware.md
- システム：services/（proxmox.md）

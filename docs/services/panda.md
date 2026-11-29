# panda

- 構成：LXC 100（→ inventory）
- OS：Debian 13（テンプレート `debian-13-standard_13.6-1_amd64.tar.zst`）
- LXC の設定：非特権、`nesting=1`（Debian 13 の systemd を正しく動かすため）、`onboot 1`、`startup order=10,up=15`、`net0` は `firewall=1`
- IP：固定 `192.168.11.54/24`。ルーターでも予約している（→ network.md）
- 待受：`0.0.0.0:8080`（panda のアプリ。アプリの構築は panda 側で行う）
- 仕様：`/Users/alien/Documents/projects/panda/docs/spec.md`（2.1、12.3）
- 関連タスク：T0003（LXC の作成）

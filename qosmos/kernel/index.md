---
description: Qosmosの仕組みの文書の一覧
audience: Qosmosの仕組みを知りたい・変えたい人
---

# Qosmosの仕組みの文書
```
kernel/
├── boot.md        起動のきっかけと手順，ストレージ・ネットワークの各段階
├── memory.md      メインメモリの割り振りと，プロセスの領域
├── console.md     UARTの送受信と，telnetの接続・送受信・オプション交渉
├── filesystem.md  FAT32ファイルシステムのマウントと書き込み
├── network.md     ネットワークの設定・pingへの応答・TCPの扱い
├── exec.md        実行ファイルをプロセスとして読み込んで動かす仕組み(タイマー割り込みで止めた後の再開を含む)と，終わらせる仕組み
└── syscall.md     システムコールを受け付けて機能へ振り分ける仕組み
```

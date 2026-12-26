# pulse-lab

遠隔操作の仕組みを学ぶために、操作の値と映像をネットワーク越しに届ける部品を1つずつ実装するリポジトリです。

## Overview

映像の伝送では、映像圧縮、WebRTC、AWSを学びます。操作の伝送では、Node.js、UDP、WebSocketを学びます。
2027年3月までに、ブラウザからROS 2の仮想車両を遠隔操作できるようにすることが目標です。

## Architecture

```mermaid
flowchart LR
  gamepad --> input
  input -->|UDP| bridge
  bridge -->|WebSocket?| console
  console -->|WebRTC DataChannel?| remote
  remote -->|WebSocket?| remote_bridge
  remote_bridge -->|UDP?| output
  output -->|ROS 2 topic?| simulator
```

図の`?`と表の`(TBD)`は、まだ実装していない予想です。

| Component | Role | Protocol to next |
| --- | --- | --- |
| `input` | ゲームパッドの値を読み取り、送信する | UDP |
| `bridge` | 受信した値をブラウザが受け取れる通信方式に変換して配る | WebSocket (TBD) |
| `console` | 操作者が見るブラウザ画面。値と状態を表示し、相手側へ値を送る | WebRTC DataChannel (TBD) |
| `remote` | 相手側のブラウザ画面。`console`から値を受け取る | WebSocket (TBD) |
| `remote_bridge` | `remote`が受け取った値をUDPに戻して送る | UDP (TBD) |
| `output` | 受信した値をシミュレーターへの指令に変換する | ROS 2 topic (TBD) |

## Experiments

### 2026-12-27: UDP datagram over loopback

**Purpose**: `nc`を使って、同じMac上の2つのプロセス間でUDPデータグラムを送受信できるか確かめる。

**Environment**: macOS 26.3.1, `nc`

**Steps**

```bash
# Terminal 1: receiver
nc -ul 5005

# Terminal 2: sender
nc -u 127.0.0.1 5005
```

送信側で `boom 0.5` を入力し、Enterを押した。

**Result**: 受信側のターミナルに`boom 0.5`が表示された。

**Discussion**: ソケットを扱うCLIコマンドである`nc`を2回起動し、受信側と送信側の2つのプロセスを立てた。受信側はUDPソケットをポート5005に`bind`して待つ。送信側がループバックアドレス`127.0.0.1`のポート5005宛てに送ると、カーネルが宛先のIPアドレスとポート番号を見て、受信側のソケットに渡す。そのため、文字列`boom 0.5`が受信側に届いた。

この実験では、データの欠落や、別のPCとの通信は確かめていない。

## Status

- [x] UDP loopback experiment
- [ ] Command-line tool in Node.js

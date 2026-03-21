## これ何？

モバイルアプリからFoxglove Bridgeに接続し、ROSレイヤーと通信する方法についてまとめた資料

## シーケンス

### Topic Subscribe
WebSocketで接続し、ROS2レイヤーからPublishされる/helloメッセージを購読して受信するまでの流れ

```bash
ros2 topic pub /hello std_msgs/msg/String "data: 'Hello world'" -r 1
```

```mermaid
sequenceDiagram
    participant Screen as Screen
    participant ViewModel as ViewModel
    participant Repository as Repository
    participant WebSocketClient as WebSocketClient
    participant Bridge as Foxglove Bridge
    participant ROS as ROS

    Note over Screen,ROS: Phase 1: Bridge への接続

    Screen->>ViewModel: connect (Foxglove 選択)
    ViewModel->>Repository: connect(ipAddress)
    Repository->>WebSocketClient: connect(ipAddress)
    WebSocketClient->>Bridge: WebSocket 接続 (Sec-WebSocket-Protocol)
    Bridge-->>WebSocketClient: 接続確立

    Note over Screen,ROS: Phase 2: 初期メッセージ受信

    Bridge->>WebSocketClient: serverInfo (JSON) 【FoxgloveJsonMessageParser, FoxgloveMessageOperation, FoxgloveServerInfo】
    WebSocketClient->>WebSocketClient: capabilities 確認 【FoxgloveServerInfo】

    Bridge->>WebSocketClient: advertise (channels: /hello 等, channelId 付き) 【FoxgloveJsonMessageParser, FoxgloveAdvertise】
    WebSocketClient->>WebSocketClient: トピック名 → channelId マップを保持 【FoxgloveAdvertise】

    Bridge->>WebSocketClient: advertiseServices (任意) 【FoxgloveJsonMessageParser, FoxgloveAdvertiseServices】
    WebSocketClient->>WebSocketClient: サービス名 → serviceId マップを保持 【FoxgloveAdvertiseServices】
    WebSocketClient-->>ViewModel: connectionState: connected

    Note over Screen,ROS: Phase 3: 購読と受信

    Screen->>Repository: subscribeHello
    Repository->>WebSocketClient: startSubscribe(topic: /hello)
    WebSocketClient->>WebSocketClient: channelId を advertise マップから取得
    WebSocketClient->>Bridge: subscribe 【FoxgloveSubscribe】
    Bridge-->>Bridge: /hello の購読を開始

    Note over ROS,Bridge: ROS が /hello に publish

    ROS->>Bridge: publish /hello
    Bridge->>Bridge: Message Data をバイナリ化
    Bridge->>WebSocketClient: バイナリ Message Data (opcode 0x01) 【FoxgloveBinaryMessageParser, FoxgloveBinaryOpcode】
    WebSocketClient->>WebSocketClient: opcode 判定・JSON デコード 【FoxgloveBinaryMessageParser】
    WebSocketClient->>Repository: onMessage(.success(message))
    Repository->>Screen: onMessage(.success(HelloTopicResponse))
```


## ROS Bridge と Foxglove Bridge の主な違い


| 項目       | ROS Bridge            | Foxglove Bridge                                 |
| -------- | --------------------- | ----------------------------------------------- |
| ポート      | 9090                  | 8765                                            |
| プロトコル    | rosbridge JSON        | Foxglove WebSocket (`foxglove.websocket.v1`)    |
| トピック購読   | トピック名で直接 subscribe    | サーバーの `advertise` で channelId を取得してから subscribe |
| トピック配信   | JSON テキスト             | Client Advertise → バイナリ Client Message Data     |
| サービス呼び出し | JSON (`call_service`) | advertiseServices 受信後、バイナリ Service Call Request |
| メッセージ形式  | テキスト JSON             | テキスト JSON + バイナリ                                |



## 参考


| 内容                                   | URL                                                                                                                    |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| foxglove_bridge の接続方法・セットアップ・パラメータ   | [ROS foxglove_bridge 公式ドキュメント](https://docs.ros.org/en/jazzy/p/foxglove_bridge/index.html)                             |
| Foxglove から foxglove_bridge に接続する方法  | [Foxglove Docs - ROS Foxglove bridge](https://docs.foxglove.dev/docs/connecting-to-data/ros-foxglove-bridge)           |
| Foxglove SDK（推奨。foxglove_bridge が使用） | [Foxglove SDK Docs](https://docs.foxglove.dev/sdk) / [foxglove/foxglove-sdk](https://github.com/foxglove/foxglove-sdk) |
| foxglove_bridge のソース（ROS 2 版）        | [foxglove/foxglove-sdk - ros](https://github.com/foxglove/foxglove-sdk/tree/main/ros)                                  |


**注意**: [foxglove/ws-protocol](https://github.com/foxglove/ws-protocol) の spec.md は非推奨（deprecated）となっている。プロトコル仕様の参照には [Foxglove SDK](https://github.com/foxglove/foxglove-sdk) への移行が推奨され、実装の詳細は foxglove-sdk 内の各言語バインディング（Rust, C++, Python）のソースを参照すること。
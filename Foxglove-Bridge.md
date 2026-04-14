# これ何？

Foxglove Bridgeのシステム構成をまとめたもの（Created by Cursor）.  
https://github.com/foxglove/foxglove-sdk/tree/main/ros/src/foxglove_bridge を参考にドキュメントを生成.

# Functional Design
## 1. 機能ごとのアーキテクチャ概要

foxglove_bridge は **単一の ROS 2 ノード**（`FoxgloveBridge`）内で **Foxglove SDK の `WebSocketServer`** と **rclcpp** を統合する。

| 機能領域 | 主な実装の寄り所 | 概要 |
|----------|------------------|------|
| WebSocket / チャネル | `ros2_foxglove_bridge.cpp`, SDK | クライアント購読に応じて ROS 購読を張る |
| メッセージ定義 | `message_definition_cache.*` | `.msg` / `.idl` 等の定義解決とキャッシュ |
| パラメータ | `parameter_interface.*` | ノード別 `AsyncParametersClient` とホワイトリスト |
| サービス | `generic_client.*` | 型サポート動的ロードとシリアライズ要求/応答 |
| アセット | `fetchAsset` → `resource_retriever` | URI 解決と allowlist |
| 接続グラフ | `rosgraphPollThread` 等 | トピック型マップのポーリングと更新 |

## 2. システム構成図

foxglove_bridge は **rclcpp ノード**として動作する。トピック／サービス／パラメータのやり取りは **すべて RMW（ROS Middleware Interface）を経由**し、実装としては **DDS**（Fast DDS、Cyclone DDS 等、環境で選択された RMW 実装）上を他ノードと共有する。ブリッジがデータを「各 ROS ノードへ渡す」経路も、この **rclcpp → RMW → DDS** のスタックを通る。

```mermaid
flowchart TB
  subgraph Client["クライアント（Foxglove 等）"]
    FG[WebSocket クライアント]
  end

  subgraph Bridge["foxglove_bridge ノード"]
    WS[WebSocketServer SDK]
    FB[FoxgloveBridge + rclcpp]
    WS <--> FB
  end

  subgraph RMW["RMW レイヤ"]
    RMWAPI[RMW API]
    DDS[DDS 実装<br/>Fast DDS / Cyclone DDS 等]
    RMWAPI <--> DDS
  end

  subgraph Others["その他の ROS 2 ノード"]
    N1[ノード A]
    N2[ノード B]
    N3[…]
  end

  FG <-->|WSS/WS| WS
  FB <-->|rclcpp| RMWAPI
  DDS <-->|DDS ワイヤ| N1
  DDS <-->|DDS ワイヤ| N2
  DDS <-->|DDS ワイヤ| N3
```

ASCII による簡略図:

```
┌─────────────────────────────────────────────────────────┐
│                    Foxglove クライアント                  │
│                  (WebSocket / WSS)                        │
└───────────────────────────┬─────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────┐
│              foxglove_bridge (FoxgloveBridge)              │
│  ┌──────────────┐  ┌────────────────┐  ┌──────────────┐  │
│  │ WebSocket    │  │ GenericSub/Pub │  │ Parameter    │  │
│  │ Server (SDK) │  │ + QoS 決定     │  │ Interface    │  │
│  └──────────────┘  └────────────────┘  └──────────────┘  │
└───────────────────────────┬─────────────────────────────┘
                            │ rcl / rclcpp
┌───────────────────────────▼─────────────────────────────┐
│  RMW（ROS Middleware Interface）                           │
│         ↕ 実装として DDS（Fast DDS / Cyclone DDS 等）       │
└───────────────────────────┬─────────────────────────────┘
                            │ トピック・サービス・グラフ上の他ノード
┌───────────────────────────▼─────────────────────────────┐
│              その他の ROS 2 ノード（購読者・パブリッシャ等）    │
└────────────────────────────────────────────────────────────┘
```

パラメータ取得やサービス呼び出しも、ノードが **rclcpp のクライアント／グラフ API** を通す限り、同じプロセス群・DDS ドメイン上の **RMW スタック**に依存する。

## 3. データモデル定義（論理）

永続 DB は持たない。ランタイム状態の論理モデルを以下に示す。

```mermaid
erDiagram
  CLIENT ||--o{ CHANNEL_SUB : "subscribe"
  CLIENT ||--o{ CLIENT_AD : "advertise"
  CHANNEL ||--o{ SUBSCRIPTION : "maps to"
  CHANNEL {
      uint64 channel_id
      string topic_name
      string message_encoding
  }
  SUBSCRIPTION {
      string topic_name
      qos_profile qos
  }
  CLIENT_AD {
      string topic_name
      string topic_type
  }
```

- **ChannelId / ClientId**: WebSocket 上のチャネルとクライアントを識別。
- **Subscription**: `(ChannelId, ClientId)` と `GenericSubscription` を対応付け（`PairHash` によるキー）。

## 4. コンポーネント設計

```mermaid
graph TB
  subgraph Node["rclcpp::Node: FoxgloveBridge"]
    WSVR[foxglove::WebSocketServer]
    MDC[MessageDefinitionCache]
    PI[ParameterInterface]
    GC[GenericClient 群]
  end
  WSVR -->|onSubscribe / onMessageData| Node
  MDC -->|schema for channel| WSVR
  PI -->|get/set/subscribe| WSVR
  GC -->|service call| WSVR
```

### 4.1 主要クラス

| コンポーネント | 責務 |
|----------------|------|
| `FoxgloveBridge` | ライフサイクル、SDK サーバー設定、トピック/サービス/パラメータの橋渡し |
| `MessageDefinitionCache` | ROS メッセージ定義の取得とキャッシュ |
| `ParameterInterface` | ホワイトリスト適用、ノード別パラメータクライアント、無応答ノードの扱い |
| `GenericClient` | 任意サービス型への動的クライアントとレスポンス連携 |

## 5. ユースケース図

```mermaid
graph LR
  Dev[開発者]
  Op[運用者]
  Bridge[foxglove_bridge]
  RMW[RMW / DDS]
  ROS[他 ROS 2 ノード]
  FG[Foxglove クライアント]

  Dev -->|launch で起動| Bridge
  FG -->|接続・購読| Bridge
  Bridge -->|rclcpp 経由| RMW
  RMW <-->|DDS| ROS
  Bridge -->|パラメータ・サービス| RMW
  Op -->|ホワイトリスト・TLS 設定| Bridge
```

## 6. 画面遷移図・ワイヤフレーム

本パッケージは **GUI を提供しない**（ヘッドレス ROS ノード）。利用者向け UI は **Foxglove クライアント側**に属する。ここでは対象外とし、接続フローのみ記載する。

```mermaid
sequenceDiagram
  participant C as クライアント
  participant W as WebSocketServer
  participant FB as FoxgloveBridge rclcpp
  participant RMW as RMW DDS
  participant N as 他ノード

  C->>W: 接続
  W->>C: サーバー情報・チャネル一覧等（プロトコル準拠）
  C->>W: 購読チャネル指定
  W->>FB: GenericSubscription 作成
  FB->>RMW: 購読登録
  RMW->>N: DDS 上でマッチした Publisher と接続
  N-->>RMW: メッセージ配信
  RMW-->>FB: 受信
  FB-->>W: シリアライズ済みメッセージ
  W-->>C: バイナリ/JSON ペイロード
```

クライアントから **client publish** でトピックへ出す場合も、`GenericPublisher` が **rclcpp → RMW → DDS** を経由して他ノードのサブスクライバへ届く。

## 7. API 設計（外部連携）

### 7.1 アプリケーション API

- **REST/HTTP API は提供しない**。クライアントは **WebSocket** のみ。
- プロトコル仕様は Foxglove / ws-protocol 側の **Server capabilities** およびメッセージ仕様に従う（README の `capabilities` 一覧参照）。

### 7.2 ROS インターフェース

| 種別 | 例 | 備考 |
|------|-----|------|
| パラメータ | `port`, `address`, `topic_whitelist`, … | 起動時に宣言・取得 |
| トピック（診断） | `/foxglove_bridge/client_count` | `publish_client_count` が true のとき |

### 7.3 将来のバックエンド連携

別バックエンド REST API は **本パッケージのスコープ外**。必要になった場合はクライアント側または別プロセスで実装し、本ブリッジは引き続き WebSocket のみを担当する想定とする。

# Architecture
## 1. テクノロジースタック

| 層 | 技術 |
|----|------|
| 言語 | C++17 |
| ビルド | CMake 3.10.2 以上、ament_cmake、colcon |
| ROS | ROS 2（rclcpp、rclcpp_components） |
| Foxglove | Foxglove SDK（C++）：`WebSocketServer`、`Context`、チャネル／パラメータ抽象 |
| SDK 取得 | `FetchContent` でリリース ZIP（Linux x86_64 / aarch64）。ローカルビルド時は `USE_LOCAL_SDK` 等（README 参照） |
| 非同期 I/O | ASIO（スタンドアロン既定、オプションで Boost ASIO） |
| シリアライズ / 内省 | rosx_introspection |
| JSON | nlohmann_json（利用可能時にリンク） |
| URI / アセット | resource_retriever |
| テスト | ament_cmake_gtest、OpenSSL、websocketpp（テスト依存） |

## 2. 開発ツールと手法

| 項目 | 内容 |
|------|------|
| フォーマット | `.clang-format`（リポジトリ同梱） |
| コンパイル警告 | MSVC: `/W4 /WX`、Clang/GCC: `-Wall -Wextra -Wpedantic -Werror` 等（`CMakeLists.txt` の `enable_strict_compiler_warnings`） |
| Lint | `ament_lint_auto`（`BUILD_TESTING` 時） |
| テスト実行 | `ros/` 下で `make test`（colcon test） |
| コンテナ | `Dockerfile` / `make docker-build-*` で複数 ROS ディストリビューションを対象 |

## 3. 技術的制約と要件

### 3.1 プラットフォーム

- **サポート**: Linux、**x86_64** および **aarch64**（CMake で Foxglove SDK の ZIP を選択）。
- 上記以外の組み合わせは `CMakeLists.txt` により **設定エラー**となる。

### 3.2 エンディアン

- ビッグエンディアンでは `ARCH_IS_BIG_ENDIAN=1` が定義される（テスト・相互運用のため）。

### 3.3 プロトコルとエンコーディング

- WebSocket 上でサポートするエンコーディング例: **`cdr`**, **`json`**（サーバー起動時の `supported_encodings`）。

### 3.4 パラメータ

- 多くの動作は **ノード起動時に宣言された ROS パラメータ**で決まる。README に「実行中の変更は想定しない」旨がある。

### 3.5 TLS

- `tls=true` のとき **X.509 証明書**と **PEM PKCS#8 秘密鍵**が必須。ファイル読み込みに失敗すると起動しない。

## 4. パフォーマンス要件

| 観点 | 方針 |
|------|------|
| スループット | C++ と Foxglove SDK を用い、rosbridge 比で高負荷に強いことを設計目標とする（README の動機） |
| 並列性 | `num_threads` でマルチスレッド executor の並列度を制御（0 は CPU コア数相当） |
| QoS | `min_qos_depth` / `max_qos_depth` でサブスクライバの深さに上下限。`best_effort_qos_topic_whitelist` で強制 best effort |
| メモリ | `send_buffer_limit`（launch）等でバッファ関連の制約をクライアント側と調整可能 |

## 5. システム構成（デプロイ観点）

```mermaid
graph TB
  subgraph Robot["ロボット / シミュレータ"]
    ROS[ROS 2 プロセス群]
    FB[foxglove_bridge]
    ROS --- FB
  end
  subgraph Network["LAN / VPN"]
  end
  subgraph Dev["開発マシン"]
    APP[Foxglove]
  end
  FB <-->|8765 等| Network
  Network <-->|WS/WSS| APP
```

## 6. バージョンと識別子

- **パッケージバージョン**: `package.xml` / `CMakeLists.txt` の `project(VERSION …)` と一致。
- **ビルド時**: `version.hpp.in` から `version.hpp` を生成。Git があれば describe ベースのハッシュを埋め込み可能。

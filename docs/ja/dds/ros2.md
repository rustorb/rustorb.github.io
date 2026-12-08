# ROS 2: rmw_rustorb

**rmw_rustorb は、rustorb-dds の上で動く ROS 2 のミドルウェア（rmw）実装です。** これを使うと、rclcpp や rclpy のノード、`ros2` コマンド、rosbag2 など ROS 2 の全体が rustorb-dds の上で動きます。Fast DDS に対する `rmw_fastrtps_cpp`、Cyclone DDS に対する `rmw_cyclonedds_cpp` と同じ位置づけです。同じネットワークにいるそれらの実装のノードとも通信できます。

ソースは [rustorb/rmw_rustorb](https://github.com/rustorb/rmw_rustorb) にあります。まだリリースはないので、ROS 2 のワークスペースでソースからビルドします。

rustorb-dds と同じく、公開されている文書（`rmw` のヘッダ、ROS 2 の設計記事、OMG の仕様）と、ほかの実装との黒箱の試験だけをもとに書いています。ほかの rmw 実装のソースコードは読んでいません。

## ビルドと使い方

ROS 2 の **Jazzy** か **Lyrical**（Rolling も CI でビルドしています）と、Rust 1.89 以降（`cargo` に `PATH` が通っていること）が必要です。

```sh
mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
git clone https://github.com/rustorb/rmw_rustorb.git
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
colcon build --packages-select rmw_rustorb
```

最初のビルドでは Rust のクレートをダウンロードします。あとはほかの rmw 実装と同じように `RMW_IMPLEMENTATION` で選びます。

```sh
source ~/ros2_ws/install/setup.bash
export RMW_IMPLEMENTATION=rmw_rustorb
ros2 run demo_nodes_cpp talker
```

別の端末で、rmw_rustorb でも、ほかの実装でも受け取れます。

```sh
RMW_IMPLEMENTATION=rmw_fastrtps_cpp ros2 run demo_nodes_cpp listener
```

`ROS_DOMAIN_ID`、`ROS_SECURITY_ENABLE`、`ROS_SECURITY_KEYSTORE`、`ROS_SECURITY_STRATEGY` の意味は ROS 2 のほかの場面と同じです。

## できること

| | |
| --- | --- |
| トピック | 任意のメッセージ型（C と C++）の publisher と subscription、シリアライズ済みメッセージ、ROS 2 の QoS（reliability、durability、history、deadline、lifespan、liveliness） |
| サービス、パラメータ、アクション | シーケンス番号とタイムスタンプ付きの client と service。その上で rclcpp と rclpy のパラメータサービスとアクションが動きます |
| グラフ | ノード、トピック、サービスとその型、だれがどの QoS で publish、subscribe しているか。`ros2 node`、`ros2 topic`、`ros2 service` で見えるものです |
| イベント | deadline missed、liveliness lost と changed、incompatible QoS、matched、message lost、incompatible type |
| コンテントフィルタ | subscription を作るときに指定するほか、あとから設定、変更、解除できます |
| セキュリティ（SROS 2） | SROS 2 のキーストアのファイルを使った DDS Security。`rmw_fastrtps_cpp` との間で試験しています |
| メッセージの貸し出し | 大きさの決まったメッセージ型では、publisher が共有メモリの上でメッセージを作り、同じホストの rmw_rustorb の subscription がそのまま読みます。シリアライズもコピーもしません |
| rosbag2 | 記録と再生 |

まだないもの: network flow endpoint、dynamic message、publisher と subscription の allocation、`rmw_init` の discovery range と static peers。

## 試験

プルリクエストごとに Jazzy、Lyrical、Rolling でビルドして試験しています。

- `rmw` の各関数の試験と、`rmw_fastrtps_cpp` との両方向の試験（トピック、グラフ、サービス、アクション、SROS 2、rosbag2）
- ROS 2 の rmw 実装向け適合試験 `test_rmw_implementation`

Jazzy では rclcpp の試験（113 本中 113 本）と rcl の試験（29 本中 27 本）が通ります。rcl の残り 2 本には、メッセージの貸し出しとコンテントフィルタを、名前を知っている実装にだけ期待している箇所があります。

## つくり

`rmw_*` 関数を持つ薄い C++ のパッケージの下で、Rust のライブラリ（`rustorb-dds-rmw`）が rustorb-dds を使って処理します。メッセージと CDR の変換には introspection 型サポートを使うので、メッセージ型ごとのコード生成も、ほかのベンダの型サポートも要りません。DDS の型、名前、discovery のデータは ROS 2 の DDS 上の決まりに従っているので、DDS を使うほかの実装のノードからは自分たちの仲間として見えます。

計画と進み具合は [rustorb/rustorb-dds#157](https://github.com/rustorb/rustorb-dds/issues/157) にあります。

# ROS 2: rmw_rustorb

**rmw_rustorb is a ROS 2 middleware (rmw) implementation on rustorb-dds.** With it, the nodes of rclcpp and rclpy, the `ros2` command line tools, rosbag2 and the rest of ROS 2 run on rustorb-dds, as they do on Fast DDS with `rmw_fastrtps_cpp` or on Cyclone DDS with `rmw_cyclonedds_cpp`. Its nodes talk with the nodes of those implementations on the same network.

The source is in [rustorb/rmw_rustorb](https://github.com/rustorb/rmw_rustorb). It has no release yet: build it from source in a ROS 2 workspace.

Like rustorb-dds, it is written from public documents only (the `rmw` headers, the ROS 2 design articles and the OMG specifications) and from black-box tests with the other implementations. No source code of another rmw implementation was read.

## Build and use

You need ROS 2 **Jazzy** or **Lyrical** (Rolling is built in CI too) and Rust 1.89 or later with `cargo` on the `PATH`.

```sh
mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
git clone https://github.com/rustorb/rmw_rustorb.git
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
colcon build --packages-select rmw_rustorb
```

The first build downloads the Rust crates. Then choose it with `RMW_IMPLEMENTATION`, as any rmw implementation:

```sh
source ~/ros2_ws/install/setup.bash
export RMW_IMPLEMENTATION=rmw_rustorb
ros2 run demo_nodes_cpp talker
```

In another terminal, with rmw_rustorb or with another implementation:

```sh
RMW_IMPLEMENTATION=rmw_fastrtps_cpp ros2 run demo_nodes_cpp listener
```

`ROS_DOMAIN_ID`, `ROS_SECURITY_ENABLE`, `ROS_SECURITY_KEYSTORE` and `ROS_SECURITY_STRATEGY` mean what they mean elsewhere in ROS 2.

## What works

| | |
| --- | --- |
| Topics | Publishers and subscriptions of any message type, C and C++; serialized messages; the QoS policies of ROS 2 (reliability, durability, history, deadline, lifespan, liveliness) |
| Services, parameters, actions | Clients and services with their sequence numbers and timestamps, and so the parameter services and actions of rclcpp and rclpy |
| Graph | The nodes, topics and services with their types, who publishes and subscribes with which QoS, as `ros2 node`, `ros2 topic` and `ros2 service` show them |
| Events | Deadline missed, liveliness lost and changed, incompatible QoS, matched, message lost, incompatible type |
| Content filters | Given with the subscription, or set, changed and removed later |
| Security (SROS 2) | DDS Security with the files of an SROS 2 keystore; tested with `rmw_fastrtps_cpp` |
| Loaned messages | For message types of a fixed size: a publisher builds the message in shared memory, and the subscriptions of rmw_rustorb on the host read it there, with no serialization and no copy |
| rosbag2 | Recording and playing |

Not yet: network flow endpoints, dynamic messages, publisher and subscription allocations, the discovery range and static peers of `rmw_init`.

## Performance

Measured with [performance_test](https://gitlab.com/ApexAI/performance_test) (Apex.AI) on ROS 2 Jazzy, with a publisher process and a subscriber process on one host (Core i7-8700K, Ubuntu, Linux 7.0), a single threaded executor of rclcpp and KEEP_LAST 16. The same image runs the three implementations: rmw_rustorb (2026-12-08), `rmw_fastrtps_cpp` 8.4.5 with Fast DDS 2.14.6, and `rmw_cyclonedds_cpp` 2.2.4 with Cyclone DDS 0.10.5. Each number is one run of 15 s, BEST_EFFORT / RELIABLE.

Latency at 1000 messages a second, mean in microseconds:

| Message | rmw_rustorb | rmw_fastrtps_cpp | rmw_cyclonedds_cpp |
| --- | --- | --- | --- |
| 1 KB | 110 / 114 | 99 / 121 | 96 / 102 |
| 64 KB | 112 / 116 | 141 / 130 | 115 / 107 |
| 1 MB | 335 / 319 | 255 (70% lost) / 7045 | 606 / 830 |
| 1 MB, loaned | 209 / 219 | 159 / 169 | - |

Messages received in a second when the publisher sends as fast as it can:

| Message | rmw_rustorb | rmw_fastrtps_cpp | rmw_cyclonedds_cpp |
| --- | --- | --- | --- |
| 1 KB | 150799 / 124312 | 93638 / 91390 | 196862 / 172621 |
| 64 KB | 75250 / 68288 | 71668 / 43744 | 31403 / 30804 |
| 1 MB | 7250 / 6992 | 6152 / 3077 | 2095 / 1358 |

Every run, and how to repeat it, is in [bench/](https://github.com/rustorb/rmw_rustorb/tree/main/bench) of the repository.

## How it is tested

Every pull request builds and tests it on Jazzy, Lyrical and Rolling:

- its own tests of each `rmw` function, and tests with `rmw_fastrtps_cpp` in both directions: topics, the graph, services, actions, SROS 2, rosbag2
- `test_rmw_implementation`, the conformance tests of ROS 2 for rmw implementations

The tests of rclcpp (113 of 113) and of rcl (27 of 29) pass with it on Jazzy. In the two rcl tests left, some cases expect loaned messages and content filters only from implementations they know by name.

## How it is made

A thin C++ package holds the `rmw_*` functions, and a Rust library under it (`rustorb-dds-rmw`) does the work on rustorb-dds. Messages are converted to and from CDR with the introspection type supports, so no code is generated per message type and no type support of another vendor is needed. The DDS types, names and discovery data follow the conventions of ROS 2 on DDS, which is why the nodes of the other DDS-based implementations see them as their own.

The plan and the progress are in [rustorb/rustorb-dds#157](https://github.com/rustorb/rustorb-dds/issues/157).

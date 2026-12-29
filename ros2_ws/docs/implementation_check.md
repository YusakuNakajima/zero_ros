# 実装確認手順

Mock Components / JointTrajectoryController / MoveIt2 / Gazebo が動くことを順に確認する手順です。
ROS 2 Humble を前提とし、すべてシミュレーションなので実機は不要です。

起動用と確認用にターミナルを2つ使います。どちらも最初に次を実行してください。

```bash
cd ~/ros2_ws
source install/setup.bash   # 初回はビルド後に実行
```

各項目の launch は、次へ進む前に `Ctrl+C` で終了してください（同じ名前の controller が衝突します）。

## 0. ビルド

`ros_study` の `package.xml`、`setup.cfg`、`resource/` は、スライドの手順どおり `ros2 pkg create` で作る前提のため、リポジトリには含まれていません。まだない場合は、別の場所に生成してコピーします。

```bash
cd ~/ros2_ws
tmp=$(mktemp -d)
ros2 pkg create --build-type ament_python ros_study --destination-directory "$tmp"
cp -rn "$tmp"/ros_study/{package.xml,setup.cfg,resource} src/ros_study/
```

```bash
colcon build
source install/setup.bash
```

`ros_study` と `ros_study_cpp` の2つが finished になれば成功です。

## 1. Mock Components

```bash
# 起動用
ros2 launch ros_study ur5e_bringup_with_mock_components.launch.py
```

```bash
# 確認用
ros2 control list_controllers
ros2 topic echo /joint_states --once
```

- `joint_state_broadcaster` と `scaled_joint_trajectory_controller` が `active`
- `/joint_states` に6関節の値が出る
- RViz に UR5e が表示される

## 2. JointTrajectoryController

1 の launch を起動したまま実行します。

```bash
# 確認用
ros2 run ros_study jtc_demo
```

- RViz のロボットが約7.5秒動き、元の姿勢に戻る
- `Trajectory execution finished with status: 0` と表示される

## 3. MoveIt2

1 の launch を終了してから起動します。`use_fake_hardware` の既定値は `true` なので、このままでは実機に接続しません。

```bash
# 起動用
ros2 launch ros_study ur5e_bringup_for_real_robot.launch.py
```

`You can start planning now!` と表示されたら、次の順に実行します。

```bash
# 確認用
ros2 run ros_study_cpp ur_moveit_demo_cpp
ros2 run ros_study jtc_with_ik_demo
```

- `ur_moveit_demo_cpp`: `[joint_target]` と `[pose_target]` の両方が `Planning and execution succeeded.`
- `jtc_with_ik_demo`: `Trajectory execution finished successfully.`

起動直後は腕が真上に伸び切っており、手先をさらに上げる `jtc_with_ik_demo` は `IK failed to find a solution.` になります。先に `ur_moveit_demo_cpp` で腕を曲げておいてください。

1 の Mock Components 構成（エンドエフェクタ付きモデル）に MoveIt を重ねる場合は、代わりに次で起動します。確認用のコマンドは同じです。

```bash
# 起動用
ros2 launch ros_study ur5e_bringup_with_mock_components.launch.py launch_moveit:=true
```

## 4. Gazebo

`gz_ros2_control` が必要です（`docker/` のイメージには導入済み）。

```bash
# 起動用
ros2 launch ros_study ur5e_bringup_with_gazebo.launch.py
```

`Unable to find or download file` で終了する場合は、`worlds/` がインストールされていません。`colcon build` をやり直し、`source install/setup.bash` を実行してください。

```bash
# 確認用
ros2 control list_controllers
ros2 run ros_study jtc_demo
```

- Gazebo と RViz に UR5e が表示される
- 2つの controller が `active` になり、`jtc_demo` で両方のロボットが動く

一時停止状態で起動した場合は、Gazebo の再生ボタン（▶）を押してください。

# my_bot: ROS 2 Differential Drive Robot

**Author:** Ashwin

Mapping, localization and autonomous navigation on a physical indoor robot.

## Components

| Part | Model used |
|---|---|
| Computer | _fill in (e.g. Raspberry Pi model)_ |
| Controller | Arduino: _fill in_ |
| Motor driver | _fill in_ |
| Motors with encoders | _fill in_ |
| LiDAR | RPLIDAR _fill in model_ |
| Battery and regulator | _fill in_ |
| Emergency stop switch | _fill in_ |

## Wiring

| From | To |
|---|---|
| Left encoder A / B | Arduino pins _fill in_ |
| Right encoder A / B | Arduino pins _fill in_ |
| Motor driver inputs | Arduino pins _fill in_ |
| Motors | Motor driver outputs |
| Arduino | Computer (USB) |
| LiDAR | Computer (USB) |
| Battery + | Fuse → stop switch → motor driver power |
| Battery | Voltage regulator → computer |
| All grounds | Connected together |

**Stopping the robot:** switch off the motor power with the emergency stop switch.

## Software

- Ubuntu 22.04, ROS 2 Humble

```bash
sudo apt install -y libserial-dev ros-humble-ros2-control ros-humble-ros2-controllers \
  ros-humble-navigation2 ros-humble-nav2-bringup ros-humble-slam-toolbox \
  ros-humble-xacro ros-humble-twist-mux ros-humble-twist-stamper \
  ros-humble-teleop-twist-keyboard ros-humble-rplidar-ros
```

The Arduino runs [ros_arduino_bridge](https://github.com/joshnewans/ros_arduino_bridge) firmware.

## Build

```bash
mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
git clone https://github.com/ashwhsy/my_bot.git
git clone -b humble https://github.com/joshnewans/diffdrive_arduino.git
cd ~/ros2_ws
rosdep update
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
```

Run `source ~/ros2_ws/install/setup.bash` in every new terminal.

## Hardware settings

Check these before running (`ls /dev/serial/by-path/` shows the USB ports):

- `description/ros2_control.xacro`: Arduino port, baud rate, encoder counts per revolution
- `launch/rplidar.launch.py`: LiDAR port
- `config/my_controllers.yaml` and `description/robot_core.xacro`: wheel radius and separation

## 1. Bring up the robot

Keep the wheels off the ground for the first test. Use one terminal per command.

```bash
ros2 launch my_bot launch_robot.launch.py
ros2 launch my_bot rplidar.launch.py
ros2 run twist_stamper twist_stamper --ros-args -r cmd_vel_in:=/diff_cont/cmd_vel_unstamped -r cmd_vel_out:=/diff_cont/cmd_vel
```

## 2. Teleoperate and check

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r /cmd_vel:=/cmd_vel_joy
ros2 topic echo /scan --once
ros2 topic echo /diff_cont/odom --once
ros2 run tf2_tools view_frames
```

## 3. Map and save

```bash
ros2 launch my_bot online_async_launch.py use_sim_time:=false
```

Drive slowly around the whole area, then save:

```bash
mkdir -p ~/ros2_ws/src/my_bot/maps
ros2 run nav2_map_server map_saver_cli -f ~/ros2_ws/src/my_bot/maps/my_map
```

## 4. Localize

Stop SLAM (`Ctrl+C`), then run:

```bash
ros2 launch my_bot localization_launch.py map:=$HOME/ros2_ws/src/my_bot/maps/my_map.yaml use_sim_time:=false
```

Open `rviz2` and set the robot's position with **2D Pose Estimate**.

## 5. Navigate

```bash
ros2 launch my_bot navigation_launch.py use_sim_time:=false \
  params_file:=$(ros2 pkg prefix my_bot)/share/my_bot/config/nav2_params.yaml
```

Send a goal in RViz with **Nav2 Goal**. Place an obstacle in the path to test avoidance.

## Demo videos

- Assembled robot: _link_
- Teleoperation: _link_
- Mapping: _link_
- Localization: _link_
- Autonomous navigation: _link_

## Credits

Based on [Ak-wagle/my_bot1](https://github.com/Ak-wagle/my_bot1).
# dev1_ws

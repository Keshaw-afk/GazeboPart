# Gazebo + ROS 2 Robot Simulation

A small multi-robot simulation made with **Gazebo Sim** and **ROS 2 Jazzy**. It contains 4 robots, LiDAR sensors, a top camera, obstacles and the ROS-Gazebo bridge.

![Gazebo Arena](Images/GazeboPhoto.png)

The ROS side processes the camera and LiDAR data and combines them into a state that can later be used for reinforcement learning.

![ROS State Processing](Images/ObservationPanel.png)

## Repositories

Gazebo world:

https://github.com/Keshaw-afk/GazeboPart

ROS 2 code:

https://github.com/Keshaw-afk/RosPart

## Requirements

* ROS 2 Jazzy
* Gazebo Sim Harmonic
* Python packages used by `RosPart`

In every new terminal:

```bash
source /opt/ros/jazzy/setup.bash
```

## Running Gazebo

```bash
git clone https://github.com/Keshaw-afk/GazeboPart.git
cd GazeboPart/gazebo_arena

export GZ_SIM_RESOURCE_PATH=$GZ_SIM_RESOURCE_PATH:$(pwd)/models

gz sim worlds/arena_world.sdf
```

Press the **Play** button in Gazebo after the world opens.

To see the available Gazebo topics:

```bash
gz topic -l
```

## Starting the ROS-Gazebo Bridge

In another terminal:

```bash
source /opt/ros/jazzy/setup.bash

cd GazeboPart/observation

ros2 run ros_gz_bridge parameter_bridge \
  --ros-args -p config_file:=bridge.yaml
```

`bridge.yaml` contains the topics being passed between Gazebo and ROS.

## Running the ROS Code

```bash
git clone https://github.com/Keshaw-afk/RosPart.git
cd RosPart

colcon build --symlink-install
source install/setup.bash
```

Start the camera processor:

```bash
ros2 run arena_perception_pkg camera_processing_node \
  --ros-args -p use_sim_time:=true
```

Start the LiDAR processor:

```bash
ros2 run arena_perception_pkg lidar_processing_node \
  --ros-args -p use_sim_time:=true
```

Then start the state aggregator:

```bash
ros2 run arena_perception_pkg get_rl_state_node
```

## Topics

Some of the important topics are:

```text
/arena/robot_1/cmd_vel
/arena/robot_1/pose
/arena/robot_1/rl_state
/arena/robot_1/scan_compressed

/arena/robot_2/...
/arena/robot_3/...
/arena/robot_4/...

/robot_1/lidar/scan
/robot_2/lidar/scan
/robot_3/lidar/scan
/robot_4/lidar/scan

/top_camera/image
```

The `cmd_vel` topics are used to **send commands**. The other topics mainly provide information from the simulation.

To inspect a topic:

```bash
ros2 topic echo /arena/robot_4/scan_compressed
```

To see all topics:

```bash
ros2 topic list
```

Useful debugging tools:

```bash
rqt_graph
rqt_image_view
```

## Moving a Robot

For example:

```bash
ros2 topic pub /arena/robot_1/cmd_vel \
geometry_msgs/msg/Twist \
"{linear: {x: 0.5, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.5}}" \
-r 10
```

Change `linear.x` and `angular.z` to change the robot's movement.

## If Something Breaks

Make sure Gazebo, the bridge and the ROS nodes are running.

Check Gazebo:

```bash
gz topic -l
```

Check ROS:

```bash
ros2 topic list
```

If things start behaving strangely, stop the running processes and restart the terminals. Gazebo/ROS can sometimes leave stale processes or data around.


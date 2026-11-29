# 2-Wheeled Differential-Drive Mobile Robot — ROS 1 + Gazebo Simulation

Simulation of an autonomous mobile robot (AMR) with a differential drive in **ROS 1 Noetic + Gazebo**.
The robot model is built from scratch in **URDF/Xacro** (including CAD meshes) and equipped with a
**360° Hokuyo laser scanner** and a **camera**. The model can be visualized in **RViz**, driven in
**Gazebo** with keyboard teleop, and used for **2D SLAM with Gmapping**.

![ROS](https://img.shields.io/badge/ROS-Noetic-blue) ![Gazebo](https://img.shields.io/badge/Gazebo-11-orange) ![Model](https://img.shields.io/badge/Model-URDF%2FXacro-green)

## Demo

https://github.com/user-attachments/assets/3a27f3d7-9996-4fc0-b06d-4b516defee06

<!-- Add screenshots: save images into docs/images/ and uncomment the lines below -->
<!--

| Gazebo simulation | RViz — SLAM map |
| --- | --- |
| ![Gazebo](docs/images/gazebo.png) | ![SLAM](docs/images/slam.png) |

-->

## Robot model

| Component | Parameters |
| --- | --- |
| Chassis | 198 × 119 × 62 mm, CAD mesh (Collada) |
| Drive | Differential drive, 2 wheels, radius 32 mm |
| Support | 1 caster wheel |
| Laser scanner | Hokuyo, 360°, 720 samples, range 0.1–30 m, 40 Hz, Gaussian noise σ = 0.01 m |
| Camera | 800 × 800 px, 30 FPS, 80° horizontal FOV |
| Velocity limits | 3 m/s linear, 4 rad/s angular |

Gazebo plugins: `gazebo_ros_diff_drive` (100 Hz, wheel odometry), `gazebo_ros_laser`,
`gazebo_ros_camera`, `gazebo_ros_p3d` (ground-truth odometry), `gazebo_ros_control`.

## Repository structure

```javascript
2_wheeled_robot_ros1/
└── my_robot_description/
    ├── urdf/                     # Xacro model + Gazebo plugins
    │   ├── my_robot.xacro            # main model (chassis, wheels, sensors)
    │   ├── my_robot_properties.xacro # dimensions and masses
    │   ├── sensors.xacro             # laser + camera links
    │   ├── my_robot.gazebo           # Gazebo plugins and sensor settings
    │   ├── macros.xacro              # inertia macros
    │   └── materials.xacro           # colors
    ├── meshes/                   # CAD meshes (.dae) + STEP sources
    ├── launch/
    │   ├── my_robot_rviz.launch        # model in RViz only
    │   └── my_robot_rviz_gazebo.launch # model in Gazebo + RViz
    ├── rviz/                     # RViz configs: model, navigation, SLAM
    └── world_gazebo/             # 4 custom Gazebo worlds (.world)
```

## Requirements

- Ubuntu 20.04 + ROS 1 Noetic (desktop-full)
- Packages:

```bash
sudo apt update
sudo apt install ros-noetic-gazebo-ros-pkgs ros-noetic-gazebo-ros-control \
                 ros-noetic-xacro ros-noetic-joint-state-publisher \
                 ros-noetic-robot-state-publisher ros-noetic-teleop-twist-keyboard \
                 ros-noetic-slam-gmapping
```

## Installation

```bash
mkdir -p ~/catkin_ws/src && cd ~/catkin_ws/src
git clone https://github.com/hassanjizzine0-afk/2_wheeled_robot_ros1.git
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

## Usage

### 1. Visualize the model in RViz (no physics)

```bash
roslaunch my_robot_description my_robot_rviz.launch
```

### 2. Run the simulation in Gazebo + RViz

```bash
roslaunch my_robot_description my_robot_rviz_gazebo.launch
```

### 3. Drive the robot with the keyboard

In a new terminal (with the workspace sourced):

```bash
rosrun teleop_twist_keyboard teleop_twist_keyboard.py cmd_vel:=/my_robot/cmd_vel
```

### 4. Build a map with SLAM (Gmapping)

With the simulation running:

```bash
rosrun gmapping slam_gmapping scan:=/my_robot/laser/scan
rviz -d $(rospack find my_robot_description)/rviz/slam.rviz
```

Drive the robot around with the keyboard — the map is built in real time in RViz.

### 5. Check sensor data

```bash
rostopic echo /my_robot/laser/scan     # laser scan
rostopic hz /my_robot/camera1/image_raw
rosrun rqt_image_view rqt_image_view   # select /my_robot/camera1/image_raw
```

## ROS interface

| Topic | Type | Description |
| --- | --- | --- |
| `/my_robot/cmd_vel` | `geometry_msgs/Twist` | velocity commands (input) |
| `/my_robot/odom` | `nav_msgs/Odometry` | wheel odometry |
| `/my_robot/laser/scan` | `sensor_msgs/LaserScan` | 360° laser scan |
| `/my_robot/camera1/image_raw` | `sensor_msgs/Image` | camera image |
| `/my_robot/camera1/camera_info` | `sensor_msgs/CameraInfo` | camera calibration |

## Roadmap

- [ ] Add an IMU sensor to the model
- [ ] Launch files for Gmapping and the navigation stack (`move_base`, AMCL)
- [ ] Launch argument for selecting a world from `world_gazebo/`
- [ ] Dockerfile for a reproducible environment (GUI + networking)
- [ ] Autonomous navigation demo (goal via RViz)

## Acknowledgements

The robot model is based on the
[Generation Robots Gazebo/ROS tutorial](http://www.generationrobots.com/blog/en/2015/02/robotic-simulation-scenarios-with-gazebo-and-ros/),
extended with custom CAD meshes, sensor configuration, and SLAM setup.

## Author

**Hassan Jizzine** — MSc student in Robotics and Mechatronics, BMSTU (Moscow).
Interests: ROS 1 / ROS 2, SLAM, mobile robotics.

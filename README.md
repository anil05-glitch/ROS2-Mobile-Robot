# ROS2 Mobile Robot

A virtual mobile robot using ROS 2 and Gazebo.

## Overview

This project simulates a differential-drive mobile robot with two
driving wheels, a caster wheel and an RGB camera. The robot is
modelled using URDF and Xacro, with movement controlled through
ROS 2 Control.

## Features

- Mobile robot modelling
- Differential-drive control
- RGB camera integration
- Gazebo simulation
- Collision and inertia modelling
- Custom simulation environments
- Robot coordinate transformations (TF)

## Technologies Used

- ROS 2
- Gazebo
- Python
- URDF
- Xacro
- ROS 2 Control
- XML and YAML

## Project Structure

```text
ROS2-Mobile-Robot/
├── robot_controller/
│   ├── config/
│   ├── launch/
│   ├── CMakeLists.txt
│   └── package.xml
├── robot_description/
│   ├── launch/
│   ├── urdf/
│   ├── worlds/
│   ├── CMakeLists.txt
│   └── package.xml
├── robot_vision/
│   ├── resource/
│   ├── robot_vision/
│   ├── test/
│   ├── package.xml
│   ├── setup.cfg
│   └── setup.py
├── commands.txt
└── README.md
```

## Packages

| Package | Description |
|---------|-------------|
| robot_description | Robot model, camera and Gazebo environments |
| robot_controller | Wheel movement and controller configuration |
| robot_vision | Python package structure for robot vision |

## Robot Specifications

## Robot Specifications

| Parameter | Value | Reference |
|-----------|-------|-----------|
| Drive Type | Differential Drive | [ROS 2 Control](https://control.ros.org/humble/doc/ros2_controllers/diff_drive_controller/doc/userdoc.html) |
| Driving Wheels | 2 | [Robot Model](robot_description/urdf/robot_core.xacro) |
| Caster Wheel | 1 | [Robot Model](robot_description/urdf/robot_core.xacro) |
| Wheel Radius | 0.033 m | [Controller Configuration](robot_controller/config/robot_controller.yaml) |
| Wheel Separation | 0.297 m | [Controller Configuration](robot_controller/config/robot_controller.yaml) |
| Camera Resolution | 640 × 480 | [Camera Configuration](robot_description/urdf/camera.xacro) |
| Camera Frame Rate | 20 FPS | [Camera Configuration](robot_description/urdf/camera.xacro) |

## References

- [ROS 2 Documentation](https://docs.ros.org/)
- [Gazebo Documentation](https://gazebosim.org/docs/)
- [Differential Drive Controller](https://control.ros.org/humble/doc/ros2_controllers/diff_drive_controller/doc/userdoc.html)
- [Gazebo Sensor Specification](https://sdformat.org/spec/1.4/sensor/)
## Build and Run

A compatible ROS 2 and Gazebo environment is required.

### Clone the Repository

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone https://github.com/anil05-glitch/ROS2-Mobile-Robot.git
```

### Build the Workspace

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

### Launch Gazebo

```bash
ros2 launch robot_description gazebo.launch.py world_name:=empty
```

### Launch Robot Controllers

Open another terminal.

```bash
cd ~/ros2_ws
source install/setup.bash
ros2 launch robot_controller controller.launch.py
```

### Check ROS 2 Topics

```bash
ros2 topic list
```
## URDF (Unified Robot Description Format)

URDF is an XML-based format used to describe the structure, appearance and physical properties of a robot.

### Key URDF Concepts

- **Links:** Represent robot parts such as wheels, chassis and sensors.
- **Joints:** Connect robot parts and define their movement.
- **Visual:** Defines the shape and appearance of robot parts.
- **Collision:** Defines how robot parts interact with other objects.
- **Inertia:** Defines mass and resistance to rotation.
- **Materials:** Defines colours and textures.

## Transform Frames (TF)

TF manages the position and orientation of different robot parts relative to each other.

### Key TF Concepts

- **Coordinate Frames:** Define the position and orientation of robot parts.
- **Transform Tree:** Connects all coordinate frames in a tree structure.

## URDF and TF Integration

The `robot_state_publisher` node reads the URDF model and joint states to publish the position and orientation of robot parts relative to each other.

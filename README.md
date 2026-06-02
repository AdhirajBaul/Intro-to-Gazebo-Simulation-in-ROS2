# Intro to Gazebo Simulation in ROS2

## Objective

This repository demonstrates the fundamentals of robot simulation using ROS 2 and Gazebo. The project focuses on modeling a differential drive robot, integrating Gazebo plugins, spawning robots into simulation environments, and controlling robot motion through ROS 2 topics.

---

## Concepts Covered

- ROS 2 Package Structure
- URDF Robot Modeling
- Differential Drive Kinematics
- Gazebo Simulation
- Gazebo ROS Plugins
- Robot Spawning
- World Creation using SDF
- Launch Files
- ROS 2 Topics and Messages
- Teleoperation

---

## Repository Structure

```text
src/
└── robot_description/
    ├── launch/
    ├── urdf/
    ├── resource/
    ├── package.xml
    ├── setup.py
    └── setup.cfg
```

### Folder Description

| Folder/File | Purpose |
|------------|----------|
| launch/ | Contains launch files used to start Gazebo and spawn robots |
| urdf/ | Robot model definitions and Gazebo plugin configurations |
| resource/ | ROS 2 package resources |
| package.xml | Package metadata and dependencies |
| setup.py | Python package installation configuration |
| setup.cfg | ROS 2 package configuration |

---

# Gazebo-ROS2 Architecture

```text
ROS2 Node
    ↓
/cmd_vel Topic
    ↓
Gazebo Differential Drive Plugin
    ↓
Wheel Motion
    ↓
Robot Movement
    ↓
Odometry Feedback
    ↓
ROS2 Topics
```

The Gazebo differential drive plugin listens to velocity commands published on `/cmd_vel` and converts them into wheel motion inside the simulator.

---

# Exercises

## Exercise 1 – Explore the Robot Model

### Objective

Understand how a robot is represented using URDF.

### Commands

```bash
cd src/robot_description/urdf

ls
```

### Learning Outcomes

- Robot links
- Robot joints
- Differential drive structure
- Gazebo plugin integration

---

## Exercise 2 – Inspect the Differential Drive Plugin

### Objective

Understand how ROS 2 commands control robot movement.

### Locate

Inside the URDF file:

```xml
<plugin
 filename="libgz-sim-diff-drive-system.so"
 name="gz::sim::systems::DiffDrive">
</plugin>
```

### Learning Outcomes

- Velocity control
- Wheel actuation
- Topic communication

---

## Exercise 3 – Build the Workspace

### Objective

Compile the ROS 2 workspace.

### Commands

```bash
cd ~/ros2_ws

colcon build
```

### Expected Outcome

Workspace builds successfully.

---

## Exercise 4 – Source the Workspace

### Objective

Load workspace packages into the current terminal.

### Commands

```bash
source install/setup.bash
```

### Learning Outcomes

- Environment setup
- Package discovery

---

## Exercise 5 – Launch Gazebo

### Objective

Start the Gazebo simulation environment.

### Commands

```bash
ros2 launch robot_description empty_world.launch.py
```

### Expected Outcome

Gazebo launches with an empty simulation world.

---

## Exercise 6 – Spawn the Robot

### Objective

Insert the robot model into Gazebo.

### Commands

```bash
ros2 launch robot_description spawn.launch.py
```

### Expected Outcome

The differential drive robot appears in Gazebo.

---

## Exercise 7 – Teleoperate the Robot

### Objective

Control the robot using keyboard commands.

### Commands

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

### Expected Outcome

Robot responds to keyboard inputs and moves around the simulation world.

### Learning Outcomes

- Topic publishing
- Real-time robot control
- Differential drive motion

---

## Exercise 8 – Publish Velocity Commands

### Objective

Control the robot directly using ROS 2 topics.

### Commands

```bash
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist
```

### Learning Outcomes

- Topic communication
- Velocity control
- ROS 2 messaging

---

## Exercise 9 – Create a Custom Gazebo World

### Objective

Define a custom simulation environment using SDF.

### Example World Elements

- Ground plane
- Gravity
- Lighting
- Static models
- Obstacles

### Learning Outcomes

- SDF world files
- Environment design
- Simulation setup

---

## Exercise 10 – Add Objects to the World

### Objective

Spawn custom models into Gazebo.

### Examples

- Turtlebot
- Gazebo fuel models
- Obstacles
- Buildings

### Learning Outcomes

- Model spawning
- Environment customization
- Simulation testing

---

# Key Files

- Differential Drive Robot URDF
- Gazebo Differential Drive Plugin
- Launch Files
- World Definition Files (SDF)
- Spawn Scripts

---

# Validation Commands

Build:

```bash
colcon build
```

Source:

```bash
source install/setup.bash
```

Launch Gazebo:

```bash
ros2 launch robot_description empty_world.launch.py
```

Spawn Robot:

```bash
ros2 launch robot_description spawn.launch.py
```

Keyboard Teleoperation:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

---

# Skills Demonstrated

- ROS 2 Development
- Gazebo Simulation
- Robot Modeling using URDF
- Differential Drive Kinematics
- Launch File Creation
- Robot Teleoperation
- Simulation Environment Design
- ROS 2 Topic Communication

---

# Validation Status

- [x] Workspace Curated
- [x] URDF Models Preserved
- [x] Launch Files Preserved
- [x] Gazebo Plugin Configuration Preserved
- [x] Documentation Added
- [ ] ROS 2 Validation
- [ ] Gazebo Validation
- [ ] Video Demonstration
- [ ] Hardware Deployment

---

## Future Improvements

- Add LiDAR sensor integration
- Add camera plugins
- Integrate Nav2
- Implement SLAM
- Add autonomous navigation
- Create complex simulation environments
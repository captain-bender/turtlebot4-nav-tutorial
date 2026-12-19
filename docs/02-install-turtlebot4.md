# 2. Install the TurtleBot 4 simulator

This section installs the TurtleBot 4 simulator and a few small tools, applies a fix for the simulated lidar on some Intel graphics, and makes a folder for your maps.

## Step 2.1: Install the TurtleBot 4 simulator and tools

The simulator package also pulls in the TurtleBot 4 navigation package, and with it SLAM Toolbox and Nav2. The last three packages are small tools the later sections use: keyboard driving, and two ways to look at TF frames.

```bash
sudo apt update
sudo apt install -y ros-humble-turtlebot4-simulator ros-humble-irobot-create-nodes \
  ros-humble-teleop-twist-keyboard ros-humble-rqt-tf-tree ros-humble-tf2-tools
```

**Check:**

```bash
ros2 pkg list | grep -E "^(turtlebot4_ignition_bringup|turtlebot4_navigation|slam_toolbox|nav2_bringup|teleop_twist_keyboard)$"
ls /opt/ros/humble/share/turtlebot4_navigation/maps
```

The first command prints all five package names. The second lists `depot`, `maze` and `warehouse` maps, a `.pgm` and a `.yaml` each. Sections 5 and 6 use the ready-made `depot` map.

## Step 2.2: Fix the simulated lidar on Intel graphics

The TurtleBot 4's base robot (the iRobot Create 3) tells Gazebo to render its sensors with the older OGRE 1 engine. On some Intel graphics, the lidar then returns its minimum range (0.164 m) on every ray. RViz shows a tight red ring around the robot and no walls, and SLAM can't work. Switching sensor rendering to OGRE 2, the engine the Gazebo window already uses, fixes it.

This was needed on a laptop with Intel Raptor Lake graphics and Mesa 23.2. If you're not sure whether you need it, skip it for now and come back if [Step 3.4](03-using-the-simulation.md#step-34-look-at-the-topics) shows the problem.

```bash
X=/opt/ros/humble/share/irobot_create_description/urdf/create3.urdf.xacro
grep -n render_engine $X     # shows <render_engine>ogre</render_engine>
sudo cp $X $X.bak            # keep a backup
sudo sed -i 's|<render_engine>ogre</render_engine>|<render_engine>ogre2</render_engine>|' $X
```

**Check:** `grep -n render_engine $X` now shows `ogre2`. The real test is Step 3.4, where `/scan` must show varied distances.

This edits an installed file, so a `sudo apt upgrade` that updates `ros-humble-irobot-create-description` puts it back to `ogre`. Run this step again after upgrades. To undo it:

```bash
sudo cp $X.bak $X
```

## Step 2.3: Make a folder for your maps

```bash
mkdir -p ~/maps
```

Section 4 saves the maps you build here.

## If something goes wrong

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `Unable to locate package ros-humble-turtlebot4-simulator` | ROS 2 apt repository missing, or not Ubuntu 22.04 | Check Section 1. If ROS 2 was installed from source, add the ROS 2 apt repository as in the [official guide](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html). |
| A package is missing from the `ros2 pkg list` check | Terminal opened before the install | Open a new terminal and run the check again. |
| `grep` finds no `render_engine` line | Different package version | Skip Step 2.2. If the lidar ring appears in Step 3.4, ask for help with the output of `grep -rn render_engine /opt/ros/humble/share/irobot_create_description`. |

---

Previous: [1. Check your setup](01-check-your-setup.md) · [README](../README.md) · Next: [3. Using the simulation](03-using-the-simulation.md)

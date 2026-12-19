# Localisation and navigation with TurtleBot 4 in simulation

A hands-on tutorial that takes a simulated TurtleBot 4 from "drive it around" to "send it anywhere on the map", using ROS 2 Humble, Gazebo Fortress, SLAM Toolbox, AMCL and Nav2.

It is the companion to the localisation and navigation lecture. The lecture shows the robot live as two demos; this repository lets you run the same demos on your own laptop, step by step, and check each step before you move on.

![readme image](./images/readme.png)

## The story

A small wheeled robot stands on its charging dock in a depot: aisles, shelves, walls. It has wheel encoders, an IMU and a 2D lidar. We want to give it a goal ("go to the far end of aisle 3") and have it drive there safely.

That takes four ideas, and each section of this tutorial adds one:

1. **Odometry drifts.** The robot can estimate how far it has moved by counting wheel turns, but small errors add up. On its own, odometry is not enough to know where the robot is.
2. **Build a map (SLAM).** While you drive the robot, SLAM Toolbox lines up each lidar scan with the scans before it, builds an occupancy grid of the depot, and corrects the drift when the robot returns to a place it has seen (loop closure). You save the map to two files.
3. **Find yourself on the map (localisation).** With a saved map, AMCL keeps a cloud of guesses (particles) about where the robot is. Motion spreads the guesses out; each lidar scan scores them against the map; the cloud shrinks around the true pose.
4. **Plan and drive (navigation).** Nav2 plans a path across the map, follows it while avoiding obstacles the lidar sees, and recovers when the robot gets stuck.

Along the way you will see the frame chain that ties it all together, `map → odom → base_link`, and why the `map → odom` link is the correction that localisation publishes.

## Scope

| In scope | Out of scope |
| --- | --- |
| TurtleBot 4 Lite in Gazebo Fortress, in the ready-made depot world | Real robots |
| ROS 2 Humble on Ubuntu 22.04, installed natively | Installing ROS 2 or Gazebo (the tutorial only checks they work) |
| SLAM Toolbox mapping, saving a map | Other SLAM methods (Cartographer, visual SLAM) |
| AMCL localisation on a saved map | Tuning AMCL, SLAM or Nav2 parameters |
| Nav2 goals from RViz and the command line, costmaps, obstacles | Writing your own nodes, behaviour trees or plugins |
| Reading topics, frames and parameters to see what each part does | ROS 2 Jazzy and the newer Gazebo releases, macOS, Windows |

Everything runs with the TurtleBot 4 packages' own default settings, so what you see matches what the lecture shows.

## What you need

- A laptop running **Ubuntu 22.04** natively. A virtual machine works, but Gazebo is slow without direct access to the graphics card.
- **ROS 2 Humble** (Desktop install) and **Gazebo Fortress**, already installed. Section 1 checks both. If either is missing, install it with the official guides: [ROS 2 Humble](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html) and [Gazebo Fortress](https://gazebosim.org/docs/fortress/install_ubuntu/).
- An internet connection for Section 2, which downloads the TurtleBot 4 packages.
- About 2–3 hours to work through all the sections.

## Sections

| # | Section | What you do | What you see at the end |
| --- | --- | --- | --- |
| 1 | [Check your setup](docs/01-check-your-setup.md) | Confirm Ubuntu, the graphics driver, ROS 2 Humble and Gazebo Fortress all work | A talker and listener exchanging messages, and a Gazebo window |
| 2 | [Install the TurtleBot 4 simulator](docs/02-install-turtlebot4.md) | Install the simulator and tools, apply the lidar fix if needed | The TurtleBot 4, SLAM Toolbox and Nav2 packages ready |
| 3 | [Using the simulation](docs/03-using-the-simulation.md) | Launch, undock, drive by keyboard, inspect topics and frames | The robot driving in the depot, with lidar points on the walls |
| 4 | [Mapping with SLAM Toolbox](docs/04-mapping.md) | Build a map while driving, watch loop closure, save the map | A `.pgm` image and `.yaml` file of the depot |
| 5 | [Localisation with AMCL](docs/05-localisation.md) | Load a map, give a first guess, watch the particle cloud converge | The robot's pose locked onto the map |
| 6 | [Navigation with Nav2](docs/06-navigation.md) | Send goals, read the costmaps, add an obstacle | The robot driving to goals and around obstacles |
| — | [Quick reference](docs/07-quick-reference.md) | — | Every command on one page |

Sections 4 to 6 match the lecture's demos: **Demo A** is Section 4, and **Demo B** is Sections 5 and 6.

## How each step works

Every step ends with a **Check**: a command to run and what you should see. Don't move on until the check passes. Each section ends with a table of common problems and fixes.

You will usually have three terminals open:

- **Terminal 1** runs the simulator launch and stays running.
- **Terminal 2** is for one-off commands: undocking, inspecting topics, saving maps.
- **Terminal 3** runs keyboard driving.

## Known issue: lidar on Intel graphics

On some laptops with Intel graphics, the simulated lidar returns its minimum range on every ray, and RViz shows a tight red ring around the robot instead of the walls. [Section 2, Step 2.2](docs/02-install-turtlebot4.md#step-22-fix-the-simulated-lidar-on-intel-graphics) has a one-line fix. Check the lidar again after any `sudo apt upgrade`, because an update can undo it.

## Tested with

| Item | Version |
| --- | --- |
| Operating system | Ubuntu 22.04 LTS |
| ROS 2 | Humble |
| Gazebo | Fortress 6.18.0 |
| Robot | TurtleBot 4 Lite, from the `ros-humble-turtlebot4-simulator` packages |
| Graphics | Intel Raptor Lake integrated graphics, Mesa 23.2 (with the Step 2.2 fix) |

## Sources

- [TurtleBot 4 user manual: simulator](https://turtlebot.github.io/turtlebot4-user-manual/software/turtlebot4_simulator.html)
- [TurtleBot 4 user manual: navigation](https://turtlebot.github.io/turtlebot4-user-manual/tutorials/navigation.html)
- [TurtleBot 4 user manual: generating a map](https://turtlebot.github.io/turtlebot4-user-manual/tutorials/generate_map.html)
- [Nav2 documentation](https://docs.nav2.org/)
- [SLAM Toolbox](https://github.com/SteveMacenski/slam_toolbox)
- [REP 105: coordinate frames for mobile platforms](https://www.ros.org/reps/rep-0105.html)

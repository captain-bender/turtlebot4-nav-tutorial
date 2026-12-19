# 3. Using the simulation

This section launches the TurtleBot 4 Lite in the small depot world, undocks it, drives it by keyboard, and shows the topics and frames that SLAM and Nav2 will use later. No mapping yet.

The tutorial uses the **Lite** model throughout. It has the same lidar as the standard TurtleBot 4 but no camera, which is expensive to simulate on built-in graphics.

## Step 3.1: Launch the simulator

```bash
# Terminal 1
ros2 launch turtlebot4_ignition_bringup turtlebot4_ignition.launch.py world:=depot model:=lite rviz:=true
```

The first launch can take a minute. If the Gazebo window opens paused, press Play (bottom left).

**Check:** Gazebo shows the depot with the robot sitting on its charging dock, and RViz opens.

**Set RViz's Fixed Frame to `odom`.** The TurtleBot 4 RViz setup opens with Fixed Frame set to `map`, but nothing publishes a `map` frame until SLAM or AMCL runs. Until you change it, RViz shows a "Frame [map] does not exist" warning and draws nothing useful. In the Displays panel, under **Global Options**, change **Fixed Frame** from `map` to `odom`. The robot model and red lidar points then appear. In Sections 4 to 6 you leave it on `map`.

If the lidar points form a tight ring hugging the robot instead of outlining the walls, do [Step 2.2](02-install-turtlebot4.md#step-22-fix-the-simulated-lidar-on-intel-graphics), then relaunch.

Leave Terminal 1 running for the rest of this section.

## Step 3.2: Undock the robot

The robot always starts on its dock, and it should leave the dock before you drive it.

```bash
# Terminal 2
ros2 action send_goal /undock irobot_create_msgs/action/Undock "{}"
```

**Check:** the robot backs off the dock and turns away from it. The terminal ends with `Goal finished with status: SUCCEEDED`.

![tb4](/images/section-3.1.png)

## Step 3.3: Drive with the keyboard

```bash
# Terminal 3
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

Click in Terminal 3 so it has the keyboard. Then use `i` (forward), `j` and `l` (turn), `,` (back) and `k` (stop).

To slow down, press `x` until the line it prints shows `speed` about 0.2, then `c` until `turn` is about 0.4. Slow driving gives cleaner maps in Section 4.

**Reversing stops after about 10 cm.** This is not a bug. The Create 3 base has cliff sensors only at the front, so by default it limits how far it reverses; driving forward resets the allowance. Turn on the spot with `j` or `l` instead. To lift the limit in simulation:

```bash
ros2 param set /motion_control safety_override backup_only
```

**Check:** the robot moves in Gazebo and in RViz at the same time, and the lidar points move with it.

## Step 3.4: Look at the topics

Leave the robot still and use Terminal 2.

```bash
ros2 topic list
ros2 topic hz /scan        # Ctrl-C after a few lines
ros2 topic echo /odom --once
```

**Check:** the list includes `/scan` (lidar), `/odom` (wheel odometry), `/cmd_vel` (velocity commands from the keyboard), `/tf` and `/tf_static`. `/scan` arrives at a steady rate. `/odom` prints a position and orientation.

Look at the scan values themselves too:

```bash
ros2 topic echo /scan --once --field ranges | head -c 300
```

The numbers should vary, some short and some long, with `inf` where nothing is in range. If they are all about `0.164`, go back to [Step 2.2](02-install-turtlebot4.md#step-22-fix-the-simulated-lidar-on-intel-graphics).

These are the inputs SLAM and Nav2 need: scans to see, odometry to estimate motion, and TF to link the frames.

## Step 3.5: Look at the frames

```bash
ros2 run rqt_tf_tree rqt_tf_tree
```

**Check:** the tree starts at `odom`, then `base_link`, then the sensor frames such as the lidar. There is no `map` frame yet: SLAM Toolbox adds it in Section 4.

`odom` has a second child, `std_dock_link`. This is the charging dock: a fixed transform placing it 0.157 m in front of where the robot spawned, turned to face it. It sits beside `base_link`, not on the path to the lidar, and you can ignore it for SLAM and navigation. If you only see `std_dock_link` under `odom`, press the refresh button in rqt_tf_tree; it may have drawn the tree before the robot's transforms arrived.

To check one transform directly:

```bash
ros2 run tf2_ros tf2_echo odom base_link
```

It prints the robot's position and orientation according to odometry. The time it shows is simulation time, counted from when Gazebo started.

To save the whole tree as a PDF instead, run `ros2 run tf2_tools view_frames`. It writes `frames_<date>.pdf` in the current folder.

## Step 3.6: Shut down cleanly

Press Ctrl-C in Terminals 3, 2 and then 1. Wait for Terminal 1 to return to the prompt.

**Check:** Gazebo and RViz have closed. If a Gazebo window is left behind, close it with:

```bash
pkill -f "ign gazebo"
```

Always shut down before the next launch. A leftover simulator is the most common cause of a robot that won't spawn or a clock that runs strangely.

## If something goes wrong

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| RViz says "Frame [map] does not exist" and shows nothing | Fixed Frame still `map` | Set Fixed Frame to `odom` (Step 3.1). |
| Lidar points form a tight ring around the robot | Lidar returning its minimum range | [Step 2.2](02-install-turtlebot4.md#step-22-fix-the-simulated-lidar-on-intel-graphics), then relaunch. |
| Robot doesn't move when keys are pressed | Terminal 3 doesn't have the keyboard, or the robot is still docked | Click in Terminal 3. Run Step 3.2 again. |
| `undock` waits forever | Simulation paused or still loading | Press Play in Gazebo and wait for RViz to show the scan. |
| RViz shows the robot but no lidar points | Launch not finished, or simulation paused | Wait 30 seconds, then press Play. |
| Two robots, or the launch hangs | An old Gazebo is still running | Step 3.6, then launch again. |

---

Previous: [2. Install the TurtleBot 4 simulator](02-install-turtlebot4.md) · [README](../README.md) · Next: [4. Mapping with SLAM Toolbox](04-mapping.md)

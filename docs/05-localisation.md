# 5. Localisation with AMCL

This section loads the ready-made depot map, gives AMCL a rough first guess of where the robot is, and watches the particle cloud close in on the true pose. It is the first half of **Demo B** from the lecture, without Nav2.

**Why it matters.** AMCL keeps many guesses (particles) of the robot's pose. It repeats two steps. The **motion model** moves every guess by what odometry reports, with some noise, so the cloud spreads. The **sensor model** compares what the lidar would see from each guess with the real scan, and keeps the guesses that match. AMCL then publishes `map → odom`: the correction that turns drifting odometry into a pose on the map.

## Step 5.1: Launch with localisation on the saved map

```bash
# Terminal 1
ros2 launch turtlebot4_ignition_bringup turtlebot4_ignition.launch.py world:=depot model:=lite \
  localization:=true rviz:=true \
  map:=/opt/ros/humble/share/turtlebot4_navigation/maps/depot.yaml
```

Always give `map:=` explicitly. Without it, the TurtleBot 4 localisation loads the **warehouse** map, which doesn't match the depot world, and AMCL can never lock on.

To use your own map from Section 4, put `~/maps/depot_map.yaml` in place of the path above.

Keep RViz's Fixed Frame on `map`.

**Check:** RViz shows the whole depot map, but no robot or lidar points on it yet. In Terminal 2, `ros2 node list` includes `/amcl` and `/map_server`. AMCL is running but waiting for a first guess, so nothing publishes `map → odom` yet.

## Step 5.2: Undock

```bash
# Terminal 2
ros2 action send_goal /undock irobot_create_msgs/action/Undock "{}"
```

**Check:** `Goal finished with status: SUCCEEDED`. Note in Gazebo where the robot is and which way it faces, relative to the walls and shelves.

## Step 5.3: Give AMCL a first guess

In RViz, click **2D Pose Estimate** on the toolbar. Click on the map where the robot is, hold, and drag in the direction it faces, then release. Use Gazebo as your reference. Place the guess about half a metre off on purpose, so you can watch AMCL correct it in the next step.

**Check:**

- A cloud of small arrows (the particles, one per guess) appears around the point you clicked.
- The robot model and the red lidar points appear. The points sit near the black walls, slightly offset because the guess is off.
- `ros2 run rqt_tf_tree rqt_tf_tree` shows `map → odom → base_link`, with `map → odom` now coming from AMCL.

If the points are rotated against the walls, the arrow pointed the wrong way. Set the pose again.

![localisation](/images/section-5.3.png)

## Step 5.4: Drive and watch the cloud shrink

```bash
# Terminal 3
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

Slow the robot down as in Step 4.3 (`x` and `c`), then drive a few metres and turn a little.

**Check:** the particle cloud gets tighter, and the lidar points slide onto the black walls of the map: motion spreads the guesses out, and the scan scores them.

AMCL only updates after the robot has moved about 25 cm or turned about 11°, so a robot standing still doesn't converge.

## Step 5.5: Look at AMCL's estimate and settings

Stop the robot (`k`) and use Terminal 2.

```bash
ros2 topic echo /amcl_pose --once
ros2 param get /amcl laser_model_type
ros2 param get /amcl max_particles
```

**Check:**

- `/amcl_pose` gives the best position and orientation, plus a `covariance` block. Smaller numbers there mean AMCL is more certain.
- `laser_model_type` is `likelihood_field`: the sensor model, which scores each guess by how well the scan lines up with the walls.
- `max_particles` is `2000`, the upper limit on the number of guesses.

To see the correction AMCL is making, compare two transforms:

```bash
ros2 run tf2_ros tf2_echo map odom        # AMCL's correction for drift
ros2 run tf2_ros tf2_echo map base_link   # the corrected pose on the map
```

`map → odom` is a small offset that changes only when AMCL updates. `map → base_link` is that correction combined with odometry.

## Step 5.6: Try a bad guess (optional)

Set **2D Pose Estimate** somewhere clearly wrong, for example in a different aisle, then drive a few metres.

**Check:** the cloud settles in the wrong place, or the scan never lines up. AMCL corrects small errors but can't recover from a large one with these settings. Set a good pose again to recover.

## Step 5.7: Shut down

Ctrl-C in Terminals 3, 2 and 1, as in Step 3.6.

## If something goes wrong

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| RViz map doesn't look like the depot | `map:=` left out, so the warehouse map loaded | Relaunch with the full `map:=` path from Step 5.1. |
| No robot or scan after setting the pose | AMCL hasn't received the guess yet | Wait a few seconds, then set the pose again. Check `ros2 node list` shows `/amcl`. |
| No particle cloud | Particle display hidden in RViz | Tick **Amcl Particle Swarm** in the Displays panel. |
| Cloud doesn't shrink | Robot hasn't moved far enough | Drive at least 1 m and turn a little. |
| Scan rotated against the walls | Arrow dragged the wrong way | Set **2D Pose Estimate** again, matching Gazebo. |

---

Previous: [4. Mapping with SLAM Toolbox](04-mapping.md) · [README](../README.md) · Next: [6. Navigation with Nav2](06-navigation.md)

# 6. Navigation with Nav2

This section adds Nav2 on top of AMCL. You send goals from RViz and the command line, look at the costmaps, and drop an obstacle in the robot's way. It is the second half of **Demo B** from the lecture.

**Why it matters.** Nav2 turns a goal pose into wheel commands. The **BT Navigator** coordinates everything through a behaviour tree: plan, follow, recover if stuck. The **planner server** finds a path across the whole map. The **controller server** follows it, avoids nearby obstacles and sends velocity commands. The **behaviour server** runs recoveries such as spin, back up and wait. The planner and controller each read a **costmap**: an occupancy grid where every cell also says how risky it is for the robot to be there.

## Step 6.1: Launch with localisation and Nav2

```bash
# Terminal 1
ros2 launch turtlebot4_ignition_bringup turtlebot4_ignition.launch.py world:=depot model:=lite \
  localization:=true nav2:=true rviz:=true \
  map:=/opt/ros/humble/share/turtlebot4_navigation/maps/depot.yaml
```

Keep RViz's Fixed Frame on `map`. Until you set the initial pose, Terminal 1 repeats warnings such as "Timed out waiting for transform from base_link to map". That is normal: Nav2's costmaps are waiting for AMCL.

**Check:** in Terminal 2, `ros2 node list` includes `/bt_navigator`, `/planner_server`, `/controller_server` and `/behavior_server`.

## Step 6.2: Undock and set the initial pose

```bash
# Terminal 2
ros2 action send_goal /undock irobot_create_msgs/action/Undock "{}"
```

Then use **2D Pose Estimate** in RViz as in Step 5.3, this time as close to the true pose as you can.

**Check:** the timeout warnings stop. RViz shows the robot, the lidar points on the walls, a coloured band around every wall (the global costmap), and a small square around the robot (the local costmap).

## Step 6.3: Send a goal from RViz

Click **Nav2 Goal** on the RViz toolbar. Click a free spot in another aisle, hold, drag in the direction the robot should face at the end, and release.

**Check:**

- A path appears from the robot to the goal. This is the global plan from the planner server (NavFn).
- The robot drives along it. A shorter line just ahead of the robot is the local plan from the controller server (DWB).
- The robot stops at the goal and turns to the direction you dragged. The Navigation 2 panel in RViz shows the goal's progress.

![navigation](/images/section-6.4.png)

## Step 6.4: Look at the costmaps

In the Displays panel, untick and re-tick **Global Costmap** (under Global Planner) and **Local Costmap** (under Controller) to see each one on its own.

```bash
ros2 param get /global_costmap/global_costmap robot_radius
ros2 param get /global_costmap/global_costmap inflation_layer.inflation_radius
ros2 param get /local_costmap/local_costmap width
```

**Check:**

- `robot_radius` is `0.175` m and `inflation_radius` is `0.45` m. The coloured band around each wall is that inflation: high cost near the wall, fading with distance.
- The local costmap `width` is `3`: a 3 m by 3 m window that moves with the robot.
- Paths run along the middle of the aisles, where cost is lowest.

## Step 6.5: Drop an obstacle in the way

Send a long goal down an aisle. While the robot is driving, click the **box** shape in Gazebo's top toolbar, then click on the floor in the robot's path, a metre or two ahead of it.

**Check:** the box appears first in the local costmap, with its own inflation band, as soon as the lidar sees it. The robot slows, steers round it, and still reaches the goal. If the box blocks the aisle completely, Nav2 plans a new route round the shelves.

If the robot gets stuck, it may spin, back up or wait. These are the recovery behaviours from the behaviour server.

## Step 6.6: Send a goal from the command line

First find the coordinates of a free spot. In Terminal 2:

```bash
ros2 topic echo /clicked_point
```

In RViz, click **Publish Point** on the toolbar, then click a free spot on the map. Terminal 2 prints its `x` and `y`. Stop it with Ctrl-C, then send the goal with those values in place of `2.0` and `1.0`:

```bash
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
  "{pose: {header: {frame_id: map}, pose: {position: {x: 2.0, y: 1.0}, orientation: {w: 1.0}}}}" --feedback
```

**Check:** the feedback shows `distance_remaining` falling as the robot drives, and the command ends with `Goal finished with status: SUCCEEDED`. This is what the RViz button does behind the scenes, and what your own code would do through the same action.

## Step 6.7: Shut down

Ctrl-C in Terminals 2 and 1, as in Step 3.6.

## If something goes wrong

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| "Timed out waiting for transform" never stops | No initial pose, or AMCL lost | Set **2D Pose Estimate** again (Step 6.2). |
| No costmaps in RViz | AMCL not yet localised, or displays unticked | Set the pose, then tick the costmap displays. |
| Goal rejected, or "Failed to create plan" | Goal inside a wall's inflation band, or outside the map | Pick a goal in the middle of an aisle. |
| Path appears but the robot doesn't move | Robot still docked | Undock (Step 6.2), then resend the goal. |
| Robot spins or backs up repeatedly | Blocked, or AMCL has drifted | Check the scan lines up with the walls. If not, set the pose again. |
| Map doesn't look like the depot | `map:=` left out, so the warehouse map loaded | Relaunch with the full `map:=` path (Step 6.1). |

---

Previous: [5. Localisation with AMCL](05-localisation.md) · [README](../README.md) · Next: [Quick reference](07-quick-reference.md)

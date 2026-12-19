# 4. Mapping with SLAM Toolbox

This section builds a map of the depot with SLAM Toolbox while you drive the robot, then saves it as two files. It matches **Demo A** from the lecture.

**Why it matters.** Odometry drifts: every small error from wheel slip or a bump adds up. SLAM Toolbox keeps a chain of poses, stores the lidar scan taken at each one, and lines each new scan up with the map so far (scan matching). When the robot comes back to a place it has seen before, it adds a link back and adjusts the whole chain (loop closure), removing the drift.

## Step 4.1: Launch the simulator with SLAM

```bash
# Terminal 1
ros2 launch turtlebot4_ignition_bringup turtlebot4_ignition.launch.py world:=depot model:=lite slam:=true rviz:=true
```

This time leave RViz's **Fixed Frame** on `map`. SLAM Toolbox now publishes the `map` frame, so RViz can use it.

**Check:** after a few seconds RViz shows a small patch of map around the robot: white where the lidar sees free space, black on the walls, grey everywhere else. If RViz still says "Frame [map] does not exist", wait 10 seconds. If it persists, see the table at the end of this section.

## Step 4.2: Undock

```bash
# Terminal 2
ros2 action send_goal /undock irobot_create_msgs/action/Undock "{}"
```

**Check:** `Goal finished with status: SUCCEEDED`, as in Step 3.2.

## Step 4.3: Drive slowly to build the map

```bash
# Terminal 3
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

Slow the robot right down before it moves. In Terminal 3, press `x` until the line it prints shows `speed` about 0.2, then press `c` until `turn` is about 0.4. Then drive around the depot, one aisle at a time.

- **Turn very slowly and pause for a second after each turn.** Turns are where scan matching struggles, and fast ones leave doubled walls.
- **Come back past the dock every aisle or two** rather than doing one long lap. Each return to known ground lets SLAM Toolbox close a loop and correct the drift before it grows.
- **Look at walls from more than one side** so each one is drawn completely.

**Check:** the white area grows as you drive. The walls stay as single sharp black lines, not double or blurred ones.

The depot's long aisles and rows of shelves look alike, so a long run can still come out slightly misaligned. That is a real effect of drift and look-alike places, not a mistake in your setup. Sections 5 and 6 use a ready-made map, so they don't depend on this one being perfect.

![mapping](/images/section-4.2.png)

## Step 4.4: Look at what SLAM Toolbox is producing

Stop the robot (`k`) and use Terminal 2.

```bash
ros2 topic echo /map --once --field info
ros2 run rqt_tf_tree rqt_tf_tree
```

**Check:**

- The map info shows `resolution: 0.05` (each cell is 5 cm), a width and height in cells, and an `origin`, the position of the map's bottom-left corner.
- The TF tree now starts at `map`, then `odom`, then `base_link`. SLAM Toolbox publishes `map → odom`, the correction for odometry drift.

## Step 4.5: Watch a loop closure

Drive back to the dock area after exploring an aisle or two. Watch RViz as the robot re-enters ground it has already mapped.

**Check:** if odometry has drifted, the map shifts or "snaps" slightly as SLAM Toolbox recognises the place and corrects the whole chain of poses. In a short, clean drive the correction can be too small to see. In that case, try a longer route with more turns.

## Step 4.6: Save the map

Keep the simulator running and save from Terminal 2:

```bash
ros2 run nav2_map_server map_saver_cli -f ~/maps/depot_map
```

**Check:** the terminal ends with a message that the map was saved, and two files now exist:

```bash
ls ~/maps
cat ~/maps/depot_map.yaml
```

- `depot_map.pgm` is the map as a greyscale image. Open it with `eog ~/maps/depot_map.pgm`.
- `depot_map.yaml` says how to read the image: the image file name, `resolution: 0.05`, the `origin`, and two thresholds (`occupied_thresh`, `free_thresh`) for turning grey levels into occupied, free or unknown.

**Which map Sections 5 and 6 use.** By default they use the ready-made depot map that comes with the TurtleBot 4 packages, `/opt/ros/humble/share/turtlebot4_navigation/maps/depot.yaml`, because a live mapping run isn't guaranteed to come out clean. Your own map works the same way: put `~/maps/depot_map.yaml` in place of that path.

## Step 4.7: Shut down

Ctrl-C in Terminals 3, 2 and 1, as in Step 3.6. The saved map files stay in `~/maps`.

## Exploring with Nav2 goals (optional)

Demo A in the lecture also starts Nav2, so you can explore by clicking goals instead of driving by keyboard:

```bash
ros2 launch turtlebot4_ignition_bringup turtlebot4_ignition.launch.py world:=depot model:=lite slam:=true nav2:=true rviz:=true
```

After undocking, use the **Nav2 Goal** button in RViz and click a point in the grey area near the edge of the map. Nav2 drives there and the map grows. Clicks too far into unknown space may fail, because the planner can't plan through cells it knows nothing about yet.

## If something goes wrong

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| "Frame [map] does not exist" doesn't go away | SLAM Toolbox not running, or no usable scans | Check `ros2 node list` shows `/slam_toolbox`. Check `/scan` as in Step 3.4. |
| Map shows only a ring or a tiny blob | Lidar returning its minimum range | [Step 2.2](02-install-turtlebot4.md#step-22-fix-the-simulated-lidar-on-intel-graphics), then relaunch. |
| Doubled or smeared walls | Driving or turning too fast | Restart from Step 4.1 and use the speeds in Step 4.3. |
| Map degrades later in the run | Drift building up, or the laptop can't keep up | Return to known ground more often. Check Gazebo's real-time factor (bottom right) stays close to 100%. |
| `map_saver_cli` times out | Saved after SLAM was stopped, or `/map` not published | Save while Terminal 1 is still running. |
| `eog: command not found` | Image viewer not installed | `sudo apt install eog`, or open the `.pgm` in any image viewer. |

---

Previous: [3. Using the simulation](03-using-the-simulation.md) · [README](../README.md) · Next: [5. Localisation with AMCL](05-localisation.md)

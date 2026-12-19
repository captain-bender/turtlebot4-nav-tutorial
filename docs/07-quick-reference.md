# Quick reference

Every command in this tutorial on one page. Each section also ends with its own troubleshooting table.

## Launch lines

All run in Terminal 1.

**Drive only** ([Section 3](03-using-the-simulation.md)). Set RViz's Fixed Frame to `odom`.

```bash
ros2 launch turtlebot4_ignition_bringup turtlebot4_ignition.launch.py world:=depot model:=lite rviz:=true
```

**Mapping** ([Section 4](04-mapping.md), Demo A). Add `nav2:=true` to explore with Nav2 goals.

```bash
ros2 launch turtlebot4_ignition_bringup turtlebot4_ignition.launch.py world:=depot model:=lite slam:=true rviz:=true
```

**Localisation** ([Section 5](05-localisation.md)).

```bash
ros2 launch turtlebot4_ignition_bringup turtlebot4_ignition.launch.py world:=depot model:=lite \
  localization:=true rviz:=true \
  map:=/opt/ros/humble/share/turtlebot4_navigation/maps/depot.yaml
```

**Localisation and Nav2** ([Section 6](06-navigation.md), Demo B).

```bash
ros2 launch turtlebot4_ignition_bringup turtlebot4_ignition.launch.py world:=depot model:=lite \
  localization:=true nav2:=true rviz:=true \
  map:=/opt/ros/humble/share/turtlebot4_navigation/maps/depot.yaml
```

## Other commands

| Task | Command |
| --- | --- |
| Undock | `ros2 action send_goal /undock irobot_create_msgs/action/Undock "{}"` |
| Drive by keyboard | `ros2 run teleop_twist_keyboard teleop_twist_keyboard` (slow down: `x` to speed 0.2, `c` to turn 0.4) |
| Check the lidar | `ros2 topic echo /scan --once --field ranges \| head -c 300` |
| Frame tree | `ros2 run rqt_tf_tree rqt_tf_tree` |
| One transform | `ros2 run tf2_ros tf2_echo map base_link` |
| Save a map | `ros2 run nav2_map_server map_saver_cli -f ~/maps/depot_map` |
| AMCL estimate | `ros2 topic echo /amcl_pose --once` |
| Click a point to get coordinates | `ros2 topic echo /clicked_point`, then **Publish Point** in RViz |
| Kill a leftover Gazebo | `pkill -f "ign gazebo"` |

Goal from the command line (replace `x` and `y`):

```bash
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
  "{pose: {header: {frame_id: map}, pose: {position: {x: 2.0, y: 1.0}, orientation: {w: 1.0}}}}" --feedback
```

## Four rules that prevent most problems

1. **Shut down fully before relaunching.** Ctrl-C every terminal and check Gazebo has closed ([Step 3.6](03-using-the-simulation.md#step-36-shut-down-cleanly)).
2. **Match RViz's Fixed Frame to what is running.** `odom` with no SLAM or AMCL; `map` with either.
3. **Always give `map:=` for localisation.** Without it, the warehouse map loads.
4. **Check the lidar after any system upgrade.** A ring of points at 0.164 m means [Step 2.2](02-install-turtlebot4.md#step-22-fix-the-simulated-lidar-on-intel-graphics) has been undone.

---

Previous: [6. Navigation with Nav2](06-navigation.md) · [README](../README.md)

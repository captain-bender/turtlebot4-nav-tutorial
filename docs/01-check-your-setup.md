# 1. Check your setup

This section checks that your laptop, ROS 2 Humble and Gazebo Fortress are ready. It installs nothing. If a check fails, fix it with the official installation guides before you continue:

- [ROS 2 Humble on Ubuntu (deb packages)](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
- [Gazebo Fortress binary installation on Ubuntu](https://gazebosim.org/docs/fortress/install_ubuntu/)

## Step 1.1: Check the laptop

ROS 2 Humble's packages are built for Ubuntu 22.04 only, so confirm the version first. Then check that graphics run on the GPU, which decides how smooth Gazebo will be.

```bash
lsb_release -a
sudo apt update && sudo apt install -y mesa-utils
glxinfo -B | grep -E "OpenGL renderer|OpenGL version"
```

**Check:**

- `Release: 22.04` and `Codename: jammy`.
- The renderer line names your GPU (Intel, AMD or NVIDIA), and the OpenGL version is 3.3 or higher. For example: `OpenGL renderer string: Mesa Intel(R) Graphics (RPL-P)` and `OpenGL version string: 4.6`.

If the renderer says `llvmpipe`, graphics are running in software. Gazebo will work, but slowly.

## Step 1.2: Check ROS 2 Humble

```bash
ls /opt/ros
source /opt/ros/humble/setup.bash
printenv ROS_DISTRO
```

**Check:** `ls /opt/ros` lists `humble`, and `printenv ROS_DISTRO` prints `humble`.

Now check that ROS 2 can send and receive messages. Open two terminals:

```bash
# Terminal 1
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_cpp talker

# Terminal 2
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_py listener
```

**Check:** the talker prints `Publishing: 'Hello World: 1'` and so on, and the listener prints `I heard: [Hello World: 1]`. Stop both with Ctrl-C.

If `ros2 run demo_nodes_cpp talker` says the package is not found, you have the ROS-Base install rather than Desktop. Install the Desktop version (`sudo apt install ros-humble-desktop`), which also brings RViz.

## Step 1.3: Set up every new terminal

Two settings should be in `~/.bashrc` so that every new terminal has them:

1. Loading ROS 2 (`source /opt/ros/humble/setup.bash`).
2. Keeping ROS 2 traffic on your laptop (`export ROS_LOCALHOST_ONLY=1`), so your simulation doesn't mix with other ROS 2 machines on the same Wi-Fi, such as other students' laptops in a lab.

First see what is already there, to avoid adding duplicate lines:

```bash
grep -n "ros\|ROS_" ~/.bashrc
```

Then add whichever of the two lines is missing:

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc   # only if missing
echo "export ROS_LOCALHOST_ONLY=1" >> ~/.bashrc          # only if missing
source ~/.bashrc
```

**Check:** in a new terminal, `printenv ROS_DISTRO` prints `humble` and `printenv ROS_LOCALHOST_ONLY` prints `1`.

If you later need the laptop to talk to other machines, remove the `ROS_LOCALHOST_ONLY` line for that session.

While you are in `~/.bashrc`, check that it doesn't set `LIBGL_ALWAYS_SOFTWARE=1`. That setting is a common fix in virtual machines, but on a laptop with a working GPU it forces slow software rendering and can break the simulated lidar.

```bash
printenv | grep -iE "LIBGL|vblank"
```

**Check:** on a native install this prints nothing.

## Step 1.4: Check Gazebo Fortress

```bash
ign gazebo --version
```

**Check:** the version starts with `6.` (Fortress), for example `Gazebo Sim, version 6.18.0`. Newer Fortress releases print "Gazebo Sim" rather than "Ignition Gazebo"; it is the same program, and the commands still start with `ign`.

Now open a test world:

```bash
ign gazebo shapes.sdf
```

**Check:** a window opens with a box, a sphere and a cylinder. Press Play (bottom left) and check they render cleanly, with no black patches or flicker. Close the window.

## If something goes wrong

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `Release` is not 22.04 | Wrong Ubuntu version | ROS 2 Humble packages need Ubuntu 22.04. |
| `ls /opt/ros` shows `jazzy` or nothing | ROS 2 Humble not installed | Install it with the [official guide](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html). |
| `ros2: command not found` | ROS 2 not loaded in this terminal | `source /opt/ros/humble/setup.bash`, or redo Step 1.3. |
| Talker runs but the listener hears nothing | The two terminals have different settings | Open fresh terminals so both read `~/.bashrc`. |
| `ign: command not found` | Gazebo Fortress not installed | Install it with the [official guide](https://gazebosim.org/docs/fortress/install_ubuntu/). |
| `ign gazebo --version` shows 7 or 8 | A newer Gazebo, not Fortress | This tutorial needs Fortress, the version paired with Humble. |
| Gazebo window black, flickering or very slow | Graphics driver, or software rendering | Check Step 1.1 shows your GPU. In a virtual machine, `export LIBGL_ALWAYS_SOFTWARE=1` before launching can help. |

---

[README](../README.md) · Next: [2. Install the TurtleBot 4 simulator](02-install-turtlebot4.md)

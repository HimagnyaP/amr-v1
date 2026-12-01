# AMR Simulation — Build and Execution Commands

This document describes how to build, launch, and operate the Dockerized ROS 2 AMR simulation and SLAM environment.

## 1. Prerequisites

- Docker Desktop with the WSL2 backend (recommended on Windows).
- X11 server for GUI forwarding.
- ROS 2 workspace included in this repository.

For Windows, VcXsrv or Xming can be used as the X11 server. For Linux or native WSL2, use the available display environment.

## 2. Build the Docker Image

Run from the repository root:

```bash
docker build -t ros2_sim_sandbox:latest .
```

## 3. Configure X11 Forwarding

On Linux or WSL2:

```bash
xhost +local:root
```

On Windows, launch XLaunch with:
- Multiple windows
- Display number `0`
- Start no client
- Disable access control

## 4. Start the Container

Run from the repository root:

```bash
docker run -it -d \
  --name ros2_sim_sandbox \
  --net=host \
  --ipc=host \
  -e DISPLAY=$DISPLAY \
  -e QT_X11_NO_MITSHM=1 \
  -v /tmp/.X11-unix:/tmp/.X11-unix:rw \
  -v "$(pwd)":/workspace/ros2_ws \
  ros2_sim_sandbox:latest
```

The repository is bind-mounted to `/workspace/ros2_ws`, allowing host-side changes to be reflected inside the container.

## 5. Enter the Container and Build the Workspace

Open a container terminal:

```bash
docker exec -it ros2_sim_sandbox bash
```

Build the ROS 2 workspace:

```bash
cd /workspace/ros2_ws
colcon build --symlink-install
source /workspace/ros2_ws/install/setup.bash
```

Source the workspace setup file in each new container terminal before running ROS 2 commands.

## 6. Launch the Simulation

Use separate terminals for the following processes.

**Terminal 1 — Gazebo simulation and robot state publisher**

```bash
source /workspace/ros2_ws/install/setup.bash
export QT_X11_NO_MITSHM=1
ros2 launch amr_description sim.launch.py
```

**Terminal 2 — RTAB-Map SLAM**

```bash
source /workspace/ros2_ws/install/setup.bash
ros2 launch amr_description rtabmap.launch.py
```

**Terminal 3 — Keyboard teleoperation**

```bash
source /workspace/ros2_ws/install/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

## 7. Teleoperate the Robot

Use the keyboard teleoperation interface:

| Key | Action |
|---|---|
| `i` | Move forward |
| `j` | Turn left |
| `l` | Turn right |
| `k` | Stop |

Drive the robot through the simulated environment while observing the mapping process in RViz.

## 8. Save Mapping Outputs

Create a directory for generated maps:

```bash
mkdir -p /workspace/ros2_ws/maps
```

Save the 2D occupancy grid:

```bash
ros2 run nav2_map_server map_saver_cli \
  -f /workspace/ros2_ws/maps/cafe_map
```

Back up the RTAB-Map database:

```bash
cp ~/.ros/rtabmap.db \
  /workspace/ros2_ws/maps/cafe_rtabmap.db
```

The resulting files are:

- `cafe_map.yaml` — occupancy-grid metadata.
- `cafe_map.pgm` — occupancy-grid image.
- `cafe_rtabmap.db` — RTAB-Map database backup.

## 9. Execution Workflow

1. Build the Docker image.
2. Configure host display forwarding.
3. Start the container.
4. Build and source the ROS 2 workspace.
5. Launch Gazebo.
6. Start RTAB-Map.
7. Start keyboard teleoperation.
8. Explore the simulated environment.
9. Save the occupancy grid and RTAB-Map database.

## 10. Troubleshooting

**GUI applications do not open**
- Check that the host X11 server is running.
- Verify the `DISPLAY` environment variable.
- Check X11 access permissions.

**ROS 2 packages are not found**
- Rebuild the workspace using `colcon build --symlink-install`.
- Source `install/setup.bash` in the active terminal.

**Container is already running**
- Reuse it with `docker exec -it ros2_sim_sandbox bash`.
- Avoid creating another container with the same name.

**Mapping outputs are missing**
- Verify that RTAB-Map is running.
- Check that the database exists at `~/.ros/rtabmap.db`.
- Ensure the robot has explored enough of the environment before saving the map.

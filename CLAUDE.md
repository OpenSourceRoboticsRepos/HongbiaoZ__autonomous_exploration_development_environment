# CLAUDE.md

## What this is

CMU Autonomous Exploration Development Environment (noetic branch), the code of
"Autonomous Exploration Development Environment and the Planning Algorithms" (Cao, Zhu, Yang, ... Zhang, ICRA 2022).
It is the mid-layer of a ground-vehicle navigation stack: Gazebo environment models (campus, indoor, garage,
tunnel, forest; downloaded separately), a kinematic vehicle simulator with a simulated Velodyne, terrain
traversability analysis, a motion-primitive local planner (collision avoidance + waypoint following), and
visualization/metrics tools (explored volume, traveling distance, planner runtime). High-level planners
(TARE for exploration, FAR for route planning) are separate companion repositories that publish `/way_point`.

## Build (native)

Ubuntu 20.04 + ROS Noetic (desktop-full), then `catkin_make` at the repo root (src/ is a catkin workspace),
`./src/vehicle_simulator/mesh/download_environments.sh` (Google Drive, ~460 MB zip), and
`roslaunch vehicle_simulator system_garage.launch` (starts Gazebo, RViz, all modules).

## Architecture (src/)

- `vehicle_simulator`: Gazebo worlds + `vehicleSimulator` (integrates `/cmd_vel`, fits the vehicle to the terrain cloud,
  publishes `/state_estimation`, `/registered_scan`); `launch/system_<env>.launch` is the top-level launch.
- `velodyne_simulator`: Gazebo VLP-16 plugin (CPU ray sensor by default).
- `terrain_analysis`, `terrain_analysis_ext`: local / extended terrain maps (`/terrain_map`, `/terrain_map_ext`).
- `local_planner`: `localPlanner` (pre-computed motion primitives, picks collision-free paths toward `/way_point`)
  and `pathFollower` (`/cmd_vel`).
- `sensor_scan_generation`, `loam_interface`: sensor-frame scan / interface to a real state estimator.
- `visualization_tools`: `visualizationTools` computes explored volume (0.5 m voxels of the overall map seen by the
  lidar), traveling distance, time; writes `vehicle_simulator/log/metrics_*.txt`; `realTimePlot.py` plots them.
- `waypoint_example`: sends a fixed list of waypoints (garage) + navigation boundary.
- `waypoint_rviz_plugin`, `joystick_drivers`: RViz waypoint tool, PS3/PS4 joystick.

## Docker (replication)

- `Dockerfile` (osrf/ros:noetic-desktop-full): copies `src/`, downloads the environment models (garage, indoor by
  default; `--build-arg ENVS=...`), clones TARE planner (melodic-noetic, pinned) and builds everything with `catkin_make -j3`.
- `docker/system_headless.launch`: copy of `system_<env>.launch` without joystick, RViz, camera model and realTimePlot;
  gzserver only; metrics written to `/tmp/demo`.
- `docker/run_demo.sh` (entrypoint): roscore on 11300+ROS_DOMAIN_ID, Gazebo on 11345+ROS_DOMAIN_ID, starts the stack,
  then `MODE=tare` (TARE explores `WORLD` until `exploration_finish`) or `MODE=waypoint` (garage waypoints);
  prints `[demo] RESULT: PASS|PARTIAL|FAIL`.
- `docker/metrics.py`: listens to `/explored_volume`, `/traveling_distance`, `/time_duration`, `/runtime`, TARE's
  finish flag; prints progress and a FINAL line; writes `/tmp/demo/curve.csv`.

```
docker build --network=host --progress=plain -t osrr/hongbiaoz__autonomous_exploration_development_environment:demo .
docker run --rm --name osrr_aede -e ROS_DOMAIN_ID=246 osrr/hongbiaoz__autonomous_exploration_development_environment:demo
docker run --rm --name osrr_aede -e ROS_DOMAIN_ID=246 -e WORLD=indoor osrr/hongbiaoz__autonomous_exploration_development_environment:demo
docker run --rm --name osrr_aede -e ROS_DOMAIN_ID=246 -e MODE=waypoint osrr/hongbiaoz__autonomous_exploration_development_environment:demo
```

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/hongbiaoz__autonomous_exploration_development_environment:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/hongbiaoz__autonomous_exploration_development_environment:demo osrr/hongbiaoz__autonomous_exploration_development_environment:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).

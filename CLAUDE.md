# CLAUDE.md

Guidance for working in this repository.

## What it is

AvoidBench (ICRA 2023): benchmark for vision-based obstacle avoidance of multi-rotors. Unity (forest or
warehouse) renders stereo images and checks collisions, Gazebo/RotorS simulates the quadrotor, CUDA
semi-global matching gives the depth image, and `avoidmetrics` computes environment metrics
(traversability, relative gap size) and flight metrics.

## Layout (catkin workspace, ROS Noetic)

- `src/avoidbench/avoidlib`: Unity bridge over ZeroMQ (ports 10255/10256), SGM on CUDA, Python module `avoidbridge`.
- `src/avoidbench/avoidmetrics`: `Metrics`, `Environment` (Open3D KD-tree, traversability), A*, Python module `avoidmetrics`.
- `src/avoidbench/avoid_manage`: state machine of the benchmark (`avoid_manage.cpp`), task files `params/task_{indoor,outdoor}.yaml`.
- `src/avoidbench/unity_scene`: place for the Unity player (GitHub release v0.0.3).
- `src/ThirdP`: RotorS, RPG quadrotor control, MPC and helpers. `src/agilicious`: dynamics library.

`AVOIDBENCH_PATH` must point to `src/avoidbench`. Results are appended to `avoidmetrics/data/metrics_out.txt`:
d_min, d_travelled, traversability, RGS, path excess, goal velocity, processing time, collisions, energy,
relative end distance (0 = goal reached).

## Docker (replication)

    docker build --build-arg JOBS=3 -t osrr/tudelft__avoidbench:demo .
    docker run --rm --gpus all -e NVIDIA_DRIVER_CAPABILITIES=all --shm-size=1g -v "$PWD/out:/out" osrr/tudelft__avoidbench:demo
    docker run ... osrr/tudelft__avoidbench:demo agile 10 4 128      # maps, trials, seed

- `docker/demo/run_demo.sh`: entry point; Xvfb + VirtualGL (EGL), modes `env` and `agile`.
- `docker/demo/env_metrics.py`: 30 indoor + 30 outdoor maps, Fig. 5(c). `paper_fig5c.json` holds the points read from the figure.
- `docker/demo/run_agile.py`, `agile.launch`, `agile_result.py`: flights of the authors' Agile-Autonomy version, Fig. 5(a)/6.
- `docker/demo/make_config.py`: derives a task file from the repository's one.

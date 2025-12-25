# ROS 2 Nav2 Troubleshooting Kit (Humble)

A practical, reproducible troubleshooting kit for ROS 2 Navigation2 (Nav2).
This repo documents common failure modes (TF, QoS, AMCL/initial pose, RViz config)
and provides a diagnostic checklist + scripts to quickly isolate root causes.

## Who this is for
- Anyone running Nav2 and stuck on “map shows but robot/scan doesn’t”
- Students building indoor mobile robot navigation stacks
- People who want a fast “what to check first” playbook

## Requirements
- Ubuntu 22.04
- ROS 2 Humble
- Nav2 installed (`ros-humble-navigation2`, `ros-humble-nav2-bringup`)

Optional (recommended for reproducible sim):
- Turtlebot3 sim packages

## Quickstart (diagnostic scripts)
```bash
# from repo root
chmod +x scripts/*.sh

# sanity checks (topics, frames, time)
./scripts/ros_sanity.sh
./scripts/tf_checks.sh
./scripts/qos_checks.sh

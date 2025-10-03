# Robotics & AI for Construction/Manufacturing — Starter Monorepo

Opinionated, production-minded starter repo that stitches together **ROS 2 (Humble)** for robotics,
**PyTorch** for AI perception, a **task/trajectory planner**, **Gazebo/Ignition** simulation,
**Digital Twin hooks (OPC UA/MES stubs)**, and **FastAPI** microservices for orchestration.

> Created: 2025-09-29

## Highlights
- ROS 2 packages: `perception_pkg` (Py), `planning_pkg` (Py), `control_pkg` (C++), `factory_msgs` (interfaces)
- ML: dataset schema, augmentation, training loop, export to ONNX + quantization stub
- Planning: task graph → motion goals with constraints; trajectory optimization (placeholder)
- Control: C++ joint-space PID with safety monitors; command mux
- Simulation: URDF, simple cell with gantry + arm, Gazebo world, basic sensors
- Orchestration: FastAPI service for Jobs/Workcells/Robots; event bus (Redis) shim
- Digital Twin: OPC UA client stub + MES webhook facade
- CI/CD: GitHub Actions (lint, build, tests, container)
- Docker/Dev: Devcontainer + Compose for repeatable builds

## Quick start (Docker Dev)
```bash
# 1) Build dev image (ROS2 + deps)
docker compose -f docker/docker-compose.dev.yml up --build -d

# 2) Open a shell in the dev container
docker exec -it airobot-dev bash

# 3) Build ROS2 workspace
cd /workspaces/ros2_ws && colcon build --symlink-install
source install/setup.bash

# 4) Run demo pipeline: simulation + perception + planning + control
# (in separate terminals inside the container)
ros2 launch simulation bringup.launch.py
ros2 run perception_pkg detector_node
ros2 run planning_pkg task_planner_node
ros2 run control_pkg joint_controller_node
```

## Local (no Docker)
- Install ROS 2 Humble and colcon.
- `pip install -r ml/requirements.txt && pip install -r services/requirements.txt`
- Build ROS2: `cd ros2_ws && colcon build && source install/setup.bash`

## Repo layout
```
.
├── README.md
├── LICENSE
├── docker/
│   ├── Dockerfile.dev
│   ├── docker-compose.dev.yml
│   └── ros_entrypoint.sh
├── .devcontainer/devcontainer.json
├── .github/workflows/ci.yml
├── ros2_ws/
│   ├── src/factory_msgs/...
│   ├── src/perception_pkg/...
│   ├── src/planning_pkg/...
│   └── src/control_pkg/...
├── simulation/ (URDF, Gazebo world, launch)
├── ml/ (training, datasets, models)
├── services/ (FastAPI orchestration, digital twin stubs)
└── tests/
```

## License
MIT — see [LICENSE](LICENSE).

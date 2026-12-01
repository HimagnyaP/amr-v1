# AMR Simulation — Technical Implementation

## 1. Project Overview

This project provides a Dockerized ROS 2 simulation environment for an Autonomous Mobile Robot (AMR). It is designed to support simulation, robot control, visualisation, and SLAM experimentation in a reproducible environment.

The system uses Gazebo for robot simulation and RTAB-Map for simultaneous localisation and mapping (SLAM). ROS 2 provides the communication layer between the simulation, robot interfaces, and mapping components.

## 2. System Architecture

The implementation consists of the following components:

| Component | Responsibility |
|---|---|
| Gazebo | Simulates the robot and its environment |
| Differential-drive model | Provides simulated mobile robot movement |
| Depth camera | Supplies visual depth information |
| Odometry | Provides robot motion estimates |
| ROS 2 | Handles communication between system components |
| RTAB-Map | Performs visual SLAM and mapping |
| RViz | Visualises mapping and robot data |
| Docker | Provides a reproducible runtime environment |

Refer to [`architecture.md`](architecture.md) for the system workflow.

## 3. Simulation Environment

The AMR is simulated in Gazebo using a differential-drive configuration.

The simulation environment supports:
- Robot movement through differential-drive control.
- Simulated depth-camera sensing.
- Odometry-based motion estimation.
- Interaction with the robot through keyboard teleoperation.

Gazebo acts as the simulated environment in which robot behaviour and sensor-driven mapping can be tested without requiring physical hardware.

## 4. SLAM Implementation

RTAB-Map is used as the SLAM framework.

The mapping workflow involves:
1. Starting the Gazebo simulation.
2. Initialising the robot and its available sensor interfaces.
3. Providing the required sensor and motion data to the ROS 2 environment.
4. Running RTAB-Map to process incoming data and estimate the robot's trajectory.
5. Visualising the mapping output through RViz.
6. Saving the generated mapping data for later use.

The project supports two mapping outputs:

- **RTAB-Map database:** Stores mapping and trajectory-related data.
- **2D occupancy grid:** Provides a map representation that can be exported for further use.

Actual topic names, frame IDs, and RTAB-Map configuration parameters should be documented alongside the corresponding launch configuration.

## 5. Robot Control

Keyboard teleoperation is used to control the simulated AMR.

This allows the operator to:
- Move the robot through the simulated environment.
- Observe the effect of movement on sensor data.
- Generate different trajectories for mapping experiments.
- Test the simulation and SLAM workflow interactively.

## 6. Containerised Deployment

Docker is used to package the development and execution environment.

The containerised workflow helps maintain consistency across machines and reduces dependency-related setup issues.

The project setup includes:
- Building the Docker image.
- Running the container with the required display access.
- Accessing the ROS 2 workspace.
- Building the workspace.
- Launching the simulation and mapping components.

Refer to the main [`README.md`](../README.md) for the exact build and execution commands.

## 7. Mapping Data and Outputs

The implementation supports saving mapping results for later inspection.

Expected outputs include:
- RTAB-Map database files.
- Exported 2D occupancy-grid maps.
- RViz visualisation of the mapping process.

These outputs can be used to inspect mapping performance and support future navigation experiments.

## 8. Engineering Objectives

The project focuses on:

- Developing a reproducible ROS 2 simulation environment.
- Integrating simulated robot sensing with SLAM.
- Understanding the relationship between odometry, sensor data, and mapping.
- Testing robot movement and mapping workflows.
- Establishing a foundation for future autonomous navigation development.

## 9. Future Development

Potential extensions include:

- Integrating Nav2 for autonomous navigation.
- Evaluating localisation and mapping performance.
- Implementing waypoint-based navigation.
- Testing obstacle avoidance.
- Exploring path-planning algorithms.
- Evaluating system performance under different simulated environments.

These are planned extensions and should not be interpreted as currently implemented features.

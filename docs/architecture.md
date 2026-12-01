# AMR System Architecture

This document describes the data flow and major components of the AMR simulation and SLAM environment.

## Architecture Diagram

```mermaid
flowchart TD
    A["Gazebo AMR Simulation"] --> B["Robot Sensors and Odometry"]
    B --> C["ROS 2 Topics and TF"]
    C --> D["RTAB-Map SLAM"]
    D --> E["RViz Map Visualisation"]
    D --> F["RTAB-Map Database"]
    D --> G["2D Occupancy Grid Export"]
    H["Keyboard Teleoperation"] --> A

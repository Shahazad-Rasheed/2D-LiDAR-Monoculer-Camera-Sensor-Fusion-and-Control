# 2D LiDAR–Monocular Camera Sensor Fusion and Control

## Overview

Development of a sensor-fusion and control pipeline for a compact autonomous robot car using MATLAB/Simulink and ROS 2.

The system combines 2D LiDAR-based geometric perception with YOLOv8-based camera detections to support cone-based navigation. Fused sensor information is used for track-boundary estimation, local centreline generation and velocity command calculation.

## System Pipeline

1. **LiDAR Processing:** Scan conversion, preprocessing, clustering and geometric filtering.
2. **Object Detection:** YOLOv8-based detection and classification of blue and yellow cones.
3. **Sensor Fusion:** Camera calibration, LiDAR-to-camera transformation, image projection and detection association.
4. **Path Generation:** Track-boundary estimation and local centreline calculation.
5. **Control:** Generation of bounded linear and angular velocity commands.
6. **Integration:** MATLAB/Simulink implementation and ROS 2 communication.

## Technologies

- MATLAB
- Simulink
- ROS 2
- Simulink Coder
- C++ (generated code)
- YOLOv8
- Linux
- RViz2

## Experimental Evaluation

The pipeline was evaluated using recorded ROS 2 bag data from two indoor track configurations:

- Zigzag track
- L-shaped track

Evaluation focused on sensor synchronisation, cone detection and fusion outputs, trajectory generation, velocity commands and RViz2 visualisation.

## Results

- Generated classified fused-cone outputs combining LiDAR position and camera class information.
- Maintained LiDAR–camera synchronisation within the selected 0.15-second tolerance in the evaluated recordings.
- Generated continuous and bounded linear and angular velocity commands.
- Demonstrated the perception-to-control pipeline across both track configurations.

*Evaluation was primarily functional and qualitative. External ground truth was not available for quantitative detection or trajectory-accuracy assessment.*

## Repository Contents

- `architecture/` – System architecture and Simulink diagrams.
- `results/` – Sensor-fusion and experimental visualisations.
- `evaluation/` – Timing and control analysis.
- `demonstrations/` – Robot demonstrations and track configurations.

## Scope

This repository presents selected diagrams, visualisations and experimental results. Original source code and complete Simulink models are not included.

## Results Demonstrations

![Experiment 1](demonstrations/results_l.gif)
![Experiment 2](demonstrations/results_z.gif)
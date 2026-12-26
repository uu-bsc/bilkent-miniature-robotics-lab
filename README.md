# Bilkent Miniature Robotics Lab

Soft modular robots for swarm exploration, along with 3D-printed spring sensors and actuators.

| | |
|---|---|
| **Role** | Undergraduate Research Assistant, Department of Mechanical Engineering, Bilkent University |
| **Dates** | September 2025 – present |
| **Tools** | SolidWorks, MATLAB, 3D printing (TPU/PLA), MG90S servos |
| **Lab** | [minirobots.bilkent.edu.tr](https://minirobots.bilkent.edu.tr) |

## Soft modular robots

My main work in the lab is a miniature exploration robot, which I redesigned to be soft and modular. It is designed to work in a swarm.

- **Hybrid body:** a flexible TPU shell over a rigid PLA skeleton
- **Magnetic docking:** robots attach to each other to clear obstacles, then detach
- **Shared sensor port:** accepts an infrared time-of-flight sensor, a thermal camera or a vision camera without hardware changes
- **Goal:** many robots that explore and map an area together through collaborative SLAM

This work is in progress. More details are in [miniature-soft-robot-swarm](https://github.com/uu-bsc/miniature-soft-robot-swarm).

## Other lab work

### Flexible sensors and series elastic actuator

I investigate 3D-printed spiral springs as sensors, using SolidWorks to model helical geometries with variable pitch. I designed a custom actuator that uses these springs in a series elastic configuration, where the spring is both the passive elastic element and a combined position and force sensor.

### Ball-balancing table

The table is a hardware benchmark for the actuator. It balances a ball without cameras or external sensors.

- 3-DOF parallel manipulator, designed and 3D printed
- Three vertical rack-and-pinion mechanisms driven by MG90S mini servos
- Kinematic equations of motion derived for the full mechanism
- Closed-loop control and inverse kinematics implemented in MATLAB, in collaboration with teaching assistants

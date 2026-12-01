# PUMA 560: Velocity, Jacobian, Singularity, and Statics Analysis

![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Reference](https://img.shields.io/badge/Reference-Modern%20Robotics-green)

## Overview
This repository contains the final project for the **Principles of Robotics** course, based on *Modern Robotics: Mechanics, Planning, and Control* (Kevin M. Lynch & Frank C. Park). 

The project focuses on modeling, analyzing, and simulating the classical 6-DOF **PUMA 560** industrial manipulator using the Product of Exponentials (PoE) formulation, covering:
- Forward and Inverse Kinematics (Chapters 3 & 4)
- Space and Body Jacobian extraction (Chapter 5)
- Singularity identification and 3D Manipulability Ellipsoid visualization (Chapter 5)
- Static force/torque analysis ($\tau = J^T \mathcal{F}$) under external wrenches (Chapter 5)

---

## Project Structure
```text
puma560-modern-robotics/
├── src/
│   ├── robot_params.py         # PUMA 560 link dimensions, M matrix, and screw axes
│   ├── kinematics.py           # Forward (PoE) and Inverse Kinematics
│   ├── jacobian_singularity.py # Space/Body Jacobian and singularity analysis
│   ├── manipulability.py       # Yoshikawa index and 3D manipulability ellipsoid
│   ├── statics.py              # Joint torque computation for external wrenches
│   └── simulation.py           # Graphical simulation (PyBullet)
├── docs/                       # Final PDF report, flowcharts, and reference papers
├── presentation/               # Class presentation slides
├── results/                    # Output plots and 3-minute demo video
├── main.py                     # Main execution script
└── requirements.txt            # Python dependencies

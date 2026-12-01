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
TRIPLE_BACKTICKtext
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
TRIPLE_BACKTICK

---

## Installation & Usage
1. Clone the repository:
   ```bash
   git clone https://github.com/zedparsa/puma560-modern-robotics.git
   cd puma560-modern-robotics
   ```
2. Install the required packages:
   ```
   pip install -r requirements.txt
   ```
3. Run the main script:
   ```
   python main.py
   ```
---

## Team & Task Distribution
| Module | Responsibility | Assignee | Status |
| :--- | :--- | :--- | :---: |
| **1. Implementation & Simulation** | Core Python modules & PyBullet simulation | `@zedparsa` | 🚧 |
| **2. IK & Statics Theory** | Inverse kinematics & static torque analysis | `@zedparsa` | 🚧 |
| **3. Forward Kinematics** | PUMA 560 geometry, $M$ matrix, & PoE screw axes | [Member 2] | ⏳ |
| **4. Jacobian & Singularities** | Jacobian derivation, singularities, & ellipsoid theory | [Member 3] | ⏳ |
| **5. Paper & Presentation** | Paper review (Yoshikawa, 1985) & presentation slides | [Member 4] | ⏳ |
| **6. Report & Demo Video** | Final PDF report, flowcharts, & 3-min demo video | [Member 5] | ⏳ |

---

## References
1. K. M. Lynch and F. C. Park, *Modern Robotics: Mechanics, Planning, and Control*, Cambridge University Press, 2017.
2. T. Yoshikawa, "Manipulability of Robotic Mechanisms," *The International Journal of Robotics Research*, vol. 4, no. 2, pp. 3–9, 1985.
3. P. I. Corke and B. Armstrong-Hélouvry, "A Search for Consensus Among Model Parameters Reported for the PUMA 560 Robot," *IEEE ICRA*, 1994.
4. F. Beck et al., "Singularity Avoidance with Application to Online Trajectory Optimization for Serial Manipulators," *IFAC World Congress*, 2023.
5. G. Chiriatti et al., "Manipulability Optimization of a Rehabilitative Collaborative Robotic System," *Machines*, vol. 10, no. 6, 2022.

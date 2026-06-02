#  Autonomous Navigation with Online Replanning and Recovery Behaviors for Wheeled-Legged Robots using Behavior Trees

## **Overview**

Autonomous navigation in cluttered and unstructured environments remains a major challenge for mobile and legged robots. Traditional navigation systems often rely on offline planning, where a complete route is generated before execution begins. However, such methods struggle when new obstacles, perception errors, or environmental changes occur during movement. This paper presents an online navigation framework that enables wheeled-legged robots to continuously update their navigation plans while moving and autonomously recover from failures without human intervention.

## Problem Statement

Robots operating in real-world environments frequently encounter unexpected obstacles, partially observed terrain, and dynamic changes that cannot be predicted during initial planning. Offline planning approaches become unreliable in these situations because they do not incorporate newly perceived information. Furthermore, hybrid wheeled-legged robots require planning systems that can effectively combine driving and stepping actions to traverse challenging terrain. The paper addresses these challenges by introducing a reactive navigation framework capable of online replanning and autonomous recovery.

## Proposed Solution

The authors propose a hierarchical online planning framework specifically designed for the CENTAURO wheeled-legged robot. The framework combines a two-level planning architecture, terrain mapping, plan evaluation, and recovery behaviors under the control of a Behavior Tree (BT).

The system continuously processes sensor data to update its understanding of the environment and adapts navigation decisions accordingly. Instead of relying on a fixed route, the robot continuously refines its path based on newly acquired information, allowing it to safely navigate through cluttered and irregular terrains.

## System Architecture

The navigation framework consists of several interconnected components:

### Traversability Mapping

The robot generates elevation and traversability maps using data from a 3D LiDAR sensor and an RGB-D camera. The LiDAR provides a large-scale global map, while the RGB-D camera supplies a high-resolution local map around the robot. By combining both sources, the system obtains an accurate representation of the environment and identifies safe and unsafe regions for navigation.

### Global Planner

The global planner generates a high-level route from the robot's current position to the target location. Depending on the complexity of the environment, the framework can use either a search-based planner (ARA*) or a sampling-based planner (RRT). The global planner provides guidance for navigation but does not directly control robot motion.

### Local Planner

The local planner operates continuously while the robot is moving. It uses higher-resolution terrain information to generate detailed motion commands and adapts the robot's path whenever environmental changes are detected. This online planning capability allows the robot to react to newly discovered obstacles and maintain safe navigation.

### Plan Evaluator

A safety module continuously checks whether any wheel is positioned in a non-traversable region. If an unsafe condition is detected, the robot halts execution and searches for safer wheel placements before continuing navigation. This mechanism improves robustness and reduces collision risks.

### Role of Behavior Trees

Behavior Trees serve as the decision-making backbone of the framework. They coordinate communication between planners, mapping modules, and recovery systems while ensuring reactive behavior.

The Behavior Tree manages navigation execution, monitors robot status, detects failures, and triggers appropriate recovery actions. Compared to traditional finite-state machines, Behavior Trees provide better modularity, flexibility, and scalability, making them suitable for complex robotic systems operating in dynamic environments.

### Recovery Mechanisms

A major contribution of this work is the implementation of autonomous recovery behaviors that allow the robot to continue operating even when failures occur.

When a wheel enters an unsafe area, the robot automatically searches for a valid contact point and adjusts its support polygon. If the local planner fails to find a valid path, the system generates a new global plan using updated environmental information. When the robot becomes stuck due to collisions or mapping errors, it reverses its previous action and attempts alternative routes. The framework also monitors balance during stepping actions and repositions the robot when stability constraints are violated. These recovery strategies significantly improve reliability and reduce the need for human assistance.

### Experimental Evaluation

The proposed framework was evaluated extensively in both simulation and real-world experiments.

Simulation tests were performed across multiple randomly generated cluttered environments containing obstacles of varying sizes and arrangements. The robot successfully navigated through most scenarios while continuously updating plans and recovering from failures. Additional experiments demonstrated the system's ability to adapt when new obstacles suddenly appeared in its path.

Real-world experiments were conducted using the CENTAURO robot in environments containing elevated platforms, bricks, and constrained navigation spaces. The robot successfully crossed obstacles, reshaped its support polygon when necessary, and safely executed stepping maneuvers while maintaining stability. The recovery behaviors proved effective in handling navigation failures and preventing major collisions.

### Key Contributions

This research makes several important contributions to autonomous robotic navigation:

* Development of a hierarchical two-level online planning framework for wheeled-legged robots.
* Integration of Behavior Trees for reactive navigation management.
* Implementation of autonomous recovery mechanisms for handling failures.
* Combination of global and local terrain mapping for improved environmental awareness.
* Successful validation in both simulation and real-world environments using the CENTAURO robot.

### Conclusion

The paper demonstrates that combining online replanning, Behavior Tree-based decision making, and autonomous recovery behaviors significantly improves the autonomy, safety, and reliability of wheeled-legged robots. The framework enables robots to react to environmental changes, recover from execution failures, and navigate challenging terrains with minimal human intervention. These capabilities make the approach highly relevant for applications such as inspection, maintenance, disaster response, and search-and-rescue operations. Future work will focus on incorporating obstacle manipulation, handling dynamic obstacles, and extending validation to outdoor environments.

## Source Information

**Paper Title:** Autonomous Navigation with Online Replanning and Recovery Behaviors for Wheeled-Legged Robots using Behavior Trees

**Authors:** Alessio De Luca, Luca Muratore, and Nikos G. Tsagarakis

**Published In:** IEEE Robotics and Automation Letters (RA-L)

**Publication Year:** 2023

**Research Areas:** Autonomous Navigation, Motion Planning, Wheeled-Legged Robotics, Behavior Trees, Online Replanning, Field Robotics

**Robot Platform Used:** CENTAURO Wheeled-Legged Robot

### Citation

De Luca, A., Muratore, L., & Tsagarakis, N. G. (2023). *Autonomous Navigation with Online Replanning and Recovery Behaviors for Wheeled-Legged Robots using Behavior Trees*. IEEE Robotics and Automation Letters. https://doi.org/10.1109/LRA.2023.3313052

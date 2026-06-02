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
#  Autonomous Navigation with Online Replanning and Recovery Behaviors for Wheeled-Legged Robots using Behavior Trees

## **Overview**

Autonomous navigation in cluttered and unstructured environments remains a major challenge for mobile and legged robots. Traditional navigation systems often rely on offline planning, where a complete route is generated before execution begins. However, such methods struggle when new obstacles, perception errors, or environmental changes occur during movement. This paper presents an online navigation framework that enables wheeled-legged robots to continuously update their navigation plans while moving and autonomously recover from failures without human intervention.

## Problem Statement

Robots operating in real-world environments frequently encounter unexpected obstacles, partially observed terrain, and dynamic changes that cannot be predicted during initial planning. Offline planning approaches become unreliable in these situations because they do not incorporate newly perceived information. Furthermore, hybrid wheeled-legged robots require planning systems that can effectively combine driving and stepping actions to traverse challenging terrain. The paper addresses these challenges by introducing a reactive navigation framework capable of online replanning and autonomous recovery.
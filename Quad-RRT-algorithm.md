1.Introduction
========

Quad-RRT (Quad Rapidly-exploring Random Tree) is an advanced path planning algorithm used in robotics to find a collision-free path between a start point and a goal point in large and complex environments.

It is an extension of the traditional Rapidly-exploring Random Tree (RRT) and Bidirectional RRT (B-RRT) algorithms. Instead of using one or two trees, Quad-RRT builds **four trees simultaneously** to explore the search space more efficiently.

The algorithm is specifically designed to work with **GPU-based parallel processing**, allowing it to compute paths much faster, especially in large-scale maps with many obstacles.

Due to its ability to explore multiple regions at once and leverage parallel computation, Quad-RRT is well-suited for real-time applications such as autonomous navigation, drones, and robotics in dynamic environments.

2.Problem Statement
================

In robotics, path planning involves finding a valid path from a start point (q₀)
to a goal point (q_goal) while avoiding obstacles.

Challenges include:

- Large-scale environments
- Dense obstacle regions
- Need for real-time computation

The objective is to compute a path that is fast, safe, and feasible for the robot to follow.

3.Background
==========

RRT (Rapidly-exploring Random Tree)
-----------------------------------

RRT is a sampling-based algorithm that builds a tree from the start point by randomly
exploring the space.

Bidirectional RRT (B-RRT)
-------------------------

B-RRT improves RRT by growing two trees:
one from the start and one from the goal, attempting to connect them.

Limitations
-----------

- Slow in large environments
- Inefficient in obstacle-dense regions
- Limited exploration capability

4.Quad-RRT Overview
=================

Quad-RRT extends the idea of Bidirectional RRT by introducing four trees instead of two.

Key ideas:

- Divide the map into four regions
- Grow four trees simultaneously
- Use GPU parallelism for faster execution

This improves exploration and increases the probability of quickly finding a valid path.

5.Pseudocode
==========

::

    Initialize four trees (TA, TB, TC, TD)

    while path not found:
        for each tree:
            sample random point
            find nearest node
            extend tree toward sample

        check connections between trees
        if connected:
            return path

# 6.Quad-RRT Main Algorithm
procedure QUAD-RRT
    Initialize trees:
        T_A, T_D from q0
        T_B, T_C from q_goal

    while not reached:
        Grow all 4 trees in parallel
        
        if match(T_A, T_B) return success
        if match(T_A, T_C) return success
        if match(T_D, T_B) return success
        if match(T_D, T_C) return success

    return failure

# 7.Comparison b/w RRT,B-RRT and Quad-RRT
## Algorithm Comparison

| Feature            | RRT  | B-RRT   | Quad-RRT      |
|--------------------|------|---------|---------------|
| Trees Used         | 1    | 2       | 4             |
| Speed              | Slow | Medium  | Fast          |
| Parallelism        | NO   | Limited |  GPU-based  |
| Scalability        | Poor | Moderate| Excellent     |
| Best for Large Maps| NO   | NO      |     YES        |

# 8.Working Visualization

## Steps:
* Divide map into 4 regions
* Grow 4 trees simultaneously
* Try connecting trees
* Stop when path found

# 9.Connecting Quad-RRT with SLAM Grid
## pipeline becomes:
Sensors → SLAM → Occupancy Grid → Quad-RRT → Path → Robot Movement


**What each part does:**
* SLAM → builds the map (unknown, free, occupied)
* Quad-RRT → finds path on that map
* Robot → follows the path

# 10.Final Architecture
            ┌────────────┐
            │   Sensors   │
            └─────┬──────┘
                  ↓
            ┌────────────┐
            │    SLAM     │
            │ Occupancy   │
            │    Grid     │
            └─────┬──────┘
                  ↓
        ┌────────────────────┐
        │  Preprocessing      │
        │ (Unknown → Obstacle)│
        └─────┬──────────────┘
              ↓
        ┌────────────────────┐
        │    Quad-RRT         │
        │ (4 Parallel Trees)  │
        └─────┬──────────────┘
              ↓
        ┌────────────────────┐
        │    Path Output      │
        └─────┬──────────────┘
              ↓
        ┌────────────────────┐
        │ Robot Controller    │
        └────────────────────┘

10.Advantages and Disadvantages
===========================

Advantages
----------

- Fast convergence
- Efficient exploration
- Uses parallel processing
- Suitable for large environments

Disadvantages
-------------

- Requires GPU hardware
- More complex implementation
- Higher energy consumption

# 11.References
### Quad-RRT: A real-time GPU-based global path planner in large-scale real environments
* [Research Papaer](https://www.sciencedirect.com/science/article/pii/S0957417418300411)
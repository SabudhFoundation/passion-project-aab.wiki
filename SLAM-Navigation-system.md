# What Is SLAM?

**SLAM (simultaneous localization and mapping) is a method used for autonomous vehicles that lets you build a map and localize your vehicle in that map at the same time. SLAM algorithms allow the vehicle to map out unknown environments. Engineers use the map information to carry out tasks such as path planning and obstacle avoidance.**

# SLAM Examples and Importance
Consider a home robot vacuum. Without SLAM, it will just move randomly within a room and may not be able to clean the entire floor surface. In addition, this approach uses excessive power, so the battery will run out more quickly. On the other hand, robots with a SLAM algorithm can use information such as the number of wheel revolutions and data from cameras and other imaging sensors to determine the amount of movement needed. This is called localization. The robot can also simultaneously use the camera and other sensors to create a map of the obstacles in its surroundings and avoid cleaning the same area twice. This is called mapping.

# How SLAM Works
Broadly speaking, there are two types of technology components used to achieve SLAM. 
* The first type is sensor signal processing, including the front-end processing, which is largely dependent on the sensors used.
* The second type is pose-graph optimization, including the back-end processing, which is sensor-agnostic.


# Types of SLAM Methods
* **Visual SLAM**
* **Lidar SLAM**
* **Multi-sensor SLAM**

# Visual SLAM
**As the name suggests, visual SLAM (or vSLAM) uses images acquired from cameras and other image sensors**
Visual SLAM = using cameras to:

* Localize → “Where am I?”
* Map → “What does the environment look like?”

Instead of lasers, it uses images (video frames).

## Types of Cameras Used

Different camera setups give different capabilities:

* Monocular (1 camera) → cheap but no direct depth
* Stereo (2 cameras) → like human eyes → can estimate depth
* RGB-D cameras → give color + depth directly
* Fisheye / spherical → wide field of view


## Two Main Types of vSLAM Algorithms
### Sparse Methods

Use only important points (features)

How it works:
* Detect keypoints (corners, edges)
* Match them across frames
* Track movement
### Example Algorithms:
PTAM,
ORB

###  Dense Methods
Use entire image (all pixels)

How it works:
* Compare brightness/intensity of all pixels
* Build detailed depth map
### Example Algorithms:
DTAM,
LSD-SLAM,
DSO,
SVO

### Sparse vs Dense SLAM (Quick Comparison)

| Feature       | Sparse SLAM | Dense SLAM |
|--------------|------------|------------|
| Data used    | Key points | All pixels |
| Speed        | Fast       | Slow       |
| Map detail   | Low        | High       |
| Computation  | Low        | High       |

## Lidar SLAM
Light detection and ranging (lidar) is a method that primarily uses a laser sensor (or distance sensor).

Compared to cameras, ToF, and other sensors, lasers are significantly more precise and are used for applications with high-speed moving vehicles such as self-driving cars and drones. The output values from laser sensors are generally 2D (x, y) or 3D (x, y, z) point cloud data. The laser sensor point cloud provides high-precision distance measurements and works effectively for map construction with SLAM algorithms

### How LiDAR Works
* LiDAR emits laser pulses
* Measures time taken to return
* Converts it into distance

This is based on the principle of Time of Flight

**Movement is estimated by aligning two point cloud called Registration**

### Key Registration Algorithms
**1. ICP (Iterative Closest Point)**



* Matches closest points between two scans
* Iteratively refines alignment

Idea:

“Move one cloud until it best fits the other”

**2. NDT (Normal Distributions Transform)**



* Represents space as probability distributions
* Matches clouds more smoothly

Better for:

Noisy data
Faster convergence

**Map Representation**

After building the map, it’s stored as:

1. Grid Map
* Environment divided into cells
* Each cell = occupied/free
2. Voxel Map
* 3D version of grid
* Small cubes in space

### Challenges in LiDAR SLAM

Even though LiDAR is accurate, it has issues:

* Noise in data
* Dynamic objects (cars, people)
* Drift over time
* No global reference

### Sensor Fusion 

To improve accuracy, LiDAR is combined with:

* Wheel Odometry → movement from wheels
* GNSS → global position
* IMU → orientation + acceleration

**This is called sensor fusion**


## Multi-Sensor SLAM

Multi-sensor SLAM is a type of SLAM algorithm that utilizes a variety of sensors—including cameras, IMUs (Inertial Measurement Units), GPS, lidar, radar, and others—to enhance the precision and robustness of SLAM algorithms. By using the complementary strengths of different sensors and mitigating their individual limitations, multi-sensor SLAM can achieve superior performance.

**Core Idea: Sensor Fusion**

This concept is called:

Sensor Fusion

**It means:**

* Merge data from different sensors
* Get a more reliable estimate

### How Multi-Sensor SLAM Works
* Each sensor gives data
* Convert data into a common format (pose, constraints)
* Combine all data
* Optimize to get best estimate

### Factor Graph

This is the core framework used in modern SLAM.


**Intuition of Factor Graph**

Think of it like a network:

* Nodes (variables) → robot poses (position/orientation)
* Edges (factors) → constraints from sensors
Example:
* IMU → says “you moved forward”
* Camera → says “you see same object”
* GPS → says “you are here globally”

Factor graph combines all these into one consistent solution
## Single Sensor vs Multi-Sensor

| Feature     | Single Sensor | Multi-Sensor |
|------------|--------------|--------------|
| Accuracy   | Lower        | Higher       |
| Robustness | Low          | High         |
| Cost       | Low          | High         |
| Complexity | Simple       | Complex      |

# Final Comparison
## Visual SLAM vs LiDAR SLAM vs Multi-Sensor SLAM

| Feature | Visual SLAM | LiDAR SLAM | Multi-Sensor SLAM |
|--------|-------------|------------|-------------------|
| Sensors Used | Cameras (Monocular, Stereo, RGB-D) | LiDAR (2D/3D laser scanners) | Combination (Camera + LiDAR + IMU + GPS, etc.) |
| Data Type | Images (RGB, intensity) | Point clouds (x, y, z) | Mixed (images + point clouds + motion data) |
| Depth Estimation | Difficult (especially monocular) | Direct and accurate | Highly accurate (fusion-based) |
| Accuracy | Moderate | High | Very High |
| Robustness | Sensitive to lighting & motion blur | Works in all lighting but struggles with reflective surfaces | Highly robust (handles multiple failure cases) |
| Computation | Moderate to High | High | Very High |
| Cost | Low (cheap cameras) | High (expensive LiDAR sensors) | Very High |
| Map Type | Sparse/Dense visual maps | 2D/3D point cloud maps | Hybrid maps (visual + geometric) |
| Speed | Fast (sparse), slower (dense) | Moderate | Slower (due to fusion) |
| Environment Suitability | Good in textured environments | Works well in most environments | Works in almost all environments |
| Failure Cases | Low light, textureless areas | Glass, water, reflective surfaces | Few (compensated by other sensors) |
| Algorithms | ORB-SLAM, PTAM, DSO, LSD-SLAM | ICP, NDT, LOAM, FGR | Factor Graph, Visual-Inertial SLAM |
| Sensor Fusion | Not used (single sensor) | Limited | Core concept |
| Applications | AR/VR, mobile robots | Autonomous driving, drones | Self-driving cars, advanced robotics |
| Complexity | Medium | High | Very High |
| Power Consumption | Low | Medium to High | High |


# References
###  What Is SLAM (Simultaneous Localization and Mapping)?
**[Mathswork](https://www.mathworks.com/discovery/slam.html)**
### The Simultaneous Localization and Mapping (SLAM)-An Overview
**[Research Gate](https://www.researchgate.net/publication/359698805_The_Simultaneous_Localization_and_Mapping_SLAM-An_Overview)**

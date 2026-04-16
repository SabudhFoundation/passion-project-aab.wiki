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
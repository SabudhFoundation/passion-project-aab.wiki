<h2>1.Introduction and Overview</h2>

<p>
<strong>ROS 2 (Robot Operating System 2)</strong> is the next-generation robotics middleware 
designed to build reliable, scalable, and production-ready robotic systems. It improves upon 
ROS 1 by introducing a more robust and flexible architecture suited for real-world applications.
</p>

<p>
Key aspects of ROS 2 include:
</p>

<ul>
    <li>
        <strong>Decentralized Architecture:</strong> Unlike ROS 1, ROS 2 removes the need for a central master, 
        allowing nodes to communicate directly using DDS(Data Distribution Service).
    </li>
    <li>
        <strong>Real-Time Capability:</strong> Supports real-time execution, making it suitable for time-critical 
        applications like autonomous vehicles and robotics control systems.
    </li>
    <li>
        <strong>Improved Security:</strong> Provides built-in features such as authentication, encryption, 
        and access control for secure communication.
    </li>
    <li>
        <strong>Scalability:</strong> Designed to handle multi-robot and distributed systems efficiently.
    </li>
    <li>
        <strong>Cross-Platform Support:</strong> Works on Linux, Windows, and embedded systems, including microcontrollers.
    </li>
</ul>

<p>
Overall, ROS 2 serves as a modern robotics framework that enables developers to build advanced 
systems that are not only functional but also reliable and ready for real-world deployment.
</p>


<h2>2.Comparative Analysis</h2>

<p>
Before diving deeper into ROS 2, it's helpful to understand how it differs from ROS 1. 
ROS 2 was not just an upgrade—it was built to fix several limitations of ROS 1, especially 
for real-world and large-scale robotic systems.
</p>

<table border="1" cellpadding="10" cellspacing="0">
    <thead>
        <tr>
            <th>Aspect</th>
            <th>ROS 1</th>
            <th>ROS 2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Architecture</strong></td>
            <td>Relies on a central ROS Master (single point of failure)</td>
            <td>Fully decentralized with no central master</td>
        </tr>
        <tr>
            <td><strong>Communication</strong></td>
            <td>Uses TCPROS/UDPROS for messaging</td>
            <td>Uses DDS for faster and more reliable communication</td>
        </tr>
        <tr>
            <td><strong>Scalability</strong></td>
            <td>Works well for single robots, struggles with multiple robots</td>
            <td>Designed for multi-robot and distributed systems</td>
        </tr>
        <tr>
            <td><strong>Real-Time Support</strong></td>
            <td>No proper real-time capabilities</td>
            <td>Supports real-time systems with QoS and RTOS</td>
        </tr>
        <tr>
            <td><strong>Security</strong></td>
            <td>Almost no built-in security</td>
            <td>Includes encryption, authentication, and access control</td>
        </tr>
        <tr>
            <td><strong>Reliability</strong></td>
            <td>If the master node fails, the whole system can crash</td>
            <td>No single failure point; system keeps running even if one node fails</td>
        </tr>
        <tr>
            <td><strong>Performance</strong></td>
            <td>Good for research but not ideal for heavy or critical applications</td>
            <td>Better performance with multi-threading and optimized communication</td>
        </tr>
        <tr>
            <td><strong>Embedded Support</strong></td>
            <td>Limited support for small devices</td>
            <td>Works well with embedded systems (micro-ROS)</td>
        </tr>
        <tr>
            <td><strong>Ease of Use</strong></td>
            <td>Easier to learn and widely documented</td>
            <td>More complex due to DDS and new concepts</td>
        </tr>
    </tbody>
</table>

<p>
In short, ROS 1 is great for learning and research, while ROS 2 is built for real-world 
applications where reliability, scalability, and performance actually matter.
</p>

<h2>3.DDS in ROS 2</h2>

<p>
One of the most important changes in ROS 2 is the use of 
<strong>Data Distribution Service (DDS)</strong> as its communication middleware.
DDS replaces the centralized communication model used in ROS 1 and enables 
direct communication between nodes.
</p>

<p>
Key points about DDS:
</p>

<ul>
    <li>
        <strong>Decentralized Communication:</strong> There is no central master node. 
        Nodes can discover and communicate with each other directly.
    </li>
    <li>
        <strong>Quality of Service (QoS):</strong> Developers can control how data is 
        delivered (reliable, best-effort, low-latency, etc.), depending on the application.
    </li>
    <li>
        <strong>Real-Time Support:</strong> DDS is designed for real-time systems, making 
        it suitable for applications where timing is critical.
    </li>
    <li>
        <strong>Scalability:</strong> Works efficiently in systems with multiple robots 
        or distributed components.
    </li>
    <li>
        <strong>Fault Tolerance:</strong> Since there is no central node, failure of one 
        component does not stop the entire system.
    </li>
</ul>

<p>
In simple terms, DDS is what makes ROS 2 more reliable, flexible, and suitable 
for real-world applications compared to ROS 1.
</p>

<p>
While DDS provides powerful features like QoS and real-time communication, 
it also introduces additional overhead due to data serialization and middleware processing.
</p>

<h2>4.ROS 2 Navigation Pipeline</h2>

<p>
Autonomous navigation in ROS 2 is achieved by combining multiple subsystems such as mapping, 
localization, path planning, and control. Instead of treating these as separate problems, ROS 2 
integrates them into a unified pipeline where each component contributes to the robot’s ability 
to move intelligently in an environment.
</p>

<p>
At a high level, the navigation process follows a continuous flow: sensor data is used to build 
or understand a map, the robot estimates its position, a path is planned to the goal, and control 
commands are generated to move the robot safely. This pipeline allows robots to operate in both 
known and unknown environments with minimal human intervention.
</p>

<pre>
Sensors → SLAM → Localization → Planning → Control → Robot Motion
</pre>

<p>
The process begins with sensor inputs such as LIDAR and odometry. These inputs are essential for 
perception, allowing the robot to detect obstacles and track its movement. During the mapping phase, 
packages like <em>slam_toolbox</em> are used to create an occupancy grid map of the environment. This 
map acts as a reference for all future navigation tasks.
</p>

<p>
Once a map is available, the robot needs to determine its position within it. This is handled by 
localization algorithms such as AMCL (Adaptive Monte Carlo Localization), which uses a particle 
filter to estimate the robot’s pose. Instead of relying on a single estimate, AMCL maintains a set 
of possible positions (particles) and gradually converges to the most accurate one based on sensor data.
</p>

<p>
After localization, the navigation system uses the Nav2 stack to plan and execute movement. The 
planner generates a path from the current position to the goal, while the controller ensures that 
the robot follows this path smoothly while avoiding obstacles. Nav2 also uses behavior trees to 
handle decision-making, including recovery actions if the robot gets stuck or deviates from the path.
</p>

<p>
One of the key strengths of this system is its modular design. Instead of running everything at once, 
the pipeline is divided into different operating modes:
</p>

<ul>
    <li><strong>Mapping Mode:</strong> Used to generate a map of the environment using SLAM.</li>
    <li><strong>Localization Mode:</strong> Uses a pre-built map to estimate the robot’s position.</li>
    <li><strong>Navigation Mode:</strong> Activates the full pipeline for autonomous movement.</li>
</ul>

<p>
In practical applications, robots often need to navigate through multiple goals rather than a single 
destination. This is achieved through waypoint-based navigation, where a sequence of target positions 
is provided to the robot. A custom node can automate this process by sending goals one after another, 
allowing the robot to perform tasks such as deliveries, patrol routes, or pick-and-place operations 
without manual input.
</p>

<p>
Another important aspect of this system is its portability. Since each component is modular and loosely 
coupled, the same navigation pipeline can be reused across different robot platforms with only minor 
changes. This makes ROS 2 particularly useful for research, prototyping, and real-world deployment.
</p>

<p>
Overall, the ROS 2 navigation pipeline provides a structured and flexible approach to building 
autonomous systems. By combining SLAM, localization, and the Nav2 stack, it enables robots to operate 
reliably in complex environments while maintaining scalability and reusability.
</p>

<h2>5.Obstacle Avoidance and Planning in ROS 2</h2>

<p>
Planning and obstacle avoidance are central to autonomous navigation in ROS 2. Once a robot 
knows its position and has a map of the environment, it must decide how to move from its 
current location to a target goal while avoiding obstacles. This is handled by the Nav2 stack, 
which separates planning into global and local components.
</p>

<p>
The global planner is responsible for generating a complete path from the robot’s current 
position to the goal. It uses the global costmap, which represents the environment at a 
larger scale, including static obstacles such as walls. Algorithms like A* or Dijkstra are 
commonly used here to compute an optimal path.
</p>

<p>
However, real-world environments are rarely static. This is where the local planner becomes 
important. The local planner continuously adjusts the robot’s movement based on real-time 
sensor data, allowing it to avoid dynamic obstacles such as people or moving objects. 
Instead of strictly following the global path, it makes small corrections to ensure safe 
navigation.
</p>

<p>
In ROS 2, both planners work together. The global planner provides a general direction, 
while the local planner ensures that the robot can safely follow that path in a changing 
environment. This combination allows the system to balance efficiency and safety.
</p>

<p>
Different algorithms can be used for local planning, depending on the application:
</p>

<ul>
    <li>
        <strong>DWA (Dynamic Window Approach):</strong> Evaluates possible velocities and 
        selects the safest trajectory in real time. It is fast and widely used.
    </li>
    <li>
        <strong>TEB (Timed Elastic Band):</strong> Optimizes the trajectory over time to 
        produce smoother paths, especially useful in cluttered environments.
    </li>
    <li>
        <strong>MPPI:</strong> A more advanced method that uses predictive sampling for 
        better performance in complex or dynamic scenarios.
    </li>
</ul>

<p>
Another important concept in ROS 2 navigation is the use of costmaps. These are grid-based 
representations of the environment where each cell has a cost associated with it. Obstacles 
have high cost, while free space has low cost. Both global and local planners rely on these 
costmaps to make decisions about safe paths.
</p>

<p>
The Nav2 stack also uses behavior trees to manage the overall navigation process. This 
includes handling situations where the robot gets stuck or cannot reach a goal. Recovery 
behaviors such as re-planning or rotating in place help improve robustness in real-world 
conditions.
</p>

<p>
In practice, planning and obstacle avoidance involve several trade-offs. Faster algorithms 
may respond quickly but produce less optimal paths, while more complex methods can generate 
better trajectories at the cost of higher computation. Choosing the right approach depends 
on the specific application, such as indoor robots, autonomous vehicles, or delivery systems.
</p>

<p>
Overall, ROS 2 provides a flexible and modular framework for planning and obstacle avoidance. 
By combining global planning, local control, and real-time sensor feedback, it enables robots 
to navigate safely and efficiently in both static and dynamic environments.
</p>


<h2>6.Performance Considerations in ROS 2</h2>

<p>
While ROS 2 introduces significant improvements in scalability, reliability, and real-time 
capabilities, its performance depends on several factors. Understanding these aspects is 
important when building efficient robotic systems.
</p>

<ul>
    <li>
        <strong>DDS Overhead:</strong> ROS 2 relies on DDS for communication, which requires 
        data to be converted between ROS 2 and DDS layers. This additional processing can 
        introduce latency, especially in high-frequency systems.
    </li>
    <li>
        <strong>Impact of Data Size:</strong> Performance varies with message size. Smaller 
        messages generally have predictable latency, while larger messages may cause delays 
        due to packet fragmentation and increased processing.
    </li>
    <li>
        <strong>Quality of Service (QoS):</strong> QoS settings such as reliability, durability, 
        and history directly affect performance. Higher reliability improves data delivery but 
        may increase latency and resource usage.
    </li>
    <li>
        <strong>DDS Implementation:</strong> Different DDS vendors (such as Fast DDS, OpenSplice, 
        and Connext) can show different performance characteristics in terms of latency, throughput, 
        and resource consumption.
    </li>
    <li>
        <strong>System Resources:</strong> ROS 2 may consume more CPU, memory, and threads compared 
        to ROS 1 due to its middleware abstraction and advanced features.
    </li>
    <li>
        <strong>Network Conditions:</strong> In distributed systems, performance is influenced by 
        network bandwidth and latency, especially when handling large data streams such as images 
        or point clouds.
    </li>
</ul>

<p>
In summary, ROS 2 offers improved capabilities but introduces trade-offs between performance, 
reliability, and flexibility. Proper configuration of DDS and QoS settings is essential to 
achieve optimal system performance.
</p>


<h2>7.Challenges of ROS 2</h2>

<p>
While ROS 2 brings many improvements over ROS 1, it also introduces some challenges 
that developers should be aware of:
</p>

<ul>
    <li>
        <strong>Steeper Learning Curve:</strong> Concepts like DDS, QoS, and node lifecycle 
        management can be difficult for beginners to understand initially.
    </li>
    <li>
        <strong>Higher Complexity:</strong> Compared to ROS 1, setup and configuration 
        can feel more complicated, especially for small projects.
    </li>
    <li>
        <strong>Performance Overhead:</strong> DDS and security layers can increase 
        computational load, which may affect performance on low-power devices.
    </li>
    <li>
        <strong>Migration Issues:</strong> ROS 1 code is not directly compatible, 
        so existing projects often require significant changes.
    </li>
    <li>
        <strong>Debugging Difficulty:</strong> Tools and debugging workflows are still 
        evolving and can be harder to use compared to ROS 1.
    </li>
    <li>
       <strong>Data Conversion Overhead:</strong> ROS 2 requires message conversion 
       between ROS and DDS layers, which increases latency and processing time.
    </li>
    <li>
       <strong>Large Data Handling:</strong> Performance may degrade for large messages 
       due to packet fragmentation and DDS processing overhead.
    </li>
</ul>

<p>
Despite these challenges, ROS 2 is actively evolving and is considered the future 
of robotics middleware.
</p>

<h2>8.References</h2>

<p>
The content in this wiki is based on the following research papers:
</p>

<ul>
    <li>
        <strong>The Evolution of Robot Operating Systems: A Review of ROS 2</strong><br>
        <a href="https://www.researchgate.net/publication/392620565_The_Evolution_of_Robot_Operating_Systems_A_Review_of_ROS_2" target="_blank">
            View on ResearchGate
        </a>
    </li>
<br>
    <li>
        <strong>Exploring the Performance of ROS2</strong><br>
        Published in: ACM EMSOFT 2016<br>
        <a href="https://dl.acm.org/doi/10.1145/2968478.2968502" target="_blank">
            Link to research paper
        </a>
    </li>
    <br>
    <li>
        <strong>Implementing an Autonomous Navigation Stack in ROS2: Simulation on the Bumperbot Platform</strong><br>
        Published in: IFAC PapersOnLine (2025)<br>
        <a href="https://www.sciencedirect.com/science/article/pii/S2405896325030836" target="_blank">
            Link to research paper
        </a>
    </li>
</ul>

<p>
These references cover both the theoretical foundations and practical implementation aspects 
of ROS 2, including architecture, performance, and real-world navigation systems.
</p>
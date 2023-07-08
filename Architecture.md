This section outlines Spotters' conceptual structure, the relationships between each component and the flow of execution. It is not mandatory information for [installing](Installation) or [executing](Execution) the project. This is not a technical overview; it only covers Spotters' architecture at a high level, and only briefly mentions certain implementation details. Plans for future developments are also outlined where appropriate.

- [**System Overview**](#system-overview)
 - [**Sensor Relay**](#sensor-relay)
 - [**Compute Server**](#compute-server)
   - [**User Control**](#user-control)
   - [**Conductor Module**](#conductor-module)
   - [**Navigator**](#navigator)
 - [**Geography**](#geography)
 - [**Cartographer**](#cartographer)
 - [**Movement**](#movement)
 - [**Safety and Robot Control**](#safety-and-robot-control)

## **System Overview**

Spotters is composed of distributed components, where computation is spread across three key nodes: the sensor relay, a primary server and Spot's internal computers. The diagram below outlines the relationships between these key elements and thus the structure of the system at large.

<p align="center">
<img width="1300" alt="System_Overview" src="https://github.com/kinda-raffy/spotters/assets/81792786/5e5e9ab5-ea07-426a-9c63-d6028ee92c16">
</p>

> Note: struck out text indicates that a feature is not yet implemented due to time constraints.

The sensor relay is responsible for wirelessly transmitting visual and control data at high frequency and with low latency. The relay uses Spot's internal router to speak with the compute server, where data is processed and converted into robot movement commands. These commands are then passed to Spot's internal computer using remote procedure calls defined by the Boston Dynamics SDK. Each of these primary nodes are outlined in more detail below.

## **Sensor Relay**

The sensor relay is a device (an iPhone, in our case) that transmits a live video feed alongside device gyroscope and accelerometer data from the internal measurement unit (IMU), which is not fully integrated yet. Future plans for the sensor relay will finish this integration, and also incorporate the device microphone and speakers for receiving and echoing commands. The sensor relay must be an iPhone for the moment, but will hopefully become more scalable and diverse in future.

## **Compute Server**

The compute server represents the primary computer running both `roscore` and the Spotters program. The architectural diagram below describes the internal organisation of and movement of information through the compute server. The server is a diverse set of modules and pipes. Pipes are series of smaller modules that perform incremental operations as part of a larger pipeline. For message passing between modules, the Spotters program relies heavily on ROS publishers and subscribers: publishers push information of a certain type to a topic, and subscribers listen for these messages. This allows Spotters to continue operating at some limited capacity when a module fails as modules are largely decoupled and execute independently. The ROS systems also support asynchrous tasks like logging, and the creation of smaller constituent nodes for each module. The elements included here are also detailed individually below.

<p align="center">
<img width="1269" alt="Architectural_Overview" src="https://github.com/kinda-raffy/spotters/assets/81792786/65b9e9bc-be13-427f-9109-4ab4db969903">
</p>

### **User Control**

The control module is an abstraction over a real world user that is using Spotters. Currently, this module consists of our custom RViz configuration, where a user may place a goal position and orientation across a visualised map. This module is also responsible for robot safety, which involves managing leases, stop commands and motor safety. When the user plots a goal, the goal is sent to the conductor module. At present, this input method is quite obtuse for the end user, so we have some high-priority plans to improve this module for usability, including the possible development of a dedicated mobile or desktop application.

### **Conductor Module**

The conductor manages Spotters' high level operations and, in doing so, aims to maintain a healthy system status. It does this by taking the robot status (the state of and its position within the map, SLAM status, etc.) and enacting the most contextually appropriate behaviour. For example, the conductor manages the robot's understanding of and position inside its environment and, if localisation is lost, initiates recovery behaviours to regain or rebuild this understanding. The recovery process is detailed as part of the navigator module. Possible behaviours also account for initialisation, where the robot will incrementally rotate and move around to generate a new map when one doesn't exist, usually after the robot boots up. After mapping the navigable environment, the conductor forwards the goal position to the navigator. Behaviours are only partially implemented at present due to previous time constraints.

### **Navigator**

The navigator receives a goal node from the conductor as a `PoseStamped` message, and is responsible for plotting a valid path to that position, through an existing `OccupancyGrid` that it receives from the geography pipeline. It first converts the `OccupancyGrid` into a graph data structure, then uses a D* Lite planner to iteratively calculate the shortest path to the goal position. The calculated path is then translated into a `Path` array of real world coordinates over the occupancy grid. For efficiency, the path is only ever recalculated for recently changed areas, and lazy computation of the path of only the immediate local environment prevents a large portion of unnecessary computation over distant map regions that might change as the robot nears the goal. The latter is especially important since monocular cameras can be inaccurate over longer distances.

<p align="center">
<img width="1410" alt="Navigator_Overview" src="https://github.com/kinda-raffy/spotters/assets/81792786/a7a5de5f-90f3-489c-9582-aeb2b222b8e7">
</p>

The robot can lose localisation if its environment is relatively featureless or movement is too rapid relative to the sensor relay stream rate. Sudden movements may also cause motion blur, which prevents features being tracked for those frames and causes a short loss in localisation. When localisation is lost, `spot_slam` will first wait approximately five seconds to regain localisation. If localisation is not regained, a new blank map is created. The SLAM then tries to merge this new map to any past maps where localistation was lost. As soon as the number of overlapping features surpasses a threshold, the two maps are merged into a single base map, which is used for navigation. It is important for the navigator to monitor the localisation status and the creation or merging of maps, because the goal position is relative to the active map when it was received. If that map is potentially lost, the goal must persist across multiple maps while remaining relative to the current active map. This is handled by a set of recovery behaviours specific to the navigator.

<p align="center">
<img width="720" alt="Navigator_Recovery_Sequences" src="https://github.com/kinda-raffy/spotters/assets/81792786/8e7e73af-3ee9-4b64-bd51-6e3c3995a025">
</p>

When a new map is created or merged into a larger previous map, we implement goal persistence by determining the last known goal and robot location. We then use these two locations to determine the position of the goal on the new base map. As the origin of the new map will always be at or close by the last known robot's location on the previous map, we can subtract the goal postion on the previous map and the robot's last location on the previous map to determine the goal on the new map. This goal node is then plotted onto a new graph, at which point the navigator replans a path from scratch over the new map. Currently, this is the only recovery sequence method that has been substantially implemented.

Another planned recovery sequence aims to cover situations in which localisation is lost temporarily. Creating new maps is discouraged, as the program may lose some accuracy between every newly created map. If this is repeated along a prolonged duration, the slight goal positioning errors accumulated across each new map may become untenable. To counteract this, the robot will attempt to proactively attempt to regain localisation to the existing map rather then creating a new one. This is done by yawing the body in the direction of the last known turn. A slight roll is added to dramatise the difference in frames which allows for better feature detection. If localisation is not regained, the robot will walk a short distance backwards to increase its field of view, in an attempt to factor in more known features into the scene. This process occurs once, and in case localisation is not gained, a new map is created using the fallback recovery sequence outlined above. Although this is not strictly required, accounting for when localisation has been lost will increase program accuracy across its lifetime.

## **Geography**

<p align="center">
<img width="1842" alt="Geography_Overview" src="https://github.com/kinda-raffy/spotters/assets/81792786/b3a098af-3000-4418-87bd-81983d14ea98">
</p>

The geography pipeline describes a series of modules that is responsible for producing a navigable map from a raw, 3D point cloud. The cartographer publishes a set of standardised point clouds in 3D space. For navigation to occur, this raw point cloud must be processed into a water-tight occupancy map (i.e. sparse, discontiguous clusters of feature points should be reinterpreted as obstacles in continuous space). To do this, the geography pipeline encompasses two categories: filtering and storage, which constitutes the top half of the pipeline, then processing and map extrapolation which forms the bottom half. These categories may be treated as sub-pipelines within the larger geography pipeline and can execute independently of each other.

When the geography pipeline receives a set of points, it pre-filters any erroneous points using a radial outlier removal strategy, wherein the isolated distance of each point from its neighbors is considered during the validation process. This process may be tuned and modified to be accelerated using CUDA technology in future. Next, a bilateral filter is applied to draw the points closer together. This is done by determing the average position of a point's neighbours, and replacing the position of that point with the average. This allows for a tighter, more detailed point cloud. However, due to computational requirements, this process has been disabled for the moment. A more efficent model will implement a Gaussian filter for better real time performance over a point cloud stream. The point cloud is then downsampled into voxels, which reduces the compuational requirements in processing the point cloud to create a map later on. The voxels are stored in an octree data structure provided by the ROS `octomap` package. Since the sub-pipelines are independent, an octree may be saved then loaded into memory to jumpstart the initialisation process.

To create the map, we take a 2D slice of the octree, horizontally and at the body height of the robot when standing up. The sparse voxel grid is raytraced towards the origin of the map into a 2D occupancy grid which represents the slice. Since the voxel grid is derived from a sparse point cloud, the initial 2D map will only have scatted and disconnected occlusions where features have been detected, without any notion of continous obstacles or boundaries. As a result, a new map must be created from this slice that represents continuous surfaces derived from the initial point cloud. This prevents the navigator from creating invalid paths through furniture and walls, where no continuous obstacles are represented. We do this by generating alpha shapes that estimate the countour of obstacles from the point cloud in continous space. In brief, we generate [alpha shapes](https://en.wikipedia.org/wiki/Alpha_shape#:~:text=In%20computational%20geometry%2C%20an%20alpha,Kirkpatrick%20%26%20Seidel%20(1983).) across the entire slice using [Delaunay triangulation](https://en.wikipedia.org/wiki/Delaunay_triangulation) and polygonize these shapes, and then derive a new, continuous occupancy grid by iteratively checking whether a point is contained by any polygon. The generated occupancy grid is then sent to the navigator for path planning.

## **Cartographer**

The cartographer module synchronises the `spot_slam` module with the geography pipeline. Since the SLAM algorithm can create new maps dynamically, we need to ensure we are not currently processing or navigating with an outdated map. The cartographer does this by parsing the feature cloud data to detect dramatic changes: if any are found, the octree (which stores the point cloud data) is reset to accomodate a new map. This is critical because it isolates map storage into separate octree structures. Future extensions will see the cartographer saving seperate instances of the octree into fragments which will then be operated upon depending on the `spot_slam` status.

<p align="center">
<img width="848" alt="Cartographer_Overview" src="https://github.com/kinda-raffy/spotters/assets/81792786/2b47758b-035e-47a6-b1af-cf788ecdc6fa">
</p>

## **Movement**

The movement module is responsible for all motor movement of the Spot platform. This centralised module provides an isolated stream of movement commands, without conflicting commands being sent asynchronously from different modules. A primary functionality of this module is moving along a path towards the goal position. It will analyse the path, perform resolution downsampling (so that the difference between successive poses is not too small for reliable movement) and enact the corresponding movements. This involves handling cases where a new path is received but a current one is still executing, breaking up the path into individual pose commands, extrapolating the necessary yaw between positions and ensuring a proper action server connection. It also exposes an independent pose API supporting individual movement commands.

## **Safety and Robot Control**

The safety and robot control module represents our fork of `spot_ros`, composed in turn of `spot_driver`, `spot_description` and `spot_msgs`. This module is primarily responsible for low-level application details such as holding and managing leases, eStop commands, responding to heartbeat messages and controlling motor power authority. Our fork extends the kinematic transform tree (as per the diagram below) to encompass new frames of reference required by Spotters. This is a breaking change and the fork should be continously integrated as the parent repository gets updated.

<p align="center">
<img width="1172" alt="TF-Tree" src="https://github.com/kinda-raffy/spotters/assets/81792786/db77a8ea-07fb-4bca-9014-5228fa7b8a76">
</p>
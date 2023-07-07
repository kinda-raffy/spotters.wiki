This section outlines Spotters' conceptual structure, the relationships between each component and the flow of execution. It is not mandatory information for [installing](Installation) or [executing](Execution) the project. This is not a technical overview; it only covers Spotters' architecture at a high level, and does not detail its implementation.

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

The sensor relay is responsible for wirelessly transmitting visual and control data at high frequency and with low latency. The relay uses Spot's internal router to speak with the compute server, where data is processed and converted into robot movement commands. These commands are then passed to Spot's internal computer using remote procedure calls defined by the Boston Dynamics SDK.

## **Sensor Relay**

Currently, the sensor relay transmits a live video feed alongside device gyroscope and accelerometer data. A planned expansion of the sensor relay will also incorporate a device's microphone and speakers. The device representing the sensor relay must be mounted in front of the four screws on Spot's forehead to ensure proper dot projection and sensor fusion on the compute server. The sensor relay must be calibrated using either [OpenCV](http://wiki.ros.org/camera_calibration) (camera only) or [Kalibr](https://www.youtube.com/watch?v=rBT5O5TEOV4) (camera and IMU). Calibration allows Spotters to normalise images for consistent analysis across a diversity of lens and camera types. Kalibr performs additional calibartion of the IMU, and estimates the realtive transforamtions from the base camera frame and the IMU sensors on the sensor relay. The calibration files may be found under `spot_slam/config` under either Monocular or MonocularInertial and are read in through slam.launch under `launch/`. Proper calibration of sensor instruments is crucial for proper spatial operations. Calibration of some sensors, such as the MEMS-Gyroscope used by the sensor relay, is known to take upwards of 20 hours to account for the large noise and walk consistent with electornic gyroscopes.

## **Compute Server**

The compute server represents the primary computer running both the Spotters program and roscore. An internal architectural diagram below describes the primary workings of the compute server.

<p align="center">
<img width="1269" alt="Architectural_Overview" src="https://github.com/kinda-raffy/spotters/assets/81792786/65b9e9bc-be13-427f-9109-4ab4db969903">
</p>

As a brief overview, the compute server consists of a diverse set of modules and pipes. Pipes are described as a series of smaller modules that incrementally contribute to a larger pipeline. For message passing between modules, the Spotters program relies heavily on the pub/sub model of communication. This allows the spotters program to continue operating at some limited capacity when a module fails as modules are decoupled and runs independantly from each other. Message passing alongside other asynchrous tasks, such as multiple smaller nodes that make up a module and logging, is provided by ROS.

### **User Control**

We begin at the user control module. This module is an abstract over a real world user (a nurse or hospital administrator) that is interfacing with the spotters program. Currently, this module consists of our custom rViz implementation, where a user may place a goal position and orientation across a visualised map. In addition, the user control module is responsible for robot safety. This encompasses leases, eStop and motor safety. When the user plots a goal, the goal is sent to the conductor module.

### **Conductor Module**

The conductor is tasked with managing  high level operations of the spotters program. Accordingly, the conductor ensures proper health of the system. An example of this might be to ensure an actionable understanding of the robot's environment, with the lack thereof will force the conductor into recovery behaviours to gain a better understanding environment. These recovery behaivours have been partially implemented due to time limitations, but includes an initialisation stage, where the robot will incrementally rotate if no known map exists when the robot boots up. After ensuring a proper navigable environment, the conductor forwards the goal node to the navigator.

### **Navigator**

The navigator receives a goal node from the conductor as a `PoseStamped` message. The navigator is responsible for navigating towards this goal node in an existing map it receives from the geography pipeline.

<p align="center">
<img width="1410" alt="Navigator_Overview" src="https://github.com/kinda-raffy/spotters/assets/81792786/a7a5de5f-90f3-489c-9582-aeb2b222b8e7">
</p>

The navigator uses the robot location and an occupancy map it receives from the geography pipeline to plot a valid path through the occupancy map. Before it is able to create a path, it first converts the occupancy map represented as a grid to a graph. It then runs a D* Lite algorithm to iteratively calculate the shortest path to the goal node. The shortest path in the graph is then translated into a real world `Path` message that represents an array of real world coordinates on the occupancy map. To ensure efficent computation, our D* Lite algorithm is able to recompute the path around only the areas of the map that has recently changed. In addition, lazy computation of the path of only the immediate local environment prevents a large portion of unnecessary computation over distant map changes that might rechange as the robot moves closer to the goal. This is especially important as a monocular camera is known to be somewhat inaccurate over very large distances.

There might be cases where the robot loses localisation of its base map. This map happen if the robot turns into a featureless environment or turns to quickly with a low camera frame rate. Sudden movements may also cause motion blur, which prevents features being tracked during that duration. This will cause a short loss in localisation. When localisation is lost, `spot_slam` will first wait for ~5 seconds to regain localisation. If localisation is not reached during this time, the slam algorithm will create a new blank map from scratch. The slam algorithm will then try to proactively merge this newly created map to any maps it has created in the past but has lost localistation is lost. As soon as the number of overalpping features reaches a threshold, the two maps will merge together into a single base map. This map will then be activated for active navigation. Accordingly, it is important for the navigator to be aware of when localisation is lost and a new map is created, merged or stays the same. This is because the goal node is always placed relative to the active map at that time, but as that map is potentially lost, the goal must persist across multiple maps while always being relative to the current active map. This is handled by a set of recovery behaviors specific to the navigator.

<p align="center">
<img width="720" alt="Navigator_Recovery_Sequences" src="https://github.com/kinda-raffy/spotters/assets/81792786/8e7e73af-3ee9-4b64-bd51-6e3c3995a025">
</p>

When a new map is created or merged into a larger previous map, we implement goal persistence by determine the last known goal and robot location. We then use these two locations to determine the position of the goal on the new base map. As the origin of the new map will always be at the last known robot's location on the previous map, we can subtract the goal postion on the previous map and the robot's last location on the previous map to determine the goal on the new map. This goal node is then plotted onto a new graph traversal, at which point the navigator replans a path from scratch on the new map. Currently, this is the only recovery sequence method that has been implemented.

Another planned recovery sequence aims to cover situations in which localisation is lost temporarily. Creating new maps is discouraged, as the program may lose some accuracy between every newly created map. If this is repeated along a prolonged duration, the slight goal positioning error during each map switch may grow into unhealthy margins. To counteract this, the robot will attempt to proactively attempt to regain localisation to the existing map rather then creating a new one. This is done by yawing the body in the direction of the last known turn. A slight roll is added to dramatise the difference in frames which allows for better feature detection. If localisation is not regained, the robot will walk a short distance backwards to increase its field of view, in an attempt to factor in more known features into the scene. This process occurs once, and in case localisation is not gained, a new map is created under the fallback new/merge map recovery sequences. Although this is not strictly required, encountering for when localisation has been lost will greatly increase the lifelong accuracy of the program.

## **Geography**

The geography pipeline describes a series of modules that is responsible for producing a navigable map from a raw 3D point cloud.

<p align="center">
<img width="1842" alt="Geography_Overview" src="https://github.com/kinda-raffy/spotters/assets/81792786/b3a098af-3000-4418-87bd-81983d14ea98">
</p>

The cartographer publishes a set of standardised point clouds in 3D space. For navigation to occur, this raw point cloud must be processed into a water-tight occupancy map. To do this, the geography pipeline is seperated into two seperate categories: filtering and storage (top half of the pipeline) and processing and map extrapolation (bottom half). These categories may be treated as mini pipelines within the larger geography pipeline and can run independently of the other.

When the geography pipeline receives a set of points, it pre-filters any erroneous points through an outlier removal. This outlier removal is radial based, whereby the isolated distance of each point to its neighbors is considered durring the validation process. This process may be tuned and modified to be accelerated through CUDA. Next, a bilateral filter is then applied to draw the points closer together. This is done by determing the average position of a point's neighbours, and replacing the position of that point with the average. This allows for a tighter, more detailed point cloud. However, due to computational requirements, this process has been disabled. A more efficent model will implement a guassian filter for better real time performance on a streaming point cloud. This point cloud is then downsampled into voxels, which reduces the compuational requirements in processing the point cloud to create a map later on. These voxels are stored in an octree data structure provided by the ROS package `octomap`. As the pipeline is distinctively independant across the two categories, an octree may be saved then loaded into memory to jumpstart the initialisation process.

To create the map, we take a 2D slice of the octree. This slice should be taken at the body height of the robot and is determined when the robot stands up. To create the slice, the sparse voxel grid is raytraced towards the origin of the map into a 2D occupancy grid. As the voxel grid is derived from a sparse point cloud, the initial 2D map will have spots of occupied cells with no idea of walls or continous boudarieas. As a result, a new map must be created from this initial map that factors in these estimated boundaries. This will prevent the navigator from creating invalid paths through furnitures and walls in which it doesn't see a continous line of features. We perform this estimation through the process of 'hulling' the 2D slice. To simplify, we calculate alpha hulls for the entire map, store these polygons into a rtree, and then draw a new map iteratively by checking whether a point is within a polygon within the rtree. The resulting map is sent to the navigator for planning.

## **Cartographer**

The cartographer holds a key role in synchronising the `spot_slam` module to the geography pipeling. As the slam algorithm can create new maps dynamically, we need to ensure we are not currently processing or naviagating off of an outdated map. The cartographer does this by parsing the feature cloud data to detect dramatic changes, and if there is, resetting the stored octree to take in a new map. This is critical, as it isolates map storage into seperate octree. Future extension will see the cartographer saving seperate instances of the octree into `fragments`. These fragments will then be operated upon depending on the changing `spot_slam` status.

<p align="center">
<img width="848" alt="Cartographer_Overview" src="https://github.com/kinda-raffy/spotters/assets/81792786/2b47758b-035e-47a6-b1af-cf788ecdc6fa">
</p>

## **Movement**

The movement module is responsible for all motor movement on the spot robot by the spotters program. This centralised module ensures an isolated stream of movement commands, without conflicting commands being sent asyncrhonously from different modules. A primary functionality of `spot_move` is navigating upon a given `Path` message. The movement module will analyse the path, perform resolution downsampling and ensure the proper execution of a path meassage. This involves handling cases where a new path is received but a current one is still executing, breaking up the path to individual pose commads, extrapolating yaw and ensuring a proper action server connection. The movement module also exposes an independant pose api, where individual movement commands may be sent.

## **Safety and Robot Control**

The Safety & Robot Control module is encompassed by our fork of `spot_ros`, namely `spot_driver`, `spot_description` and `spot_msgs`. This module is primarily responsible for low-level application details such as holding and managing lease, eStops, responding to heart-beat messages and controlling motor power authority. Our fork extends the tf tree to encompass frames required by the spotters program. This is a breaking change and the fork should be continously integrated as the parent repository gets updated. An overview of the modified TF tree is shown below as reference.

<p align="center">
<img width="1172" alt="TF-Tree" src="https://github.com/kinda-raffy/spotters/assets/81792786/db77a8ea-07fb-4bca-9014-5228fa7b8a76">
</p>
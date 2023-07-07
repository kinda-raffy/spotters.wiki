This section outlines the prerequisites for installing and executing the Spotters project. **These requirements should be met, and the requisite steps completed, before proceeding with [installation](installation.md)**.

  - [**Hardware**](#hardware)
  - [**Cameras**](#cameras)
    - [**Base Requirements**](#base-requirements)
    - [**Spot SensorRelay**](#spot-sensorrelay)
    - [**Onboard cameras**](#onboard-cameras)
    - [**Spot Cam**](#spot-cam)
  - [**Software**](#software)
    - [**Ubuntu**](#ubuntu)
    - [**ROS &amp; Build Tools**](#ros-&amp;-build-tools)

## **Hardware**

Spotters has been designed for universal access and applicability across robotic platforms and camera technologies.

- A Boston Dynamics Spot robot. This is not technically required for the VSLAM section of the project, since this can be executed using just an iPhone camera for now, but the navigation stack is specifically tailored to the Spot platform.
- We require a monocular pinhole camera as the primary video input for our SLAM algorithm. Although our project will eventually support different platforms, for now an iOS 16 device should be used as the camera.
- An `x86-64` processor. Spotters may be able to run on `ARM64` processors, but we cannot make any guarantees.

We have partially completed integration of corresponding IMU (Internal Measurement Unit) data, so this capability remains on the horizon. This integration would substantially improve our mapping capabilities, but would require a camera device with accessible IMU data. All iPhones should qualify for use in this respect. This project was designed for relative computational efficiency when compared against existing navigation libraries; we have successfully demonstrated basic autonomous navigation from a simple laptop CPU. That being said, GPU integration remains a future goal of ours, among numerous others detailed [elsewhere](#extension).

## **Cameras**

Currently, the Spotters project is heavily decoupled across input, computation and action modules. As a result, additional input devices may be easily added with little modifications to the codebase.

### **Base Requirements**

The chosen camera device must be able to stream clear images of resolution 640 by 480 pixels for reliable feature detection. Given that, once the IMU data has been integrated, SLAM utilises the distance traversed between frames to determine the relative position of features, a frame rate of around 30 frames per second is desirable; our SLAM algorithm performs noticeably worse at lower frame rates.

As the video stream is being used for localisation, the stream should have low latency to maintain realistic robot positioning.

### **Spot SensorRelay**

The Spot SensorRelay is a custom made iOS application that ensures proper satisfaction of the given base requirements. The sensor relay may be launched outside of the Spot robotic environment, which detaches algorithm development from the robot. In additon, the stream may be readily changed to a wide angled lens, to allow for more thorough localisation across fast-paced movements.

The sensor relay contains IMU drivers developed in-house to enable the use of mobile MEMS Gyroscopes and mobile accelerometers with the ROS ecosystem. Unfortunately, IMU calibration requires thorough calibration using the Kalibr toolset, which is something the group ran out of time for in the last few days.

### **Onboard cameras**

Due to hardware limitations, Spot's onboard cameras fail to meet the project's base camera requirements and may not be used for localisation.

### **Spot Cam**

In cases where a Spot Cam is preferred over the SensorRelay app, slight modifications need to be made to exsiting launch files. This includes remapping the camera input topic in `spot_slam/launch/slam.launch` from `usb_cam/image_raw` to the correct spot cam topic. In addition, `spot_compose/launch/up.launch` should be modified to omit the launch of the `usb_cam` node. Steps relevant to Spot Cam and SensorRelay have been annotated during installing.

## **Software**

This section deals exclusively with the software requirements of the Spotters project, and their configuration.

### **Ubuntu**

Spotters requires an installation of [Ubuntu 20.04](https://releases.ubuntu.com/focal/). We recommend a minimal installation, but this is not required. Once the operating system has been installed, execute the following commands to install the required software.

```bash
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install python3-pip git wget
$ sudo pip3 install virtualenv
```

This project is **incompatible** with LibreOffice and Rhythmbox, so this software should be removed before continuing with installation.

```bash
$ sudo apt purge libreoffice*
$ sudo apt-get purge rhythmbox rhythmbox-plugins
```

### **ROS &amp; Build Tools**

The project has been tested on a full ROS Noetic installation, which needs to be acquired by either following the [website installation instructions](http://wiki.ros.org/noetic/Installation/Ubuntu) or using the commands outlined below.
```bash
wget -c https://raw.githubusercontent.com/qboticslabs/ros_install_noetic/master/ros_install_noetic.sh
chmod +x ./ros_install_noetic.sh
./ros_install_noetic.sh
source ~/.bashrc
```

Install [catkin tools](https://catkin-tools.readthedocs.io/en/latest/installing.html).

Catkin tools is used as Spotter's build system. Information on how to use this build system is available here: https://catkin-tools.readthedocs.io/en/latest/
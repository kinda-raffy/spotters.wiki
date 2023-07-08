**Ensure the [requirements](Requirements) have been met and the [installation](Installation) completed before proceeding with this section.** The execution process will differ slightly depending on the input devices used. The current process highlights the methodology required to use the sensor relay on iPhones. If the Spot Cam is being used, [connecting to the sensor relay](#connect-to-sensor-relay) can be skipped.

- [**Execution Procedure**](#execution-procedure)
  - [**Calibrating and Mounting the Sensor Relay**](#calibrating-and-mounting-the-sensor-relay)
  - [**Connect to Sensor Relay**](#connect-to-sensor-relay)
  - [**Start Spotters**](#start-spotters)
- [**Known Issues**](#known-issues)
  - [**USB Cam Timeout**](#usb-cam-timeout)
  - [**GStreamer Connectivity Issues**](#gstreamer-connectivity-issues)
  - [**Octomap RANSAC Errors**](#octomap-ransac-errors)
  - [**Isolated Failures**](#isolated-failures)

## **Execution Prodecure**

This section details the steps required to start and begin using the Spotters project. These steps are subject to change later in development.

### **Calibrating and Mounting the Sensor Relay**

The device representing the sensor relay (an iPhone, in our case) must be mounted in front of the four screws on Spot's forehead to ensure proper dot projection and sensor fusion (fusion depth sensor and VSLAM point clouds, which is only partially implemented at the moment) on the compute server. There is no standard mounting strategy, but the relay device should be as perpendicular to Spot's back as possible. The sensor relay must be calibrated using either [OpenCV](http://wiki.ros.org/camera_calibration) for the camera only, or [Kalibr](https://www.youtube.com/watch?v=rBT5O5TEOV4) for both the camera and IMU. Calibration allows Spotters to normalise images for consistent analysis across different lens and camera types. Kalibr performs additional calibration of the IMU, and estimates the relative kinematic transforamtions from the base camera frame and the sensor relay IMU. [Calibration files](https://github.com/kinda-raffy/spotters/tree/main/workspace/src/spot_slam/config) are included for both Monocular and MonocularInertial setups (where the latter also incorporates IMU data) and are read in the [SLAM launch file](https://github.com/kinda-raffy/spotters/blob/main/workspace/src/spot_slam/launch/slam.launch). Proper calibration of sensor devices is crucial for accurate spatial operations. Calibration of some sensors, such as the MEMS-Gyroscope used by the sensor relay, is known to take upwards of 20 hours to account for the significant noise and walk typical of electronic gyroscopes.

### **Connect to Sensor Relay**

Open the `Spot SensorRelay` app on your iPhone device and, on your Ubuntu machine, create a dummy webcam device with the first command below. Next, use the second command to identify the device ID of the dummy webcam. The id will be listed in the `/dev/video[id]` format.

```bash
$ sudo modprobe v4l2loopback
$ v4l2-ctl --list-devices
```

Then, define a pipeline to decode and convert the broadcasted stream from the sensor relay into the dummy device. Make sure to substitute in the respective `ip` and `port` values listed in the app.

```bash
$ gst-launch-1.0 souphttpsrc location=http://[ip]:[port]/rgb ! jpegdec ! videoconvert ! v4l2sink device=/dev/video[number]
```

A `new clock` message will be outputted upon successful execution of the pipeline. For all other outputs, refer to [Execution Issues](#execution-issues).

Before starting the Spotters project, ensure the video device id is correct in `spot_slam/launch/camera.launch`.

### **Start Spotters**

To run the Spotters project, use the following command to run all required nodes.

```bash
roslaunch spot_compose up.launch
```

## **Known Issues**

These are the errors we have encountered during our testing and their fixes is not exhaustive, and will likely grow as the project grows.

### **USB Cam Timeout**

Occurs when the network between the sensor relay and the primary compute server has been disrupted. To resolve this, restart the sensor relay app and relaunch the spotters project.

### GStreamer Connectivity Issues

In cases where `gstreamer` fails to connect to the sensor relay broadcast, follow this checklist:

- Ensure the sensor relay is running and broadcasting.
- Check for any typos in the command.
- Make sure that the `ip` and `port` are both correct.
- Ensure the primary compute server is on the same network as the sensor relay.

If the error persists after going through the above points, restart the sensor relay app. On iOS, this may be done by swiping up to the app drawer and flicking the sensor relay up from the screen. Afterwards, relaunch the app.

From our experience, all errors are resolved by restarting the app and re-running the pipeline.

In rare circumstances this does not resolve the error, remove the dummy camera device using `sudo modprobe -r v4l2loopback` and go through the [Connect to Sensor Relay](#connect-to-sensor-relay) instructions again.

### **Octomap RANSAC Errors**

Octomap uses a RANSAC technique to perform ground plane segmentation. This requires a large number of points to identify the ground plane. However, when the program initially starts, there is a lack aof registered features to perform this segmentation, and therefore a RANSAC related error may be shown. This error should resolve itself overtime, and preferably before the completing of the initialisation stage of the program.

### **Isolated Failures**

In very rare cases, some nodes may fail with a non-descriptive error. This is very unlikely, but it's worth noting that restarting the program should resolve all issues in this instance.

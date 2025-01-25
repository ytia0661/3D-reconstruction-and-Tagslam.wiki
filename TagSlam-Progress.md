In the process of modeling with Metashape, the software estimates the poses of the input images. However, these estimations are not accurate, so Apriltag is used to assist in estimating the camera poses.

For a single photo, the detection of Apriltag outputs the relative pose between the Apriltag and the camera. However, Metashape requires the absolute poses of all photos used for modeling. Therefore, the following two modeling methods are implemented:

1.When modeling with Metashape, replace the input of discrete individual photos with relatively continuous video input.
2.For the photos input into Metashape, use Tagslam for continuous detection to obtain the camera trajectory containing absolute camera poses.


## Video Input
The video input device used here is the stereo camera ZED-2i. During the process of remapping and using Tagslam, only images from a single camera of the ZED-2i will temporarily be used for detection and modeling.

When using this stereo camera, it is necessary to first utilize the ZED-SDK, which can be downloaded from the following link:
[Zed_SDK_release](https://www.stereolabs.com/en-au/developers/release/3.8)
The SDK version 3.8 supports Ubuntu 18 installed on the experimental equipment.

This SDK includes basic toolkits such as ZED-Explorer and ZED-Calibration. ZED-Explorer is primarily used for configuring ZED parameters, while ZED-Calibration is used for camera calibration. The calibration results for the left and right cameras are stored separately and will be critically utilized in tagslam.

Files recorded by ZED-Explorer are stored in the SVO format, which is specific to the ZED camera. These recordings can be repeatedly accessed for review, including captured footage, depth maps, IMU data, and more.

Since the data detected by tagslam is wrapped in rosbag format, the zed-sdk must also publish data to ROS topics, which can then be wrapped into a rosbag. The ROS wrapper officially released by ZED can publish information from SVO files to ROS topics, enabling direct calls within the ROS environment or storage into rosbags.

Additionally, since the experimental platform is based on Ubuntu 18.04 with ROS1 Melodic installed, an earlier version of the ROS-SDK is used. Therefore, the early version of ROS Wrapper 3.8.X is utilized, and it can be accessed via the following link.
[Git: ZED-ros-wrapper releases](https://github.com/stereolabs/zed-ros-wrapper/releases)

The support package required for the ROS Wrapper, ZED-ROS-Interface, can be accessed via the following link.
[Git: Zed-ros-interfaces](https://github.com/stereolabs/zed-ros-interfaces)

## Structure with Apriltags
In the tagslam algorithm, the following two factors significantly affect the setup of Apriltags:

1.When tagslam estimates the camera's position, if only one tag is visible, the localization quality will be very poor. If the tag is far from the camera, the estimated position of the camera will be highly unstable.
2.When the tagslam algorithm encounters a new tag, it estimates the pose of the new tag based on the positions of other known tags in the same frame. In this case, if no known tags are present in the frame when the new tag is detected by the Apriltag algorithm, the new tag will not be assigned a pose, leading to detection failure.
To address this, more tags need to be placed on the structure. Even without measuring their poses, these additional tags can still be beneficial.

Finally, a total of 30 tags were placed on the structure. By approximating the structure as a rectangular prism, six tags were placed on each of its front, back, left, and right sides. Additionally, six tags were placed in the hollow top-down view structure.

The camera shooting strategy for this structure was also optimized. We abandoned the idea of controlling the camera to move in a circular path around the structure because this old method often led to two unfavorable situations during turns:

1."Apriltag Swap Warning": This often occurred when the relative angle between the Apriltag and the camera was around 45 degrees. The algorithm would consider the Apriltag at risk of flipping, causing it to fail to fit properly. Due to detection issues, old tags and new tags might not appear in the same frame, preventing the new tags from obtaining a pose.

2.The updated approach treated the structure's top as face A, and the front, back, left, and right sides as faces B, C, D, and E, respectively. The camera followed an A-B-A-C-A-D-A-E shooting sequence. During repeated observations, we noticed that tags on face A were detected best due to lighting conditions. Therefore, we used tags on face A as a reference as much as possible. To further improve detection, we reduced the camera's movement speed when transitioning from face A to other faces, ensuring smoother movement.

## Tagslam
TagSLAM is a ROS-based package for simultaneous multi-camera localization and mapping (SLAM) using the popular AprilTags. You can access TagSLAM via the following link.
[Git: Tagslam](https://berndpfrommer.github.io/tagslam_web/)

### Workflow Overview
After obtaining a rosbag containing image frames, the Sync_and_detect node is first used to detect AprilTags in all the images within the rosbag. The detected tag images and tag information are saved into another rosbag.

In the detection phase, different detection methods can be configured, with the commonly used ones being "MIT" and "Umich." The Umich algorithm excels in detecting tags at small angles, but after expanding the tag count to 30 and performing tests, the MIT method demonstrated better performance in this project.

After loading the rosbag containing the detection results, the Tagslam node is used to perform SLAM calculations, and the results can be observed using the Rviz visualization window. Additionally, by subscribing to the body_rig path rostopic output, the camera's path can be saved to a TXT file for further use.

### Configuration and Key parameters
The detection process involves fine-tuning and parameter adjustments. Key configuration files include:

1. Cameras.yaml
This file stores the camera calibration results, including:
Intrinsics: Camera intrinsic parameters [fx, fy, cx, cy].
Distortion model:"radtan" or "plumb_bob" for the standard radial/tangential model. Parameters correspond to OpenCV values: k1, k2, p1, p2, k3.

2. Tagslam.yaml
This file contains the tag position information. To convert relative pose information into absolute pose information, the Tagslam algorithm requires:

* 1)The size of all tags.
* 2)The pose information of at least one tag, typically the first tag detected during the process.

Additional key parameters include:

* 1)minimum view angle: This variable excludes tags with very small relative angles to the camera.
* 2)max_num_incremental_opt: Controls the number of incremental optimizations allowed before performing a full graph optimization.

### Incremental and Full Graph Optimization
Incremental Optimization: Efficiently adjusts only the affected parts of the graph when new data is added, without re-optimizing the entire graph.
Full Optimization: Performs a comprehensive global optimization of the entire graph to ensure consistency and accuracy.

Adjusting max_num_incremental_opt balances precision and performance:

Lower values trigger full optimizations more frequently, suitable for high-accuracy scenarios.
Higher values reduce the frequency of full optimizations, better suited for real-time scenarios.

Due to lighting conditions and the absence of stabilization, the quality of the captured video was limited. In some cases, certain max_num_incremental_opt values resulted in the camera's position failing to converge. After multiple trials with values ranging from 10 to 65, successful results were obtained with max_num_incremental_opt set to 10, 15, and 45.





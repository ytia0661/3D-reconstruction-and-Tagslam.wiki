In the process of modeling with Metashape, the software estimates the poses of the input images. However, these estimations are not accurate, so Apriltag is used to assist in estimating the camera poses.

For a single photo, the detection of Apriltag outputs the relative pose between the Apriltag and the camera. However, Metashape requires the absolute poses of all photos used for modeling. Therefore, the following two modeling methods are implemented:

1.When modeling with Metashape, replace the input of discrete individual photos with relatively continuous video input.
2.For the photos input into Metashape, use Tagslam for continuous detection to obtain the camera trajectory containing absolute camera poses.


## Video Input
The video input device used here is the stereo camera ZED-2i. During the process of remapping and using Tagslam, only images from a single camera of the ZED-2i will temporarily be used for detection and modeling.

When using this stereo camera, it is necessary to first utilize the ZED-SDK, which can be downloaded from the following link:
[Zed_SDK_release](https://www.stereolabs.com/en-au/developers/release/3.8)
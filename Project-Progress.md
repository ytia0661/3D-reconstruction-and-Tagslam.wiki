# 3D reconstruction
In this project, one of the key objectives is to collect a dataset required for underwater stereo matching. This dataset needs to include depth data that matches the stereo vision images. Additionally, since directly measuring the dimensions of the structure and the distance between the camera and the structure is challenging and prone to errors, we consider using 3D modeling software to create a model of the entire structure. Creating the model not only provides relatively accurate depth data but also allows the model itself to be used for subsequent processing.

The 3D reconstruction software used in this project is Metashape, a commercial-grade modeling software capable of handling absolute distance measurements. Metashape could be downloaded from the link below.

[Official Website of Metashape-Agisoft](https://www.agisoft.com/)


### Progress 13/01/2025

In this project, there is a structure made of metal pipes, which is used to construct the underwater environment and carries components such as valves. Once the environment is set up, this structure will be placed underwater, where stereo cameras will capture images to complete the dataset. For this phase, it is the structure that will undergo 3D reconstruction.


In the work completed so far, an initial 3D model of the structure has already been created. The following steps document the process of performing 3D reconstruction using Metashape. All the steps followed the orders of workflow menu in Metashape software.
![Overview of the Metal Pipe Structure](https://github.com/ytia0661/object/blob/main/IMG_20250108_140554.jpg)

First, in a land-based environment, the structure was scanned and photographed using a camera. Photos were taken from multiple angles to capture both the overall shape and detailed features of the structure. For this reconstruction, a total of 80 photos were captured from various angles.

![80 photos used for 3D reconstruction](https://github.com/ytia0661/object/blob/main/fig1.png)

Subsequently, the photo set was imported into Metashape for modeling. Metashape could aligns the photos and estimates the positions and orientations of the camera during image capture.

![Estimated camera positions and orientations](https://github.com/ytia0661/object/blob/main/fig2.png)

After the photos are aligned, the option to build a dense point cloud becomes available. Metashape can generate a dense point cloud based on the aligned photos.
![Dense Point Cloud of Structure](https://github.com/ytia0661/object/blob/main/fig3.png)

Finally, based on the dense point cloud or depth map, Metashape can construct a model and generate textures.
![Final Model of Structure](https://github.com/ytia0661/object/blob/main/fig4.png)

For future work, the current model still has accuracy gaps compared to commercial-grade models, with several areas showing incomplete data. The current model was created using over 80 photos, and in the future, the number of photos will be increased to approximately 200–250. Additionally, all 80 photos were taken from the exterior of the structure. In the future, photos taken from the interior of the structure will be added to improve the accuracy of internal modeling.




# April Tag for ROS
April tag would be used for determine the location and 




## 3D Reconstruction using RTAB Maps with Intel RealSense D435 RGB-D Camera
 -Jacob Olson
## Introduction
This wiki will walk through how to use RTAB-Map with an Intel RealSense D435 Camera to generate a 3D point cloud of an environment.

### RGB-D Cameras
Let's start off with the obvious question. what is an RGB-D camera?

RGB-D stands for Red Green Blue - Depth, or Color and Depth. An RGB-D Camera is a 3D cameras that is able to output an image with color and depth information at the pixel level. For the most part, these cameras use a stereo IR (Infrared) pair of cameras and a color (RGB) camera. They are also equipped with an IR projector which projects a pattern onto the environment that is used to get more accurate depth information than a standard stereo camera. Until recently, however, they had some downfalls that limited their practicality in the real world. They generally have very limited range and were rendered nearly useless when used outdoors. This is caused by the IR from the projector getting washed out by the ambient IR from sunlight. 
 
![Intel Realsense D435](https://3dscanexpert.com/wp-content/uploads/intel-realsense-D435-3dscanning-e1515609146997.x92699.jpg)

The Intel RealSense D435 RGB-D Camera, Intel's newest and best RGB-D camera, shown above, has greatly improved upon these weaknesses. Intel has improved the hardware and software, giving the D435 a 10+ m range both indoors and outdoors. 

below is a link to an example video of the depth output of the D435 camera

[![Sample Depth Footage of RealSense D435](http://img.youtube.com/vi/zHaMvKmhO04/0.jpg)](http://www.youtube.com/watch?v=zHaMvKmhO04)

And here is another showing the camera feeds and RGBXYZ pointcloud that the camera generates in ROS.
Notice the IR dots visible in the IR camera feed.

[![Sample RVIZ Footage of RealSense D435](http://img.youtube.com/vi/UK8VTZeBmzA/0.jpg)](http://www.youtube.com/watch?v=UK8VTZeBmzA)

Intel has released open source software to develop with this camera. We will be using their ROS package to use the camera in ROS, but more on that in a bit.

First Let's do brief overview of what RTAB-Map is, and how it works.

### RTAB-Map
RTAB-Map (Real-Time Appearence-Based Mapping) has a very powerful ROS Package made for 3D mapping and navigating with RGB-D Cameras. 
It uses the depth images received from the camera to perform Graph SLAM, generating a dense color point cloud and odometry of the camera. It is also able to do loop closure real-time, using bag of words and sift feature detectors. 

Some other things that really stood out to me is that it lets you pass in your own odometry, if you have a way of computing it that is more accurate, and you can also use your own laser scans to improve the quality of your maps. It also has some nice tools for post-processing the data to create an optimized point-cloud. RTAB-Map is also compatible with Octomaps, which is very convenient for 3D planning and meshing multiple maps more efficiently. There is a lot of other really good information on RTAB-Map available online. 

here is a link to the RTAB-Map wiki. with some more in-depth explanations and references to the papers written about it [RTAP-Map Wiki](http://introlab.github.io/rtabmap/)

For this project we will implement RTAB-Map to generate a 3D point cloud of an area using only the Intel RealSense D435 Camera. We will not use any external odometry measurements or any external sensors. 

## Implementation
It will save a lot of trouble if you are already somewhat familiar with ROS (Robot Operating System). It is a very powerful open source platform for robotics. If you aren't familiar with it, I suggest doing the tutorials. you can find them here [ROS Tutorials](http://wiki.ros.org/ROS/Tutorials)

### Installing ROS Packages and building your workspace
Put the following packages in the same workspace

First, install and build the realsense_camera package from source and its dependencies by following the instructions found here [realsense_camera2 github](https://github.com/intel-ros/realsense)

Next, install and build the rtabmap_ros package from source, we will need to edit the launch files. The instructions here explain how to do this and install the required dependencies too. [rtabmap_ros install from source](https://github.com/introlab/rtabmap_ros). for now, we won't worry about the optional dependencies (SIFT/SURF, g20, and GTSAM). they can be useful, but are not necessary for this to work. 

We will also use the depthimage_to_laserscan package so download this one too [depthimage_to_laserscan](https://github.com/ros-perception/depthimage_to_laserscan) and put in in the same workspace as realsense_camera and rtabmap_ros.

once you have these installed, make sure your workspace will still build and dont forget to source the workspace.

### Changing the launch files.
We are going to make a few changes to the launch files to get everything in the right format and make sure all of the subscribers and publishers are talking to eachother correctly. 

First, replace the rs_rgbd.launch file found in "YOUR_WORKSPACE/src/realsense/realsense_ros_camera/launch/" with the one in the repository.

The changes made to that are to output the correct 


#TODO continue here

<a href="http://www.youtube.com/watch?feature=player_embedded&v=zHaMvKmhO04
" target="_blank"><img src="http://img.youtube.com/vi/zHaMvKmhO04/0.jpg" 
alt="Sample Depth Footage of RealSense D435" width="240" height="180" border="10" /></a>

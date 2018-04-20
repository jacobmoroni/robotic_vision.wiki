## 3D Reconstruction using RTAB Maps with Intel RealSense D435 RGB-D Camera
 -Jacob Olson
## Introduction
This wiki will walk through how to use RTAB Maps with an Intel Realsense D435 Camera to generate a 3D pointcloud of an environment.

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

First Let's do brief overview of RTAP Maps and how it works.
### RTAB-Map
RTAB Maps is a very powerful ROS Package made for 3D mapping and navigating with RGB-D Cameras. 



<a href="http://www.youtube.com/watch?feature=player_embedded&v=zHaMvKmhO04
" target="_blank"><img src="http://img.youtube.com/vi/zHaMvKmhO04/0.jpg" 
alt="Sample Depth Footage of RealSense D435" width="240" height="180" border="10" /></a>

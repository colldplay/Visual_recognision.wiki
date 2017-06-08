# **Visual recognition methods, algorithms and tools**


## General 

The following describes the basics of visual recognition algorithms, convolutional neural networks, visual servoing techniques and different methods used. 
___
### CNN
Convolutional neural networks 
### SURF
Speed Up Rapid Features. Feature Recognition based on SIFT, but much faster
### Bag Of Features
K-means clustering. Derived from Bag of Words. Obtain numerous different features from pictures (faces, eyes, objects) and determine the probability distribution when analysing a new image.

### Phase strech transform (PST)
The output of the transform is the phase in the spatial domain. The main step is the 2-D phase function (PST phase kernel) which is typically applied in the frequency domain. The amount of phase applied to the image is frequency dependent with higher amount of phase applied to higher frequency features of the image. Since sharp transitions, such as edges and corners, contain higher frequencies, PST emphasizes the edge information. 

<img src = https://github.com/colldplay/Deep_learning/blob/master/image29.png width = "800" >
<img src = https://github.com/colldplay/Deep_learning/blob/master/Horizon_1.png width = "1100" >

<img src = https://github.com/colldplay/Deep_learning/blob/master/Horizon_2.png width = "1000" >

Parameters that can be adjusted:

1. LPF parameter
2. PST Kernel Phase stregth
3. PST Kernel Warp strength


- Matlab scripts from UCLA lab: [UCLA_LAB_PST](https://github.com/JalaliLabUCLA/Image-feature-detection-using-Phase-Stretch-Transform)

### Visual servoing

#### Image based visual servoing (IBVS)

#### Visp 
C++ visual servoing library. Available in ROS (https://visp.inria.fr/)


Control calculations performed in 2D space to minimise computational load

### Stereobase

Can obtain DMs (discrepancy images) formed from comparing 2 images from 2 cameras on a base at a distance __b__ to determine distance __d__. Maximum distance __d__ distinguishable with a stereo base can be calculated from:
```equation
d = (b x f)/x
```
where f - focal length of the camera, x - pixel size in mm (depends on camera matrix used)
 

### Photogrammetry

Turning 2D images (monocular camera) to 3D models by deriving the exacts positions of surface points by means of referencing parallel lines in the image. This is a purely software based solution (http://opendronemap.org/).

## Software tools

### Open_CV
Open CV is the most common library used for visual recognition

### ROS

Describes ROS nodes that use visual odometry for localization and mapping.

 #### RTAB-Map 

Can be used for handheld mapping with Kinect One. http://wiki.ros.org/rtabmap_ros

 #### ORB_SLAM

Good for SLAM with drones. https://github.com/raulmur/ORB_SLAM2


### MATLAB

Basic stuff in MATLAB machine learning tools

#### General framework
- *> extract features from set of images > train classifier > fitcesoc*


#### Functions 
1 imds - image database tool
2 bagOfFeatures

## Hardware tools and methods
Depending on the end goal, different hardware could be used to achieve the best result

### Stereo base
Two cameras on one common base. Produces a discrepancy map by measuring distances of primitives in 1 set of images from both cameras with overlapping FoVs. Good for obstacle avoidance in _< 100 m_ range. Visible spectrum cameras only work in daytime obviously.

Can be used for 3D mapping

Pros:
- Simple system

Cons:
- Susceptible to lighting conditions
- Shadows


### Lidar

Works in many different conditions and at night. Produces accurate _point clouds_ for 3D mapping. Range is _> 100 m_

### NVidia GPU 

[[GPU SURF document|https://github.com/colldplay/Deep_learning/blob/master/GPU_SURF.pdf]]









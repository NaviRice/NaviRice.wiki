There are two options for head tracking. It is either with a wearable indicator or without.
For the best user experience we will be focusing on the latter.

## Kinect
We decided to use a Kinect to track driver's head.
Although there are many libraries that handle human recognition for Kinect we decided build our own library. This will give us the flexibility that we might need in the limited space that we have for a car.

### How to track: RGB and DEPTH combined.
We don't know what the driver will look like. However we know what a human looks like. If we can recognize the face of the driver, we can tell approximately where they will be located in the depth map. With this information we can learn the partial 3D representation of the driver. From this representation we can align the HUD with the driver.

### Safety
According to https://gaming.stackexchange.com/questions/13713/can-the-xbox-kinect-laser-cause-vision-problems, the First generation Kinect sensor has the potential to cause eye damage if used up close to extended periods of time, due to the infrared laser used for depth processing (Class 1 Laser). However, the 2nd Generation Kinect sensor does not use an infrared laser, so further research is required. We are using the 2nd Generation Kinect.

## Potentially using 2 Kinects
Kinects v1 used IR light pattern projection, and cause interference with each other. Because the Kinect v2 uses the time of flight of the infrared light to determine depth, which doesn't cause conflicts.

## Testing in light and Darkness
Testing Kinect in the light (works):
![](https://github.com/byliuyang/NaviRice/blob/master/Images/KinectLight.jpg)
Testing Kinect in the dark (Also works, but the phone camera is bad resolution):
![](https://github.com/byliuyang/NaviRice/blob/master/Images/KinectDark.jpg)
Showing depth change by pointing to kinect:
![](https://github.com/byliuyang/NaviRice/blob/master/Images/KinectDepth.jpg)
Head tracking in darkness using IR
![](https://i.imgur.com/tFiUSpw.png)

## Micro-service adaptation
Since we decided to build our system with Micro-service architecture first thing to do was to create a server program that can distribute the images coming from the Kinect. Here is our [implementation](https://github.com/NaviRice/KinectServer) 
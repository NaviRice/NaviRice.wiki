# Head Tracking
There are two options for head tracking. It is either with a wearable indicator or without.
For the best user experience we will be focusing on the latter.

## Kinect
We decided to use a Kinect to track driver's head.
Although there are many libraries that handle human recognition for Kinect we decided build our own library. This will give us the flexibility that we might need in the limited space that we have for a car.

### How to track: RGB and DEPTH combined.
We don't know what the driver will look like. However we know what a human looks like. If we can recognize the face of the driver, we can tell approximately where they will be located in the depth map. With this information we can learn the partial 3D representation of the driver. From this representation we can align the HUD with the driver.



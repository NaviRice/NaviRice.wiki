# Agenda

## Proposed Goal

Create an augmented reality system via the windshield for drivers to aid navigation.

# What we did

## Paper


## Hardware
 - Got Monitor motherboard standoffs epoxied to the monitor.
 - Got cable for monitor backlight extended
 - Monitor still works!
![https://i.imgur.com/jNmIoD4.jpg](https://i.imgur.com/jNmIoD4.jpg)


## Software

### Rendering Server 
 - Simplified NAV dynamic linked library
![Initialize rendering from renderer](https://github.com/NaviRice/NaviRice/blob/master/Images/RendererInitServer.png)

![Send current step to rendering server](https://github.com/NaviRice/NaviRice/blob/master/Images/RenderingServerTestingClient.png)

 - Added UBO management system
 - Added enaengine style multithreaded renderqueue(s)

### HeadTracking

### Phone Application

# What we're going to do/Doing (By next term meeting)
 - Switch rendering over to renderqueue (Alex)
 - Add gl state tracker (Alex)
 - Add font rendering (Alex & Can)
 - Finish connecting rendering server to renderer(Alex and Harry)
 - Get accelerometer data and send it rendering server (Harry) 
 - Complete final merge with two Headtracking branches (Binam & Can)
 - Save a prelearned headtracking model that has trained on lots of data. (Can)
 - Run everything in the car, and make sure everything works. Continue to improve latency issues (Whole Team)
 - Create base outline of our final report (Whole Team)
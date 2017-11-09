Please put images here
![](https://i.imgur.com/OBb2bjn.jpg)

Words:
   - Virtual Screen Frustum
      - A Frustum that fully encloses the "view" of the monitor by the driver. Starting point is the driver's head.
      - Also includes an appropriately sized FBO. May be dynamically sized for speed/looks.

   - Trace Grid
      - A flat mesh used to trace in the virtual screen frustum, and then later used for the warping.


Step 1. Approximate Virtual screen frustum (VST) based on either math or previous frame.
   - Only used for Grid size at this point.

Step 2. Trace points on grid (may be on cpu, may be using transform feedback)
   - If on cpu, can do some interesting stuff like dynamically resize virtual screen bounds.
   - Transform feedback may run into issues getting the data back to the cpu to adjust the VST

Step 3. Adjust VST
   - Simple Bounds based on what grid sections hit works here.
   - May just skip this step if transform feedback is too slow.

Step 4. RENDER VIRTUAL SCREEN to FBO
   - Needs VST
   - Can be separate system, but for performance it is just best to keep it part of the same renderer.
   - As many steps as needed.

Step 5. Draw Trace grid to real screen, sampling from virtual screen FBO.
   - Trace grid vertex locations should be the adjusted ones when they collided with the screen plane.
   - Trace grid texture coordinates should be fixed to the VST.
   - Image warping should be good.

Step 6. Adjust if needed.
   - Performance tweeks, VST adjustments, etc.

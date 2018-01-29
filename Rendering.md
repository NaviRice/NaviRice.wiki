Please put images here

![](https://i.imgur.com/xgeHq8V.jpg)

![](https://i.imgur.com/OBb2bjn.jpg)
![](https://i.imgur.com/zUMCbNb.jpg)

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








Details stuff.

Step 1.
 - For starters, just approximate by making the VST encompass the entire windshield... pretty easy to do. (bounds)
 - May add some code to use the previous frame's post adjust VST + some multiplier * the delta in head position.

Step 2.
 - For starters, trace on CPU.
 - 2 separate buffers for vertex data. Texcoord data + indices can be pretty much static, only needs to be updated if the # of grid sections is changed. (make function "update VST texcoords")
 - Cpu will need to stream position data if traced on CPU.
 - To do post-trace VST adjust without updating texcoords, just use uniforms to adjust bounds. A single vec4 should be good enough. (or just don't and use scissor)
 - For starters, don't bother with a mipmapped heightmap, or trace equation (if equation is successful, that will be the best)
 - height map will also require normals, equation will just be programatically done.
 - Curve is just easier in general + faster.

Step 3.
 - If a grid trace vertex lands on the screen, then all of its neighbors need to be used to bound VST.
 - Can just use grid width + VST grid pos to do a "wide bounds check", no need to check 8 times.
 - That's it (ezpz)

Step 4.
 - Do what you want to do, idk its just render whatever to a FBO.

Step 5.
 - Vertex shader is pretty much this.(pseudo)
    in vec2 tc; // generally static, grid size
    in vec2 loc; // from trace
    uniform vec4 adjust; // adjusted post vst trace bounds
    out vec2 ftc;
    gl_Position = loc
    ftc = tc + some offset for the adjust idk;

 - Fragment shader just then samples at texture. May do some extra stuff here, but that should be all we need to get going


Step 6.
 - Adjust resolution of VST
 - Adjust trace grid size
 - Time everything
 - Show performance profile on laptop screen





Raytracing the heightmap

find ray-"map" intersection... basically where the ray enters the volume that the heighmap encompasses.
Start trace from there.

End trace at the exit of said volume.
(ray-cubiod is easy to get).


Can then do binary search, since windshield is entirely concave from our trace starting angle.



https://playtechs.blogspot.com/2007/03/raytracing-on-grid.html


http://www.tevs.eu/project_i3d08.html
(basically just custom mip resolve of highest point and then check lower levels on collision)





![Planebox](https://i.imgur.com/BwJ77jX.jpg)


Actual ray trace notes.



Matrices

"forward" and "inverse" are always inverted from eachother

Virtual screen matricies. ("forward" model->world and "inverse" - projection matrix).

planebox matricies("forward" - model->world, "inverse" - world->model (basically a ortho projection), "forward rotation only" - model->world for normals)

physical screen matricies("inverse" - world -> model, "forward" -> model->world (only for debug rendering))



Ray start!

Transform the tracegrid into worldspace using virtual screen forward matrix.

Delta with virtual screen origin and normalize to get a ray. (P = vst origin, P0 = normalize(transformed_tracegrid - P))
(might not normalize at this point, idk)

Convert ray to planebox space, using planebox inverse matrix. (may have to re normalize, idk)

Intersect with both top and bottom planebox planes, (its easy now since its basically seeing where ray.z == 1.0 or ray.z == 0.0) to get the "trace zone".


Binary search along the trace zone against the depth texture.

Now we have an intersection point in planeboxspace, we can get the normal in planebox-unsquished-space by sampling the texture too.

Convert intersection point to worldspace by using the planebox forward matrix. Convert normal to worldspace by using the planebox forward rotation-only matrix. Use worldspace ray direction (from back then) to compute new ray direction.

Now we have a new ray in worldspace. P is the intersection point, P0 is the worldspace normal.

Convert Ray to physical screen space using the "forward" matrix. (can be combined with the previous matrix for speed (save 1 matrix mults)). Doing this with the ray direction doesnt help, as as need worldspace to get a direction before we transform it to physical screen space.

ray groundplane intersection (ezpz, just check where ray.z == 0).


Intersection point is our final glFragPosition.


Lets count some things.

Total matrix mults = 6 (slightly optimized = 5, could be 3 if i was crazy and did some weird normal stuff)

Texture Fetches = idk * depth fetches. Depends on binary search. + 1 for normal.


Some ideas

Do the normals and reflection vector calculation in planebox space, so it takes fewer matrix multiplications. - hard math.
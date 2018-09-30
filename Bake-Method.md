### 1) Generate Volumes

The stage has two methods, Manual and Automatic: 

**Manual:** The user provides an array of _BoxColliders_ to use for visibility volumes. The system then generates a flat data structure to fill with visibility information.

**Automatic:** The system calculates a bounds that encapsulates all static renderers, then subidivdes it by the amount of the user defined property **Volume Density**. This process generates a hierarchical data structure to fill with visibility information.

![alt text](https://github.com/Kink3d/SimpleCulling/blob/master/Images/01.png?raw=true)
_Automatic volume hierarchy generation._

### 2) Gather Occluders

Next the system filters the static renderers by a user defined tag, **Occluder Tag**. It then generates generates temporary mesh renderers based on these occluder objects. These will be used later during the occlusion step.

![alt text](https://github.com/Kink3d/SimpleCulling/blob/master/Images/02.png?raw=true)
_Generated occluder proxy geometry._

### 3) Generate Rays

Now the system, per volume, generates a number of rays based on the user property **Ray Density**. This value defines the amount of rays to calculate per cubic unit. 

![alt text](https://github.com/Kink3d/SimpleCulling/blob/master/Images/03.png?raw=true)
_Generated rays for a single volume._

### 4) Filter Renderers

Per-ray, the system filters the static renderers by testing their bounds against a cone around the ray, with its angle defined by the user property **Filter Angle**. Renderers that fail these test are discarded from visibility for this ray.

![alt text](https://github.com/Kink3d/SimpleCulling/blob/master/Images/04.png?raw=true)
_Cone angle rendering filtering._

### 5) Calculate Visibility

For all filtered renderers, the ray is tested for intersections with their AABBs. Renderers that fail this test are discarded from visibility for this ray.

![alt text](https://github.com/Kink3d/SimpleCulling/blob/master/Images/05.png?raw=true)
_Renderer AABB ray intersection._

### 6) Calculate Occlusion

Next the ray is tested against the occluders defined during step 2 by physics raycast. Occluders that are hit by the ray are sorted in a list by their distance to the ray origin, then all renderers that passed the visibility test have their distance tested against the nearest occluder. All visible renderers further from the occluder are considered occluded and discarded from visibility for this ray.

![alt text](https://github.com/Kink3d/SimpleCulling/blob/master/Images/06.png?raw=true)
_Physics raycast based occlusion test._

### 7) Finalise

Finally all renderers that passed occlusion tests per-ray are accumulated and stored in the serialized data for this volume. Steps 3 through 7 are repeated for every volume in the lowest subdivision level, then the data is stored.

![alt text](https://github.com/Kink3d/SimpleCulling/blob/master/Images/07.png?raw=true)

_Component editor GUI._
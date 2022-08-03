This dialog can be launched by ![settings button](https://katpyxa.info/software/BigTrace/BigTrace_but_settings.png) button at the top right part of the Tracing tab. It has two tabs.

## General tab
First, here one can specify colors of active (selected ROI) and zoom volume/box parameters.

Zoom-in (shortcut <kbd>D</kbd>) works in the following way. Clicking picks up a maximum intensity point in the volume on a ray "emitted" from a mouse pointer deep into the 3D scene. A 3D box (cube) is built around this box. After that an algorithm tries to zoom in into this box, so the box fills the viewer window to the specified fraction.  
 
**Zoom volume size (px)** is the length of an edge of 3D box(cube) that would be built around clicked point. Basically, if you want to have more detailed zoom, reduce it.

**Zoom screen fraction (0-1)** is what size of the screen this box should occupy at the end of a zoom. 

**ROI Shape interpolation** affects both appearance and measurements of ROIs. In _Voxel_ mode shapes are considered as a groups of voxels, while in _Subvoxel_ they are smoothened with **Trace smoothing window** parameter below or directly interpolated. Both parameters are **synchronized** with corresponding [[Measure settings]] values. For more details on ROI shapes, see [[ROI shape interpolation]] page. 

## Tracing tab

**Curve thickness along axes** parameters specify the approximate thickness of curves of interest in each dimension (in pixels!). A good estimate for these values can be made by plotting intensity profile perpendicular to a curve in each dimension and fitting it with Gaussian function. SD of this Gaussian is the value that needed.   
Basically it is a SD of Gaussian Derivative convolution filters for each dimension used to calculate Hessian matrix. 

**Trace box size (px)** specifies dimension of TraceBox. Basically, it is length of the edge of the cube/box.

**Trace box screen fraction (0-1)**:  How much plugin should zoom in to the TraceBox. In case of 1 TraceBox will occupy the whole viewer window.

**Trace box advance [0-center..1-edge]** initial TraceBox always has the initial point in the middle of the box. But after advancing it (with <kbd>T</kbd>) shortcut, this option specifies, where TraceBox will be positioned with respect to the last added point. The plugin calculates the last direction of the curve and positions the last point along this direction either at the edge (value 1) or center of the box (value 0).

**Trace only cropped volume** checkbox decides, in case of crop applied to a dataset, whether the tracing will continue outside the cropped volume. 
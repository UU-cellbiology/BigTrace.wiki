**TL;DR (Summary):** 
* **Voxel** mode of interpolation is coarse-grained to centers of voxels;
* **Smooth** mode builds more smooth shape by using the running average of coordinates (depends on _Smoothing window_);
* **Spline** mode fits spline to the smooth approximation (also depends on _Smoothing window_);
* Usable _Smoothing window_ values are in the range between 3 and 11 points;

***

**Detailed description:**   

The loaded analyzed image (volume) consists of discrete blocks, called voxels (3D pixels). So it is basically a grid in XYZ space.     
When the plugin creates ROIs, their defining shape points are specified and [[stored|File format]] with precision of this grid.   
Basically, each point could be positioned only at the center of the grid's voxel cell.  
But for visualization and analysis sometimes it is better to treat ROIs as more continuous or smooth shapes.  
Therefore there are two main modes of ROI shape interpolation in the plugin: **voxel** (grid level) and **subvoxel** (continuous/smooth).   
This page describes details of this interpolation for each type of ROI.

### Point ROI

Since it is just one point, its coordinates always belong to some voxel, and no interpolation is necessary.  
It is independent of interpolation mode, results would always be the same.   
Note, again, that currently measurements will ignore point size/radius and provide intensity measurements only at its center.

### Polyline ROI

Polyline ROI consists of a set of points that are connected by lines. Basically, only point coordinates are stored.   
The selected mode of interpolation defines, how connecting lines are reconstructed.  And how measurements will be performed along those lines.  
The picture below illustrates an example of Polyline ROI in 2D case. The ROI's set of points is specified by blue dots and there is a voxel grid. In this case, for the illustration, the voxel depth value is large than the voxel height. 

![PolyLine ROI example](https://katpyxa.info/software/BigTrace/ROIsShapeInterpolation/polyline_2D.png)   

In the case of **voxel** interpolation, lines between points will be reconstructed using [Bresenham algorithm](https://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm).    
The last link provides detailed info, but it is just a way to draw a continuous line on a grid.   
In this case points (intensity) values sampled along the lines are positioned at the centers of voxels (shown in purple on a picture below), so there is no need for intensity interpolation.

![PolyLine ROI voxel](https://katpyxa.info/software/BigTrace/ROIsShapeInterpolation/polyline_voxel_2D.png)   

In the case of **subvoxel** interpolation, lines between points will be sampled continuously   
(with a step approximately equal to the smallest voxel dimension, cyan color below).   
So intensity values at these locations will be calculated according to _Intensity interpolation_ parameter.

![PolyLine ROI subvoxel](https://katpyxa.info/software/BigTrace/ROIsShapeInterpolation/polyline_subvoxel_2D.png)  

Since its shape is pretty straightforward, _Smoothing window_ parameter is not used for PolyLine ROI.

### Curve/line trace ROI

Curve trace ROI created during [[Semi-auto tracing]] by design already represents a sequence of "voxel" points, which is directly used in **voxel** interpolation mode.

![Trace ROI voxel](https://katpyxa.info/software/BigTrace/ROIsShapeInterpolation/trace_2D.png) 

In the **subvoxel** mode smoothing is applied to each coordinate using the running average window of a specified size. In the example below, magenta dots represent smoothing with the window of 7 points. As one can see, measurements require _Intensity interpolation_.

![Trace ROI subvoxel](https://katpyxa.info/software/BigTrace/ROIsShapeInterpolation/trace_subvoxel_smooth_2D.png) 
  
The smooth operation is applied to preserve the position of the ends of the trace. For that, for the first (and last) point the averaging window size is 1, for the second (and second before last) point it is equal to 3, and so on, until the window reaches the specified value.  

The recommended size of the _Smoothing window_ parameter is in the range of 3-7 points. Since ROI appearance reflects this parameter, it is easy to spot artifacts. The large values of this parameter lead to "over smoothing", shown in an example below. 

![Large smooth window artifact](https://katpyxa.info/software/BigTrace/ROIsShapeInterpolation/smooth_short.gif)
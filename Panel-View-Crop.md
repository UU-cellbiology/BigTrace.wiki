The panel under the ![view panel icon](https://katpyxa.info/software/BigTrace/icons/cube_icon.png) icon specifies volumetric dataset internal and rendering parameters:

![View Crop panel](https://katpyxa.info/software/BigTrace/panels/BigTrace_view_crop_v0.3.6.png)

## View

In this sub panel you can toggle:
* show the origin of coordinates ![origin of coordinates icon](https://katpyxa.info/software/BigTrace/icons/orig.png), where each axis is colored according to the icon (X red, Y green, Z blue). Right-handed system is used.
* render a box ![box volume icon](https://katpyxa.info/software/BigTrace/icons/boxvolume.png) around the original volume;
* interface and render settings dialog ![settings button](https://katpyxa.info/software/BigTrace/BigTrace_but_settings.png), described in detail [below](https://github.com/ekatrukha/BigTrace/wiki/Panel-View-Crop#view-crop-panel-settings).

## Render

### Data

This selection box defines the way the dataset is rendered.  
One can choose between "_Max intensity_" projection and "_Volumetric_" rendering.  
"_Volumetric_" here corresponds to the "transparency rendering" or "alpha-blending" ray-casting.   
Alternatively, one can switch between them using the shortcut **`O`**  
Here is an example illustrating a difference of _Maximum intensity_ vs _Volumetric_ render: 

![max int projection](https://katpyxa.info/software/BigTrace/panels/view/max_intensity-0.3.6.png) 
![volumetric rendering](https://katpyxa.info/software/BigTrace/panels/view/render_volume-0.3.6.png)

Each representation has its pros and cons, depending on the dataset.  
Usually, the "_volumetric_" rendering can be tweaked to look better  
using a separate opacity ("**α** range") slider in the [[Brightness and color (and opacity)]] dialog.

### ROI Surface

This box defines a choice of ROI's rendering in the 'Surface' mode: "plain", "silhouette", "shaded" or "shiny". 

![ROI Surface](https://katpyxa.info/software/BigTrace/BigTrace_surface_render.png)

## Voxel size

This subpanel specifies the dataset's voxel dimensions (anisotropy) and physical units.  

![voxel size change example](https://katpyxa.info/software/BigTrace/panels/view/voxelsize_v.0.2.0.gif)

**NB:** Pay attention, all measurement results take these parameters into account. 

## Crop

This subpanel allows dataset cropping by adjusting the range in each axis (**in voxel units, not physical units**).  
The range can be moved by clicking and dragging the middle of the slider.  
 
![crop example](https://katpyxa.info/software/BigTrace/panels/view/crop_v.0.2.0.gif)

**NB:** Pay attention, if an ROI is outside the cropped area, its intensity at this part will be **equal to zero**!   
The selected crop range applies to all channels.  
The crop can be reset to the full volume using shortcut **`X`**.    
"**Show box?**" checkbox adds an extra box around the cropped volume.    
"**Extract**" button allows to extract cropped part as a new ImageJ window or save it to disk.  

## View Crop panel settings
This dialog under ![settings button](https://katpyxa.info/software/BigTrace/BigTrace_but_settings.png) button defines user-interaction and rendering settings   

![view crop settings](https://katpyxa.info/software/BigTrace/panels/view/view_settings_0.3.6.png)

**Snap area size on click (screen px)** specifies an area where the maximum intensity voxel will be found upon clicking on the canvas. It is used in zoom/ROI point specification. The smaller area allows a more precise/narrow search of the voxel around the clicked location.   
  
**Transform animation duration (ms)** refers to the smooth visual dataset transforms displayed on the canvas upon zoom-in, voxel change, etc. One can set it to zero to speed up the visualization.  

### Zoom settings
 
**Crop volume when zooming in?** will apply crop equal to the zoom box size (see below) upon zoom in (shortcut **`D`**). See an example [here](https://github.com/ekatrukha/BigTrace/wiki/Display-and-navigation#zooming-inout-center).  
  
**Zoom box volume size (px):** is the length of a cube box (in pixels) around the voxel with maximum intensity used to "focus" the view upon "zoom-in click".   

**Zoom box screen fraction (0-1):** parameter defines how much of the canvas window width (or height, whatever is limiting) is going to be occupied by the final zoom box render at the end of zoom-in. This parameter also affects the final screen fraction of "zooming-in" on ROIs, when double clicked in the ROI list of [[Panel Tracing]].

### Perspective

**Camera position** and **Near/far clipping plane positions**. These parameters define how the perspective projection of the volume is built. You can read more about it at [learnopengl](https://learnopengl.com/Getting-started/Coordinate-Systems), but here is an illustration of the idea:   
![perspective projection](https://katpyxa.info/software/BigTrace/panels/view/perspective_frustum.png)


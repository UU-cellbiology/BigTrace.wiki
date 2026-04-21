The panel under the ![view panel icon](https://katpyxa.info/software/BigTrace/icons/cube_icon.png) icon specifies volumetric dataset internal and rendering parameters:

<img width="456" height="654" alt="panel_view_clip" src="https://github.com/user-attachments/assets/4bbf94fc-6544-4113-ac08-0132fc13e594" />



## View

In this sub panel you can toggle:
* show the origin of coordinates ![origin of coordinates icon](https://katpyxa.info/software/BigTrace/icons/orig.png), where each axis is colored according to the icon (X red, Y green, Z blue). A right-handed system is used.
* render a box ![box volume icon](https://katpyxa.info/software/BigTrace/icons/boxvolume.png) around the original volume;
* save 
![save](https://github.com/user-attachments/assets/590e5a90-1736-4f80-bd60-32a98827566a) and load 
![load](https://github.com/user-attachments/assets/4b50e664-3b1c-4433-9d77-3bfcd4fc130a) current view, including current displayed brightness/color/LUT for each channel/source and all current BigTrace settings.
* switch to fullscreen mode ![fullscreen](https://github.com/user-attachments/assets/666ffe4a-c2a1-438e-a97a-f4daa2367335)
* interface and render settings dialog ![settings button](https://katpyxa.info/software/BigTrace/BigTrace_but_settings.png), described in detail [below](https://github.com/ekatrukha/BigTrace/wiki/Panel-View-Clip#view-clip-panel-settings).

## Render

### Data render

This selection box defines the way the dataset is rendered.  
One can choose between "_Max intensity_" projection and "_Volumetric_" rendering.  
"_Volumetric_" here corresponds to the "transparency rendering" or "alpha-blending" ray-casting.   
Alternatively, one can switch between them using the shortcut **`O`**  
Here is an example illustrating the difference of _Maximum intensity_ vs _Volumetric_ render: 

![max vs volumetric rendering](https://katpyxa.info/software/BigTrace/panels/view/render_comparison.png)

Each representation has its pros and cons, depending on the dataset.  
Usually, the "_volumetric_" rendering can be tweaked to look better  
using a separate opacity ("**α** range") slider in the [[Brightness and color (and opacity)]] dialog.

### Volume light 

For _volumetric_ rendering mode (only) you can select different simulated lighting modes.   
From left to right, "plain", "shaded" and "shiny".   

<img width="727" height="226" alt="lighting_types" src="https://github.com/user-attachments/assets/68196bf2-6dbb-4679-9d17-bf046a1599aa" />

### ROI Surface

This box defines a choice of ROI's rendering in the 'Surface' mode: "plain", "silhouette", "shaded" or "shiny". 

![ROI Surface](https://katpyxa.info/software/BigTrace/BigTrace_surface_render.png)

## Voxel size

This subpanel specifies the dataset's voxel dimensions (anisotropy) and physical units.  

![voxel size change example](https://katpyxa.info/software/BigTrace/panels/view/voxelsize_v.0.2.0.gif)

**NB:** Pay attention, all measurement results take these parameters into account. 

## Clipping

This subpanel allows dataset clipping by adjusting the range in each axis (**in voxel units, not physical units**).  
The range can be moved by clicking and dragging the middle of the slider.  
 
![clip example](https://katpyxa.info/software/BigTrace/panels/view/crop_v.0.2.0.gif)

The clipping can be reset to the full volume using shortcut **`X`**.    
"**Show box?**" checkbox adds an extra box around the clipped volume.    
"**Clip ROIs**" checkbox will additionally clip rendered ROIs.    
"**Extract**" button allows to extract clipped part as a new ImageJ window or save it to disk.  

## View Clip panel settings
This dialog under ![settings button](https://katpyxa.info/software/BigTrace/BigTrace_but_settings.png) button defines user-interaction, canvas appearance and rendering settings   

<img width="400" alt="view_settings" src="https://github.com/user-attachments/assets/fe7214c3-cd51-4c72-ba6c-26fe46713633" />


**Background color** option allows you to change the canvas background color. White can be handy for poster presentations.  

**Show scale bar/MultiBox/axis gizmo** checkboxes control the appearance of corresponding overlays.

**Start in fullscreen mode** option allows you to save one button click on startup, if you prefer fullscreen mode.  

**Lazy load TIFF files** does not load all TIFF files at once into memory, but does so on demand. Helps to work with large files.     

**Snap area size on click (screen px)** specifies an area where the maximum intensity voxel will be found upon clicking on the canvas. It is used in zoom/ROI point specification. The smaller area allows a more precise/narrow search of the voxel around the clicked location.   
  
**Transform animation duration (ms)** refers to the smooth visual dataset transforms displayed on the canvas upon zoom-in, voxel change, etc. One can set it to zero to speed up the visualization.  

### Zoom settings
 
**Clip volume when zooming in?** will apply clipping equal to the zoom box size (see below) upon zoom in (shortcut **`D`**). See an example [here](https://github.com/ekatrukha/BigTrace/wiki/Display-and-navigation#zooming-inout-center).  
  
**Zoom box volume size (px):** is the length of a cube box (in pixels) around the voxel with maximum intensity used to "focus" the view upon "zoom-in click".   

**Zoom box screen fraction (0-1):** parameter defines how much of the canvas window width (or height, whatever is limiting) is going to be occupied by the final zoom box render at the end of zoom-in. This parameter also affects the final screen fraction of "zooming-in" on ROIs, when double-clicked in the ROI list of [[Panel Tracing]].

### Perspective

**Camera position** and **Near/far clipping plane positions** parameters define [viewing frustum](https://en.wikipedia.org/wiki/Viewing_frustum) of the [perspective projection](https://en.wikipedia.org/wiki/3D_projection#Perspective_projection) virtual camera. See the picture below to get an idea. “Camera distance” should always be larger than “clip distance near”:      
![bvv_frustum-1](https://github.com/user-attachments/assets/322fe23f-5dba-4fd6-a8f1-6210ab9b6f0f)




The panel under the ![tracing icon](https://katpyxa.info/software/BigTrace/icons/node.png) icon shows ROI creation/grouping options:  

<img width="466" height="667" alt="Panel_Tracing" src="https://github.com/user-attachments/assets/26a5e160-cfc4-45df-93d6-d359e6cd20fb" />


## Tracing type

The set of toggle buttons defines, what [type of ROI](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types) will be added to the ROI manager upon point addition.  
 ![button point](https://katpyxa.info/software/BigTrace/BigTrace_but_point.png) ![button polyline](https://katpyxa.info/software/BigTrace/BigTrace_but_polyline.png)  ![button semi-auto](https://katpyxa.info/software/BigTrace/BigTrace_but_semiauto.png)  ![button one-click](https://katpyxa.info/software/BigTrace/BigTrace_but_one-click.png) ![button crossection](https://katpyxa.info/software/BigTrace/BigTrace_but_crosssection.png)  
For the description of ROI interface please refer to **[[Creating ROIs]]** page.  
  
  
A general ROI render settings can be configured in [settings](https://github.com/ekatrukha/BigTrace/wiki/Panel-Tracing#tracing) ![settings button](https://katpyxa.info/software/BigTrace/BigTrace_but_settings.png). 

Dialogs showing [[semi-auto tracing]] and [[one-click tracing]] parameters can be opened by **double-clicking** on the corresponding ![button semi-auto](https://katpyxa.info/software/BigTrace/BigTrace_but_semiauto.png) and ![button one-click](https://katpyxa.info/software/BigTrace/BigTrace_but_one-click.png) icons.  

[[Full auto tracing]] icon ![full auto trace icon](https://github.com/user-attachments/assets/cbc64ae8-1564-45c3-b9a3-11d444749452) configures setting and runs fully automatic tracing.  

There is a possibility to [import ROIs](https://github.com/ekatrukha/BigTrace/wiki/Panel-Tracing#importing-rois) from external data using ![import button](https://katpyxa.info/software/BigTrace/icons/import_ROIs.png) button.

## ROI Manager
This subpanel contains an interactive list of ROIs. A _selected ROI_ is usually rendered with different colors (they can be defined in these settings, see below).  

**Double-clicking** on the ROI name in the ROI Manager list brings the viewer's focus (zoom) to it. The fraction of screen occupied by ROI after zooming in can be adjusted by [Zoom box screen fraction](https://github.com/ekatrukha/BigTrace/wiki/Panel-View-Clip#view-clip-panel-settings) parameter.
  
A name for a new ROI is generated automatically and can be changed using **Rename** button.   
If an ROI is a member of **[[Groups]]**, its name will contain a prefix in square brackets (first three letters of the group name).  
 
**Delete** and **Deselect** buttons will do exactly what one would expect them to do.  

**Show all** toggle button defines if all ROIs in the list are rendered or only the currently selected ROI is displayed. 

**Properties** dialog defines individual ROI's render and measurement parameters: 

![ROI properties dialog](https://github.com/ekatrukha/BigTrace/assets/779131/c2d4d308-18b7-461f-b0d2-6da900772128)

**Time Point** field specifies to which time frame the ROI is assigned. Time frames are indexed from zero.

The values of **Point size** and **Line thickness** parameters are specified in **voxels**. They define intensity and volume measurements for this ROI. 

The **opacity** parameter changes ROI opacity only with respect to other ROIs (not the image volume itself). To "see-through" ROI we advise changing the render type to _Wire_. 

**Render as:** selection box specifies how ROIs are rendered.  
In the "_Outline_" mode only a center line (for curve ROIs) and cross-section border are shown:  
![outline render](https://katpyxa.info/software/BigTrace/panels/tracing/ROI_render_outline.png)  
In the "_Wire_" mode the wireframes of ROIs are rendered:  
![wireframe render](https://katpyxa.info/software/BigTrace/panels/tracing/ROI_render_wireframe.png)   
and in the "_Surface_" mode, well, the surface is rendered:   
![surface render](https://katpyxa.info/software/BigTrace/panels/tracing/ROI_render_surface.png)   
[_Point3D ROIs_](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#point3d) are rendered as circles in _Outline/Wire_ modes and as disks in the _Surface_ mode.  
  
These settings are for visualization only, they do not affect ROI measurements.  
To change the appearance of a batch of ROIs, a similar dialog of **[[Groups]]** can be used. 

**Save ROIs** button allows you to save ROIs either in BigTrace [[File format]] or export them to CSV or SWC.  
**Load ROIs** button loads ROIs from Bigtrace format file.

In the case of multi-channel images, only the intensity of the channel (source) selected in the **Active:** box will be used for [[Creating ROIs]].

Newly added/created ROI will be automatically assigned to a group, currently selected in the **[[Groups]]** drop-down menu.  
To re-assign ROI to a new group, select it (in the list or on the canvas with the shortcut **`E`**) and press "_Apply_" button.  
ROI group visibility can be toggled using button ![visibility group icon](https://katpyxa.info/software/BigTrace/BigTrace_but_group_vis.png).


## Panel Tracing settings

This dialog under the ![settings button](https://katpyxa.info/software/BigTrace/BigTrace_but_settings.png) button defines ROI render options.

### ROI render
  
These are global rendering parameters, common for all ROIs.

![roi render settings dialog](https://github.com/ekatrukha/BigTrace/assets/779131/8e9d5cb1-7805-4bd0-b07b-52bc980daad5)

The first two parameters (**Selected ROI point and line color**) specify colors of active (selected) ROI. 

**Clip volume on ROI double-click** option adjusts volume clipping to the bounding box around the ROI.  

**Expand clipping by (voxels)** related to the previous option, expands the clipping ROI boinging box by the specified number of voxels.  

**[[ROI shape interpolation]]** option specifies how ROIs are displayed and measured. **NB:** it is synchronized with the corresponding measurement option.

**Trace smoothing window (points)** defines a window for smoothing of line traces ([_LineTrace3D_](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#linetrace3d)) in _Smooth_ mode and positioning of nodes for the spline fitting (in a _Spline_ mode). In short, the larger the value, the more smooth the trace will be. See the link above for more details on the procedure. 

---- **Time** ----  

**Show ROIs over time:** option available for timelapse data. In the **current timepoint** mode, only ROIs present at the current time frame will be rendered on canvas.  
**Backward/forward in time** modes allow to render ROIs from previous/next time points specified by the range indicated in **Time fade range (frames)** parameter. ROIs from adjacent time points are rendered with decreasing opacity, depending on their "time distance" from the current position.

### ROI surface

This panel specifies how the surface or ROIs is rendered

**# edges at curve cross-section** parameter defines how many sectors are created for the visualization of pipe (cylinder) contours around [_PolyLine3D_](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#polyline3d) and [_LineTrace3D_](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#linetrace3d) ROIs. It affects _only visualization_, the intensity measurements will always happen around a circle (up to pixelization rounding).     
Here is an example of the same ROI rendered with sectors number 4, 10, and 20:   

![different sector number](https://katpyxa.info/software/BigTrace/panels/tracing/sectors_render_bw-0.3.6.png)

---- **Wire** mode ----  

**Use anti-aliased lines** selection makes wireframe lines render smoother, so it looks better. It comes at the expense of losing the proper depth information, so it is a bit harder to distinguish, which ROI is in front and which is at the back.

**Distance between curve contours (px)** defines the distance between the pipe's contours along the ROI.   
It can be useful if you want to "look inside ROI".  
Here is the same ROI rendered with the distance of 1, 5, and 20 pixels between contours:   

![contour distance illustration](https://katpyxa.info/software/BigTrace/panels/tracing/wireframe_step_bw-0.3.6.png)

**Plane/cross-section ROI grid step (px):** defines the density of the displayed grid for the [_CrossSection3D_](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#crosssection3d) ROI type. The larger the value, the more sparse the grid.   
Here is an example with the step of 10 (left) and 50 (right) pixels:

![cross-section grid step](https://katpyxa.info/software/BigTrace/panels/tracing/plane_grid.png) 

In short, it allows tuning the "transparency" of the cross-section plane ROI.
 
---- **Surface** mode ----  
 
**ROI surface render type** parameter defines how the ROI is rendered in the "Surface" mode, it is a copy of the [[Panel View/Clip#roi-surface]] choice box.

## Importing ROIs

The dialog under the ![import button](https://katpyxa.info/software/BigTrace/icons/import_ROIs.png) button allows importing of ROIs from external sources.   

At the current moment only import of [_Point3D ROIs_](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#point3d) from [Trackmate](https://imagej.net/plugins/trackmate/) XML files   
produced by executing "_Export tracks to XML file_" command (in the last panel of Trackmate) are supported.   

**NB:** The size and rendering details of the imported ROIs will be defined by the currently selected Group in the **[[Groups]]** box (by default _*undefined*_). 
So we advise you to adjust these settings beforehand.   

The color of imported ROIs can be either selected randomly per track or inherited from the Group settings.  
Imported ROIs names reflect track number and point number within in. The visibility of ROIs from previous/next time points can be adjusted in [the settings](https://github.com/ekatrukha/BigTrace/wiki/Panel-Tracing#roi-render).   
Note that since imported ROIs are just a set of points, track's edges are not rendered.  
 

The 3D dataset rendering happens inside [BigVolumeViewer](https://forum.image.sc/t/bigvolumeviewer-tech-demo/12104) window (or actually its [modified version](https://github.com/ekatrukha/bvv-playground)). It has a lot in common with BDV, including [basic navigation](https://imagej.net/plugins/bdv/#basic-navigation).   

If after loading a dataset all you can see is a black cube, a standard way to proceed is to adjust   
**[[Brightness and color (and opacity)]]** using shortcut **`S`** or using Cards panel with shortcut **`P`**.  
Please, follow the link and read the page if you've never used BigDataViewer before.

Once you see your dataset, to manipulate it in 3D, start with ([similar to BDV](https://imagej.net/plugins/bdv/#basic-navigation)):
*  <img width="10" src="https://upload.wikimedia.org/wikipedia/commons/2/27/LMB_click.svg">**`Left Mouse button`** drag anywhere on the canvas to rotate the view.
*  <img width="10" src="https://upload.wikimedia.org/wikipedia/commons/f/fc/RMB_click.svg">**`Right Mouse button`** drag anywhere on the canvas to translate the view.
* <img width="10" src="https://upload.wikimedia.org/wikipedia/commons/b/b6/Mouse_wheel_activate.svg"> **`Mouse Wheel`** to zoom in and out (holding **`⌃ Ctrl`** makes it slower and holding **`⇧ Shift`** faster).
* **`N`** and **`M`** (or **`[`** and **`]`**) pairs are used to change the current timepoint (in the case of timelapse data present).  

And for the rest (axis rotation, etc), please check the corresponding [BDV documentation](https://imagej.net/plugins/bdv/#basic-navigation).  It is helpful to study navigation shortcuts to browse datasets easily.

Since left/right mouse buttons are reserved for navigation, the majority of additional functionality is implemented by positioning a mouse pointer to a desired space of the viewer and pressing specific keyboard buttons (so they serve as "extra" mouse buttons).

The 3D view is a little bit more overwhelming compared to a single-slice view,  
but there are extra tools available to make navigation easier (see below).

## Zooming in/out, center

By positioning the mouse cursor at the desired area of the canvas and pressing shortcut **`D`**,  
the viewer will **zoom in** to this point.  
To **zoom-out** use the shortcut **`C`**.

![zoom in and out](https://github.com/ekatrukha/BigTrace/assets/779131/ed575244-7de2-4c4e-b1ce-2d338fdbca66)

The shortcut **`C`** can be useful in other cases, when you completely lose the view of your volume, for example. It is used to return "focus" on a currently visible part of the dataset.  

The extent of "zoom-in" is defined by the "_Zoom box volume size_" parameter in the [[Panel View/Clip#zoom-settings]]. If the "_Clip volume when zooming in_" option of [[Panel View/Clip#zoom-settings]] is activated, the plugin performs automatic clipping of the volume to the zoom box (see below). It can be helpful when there is a need to focus on some specific part of the volume.  

![zoom and clip](https://github.com/ekatrukha/BigTrace/assets/779131/7cff90b0-0028-466b-9b7a-a3a9fdf08cb2)

In this video, pressing **`D`** leads to a zoom-and-clip. Shortcut **`X`** removes the clipping and **`C`** centers the dataset in the viewer.   

## Align camera view
In the top right corner of the canvas (by default) a Navigation gizmo (the XYZ axis visualizer) is displayed.   
<img width="96" height="103" alt="axes gizmo" src="https://github.com/user-attachments/assets/8c2b86a8-e2ab-4ceb-a30a-ecfda543262d" />
   
It is used to align the camera view (similar to [Blender](https://docs.blender.org/manual/de/2.83/editors/3dview/navigate/navigation.html#navigation-gizmo)).     
Click on the X, Y, or Z axis letters (or their negative counterparts)   
to direct the scene's selected axis towards the viewer. 

<img width="400" height="325" alt="axes_gizmo" src="https://github.com/user-attachments/assets/454ad5f4-0e01-46a1-ad18-deff62f4e825" />


Additional shortcuts that help to position the dataset to axis planes are:
* button **`1`** - zoom out and align to XY plane;
* button **`2`** - zoom out and align to YZ plane;
* button **`3`** - zoom out and align to XZ plane;

The rest of the display options (rendering method, voxel dimensions/anisotropy, volume clipping) are described   
in detail on the **[[Panel View/Clip]]** page.

After getting familiar with dataset navigation, continue to **[[Creating ROIs]]**.

## Bookmarks

To save a specific location/orientation, you can press **`⇧ Shift`** +  **`B`**, and a short message "set bookmark" will appear. Press a button on a keyboard to assign/bookmark this location. To return to it, first press **`B`** and then the button for the corresponding bookmark.  

### Midi controller support

For tech enthusiasts, or if you have to navigate large volumes a lot, BigTrace supports navigation via [Behringer X-Touch Mini](https://www.google.com/search?q=Behringer+X-Touch+Mini), thanks to [@saalfeldlab](https://github.com/saalfeldlab) [implementation](https://github.com/saalfeldlab/n5-utils).   
Just plug it in via USB **before** starting BigTrace and turn the knobs to see which one is which:


https://github.com/user-attachments/assets/17aa5e6c-144f-4e64-9b05-9153a0818c00




 
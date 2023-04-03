First run _Plugins-> BigTrace X.X.X->Open TIF/BDV(xml) volume_ command to open an image file.

The plugin supports 3D [composite multicolor](https://imagej.net/imaging/color-image-processing#color-composite-images) images/stacks in TIFF or HDF5/XML [BDV](https://imagej.net/plugins/bdv/) format. At the moment (v.0.2.0) time option is not supported yet. 

For images that do not fit into the computer's memory (RAM), it is recommended to first [[Convert large dataset to BDV format]], before opening them in BigTrace.

After choosing a file, the plugin will load the dataset and show two windows: 
* [BigVolumeViewer](https://github.com/ekatrukha/bvv-playground) showing 3D volume rendering of the loaded image and 
* a control panel of BigTrace.

![initial start view of BigTrace](https://katpyxa.info/software/BigTrace/BigTrace_start_v0.0.5.png)

## Navigation  

Let's start with the left (viewer) window. Basic navigation (rotation, zoom, etc) happens using the same interface as BigDataViewer ([here is description](https://imagej.net/plugins/bdv/#basic-navigation)). It is helpful to study navigation interface via link to browse datasets easily. 

Since left/right mouse buttons are reserved for navigation, the majority of additional functionality is implemented by positioning a mouse pointer to a desired space of the viewer and pressing specific keyboard buttons (so they serve as "extra" mouse buttons).  

For example, to use an additional "**zoom-on-click**" function, position a mouse at the desired area of the viewer and press the shortcut <kbd>D</kbd> button.

![zoomin on click](https://katpyxa.info/software/BigTrace/BigTrace_zoominD.gif) 

Additional navigation shortcuts:
* button <kbd>C</kbd> - zoom out and fit dataset to screen
* button <kbd>1</kbd> - zoom out and align XY plane with screen view
* button <kbd>2</kbd> - zoom out and align YZ plane with screen view

Brightness/contrast, as well as LUT of sources (channels), can be adjusted using <kbd>S</kbd> shortcut, as in BDV.  
The first source in the appearing menu is a "dummy", it is used only internally, so just ignore it. 

The plugin will try to read the colors of LUTs and current brightness/contrast values from the opened tif file and display dataset accordingly.

## BigTrace panel
The panel is "free-floating" and can be positioned independently anywhere on a screen.

It is made of multiple tabs. The upper one is: 
### View/Crop tab
![ViewCrop panel](https://katpyxa.info/software/BigTrace/BigTrace_view_crop_v0.0.5.png)

It is kind of self-explanatory. Here you can specify dimensions of voxels, apply some crop to the dataset view (in voxel units), and toggle box/origin of coordinates mark around the image volume.

### Tracing tab

![Tracing tab](https://katpyxa.info/software/BigTrace/BigTrace_tracing_tab_v0.0.5.png)

At the top of the **Tracing** tab you can choose what type of tracings (ROIs) you want to add:
1. ![point button](https://katpyxa.info/software/BigTrace/BigTrace_but_point.png) single point
2. ![button polyline](https://katpyxa.info/software/BigTrace/BigTrace_but_polyline.png) polyline (points, connected by straight segments)
3. ![button semi-auto](https://katpyxa.info/software/BigTrace/BigTrace_but_semiauto.png) semi-auto curve trace

The addition and tracing of ROIs are managed by the following shortcuts/buttons. They are all arranged nearby on the keyboard (like arrow keys or WASD combination in computer games), so we advise keeping left-hand fingers on them.

* <kbd>F</kbd> adds a new point. In _point_ mode just adds a point ROI to the list. In _polyline_ mode, if a polyline ROI is already selected in the list, adds a point to the selected ROI/continues polyline. If nothing is selected, creates new polyline (use <kbd>H</kbd> to deselect). The same in _semi-auto_ curve trace mode (check [[Semi-auto tracing]] page for more details).
* <kbd>G</kbd> in _polyline_ / _semi-auto trace_ mode removes last point added to curve.
* <kbd>H</kbd> deselect ROI/stop tracing (same as button).
* <kbd>Y</kbd> reversed ends of polyline/semi-auto trace ROIs, making another end active.

In the case of multicolor images, which source (channel) is used to make a ROI is determined by **channel** selected in the "Active" drop-down list.

For the rest of (non-obvious) buttons/functions please refer to a separate pages: [[Groups]], [[Semi-auto tracing]] and [[Roi Manager Settings]]. 

### Measure tab


![Measure tab](https://katpyxa.info/software/BigTrace/BigTrace_measuretab_v0.0.5.png)

The **Measure** tab contains a ROI list synchronized with the list at the **Tracing** tab.  

[[Measure Settings]] button on the top right of this panel specifies measurements, which will be performed **only on selected Measure channel**. 

Plot Profile button ![plot profile button](https://katpyxa.info/software/BigTrace/BigTrace_but_line_profile.png) shows intensity profile along polyline/trace ROI.  

**NB:** All current intensity **measurements** (including plot profiles) are performed on ROIs assuming their thickness is **1 voxel**, i.e. only centerline (in spite of ROI appearances).

List of all main shortcuts is shown on the very bottom last tab, more detailed explanation is provided at [[Main shortcuts]] page.
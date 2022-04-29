Upon start plugin will ask to open image file.

Currently (as of v.0.0.4) only 8-bit [composite multicolor](https://imagej.net/imaging/color-image-processing#color-composite-images) images/stacks are supported (without timelapse).

After choosing a file, the plugin will start and show two windows: 
* [BigVolumeViewer](https://forum.image.sc/t/bigvolumeviewer-tech-demo/12104) showing maximum intensity projection of the loaded image and 
* a control panel of BigTrace.

![initial start view of BigTrace](https://katpyxa.info/software/BigTrace/BigTrace_start.png)

## Navigation  

Let's start with the left window. Basic navigation (rotation, zoom, etc) happens using the same interface as BigDataViewer ([here is description](https://imagej.net/plugins/bdv/#basic-navigation)). It is helpful to study shortcuts via link to browse datasets easily. 

Since left/right mouse buttons are reserved for navigation, the majority of additional functionality is implemented by positioning a mouse pointer to a desired space of the viewer and pressing specific keyboard buttons (so they serve as "extra" mouse buttons).  

For example, to use an additional "**zoom-on-click**" function, position a mouse at the desired area of the viewer and press the shortcut <kbd>D</kbd> button.

![zoomin on click](https://katpyxa.info/software/BigTrace/BigTrace_zoominD.gif) 

Additional navigation shortcuts:
* button <kbd>C</kbd> - zoom out and fit dataset to screen
* button <kbd>1</kbd> - zoom out and align XY plane with screen view
* button <kbd>2</kbd> - zoom out and align YZ plane with screen view

Brightness/contrast as well as LUT of sources (channels) can be adjusted using <kbd>S</kbd> shortcut, as in BDV.  
The first source in the appearing menu is a "dummy", used internally, so just ignore it. 

The plugin will try to read colors of LUTs and current brightness/contrast values from the opened tif file and display dataset accordingly.

## BigTrace panel
The panel is "free-floating" and can be positioned independently anywhere on a screen.

It is made of multiple tabs. The upper one is: 
### View/Crop tab
![ViewCrop panel](https://katpyxa.info/software/BigTrace/BigTrace_view_crop.png)

It is kind of self-explanatory. Here you can specify dimensions of voxels, apply some crop to the dataset view, and toggle box/origin of coordinates mark around volume.

### Tracing tab

![Tracing tab](https://katpyxa.info/software/BigTrace/BigTrace_tracing_tab.png)

At the top of the **Tracing** tab you can choose what type of tracings (ROIs) you want to add:
1. ![point button](https://katpyxa.info/software/BigTrace/BigTrace_but_point.png) single point
2. ![button polyline](https://katpyxa.info/software/BigTrace/BigTrace_but_polyline.png) polyline (points, connected by straight segments)
3. ![button semi-auto](https://katpyxa.info/software/BigTrace/BigTrace_but_semiauto.png) semi-auto curve trace

Shortcuts to add 

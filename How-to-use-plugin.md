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
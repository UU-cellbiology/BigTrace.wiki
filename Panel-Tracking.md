If the loaded dataset contains time-lapse data,  
an extra "Tracking" panel will appear with under the 
![tracks](https://github.com/ekatrukha/BigTrace/assets/779131/3bad085c-eab6-4f16-9c5f-dfbaf49c7c23)
 icon.   

![TrackingPanel](https://github.com/ekatrukha/BigTrace/assets/779131/c6b7342c-c59c-4036-bafb-14974106d30a)

## Curve tracking

To start curve tracking over time, first, a starting "seed" ROI needs to be selected in the list,  
and then the train 
![TRAIN](https://github.com/ekatrukha/BigTrace/assets/779131/952bad1a-7d05-45d4-887b-b3fac051b77d) button can be pressed.  

In the appearing dialog, you can specify the time range/time direction of the tracking.  
The "_Search next curve inside_" element offers two options:
ROI bounding box and ROI's shape (more constrained).   
The plugin will interactively search for the ROIs in the next timeframes,  
until it can find the next curve or all frames are processed.  

![tracking_example](https://github.com/ekatrukha/BigTrace/assets/779131/45a5e861-b9d6-484e-9e06-401be4d4b872)

Tracking can be stopped by pressing the "train" button again  
(during the tracking process its icon changes to "stop" square).


### How does the tracking work?   
Starting from the initial "seed" ROI (it must be [PolyLine3D](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#polyline3d) or [LineTrace3D](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#linetrace3d)),   
the plugin will calculate a bounding box around it or a mask of voxels inside the ROI's shape.  
This would be a new "search subvolume".  
Then it will move to the next timeframe and find a maximum intensity voxel  
in this subvolume and run [[one-click tracing]] command on it, generating a new trace.  
Then the process is going to be repeated.  
The plugin will find a "search subvolume" around this new trace ROI, move to the next timeframe, etc.   

This is the first implementation of the tracking algorithm,   
therefore it is relatively simple at this point.  
The _ROI bounding box_ option works better with relatively sparse samples,  
where curves move a lot from frame to frame.  
The "_ROI's shape_" option is better for dense samples with less movement.    

It is important to take into account that ROIs appearance parameters (line thickness)  
will affect the size of the "next frame search subvolume".  
In case of bounding box, its size can be further tweaked by "_Expand ROI box search_" parameter to increase  
(or decrease, given negative values) bounding box in all dimensions by the provided number of voxels.  

The bounding box of an ROI can be visualized by double-clicking  
on its name in the ROI list (given it is activated in [the settings](https://github.com/ekatrukha/BigTrace/wiki/Panel-Tracing/_edit#panel-tracing-settings)). 
 
Performed [[one-click tracing]] will be run with the currently [selected parameters](https://github.com/ekatrukha/BigTrace/wiki/One-click-tracing#settings),  
therefore the settings icon ![settings button](https://katpyxa.info/software/BigTrace/BigTrace_but_settings.png) provides a shortcut to change them.   

Since curve-like ROIs have a direction, i.e. points are organized from a "start" end   
to the "finish" end (marked with a square), the tracking procedure will automatically  
**align** new ROIs. I.e. it will choose "start" and "finish" ends of each new ROI  
so that the vector between the ends is most aligned with the vector between ends of the previous ROI.   

### How the output is organized? 

First, a new ROI [group](https://github.com/ekatrukha/BigTrace/wiki/Groups) is made with the appearance of the "seed" ROI 
and title of a number.     
The "seed" ROI itself is added to it and subsequently all new ROIs.  
This is a temporary workaround to organize "curve tracks".  
ROIs from different groups can be merged in the Group manager.   
When working with "tracks", please, pay attention, multiple ROIs  
from the same time point can be present in the same group,  
and there are no checks/warnings about it.   
The ROIs endpoints alignment procedure (see above) can be applied  
to a user-specified group using **Align** button.  
To color-code ROIs based on time, one can apply LUT using **Color** button.   
 
Bounding boxes around traced ROIs or their straightened versions  
can be exported to tif files using [Extract ROI Box](https://github.com/ekatrukha/BigTrace/wiki/Panel-Measure#extract-roi-box) or [Straighten](https://github.com/ekatrukha/BigTrace/wiki/Panel-Measure#straighten) commands of [[Panel Measure]].  

Extracted tif files will have different sizes, so to join them,
[UnequalTiffs](https://github.com/ekatrukha/UnequalTiffs) plugin can be used.  

If the loaded dataset contains time-lapse data,  
an extra "Tracking" panel will appear with under the 
![tracks](https://github.com/ekatrukha/BigTrace/assets/779131/3bad085c-eab6-4f16-9c5f-dfbaf49c7c23)
 icon.   

![TrackingPanel](https://github.com/ekatrukha/BigTrace/assets/779131/c6b7342c-c59c-4036-bafb-14974106d30a)

## Curve tracking

To start curve tracking over time, first, a starting "seed" ROI needs to be selected in the list,  
and then the train 
![TRAIN](https://github.com/ekatrukha/BigTrace/assets/779131/952bad1a-7d05-45d4-887b-b3fac051b77d) button can be pressed.  

In the appearing dialog, one can specify the time range/time direction of the tracking and ROI box expansion.  
The plugin will interactively search for the ROIs in the next timeframes,  
this process can be stopped by pressing at the "train" button again  
(during the tracking process its icon changes to "stop" square).

### How does the tracking work?   
Starting from the initial "seed" ROI (it must be [PolyLine3D](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#polyline3d) or [LineTrace3D](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#linetrace3d)),   
the plugin will calculate a bounding box around it.  
Then it will move to the next timeframe, find a maximum intensity voxel  
in this bounding box and run [[one-click tracing]] command on it, generating a new trace.  
It will find a bounding box around this new trace ROI, move to the next timeframe, etc.   

It is important to realize, that ROIs appearance parameters (line thickness)  
will affect the size of the bounding box.  
It can be further tweaked by "Expand ROI box search" parameter to increase  
(or decrease, given negative values) bounding box in all dimensions by the provided number of voxels.  

The bounding box of an ROI can be visualized by double-clicking  
on its name in the ROI list (given it is activated in [the settings](https://github.com/ekatrukha/BigTrace/wiki/Panel-Tracing/_edit#panel-tracing-settings)). 
 
Performed [[one-click tracing]] will be run with the currently [selected parameters](https://github.com/ekatrukha/BigTrace/wiki/One-click-tracing#settings),  
therefore the settings icon ![settings button](https://katpyxa.info/software/BigTrace/BigTrace_but_settings.png) provides a shortcut to change them.   

### How the output is organized? 



BigTrace has a one-click tracing mode ![one-click tracing mode icon](https://katpyxa.info/software/BigTrace/BigTrace_but_one-click.png) that tries to find a curve based on one initial point.  
In this mode, selecting a point on the canvas with the **`F`** shortcut initiates a tracing process first in one, and then the other direction:  

![final_one_click](https://github.com/ekatrukha/BigTrace/assets/779131/777281ce-dd23-4bf4-80a6-9ddfab12fb0b)

Until the tracing is finished, the ROI manager is locked, but dataset navigation and zoom in/out shortcuts (**`D`** and **`C`**) are still available. A small box is displayed around active end to highlight the process.   
The parameters of this mode can be adjusted in [the settings](https://github.com/ekatrukha/BigTrace/wiki/Panel-Tracing#tracing) dialog.

As a result, it adds a new [_LineTrace3D_](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#linetrace3d) ROI, that can be further edited/refined using **[[Semi-auto-tracing]]** mode.  

As of version 0.3.2 it is a new "proof-of-concept" feature, we are aware that sometimes it gets confused at the intersections. But it is work in progress, so further improvements are expected. 

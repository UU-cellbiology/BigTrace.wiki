BigTrace has a one-click tracing mode ![one-click tracing mode icon](https://katpyxa.info/software/BigTrace/BigTrace_but_one-click.png) that tries to find a curve based on one initial point.  
In this mode, selecting a point on the canvas with the **`F`** shortcut initiates a tracing process first in one, and then the other direction:  

![final_one_click](https://github.com/ekatrukha/BigTrace/assets/779131/777281ce-dd23-4bf4-80a6-9ddfab12fb0b)

Until the tracing is finished, the ROI manager is locked, but dataset navigation and zoom in/out shortcuts (**`D`** and **`C`**) are still available. The 'one-click' tracing button icon changes to the stop icon and the button can be clicked to interrupt the tracing process. A small box is displayed around the active end to highlight the process.   

As a result, it adds a new [_LineTrace3D_](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#linetrace3d) ROI, that can be further edited/refined using **[[Semi-auto-tracing]]** mode.  
Alternatively, when the ROI is selected, using shortcut **`R`** it is possible to add straight segments at the end of the curve (no tracing is performed). Or delete end segments using shortcut **`G`**.   

If [_LineTrace3D_](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#linetrace3d) ROI is edited and selected, at any moment one can continue tracing from one end using the same shortcut **`F`**.

## Settings

To show the parameters dialog, **double-click** on the ![one-click tracing mode icon](https://katpyxa.info/software/BigTrace/BigTrace_but_one-click.png) icon. 

The first tab shows common [[General tracing parameters]]. The second is specific to the one-click tracing mode.

**Constrain directionality (0-1)** instructs the auto-trace algorithm on how "straight" you expect the curve to be. Higher values correspond to the more straight curves, while lower values allow more bent, flexible curves.  
Decrease it if the trace ends earlier than you expect, and increase it if it is too long.  
In more detail, it is a minimum of a cosine of the angle between the curve's calculated direction in two neighboring voxels. 

**Use intensity threshold** adds an extra constraint to stop the tracing, i.e., it cannot pass through voxels below the **Minimum intensity** value, specified by a user. This option can be helpful in case of "overtracing". 

**Ref points placement (px, >=3)** How often intermediate points (vertices) will be placed in [_LineTrace3D_](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#linetrace3d) during auto-tracing. Smaller values make tracing a bit slower, but they make further ROI editing easier.

**Avoid (mask) existing ROIs** option will stop the current one-click tracing, if it enters the volume of already existing ROIs. This option can be slow and memory-consuming (depending on your dataset size), it is still work in progress.  

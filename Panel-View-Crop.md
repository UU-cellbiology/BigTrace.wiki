The panel under the ![view panel icon](https://katpyxa.info/software/BigTrace/icons/cube_icon.png) icon specifies volumetric dataset internal and rendering parameters:

![View Crop panel](https://katpyxa.info/software/BigTrace/panels/BigTrace_view_crop_v0.2.0.png)

## View

In this sub panel you can toggle:
* show the origin of coordinates ![origin of coordinates icon](https://katpyxa.info/software/BigTrace/icons/orig.png), where each axis is colored according to the icon (X red, Y green, Z blue). Right-handed system is used.
* render a box ![box volume icon](https://katpyxa.info/software/BigTrace/icons/boxvolume.png) around the original volume;
* interface and render settings dialog ![settings icon](https://katpyxa.info/software/BigTrace/icons/settings.png), described in details below.

## Render method

This selection box defines the way the dataset is rendered.  
One can choose between "_Maximum intensity_" projection and "_Volumetric_" rendering.  
"_Volumetric_" here corresponds to the "transparency rendering" or "alpha-blending" ray-casting.   
Alternatively, one can switch between them using shortcut **`P`**  
Here is an example illustrating a difference:  
_Maximum intensity_  

![max int projection](https://katpyxa.info/software/BigTrace/panels/view/max_intensity.png)  
_Volumetric_  
![volumetric rendering](https://katpyxa.info/software/BigTrace/panels/view/render_volume.png)

Each representation has its pros and cons, depending on the dataset.  
Usually, the "_volumetric_" rendering can be tweaked to look better  
using a separate opacity ("**α** range") slider in the [[Brightness and color (and opacity)]] dialog.

## Voxel size

This subpanel specifies the dataset's voxel dimensions and physical units.  
**NB:** Pay attention, all measurement results take these parameters into account. 

## Crop

This subpanel allows dataset cropping by adjusting the range in each axis (**in voxel units, not physical units**).  
The range can be moved by clicking and dragging the middle of the slider.  
**NB:** Pay attention, if a ROI is outside the cropped area, its intensity at this part will be **equal to zero**!   
In the current version (0.2.0) the crop applies to all channels.  
Crop can be reset to the full volume using shortcut **`X`**.

## View Crop panel settings
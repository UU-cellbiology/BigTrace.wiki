The panel under the ![measure icon](https://katpyxa.info/software/BigTrace/icons/measure.png) icon shows options for ROIs measurements and volume extraction:  

![measure panel v.0.3.9](https://github.com/ekatrukha/BigTrace/assets/779131/f8a154d8-1f52-4c7c-b44c-517dd8d462da)

At the center, this panel contains a list of ROIs (it is synchronized/the same as the list at the [[Panel Tracing]]). 

All measurements will be performed using the intensity **taken only from the channel** selected at the **Measure** box.  

If an ROI's volume is outside the data volume, the measurements will ignore that part.  

If there is a [**clipping**](https://github.com/ekatrukha/BigTrace/wiki/Panel-View-Clip#clipping) applied to the dataset, depending on the [settings](https://github.com/ekatrukha/BigTrace/wiki/Panel-Measure#settings) clipped volume's intensity can be ignored.

Button "**Measure**" measures only selected ROI, while "**Measure All**" works with all ROIs in the list.  
The measured parameters are specified in the [settings](https://github.com/ekatrukha/BigTrace/wiki/Panel-Measure#settings) (see below).

## Tools
This subpanel provides extra methods for measurements and volume extraction.

### Plot intensity profile

The ![line profile icon](https://katpyxa.info/software/BigTrace/icons/line_profile.png) button calculates intensity profile along a curve-like ROI ([_Polyline3D_](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#polyline3d) and [_LineTrace3D_](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#linetrace3d)). The curve is sampled with a step equal to the minimum [voxel dimension](https://github.com/ekatrukha/BigTrace/wiki/Panel-View-Clip#voxel-size), so it depends on [[ROI Shape interpolation]]. At each step the average intensity of a circle in a normal plane is calculated. The circle's radius is equal to 0.5*_floor_([_Line thickness_](https://github.com/ekatrukha/BigTrace/wiki/Panel-Tracing#roi-manager)). See below for multiple ROI measurements at once.

### Curve Coalignment
The ![coalignment icon](https://katpyxa.info/software/BigTrace/icons/line_align.png) calculates the "coalignment" of the curve's tangent vectors with a provided reference "orientation" vector. Upon clicking the button in the following dialog one can specify the reference 3D vector:   
![vector dialog](https://katpyxa.info/software/BigTrace/panels/measure/coalignment_vector.png)  
The vector does not have to be normalized, the plugin will do it.  
Again, the curve is sampled with a step equal to the minimum [voxel dimension](https://github.com/ekatrukha/BigTrace/wiki/Panel-View-Clip#voxel-size), so it depends on [[ROI Shape interpolation]].   
The tangent vector at each step is calculated using piece-wise linear interpolation for _Voxel_ and _Smooth_ modes and using spline derivative for _Spline_ (so is more precise). 
The "coalignment" value is basically a cosine between reference and tangent vectors (dot product with normalized vectors). I.e. it is equal to 1 when vectors coalign, 0 if they are perpendicular, and -1 if they are opposite. So the absolute value of this measurement often makes more sense, because it does not depend on the curve direction.

### Plot profile/coalignment output

This toggle button specifies the output of two previous methods: 
* In the ![make plot icon](https://katpyxa.info/software/BigTrace/icons/make_plot.png) "_Make plot, press for file export_" a single ROI's intensity profile/coalignment plot will be shown.
* In the ![file export icon](https://katpyxa.info/software/BigTrace/icons/file_export.png) "_Export to file, press for plot_" mode **all ROIs** would be measured and saved in the _csv_ file. In this case, in addition to intensity/coalignment values, the plugin will output XYZ coordinated of measured position.

### Extract ROI Box

This button ![extract box icon](https://katpyxa.info/software/BigTrace/icons/extract_box.png) extracts a bounding box around the ROI. I.e. it outputs the minimal volume of the dataset that includes the whole ROI. The settings dialog allows you to expand or shrink this box by a defined number of pixels.  
If "_Extract only voxels inside ROI_" option is selected, the intensity of voxels outside of ROI shape will be zeros.  
This can help to remove structures obscuring intensity of ROI.  

Note that the calibration of the extracted image (voxel size) will be equal   
to the current settings of BigTrace, if they are different from the original (saved) image.

### Straighten

This button ![straighten icon](https://katpyxa.info/software/BigTrace/icons/pipe.png) works only with curve-like ROIs ([_Polyline3D_](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#polyline3d) and [_LineTrace3D_](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#linetrace3d)).  
It allows to "straighten" the volume intensity data along the curve by using _rotation minimizing frame (RMF)_.  


For the general RMF intro, check [this link](https://medium.com/intuition/lockdown-geometry-rotation-minimizing-frames-ff373d2f355b), for the academic review, see [this one](https://escholarship.org/content/qt8dk4s1kd/qt8dk4s1kd_noSplash_7431a14a28f28924f957eac9bc404eb3.pdf), and for details of the specific plugin implementation, the end of [Settings](https://github.com/ekatrukha/BigTrace/wiki/Panel-Measure#settings) chapter below.  
  
The curve is sampled with a step equal to the minimum [voxel dimension](https://github.com/ekatrukha/BigTrace/wiki/Panel-View-Clip#voxel-size) and the output volume has the same isotropic voxel size.  
This method depends on [[ROI Shape Interpolation]] (_Spline_ mode recommended) and on the mode of **Intensity Interpolation** (see below in Settings section).  
In the method's dialog window, it is possible to specify axes order or output preferences.  
One can choose if the final volume planes will contain all "_Square_" pixels or "_Round_" (limited by curve thickness).  
Here is a toy dataset example of two spirals with a shift along the main axis:  
![spiral no ROI](https://katpyxa.info/software/BigTrace/panels/measure/spiral_no_ROI.png)  
The cyan curve was traced using [[Semi auto tracing]]:  
![spiral with ROI](https://katpyxa.info/software/BigTrace/panels/measure/spiral_with_ROI.png)  
The result of "straighten" operation:  
![spiral with ROI](https://katpyxa.info/software/BigTrace/panels/measure/spiral_straigntened.png)    

### Split volume

This button ![split volume icon](https://katpyxa.info/software/BigTrace/icons/slice_volume.png) works only with a [cross-section](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#crosssection3d) ROI.   
It produces two new datasets obtained by splitting the original along the selected cross-section ROI. In a dialog, one can choose if the size of these two new will be "_As original_" (and missing part padded with zeros) or "_Tight crop_" (shrink the size to include sliced part).  
Here is an example volume with a cross-section plane ROI before splitting:  
![example before](https://katpyxa.info/software/BigTrace/panels/measure/split_before.png)  
And here it is after, two obtained datasets merged together and colorcoded:  
![example after](https://katpyxa.info/software/BigTrace/panels/measure/split_after.png)  

## Settings

This dialog under the ![settings button](https://katpyxa.info/software/BigTrace/BigTrace_but_settings.png) button specifies, which ROIs' parameters will be measured.

All current **intensity** measurements (including plot profiles) take into account curve ROIs "Line thickness" specified in the [ROI properties](https://github.com/ekatrukha/BigTrace/wiki/Panel-Tracing#roi-manager).  

Measurements results depend on selected [[ROI Shape Interpolation]].  
**NB:** 32-bit images are rescaled to 16-bit using their min and max values.

![Measure settings](https://github.com/user-attachments/assets/4fc066a0-e5a3-4295-8757-7d491e9f5e1d)  


Curve-like ROIs are sampled along their length using a step equal to the minimum [voxel dimension](https://github.com/ekatrukha/BigTrace/wiki/Panel-View-Clip#voxel-size).  

Again intensity measurements will be performed using the intensity **taken only from the channel** selected at the **Measure** box.  

All coordinates/distances/lengths/volumes are measured in [provided space units](https://github.com/ekatrukha/BigTrace/wiki/Panel-View-Clip#voxel-size). 

* _Volume_ - of voxels inside the ROI's shape (depends on [[ROI Shape interpolation]]);
* _Length_ - ROI length (depends on [[ROI Shape interpolation]]);
* _Mean intensity_ - average intensity of voxels inside ROI (for curves depends on both Shape interpolation). For _Point3D_ ROI it is calculated among voxels inside the sphere of _Point size_ diameter; 
* _SD intensity_ - standard deviation of the intensity of voxels inside an ROI. 
* _Mean linear intensity_ - average intensity along ROI. It is valid only for curve-like ROI and depends on both _Shape_ and _Intensity interpolation_.  It represents an average intensity at 
   * For _Point3D_ ROI calculated among voxels inside the sphere of _Point size_ diameter. 
   * For curve-like ROIs first an average intensity of a circle in the normal plane is calculated at each sampling step (see more [here](https://github.com/ekatrukha/BigTrace/wiki/ROI-shape-interpolation#sampling-voxels-intensity-for-the-curve-like-rois)). The circle's radius is equal to 0.5*_floor_(_Line thickness_). Then the mean of these values is reported.
* _SD intensity_ - standard deviation of the intensity along a ROI. For point ROI it is an SD of voxels inside the sphere. For the curve-like ROIs it is SD of average values in normal planes;
* _Distance between ends_ - the distance between endpoints of a curve;
* _Straightness_ - the ratio of the distance between endpoints to total curve length (depends on ROI Shape interpolation);
* _Ends coordinates_ - XYZ coordinates of curve's endpoints in space units;
* _End-end direction_ - normalized vector (length equals one) of vector difference between endpoints;

If **Ignore clipped volume** option is selected, all measurements will be ignored (or equal to zero for measurements using profile).

**Intensity interpolation** parameter specifies the interpolation scheme for points outside of voxels' centers. There are three options, listed below by increasing the precision and decreasing speed:
- [Nearest Neighbor](https://en.wikipedia.org/wiki/Nearest-neighbor_interpolation);
- [Linear](https://en.wikipedia.org/wiki/Linear_interpolation);
- [Lanczos](https://en.wikipedia.org/wiki/Lanczos_resampling).   


This setting will affect intensity measurements and "straighten" results.   
  
**[[Roi Shape Interpolation]]** parameter provides a choice between _Voxel_ coarse-grained, _Smooth_ or _Spline_ ROI shape models (last two are controlled by the smoothing window parameter below). These settings control both the appearance and measurements of ROIs and are synchronized with the same values in the [Tracing tab/ROI Render settings](https://github.com/ekatrukha/BigTrace/wiki/Panel-Tracing#roi-render). For implementation details, refer to the [[ROI shape interpolation]] page.

**Smoothing window/spline points (points)** is the same synchronized parameter as in [ROI render](https://github.com/ekatrukha/BigTrace/wiki/Panel-Tracing#roi-render). It defines a window for smoothing of line traces ([LineTrace3D](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#linetrace3d)) in Smooth mode and positioning of nodes for the spline fitting (in a Spline mode). In short, the larger the value, the more smooth the trace will be. See link above for more details on the procedure.

**Rotation minimizing frame** this parameter specifies how the 3D pipe backbone is built along a curve-like ROI. The curve itself defines only a tangent vector at each point, but to build a consistent set of pipe contours around each point, one needs to define a perpendicular plane with normal and binormal vectors. The rotation of normal vectors in adjacent planes expected be minimal. In the current implementation this requirement is achieved by either using the method described in this [Wang et al 2008](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/Computation-of-rotation-minimizing-frames.pdf) paper or using [approach suggested at StackExchange discussion](https://math.stackexchange.com/a/3929639/1162581).  
Curve-like ROIs render depends on this parameter and it is auto-updated to illustrate differences (usually pretty small between the two methods). It is used in the [straighten method](https://github.com/ekatrukha/BigTrace/wiki/Panel-Measure#straighten) to sample intensity values at the normal planes along the curve.



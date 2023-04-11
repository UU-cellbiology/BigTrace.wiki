The panel under the ![measure icon](https://katpyxa.info/software/BigTrace/icons/measure.png) icon shows options for ROIs measurements and volume extraction:  

![measure panel](https://katpyxa.info/software/BigTrace/panels/BigTrace_measure_v0.2.0.png)

At the center, this panel contains a list of ROIs (it is synchronized/the same as the list at the [[Panel Tracing]]). 

All measurements will be performed using the intensity **taken only from the channel** selected at the **Measure** box.  

Button "**Measure**" measures only selected ROI, while "**Measure All**" works with all ROIs in the list.  
The measured parameters are specified in the [settings](https://github.com/ekatrukha/BigTrace/wiki/Panel-Measure#settings) (see below).

## Settings

This dialog under the ![settings button](https://katpyxa.info/software/BigTrace/BigTrace_but_settings.png) button specifies, which ROIs' parameters will be measured.

All current intensity **measurements** (including plot profiles) are performed on ROIs assuming their thickness is **1 voxel**, i.e. only centerline (in spite of ROI appearances).
Measurements results depend on selected [[ROI Shape Interpolation]].
Note, that 32-bit images are rescaled to 16-bit using their min and max values.

![Measure settings](https://katpyxa.info/software/BigTrace/BigTrace_measure_settings_v0.0.5.png)

All coordinates/distances/lengths are measured in [provided space units](https://github.com/ekatrukha/BigTrace/wiki/How-to-use-plugin#viewcrop-tab).

* _Length_ - ROI length (depends on [[ROI Shape interpolation]]);
* _Distance between ends_ - the distance between endpoints;
* _Mean intensity_ - average intensity along ROI (depends on both Shape and Intensity interpolation);
* _SD intensity_ - standard deviation of the intensity along ROI (depends on both Shape and Intensity interpolation);
* _Straightness_ - the ratio of the distance between endpoints to total length (depends on ROI Shape interpolation);
* _Ends coordinates_ - XYZ coordinates of endpoints in space units;
* _End-end direction_ - normalized vector (length equals one) of vector difference between endpoints;

**Intensity interpolation** parameter specifies the interpolation scheme for points outside of voxels' centers (used in case of _Subvoxel_ shape, see below). 

**[[Roi Shape Interpolation]]** parameter provides a choice between _Voxel_ coarse-grained or _Subvoxel_ smooth ROI shape models (controlled by smoothing window parameter below). These settings control both the appearance and measurements of ROIs and are synchronized with the same values in the [Tracing tab/ROI Render settings](https://github.com/ekatrukha/BigTrace/wiki/Panel-Tracing#roi-render). For implementation details, refer to the [[ROI shape interpolation]] page.


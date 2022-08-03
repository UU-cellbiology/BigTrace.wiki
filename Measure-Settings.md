This dialog can be launched by ![settings button](https://katpyxa.info/software/BigTrace/BigTrace_but_settings.png) button at the top right part of the Measure tab.

**NB:** All current intensity **measurements** (including plot profiles) are performed on ROIs assuming their thickness is **1 voxel**, i.e. only centerline (in spite of ROI appearances).

![Measure settings](https://katpyxa.info/software/BigTrace/BigTrace_measure_settings.png)

All coordinates/distances/lengths are measured in [provided space units](https://github.com/ekatrukha/BigTrace/wiki/How-to-use-plugin#viewcrop-tab).

* _Length_ - ROI length (depends on ROI Shape interpolation);
* _Distance between ends_ - the distance between endpoints;
* _Mean intensity_ - average intensity along ROI (depends on both Shape and Intensity interpolation);
* _SD intensity_ - standard deviation of the intensity along ROI (depends on both Shape and Intensity interpolation);
* _Straightness_ - the ratio of the distance between endpoints to total length (depends on ROI Shape interpolation);
* _Ends coordinates_ - XYZ coordinates of endpoints in space units;
* _End-end direction_ - normalized vector (length equals one) of vector difference between endpoints;

**Intensity interpolation** parameter specifies the interpolation scheme for points outside of voxels' centers. 
**Roi Shape Interpolation**

**NB:** Note, that 32-bit images are rescaled to 16-bit using their min and max values.
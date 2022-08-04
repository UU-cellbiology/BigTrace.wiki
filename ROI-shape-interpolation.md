The loaded analyzed image (volume) consists of discrete blocks, called voxels (3D pixels). So it is basically a grid in XYZ space.     
When the plugin creates ROIs, their defining shape points are specified and [stored](https://github.com/ekatrukha/BigTrace/wiki/File-format) with precision of this grid.   
Basically, each point could be positioned only at the center of the grid's voxel cell.  
But for visualization and analysis sometimes it is better to treat ROIs as more continuous or smooth shapes.  
Therefore there are two main modes of ROI shape interpolation in the plugin: **voxel** (grid level) and **subvoxel** (continuous/smooth).   
This page describes details of this interpolation for each type of ROI.

### Point ROI

Since it is just one point, its coordinates always belong to some voxel, and no interpolation is necessary.  
It is independent of interpolation mode, results would always be the same.   
Note, again, that currently measurements will ignore point size/radius and provide intensity measurements only at its center.

### Polyline ROI


Settings in this tab define parameters for [[Semi auto tracing]], [[One-click tracing]] and [[Full auto tracing]] modes.  
It appears as a separate "Tracing" tab in the corresponding settings dialogs.  

<img width="487" height="379" alt="tracing_options" src="https://github.com/user-attachments/assets/dd7d9df5-9bec-4fd8-8e3b-617c14778e48" />

**Curve thickness along axes** parameters specify the approximate thickness of curves of interest in each dimension. It is defined **in pixels** (or voxels), but the dialog also shows recalculated dimensional values.  
A good estimate for these values can be made by plotting the intensity profile perpendicular to a curve in XY and XZ/YZ planes (after removing calibration, i.e., in voxels/pixels) and fitting it with the Gaussian function. SD of this Gaussian is the value that is needed.  

Alternatively, one can look at the rendered [TraceBox](https://github.com/ekatrukha/BigTrace/wiki/Semi-auto-tracing) volume; if the TraceBox view of the curves looks too thin or they appear very dotty, it is recommended to increase these values.

Since its value is in pixels/voxels, you need to take into account voxel anisotropy (the difference between pixel width/height and depth).  
For example, if your curve looks like it has the same diameter in X, Y, and Z, but the voxel depth is 3 times larger than the voxel width/height, then the curve thickness in Z should be 3 times smaller than X and Y.    

In practice, it is an SD of Gaussian Derivative convolution filters for each dimension used to calculate the Hessian matrix.

**Set ROI diameter N X MAX/AVG/MIN of all SDs** overrides ROI thickness specified in the current active [[Groups]] selection for the mentioned above tracing modes and sets it to the selected values. The updatable caption below this field shows the calculated diameter/thickness in voxels and dimensional units.  

**Downsample data for large thickness** checkbox controls the "downsampled data" option.  
It is recommended to use it when one of the SDs is above ~4 pixels. For large curve thickness, one-click, full auto and semi-auto tracing will run on a block-averaged, coarser grid, so the filters stay small and tracing is faster. The resulting traces are in full-resolution coordinates.   
This option usually improves [[one click tracing]] results. Since one-click 3D centerline following [works](https://github.com/UU-cellbiology/BigTrace/wiki/One-click-tracing#how-does-it-work) in a one-voxel neighborhood, large curve thickness can cause it to be "lost" inside a curve. Especially if the curve profile is not precisely Gaussian, or it is hollow. Downsampling allows "one-click" to remain on the central path.  

**Trace only clipped volume** checkbox decides, in case of the clip applied to a dataset, whether the tracing will continue outside the clipped volume.
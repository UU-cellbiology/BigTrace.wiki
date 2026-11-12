## 1.0.0

Major update, some breaking changes:

**all tracings**
- added "Downsample for large thickness" mode, useful for large curve thickness (tracing SD parameters) values. In this mode, tracing is performed on the downscaled image data. For thick structures, it becomes faster and more precise (especially if they are hollow);
- to configure it, added `btSetTracingParams` macro function; it also defines whether tracing should be performed only in the clipped volume;
- added info message to use it if one of the sigmas is larger than 4.0;
- added auto-updated value in units to the "Curve thickness" parameters dialog;
- added auto-updated value in units to the "Set radius" parameters dialog.

**one-click tracing**
- added the "stiffness" or tracing history mode. It defines an extra orientation vector that keeps the "memory" of the curve direction during tracing. Larger values mean less deviation or "curve bending";
- to configure this option, a new `btSetOneClickStiffness` macro function is added;
- added a "detect crossings (junctions)" mode, which detects potential crossings and "coasts" through them using the last orientation vector and its steering filter convolution with the image data;
- added macro function `btSetOneClickJunctions` to control it;
- added "bridge gaps" mode for discontinuous, punctated lines;
- added macro function `btSetOneClickGapBridge` to control it;
- added "recover at kinks" mode to handle orientation vector jumps;
- added corresponding `btSetOneClickKinkRecovery` macro function;
- added angle value in degrees for the directionality constraint in the dialog.

**full-auto trace**
- in full auto-trace mode, the ROI render update happens only when the curve's endpoints are reached;
- optimized full auto-trace mask marking/searching;
- in "detect crossings mode", when a new initial tracing point is selected, it is tested for being a junction, and if yes, the start is moved to the highest Hessian response at 4 sigma distance;
- coasting through junctions ignores the "already traced" mask. At the end of coasting, the mask checking is on again. If there is an end of another line trace at the same timepoint there with a similar orientation, the traces are merged;
- added an option to "start tracing only inside clipped volume";
- added an option to specify minimum length in units, not voxels;
- added an option to stop tracing if N curves were added;
- to configure these options, a new `btSetFullAutoTraceParameters` macro command is added;

**other**

- added an option to scale ROIs;
- added `btScaleROIs` macro function;
- added `btRemoveROI` macro function;
- added `btSetClippingLimit` macro function (per axis);
- optimized mesh generation for the curves, adjusting unique vertices array;
- optimized interval calculations for exporting uncoiled animation;
- made `ExtractROIBox`, `SplitVolumePlane` and `StraightenCurve` functions generate disk-cached output, suitable when extracted images are large;
- added an option to export `ExtractROIBox` and clipped part to BDV XML/HDF5, so now the position of extracted subvolume is preserved;
- large restructuring of the code dealing with GUI (making separate panel classes, shortening `RoiManager3D`-related code, making new packages);
- changed the way ROIs addidion/deletion is handled in EDT;
- making a new single `BigTraceBGTask` class for all background processes;
- added an option to toggle axis gizmo rendering in animations (before it was always on);
- detection of lattice light sheet LLS files happens now by checking if filename (or path) contains "LLS" in it;
- version bump for `scijava pom` (45.0.0), `bvv-playground` (0.6.3) and `bigdataviewer-image-loaders` (0.23.3) libraries;

## 0.9.2

- changed DOI link to general/latest;
- fixed "Add ROI" function;
- updated to `bvv-playground-0.5.7`.

## 0.9.1

- updated to `bvv-playground-0.5.6`;
- added midi controller navigation support;
- fixed Swing concurrency for auto trace mode;
- removed update site announcement;

## 0.9.0

Major update, macros/UI rework, and ROI appearance.

- implemented proper transparency rendering for ROIs (using wOIT, should work now);
- new **macro** functions `btSetMeasurements`, `btMeasureAndSave`, `btOpenNext`, `btSetDisplayRangeGamma`, `btSetAlphaRangeGamma`;
- macro framework re-write, based on a separate thread with `CompletableFuture`; 
- updated macro functions to work with groovy scripting;
- added examples of batch processing in IJ macro and groovy script;
- added axis gizmo overlay;
- remapped zoom-in and out to the mouse wheel;
- update to `bvv-playground 0.5.5`, so fixed errors with thin mesh depth render;
- changed file save dialogs to properly reflect the path;
- renamed `viewer` to `bvvViewer` in main class;
- changed bvv control to `bvvHandle`;
- reverted transform interpolation to `imglib2` version;
- added check on the number of vertices in ROI for the batch "straighten" command;
- restore stored volume lighting type render on startup;
- add options to hide multibox and scalebar;
- fixed multibox and scalebar in animation render.

## 0.8.5

- fixed full auto trace call from macro blocking further commands;
- tweaked path parameters to load via BioFormats;

## 0.8.4

- re-wrote animation player to be based on `swing.Timer`, rather than async;
- fixed animation rendering pause/screen update resize.

## 0.8.3

- more corrections/bug fixes to avoid the concurrency lock in macro mode;

## 0.8.2

- fixed (broken since `0.7.0`) macro commands concurrency lock;
- fixed "Edit" action/button for the key frame animation;


## 0.8.1

- changed `resources` folder names for icons and shaders to avoid conflicts with [BVB](https://github.com/UU-cellbiology/bigvolumebrowser);

## 0.8.0

- option to lazy load tif files (activated by default);
- support 32-bit images without conversion to 16-bit (the range changed, so this release is breaking);
- allow simultaneous multiple BigTrace instances without interfering with each other;
- bump scijava pom to 42.0.0 and bvv-playground to 0.5.2;
- added different lighting modes for the volumetric rendering mode;
- min intensity parameter in [auto trace](https://github.com/UU-cellbiology/BigTrace/wiki/Full-auto-tracing) is `double` now instead of `int`;
- add "trace only current timepoint" option for the full auto trace settings dialog;
- changed how affine transforms are interpolated for animation/UI (so no extra rotation now);
- fixed folder chooser dialog issue on Mac (in animation settings);

## 0.7.0

Major update, full auto trace, new macro function, memory leak fix.

- added full auto-tracing mode (thanks to Aafke Gros [aafkegros](https://github.com/aafkegros) contribution);
- added a possibility to apply the existing ROIs volume mask during one-click tracing;
- added a possibility to apply the existing ROIs volume mask during curve tracking (still experimental);
- added an option to set ROI thickness depending on the tracing parameters;
- added macro function for saving ROIs;
- added macro functions to set parameters and run full auto trace;
- fixed macro logic and optional parameters;
- added "full screen" button and possibility to start in full screen mode;
- fixed GPU memory leaks for tracebox, clipbox, and LineTrace ROIs;
- fixed Zeiss LLS clipping and added extra detection;
- changed the way spline interpolation works, now it falls to linear interpolation if there are only two points;
- changed how spline arclength reparametrization works, this is a potentially breaking change;
- ROI names in case of time-lapse data now have a timepoint prefix (partially addressing [#15](https://github.com/ekatrukha/BigTrace/issues/15) );
- fixed output voxel size in the "Extract clipped area" function;

## 0.6.0

- fixed loading of Imaris multi-res, reported [here](https://forum.image.sc/t/bdv-imaris-files/90715/7);
- switched to bvv-playground 0.4.0, imglib-mesh 1.1.0 (in pom), bdv-imgloaders 0.10.0;
- RangeSlider implementation independent from jide-oss (bvvpg version bump);
- minor refactor to imglib v7 methods;

## 0.5.2

- updated to FIJI pom version 40.0.0;
- changed volume rotation to "3D Viewer" style, hopefully more user-friendly;

## 0.5.1

- added export of interpolated traces to CSV and [SWC](https://swc-specification.readthedocs.io/en/latest/swc.html) (tested, compatible with [SNT](https://imagej.net/plugins/snt/));
- added "save/load" view buttons, saving current BT settings and sources view properties;
- added auto-detection of saved view file on startup;
- added Intensity and Roi Interpolation settings to the ROI file;
- added "cancel/stop" button for one-click tracing;
- updated to bvv-playground 0.3.3, jide-oss 3.7.15 and flatlaf jide oss 3.0;
- added an option to choose a background color;
- option to color-code all ROIs from a group using user-supplied LUT;
- CrossSection ROI render shader fixed;
- improved detection of Zeiss LLS7 datasets.


## 0.5.0

Major update, imglib2-mesh, anti-aliasing and animation

**imglib2-mesh**
- switched to [imglib2-mesh](https://github.com/imglib/imglib2-mesh), that working directly with voxels inside ROIs;
- in the [extract ROI box](https://github.com/ekatrukha/BigTrace/wiki/Panel-Measure#extract-roi-box) method now it is possible to extract only voxels inside the ROI shape;
- former _Mean_ and _SD Intensity_ measurements are renamed to _Mean Linear (SD) Intensity_ and calculated only for curve ROIs;
- current values of _Mean_ and _SD intensities_ calculated over the voxels inside the ROI shape;
- added _Integrated Intensity_ measurement over voxels inside ROI;
- added _Volume_ measurement, as part of ROI that is inside the data volume;
- in the [measurements setting](https://github.com/ekatrukha/BigTrace/wiki/Panel-Measure#settings) one can choose to ignore clipped volume;
- introduced `getSingle3DVolumeCursor` ROI function, providing an iterator over voxels inside ROI;
- changed [Point3D](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#point3d) intensity measurements using `EllipsoidNeighborhood` to account for anisotropic voxel size;
- a search for the next curve inside the ROI's shape (and not in the bounding box) is now a new option for the [tracking](https://github.com/ekatrukha/BigTrace/wiki/Panel-Tracking);

**anti-aliasing**
- implemented rendering of anti-aliased 3D lines in OpenGL shader, following [this book recipe](https://www.labri.fr/perso/nrougier/python-opengl/#d-lines). Some tweaks had to be added (xyz to check uv + blunt ends);
- the box around the volume and axis origin is now rendered with it;
- there is an option for curved ROIs wire shape to be rendered with anti-aliasing in the settings;
- since it uses transparency, we need to adjust the rendering order;

**animation**

- new Animation panel with the following features;
- create keyframe animation;
- generate curve ROI gradual "straightening" volumes animations and save them as TIF or BDV HDF5;

other
- for the [tracking](https://github.com/ekatrukha/BigTrace/wiki/Panel-Tracking), corrected behaviour for multi-color datasets;
- new additional option in the [Straighten](https://github.com/ekatrukha/BigTrace/wiki/Panel-Measure#straighten) command to output round shapes. The [corresponding macro command](https://github.com/ekatrukha/BigTrace/wiki/Macros#extbtstraighten-integer-naxis-string-soutputfolder) received an extra parameter;
- added checking/error message for 3D when loading TIF files;
- removed channel ranges reading for 32-bit ImageJ images, since they are re-normalized to 16-bit anyway;

## 0.4.1

- fixed an error of [Straighten](https://github.com/ekatrukha/BigTrace/wiki/Panel-Measure#straighten) function in case some of the ROIs have only one vertex;
- added methods to set [[ROI shape interpolation]] and [Intensity interpolation](https://github.com/ekatrukha/BigTrace/wiki/Panel-Measure#settings) in [[macros]]; 

## 0.4.0

Major update: time tracking addition

- added a new **Tracking** panel to track curves over time (appears only with timelapse datasets);
- added a button to align ROI end-to-end direction in the same group;
- added optional user-provided intensity threshold termination of [[one click tracing]];
- intensity measurements outside of the volume are now ignored, rather than padded with zeros;
- added ROI's point size and line thickness to the measurements Results table;
- fixed initial snapping of tracing point to the largest local saliency value (now inside the volume);
- fixed concurrency render problem for [[one click tracing]] mode ROI visualization, any render type is possible now;
- added a shortcut to delete selected ROI using "Delete" key;
- added **macro** function to load ROIs;
- added **macro** function to export straightened ROIs;
- added **macro** function to close BigTrace;
- added a button to store default settings for the *undefined* Group;
- added a button to merge Groups in Groups Manager;
- storage of active ROI colors is enabled;
- moved actions to a separate class;
- switched to bvv-playground v.0.2.1, so now can use **LUTs** to display volume data;
- fixed a bug of wrong image calibration data in the Export ROI box function;
- fixed a bug with a IJ.prefs storage of extended click volume around the ROI parameter;
- changed parallelization for TraceBox a bit;
- updated some generics handling;

## 0.3.9

- new option: a user can select the output axis along the curve in the output of [Straighten](https://github.com/ekatrukha/BigTrace/wiki/Panel-Measure#straighten) command; 
- there is an option now to clip the volume around ROI when double-clicking on it in the ROI list/manager;
- added feature to continue [[one click tracing]] of the selected LineTrace ROI the **`F`** shortcut;
- for [[one click tracing]] mode ROI visualization is always performed in WIRE mode now, since somehow SURFACE takes too much time to compute and sometimes breaks the plugin (need to figure out why, but most probably it is a concurrency issue);
- added feature to extend LineTrace ROI with a straight segment (shortcut **`R`**) in [[one click tracing]] mode;
- after running the initial [[one click tracing]], ROI is automatically deselected;
- fixed a bug with vertex location after clicking in volumetric rendering mode of multichannel data; 
- changed to [bvv-playground](https://github.com/UU-cellbiology/bvv-playground) distribution via [scijava maven](https://maven.scijava.org/#nexus-search;gav~nl.uu.science.cellbiology~bvv-playground~~~) with the help from [@ctrueden](https://github.com/ctrueden);
- updated and cleaned up pom a bit.

## 0.3.8

- added possibility to extract bounding box around ROI.

## 0.3.7

- vertex/click point selection in _Volumetric_ rendering mode is now different (compared to _Max Intensity_) and depends on opacity/rendering settings for the dataset. It selects the closest to the viewer point with opaqueness ~1 (and looks locally for the maximum intensity);
- related to this: new, faster algorithm is now used to find a vertex in _Max Intensity_ mode; 
- PointSize equal to zero now makes point ROIs invisible;
- redesigned UI a bit, optimized shader changes;
- new additional options for silhouette surface rendering mode (transparent and front culling); 
- added option to clip ROIs, not only volume;
- changed "Crop" name to "Clipping" everywhere (incl bvv-playground), as a more precise term.

## 0.3.6

- ROI's surface rendering is performed using mesh now, so a variety of lighting became available: plain, diffuse, shiny, silhouette;
- Cross-section (plane) ROI render a bit tweaked to fit these new renders;
- changed the alignment of elements in different settings dialogs;
- moved tracing settings from the RoiManager settings dialog to separate dialogs for semi-auto and one-click. They are invoked by double-clicking corresponding icons now; 
- updated to bigdataviewer-image-loaders v.0.6.4, thanks to [@NicoKiaru](https://github.com/NicoKiaru) a lot of unnecessary IO code is removed (loading 8-bit images to BVV as 16-bit).

## 0.3.5

- added check for self-intersection during "one-click" tracing to avoid infinite circular tracing;
- adjusted initial canvas render settings a bit;
- added ROI and intensity interpolation settings to Straighten and Crop extraction dialogs.

## 0.3.4

- added lazy loading of BioFormats using [bigdataviewer-image-loaders](https://github.com/BIOP/bigdataviewer-image-loaders);
- switched to [bvv-playground v.0.1.2](https://github.com/ekatrukha/bvv-playground/releases/tag/bvv-playground-0.1.2) that allows to apply transform to 'crop' function;
- added 'on-the-fly' data deskew of [Zeiss LLS7](https://www.zeiss.com/microscopy/en/products/light-microscopes/light-sheet-microscopes/lattice-lightsheet-7.html) CZI files;
- as a plug, wrote modified methods from bigdataviewer-image-loaders (in a pretty ugly way) to load 8-bit data as 16-bit, since BVV supports only 16-bit texture;
- added possibility to [Streighten](https://github.com/ekatrukha/BigTrace/wiki/Panel-Measure#straighten) all visible curve ROIs and save results as TIF files;
- added possibility to show CropBox and extract cropped volume;
- double-click on the ROI list makes the viewer focus on the clicked ROI volume;
- added time point to the measurements Results table;
- the last added vertex for all ROIs (except Point3D) is now displayed with a square around the point;
- some interface adjustments, mostly auto-expanded ROI list.


## 0.3.3

- switched to [bvv-playground v.0.1.1](https://github.com/ekatrukha/bvv-playground/releases/tag/bvv-playground-0.1.1), updated to bvv [v.0.3.3](https://github.com/bigdataviewer/bigvolumeviewer-core/tree/60fe3d0595f1a68dd45f85e216f09b369eaa165d);
- minor code refactoring;
- for timelapse datasets "current point" now shows ROI only at the current timepoint.
 

## 0.3.2

- added "**one-click tracing**", so far initial, "proof-of-concept" version;
- In "semi-auto" trace mode initial user click of the user (around intensity maximum) is further refined by finding the local maximum in the saliency (TraceBox) space;
- Fixed a bug of "on-screen" ROI selection in case some of the curves have only one vertex; 
- Deleting a segment of LineTrace3D ROI is now possible without entering TraceBox mode;

## 0.3.1

Bug fix: conversion from float to unsignedbyte for "trace vectors" changed for the new version of imglib2 (now 6.1.0).

## 0.3.0
Major update: time addition
- added the possibility of loading imaging data containing a time dimension;
- each ROI is now assigned to a specific time point/frame. It can be changed  in the ROI settings;
- ROI save _csv_ format slightly changed;
- ROIs are now measured at specific time points;
- straighten curve command works on timelapse data;
- split volume across the plane ROI command works on timelapse data;
- added import of Point3D ROIs from [Trackmate](https://imagej.net/plugins/trackmate/) XML files;
- added possibility to see ROIs from previous or future time frames with adjusted transparency;

Other changes:
- for Point3D ROI added the possibility to render it as a circle (in outline/wire modes), not as a disk;

## 0.2.1
- fixed a bug when the very last segment of curve-like ROI was not removed from the scene;
- finally fixed _Point3D_ shader for the proper scale and window aspect ratio;
- added intensity/SD measurements for _Point3D_ ROI (sphere of 0.5*_floor_(_Point size_) radius);

## 0.2.0
Major update concerning curves' shape interpolation and measurements:

- line profile and intensity measurements now take into account "curve thickness" parameter;
- new **shortcut** "**select ROI by clicking on the volume**" with **E**; 
- added **Spline** [interpolation](https://github.com/ekatrukha/BigTrace/blob/main/src/main/java/bigtrace/geometry/SplineCurve3D.java) option and resampling along the arclength;
- added a "**straighten curve**" option to extract the volume along a curve (using RMF);
- rewrote generation of contours built around curves using "[rotation minimizing frame](https://math.stackexchange.com/questions/2843307/getting-consistent-normals-along-a-3d-bezier-curve)" (RMF). Implemented two methods for that [Wang et al 2008](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/Computation-of-rotation-minimizing-frames.pdf) and experimental;
- Line profile intensity/coalignment measurements are now done based on resampling the original curve with a step of the smallest voxel dimension (depending on shape interpolation);
- now line resampling in voxel/smooth modes happens based on "honest" [linear interpolation](https://github.com/ekatrukha/BigTrace/blob/main/src/main/java/bigtrace/geometry/LinearInterpolation.java);
- displayed curve-like ROIs' thickness is now independent of voxel anisotropy. It is measured in **smallest voxel size** units;

Other changes:
- ROI and line profile measurements are running in a separate thread now;
- joined many common _PolyLine3D_ and _LineTrace3D_ functions to _AbstractCurve3D_ class;
- renamed _Subvoxel_ mode to _Smooth_;
- for linear intensity interpolation now _ClampingNLinearInterpolatorFactory_ is used;
- option to specify the distance between curve's pipe contours in wireframe render mode; 
- added automatic dataset centering in the 3D view window upon voxel size change;
- added more digits to the voxel size panel;
- separated construction of cylindrical pipe's contours around polyline to _geometry.Pipe3D_ class;
- refactored _VisPolyLineScaled_ module, hopefully, now it is easier to read and it is better organized;
- _VisPolyLineScaled_ now requires tangents at point locations;
- immediate update of ROIs render on interpolation settings change;
- changed icons for Line Profile and measurements export;
- changed visualization of _LineTrace3D_ to one continuous segment.

## 0.1.4
- added a possibility to export "Line profile" and "Coalignment" measurements of all ROIs to a csv file;
- added "Coalignment" measurement, i.e. angle between a specified direction vector and all filament's points;
- added the name of the ROI Group to the measurements table;
- added adjustable parameters for the BVV rendering in the start menu and "View/Crop" options;
- adjusted Brightness/alpha settings of TraceBox are preserved during tracing;
- the same brightness/alpha preservation also works now for the tracing channel;
- added animation transition time as a configurable parameter.

## 0.1.3
bug fix
- floating point decimator in the voxel size is now permanently dot and does not depend on the system settings.

## 0.1.2
bug fixes
- initial scaling transform of the volume is fixed;
- brightness dialog spinners range is checked;

## 0.1.1

- fixed initial values of "brightness" sliders to be equal to internally specified by the plugin;

## 0.1.0
Major update. Moved to a modified version of [BVV](https://github.com/ekatrukha/bvv-playground), which allowed:
- much faster crop without lag (now in shaders);
- new "brightness and color" dialog;
- possibility to switch from "max intensity" to "volumetric" rendering (shortcut **P**);
- first extra "dummy" channel is now removed (so hopefully, less confusion);

Other changes:
- works with **BigDataViewer XML/HDF5** files;
- changed initial volume orientation (transform) at the start;
- made a separate "Settings" button for the navigation panel;
- some new parameters there: animation speed, mouse snap area;
- added "**Zoom and crop**" option;
- added "**remove crop**" shortcut **X**;
- added shortcut **3** for XZ view;
- XY, YZ, XZ views/shortcuts now work on cropped and TraceBox views;
- shrank and moved up "Voxel size" panel;
- added **Cross-Section ROI** (or Plane) and possibility use it to slice volume in two;
- added _AbstractRoi3D_ class and moved many common methods there;
- fixed decimal separator issue with opacity value in the settings;
 
## 0.0.5
Major update
- "**Measure**" tab is added, including curve characteristics measurement settings and "**Plot Profile**" button;
- added a general smoothing parameter for displaying and measuring shapes (size of moving average window);  
- added **16- and 32-bit TIF images support**. For now, 32-bit just gets rescaled using min and max to 16-bit, so measurements give these rescaled results;
- in "trace mode" added **V** shortcut that starts a new trace;
- added voxel dimension to ROIs file, plus it scales the dataset accordingly when ROI file is loaded (thanks to Oane Gros feedback);
- exception caused by the addition of the point with the exact coordinates in Polyline mode is fixed (thanks to Oane Gros feedback);
- orientation of vectors is included in semi-auto tracing;
- fixed Groups loading list update;
- refactor ROI loading, some bug fixes;

## 0.0.4
large update, alpha release;
- added **Groups** for ROIS;
- **help tab**;
- specifications for the **voxel size**/tracing parameters in 3D;
- option to trace curve outside of crop area; 

## 0.0.3
- added **multicolor** image support (still they should be 8-bit);
- added **zoom-in** by click option (shortcut **D**) / and zoom-in box size adjustment in options;
- added reading image range from ImageJ tiff and setting it to display;
- adjusted display range for each source/channel to [0..255];

## 0.0.2
- first version released for internal testing;
- works with one color 8-bit images only;
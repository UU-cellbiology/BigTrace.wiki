The plugin is scriptable in two ways:
* using [ImageJ/FIJI macro](https://imagej.net/ij/developer/macro/macros.html) environment via [extension interface](https://imagej.net/ij/macros/MacroExtensions.txt) (see **IJ macro** usage below);
* and using [groovy](https://imagej.net/scripting/groovy/) scripts (see **[Groovy scripting](https://github.com/UU-cellbiology/BigTrace/wiki/Macros#groovy-scripting)** paragraph below);  

# IJ macro usage
A set of BigTrace commands/functions are available using "Ext." namespace.  
To start, you always need to run BigTrace on some image file and then call the function, for example: 
```java
run("Open 3D image", "open=C:/path_to/my_file.tif"); //open my_file.tif in BigTrace    
Ext.btLoadROIs("C:/path_to/Rois_btrois.csv", "Clean"); //load ROIs from file  
//run other commands ...   
      
//open a new file in the same BigTrace instance   
Ext.btOpenNext("C:/path_to/my_next_file.tif");     
//run other commands ...    
    
Ext.btClose(); //close BT   
```

If you want to open a new (next) file in the same BigTrace instance, use `Ext.btOpenNext` command.  
If you would use `run("Open 3D image", "open=...)`, it will make a new BigTrace instance.  
An example of batch processing files macro is [available here](https://github.com/UU-cellbiology/BigTrace/blob/main/script_examples/BT_batch_IJ_macro.ijm). 

The description of available commands is shown below.  
If you want new ones to be implemented or tweak existing ones, please reach out. 

## Settings

`Ext.btShapeInterpolation (String sShapeInterpolation, Integer nSmoothWindow)`
> Specifies current [[ROI Shape Interpolation]].  
The first string parameter should be either "Voxel", "Smooth" or "Spline".  
The second integer parameter specifies the smoothing window.  

`Ext.btIntensityInterpolation (String sIntInterpolation)   `
> Sets the current intensity interpolation.  
A single string parameter with possible values of "Neighbor", "Linear", or "Lanczos".  

`Ext.btSetActiveChannel (Integer nActiveChannel)`  
> Specifies the channel used for tracing and measurements (channel numbering 
starts from 1).

`Ext.btSetMeasurements (String sListMeasurements)`    
> Specifies which parameters are measured. The list of all options is [here](https://github.com/UU-cellbiology/BigTrace/wiki/Panel-Measure#settings).    
> The string must contain some of the parameter names shown in dialog/described on wiki,   
> the upper/lower case or separator does not matter (example "Volume;SD of intensity; Length"). 

### General tracing parameters

These are the values set in [[General tracing parameters]] dialog. 

`Ext.btSetTracingThickness (Double sigmaX, Double sigmaY, Double sigmaZ)  `
> Sets the approximate thickness of curves in each dimension for [semi-auto](https://github.com/ekatrukha/BigTrace/wiki/Semi-auto-tracing), [one-click](https://github.com/ekatrukha/BigTrace/wiki/One-click-tracing#tracing) and full-auto tracings (in pixels!).   

`Ext.btSetTracingROI (String sEnable ("true"/"false"), Double dCoeff, String sMethod)`
> Sets the diameter of ROIs created by semi-, one-click and full-auto tracing routines  
using values of "tracing thickness".    
The `sEnable` string can be set to "true" or "false" to activate this feature.  
`dCoeff` variable specifies a multiplication factor used to calculate the diameter  
using `sMethod` ("MAX", "AVG" or "MIN") from tracing SD thickness along all the dimensions (see above).   

`Ext.btSetTracingParams (String sDownsample("true"/"false"), String sTraceOnlyClipped("true"/"false"))`
>  The `sDownsample` parameter controls "downsample data" tracing mode.  
And `sTraceOnlyClipped` limits tracing to the currently clipped volume.  

### One-click tracing parameters

See explanation of parameters [here](https://github.com/UU-cellbiology/BigTrace/wiki/One-click-tracing#settings).

`Ext.btSetOneClickParameters (Integer nVertexPlacementPointN, Double dDirectionality, String sOCIntensityStop("true"/"false"), Double dMinIntensityThreshold)`   
>`nVertexPlacementPointN` is a "distance" between intermediate vertex placements (pixels, >=3). Specifies how often intermediate points (vertices) will be placed on the curve during auto-tracing.  
`dDirectionality` is the value for the directionality constraint.  
`sOCIntensityStop` is logical ("true" or "false"), whether to stop tracing if the current curve passes through  
a voxel with intensity below `dMinIntensityThreshold`.   

`Ext.btSetOneClickJunctions (String sJunctions("true"/"false") )`   
> Controls junctions (crossings) handling.

`Ext.btSetOneClickStiffness (Double dStiffness)`   
> Specifies "Path stiffness (history, 0–1)" parameter. 

### Full auto tracing parameters

Parameter descriptions can be found [here](https://github.com/UU-cellbiology/BigTrace/wiki/Full-auto-tracing#settings).

`Ext.btSetFullAutoTraceParameters (String sMinLengthInUnits("true"/"false"), Integer nMaxTraces, String sStartOnlyInsideClip ("true"/"false"))`   
> "Boolean" string `sMinLengthInUnitsSpecifies` specifies if minimum length should be measured in dimensional units.  
`nMaxTraces` limits maximum number of newly added traces (per timepoint). If the value is 0, no limit is applied.  
"Boolean" string `sStartOnlyInsideClip` specifies if the tracing can start only inside the clipped area.

## Commands

`Ext.btOpenNext (String sFilename)`
> Removes currently loaded image from BigTrace and loads a new one. Also deletes all existing ROIs. The full path and filename on the new image must be provided in `sFilename`.

`btRunFullAutoTrace (Double nMinIntensity, Integer nMinNumPoints, Integer nFirstFrame, Integer nLastFrame)`  
> Launches [[Full auto tracing]] with provided parameters values:  
`nMinIntensity` is the minimum intensity to start tracing curve;  
`nMinNumPoints` specifies the minimum number of points in a curve;  
`nFirstFrame` and `nLastFrame` (optional) specify the time range. When omitted, all time points are traced.  
Additional parameters can be set up using the settings function above.
 

`Ext.btStraighten (Integer nStraightenAxis, String sOutputFolder, String sShape)`
> This command runs [straighten](https://github.com/ekatrukha/BigTrace/wiki/Panel-Measure#straighten) function on all visible ROIs in the list.   
It takes an integer and two strings as arguments:  
`Ext.btStraighten(1, "C:/path_to_store_output/", "Round");`  
The `nStraightenAxis` integer specifies the axis of the output, which becomes the centerline of an ROI curve.  
The value of 0 corresponds to the X axis, 1 to Y, and 2 to Z.   
Note that the output depends on the Intensity Interpolation and [[ROI Shape Interpolation]],  
which can be specified by the two functions above.  
The string argument `sOutputFolder` is the path to the folder for the output.  
The `sShape` (optional) string argument specifies the shape of the extracted volume around the centerline,  
it could be either "Square" (default) or "Round". 

`Ext.btMeasureAndSave (String sFile)`
> Measures all present ROIs and stores results in CSV format in the provided file (sFile supposed to have path and filename). The measurements can be specified by calling `Ext.btSetMeasurements`.     

`Ext.btRemoveROI (String sROIName, String sMode)`
> Removes/deletes ROI with `sROIName` from the list.  
Since ROI can have the same name, the second (optional) parameter   
`sMode` can remove either the "First" occurrence or "All" ROIs with the specified name.

`Ext.btScaleROIs (Double scaleX, Double scaleY, Double scaleZ, String sGroupName)`
> Scales ROIs size with the specified scale factors along each of the axes.   
The optional `sGroupName` allows it to be applied only to ROIs in the specified group,   
otherwise it acts on all ROIs. 

`Ext.btClose ()`
> Closes the current session of BigTrace (if there is one). It is called `macroCloseBT` in groovy interface.

## ROIs IO

`Ext.btLoadROIs (String sFile, String sMode)`
> Takes two string arguments as input:   
`Ext.btLoadROIs("C:/path_to/Rois_btrois.csv","Clean");`   
The first `sFile` parameter is the full path to [ROIs csv file](https://github.com/ekatrukha/BigTrace/wiki/File-format). 
The second `sMode` parameter can be "Clean", i.e. delete all ROIs and load new ones from the file.  
Or it can be "Append", so the newly loaded ROIs will be added to existing ones. 

`Ext.btSaveROIs (String sFile, String sMode)`
> Takes two string arguments as input, for example:   
`Ext.btSaveROIs("C:/path_to/Rois_btrois.csv","CSV");`   
The first `sFile` parameter is the full path + filename for saving.  
The second `sMode` (optional) parameter can be "BigTrace" (default), "CSV", or "SWC".  

## Appearance

`Ext.btSetDisplayRangeGamma (Double minIntensity, Double maxIntensity, Double dGamma, Integer nChannel)  `
> Sets parameters of first two sliders in the [[Brightness and color (and opacity)]], responsible for the intensity to LUT mapping. The `minIntensity` and `maxIntensity` specify the first range slider values. The (optional) `dGamma` corresponds to the gamma value of the second slider. In case of a multichannel image, the optional `nChannel` parameter applies the provided values to the specified channel (numeration starts from 1). If omitted, settings are applied to all channels.     

`Ext.btSetAlphaRangeGamma (Double minAlpha, Double maxAlpha, Double dGammaAlpha, Integer nChannel)  `
> Sets parameters of last two sliders in the [[Brightness and color (and opacity)]], responsible for the intensity to opacity mapping. The `minAlpha` and `maxAlpha` specify the alpha range slider values. The (optional) `dGammaAlpha` corresponds to the gamma value of the last slider. In case of a multichannel image, the optional `nChannel` parameter applies the provided values to the specified channel (numeration starts from 1). If omitted, settings are applied to all channels.

`Ext.btSetClippingLimit (Integer nClippingAxis, Integer nMin, Integer nMax)  `
> Sets clipping interval along the `nClippingAxis` axis (0 is X axis, 1 - Y, 2 - Z) from `nMin` to `nMax` (in voxels).  
It can be useful for setting Full Auto trace limits.   

# Groovy scripting

Alternatively, BigTrace can be scripted [in groovy](https://imagej.net/scripting/groovy/).   
You need to invoke a `BigTrace` instance and its `btMacro` variable gets access to macro commands.
The commands are the same as in IJ macro described above, only instead of the `bt` prefix you should use the `macro` prefix.   
All functions with `macro` prefix are documented in [BigTraceMacro.java](https://github.com/UU-cellbiology/BigTrace/blob/main/src/main/java/bigtrace/BigTraceMacro.java) file.  

An example of a simple groovy script:
```groovy
import bigtrace.BigTrace

BT = new BigTrace(); 
BT.run("/home/path_to/myfile.tif"); //open first image
BT.btMacro.macroLoadROIs("/home/path_to/ROI_file_bt.csv", "Clean");
BT.btMacro.macroRunFullAutoTrace(230., 10, 0, 0);
BT.btMacro.macroSaveROIs("/home/path_to_save/rois.csv", "CSV"); 
BT.btMacro.macroOpenNext("/home/path_to/next_file.tif"); // open another image in the same instance
BT.btMacro.macroClose();
``` 
And here is a [full example](https://github.com/UU-cellbiology/BigTrace/blob/main/script_examples/BT_batch_script.groovy) of a groovy script for batch processing of many files.

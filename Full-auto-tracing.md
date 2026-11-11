Full auto tracing mode 
<img width="35" height="36" alt="fullauto_icon" src="https://github.com/user-attachments/assets/c108b43a-db01-4315-9fea-a2b818550457" /> tries to "trace everything" automatically.   
How does it work in short?   
First, it makes an "already traced" volume mask, marking volumes of existing ROIs   
as "no-enter zone". If there are no ROIs, the mask is created empty.   
It identifies a "candidate" starting voxel with the maximum intensity in the current volume (excluding mask) and initiates [[One-click tracing]].  
Once it is finished, it updates the "already traced" volume mask with the volume of the created ROI.   
Then it looks for the next position with the maximum intensity value in the masked volume,  
and runs [[One-click tracing]] again (accounting for the mask), and this cycle goes on.   
Before running this mode, it is recommended to play with and adjust [the settings](https://github.com/UU-cellbiology/BigTrace/wiki/One-click-tracing#settings) for one-click mode.

## Settings

<img width="482" height="418" alt="AutoTrace_parameters" src="https://github.com/user-attachments/assets/5abfbbe6-e01f-4b6e-a452-a2c3e3e9c2b5" />

The auto-trace stops if the intensity of newly found start "candidate" maxima is below **Min intensity trace start** parameter.  
Or if the stop (interrupt) icon is pressed.   
The curve traces that are shorter than **Minimum curve length** are added to the mask,  
but deleted from the ROI manager. If **Min length is in units** checkbox is selected,    
it is assumed that **Minimum curve length** is provided in dimensional units.   

**Stop when added N traces (0-all)** full auto tracing stops after N traces have been added. For a timelapse, the count is per timepoint, and tracing then continues at the next timepoint.  
Traces removed for being shorter than the minimum length don’t count. With 0, tracing continues until no start point above the intensity threshold is left.    

**Start tracing only inside clip** option will do exactly that.     
It can be handy if you want to trace filaments that originate from one specific area/subvolume.   


Since full auto tracing runs [[One-click tracing]], it depends on its settings, as well as on [[General tracing parameters]].  

In the case of timelapse data, it is possible to limit the number of analyzed frames.

The size of the volumetric trace mask is proportional to the dataset volume (per timepoint),  
so this mode could be very slow to start up when applied to large datasets.   

### Full auto tracing with “Handle junctions”

If “Handle junctions (crossings)” is switched on in the One-click settings,  
full auto tracing uses junction handling for every trace, as described for one-click tracing.  
It also adds two extra steps of its own.

1. **Start points at junctions**. The curve start candidate point is set at the brightest remaining voxel. These are often at junctions, where two filaments overlap, and from there the starting direction is ambiguous. So each candidate start point is first checked for being a junction:  
    * The local Hessian around the start point is used to look in all directions for “arms”, i.e. directions with a strong line-like response. A plain filament has two arms, one on each side. A junction has three or more.
    * A quick test with short rays runs first. If it suggests a junction, a test with longer rays in a larger, fully filtered box around the point confirms it.
    * At a confirmed junction, the start point is moved about 4–6 tracing SDs out along one of the arms, strongest first, to a spot on a plain filament (two arms only) that hasn’t been traced yet. Tracing then starts from there and passes the junction normally.
    * If no such spot is found, tracing starts from the original point.

2. **Joining traces across junctions**. If a new trace passes a junction and ends up at the end of an already traced filament, continuing in the same direction, the two traces are merged into one ROI. This avoids filaments split into pieces at every crossing.

### Example

Here is an example running on the data kindly provided by Aafke Gros [aafkegros](https://github.com/aafkegros).   
   
![auto_trace](https://github.com/user-attachments/assets/0f693563-502c-4e3c-82cf-64ad99b905a8)

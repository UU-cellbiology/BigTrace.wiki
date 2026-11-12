BigTrace has a one-click tracing mode ![one-click tracing mode icon](https://katpyxa.info/software/BigTrace/BigTrace_but_one-click.png) that tries to find a curve based on one initial point.  
In this mode, selecting a point on the canvas with the **`F`** shortcut initiates a tracing process first in one direction, and then the other:  

![final_one_click](https://github.com/ekatrukha/BigTrace/assets/779131/777281ce-dd23-4bf4-80a6-9ddfab12fb0b)

Until the tracing is finished, the ROI manager is locked, but dataset navigation and zoom in/out shortcuts (**`D`** and **`C`**) are still available. The 'one-click' tracing button icon changes to the stop icon, and the button can be clicked to interrupt the tracing process. A small box is displayed around the active end to highlight the process.   

As a result, it adds a new [_LineTrace3D_](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#linetrace3d) ROI, that can be further edited/refined using **[[Semi-auto-tracing]]** mode.  
Alternatively, when the ROI is selected, using shortcut **`R`**, it is possible to add straight segments at the end of the curve (no tracing is performed). Or delete end segments using shortcut **`G`**.   

If [_LineTrace3D_](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#linetrace3d) ROI is edited and selected, at any moment one can continue tracing from one end using the same shortcut **`F`**.

## Settings

To show the parameters dialog, **double-click** on the ![one-click tracing mode icon](https://katpyxa.info/software/BigTrace/BigTrace_but_one-click.png) icon. 

<img width="494" height="516" alt="oneclick_settings" src="https://github.com/user-attachments/assets/95e37e5d-de64-4ad3-b426-c40ec8ff95f3" />


The first tab shows common [[General tracing parameters]]. The second is specific to the one-click tracing mode.

**Constrain directionality (0-1)** instructs the auto-trace algorithm on how "straight" you expect the curve to be. Higher values correspond to straighter curves, while lower values allow more bent, flexible curves.  
It is a "hard" local parameter, on the level of neighboring pixels.
The value is the minimum of the cosine of the angle between the curve's current endpoint tracing direction and  
orientations of nearby neighboring voxels. 
The recalculated angle value in degrees is shown next to the input box.  

**Path stiffness (history, 0–1)** defines how much the previous trace path direction influences the next step.  
It is an averaged direction along many previous curve points, so it is non-local. 
Compared to the previous "Constrain directionality," it is a "soft" constraint, trying to direct the tracing.
At 0, each step follows only the local filament orientation and brightness (like in BigTrace versions <1.0.0).   
Higher values give a smoother, straighter path that is less distracted by noise, blobs, or nearby filaments, but may cut sharp bends.  
Values of 0.1–0.3 work well together with “Handle junctions”; higher values suit straight filaments in noisy data.  

### Handle junctions (crossings)
**Handle junctions (crossings)** switches on detection of junctions along the tracing line, i.e. places where the traced filament crosses or touches another filament. Without this option, tracing at a crossing tends to turn onto the brighter or better-aligned filament. See detailed explanation [below](https://github.com/UU-cellbiology/BigTrace/wiki/One-click-tracing/_edit#junction-detection-and-handling). And here is an example of tracing without (left) and with (right) junction handling.  

<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/b7a7c0a4-d0e1-48d6-adb4-d22ff9afb158">
	<img width="427" height="171" alt="comparison of tracing" src="https://github.com/user-attachments/assets/78b66038-333e-4c57-b868-bb652060154b">
</picture> 

### Bridge gaps

**Bridge gaps** option helps to handle discontinuous or dotty curves. It is measured in units of tracing SDs (sigma, estimated curve thickness) in the range from 0 to 4.5 (recommended starting value is around 2.0). If analyzed lines appear continuous, it is better to switch this option off (set it to zero). Here is an example of a "dotted" filament (left) traced with the option off (middle) and on (right).   
<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/5e8812e6-4d3f-4b7b-85ce-1afc767895f2">
	<img width="440" height="187" alt="comparison of bridge gap" src="https://github.com/user-attachments/assets/6aed00f0-5052-453e-9bc7-c65ee9f73f83">
</picture> 

### Recover at kinks

**Recover at kinks (relaxed look-ahead when stuck)** option helps to handle sudden kinks in the data (if present and considered true). Here is an example of a filament with a kink traced with and without activation of the option.   

<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/074ed1ee-6ca5-4842-adbd-6a9e934e82b7">
	<img width="433" height="181" alt="comparison of kinks handling" src="https://github.com/user-attachments/assets/4af571be-c98f-41e0-b74f-b8cd45ea7026">
</picture> 

**Stop at min intensity** adds an extra constraint to stop the tracing; i.e., it cannot pass through voxels below the provided minimum intensity value.   
This option is useful in case you observe "overtracing". 

**Avoid (mask) existing ROIs** option will stop the current one-click tracing, if it enters the volume of already existing ROIs.  
This option is a bit slower and more memory-consuming (depending on your dataset size).  

**Ref points placement (px, >=3)** How often intermediate points (vertices) will be placed in [_LineTrace3D_](https://github.com/ekatrukha/BigTrace/wiki/ROI-Types#linetrace3d) during auto-tracing. Smaller values make tracing a bit slower, but they make further ROI editing easier.

## How does it work?

For a detailed "academic style" description (+ concepts introduction), please follow Chapter 4.3   
of Carsten Steger dissertation ["Unbiased Extraction of Curvilinear Structures from 2D and 3D Images"](https://mv.in.tum.de/_media/members/steger/publications/1998/diss-1998-steger.pdf).   

The implemented algorithm was simplified and optimized compared to the original.  
Here is a brief conceptual description.

After a click, a voxel with maximum intensity is located along the [3D click ray line](https://napari.org/dev/guides/3D_interactivity.html#in-3d-mode-clicks-are-lines).  
This is the first point of the trace (with some modification, see below).    

Then, in a small box around it (6*SD(xyz) defined by tracing),   
the saliency and vector direction maps are calculated.   

What are these? First, for each voxel of the box, we calculate 
[Hessian matrix](https://en.wikipedia.org/wiki/Hessian_matrix) of second derivatives.   
We do this by convolving volumetric data with the second [derivative of the Gaussian](https://staff.fnwi.uva.nl/r.vandenboomgaard/ComputerVision/LectureNotes/IP/LocalStructure/GaussianDerivatives.html) in each dimension,  
where Gaussian SD's are specified by [[General tracing parameters]].  
 
Then, for each voxel/matrix we calculate [eigenvalues and eigenvectors](https://en.wikipedia.org/wiki/Eigenvalues_and_eigenvectors), 3 for each dimension.   
After that, we inspect eigenvalues. We will use them to fill the saliency map.  


If the two largest (by absolute value) eigenvalues are negative,  
the voxel's saliency becomes equal to their absolute sum.  
In all other cases, the saliency map becomes zero.   

Why is it so? Because eigenvalues characterize intensity change   
in the vicinity of the voxel. Negative eigenvalue  
means that intensity is "concave down" in the direction of the corresponding eigenvector.   
So if one were to sit in the middle of the volumetric curve and inspect   
how intensity changes in different directions, then the smallest change   
would happen along the curve (the curve's tangent vector).   
The largest changes will happen in the normal plane,   
i.e. when you "step out of the curve", intensity drops.   

This is reflected in the eigenvalues and corresponding eigenvectors.   
Eigenvectors form an [orthogonal basis](https://en.wikipedia.org/wiki/Orthogonal_basis) (by definition),   
and in the case of the curve point, the two largest eigenvalues (largest intensity drop)   
correspond to the vectors forming a normal plane (perpendicular to the curve at that point).   
While the eigenvector corresponding to the smallest eigenvalue will give us   
tangent vector (the direction along the curve) at the point.   
So this tangent vector is stored in the vector map (if saliency is non-zero),  
it gives us a possible local curve direction.   

Now that we have a saliency map (with zeros marking "non-curve" space)   
and vector map, we inspect the direction of this tangent vector at the initial point (voxel).  
In principle, a tangent vector and its negative value (reverse)  
both lie along the curve. We start with any of them.     
We want to find the next curve's voxel among all 26 neighbors of the current voxel.  
For that, we inspect only neighbors that are "aligned" with the tangent vector.  
All possible combinations of vector and neighbor inspection can be 
generalized into three cases  
and are illustrated in this diagram:   
<img width="647" height="238" alt="neighbor_pixels_small" src="https://github.com/user-attachments/assets/dfb34e78-b2d7-4760-ba71-1bebcf79aa99" />   
The tangent vector is in orange, and all the neighbor voxels being inspected are shown in green.  

The plugin cycles through the "neighbors" candidates and looks for the voxel with maximum saliency.  
* If the absolute dot product between the inspected neighbor tangent vector  
and the initial one is less than **Constrain directionality** value,  
this candidate neighbor is skipped (saliency = 0).   
I.e., the cosine of the angle between vectors is too small, the vectors are not aligned enough.    
* If **Use intensity threshold** is activated and the voxel's intensity   
is below **Minimum intensity**, the neighbor is skipped.   
* If **Avoid (mask) existing ROIs** is on (always the case in [[Full auto tracing]] mode)  
and the voxel is marked as already traced in the mask, the neighbor is skipped.  

If in the end the plugin finds a candidate neighbor with saliency above zero,   
it is added to the curve as the next voxel, and the process is repeated.  

If the final maximum saliency is equal to zero, the tracing stops.  
 
The plugin returns to the very starting point and resumes another tracing   
with the negative tangent vector (i.e., in the opposite curve direction).  

Some technical details: after finding the initial maximum intensity voxel   
along the mouse click 3D line, the box with saliency is calculated around it   
and the voxel with maximum saliency (no matter the vector) is selected   
as the true starting point of the curve.  The "map box" is calculated again   
around this voxel.    

The calculation of maps is computationally heavy, so the box "slides along"    
the tracing curve. The box dimensions, as mentioned above, are 6*SD(xyz),   
so if the tracing goes outside of the "internal box" of 4*SD(xyz),   
the new map box centered around the current curve voxel is calculated, and so on. 

### Junction detection and handling

When a junction is detected ahead, BigTrace stops normal step-by-step tracing and “coasts” through the junction area.  
It keeps in mind the orientation the filament had before entering the junction,  
and uses an orientation filter aligned with that direction to find the continuation of the same filament on the other side.  
Small changes of direction inside the junction are still followed.  
If a continuation is found, tracing passes the junction and resumes normally.  
If not, BigTrace does not jump over (for example, when the filament ends or bends sharply at that point).  
Instead, it follows the filament’s own direction or stops.  
Additional considerations:
* **Stiffness**: junction handling needs a bit of path history to reach the junction straight. With this option on, a path stiffness of at least 0.1 is used even when “Path stiffness” is set to 0.  
* **Speed**: each detected junction costs some extra computation, because a larger volume around it is filtered.   
* **Full auto tracing**: if a start point lies on a junction, the start is moved onto one of the filament arms. A new trace that passes a junction onto the end of an existing trace, in the same direction, is merged with it.
* **Tight bends**: very tight bends, with a radius comparable to the filament thickness, can be mistaken for junctions. If such bends get cut or tracing stops at them, try switching the option off.

**Junction detection**. At every tracing step, BigTrace measures an orientation “coherence” ahead of the growing end of the trace. It looks at a ball with a radius of about the tracing SD, placed one radius ahead of the current point along the current heading of the trace. The heading is the smoothed, momentum-like direction of the last steps. For every voxel in the ball, the squared dot product (cos²) between the voxel’s filament orientation and the heading is computed. These values are averaged with the voxel saliencies as weights. Only voxels with saliency above 0.3 of the maximum saliency in the ball are included.

On a single filament the orientations ahead agree with the heading, so the coherence is close to 1. Where another filament crosses, part of the voxels point in a different direction and the coherence drops. When it falls below 0.7, a junction is detected. In full auto tracing a junction is also detected when an existing trace lies just ahead.

BigTrace then plans a passage through the junction area and coasts along it, as described above. Once the passage is walked, normal tracing resumes. If no continuation is found, tracing continues normally or stops.

To avoid triggering repeatedly inside the same junction, detection uses a hysteresis. After a junction (and at the start of tracing), detection is “re-armed” only when the coherence ahead has risen above 0.9 again.
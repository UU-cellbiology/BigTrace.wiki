This page describes junctions handling option in [[One click tracing]]

## Junction detection

At every tracing step, BigTrace measures an orientation “coherence” ahead of the growing end of the trace. It looks at a ball with a radius of about the tracing SD, placed one radius ahead of the current point along the current heading of the trace. The heading is the smoothed, momentum-like direction of the last steps. For every voxel in the ball, the squared dot product (cos²) between the voxel’s filament orientation and the heading is computed. These values are averaged with the voxel saliencies as weights. Only voxels with saliency above 0.3 of the maximum saliency in the ball are included.

On a single filament, the orientations ahead agree with the heading, so the coherence is close to 1. Where another filament crosses, part of the voxels point in a different direction and the coherence drops. When it falls below 0.7, a junction is detected. In full auto tracing a junction is also detected when an existing trace lies just ahead.

BigTrace then plans a passage through the junction area and coasts along it, as described above. Once the passage is walked, normal tracing resumes. If no continuation is found, tracing continues normally or stops.

To avoid triggering repeatedly inside the same junction, detection uses a hysteresis. After a junction (and at the start of tracing), detection is “re-armed” only when the coherence ahead has risen above 0.9 again.

## Coasting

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
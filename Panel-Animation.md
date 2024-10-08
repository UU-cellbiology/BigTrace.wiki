The panel under the 
![animation icon](https://github.com/user-attachments/assets/24279d70-9f63-4cf3-ac3e-22c2d4554219) icon contains animation tools.  

![animaton_panel1](https://github.com/user-attachments/assets/a1fb0cab-a1f8-47bf-ae56-e1227faf335d)

In the center of the panel there is a list of [keyframes](https://en.wikipedia.org/wiki/Key_frame).   
Each **keyframe** defines specific dataset orientation on the canvas, its clipping settings, and the frame in the timelapse.  
Depending on the position of the keyframe in the animation timeline, it has its sequential number in the square brackets before its name.  

The vertical bar and slider on the left side of the list represent the time interval of the animation. The positions of keyframes are marked with corresponding numbers on the left.  

The buttons on the right side perform addition, editing, and saving/loading of keyframes. When the button "**Add**" is pressed, a new keyframe storing the current dataset orientation and clipping is added at the animation time marked by the current vertical slider position. 

If there is more than one different keyframe, the movement of the slider will automatically adjust/update the dataset view in the rendering canvas.  
Switching off the "**Slider update**" toggle button disables this function.  

Upon changes in the **total time** of the animation (at the bottom of the panel), a new dialog appears with different options to remap existing keyframes. 

Here is a short illustration.  

![animation example](https://github.com/user-attachments/assets/b4da2107-7ae4-4211-8851-7250086b1bd3)


The **play** button ![play_button](https://github.com/user-attachments/assets/b488691b-533f-4f57-a3fe-5a892b5b1bb2) starts preview of the animation. Upon right-clicking on it, one can choose play speed and the "back-and-forth" option.  

Pressing **render** button 
![render_button](https://github.com/user-attachments/assets/f4fab871-9c61-45b3-bd10-8b25c65dff40) activates a dialog with specifications of frames-per-second and pixel dimensions of the output pictures. Note that the true rendering resolution depends on the OpenGL viewport resolution (see the _Settings_ below).   
Currently, the animation is rendered as a set of PNG files to a folder, specified by a user. During the animation rendering process, the dataset canvas is locked. The render can be interrupted at any moment by pressing the stop button.  
For extra options of the render output, see the _Settings_ below.

### Settings

**Render BVV multibox** option specifies if you want to include a multibox (usually rendered in the left top corner of the canvas) in the final render.   

**Render scalebar** is an option to show the scalebar. It does not work properly yet for all cases.   

**Maximum frame render limit (s)** puts a cap on the maximum time spent rendering a single frame. For large datasets and when rendering in high resolution/pixel size outputs it can take some time for BVV to load the volumetric dataset from disk at the highest resolution possible. Especially when the RAM/GPU memories are full, since BVV uses caching, it can take some time to clear it and load a new time point, for example. But in many cases full loading is unnecessary and the frame picture already looks good. In these cases putting this limit speeds up the final render.  

**OpenGL viewport resolution** is an important parameter defining the final quality of the render. In the end, the final picture is rendered with this quality, but then stretched or shrunk to the BVV window size. You need to change this parameter in the separate plugin [[Volume Render Settings]] menu command and restart the BigTrace.  

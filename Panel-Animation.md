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
![render_button](https://github.com/user-attachments/assets/f4fab871-9c61-45b3-bd10-8b25c65dff40) activates a dialog with specifications of frames-per-second and dimensions of the output. At the current moment, the animation is rendered as a set of PNG files to a folder, specified by a user. During the animation rendering process, the dataset canvas is locked. The render can be interrupted at any moment by pressing the stop button.  
For more details on the configuration of the render output, see the _Settings_ below.

### Settings




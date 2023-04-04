You can show "Brightness and Color" dialog by using shortcut <kbd>S</kbd>:

## Single channel 

![brighntess dialog](https://katpyxa.info/software/BigTrace/brightness/single_channel_BC_0.0.9.png) 

This is an example of a dialog for a single channel. It uses range sliders (and one can pull the range by dragging the middle interval).   
 
A standard "brightness" here is now called "LUT range", it maps image intensity values to specific colors. This mapping can be done non-linearly by adjusting "LUT **γ**", [gamma](https://en.wikipedia.org/wiki/Gamma_correction) value (a power-law).  
In addition to color (LUT) mapping, one can also independently change the opacity of voxels using [the alpha](https://en.wikipedia.org/wiki/Alpha_compositing) "**α** range" (with a corresponding "**α** **γ**" gamma adjustment slider below). This feature is useful mostly for volumetric rendering and not so much for maximum-intensity projection.  

Button "**set view colors:**" allows to specify LUT color.

A checkbox on the left is used to synchronize the top pair of sliders (LUT) with the bottom pair (**α**), but not the other way around (see video below). In the beginning, it is usually helpful to find a proper intensity interval/gamma when they are synchronized and later fine-tune the opacity.
![brighntess dialog interaction](https://katpyxa.info/software/BigTrace/brightness/BC_sync.gif) 

The initial min/max range in the sliders spans the whole intensity range, but you can change it using <kbd>>></kbd> button on the right.  

![brighntess dialog expanded](https://katpyxa.info/software/BigTrace/brightness/single_channel_exp_0.0.9.png) 

Since usually, the dataset's range is smaller, it makes an adjustment by dragging sliders much easier. 

## Multiple channels 
If you have two (or more) channels, there would be two (or more) boxes, corresponding to each channel: 

![brighntess dialog 2ch](https://katpyxa.info/software/BigTrace/brightness/two_channels_0.0.9.png) 

Using "**set view colors:**" buttons at the bottom/left you can assign color LUT for each of the channels.  

The checkboxes on the right part of the box allow you to **group** channels together and use a single box brightness adjustment for all **grouped** channels.

![brighntess dialog 2ch group](https://katpyxa.info/software/BigTrace/brightness/two_channels_group_0.0.9.png)  

## Visibility & Grouping

This dialog can be shown using <kbd>F6</kbd> shortcut.

![Visibility & Grouping dialog](https://katpyxa.info/software/BigTrace/brightness/Vis_group.png) 
 

It is pretty much the same as its [BDV version](https://imagej.net/plugins/bdv/#displaying-multiple-sources), follow the link for more information.   
By default "**enable fused mode**" shows all active channels (otherwise just current).  
You can toggle channel (source) visibility with corresponding checkboxes at the top. It can be handy to focus on one channel at a time.  


**NB:** The channel for ROI selection/Measurements is specified in the BigTrace window "Active channel" box. Even if the channel is "not active" in this dialog, BigTrace will use its intensity volume to create/measure ROIs.
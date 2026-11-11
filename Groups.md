Groups option is intended to combine multiple ROIs (functionally or for analysis) and to change ROI's appearance.

The group manager dialog (button **Groups**) provides functionality to edit existing and add new groups.  
In addition, group settings can be saved and loaded independently from ROIs.

By plugin design, each ROI must belong to some group. Upon the start of the plugin, there is only one, special group, called _**\*undefined\***_.  
It is always the first group in the list and it cannot be deleted or renamed (but its appearance can be changed).   
In the Edit dialog of this group there is an extra button "Save as new default", which stores current _**\*undefined\***_ group appearance.   

Each newly added ROI will belong to a group selected at the dropdown box at the bottom of [[Panel Tracing]]. 

The names of ROI in the ROI Manager list contain group prefixes (first three letters of the group's name) in square brackets. 
The name of the group is included in measurement results.

Visibility of all ROIs from a specific group can be toggled by ![visibility group icon](https://katpyxa.info/software/BigTrace/BigTrace_but_group_vis.png) icon of [[Panel Tracing]].

The appearance of individual ROIs (even if they belong to a specific group) can be altered using  _Properties_ button at the [[Panel Tracing]] tab. However, editing group properties in Group Manager will reset the appearance of all ROIs from this group.  

The button "**Color**" in the group manager can be used to assign LUT colors to ROIs. It can be useful if ROIs in the group come from [[Panel Tracking]], to color-code ROIs by time. Or just add random colors.

The button "**Scale**" scales ROIs using provided scale factors along each axis.

We kept _**\*undefined\***_ group for cases when one of the groups is deleted.  
At this point the plugin will offer a choice: either remove all ROIs of this group from the list or move them to the \*undefined\* group.
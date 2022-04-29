Groups option is made for combining multiple ROIs.

Group manager allows "new addition"/"edit"/"change appearance" of specific groups. Also, group settings can be saved and loaded.

By plugin design, each ROI must belong to some group. Upon the start of the plugin, there is only one, special group, called _**\*undefined\***_. It is always the first group in the list and it cannot be deleted or renamed (but its appearance can be changed).  

In the ROI list names of ROI from all other groups contain group prefix (first three letters).

The appearance of individual ROIs (even if they belong to a specific group) can be changed with _Properties_ button at the _Tracing_ tab. But editing group properties in Group manager resets the appearance of all ROIs from this group.

We kept _**\*undefined\***_ group for cases when one of the groups is deleted. At this point plugin will offer a choice: either remove all ROIs of this group from the list or move them to the \*undefined\* group.
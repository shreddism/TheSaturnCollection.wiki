The Post-Processing filter is a post-transform plugin, which means that it acts on screen coordinates, and after all pre-transform plugins. This filter only work on Absolute Mode, which is somewhat of an oversight, because Forced Pressure Send Chatter could work on Relative mode, but no other functions do.

This filter contains some miscellaneous things that can be done to the output. They are hopefully self-explanatory, but this is how the settings' functions were inspired.

### Settings
#### Lock Mode
Choosing more than one of these creates a lot of complications, so only one can be chosen. The Axis - Radial function works somewhat like a filter that was dug out of one of Wacom's decompiled drivers, though it's unclear whether it actually was used. The Distance - Radial function works somewhat like the Multifilter's Inner Radius function, except it doesn't recover to the raw input. 
#### Forced Pressure Send Chatter
While testing movement in Krita, I noticed that differences in pressure were only detected with some movement, which can make a deadzone filter or something like that problematic. This checks for pressure changes after the pressure EMA setting, so if that isn't 1, it'll activate almost all the time.
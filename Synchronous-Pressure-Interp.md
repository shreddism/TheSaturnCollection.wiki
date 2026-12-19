Synchronous Pressure Interp is a pre-transform plugin, which means it acts before the transform, which doesn't really matter, as this plugin only acts on pressure.

This plugin can be used for modded tablets with reduced pressure rates.

### Settings
#### Relative Rate
This makes the filter expect a certain rate of pressure reports relative to position reports. For example, if your pressure updates every 9 times the position updates, you would set this to 9.
#### Boundary
If the rate is not constant, you can allow the filter to push past simply going to the current reported pressure.
#### Difference Threshold
This is the reported distance between the last and current pressure to make the boundary actually go to its set value. This is to prevent unnecessary overshoot.
#### Instant Zero
Self-explanatory.
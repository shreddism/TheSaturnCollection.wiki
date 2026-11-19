The multifilter is a pre-transform plugin, which acts on tablet coordinates. For the average user's case, it should apply **after** other pre-transform plugins that depend more on the tablet's raw data. The plugin is asynchronous internally, but by default the Interpolation setting is disabled, which makes it act like a synchronous plugin.

Apart from the settings that appear, the plugin can also read a configuration file with a few extra options.

## Settings

### Reverse EMA
The filter will intentionally overshoot in a way that reverses EMA smoothing with a weight of this setting, similar to Reconstructor. If you know you need to use this setting, but don't know what setting to use, check [Reconstuctor's guide](https://github.com/X9VoiD/VoiDPlugins/wiki/Reconstructor#optimal-configuration).
#### Function
The difference that this setting's functionality has from Reconstructor is that the internal reverse EMA value that was originally the setting transitions from 1 when not moving to the setting's value when moving. If a Gaomon S620* is detected and the user is hovering, the filter becomes more conservative in its transition as the tablet's firmware filtering becomes more aggressive.

### Stock EMA Weight
The filter will simply apply the weight on top of the weight created by Distance Smoothing.
#### Function
This setting is used in the AEMA function, the input for which is always the output of the RF function. This setting interacts with the Distance Smoothing setting, as when the movement goes from 0 to the separation threshold, the output will shift to the input by the stock weight multiplied by however much the movement is compared to the separation threshold. Because of this, the weight that is effectively applied approaches (1 - (1 - setting)^2) when the movement is beyond the separation threshold, and the weight is effectively always this value when the Distance Smoothing setting is zero.

### Inner Radius
The filter creates a deadzone that is the size of the setting. When the input is inside of the deadzone, the deadzone and output will not move. When it moves outside the deadzone, the deadzone and output move separately.
#### Function
This setting is used in the RF function, the input for which is whatever points are being filtered (by default, the output of the last filter that applied, or the raw tablet data if there are none). This deadzone's behavior is somewhat similar to the function seen in Radial Follow, but there are two major differences:
- The output (in most cases) moves towards the input as the cursor moves, recovering the deadzone's natural distance delay, where in Radial Follow the deadzone and the output are one and the same (assuming inner radius is being used).
- By default, the movement behavior is such that even if there is a significant difference between the direction the user's pen is moving and the direction between the deadzone and the input, the deadzone and output will move in the same direction as the input. This makes it so it's possible to make a sharp right angle with your pen using a large deadzone, which isn't possible with a normal follow radius.
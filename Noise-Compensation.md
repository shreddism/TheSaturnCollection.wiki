The Noise Compensation filter is a pre-transform plugin, which means it operates on tablet coordinates. For the average user's case, it should probably apply **before** other pre-transform plugins, as it relies on its input not having been altered by a more "intrusive" filter, like a deadzone filter.

This filter works off of the assumption that noise will basically make an input deviate past some threshold, so any movement or **change in movement** should not be filtered out and anything smaller should be somewhat doubted. Regular smoothing filters act on this in the case of position, but this one primarily acts on the changes in movement, then movement, then position, meaning it ends up causing less latency for the same reduction of noise. Note that this filter sees better results with larger amounts of noise. A smaller amount, like what is found on a modded PTK-x70, could see better results with the Pseudo-Polyfit filter.

## Settings
### Noise Amount
In most cases, this should be the only setting you touch. It sets the doubt radius for movement in raw tablet units, so you can input half of the range that you observe jitter in.

### Position Slack
Sets a multiplier for the doubt threshold when acting on position.

### Correction Strength
Acts as a maximum weight for accel/velocity/position correction.

### Jerk Response Increase
Decreases the internal Noise Amount value and increases the internal Correction Strength value when large changes in acceleration are detected. You should maybe disable this if your tablet is modded and has timing discrepancies from pressure.

### Timing Variance Severity
Multiplies the doubt threshold in the direction of movement when the movement is large.

_(The rest of the settings are explained in the tooltips.)_
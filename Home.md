# The Saturn Collection
This wiki will hold the documented functions of filters and their settings. **It's not done yet!!!** If you're looking here for help, you're better off contacting me on Discord. (username: shreddism)

Also, this wiki will be accurate to version 1.3.0.0 of the plugin.

## Help! I don't know where to look or what any of this means and:
### I want to remove/reduce jitter/shake/chatter:
This is very vague, and people may not give the most effective recommendations for what you want if you only say this.
What you're referring to could be:
- Your physiologic tremor (natural shake)
- Your tablet's noise
- Your cursor looking or feeling unstable

Regardless, a deadzone or distance clamping filter is your best bet for what to try first when tackling this. The Multifilter's Inner Radius acts as an effective deadzone, similarly to Radial Follow's Inner Radius, but they have two key differences:
- The Multifilter's deadzone function recovers its output to its input on any substantial movement. On Radial Follow, your cursor will always be the Inner Radius setting's distance behind your input, even if it is large.
- The Multifilter preserves the direction of your movement in far more cases. For example, try drawing a right angle with Radial Follow set to have a large Inner Radius. It will very likely round it off due to how it works internally. This doesn't occur on the Multifilter.

To find a good setting, you should be aware that the units this setting uses are raw tablet coordinates. Your tablet most likely has either 100 or 200 "lines" in a millimeter. To remove the stationary tablet noise you experience, a setting of 10 should be good enough, though it can go lower, as most tablets do not have much more than 5 units of stationary noise. If you want a setting that modifies the feel more for any reason, then simply go higher. 

### I want to smooth out the cursor on slow movements while keeping it unaltered on faster movements:

If you think the Inner Radius function feels abrupt on slow movement, you can substitute raising the Inner Radius setting for raising the Distance Smoothing setting. 

Filters you may know that function somewhat similarly to this are Radial Follow's Outer Radius and Devocub Antichatter. Distance Smoothing attempts to combine the best of both worlds, as it works like Radial Follow on slower movements but recovers to raw input on faster movement without introducing the racketing side effect that Devocub Antichatter has.
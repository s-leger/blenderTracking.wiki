Welcome to the blenderTracking wiki!

When solving for camera motion, narrowing down solve error by hand may be a realy frustrating task. 
Setting track weight according reprojection error solve this issue for camera motion tracking.
Here is a script to automatically set weight of all tracks according error in a single click.

Basically this allow you to **choose the wanted solution error** and get it within a single click,
even with poor tracks (automatic detected feature).

Perfect for automatically tracked movies, with many tracks (motion flow like solving).

*Even a bad track may have a good influence with correct weight.*

## Installation:

* Setup the plugin as usual
* Find it under movie clip -> Tools -> Solve -> Refine solution.

## Usage:

* Start to Solve your motion as usually
* Choose your target solution error, eg: 0.3
* Refine your camera motion path solution.

## Report errors and general feedback:

Should you find an error or want to report success/issues ?
[Issue tracker](https://github.com/s-leger/blenderTracking/issues)


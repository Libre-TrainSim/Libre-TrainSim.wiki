## What type of track do I want to do?
Okay, I think, you know what type of track you want to create under Libre TrainSim. - But lets see, if the Simulator could handle your track in the future. If you are making your first track in Libre TrainSim, its recommended that you start with a small track (Up to 5 km). After that you are able to expand your track anyway.
### What is technical possible with Libre TrainSim:
- Metro / Underground Tracks (which are underground all the time)
- Suburban/Urban Tacks (detailed Cities are possible)
- "Simple" Tracks up to 50 km 
- Tramways (Not tested, but it would work)
- Any kind of Freight Routes 
- (Hyperloop, Mono Rails, Maglev Tracks are possible too. Only at high speed the autopilot could have some problems)

### What is not technical possible with Libre TrainSim (at the moment):
- Tracks with length above 50 km could take very long loading time, and editing the track wouldn't be much fun (If you are ingame, it should be possbile - That feature will be added in the future)
- Editing the elevation profile of the landscape is not possible at time. (If you want to make a mountainous Terrain you have to model it at your own and add it to the track. With some tricks it is very handy though. But prepare yourself to some challanges to this point)
- Tracks with underground rails, which have an End and will become aboveground (Is at this time a bit messy (at the next release, it is planned to be fixed properly)

## Conception of your Track:
It is highly recommended, that you make yourself a plan how you build your track. 
We will add a png file to our floor of our track for orientating where to build tracks later.

### Ficitive Track:
You could make your plan in a graphical Program like Inkscape, or even on a paper. Important is: In the end you will have a .png/jpeg File, which, we could add later to our track.

### Track with real model (get high resolution OSM Image):
You could download Maperative [here](http://maperitive.net/), Unzip it, (on Linux and Mac install Mono before), and start 'Mapertive.exe':
- Set to Transport Map: 'Tools' -> 'Add Web Map' -> 'Transport'
- Clear the Web Cache under 'Tools' -> 'Clear Web Tiles Cache'
- Zoom to your area, you want to snapshot
- Set Printing Bounds  under 'Map' -> 'Set Printing Bounds'
- Zoom out with the mouse wheel, and adjust the blue rect to your wanted *(Because our png image could be very large at the end, dont "mess up" the rect with unused space.)*
- For large tracks a scale of 1:64 458 is recommended (Displayed in the bottom left corner) - Just use the Mousewheel for that. Just apply a nearer zoom, if you really need it, or your track is small enough. *(Important: Memorize your applied scale, you will need it later! 
- Now generate the PNG File under 'Tools' -> 'Export to Bitmap' *(That could take up to 30 Minutes at big maps!)*
- In the end you can find your Image in the folder 'output' in the Maperative Directory.

Now we now should have a plan (.png) where to place some rails and where to place houses, Trees, ...

### Example (downscaled):
![Example Image](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/MapExample.png)

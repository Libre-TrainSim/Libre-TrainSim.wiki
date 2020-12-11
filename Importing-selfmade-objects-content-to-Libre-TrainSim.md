See YouTube-Video: 

First of all: Which types of own content is currently supported?
- Any type of landscape object without animations, without lighs
- Trains (head to "Trains" Article)

What does not work at the moment? (The most features will be added in the next weeks, before releasing v0.8):
- Custom Signals
- Custom Rails

## For what do you need to pay attention?
- The best/only type of 3D Object File Format you should use .obj
- Try to reuse Materials! Under res://Resources/Basic/Materials/ you find many pre-configured Materials. The good aspect at them: They will be updated with newer versions, and will look nicer over the time. If you use your own materials, they won't be updated unless you will update your materials.
- Of course you should pay attention to the vertex count of your object. 
- It is highly recommended to use the metrics in the 3D Creation Programm too. Try to use real scales. -> That will it make much more easier.

## File Structure:
For simple resources you use for a track, it is recommended to create a new Folder with your autor name in `Resources` In there you can save objects, textures, and materials. Saving for example blender files is okay too.

Resources you use for a train, you should save directly in the "Train Folder". For more details read the Train Article.

## Lighting
Lighting is a big problem in GoDot/Libre TrainSim. Because of the engine at time only 8 Light sources can shine at a object / Track Object. So try to use as few lights as possible! Importing lights from 3D Software is not tested. It is highly recommended to light your world separately from the objects. 

**How to add lights:**
Make sure the `Buildings` Node is selected, and press `Ctrl a` or the plus at the top of the item list. Then Search for "light". OmniLights are very recommended. Spotlights are okay too, but in the most cases you wont need them. 

![1](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/ImportingSelfMadeObjects/1.png)

*Make sure, that these lights will be direct childs of the `Buildings` Node. Currently there comes no automatism with it, which looks after it.*

## Materials:
There are many Materials in the `Basics` folder. Try to reuse them as much as you can -> better performance ;). If you want to modify/add another material, you should create your own material and save it to your "author folder". For more information look [here](https://docs.godotengine.org/en/stable/tutorials/3d/spatial_material.html).

## Reusing Objects:
At most times it saves a lot time if you start modelling an object by modifying a existing similar object. Feel free to use .blend files, textures, and materials of the `Basic` folder any time. If you want to reuse some content of other authors, look to the LICENSE file in the authors folder, and check if you could do it. (Or just ask them ;) )

If you want to contribute to the `Basics` folder, just open a new issue on github or do a 

## Licensing:
Please add a `LICENSE` file to your author folder. Recommended Licenses for your content is: https://creativecommons.org/licenses/

If you want to allow that anyone can do anything with your content, then [CC0](https://creativecommons.org/share-your-work/public-domain/cc0/) is the right license for you. For example the `Basics` folder has this license.

### YouTube-Video: [Click Here](https://youtu.be/qZrul1Gagv8)

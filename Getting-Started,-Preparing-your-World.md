Updated for: v0.8
## Prerequisites:
* Minimum Screen Size: 1920*1080
* Mouse highly recommended
* At least a bit of experience in 3D modelling
* Time
* Fun ;)

## Downloading and Installing:
- We will edit a track with the tool, in which Libre TrainSim was created - The Godot Engine. You can get it [here](https://godotengine.org/download/). Download the standard 64 bit version.
- Download the newest Editor Release: https://www.libre-trainsim.de/download/
- After you downloaded both files, you can extract the Godot archive, and simply start the engine - No Installation needed!
- Unzip the Editor.zip to your working directory, where you want to create the track
- After you started Godot Engine, click 'Scan', and select the unzipped folder of the Libre TrainSim sources
- After that you should end up like this (now the project is called Libre TrainSim Editor):

![GoDotProjectOverview](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/GoDotProjectOverview.png)

## First Start:
- To start the project, just double click the project. After that, you should end up like this:

![FirstStartGodot](https://raw.githubusercontent.com/Jean28518/Libre-TrainSim/60a5c58af49d7414f146b9b68743a900bbc3d10a/Documentation/Images/first_start.png)

- Just ignore the Main Menu, and don't change it ;)
- For orientating here is a quick overview of the Interface of the Editor (Just ignore the rest, you won’t need it):

![GoDotInterfaceExplanation](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/GoDotOverviewEdited.png)

## Creating Track:
- For that you have to go to the GoDot FileBrowser, and you have to find the following file 'res://Worlds/RenameMe/RenameMe.tscn':

![PathToWorldPattern](https://raw.githubusercontent.com/Jean28518/Libre-TrainSim/60a5c58af49d7414f146b9b68743a900bbc3d10a/Documentation/Images/where_to_find_new_track.png)

- Rename the folder and the .tscn file same. Choose a name without spaces or very special characters. Examples: 'Hainfurt', 'U2-Nuremberg', 'Tutorials'
- Open your new track by double clicking your renamed .tscn file. 
- Select the 'World' node and insert in the inspector on the right side your FileName like you renamed your track.
- You now should end up like this:

![Renaming Track](https://raw.githubusercontent.com/Jean28518/Libre-TrainSim/60a5c58af49d7414f146b9b68743a900bbc3d10a/Documentation/Images/renaming.png)

- **Great, you did it!**

## How to move in 3D Window, and learning basic controls:
Get familiar with the controls of Godot:
- Look around: Right Mouse Button pressed, and moving mouse 
- Fly around: WASD *(You can combine this with the right mouse button)*
- Changing Fly Speed: Mouse while right Mouse Button pressed
- Zoom: Mouse Wheel without any other keys
- You Select a rail by clicking it to the green or red bulb at the ends of the rail. Try to move it around ;)
- **Please keep in mind: The Libre TrainSim tools itself don't support the undo function. Be very concentrated while editing, especially later in the scenario editor ;)**
- If you don't know where you are, you can select an object in the Scene Tree and press with mouse inside the 3D View 'f'


## Adding the Ground Image for orientating:
Now we need our Track Concept, which we created [here](https://github.com/Jean28518/Libre-TrainSim/wiki/General-Track-Concept). Open your newly created world, select in the Scene Tab the top node 'World', then click on '+', and search for 'MeshInstance', then click on create. Deactivate the visibility of the 'Grass' node in the scene tree, it’s the right icon, which looks like an eye.

![Pic1](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/CreateNewNodeInWorld.png)

 You could give it a special name if you like by double clicking it. Make sure it is selected, and select your Inspector at the right screen.  Select '[empty]' under Mesh, and select 'New QuadMesh'.

![Pic2](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/GroundAddingPlane.png)

Now it will gonna be a bit complex:
You need the meter/pixel ratio of your image. If you were using the osm image, you need to count the pixels of the scale bar in your generated png image. You can find the scale bar at the left bottom corner. I count them with gimp: Open the image with gimp, zoom to the left bottom corner, press 'shift m' and drag the tool along the scale bar. In my case, I counted 97 Pixels. Above the scale bar, there is standing 50 m. So my meter/pixel ratio is 50/97.
Also get the size in pixels of your ground.png file you can find it in gimp with 'alt enter'. In my case, it is 9342 x 7041 Pixels.
Now woe need to get the height and the width of our plane.
In my case:
- X = 9342 * 50/97 = 4815 (m)
- Y = 7041 * 50/97 = 3629 (m)

Now we have our plane size. That we apply to our plane in Godot: 

![Pic3](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/MapPlaneSize.png)

Press 'CTRL+S' ;) Now under the plane settings you will find a material. Create a new Spatial Material, click it, and under albedo you will see a empty texture field. Drag and Drop the large .png image to this empty texture field. This could take some seconds.
After that it will look like this:

![Pic4](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/AfterAddingMapGround.png)

Select the Mesh Instance again. In the Inspector further below, you will find Transformation Settings. Set the Rotation Degrees to: x: -90 y: -90 z: 0
Now you could Adjust the Transformation from the plane your track will start near the origin of the world. Also make sure to set the y coordinate to something below 0:

![Pic5](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/MapPlaneTransformation.png)

Great. Now your world is prepared for building!

Now you are ready for the next chapter: Dos and Don'ts

***

## YouTube-Video: [Click Here](https://youtu.be/HouxburdgH4)
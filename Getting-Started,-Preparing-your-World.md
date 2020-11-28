## Prequisites:
* Powerful PC/Laptop recommended
* Minimum Screen Size: 1920*1080
* Mouse highly recommended
* At least a bit experience in 3D Modeling
* Time
* Fun

## Downloading and Installing:
- We will edit a track with the tool, in which Libre TrainSim was created - The GoDot Engine. You can get it [here](https://godotengine.org/download/). Download the standart 64 bit version.
- Download the Source Code of the newest release of Libre TrainSim [here](https://github.com/Jean28518/Libre-TrainSim/releases) 

![HowToDownloadSourceCode](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/DownloadSourceCode.png)

- After you downloaded both files, you can extract the godot archive, and simply start the engine - No Installation needed!
- Unzip the SourceCode of Libre TrainSim to your working directory, where you want to create the track
- After you started GoDot Engine, click 'Scan', and select the unzipped folder of the Libre TrainSim Souces
- After that you should end up like this:

![GoDotProjectOverview](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/GoDotProjectOverview.png)

## First Start:
- To start the project, just doubleclick the project. After that you should end up like this:

![FirstStartGodot](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/GoDotFirstStart.png)

- Just ignore the Main Menu, and don't change it ;)
- For orientating here is a quick overview of the Interface of the Editor (Just ignore the rest, you wont need it):

![GoDotInterfaceExplanation](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/GoDotOverviewEdited.png)

## Creating Track:
- For that you have to the GoDot FileBrowser, and you have to find the following file 'WorldPattern.tscn':

![PathToWorldPattern](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/PathToWorldPattern.png)

- Rightclick it and select 'Duplicate...', and give it a name. *Example: 'U2-Nuremberg.tscn'*. **Please avoid blanks in the name!** *(Its the Name you see in the End at the Main Menu Track Selection)*
- Rightclick the 'res://' Folder and select 'New Folder...', and give it the name 'Worlds'. **That name never shouldn't be changed**
- Rightclick the new 'Worlds' Folder, and create another new folder which should have the **exact** name as the .tscn file, you previously created *Example: 'U2-Nuremberg'*
- "Drag and Drop" your previously named .tscn File to the new created Folder *Example: 'Worlds/U2-Nuremberg'*
- You now should end up like this:

![PathAfterWorldCreation](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/PathAfterWorldCreation.png)

- Now you can open your new track by doubleclicking it in the File-Manager. You will find a new World with a single rail and a forest. 
- **Great, you did it!**

## How to move in 3D Window, and learning basic controls:
Get familiar with the controls of Godot:
- Look around: Right Mouse Button pressed, and moving mouse 
- Fly aroung: WASD *(You can combine this with the right mouse button)*
- Changing Fly Speed: Mouse While while Richt Mouse Button pressed
- Zoom: Mouse Wheel
- You Select a Rail by clicking it to the green or red bulb at the ends of the rail. Try to move it around ;)
- You can undo changes whith ctrl + z. **Please keep in mind: The Libre TrainSim tools don't support the undo function. So you could just use undo, if you moved some objects around.**
- If you dont know where you are, you can select an object in the Scene Tree and press with mouse inside the 3D View 'f'


## Adding the Ground Image for orientating:
Now we need our Track Concept, which we created [here](https://github.com/Jean28518/Libre-TrainSim/wiki/General-Track-Concept). Open your newly created world, select in the Scene Tab the top node 'World', then click on '+', and search for 'MeshInstance', then click on create. Deactivate the visibilty of the 'Grass' node in the scene tree. its the right icon, which looks like an eye.

![Pic1](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/CreateNewNodeInWorld.png)

 You could give it a special name if you like by doubleclicking it. Make sure it is selected, and select your Inspector at the right screen.  Select '[empty]' under Mesh, and select 'New QuadMesh'.

![Pic2](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/GroundAddingPlane.png)

Now it will gonna be a bit complex:
You need the meter/pixel ratio of your image. If you where using the osm image, you need to count the pixels of the scale bar in your generated png image. You can find the scale bar at the left bottom corner. I count them with gimp: Open the image with gimp, zoom to the left bottom corner, press 'shift m' and drag the tool along the scale bar. In my case I counted 97 Pixels. Above the scale bar there is standing 50m. So my meter/pixel ratio is 50/97.
Also get the size in pixels of your ground.png file you can find it in gimp with 'alt enter'. In my case it is 9342 x 7041 Pixels.
Now woe need to get the height and the width of our plane.
In my case:
- X = 9342 * 50/97 = 4815 (m)
- Y = 7041 * 50/97 = 3629 (m)

Now we have our plane size. That we apply to our plane in GoDot: 

![Pic3](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/MapPlaneSize.png)

Press 'ctrl s' ;) Now under the plane settings you will find a material. Create a new Spatial Material, click it, and under albedo you will see a empty texture field. Drag and Drop the large .png image to this empty texture field. This could take some seconds.
After that it will look like this:

![Pic4](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/AfterAddingMapGround.png)

Select the Mesh Instance again. In the Inspector further below you will find Transformation Settings. Set the Rotation Degrees to: x: -90 y: -90 z: 0
Now you could Adjust the Transformation from the Plane your track will start near the origin of the world. Also make sure to set the y coordinate to something below 0:

![Pic5](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/MapPlaneTransformation.png)

Great. Now your world is prepared for building!

Now you are ready for the next chapert: Dos and Don'ts

***

## YouTube-Video: [Click Here](https://youtu.be/HouxburdgH4)
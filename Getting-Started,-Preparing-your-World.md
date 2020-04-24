## Perquisites:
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


Now you are ready for the next chapert: Dos and Don'ts
## Getting started.
Lets assume, you don't have any Track at first. You can add a Track by drag and drop the file located under `res://addons/Libre_Train_Sim_Editor/Data/Modules/Rail.tscn` into the world (from the FileSystem Tab in the bottom left corner). 

**Please make sure that all rails in the World are a direct child /attached to the `Rails` node in the scene. Otherwise they wont work properly.** *(To do that drag and drop the newly added Rail to the `Rails` node in the scene tree)*

![CorrectSceneTree]()

After that you will see in the Inspector many Variables with them the rail is configured. *You shouldn't change these Script Variables, we will have our own editor for that.* Head over to the Transform Settings of your new Rail. Libre TrainSim just uses the translation and the y Rotation. *Dont rotate your rail over the x or z axis, also never scale it, Libre TrainSim is ignoring them.* Now apply the transform of your first rail, like you want it, or just set the translation and rotation to 0. *It is recommended to set the translation.y to 0. at the beginning* Here you can see which variables you are allowed to change:

![WhichTranslationVariablesCanIUse]()

Congratiolations to your first Rail! From now on we will only use the Libre TrainSim RailBuilder to build further Rails. You Can find him at the right top Corner of GoDot, maybe you have to click on the white arrows to select the RailBuilder:

![WhereToFindRailBuilder]()

Lets see which sections the RailBuilder has:

![SectionsOfRailBuilder]()

1. Here you can rename the Rail, and delete it, if you want. But this function is not different as doing this in the normal scene tree.
2. Here you can add a new Rail. There are Three Modes:
    - *After Rail*: You simply add a new Rail after your current selected Rail. 
    - *Parallel To*: Adding a Rail, which is parallel to the selected one. For more information look further down of this documentation.
    - *Before Rail*: As 'After Rail' But you add this Rail at the green dot of your Track, the Beginning.
3. That are some only read variables. They show the world rotation of the rail, and the world height. Later this will be important for us
4. Here you can define the Rail Type of a Rail. *Currently this Function isn't well implemented* It is recommended to not change this value.
5. Here you can define how much curved the Rail is and how long it is. There are three modes which all have two of these variables:
    - *Length*: You can define how long the rail is (Maximum is 1000) (It is measured in meters)
    - *Radius*: Here you can define how sharp the curve of the track is (Radius of the imagined Rail Circle) (It is measured in meters). 
        - 100: very sharp
        - 10000: almost staight
        - 0: straight
    - *Angle*: Here you can define how much the Rail will change its world rotation (It is measured in degrees). That is very helpful for building switches later.
If you don't know which Mode is the best, I personally recommend 'Length - Radius' or 'Length - Angle'. I personally use 'Length - Angle' in the most cases in building rails.
6. Here you can set the slope settings of the tracks. For more information look further down of this documentation. Just ignore this for now
7. Here you can set the tendency settings of the tracks. For more information look further down of this documentation. Just ignore this for now
8. To save and apply the Rail Configuration you have to press 'Update' **But for that there is no undo function!**
9. Here is the rail connector. For more information look further down of this documentation. Just ignore this for now


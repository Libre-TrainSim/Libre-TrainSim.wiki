## Getting started.
Lets assume, you don't have any Track at first. You can add a Track by drag and drop the file located under `res://addons/Libre_Train_Sim_Editor/Data/Modules/Rail.tscn` into the world (from the FileSystem Tab in the bottom left corner). 

**Please make sure that all rails in the World are a direct child /attached to the `Rails` node in the scene. Otherwise they wont work properly.** *(To do that drag and drop the newly added Rail to the `Rails` node in the scene tree)*

![CorrectSceneTree](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/CorrectSceneTree.png)

After that you will see in the Inspector many Variables with them the rail is configured. *You shouldn't change these Script Variables, we will have our own editor for that.* Head over to the Transform Settings of your new Rail. Libre TrainSim just uses the translation and the y Rotation. *Dont rotate your rail over the x or z axis, also never scale it, Libre TrainSim is ignoring them.* Now apply the transform of your first rail, like you want it, or just set the translation and rotation to 0. *It is recommended to set the translation.y to 0. at the beginning* Here you can see which variables you are allowed to change:

![WhichTranslationVariablesCanIUse](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/WhichTranslationCouldIChange.png)

Congratiolations to your first Rail! From now on we will only use the Libre TrainSim RailBuilder to build further Rails. You Can find him at the right top Corner of GoDot, maybe you have to click on the white arrows to select the RailBuilder:

![WhereToFindRailBuilder](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/WhereToFindRailBuilder.png)

Lets see which sections the RailBuilder has:

![SectionsOfRailBuilder](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/SectionsOfRailBuilder.png)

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

## Basics in Rail Building:
- ![SimpleRail](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/SimpleRail.png) Every Rail has a start and an end point. The green one is the start point, the red one the end point. 
- You can select a rail by clicking on the start or end point of a rail. For now I did't found any good way to hide the gizmo of GoDot, so sometimes it is a bit annoying selecting another rail. Keep attention, that you dont accidentely  move or rotate the rail. If this happens simply press `ctrl z`. Make sure you have the "Select Mode" enabled (Hotkey: "Q") Sometimes it changes if you press e, r or t.
- The path finding for trains later goes over position searching. Also it will compare the rotations of the Rail. But both detections are having some tolerance, so a track which isn't to 100% perfect connected to a rail is also detected as connected. Here are some examples:
    - ![WellConnected](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/WellConnected.png) These Rails are well connected, the train will drive perfectly over it.
    - ![NotWellConnectedButTrainWillDetectIt]() These Rails are very messy connected, but the train should drive over it as well
    - ![NotConnected1](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/NotConnected1.png) The Position of both rails is perfect, but the rotation is too different. The train wont drive over this.
    - ![NotConnected2](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/NotConnected2.png) The rotation of both rails is perfect, but the distance between them is to wide. So the train won't drive over this as well.
- **Is there any other 'Connection' between the rails except the same location and rotation?** No, theres no further magic. The Route for all trains is gonna be calculated at every start of the game based on the location and rotation. 
- **So how do switches work technically?** Libre TrainSim doesn't have real switches. Sure you can imagine how to build simple switches: Just by adding another Rail to the end of a rail. So in the end two or even more rails are "connected" to the end of a rail. Two define which direction of the switch a train should drive you tell him in his Route settings, which continuing rail he should take. If you dont "tell" it him, it simply takes the first one, he finds. But no fear, we will come to this later.
- **My slope or tend doesn't mach to the "connected" rail will that be a problem for Libre TrainSim?** No, it only uses rotation and location for the rail. 

Now you should be able to build a one way line witch curves. But lets get to some interesting points, the switches.

## Switches - How to build:
### Basic Switch:
- Determine where your switch should start. In my case it starts at an end point of a rail
- I select the rail, and in the rail builder I select `After Rail` and `New Rail`. Now you should end up something like this:

![BasicSwitch1](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/BasicSwitch1.png)

- Now select the first Rail, and add a new Rail after it again, change the Radius or Angle, and update it.

![BasicSwitch2](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/BasicSwitch2.png)

*Congratulations! You builded your first switch!

### Advanced Switch (splitting oneway to double way):
- Start with a simple rail, add a rail after it, and adjust the length of it. (It will later be the length of the whole curve) For Example: 150m.
- After that add a rail to the newly created Rail again. You sould noe end up like this:

 ![AdvancedSwitch1_1](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/AdvancedSwitch1_1.png)

- Select the third rail (newest) and add a parallel Rail to it, set the distance for ecample to 4.5
- Select the new one, end press at the Rail Connector under Second Rail `Select` and choose `Beginning`
- Select the very first rail, end press at the Rail Connector under First Rail `Select` and choose `End`
- In the end select `Connect`

 ![AdvancedSwitch1_2](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/AdvancedSwitch1_2.png)

- The result should look like this:

 ![AdvancedSwitch1_3](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/AdvancedSwitch1_3.png)


### Advanced Switch (In a Curve):
- Start with a simple Rail, add a Rail after it, and set that for example to Angle: 10, Length: 100, add another Rail After it, and add a parallel Rail Whith the distance of -4.5 to it. In the End it should look like this:

![AdvancedSwitch2_1](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/AdvancedSwitch2_1.png)

- Select the first Rail, add a rail after it, set the new rails angle to the same as the other switch leg. In my case 10. And reduce the length as much as a straight line could be layed between the new leg and the other parallel rail. A bit trial and error. In my case length 45 looks good:

![AdvancedSwitch2_2](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/AdvancedSwitch2_2.png)

- In the end just connect the both rails with the Rail Connector. (as in the switch above described) And we get a nice curvy switch. **Attention: The Rail connector only works, if the rotation at the start end at the end are the same!!** In our case the end rotation of the first rail is 10, and the beginning rotation of the second one is 10. So it works perfectly:

![AdvancedSwitch2_3](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/AdvancedSwitch2_3.png)

### Advances Switch: Cross
You wont learn anything new in here, but its good to know.

- Start with a simple Rail, add 3 rails with the same distance (example 50) after it, and in the end the "end" rail, which could be as long as you want. After it ad some parallel rails (example distance 4.5) as shown below:

![AdvancedSwitch3_1](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/AdvancedSwitch3_1.png)

- Connect with the rail connector follwing rails: 1 and 2, 3 and 4.

![AdvancedSwitch3_2](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/AdvancedSwitch3_2.png)

- In the End connect 5 and 6 via the rail connector. You can now delete some Rails, if you want.


![AdvancedSwitch3_3](https://github.com/Jean28518/Libre-TrainSim/blob/master/Documentation/Images/BuildingRails/AdvancedSwitch3_3.png)

---

With this knowlege you now sould build every kind of switch. It is recommended not to start building a big central station at the beginning, but with the time you get a feeling for it, so later big train stations shouldn't be any problem anymore.
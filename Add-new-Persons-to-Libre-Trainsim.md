Written for: Version 0.8

1. Create a Human in [MakeHuman Community](http://www.makehumancommunity.org/)
    - Geometries -> Eyes : Low-Poly is enough
    - Geometries -> Topologies: Female/Male generic is recommended
    - Pose/Animate -> Skeleton: Game engine
    - Pose/Animate -> Pose: Standing 02 recommended
    - Export the person in the end to a .dae file
2. Animate in Blender
    - Open Animation.blend file in /src/Basics/Persons/
    - Import the .dae file
    - Remove the other person with all components in the scene tree. 
    - Head over to animation Tab 
    - Select your Person in the scene tree and go to Pose Mode
    - Fit the animations "Walking", "Sitting", and "Standing" to your needs. 
    - Export the file as GLTF to the Libre TrainSim Resources folder.
3. Open Godot Engine with Libre TrainSim Project
    - Open the GLTF file as New Inherited
    - Check in the Animation Player the Animations *(If not every Animation could be found, select every action in blender and click the "New" Icon next to the Action Name. Repeat exporting to GLTF and the step above)*
    - If everything is fine, rename the RootNode of the Person to 'VisualInstance', and save it as .tscn file.
    - Head over to world.gd and search for 'personVisualInstancesPathes'
    - Insert here the path of your saved .tscn file.
    - Edit the new added .material files, and set the roughness higher. There seems to be a shineness bug in the import process.
    - From now your added person should work fine!
    

If you want, you could do your own method. In the end we need at least a root Node called 'VisualInstance' and a child called 'AnimationPlayer' which can play the animations: 'Walking', 'Sitting', and 'Standing'. All animations don't have the loop option active.
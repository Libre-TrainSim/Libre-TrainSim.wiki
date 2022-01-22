- **BackUp your Track Files before updating**

- Always check all 3 files `.tscn`, `.save` and `-scenarios.cfg` when applying changes!

- This tool could help you: https://www.server-jean.de/LibreTrainSim/tools/mass_replacement.zip

- Resources were moved. 
    + rename all `res://Resources/Basic/...` to `res://Resources/...`. 
    + rename all `res://addons/Libre_Train_Sim_Editor/Data/...` to `res://Data/...`

- In the `.tscn` file, remove both Grass nodes and the grass Resources:
```
[ext_resource path="res://Resources/Basic/Grass.material" type="Material" id=3]
[ext_resource path="res://Resources/Basic/Materials/Grass.tres" type="Material" id=26]
[ext_resource path="res://Resources/Basic/grass.obj" type="ArrayMesh" id=32]

...

[node name="Grass" type="Spatial" parent="."]

[node name="grass" type="MeshInstance" parent="Grass"]
transform = Transform( 1, 0, 0, 0, 1, 0, 0, 0, 1, -0.0551109, -0.483741, -0.0448751 )
material_override = ExtResource( 26 )
mesh = ExtResource( 32 )
material/0 = null
```

- Some variables were renamed
    + rename `onRailPosition` to `on_rail_position`
    + rename `attachedRail` to `attached_rail`
    + rename `onRailPosition` to `on_rail_position`
    + rename `attachedRail` to `attached_rail`
    + rename `setPassAtH` to `set_pass_at_h`
    + rename `setPassAtM` to `set_pass_at_m`
    + rename `setPassAtS` to `set_pass_at_s`
    + rename `blockSignal` to`is_block_signal`


- In the .tscn file the resources following paths should be updated to (The ids could differ):
    - rename `res://Resources/Basic/BasicSun.tscn` to `res://Resources/Enviroment/BasicSun.tscn`
    - rename `res://Resources/Basic/BasicWorldEnviroment.tres` to `res://Resources/Enviroment/BasicWorldEnviroment.tres`
    - Remove following lines of the end of the `.tscn` file: 
        - `[ext_resource path="res://addons/jean28518.jTools/jSaveManager/jSaveModule.tscn" type="PackedScene" id=1]`
        - `[node name="jSaveModule" parent="." instance=ExtResource( 1 )]`
        - `save_path = "res://Worlds/TRACKNAME/TRACKNAME.save"'`, 


- Some signals were renamed:
    - rename `res://addons/Libre_Train_Sim_Editor/Data/Modules/SpeedLimit.tscn` to `res://Data/Modules/SpeedLimit_Lf7.tscn`
    - rename `res://addons/Libre_Train_Sim_Editor/Data/Scripts/SpeedLimit.gd` to `res://Data/Scripts/SpeedLimitSignal.gd`
    - rename `res://addons/Libre_Train_Sim_Editor/Data/Modules/WarnSpeedLimit.tscn` to `res://Data/Modules/WarnSpeedLimit_Lf6.tscn`
    - rename `res://addons/Libre_Train_Sim_Editor/Data/Scripts/WarnSpeedLimit.gd` to `res://Data/Scripts/SpeedLimitWarnSignal.gd`

- In the *-scenarios.cfg file:
    - Make sure if a `[Main]` section exists at the end of the file to delete this!
    - Delete Line: `[Scenarios]`
    - rename `sData` to `scenario_data`
    - rename `Data` to `world_config`
    - rename `List` to `scenario_list`
    - rename `[WorldConfig]` to `[Main]`
    - rename `setPassAtH` to `set_pass_at_h`
    - rename `setPassAtM` to `set_pass_at_m`
    - rename `setPassAtS` to `set_pass_at_s`
    - rename `blockSignal` to`is_block_signal`

- Copy the associated Resources Folder and Worlds folder into your Libre TrainSim Editor folder

- Import the the resources with [libre trainsim resources importer](https://github.com/Jean28518/Libre-TrainSim-Resource-Importer)

- Have fun editing in Libre TrainSim Ingame Track Editor
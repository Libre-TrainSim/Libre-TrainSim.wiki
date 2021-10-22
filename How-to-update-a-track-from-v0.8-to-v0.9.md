- **BackUp your Track Files before updating**

- In the .save file all .obj pathes should be changed.  E.g. `res://Resources/Basic/platform_light_1_double.obj` changed to `res://Resources/Basic/Objects/platform_light_1_double.obj`. This tool could help you: https://www.server-jean.de/LibreTrainSim/tools/mass_replacement.zip
    - rename `onRailPosition` to `on_rail_position`
    - rename `attachedRail` to `attached_rail`

- In the .tscn file the resources following paths should be updated to (The ids could differ):
    - `[ext_resource path="res://Resources/Basic/Objects/grass.obj" type="ArrayMesh" id=32]`
    - `[ext_resource path="res://Resources/Basic/Enviroment/BasicSun.tscn" type="PackedScene" id=38]`
    - `[ext_resource path="res://Resources/Basic/Enviroment/BasicWorldEnviroment.tres" type="Environment" id=18]`
    - In the end of file following line should be added in the end of tscn: `[node name="jSaveModuleScenarios" parent="." instance=ExtResource( 1 )]` The ExtResource id has to be changed to the source of JSaveModule.tscn (can be found in the first lines of the file)
    - rename `onRailPosition` to `on_rail_position`
    - rename `attachedRail` to `attached_rail`
    - rename `setPassAtH` to `set_pass_at_h`
    - rename `setPassAtM` to `set_pass_at_m`
    - rename `setPassAtS` to `set_pass_at_s`
    - rename `blockSignal` to`is_block_signal`
    - rename `res://addons/Libre_Train_Sim_Editor/Data/Modules/SpeedLimit.tscn` to `res://addons/Libre_Train_Sim_Editor/Data/Modules/SpeedLimit_Lf7.tscn`
    - rename `res://addons/Libre_Train_Sim_Editor/Data/Scripts/SpeedLimit.gd` to `res://addons/Libre_Train_Sim_Editor/Data/Scripts/SpeedLimitSignal.gd`
    - rename `res://addons/Libre_Train_Sim_Editor/Data/Modules/WarnSpeedLimit.tscn` to `res://addons/Libre_Train_Sim_Editor/Data/Modules/WarnSpeedLimit_Lf6.tscn`
    - rename `res://addons/Libre_Train_Sim_Editor/Data/Scripts/WarnSpeedLimit.gd` to `res://addons/Libre_Train_Sim_Editor/Data/Scripts/SpeedLimitWarnSignal.gd`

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
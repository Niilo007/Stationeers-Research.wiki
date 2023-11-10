* [Home](../wiki)
* [Misc](../wiki/Misc#misc)

------------------------------------------------------------------------------------------------------------------------------------------------

# Misc

------------------------------------------------------------------------------------------------------------------------------------------------

  * [Kit (Trigger Plate)](../wiki/Sensors#kit-Trigger-Plate)
    * [Structure (Trigger Plate (Small))](../wiki/Sensors#structure-Trigger-Plate-Small)
    * [Structure (Trigger Plate (Medium))](../wiki/Sensors#structure-Trigger-Plate-Medium)
    * [Structure (Trigger Plate (Large))](../wiki/Sensors#structure-Trigger-Plate-large)

------------------------------------------------------------------------------------------------------------------------------------

# Sensors

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Igniter)

| Kit (Igniter) |||
| --- | --- |--- |
| ![]()| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ❌
| Prefab Hash | 890106742
| Prefab Name | ItemIgniter
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes#item-classes)           | None |0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA 
| [Autoignition](../wiki/Autoignition) Temperature | NA

| Made In |[Tool Manufactory T1](../wiki/Fabricators#structure-tool-manufactory) | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory)|
| --- | --- |--- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState4.png "Tool Manufactory T1")](../wiki/Fabricators#structure-tool-manufactory)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time                                       | 
| Energy                                     | 500 |
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 3g  | 3g 

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Igniter)

> It gets the party started. Especially if that party is an explosive gas mixture.

* Produces a spark, and adds 500J to the local atmosphere, when activated.
* Does not require or use any power.
* Can be activated by hand, or with logic.
* Easy way to activate it remotely is with a [power control](../wiki/Circuit-Boards#power-control) circuitboard in a [console](../wiki/consoles#structure-console).

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHighCrit.png)|
|:-----:|
|**Ignition Source!**|

| Igniter |||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ❌ 
| Nameable    | ✔
| Prefab Hash | 1005491513
| Prefab Name | StructureIgniter
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA  
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Igniter)](#kit-Igniter) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

| Placement        |            | | Dimensions |       |
|------------------|------------|-|------------|-------|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [On](../wiki/Logic-Types#On)                                     | bool   | 0           | 1           | ✔    | ✔    | Activate spark.
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | 1005491513  | 1005491513  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |             |             | ✔    | ❌   |

| Connections             | Port     | Description                 |
|-------------------------|----------|-----------------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------
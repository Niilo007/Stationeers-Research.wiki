* [Home](../wiki)
* [Autominers](../wiki#Autominers)
  * [Kit (Deep Miner)](../wiki/Autominers#kit-deep-miner)
    * [Structure (Deep Miner)](../wiki/Autominers#structure-deep-miner)
  * [Kit (Autominer Small)](../wiki/Autominers#kit-autominer-small)
    * [Structure (Autominer Small)](,,/wiki/Autominers#structure-autominer-small)
  * [Kit (OGRE)](../wiki/Autominers#kit-ogre)
    * [Structure (OGRE)](../wiki/Autominers#structure-ogre)
  * [Kit (AIMeE)](../wiki/Autominers#kit-aimee)
    * [AIMeE Bot](../wiki/Autominers#aimee-bot)

--------------------------------------------------------------------------------------------------------------------------------------------

# Autominers

------------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Deep Miner)

> Creates [Structure (Deep Miner)](#Structure-Deep-Miner) which can drill through the terrain into bedrock to mine [Dirty Ore]().

------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Deep Miner)

> Drills through terrain until it hits bedrock. Once inside bedrock [Dirty Ore]() is produced roughly every 90s.

------------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Autominer Small)

------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Autominer Small)

> The [Recurso](../wiki/Factions#recurso-espaciais) SquareDig autominer is a structure that when built will mine a vertical 2x2 shaft until it hits bedrock. The autominer can be connected to a chute system, and is controllable by a logic network. Note that the autominer outputs more [ore](../wiki/ores#ores) than a conventional [Mining Drill](../wiki/Tools#Mining-Drills) over the same area.

------------------------------------------------------------------------------------------------------------------------------------------------

## Kit (OGRE)

> Creates a [OGRE](#Structure-OGRE).

------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (OGRE)

> The [Recurso](../wiki/Factions#recurso-espaciais) OGRE (Orthogonal Ground Rotating Excavator) is a base structure with attached mining vehicle, which will mine a horizontal shaft up to X meters long. When full, the mining vehicle will return to the base to empty itself, before returning to dig. If it encounters empty space, it will also return to base and await instruction. The unit will return if deactivated.
>      
> The OGRE can be connected to a chute system, and is controllable by a logic network. Note that the OGRE outputs more [ore](../wiki/ores#ores) than a conventional [Mining Drill](../wiki/Tools#Mining-Drills) over the same area, due to more efficient processing.
>
> **MODES**
>
> Idle - 0
> Mining - 1
> Returning - 2
> DepostingOre - 3
> Finished - 4

------------------------------------------------------------------------------------------------------------------------------------------------

## Kit (AIMeE)

| Kit (AIMeE)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/ItemKitAIMeE.gif)| | 
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ | <!--❌ ✔-->
| Prefab Hash | 496830914
| Prefab Name | ItemKitAIMeE
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes)           | None | 0  <!--✅Confirmed 19.10.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1  <!--✅Confirmed 19.10.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300  -->

| Made In | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)| 
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)|
| Time | |
| Energy | 2200 | 
| [Gold `Au`](../wiki/Reagents#Gold-au-)     | 5g | 
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 5g | 
| [Steel](../wiki/Reagents#Steel)            | 22g | 
| [Electrum](../wiki/Reagents#Electrum)      | 15g | 
| [Invar](../wiki/Reagents#Invar)            | 7g | 
| [Constantan](../wiki/Reagents#Constantan)  | 8g | 
| [Astroloy](../wiki/Reagents#astroloy)      | 10g | 

------------------------------------------------------------------------------------------------------------------------------------------------

## AIMeE Bot

> Designed by - presumably drunk - [Norsec](../wiki/Factions#norsec) roboticists, AIMeE (or Automated Independent Mechanical Entity) can be a [Stationeer's](../wiki/Factions#stationeers) best friend, or tiresome nemesis, or both several times in the same day. 
>      
> Intended to unearth and retrieve ores automatically, the unit requires basic programming knowledge to operate, and [IC Editor Motherboard](../wiki/Computers#ic-editor-motherboard).
> 
> AIMEe has 7 modes:
>
> RobotMode.None         = 0 = Do nothing  
> RobotMode.Follow       = 1 = Follow nearest player  
> RobotMode.MoveToTarget = 2 = Move to target in straight line  
> RobotMode.Roam         = 3 = Wander around looking for ores in 15 co-ords radius  
> RobotMode.Unload       = 4 = Unload in chute input or chute bin within 3 meters / 1.5 large grids  
> RobotMode.PathToTarget = 5 = Path(find) to target  
> RobotMode.StorageFull  = 6 = Automatic assigned state, shows when storage slots are full  

* See [RobotMode](../wiki/Stationeers-MIPS#robotmode) for useful constants.
* [TargetX](../wiki/Logic-Types#TargetX), [TargetY](../wiki/Logic-Types#TargetY) and [TargetZ](../wiki/Logic-Types#TargetZ) will reset if the [IC](../wiki/Programmable-Chips#programmable-chips) chip is removed and re-inserted.
* []()<details><summary>Behaviour:</summary>    
  * When in RobotMode.None
    * Do nothing.
  * When in RobotMode.Follow
    * Follow closest player.
  * When in RobotMode.MoveToTarget
    * Go towards target coordinates in a straight line.
    * When at target coordinates --> RobotMode.None
      * All 3 coordinates must match.
    * The target variables can be updated on the fly.
  * When in RobotMode.Roam
    * Go to ore and mine it.
    * After completing a mining action --> RobotMode.None

| AIMeE Bot | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/Robot.gif)| ||
|____________ **General** ____________| ____________ | ____________
| Paintable   | ✔ |
| Prefab Hash | 434786784
| Prefab Name | Robot
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (AIMeE)](#kit-AIMeE) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 5W                | 5W 
| Heat Generation                   |                   |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#Mode)                                 | int    | 0          | 6          | ✔    | ✔    | 
| [Error](../wiki/Logic-Types#Error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [PressureExternal](../wiki/Logic-Types#PressureExternal)         | float  | 0          |            | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [TemperatureExternal](../wiki/Logic-Types#TemperatureExternal)   | float  | 0          |            | ✔    | ❌   |
| [PositionX](../wiki/Logic-Types#PositionX)                       | float  |            |            | ✔    | ❌   |
| [PositionY](../wiki/Logic-Types#PositionY)                       | float  |            |            | ✔    | ❌   |
| [PositionZ](../wiki/Logic-Types#PositionZ)                       | float  |            |            | ✔    | ❌   |
| [VelocityMagnitude](../wiki/Logic-Types#VelocityMagnitude)       | float  | 0          |            | ✔    | ❌   |
| [VelocityRelativeX](../wiki/Logic-Types#VelocityRelativeX)       | float  |            |            | ✔    | ❌   |
| [VelocityRelativeY](../wiki/Logic-Types#VelocityRelativeY)       | float  |            |            | ✔    | ❌   |
| [VelocityRelativeZ](../wiki/Logic-Types#VelocityRelativeZ)       | float  |            |            | ✔    | ❌   |
| [TargetX](../wiki/Logic-Types#TargetX)                           | float  |            |            | ❌   | ✔    |
| [TargetY](../wiki/Logic-Types#TargetY)                           | float  |            |            | ❌   | ✔    |
| [TargetZ](../wiki/Logic-Types#TargetZ)                           | float  |            |            | ❌   | ✔    |
| [MineablesInVicinity](../wiki/Logic-Types#MineablesInVicinity)   | int    | 0          |            | ✔    | ❌   |<!--✅Confirmed 19.10.2023✅-->
| [MineablesInQueue](../wiki/Logic-Types#MineablesInQueue)         | int    | 0          |            | ✔    | ❌   |<!--✅Confirmed 19.10.2023✅-->
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#Mode) | Name | Description 
|------|--------------|--------------|
| 0    | None         | Do nothing  
| 1    | Follow       | Follow nearest player  
| 2    | MoveToTarget | Move to target in straight line  
| 3    | Roam         | Wander around looking for ores in 15 co-ords radius  
| 4    | Unload       | Unload in chute input or chute bin within 3 meters / 1.5 large grids  
| 5    | PathToTarget | Path(find) to target  
| 6    | StorageFull  | Automatic assigned state, shows when storage slots are full  

| Slot | Name        | [Class](../wiki/Item-Classes) | Icon | ------- | Slot | Name        | [Class](../wiki/Item-Classes) | Icon |
| ---- | ----------- | ----------------------------- | ---- | ------- | ---- | ----------- | ----------------------------- | ---- |
| 0    | Battery|[Battery](../wiki/Batteries#batteries)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)|| 1    | Programmable Chip|[Programmable Chip](../wiki/Programmable-Chips)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Programmable%20Chip%2070x70.png)
| 2    | Ore|[Ore](../wiki/ores#ores)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 3    | Ore|[Ore](../wiki/ores#ores)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)
| 4    | Ore|[Ore](../wiki/ores#ores)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 5    | Ore|[Ore](../wiki/ores#ores)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)
| 6    | Ore|[Ore](../wiki/ores#ores)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 7    | Ore|[Ore](../wiki/ores#ores)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)
| 8    | Ore|[Ore](../wiki/ores#ores)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 9    | Ore|[Ore](../wiki/ores#ores)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#Occupied)                                | bool   | 0          | 1          | ✔    | ❌   | 0-9
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                        | int    |            |            | ✔    | ❌   | 0-9
| [Quantity](../wiki/Logic-Types#Quantity)                                |        | 0          |            | ✔    | ❌   | 0-9
| [Damage](../wiki/Logic-Types#Damage)                                    | float  | 0          | 1          | ✔    | ❌   | 0-9
| [Charge](../wiki/Logic-Types#Charge-1)             | float  | 0          |            | ✔    | ❌   | 0 <!--✅Confirmed 19.10.2023✅-->
| [ChargeRatio](../wiki/Logic-Types#ChargeRatio)                          | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0-9
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |        | 0          |            | ✔    | ❌   | 0-9

------------------------------------------------------------------------------------------------------------------------------------------------
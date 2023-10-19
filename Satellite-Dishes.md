* [Home](../wiki)
* [Trading](../wiki/Trading#Trading)
* [Satellite Dishes](../wiki/Satellite-Dishes#Satellite-Dishes)
  * [Kit (Small Satellite Dish)](../wiki/Satellite-Dishes#Kit-Small-Satellite-Dish)
    * [Structure (Small Satellite Dish)](../wiki/Satellite-Dishes#structure-Small-Satellite-Dish)
  * [Kit (Medium Satellite Dish)](../wiki/Satellite-Dishes#Kit-Medium-Satellite-Dish)
    * [Structure (Medium Satellite Dish)](../wiki/Satellite-Dishes#structure-Medium-Satellite-Dish)
  * [Kit (Large Satellite Dish)](../wiki/Satellite-Dishes#Kit-Large-Satellite-Dish)
    * [Structure (Large Satellite Dish)](../wiki/Satellite-Dishes#structure-Large-Satellite-Dish)

---------------------------------------------------------------------------------------------------------------------------

# Satellite Dishes

---------------------------------------------------------------------------------------------------------------------------

## Kit (Small Satellite Dish)

| Kit (Small Satellite Dish) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Trade/ItemKitSmallSatelliteDish.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | 
| Prefab Hash| 1960952220
| Prefab Name| ItemKitSmallSatelliteDish
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes)           | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!--℃-->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | 
| Energy| 500 | 
| [Gold `Au`](../wiki/Reagents#Gold-Au-)| 5g | 5g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-)| 10g | 10g |

---------------------------------------------------------------------------------------------------------------------------

### Structure (Small Satellite Dish)

> This small communications unit can be used to communicate with nearby [trade vessels](../wiki/Trading#trader-ships).
>
> When connected to a [Computer](../wiki/Computers#structure-computer) containing a [Communications Motherboard](../wiki/Computers#communications-motherboard), a [Landingpad Center](), and a [Vending Machine](), this allows [Stationeers](../wiki/Factions#stationeers) to contact traders. Adjust its horizontal and vertical attributes either directly or through logic.
* Rotation Rates:
  * Horizontal = ~5°/Tick
  * Vertical = ~5°/Tick
* []()<details><summary>Power use details:</summary>    
  | State         | Power Usage | Setting |
  |---------------|-------------|---------|
  | Interrogating | 200W        | 200     |
  | Resolving     | 20W         | 200     |
  | Idle          | 10W         | 200     |
  |               |             |         |
  | Interrogating | 100W        | 100     |
  | Resolving     | 10W         | 100     |
  | Idle          | 10W         | 100     |
  |               |             |         |
  | Interrogating | 50W         | 50      |
  | Resolving     | 5W          | 50      |
  | Idle          | 10W         | 50      |

| Small Satellite Dish|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Trade/StructureSmallSatelliteDish.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Prefab Hash | -2138748650
| Prefab Name | StructureSmallSatelliteDish
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Small Satellite Dish)](#kit-Small-Satellite-Dish) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Iron Sheets](../wiki/Materials#iron-sheets) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#Angle-Grinders)
| Upgrade Cost | [Cable Coil](../wiki/Cables#cable-coil) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 5W                | 200W
| Heat Generation                   |                   | 

| Placement|||Dimensions ||
|-|-|-|-|-|
| Snapping         | Small Grid      || Length | 3
| Rotation         | Horizontal Only || Height | 4
| Required Support | Frame           || Width  | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min | Max | Read | Write | Device Specific Behaviours |
| -------------------------------------------------------------------- | ------ | --- | --- | ---- | ----- | --------------------------- |
| [Power](../wiki/Logic-Types#power)                                   | bool   | 0   | 1   | ✔    | ❌     |
| [Error](../wiki/Logic-Types#error)                                   | bool   | 0   | 1   | ✔    | ❌     |
| [Activate](../wiki/Logic-Types#activate)                             | bool   | 0   | 1   | ✔    | ✔      | Interrogate / Request to land
| [Setting](../wiki/Logic-Types#Setting)                               | int    | 50  | 200 | ✔    | ✔      | Power setting, in [Watts]().
| [Horizontal](../wiki/Logic-Types#Horizontal)                         | float  | 0   | 360 | ✔    | ✔      |
| [Vertical](../wiki/Logic-Types#Vertical)                             | float  | 0   | 90  | ✔    | ✔      |
| [On](../wiki/Logic-Types#on)                                         | bool   | 0   | 1   | ✔    | ✔      |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int    | -1  | 20  | ✔    | ❌     |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int    | -2138748650| -2138748650| ✔ | ❌ |
| [SignalStrength](../wiki/Logic-Types#SignalStrength)                 | float  | -1  | 1   | ✔    | ❌     |
| [SignalID](../wiki/Logic-Types#SignalID)                             | int    |     |     | ✔    | ❌     |
| [InterrogationProgress](../wiki/Logic-Types#InterrogationProgress)   | float  | -1  | 1   | ✔    | ❌     |
| [TargetPadIndex](../wiki/Logic-Types#TargetPadIndex)                 | int    |     |     | ✔    | ✔      |
| [SizeX](../wiki/Logic-Types#SizeX)                                   | int    | -1  |     | ✔    | ❌     |
| [SizeZ](../wiki/Logic-Types#SizeZ)                                   | int    | -1  |     | ✔    | ❌     |
| [MinimumWattsToContact](../wiki/Logic-Types#MinimumWattsToContact)   | float  | -1  |     | ✔    | ❌     |
| [WattsReachingContact](../wiki/Logic-Types#WattsReachingContact)     | float  | -1  |     | ✔    | ❌     |
| [ContactTypeId](../wiki/Logic-Types#ContactTypeId)                   | int    |     |     | ✔    | ❌     |
| [ReferenceId](../wiki/Logic-Types#referenceid)                       | int    |     |     | ✔    | ❌     |

|Connections              |          |
|-------------------------|----------|
| Data                    | 0
| Power Input             | 1

--------------------------------------------------------------------------------------------------------------------------- 

## Kit (Medium Satellite Dish)

--------------------------------------------------------------------------------------------------------------------------- 

### Structure (Medium Satellite Dish)

--------------------------------------------------------------------------------------------------------------------------- 

## Kit (Large Satellite Dish)

--------------------------------------------------------------------------------------------------------------------------- 

### Structure (Large Satellite Dish)

--------------------------------------------------------------------------------------------------------------------------- 
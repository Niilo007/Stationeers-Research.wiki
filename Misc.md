* [Home](../wiki)
* [Misc](../wiki/Misc#misc)
  * [Empty Can](../wiki/Misc#empty-can)
  * [Kit (Igniter)](../wiki/Misc#kit-igniter)
    * [Structure (Igniter)](../wiki/Misc#structure-Igniter)
  * [Kit (Stairs)](../wiki/Misc#kit-Stairs)
    * [Structure (Stairs)](../wiki/Misc#structure-stairs)
    * [Structure (Stairs with Rails)](../wiki/Misc#structure-stairs-with-rails)
    * [Structure (Stairs with Rail (Left))](../wiki/Misc#structure-stairs-with-rail-Left)
    * [Structure (Stairs with Rail (Right))](../wiki/Misc#structure-stairs-with-rail-right)
  * [Kit (Ladder)](../wiki/Misc#kit-ladder)
    * [Structure (Ladder)](../wiki/Misc#structure-ladder)
    * [Structure (Ladder End)](../wiki/Misc#structure-ladder-end)
  * [Kit (Elevator)](../wiki/Misc#kit-Elevator)
    * [Structure (Elevator Level)](../wiki/Misc#structure-Elevator-Level)
    * [Structure (Elevator Shaft)](../wiki/Misc#structure-Elevator-Shaft)
  * [Kit (Cable Fuses)](../wiki/Misc#kit-cable-fuses)
    * [Structure (Fuse (1kW))](../wiki/Misc#structure-fuse-1kw)
    * [Structure (Fuse (5kW))](../wiki/Misc#structure-fuse-5kw)
    * [Structure (Fuse (50kW))](../wiki/Misc#structure-fuse-50kw)
    * [Structure (Fuse (100kW))](../wiki/Misc#structure-fuse-100kw)
  * [Kit (Pipe Heater Kit (Gas))](../wiki/Misc#kit-pipe-heater-kit-gas)
    * [Structure (Pipe Heater (Gas))](../wiki/Misc#structure-pipe-heater-Gas)
  * [Kit (Pipe Heater Kit (Liquid))](../wiki/Misc#kit-pipe-heater-kit-Liquid)
    * [Structure (Pipe Heater (Liquid))](../wiki/Misc#structure-pipe-heater-liquid)
  * [Kit (Pipe Meter)](../wiki/Misc#kit-pipe-meter)
      * [Structure (Pipe Meter)](../wiki/Misc#structure-pipe-meter)
  * [Kit (Liquid Pipe Meter)](../wiki/Misc#kit-Liquid-pipe-meter)
      * [Structure (Liquid Pipe Meter)](../wiki/Misc#structure-Liquid-pipe-meter)
  * [Kit (Suit Storage)](../wiki/Misc#kit-Suit-Storage)
      * [Structure (Suit Storage)](../wiki/Misc#structure-Suit-Storage)

-------------------------------------------------------------------------------------------------------------------------------------------- 

# Misc

-------------------------------------------------------------------------------------------------------------------------------------------- 

## Empty Can

> Used for making soups when combined with food in the [Basic Packaging Machine](../wiki/Appliances#Basic-Packaging-Machine) or [Advanced Packaging Machine](../wiki/Fabricators#structure-advanced-packaging-machine). Fairly high in nutrition, canned food does not [decay]().

| Empty Can |||
| --- | --- |--- |
| ![]()| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ❌
| Prefab Hash | 1013818348
| Prefab Name | ItemEmptyCan
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes#item-classes)           | None    | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃
| [Autoignition](../wiki/Autoignition) Temperature | 300℃

| Made In | [Autolathe](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)
| Time                                       |      | 
| Energy                                     | 70   | 
| [Steel](../wiki/Reagents#Steel)            | 1g   | 1g

-------------------------------------------------------------------------------------------------------------------------------------------- 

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

-------------------------------------------------------------------------------------------------------------------------------------------- 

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
| Nameable    | ✔ <!--✅Confirmed 13.11.2023✅-->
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

-------------------------------------------------------------------------------------------------------------------------------------------- 

## Kit (Stairs)

| Kit (Stairs) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/ItemKitStairs.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ❌ <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | 170878959
| Prefab Name | ItemKitStairs
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes#item-classes)           | None      | 0  <!--✅Confirmed 13.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits      | 1  <!--✅Confirmed 13.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In |  [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe)
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)|
| Time                                   |     | 
| Energy                                 | 500 | 
| [Iron `Fe`](../wiki/Reagents#Iron-fe-) | 15g | 15g

-------------------------------------------------------------------------------------------------------------------------------------------- 

### Structure (Stairs)

| Stairs |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/StructureStairs4x2.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔   <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ❌  <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | 1405018945
| Prefab Name | StructureStairs4x2
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA    
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Stairs)](#Kit-Stairs) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Large Grid      | | Length     | 
| Rotation         | Horizontal Only | | Height     | 
| Required Support | None            | | Width      | 

-------------------------------------------------------------------------------------------------------------------------------------------- 

### Structure (Stairs with Rails) 

| Stairs with Rails |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/StructureStairs4x2Rails.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔   <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ❌  <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | -1088008720
| Prefab Name | StructureStairs4x2Rails
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA    
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Stairs)](#Kit-Stairs) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Large Grid      | | Length     | 
| Rotation         | Horizontal Only | | Height     | 
| Required Support | None            | | Width      | 

-------------------------------------------------------------------------------------------------------------------------------------------- 

### Structure (Stairs with Rail (Left)) 

| Stairs with Rail (Left) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/StructureStairs4x2RailL.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔   <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ❌  <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | 155214029
| Prefab Name | StructureStairs4x2RailL
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA    
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Stairs)](#Kit-Stairs) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Large Grid      | | Length     | 
| Rotation         | Horizontal Only | | Height     | 
| Required Support | None            | | Width      | 

-------------------------------------------------------------------------------------------------------------------------------------------- 

### Structure (Stairs with Rail (Right)) 

| Stairs with Rail (Right) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/StructureStairs4x2RailR.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔   <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ❌  <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | -212902482
| Prefab Name | StructureStairs4x2RailR
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA    
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Stairs)](#Kit-Stairs) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Large Grid      | | Length     | 
| Rotation         | Horizontal Only | | Height     | 
| Required Support | None            | | Width      | 

-------------------------------------------------------------------------------------------------------------------------------------------- 

## Kit (Ladder)

| Kit (Ladder) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/ItemKitLadder.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ❌ <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | 489494578
| Prefab Name | ItemKitLadder
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes#item-classes)           | None      | 0  <!--✅Confirmed 13.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits      | 1  <!--✅Confirmed 13.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In |  [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe)
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)|
| Time                                   |     | 
| Energy                                 | 200 | 
| [Iron `Fe`](../wiki/Reagents#Iron-fe-) | 2g  | 2g

-------------------------------------------------------------------------------------------------------------------------------------------- 

### Structure (Ladder)

| Ladder |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/StructureLadder.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔   <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ❌  <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | -415420281
| Prefab Name | StructureLadder
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Ladder)](#Kit-Ladder) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#Angle-Grinders)

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Large Grid      | | Length     | 
| Rotation         | Horizontal Only | | Height     | 
| Required Support | None            | | Width      | 

-------------------------------------------------------------------------------------------------------------------------------------------- 

### Structure (Ladder End)

| Ladder End |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/StructureLadderEnd.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔   <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ❌  <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | 1541734993
| Prefab Name | StructureLadderEnd
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Ladder)](#Kit-Ladder) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#Angle-Grinders)

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Large Grid      | | Length     | 
| Rotation         | Horizontal Only | | Height     | 
| Required Support | None            | | Width      | 

-------------------------------------------------------------------------------------------------------------------------------------------- 

## Kit (Elevator)

| Kit (Elevator) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/ItemKitElevator.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅Confirmed 16.11.2023✅-->
| Nameable    | ❌ <!--✅Confirmed 16.11.2023✅-->
| Prefab Hash | -945806652
| Prefab Name | ItemKitElevator
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5
| [Class](../wiki/Item-Classes#item-classes)           | None      | 0  <!--✅Confirmed 16.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits      | 1  <!--✅Confirmed 16.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |       | 
| Energy                                     | 500   | 
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 4g    | 4g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 2g    | 2g |
| [Steel](../wiki/Reagents#Steel)            | 2g    | 2g |
| [Solder](../wiki/Reagents#Solder)          | 2g    | 2g |

-------------------------------------------------------------------------------------------------------------------------------------------- 

### Structure (Elevator Level)

* All elevator pieces must be connected to power, or the carriage will get stuck.
* The speed can be increased by writing to `ElevatorSpeed`.

| Elevator Level |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/StructureElevatorLevelFront.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔   <!--✅Confirmed 16.11.2023✅-->
| Nameable    | ✔   <!--✅Confirmed 16.11.2023✅-->
| Prefab Hash | -827912235
| Prefab Name | StructureElevatorLevelFront
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Elevator)](#Kit-Elevator) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#Angle-Grinders) <!--✅Confirmed 16.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 5W                | 5W
| Heat Generation                   |                   | 

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Large Grid      | | Length     | 
| Rotation         | Horizontal Only | | Height     | 
| Required Support | None            | | Width      | 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min | Max     | Read | Write | Device Specific Behaviours|
| --------------------------------------------------------- | ------ | ---------- | ----------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                        | bool   | 0          | 1           | ✔    | ❌   |
| [Open](../wiki/Logic-Types#open)                          | bool   | 0          | 1           | ✔    | ✔    | The state of the door.
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1           | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#Activate)                  | bool   | 0          | 1           | ✔    | ✔    | Pressing the call button toggles the value. Value is independent on all level pieces.
| [Lock](../wiki/Logic-Types#lock)                          | bool   | 0          | 1           | ✔    | ✔    |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1           | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)        | int    | -1         | 5           | ✔    | ❌   |
| [ElevatorSpeed](../wiki/Logic-Types#ElevatorSpeed)        | float  | 1.5        | 20          | ✔    | ✔    |
| [ElevatorLevel](../wiki/Logic-Types#ElevatorLevel)        | int    | -1         |             | ✔    | ✔    |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -827912235 | -827912235  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |             | ✔    | ❌   |

| Connections             | Port     | Description                 |
|-------------------------|----------|-----------------------------|
| Elevator                | 0
| Elevator                | 1
| Data                    | 2
| Power                   | 3

-------------------------------------------------------------------------------------------------------------------------------------------- 

#### Elevator

* Is created with the first placed [Elevator Level](#Structure-Elevator-Level).
* Can be painted independently of the levels.
* If its missing, the elevator has to be re-built.

| Elevator |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/ElevatorCarrage.gif)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔   <!--✅Confirmed 16.11.2023✅-->
| Nameable    | ❌  <!--✅Confirmed 16.11.2023✅-->
| Prefab Hash | -110788403
| Prefab Name | ElevatorCarrage
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | NA | 
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#Hand-Drills) <!--✅Confirmed 16.11.2023✅-->

-------------------------------------------------------------------------------------------------------------------------------------------- 

### Structure (Elevator Shaft)

* Used between floors.
  * The carriage doesn't stop at the Elevator Shaft pieces.
* All elevator pieces must be connected to power, or the carriage will get stuck.
* The speed can be increased by writing to `ElevatorSpeed`.

| Elevator Shaft |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/StructureElevatorShaft.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔   <!--✅Confirmed 16.11.2023✅-->
| Nameable    | ✔   <!--✅Confirmed 16.11.2023✅-->
| Prefab Hash | 826144419
| Prefab Name | StructureElevatorShaft
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Elevator)](#Kit-Elevator) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#Angle-Grinders) <!--✅Confirmed 16.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 5W                | 5W
| Heat Generation                   |                   | 

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Large Grid      | | Length     | 
| Rotation         | Horizontal Only | | Height     | 
| Required Support | None            | | Width      | 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min | Max     | Read | Write | Device Specific Behaviours|
| --------------------------------------------------------- | ------ | ---------- | ----------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                        | bool   | 0          | 1           | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1           | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)        | int    | -1         | 5           | ✔    | ❌   |
| [ElevatorSpeed](../wiki/Logic-Types#ElevatorSpeed)        | float  | 1.5        | 20          | ✔    | ✔    |
| [ElevatorLevel](../wiki/Logic-Types#ElevatorLevel)        | int    | -1         |             | ✔    | ✔    |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 826144419  | 826144419   | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |             | ✔    | ❌   |

| Connections             | Port     | Description                 |
|-------------------------|----------|-----------------------------|
| Elevator                | 0
| Elevator                | 1
| Data                    | 2
| Power                   | 3

-------------------------------------------------------------------------------------------------------------------------------------------- 

## Kit (Cable Fuses)

| Kit (Cable Fuses) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/ItemCableFuse.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ❌ <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | 195442047
| Prefab Name | ItemCableFuse
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes#item-classes)           | None      | 0  <!--✅Confirmed 13.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits      | 1  <!--✅Confirmed 13.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |       | 
| Energy                                     | 100   | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 5g    | 5g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g    | 5g |

-------------------------------------------------------------------------------------------------------------------------------------------- 

### Structure (Fuse (1kW))

| Fuse (1kW) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructureCableFuse1k.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔   <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ✔   <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | -1103727120
| Prefab Name | StructureCableFuse1k
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA
| [Autoignition](../wiki/Autoignition) Temperature | NA
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Cable Fuses)](#Kit-Cable-Fuses) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Screwdriver](../wiki/Tools#Screwdrivers) <!--✅Confirmed 13.11.2023✅-->

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Any             | | Height     | 1
| Required Support | Cable           | | Width      | 1

<details><summary>Show Inaccessible Data:</summary>    

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)  | Type   | Min         | Max         | Read | Write | Device Specific Behaviours|
| --------------------------------------------------------------------- | ------ | ----------- | ----------- | ---- | ----- | ------------------------- |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | -1103727120 | -1103727120 | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ❌   | ❌   |

</details>

-------------------------------------------------------------------------------------------------------------------------------------------- 

### Structure (Fuse (5kW))

| Fuse (5kW) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructureCableFuse5k.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔   <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ✔   <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | -631590668
| Prefab Name | StructureCableFuse5k
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA
| [Autoignition](../wiki/Autoignition) Temperature | NA
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Cable Fuses)](#Kit-Cable-Fuses) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Screwdriver](../wiki/Tools#Screwdrivers) <!--✅Confirmed 13.11.2023✅-->

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Any             | | Height     | 1
| Required Support | Cable           | | Width      | 1

<details><summary>Show Inaccessible Data:</summary>    

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)  | Type   | Min         | Max         | Read | Write | Device Specific Behaviours|
| --------------------------------------------------------------------- | ------ | ----------- | ----------- | ---- | ----- | ------------------------- |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | -631590668  | -631590668  | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ❌   | ❌   |

</details>

-------------------------------------------------------------------------------------------------------------------------------------------- 

### Structure (Fuse (50kW))

| Fuse (50kW) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructureCableFuse50k.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔   <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ✔   <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | -349716617
| Prefab Name | StructureCableFuse50k
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA
| [Autoignition](../wiki/Autoignition) Temperature | NA
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Cable Fuses)](#Kit-Cable-Fuses) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Screwdriver](../wiki/Tools#Screwdrivers) <!--✅Confirmed 13.11.2023✅-->

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Any             | | Height     | 1
| Required Support | Cable           | | Width      | 1

<details><summary>Show Inaccessible Data:</summary>    

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)  | Type   | Min         | Max         | Read | Write | Device Specific Behaviours|
| --------------------------------------------------------------------- | ------ | ----------- | ----------- | ---- | ----- | ------------------------- |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | -349716617  | -349716617  | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ❌   | ❌   |

</details>

-------------------------------------------------------------------------------------------------------------------------------------------- 

### Structure (Fuse (100kW))

| Fuse (100kW) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructureCableFuse100k.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔   <!--✅Confirmed 13.11.2023✅-->
| Nameable    | ✔   <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | 281380789
| Prefab Name | StructureCableFuse100k
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA
| [Autoignition](../wiki/Autoignition) Temperature | NA
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Cable Fuses)](#Kit-Cable-Fuses) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Screwdriver](../wiki/Tools#Screwdrivers) <!--✅Confirmed 13.11.2023✅-->

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Any             | | Height     | 1
| Required Support | Cable           | | Width      | 1

<details><summary>Show Inaccessible Data:</summary>    

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)  | Type   | Min         | Max         | Read | Write | Device Specific Behaviours|
| --------------------------------------------------------------------- | ------ | ----------- | ----------- | ---- | ----- | ------------------------- |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | 281380789   | 281380789   | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ❌   | ❌   |

</details>

-------------------------------------------------------------------------------------------------------------------------------------------- 

## Kit (Pipe Heater Kit (Gas))

| Pipe Heater Kit (Gas) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemPipeHeater.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅Confirmed 14.11.2023✅-->
| Nameable    | ❌ <!--✅Confirmed 14.11.2023✅-->
| Prefab Hash | -1751627006
| Prefab Name | ItemPipeHeater
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes#item-classes)           | None    | 0  <!--✅Confirmed 13.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default | 0  <!--✅Confirmed 13.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃
| [Autoignition](../wiki/Autoignition) Temperature | 300℃

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                       |     | 
| Energy                                     | 500 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 5g  | 5g
| [Gold `Au`](../wiki/Reagents#Gold-Au-)     | 3g  | 3g
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 3g  | 3g

-------------------------------------------------------------------------------------------------------------------------------------------- 

### Structure (Pipe Heater (Gas))

> Adds 1000 joules of heat per tick to the contents of your pipe network.

* Has 1000W of heating power.
* Only works if the pipe has at least 6.3kPa of pressure.
  * The heater consumes 10W of idle power in this state.
* Heats the contents of the pipe up to a maximum of 2227℃.
  * Uses only 10W when at max temperature.

| Pipe Heater (Gas) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePipeHeater_BuildState0.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ <!--✅Confirmed 14.11.2023✅-->
| Nameable    | ✔ <!--✅Confirmed 14.11.2023✅-->
| Prefab Hash | -419758574
| Prefab Name | StructurePipeHeater
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | 100℃ 
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ 
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Pipe Heater Kit (Gas)](#kit-Pipe-Heater-Kit-Gas) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅Confirmed 14.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 1010W
| Heat Generation                   | 2W                | 2W

| Placement        |            | | Dimensions |       |
|------------------|------------|-|------------|-------|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Pipe       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min | Max     | Read | Write | Device Specific Behaviours|
| --------------------------------------------------------- | ------ | ---------- | ----------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                        | bool   | 0          | 1           | ✔    | ❌   |
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1           | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#lock)                          | bool   | 0          | 1           | ✔    | ✔    |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1           | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)        | int    | 0          | 10          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -419758574 | -419758574  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |             | ✔    | ❌   |

| Connections             | Port     | Description                 |
|-------------------------|----------|-----------------------------|
| Data                    | 0
| Power                   | 1

-------------------------------------------------------------------------------------------------------------------------------------------- 

## Kit (Pipe Heater Kit (Liquid))

| Pipe Heater Kit (Liquid) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/ItemLiquidPipeHeater.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅Confirmed 14.11.2023✅-->
| Nameable    | ❌ <!--✅Confirmed 14.11.2023✅-->
| Prefab Hash | -248475032
| Prefab Name | ItemLiquidPipeHeater
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes#item-classes)           | None    | 0  <!--✅Confirmed 13.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default | 0  <!--✅Confirmed 13.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃
| [Autoignition](../wiki/Autoignition) Temperature | 300℃

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                       |     | 
| Energy                                     | 500 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 5g  | 5g
| [Gold `Au`](../wiki/Reagents#Gold-Au-)     | 3g  | 3g
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 3g  | 3g

-------------------------------------------------------------------------------------------------------------------------------------------- 

### Structure (Pipe Heater (Liquid))

> Adds 1000 joules of heat per tick to the contents of your pipe network.

* Has 1000W of heating power.
* Heats the contents of the pipe up to a maximum of 2227℃.
  * Uses only 10W when at max temperature.

| Pipe Heater (Liquid) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructureLiquidPipeHeater_BuildState0.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ <!--✅Confirmed 14.11.2023✅-->
| Nameable    | ✔ <!--✅Confirmed 14.11.2023✅-->
| Prefab Hash | -287495560
| Prefab Name | StructureLiquidPipeHeater
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | 100℃ 
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ 
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Pipe Heater Kit (Liquid)](#kit-Pipe-Heater-Kit-liquid) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅Confirmed 14.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 1010W
| Heat Generation                   | 2W                | 2W

| Placement        |             | | Dimensions |       |
|------------------|-------------|-|------------|-------|
| Snapping         | Small Grid  | | Length     | 1
| Rotation         | Any         | | Height     | 1
| Required Support | Liquid Pipe | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min | Max     | Read | Write | Device Specific Behaviours|
| --------------------------------------------------------- | ------ | ---------- | ----------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                        | bool   | 0          | 1           | ✔    | ❌   |
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1           | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#lock)                          | bool   | 0          | 1           | ✔    | ✔    |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1           | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)        | int    | 0          | 10          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -287495560 | -287495560  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |             | ✔    | ❌   |

| Connections             | Port     | Description                 |
|-------------------------|----------|-----------------------------|
| Data                    | 0
| Power                   | 1

-------------------------------------------------------------------------------------------------------------------------------------------- 

## Kit (Pipe Meter)

| Kit (Pipe Meter) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemPipeMeter.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅Confirmed 16.11.2023✅-->
| Nameable    | ❌ <!--✅Confirmed 16.11.2023✅-->
| Prefab Hash | 1207939683
| Prefab Name | ItemPipeMeter
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5
| [Class](../wiki/Item-Classes#item-classes)           | None    | 0  <!--✅Confirmed 16.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits    | 1  <!--✅Confirmed 16.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA
| [Autoignition](../wiki/Autoignition) Temperature | NA

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                       |     | 
| Energy                                     | 500 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 3g  | 3g
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 2g  | 2g

-------------------------------------------------------------------------------------------------------------------------------------------- 

### Structure (Pipe Meter)

<!--
Health: 104.7272
Burn time: 30
Burn Energy: 100000

Lerp speed: 2
-->

> While the Stationeers program has, thus far, inspired little in the way of classical poetry, the following haiku was found etched, ironically, on a piece of pipe wreckage found on Vulcan:   
> "Humble pipe meter   
> speaks the truth, transmits pressure  
> within any pipe"   

* [](.)<details><summary>Scale goes from 0MPa to 60.795MPa.</summary>    
  * 0° - 280°    
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/GasMeter.png)
</details>

| Pipe Meter |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePipeMeter.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ <!--✅Confirmed 16.11.2023✅-->
| Nameable    | ✔ <!--✅Confirmed 16.11.2023✅-->
| Prefab Hash | -1798362329
| Prefab Name | StructurePipeMeter
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | NA
| [Autoignition](../wiki/Autoignition) Temperature | NA
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Pipe Meter)](#kit-Pipe-Meter) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches) <!--✅Confirmed 16.11.2023✅-->

| Placement        |            | | Dimensions |       |
|------------------|------------|-|------------|-------|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Pipe       | | Width      | 1

<details><summary>Show Inaccessible Data:</summary>    

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min | Max     | Read | Write | Device Specific Behaviours|
| --------------------------------------------------------- | ------ | ---------- | ----------- | ---- | ----- | ------------------------------------ |  
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -1798362329| -1798362329 | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |             | ❌   | ❌   |

</details>

-------------------------------------------------------------------------------------------------------------------------------------------- 

## Kit (Liquid Pipe Meter)

-------------------------------------------------------------------------------------------------------------------------------------------- 

### Structure (Liquid Pipe Meter)

-------------------------------------------------------------------------------------------------------------------------------------------- 

## Kit (Suit Storage)

| Kit (Suit Storage) |||
| --- | --- |--- |
| ![]()| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ <!--✅27.11.2023✅-->
| Nameable    | ❌ <!--✅27.11.2023✅-->
| Prefab Hash | 1207939683
| Prefab Name | ItemPipeMeter
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5
| [Class](../wiki/Item-Classes#item-classes)           | None    | 0  <!--✅27.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits    | 1  <!--✅27.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃
| [Autoignition](../wiki/Autoignition) Temperature | 300℃

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                       |      | 
| Energy                                     | 500  | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 15g  | 15g
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 5g   | 5g
| [Silver `Ag`](../wiki/Reagents#silver-Ag-) | 5g   | 5g

-------------------------------------------------------------------------------------------------------------------------------------------- 

### Structure (Suit Storage)

> As tidy as it is useful, the suit storage rack holds an {THING:ItemEvaSuit}, {THING:ItemSpaceHelmet} and a {THING:ItemJetpackBasic}.
When powered and connected to {THING:Oxygen} and {THING:Propellant}, it will recharge the suit's batteries, refill the {THING:ItemGasCanisterOxygen} and your {THING:ItemGasFilterNitrogen} {SLOT:GasCanister}. The wastetank will be pumped out to the pipe connected to the waste outlet.
All the rack's pipes must be connected or the unit will show an error state, but it will still charge the battery.

* The waste tank of the [suit]() is emptied with an integrated pump.
* The air and propellant tanks are directly connected to the pipe connectors.
  * This means external pressure regulation is needed.
* The suit storage must be powered for the gasses to flow from and to the connected pipes.

| Suit Storage |||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅27.11.2023✅-->
| Nameable    | ✔  <!--✅27.11.2023✅-->
| Prefab Hash | 255034731
| Prefab Name | StructureSuitStorage
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | 100℃ 
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ 
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Suit Storage)](#kit-Suit-Storage) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)  <!--✅27.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   |                   | 

| Placement        |                 | | Dimensions |       |
|------------------|-----------------|-|------------|-------|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Horizontal Only | | Height     | 1
| Required Support | None            | | Width      | 4

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min | Max     | Read | Write | Device Specific Behaviours           |
| --------------------------------------------------------- | ------ | ---------- | ----------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                        | bool   | 0          | 1           | ✔    | ❌   |
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1           | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 100         | ✔    | ✔    |
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100         | ✔    | ❌   |
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1           | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1           | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)        | int    | -1         | 50          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 255034731  | 255034731   | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |             | ✔    | ❌   |

|Slot<br><br>|Name<br>Class|Icon<br><br>| |Slot<br><br>|Name<br>Class|Icon<br><br>| |Slot<br><br>|Name<br>Class|Icon<br><br>|
|:----------:|:------------|------------|-|:----------:|:------------|------------|-|:----------:|:------------|------------|
| 0 | Helmet<br>[Helmet](../wiki/Helmets#Helmets)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Helmet%2070x70.png)|| 1 | Suit<br>[Suit](../wiki/Suits#Suits)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Suit%2070x70.png)|| 2 | Back<br>[Back](../wiki/Backpacks#backpacks)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Back%2070x70.png)|

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)                 | Type  | Min   | Max   | Read | Write | Slots | Device Specific Behaviours |
|-------------------------------------------------------------------------|-------|-------|-------|------|-------|-------|----------------------------|
| [Occupied](../wiki/Logic-Types#Occupied)                                | bool  | 0     | 1     | ✔    | ❌   | 0-2
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                        | int   |       |       | ✔    | ❌   | 0-2
| [Quantity](../wiki/Logic-Types#Quantity-1)                              |       | 0     |       | ✔    | ❌   | 0-2
| [Damage](../wiki/Logic-Types#Damage)                                    | float | 0     | 1     | ✔    | ❌   | 0-2
| [Pressure](../wiki/Logic-Types#Pressure-1)                              | float | 0     |       | ✔    | ❌   | 0-2
| [Charge](../wiki/Logic-Types#Charge-1)                                  | int   | 0     |       | ✔    | ❌   | 0-2
| [ChargeRatio](../wiki/Logic-Types#ChargeRatio)                          | float | 0     | 1     | ✔    | ❌   | 0-2
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int   | 0     | 34    | ✔    | ❌   | 0-2
| [PressureWaste](../wiki/Logic-Types#PressureWaste)                      | float | 0     |       | ✔    | ❌   | 1
| [PressureAir](../wiki/Logic-Types#PressureAir)                          | float | 0     |       | ✔    | ❌   | 1
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |       | 0     |       | ✔    | ❌   | 0-2
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)                          | int   |       |       | ✔    | ❌   | 0-2
| [Open](../wiki/Logic-Types#Open-1)                                      | bool  | 0     | 1     | ✔    | ✔    | 0
| [On](../wiki/Logic-Types#On-1)                                          | bool  | 0     | 1     | ✔    | ✔    | 0
| [Lock](../wiki/Logic-Types#Lock-1)                                      | bool  | 0     | 1     | ✔    | ✔    | 0
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int|0|7 | ✔| ❌   | 0-2

| Connections             | Port     | Description                 |
|-------------------------|----------|-----------------------------|
| Data                    | 0        |
| Power                   | 1        |
| Pipe Input              | 2        |
| Pipe Input2             | 3        |
| Pipe Output             | 4        | Waste tank outlet.

-------------------------------------------------------------------------------------------------------------------------------------------- 
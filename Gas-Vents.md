* [Home](../wiki)
* [Pipes](../wiki/Pipes)
* Gas Vents
  * [Kit (Active Vent)](../wiki/Gas-Vents#kit-active-vent)
    * [Active Vent](../wiki/Gas-Vents#structure-active-vent)
  * [Kit (Passive Vent)](../wiki/Gas-Vents#kit-passive-vent)
    * [Passive Vent](../wiki/Gas-Vents#structure-passive-vent)
    * [Wall Vent](../wiki/Gas-Vents#structure-wall-vent)
  * [Kit (Pipe Cowl)](../wiki/Gas-Vents#kit-pipe-cowl)
    * [Pipe Cowl](../wiki/Gas-Vents#structure-pipe-cowl)
  * [Kit (Powered Vent)](../wiki/Gas-Vents#kit-powered-vent)
    * [Powered Vent](../wiki/Gas-Vents#structure-powered-vent)
    * [Powered Vent Large](../wiki/Gas-Vents#structure-powered-vent-large)

---------------------------------------------------------------------------------------------------------------------------------------

# Kit (Active Vent)
| Kit (Active Vent) | ||
| --- | --- | --- |
| ![](https://stationeers-wiki.com/images/d/d6/ItemActiveVent.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | || Iron | 5 |
|Prefab Hash| -842048328
|Prefab Name| ItemActiveVent
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 
| [Class](../wiki/Item-Classes#item-classes) | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 1200℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 8000℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T1%20128.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T2%20128.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  |  | 
| Energy|  | 
| Iron | 5g | 5g |
| Gold | 1g | 1g
| Copper | 5g | 5g

---------------------------------------------------------------------------------------------------------------------------------------

## Structure (Active Vent)
|Active Vent |||
| --- | --- | --- |
| ![](https://stationeers-wiki.com/images/8/80/StructureActiveVent.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -1129453144
|Prefab Name| StructureActiveVent
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Active Vent)](#kit-active-vent) | 1
|.............................................................| .........................| .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 100W              | 100W
| Heat Generation                   | 20W               | 20W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)| bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#open)                   | bool   | 0          | 1          | ✔    | ❌   | Unknown
| Mode                   | bool   | 0          | 1          | ✔    | ✔    | Outward / Inward
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| PressureExternal       | float  | 0          |            | ✔    | ✔    | Max/min pressure in the room
| PressureInternal       | float  | 0          |            | ✔    | ✔    | Max/min pressure in the pipe
| [Lock](../wiki/Logic-Types#lock)                   | bool   | 0          | 1          | ✔    | ✔    |
| Setting                | int    | 0          | 100        | ✔    | ✔    | 
| Maximum                | int    | 100        | 100        | ✔    | ❌   | 
| Ratio                  | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)          | int    | -1         | 100        | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)             | int    | -1129453144| -1129453144| ✔    | ❌   |

| Mode |          | 
| ---- | -------- |
| 0    | Outward  | 
| 1    | Inward   | 

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |DataDiskSlot|Data Disk| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)

| Logic Slots                   | Type   | Min        | Max        | Read | Write |Slots                        
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- | 
| Occupied                      | bool   | 0          | 1          | ✔    | ❌   | 0
| OccupantHash                  | int    |            |            | ✔    | ❌   | 0
| Quantity                      |        | 0          |            | ✔    | ❌   | 0
| Damage                        | float  | 0          | 1          | ✔    | ❌   | 0
| Class [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   |0
| MaxQuantity                   |        | 0          |            | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#prefabhash)                    | int    |            |            | ✔    | ❌   |0
| SortingClass [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7| ✔    | ❌   | 0

|Connections              |          |
|-------------------------|----------|
| Power And Data          | 0
| Pipe                    | 1

---------------------------------------------------------------------------------------------------------------------------------------

# Kit (Passive Vent)
| Kit (Passive Vent) | ||
| --- | --- |---|
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Passive%20Vent%20(Kit).png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | ||
|Prefab Hash| 238631271
|Prefab Name| ItemPassiveVent
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 | ||
| [Class](../wiki/Item-Classes) | None |0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 700℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T1%20128.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T2%20128.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  |  | 
| Energy|  | 
| Iron | 3g | 3g |

---------------------------------------------------------------------------------------------------------------------------------------

## Structure (Passive Vent)
| Passive Vent |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Passive%20Vent.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| 335498166
|Prefab Name| StructurePassiveVent
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Passive Vent)](#kit-passive-vent) | 1
|.............................................................| .........................| .........................
|Deconstruction Tool| [Wrench]()
|____________ **Internal** ____________| ____________| ______________
| Volume | 100 l |
| Max Pressure | 60,800 kPa |
| Convection | 0.011
| Radiation | 0.001

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

|Connections              |          |
|-------------------------|----------|
| Pipe                    | 0

---------------------------------------------------------------------------------------------------------------------------------------

## Structure (Wall Vent)
|Wall Vent |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Wall%20Vent.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -1177469307
|Prefab Name| StructureWallVent
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Passive Vent)](#kit-passive-vent) | 1
|.............................................................| .........................| .........................
|Deconstruction Tool| [Wrench]()

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

---------------------------------------------------------------------------------------------------------------------------------------

# Kit (Pipe Cowl)
| Kit (Pipe Cowl) | ||
| --- | --- |---|
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Kit%20Pipe%20Cowl.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ |
|Prefab Hash| -38898376
|Prefab Name| ItemPipeCowl
|______________ **Item** ______________| ____________| ____________
| Stack Size | 20 |
| [Class](../wiki/Item-Classes) | None  | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits|  1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 700℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T1%20128.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T2%20128.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  |  | 
| Energy|  | 
| Iron | 3g | 3g |

---------------------------------------------------------------------------------------------------------------------------------------

## Structure (Pipe Cowl)
| Pipe Cowl |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Pipe%20Cowl.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| 465816159
|Prefab Name| StructurePipeCowl
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Pipe Cowl)](#kit-pipe-cowl) | 1
|.............................................................| .........................| .........................
|Deconstruction Tool| [Wrench]()
|____________ **Internal** ____________| ____________| ______________
| Volume | 10 l |
| Max Pressure | 60,800 kPa |
| Convection | 0.003

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| None || Width | 1

|Connections              |          |
|-------------------------|----------|
| Pipe                    | 0

---------------------------------------------------------------------------------------------------------------------------------------

# Kit (Powered Vent)
| Kit (Powered Vent) | ||
| --- | --- |---|
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/KitPoweredVent.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | || Iron | 5 |
|Prefab Hash| 2015439334
|Prefab Name| ItemKitPoweredVent
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 | 
[Class](../wiki/Item-Classes) | None |0
[SortingClass](../wiki/Item-Classes#sorting-classes) | Default[*](https://github.com/Niilo007/Stationeers-Research/issues/37)|0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | NA |
| [Autoignition](../wiki/Autoignition) Temperature | NA |

| Made In | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T2%20128.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  |  | 
| Energy|  | 
| Steel | 5g |
| Electrum  | 5g
| Invar| 2g

---------------------------------------------------------------------------------------------------------------------------------------

## Structure (Powered Vent)
|Powered Vent |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/PoweredVent.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| 938836756
|Prefab Name| StructurePoweredVent
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Powered Vent)](#kit-powered-vent) | 1
|.............................................................| .........................| .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|Upgrade Tool | [Screwdriver]()
|.............................................................|......................... | .........................
|Deconstruction Tool| [Wrench]()
|Upgrade Tool | [Welding Torch]()
|Upgrade Cost | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 2
|.............................................................| .........................| .........................
|Deconstruction Tool| [Angle Grinder]()
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 250W              | 250W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 2
|Required Support| Wall || Width | 2

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max   | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)| bool   | 0          | 1          | ✔    | ❌   | 
| Mode                   | bool   | 0          | 1          | ✔    | ✔    | Outward / Inward
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| PressureExternal       | float  | 0          |            | ✔    | ✔    | Max/min pressure in the room
| [Lock](../wiki/Logic-Types#lock)                   | bool   | 0          | 1          | ✔    | ✔    |
| [On](../wiki/Logic-Types#on)                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)          | int    | -1         | 250        | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)             | int    | 938836756  | 938836756  | ✔    | ❌   |

| Mode |          | 
| ---- | -------- |
| 0    | Outward  | 
| 1    | Inward   | 

|Connections              |          |
|-------------------------|----------|
| Data                    | 0
| Pipe Output             | 1
| Power                   | 2

---------------------------------------------------------------------------------------------------------------------------------------

## Structure (Powered Vent Large)
|Powered Vent Large|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/PoweredVentLarge.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -785498334
|Prefab Name| StructurePoweredVentLarge
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Powered Vent)](#kit-powered-vent) | 2
|.............................................................| .........................| .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|Upgrade Tool | [Screwdriver]()
|.............................................................|......................... | .........................
|Deconstruction Tool| [Wrench]()
|Upgrade Tool | [Welding Torch]()
|Upgrade Cost | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 2
|.............................................................| .........................| .........................
|Deconstruction Tool| [Angle Grinder]()
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 500W              | 500W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 3
|Required Support| Wall || Width | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)| bool   | 0          | 1          | ✔    | ❌   | 
| Mode                   | bool   | 0          | 1          | ✔    | ✔    | Outward / Inward
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| PressureExternal       | float  | 0          |            | ✔    | ✔    | Max/min pressure in the room
| [Lock](../wiki/Logic-Types#lock)                   | bool   | 0          | 1          | ✔    | ✔    |
| [On](../wiki/Logic-Types#on)                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)          | int    | -1         | 500        | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)             | int    | -785498334 | -785498334 | ✔    | ❌   |

| Mode |          | 
| ---- | -------- |
| 0    | Outward  | 
| 1    | Inward   | 

|Connections              |          |
|-------------------------|----------|
| Data                    | 0
| Pipe Output             | 1
| Power                   | 2

---------------------------------------------------------------------------------------------------------------------------------------
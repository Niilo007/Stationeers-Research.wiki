* [Home](../wiki)
* [Foods](../wiki/Foods#foods)
* [Liquid Bottles](../wiki/Liquid-Bottles#liquid-bottles)
  * [Water Bottle](../wiki/Liquid-Bottles#water-bottle)
* [Kit (Water Bottle Filler)](../wiki/Liquid-Bottles#kit-water-bottle-filler)
  * [Structure (Waterbottle Filler)](../wiki/Liquid-Bottles#structure-waterbottle-filler)
  * [Structure (Waterbottle Filler)](../wiki/Liquid-Bottles#structure-waterbottle-filler-1)

---------------------------------------------------------------------------------------------------------------------------------

# Liquid Bottles

---------------------------------------------------------------------------------------------------------------------------------

## Water Bottle

> Delicious and pure H20, refined from local sources as varied as Venusian ice and trans-Solar comets. Empty bottles can be refilled using the [Water Bottle Filler](#structure-waterbottle-filler).

* Filling the bottle takes 83.334 mol of [water](../wiki/Gasses#water).

| Water Bottle|||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Tool/ItemWaterBottle.gif)| | 
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 107741229
| Prefab Name | ItemWaterBottle
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 (1.5l) |
| [Class](../wiki/Item-Classes#item-classes)           | Liquid Bottle | 32 <!--✅Confirmed 11.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default       | 0  <!--✅Confirmed 11.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300  -->

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  |  |
| Energy| 120  | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-) | 2g| 2g|
| [Silicon `Si`](../wiki/Reagents#silicon-si-) | 4g | 4g

---------------------------------------------------------------------------------------------------------------------------------------------

# Kit (Water Bottle Filler)
| Kit (Water Bottle Filler) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Bottle%20Filler%20Kit.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔
| Nameable    | ❌
| Prefab Hash | 159886536
| Prefab Name | ItemKitWaterBottleFiller
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10
| [Class](../wiki/Item-Classes)                        | None         | 0  <!--✅Confirmed 11.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default[*]() | 0  <!--✅Confirmed 11.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  |  |
| Energy| 620  | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-) |5g| 5g|
| [Copper `Cu`](../wiki/Reagents#copper-cu-) |3g| 3g|
| [Silicon `Si`](../wiki/Reagents#silicon-si-) | 8g | 8g

---------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Waterbottle Filler)

* Supplied water must be 0℃ - 100℃ for the bottles to be filled.

| Waterbottle Filler |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Bottle%20Filler.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -756587791
| Prefab Name | StructureWaterBottleFillerPowered
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Water Bottle Filler)](#kit-water-bottle-filler) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| Activate               | bool   | 0          | 1          | ✔    | ✔    | Filling a bottle
| On                     | bool   | 0          | 1          | ✔    | ✔    | 
| RequiredPower          |        | -1         | 10         | ✔    | ❌   |
| PrefabHash             | int    | -756587791 | -756587791 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Bottle Slot|[Liquid Bottle](../wiki/Liquid-Bottles#kit-water-bottle-filler)|
| 1  |Bottle Slot|[Liquid Bottle](../wiki/Liquid-Bottles#kit-water-bottle-filler)|

| Logic Slots                   | Type   | Min        | Max        | Read | Write |Slots   | Device Specific Behaviours  |
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------ | ----------------------------|
| Occupied                      | bool   | 0          | 1          | ✔    | ❌   | 0,1
| OccupantHash                  | int    |            |            | ✔    | ❌   | 0,1
| Quantity                      |        | 0          |            | ✔    | ❌   | 0,1
| Damage                        | float  | 0          | 1          | ✔    | ❌   | 0,1
| Pressure                      | float  | 0          |            | ✔    | ❌   | 0,1
| Temperature                   | float  | 0          |            | ✔    | ❌   | 0,1
| Class [<sup>?</sup>](../wiki/Item-Classes) | int| 0| 34          | ✔    | ❌   | 0,1
| MaxQuantity                   |        | 0          |            | ✔    | ❌   | 0,1
| PrefabHash                    | int    |            |            | ✔    | ❌   | 0,1
| Volume                        | int    | 0          |            | ✔    | ❌   | 0,1
| Open                          | bool   | 0          | 1          | ✔    |      | 0,1
| SortingClass [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7| ✔    | ❌   |  0,1

|Connections|          |
|-----------|----------|
| PipeLiquid Input| 0
| Power And Data| 1

---------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Waterbottle Filler)

* Supplied water must be 0℃ - 100℃ for the bottles to be filled.

| Waterbottle Filler |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Bottle%20Filler%20Bottom.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 1986658780
| Prefab Name | StructureWaterBottleFillerPoweredBottom
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Water Bottle Filler)](#kit-water-bottle-filler) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| Activate               | bool   | 0          | 1          | ✔    | ✔    | Filling a bottle
| On                     | bool   | 0          | 1          | ✔    | ✔    | 
| RequiredPower          |        | -1         | 10         | ✔    | ❌   |
| PrefabHash             | int    | 1986658780 | 1986658780 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Bottle Slot|[Liquid Bottle](../wiki/Liquid-Bottles#kit-water-bottle-filler)|
| 1  |Bottle Slot|[Liquid Bottle](../wiki/Liquid-Bottles#kit-water-bottle-filler)|

| Logic Slots                   | Type   | Min        | Max        | Read | Write |Slots   | Device Specific Behaviours  |
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------ | ----------------------------|
| Occupied                      | bool   | 0          | 1          | ✔    | ❌   | 0,1
| OccupantHash                  | int    |            |            | ✔    | ❌   | 0,1
| Quantity                      |        | 0          |            | ✔    | ❌   | 0,1
| Damage                        | float  | 0          | 1          | ✔    | ❌   | 0,1
| Pressure                      | float  | 0          |            | ✔    | ❌   | 0,1
| Temperature                   | float  | 0          |            | ✔    | ❌   | 0,1
| Class [<sup>?</sup>](../wiki/Item-Classes) | int| 0| 34          | ✔    | ❌   | 0,1
| MaxQuantity                   |        | 0          |            | ✔    | ❌   | 0,1
| PrefabHash                    | int    |            |            | ✔    | ❌   | 0,1
| Volume                        | int    | 0          |            | ✔    | ❌   | 0,1
| Open                          | bool   | 0          | 1          | ✔    |      | 0,1
| SortingClass [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7| ✔    | ❌   |  0,1

|Connections|          |
|-----------|----------|
| Pipe Liquid| 0
| Power And Data| 1

---------------------------------------------------------------------------------------------------------------------------------------------
* [Home](../wiki)
* [Kit (Atmospherics)](../wiki/Kit-(Atmospherics))
* [Kit (Wall Cooler)](../wiki/Kit-%28Wall-Cooler%29#kit-wall-cooler)
  * [Structure (Wall Cooler)](../wiki/Kit-%28Wall-Cooler%29#structure-wall-cooler)

---------------------------------------------------------------------------------------------------------------------------

# Kit (Wall Cooler)
| Kit (Wall Cooler) | ||
| --- | --- |--- |
| ![](https://stationeers-wiki.com/images/c/cf/ItemWallCooler.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | || Iron | 5 |
|Prefab Hash| -1567752627
|Prefab Name| ItemWallCooler
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 | ||
[Class](../wiki/Item-Classes) | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 1200℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 800℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T1%20128.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T2%20128.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  | 5s | 3.3s
| Energy|  | 
| Iron | 3g | 3g |
| Gold | 1g | 1g
| Copper | 3g | 3g

---------------------------------------------------------------------------------------------------------------------------

## Structure (Wall Cooler)

* <details><summary>Starts losing cooling power when the temperature differential between the room and the pipe is greater than 100℃.</summary>   

  ![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Wall%20Cooler%20Graph%201.PNG "Efficiency Graph")

|Wall Cooler | ||
| --- | --- | --- |
| ![](https://stationeers-wiki.com/images/c/cf/ItemWallCooler.png)| ||
|____________ **General** ____________| ___________________  | ____________
| Paintable | ✔ |
|Prefab Hash| -739292323
|Prefab Name| StructureWallCooler
|____________ **Durability** ____________| ___________________  | ____________
| Flashpoint Temperature | NA |
| [Autoignition](../wiki/Autoignition) Temperature | NA |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Wall Cooler)](#kit-wall-cooler) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use | 10W | 1010W
| Heat Generation | 0W | -1000W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

| Device Logic Variables | Type | Min | Max | Read | Write |
| --- | --- | --- | --- | --- | --- | 
| Power | bool | 0 | 1 | ✔ | ❌ |
| Error | bool | 0 | 1 | ✔ | ❌ |
| Lock | bool | 0 | 1 | ✔ | ✔ |
| Setting | int | 0 | 100 | ✔ | ✔ |
| Maximum | int | 100 | 100 | ✔ | ❌ |
| Ratio | float | 0 | 1 | ✔ | ❌ |
| On | bool | 0 | 1 | ✔ | ✔ |
| RequiredPower | int | 0 | 10 | ✔ | ❌ |
| PrefabHash | int| -739292323 | -739292323 | ✔ | ❌ |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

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
| PrefabHash                    | int    |            |            | ✔    | ❌   |0
| SortingClass [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7| ✔    | ❌   | 0

|Connections              |          |
|-------------------------|----------|
| Pipe                    | 0
| Power And Data          | 1

---------------------------------------------------------------------------------------------------------------------------
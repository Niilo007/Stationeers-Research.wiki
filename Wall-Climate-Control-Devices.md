* [Home](../wiki)
* [Kit (Atmospherics)](../wiki/Kit-(Atmospherics))
* [Wall Climate Control Devices](../wiki/Wall-Climate-Control-Devices#Wall-Climate-Control-Devices)
  * [Kit (Wall Cooler)](../wiki/Wall-Climate-Control-Devices#kit-wall-cooler)
    * [Structure (Wall Cooler)](../wiki/Wall-Climate-Control-Devices#structure-wall-cooler)

---------------------------------------------------------------------------------------------------------------------------

# Wall Climate Control Devices

---------------------------------------------------------------------------------------------------------------------------

## Kit (Wall Cooler)

> This kit creates a [Wall Cooler]().

| Kit (Wall Cooler) | ||
| --- | --- |--- |
| ![](https://stationeers-wiki.com/images/c/cf/ItemWallCooler.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -1567752627
| Prefab Name | ItemWallCooler
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 | ||
| [Class](../wiki/Item-Classes) | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 1200℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 800℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                       | 5s  | 3.3s
| Energy                                     | 500 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 3g  | 3g 
| [Gold `Au`](../wiki/Reagents#Gold-au-)     | 1g  | 1g
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 3g  | 3g

---------------------------------------------------------------------------------------------------------------------------

### Structure (Wall Cooler)

> The {LINK:Xigo;Xigo} Freezy Boi wall cooler complements the wall heater, which can only raise the temperature. The wall cooler functions by drawing heat from the surrounding atmosphere and adding that heat into its pipe network.
>
> In order to run the wall cooler properly, you will need to connect pipes to the wall cooler and fill the connected pipe network with any type of gas. The gas's heat capacity and volume will determine how fast it reacts to temperature changes.
>
> **EFFICIENCY**   
> The higher the difference in temperature between the gas stored in the pipes and the room, the less efficient the wall cooler will be. So to keep the wall cooler running at an acceptable efficiency you will need to get rid of the heat that accumulates in the pipes connected to it. A common practice would be to run the pipes to the outside and use radiators on the outside section of the pipes to get rid of the heat.
> 
> The less efficient the wall cooler, the less power it consumes. It will consume 1010W at max efficiency. The wall cooler can be controlled by logic chips to run when the temperature hits a certain degree.    
>  
> **ERRORS**   
> If the wall cooler is flashing an error then it is missing one of the following:
>
> - Pipe connection to the wall cooler.
> - Gas in the connected pipes, or pressure is too low.
> - Atmosphere in the surrounding environment or pressure is too low.
>
> For more information about how to control temperatures, consult the {LINK:TemperatureControlPage;temperature control} Guides page.

* []()<details><summary>Starts losing cooling power when the temperature differential between the room and the pipe is greater than 100℃.</summary>   
  ![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Wall%20Cooler%20Graph%201.PNG "Efficiency Graph")

| Wall Cooler | ||
| --- | --- | --- |
| ![](https://stationeers-wiki.com/images/c/cf/ItemWallCooler.png)| ||
|____________ **General** ____________| ___________________  | ____________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -739292323
| Prefab Name | StructureWallCooler
|____________ **Durability** ____________| ___________________  | ____________
| Flashpoint Temperature                           | NA |
| [Autoignition](../wiki/Autoignition) Temperature | NA |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Wall Cooler)](#kit-wall-cooler) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 1010W
| Heat Generation                   | 0W                | -1000W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

| [Device Logic Variables]() | Type | Min | Max | Read | Write |Device Specific Behaviours|
| --- | --- | --- | --- | --- | --- | ----|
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
| 0  |DataDiskSlot|[Data Disk](../wiki/Tools#data-disk)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)

| [Logic Slots]()                   | Type   | Min        | Max        | Read | Write |Slots|Device Specific Behaviours
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- | ------|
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
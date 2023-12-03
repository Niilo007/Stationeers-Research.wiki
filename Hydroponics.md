* [Home](../wiki)
* [Foods](../wiki/Foods)
* [Composters](../wiki/Composters#composters)
* [Plants](../wiki/plants)
* [Portables](../wiki/Portables#Portables)
  * [Kit (Portable Hydroponics)](../wiki/Portables#kit-Portable-Hydroponics)
    * [Portable Hydroponics](../wiki/Portables#Portable-Hydroponics)
* [Hydroponics](../wiki/Hydroponics#Hydroponics)
  * [Kit (Hydroponics Tray)](../wiki/Hydroponics#kit-hydroponics-tray)
    * [Structure (Hydroponics Tray)](../wiki/Hydroponics#structure-hydroponics-tray)
    * [Structure (Hydroponics Device)](../wiki/Hydroponics#structure-hydroponics-device)
  * [Kit (Harvie)](../wiki/Hydroponics#kit-harvie)
    * [Structure (Harvie)](../wiki/Hydroponics#structure-harvie)
    * [Structure (Harvie)](../wiki/Hydroponics#structure-harvie-1)
  * [Kit (Grow Light)](../wiki/Hydroponics#kit-Grow-Light)
    * [Structure (Grow Light)](../wiki/Hydroponics#structure-Grow-Light)
  * [Kit (Hydroponics Station)](../wiki/Hydroponics#kit-hydroponics-Station)
    * [Structure (Hydroponics Station)](../wiki/Hydroponics#structure-hydroponics-Station)

------------------------------------------------------------------------------------------------------------------------------------

# Hydroponics

Hydroponics are used to grow [plant](../wiki/plants#plants) for [food](../wiki/Foods#foods), [oxygen](../wiki/Gasses#oxygen) and [biomass](../wiki/Ores#Biomass).

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Hydroponics Tray)
| Kit (Hydroponics Tray) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Hydroponic/ItemHydroponicTray.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -1193543727
| Prefab Name | ItemHydroponicTray
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T1%20128.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T2%20128.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  | 
| Energy|500  | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-) | 10g | 10g |

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Hydroponics Tray)  

> The [Agrizero](../wiki/Factions#agrizero) hydroponics tray is the ideal vessel for growing a range of [plantlife](../wiki/plants#plants). It must be supplied with [Water](../wiki/Gasses#water) using a pipe network, and sufficient light to generate photosynthesis. 
>
> It can be automated using the [Harvie](#structure-Harvie).

* Can be manually watered with a filled [Water Bottle](../wiki/Liquid-Bottles#water-bottle).
* Naming a [Hydroponics Tray](../wiki/Hydroponics#structure-hydroponics-tray) with the [Labeller](../wiki/Tools#Labeller) will cause all produced plants to inherit the name.
  * For example, Naming the [Hydroponics Tray](../wiki/Hydroponics#structure-hydroponics-tray) "Hydroponics Tray (Tomato A)" will result in crops that have "_Hydroponics Tray (Tomato A)" after their name, like "Tomato_Hydroponics Tray (Tomato A)".

| Hydroponics Tray |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Hydroponic/StructureHydroponicsTray.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 1464854517
| Prefab Name | StructureHydroponicsTray
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Hydroponics Tray)](#kit-hydroponics-tray) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#wrenches)
|____________ **Internal** ____________| ____________| ______________
| Volume                            | 100 l |
| Max Pressure                      | 6,080 kPa |
| Convection                        | 0.014
| Radiation                         | 0.001

| Placement        |                 | | Dimensions |     |
|------------------|-----------------|-|------------|-----|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Horizontal Only | | Height     | 1
| Required Support | None            | | Width      | 1

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0  |Plant|Plant|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)|| 1  |Fertiliser|Plant|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)

|Connections              | Port     | Description    |
|-------------------------|----------|----------------|
| Pipe Liquid             | 0
| Pipe Liquid             | 1

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Hydroponics Device)  

> The [Agrizero](../wiki/Factions#agrizero) hydroponics device is the ideal vessel for growing a range of [plantlife](../wiki/plants#plants). It must be supplied with [Water](../wiki/Gasses#water) using a pipe network, and sufficient light to generate photosynthesis. 
>
> It can be automated using the [Harvie](#structure-Harvie). Note that unlike the [Hydroponics Tray](#structure-Hydroponics-Tray), these cannot be placed consecutively as they are considered devices rather than pure pipes. They do, however, allow data interrogation for logic systems.

* Can be manually watered with a filled [Water Bottle](../wiki/Liquid-Bottles#water-bottle).
* Naming a [Hydroponics Tray](../wiki/Hydroponics#structure-hydroponics-tray) with the [Labeller](../wiki/Tools#Labeller) will cause all produced plants to inherit the name.
  * For example, Naming the [Hydroponics Tray](../wiki/Hydroponics#structure-hydroponics-tray) "Hydroponics Tray (Tomato A)" will result in crops that have "_Hydroponics Tray (Tomato A)" after their name, like "Tomato_Hydroponics Tray (Tomato A)".

| Hydroponics Device |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Hydroponic/StructureHydroponicsTray.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | -1841632400
| Prefab Name | StructureHydroponicsTrayData
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Hydroponics Tray)](#kit-hydroponics-tray) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#wrenches)
|____________ **Internal** ____________| ____________| ______________
| Volume                               | 100 l 
| Max Pressure                         |
| Convection                           | 0.146
| Radiation                            | 0.146

| Placement        |                 | | Dimensions |     |
|------------------|-----------------|-|------------|-----|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Horizontal Only | | Height     | 1
| Required Support | None            | | Width      | 1
 
| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ----------- |  
| [Pressure](../wiki/Logic-Types#Pressure)                         | float  | 0          |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                   | float  | 0          |            | ✔    | ❌   |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                   | float  | 0          | 1          | ✔    | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)     | float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)               | float  | 0          | 1          | ✔    | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)             | float  | 0          | 1          | ✔    | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)             | float  | 0          | 1          | ✔    | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                     | float  | 0          | 1          | ✔    | ❌   |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                     | float  | 0          |            | ✔    | ❌   |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)       | float  | 0          | 1          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                     | int    | -1841632400| -1841632400| ✔    | ❌   |
| [Combustion](../wiki/Logic-Types#combustion)                     | bool   | 0          | 1          | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0  |Plant|Plant|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)|| 1  |Fertiliser|Plant|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- |------------------- |  
| [Occupied](../wiki/Logic-Types#occupied)                                   | bool   | 0          | 1          | ✔    | ❌   | 0,1
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                           | int    |            |            | ✔    | ❌   | 0,1
| [Quantity](../wiki/Logic-Types#Quantity)                                   |        | 0          |            | ✔    | ❌   | 0,1
| [Damage](../wiki/Logic-Types#damage)                                       | float  | 0          | 1          | ✔    | ❌   | 0,1
| [Efficiency](../wiki/Logic-Types#efficiency)                               | float  | -1         | 1          | ✔    | ❌   | 0 |
| [Health](../wiki/Logic-Types#health)                                       | float  | -1         | 1          | ✔    | ❌   | 0 |
| [Growth](../wiki/Logic-Types#growth)                                       | int    | -1         | 6          | ✔    | ❌   | 0 |
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes)    | int    | 0          | 34         | ✔    | ❌   | 0,1
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                             |        | 0          |            | ✔    | ❌   | 0,1 | 
| [Mature](../wiki/Logic-Types#mature)                                       | int    | -1         | 1          | ✔    | ❌   | 0 |
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)                             | int    |            |            | ✔    | ❌   | 0,1
| [Seeding](../wiki/Logic-Types#seeding)                                     | int    | -1         | 1          | ✔    | ❌   | 0 |
| [SortingClass](../wiki/Logic-Types#SortingClass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7| ✔    | ❌   |  0,1

|Connections              | Port     | Description    |
|-------------------------|----------|----------------|
| Pipe Liquid             | 0
| Pipe Liquid             | 1
| Data                    | 2

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Harvie)
| Kit (Harvie) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Hydroponic/ItemKitHarvie.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -1022693454
| Prefab Name | ItemKitHarvie
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes)                        | None                                                                   | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default[*](https://github.com/Niilo007/Stationeers-Research/issues/42) | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T1.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T2.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                          |     | 
| Energy                                        | 500 | 
| [Copper `Cu`](../wiki/Reagents#copper-cu-)    | 15g | 15g |
| [Steel](../wiki/Reagents#steel)               | 10g | 10g |
| [Electrum](../wiki/Reagents#electrum)         | 10g | 10g |
| [Solder](../wiki/Reagents#solder)             | 5g  | 5g  |
| [Silicon `Si`](../wiki/Reagents#silicon-si-)  | 5g  | 5g  |

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Harvie)  

> Use above a [Hydroponics Tray](#Structure-Hydroponics-Tray) or [Hydroponics Device](#Structure-Hydroponics-device) to manage the planting and harvest of your crops. It contains a button that will allow you to activate it's modes, or connect it to a logic system to do this for you. The modes indicate current growth status of the plant below. Import is used for planting, and harvested plants are sent to export.

* [](.)<details><summary>TBA</summary>    

| Harvie |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Hydroponic/StructureHarvie.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 958056199
| Prefab Name | StructureHarvie
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Harvie)](#kit-harvie) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   | 2W                | 2W 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Horizontal Only|| Height  | 2
|Required Support| Hydroponics Tray|| Width | 1
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 2.5 2.5 0.0 vertex 2.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 2.5 0.0 vertex 2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 5 vertex 2.5 0.0 5 vertex 2.5 2.5 5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 5 vertex 2.5 2.5 5 vertex 0.0 2.5 5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side (From Viewer)
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side (From Viewer)
    outer loop vertex 0.0 0.0 5 vertex 0.0 2.5 5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side (From Viewer)
    outer loop vertex 2.5 0.0 0.0 vertex 2.5 2.5 0.0 vertex 2.5 0.0 5  endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side (From Viewer)
    outer loop vertex 2.5 0.0 5 vertex 2.5 2.5 0.0 vertex 2.5 2.5 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Facing Viewer (Front)
    outer loop vertex 0.0 0.0 0.0 vertex 2.5 0.0 0.0 vertex 0.0 0.0 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Facing Viewer (Front)
    outer loop vertex 0.0 0.0 5 vertex 2.5 0.0 0.0 vertex 2.5 0.0 5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Back
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 5 vertex 2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Back
    outer loop vertex 0.0 2.5 5 vertex 2.5 2.5 5 vertex 2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex 1.25 1.25 5 vertex 2.5 1.25 7.5 vertex 0 1.25 7.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Import Indicator
    outer loop vertex 2.5 -1.5 3.75 vertex  1.25 0 3.75 vertex 0 -1.5 3.75 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Export Indicator
    outer loop vertex 2.5 2.5 3.75 vertex  1.25 3.75 3.75 vertex 0 2.5 3.75 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                  | int    | 0          | 1          | ✔    | ❌   | Plant state
| [Error](../wiki/Logic-Types#error)                | bool   | 0          | 1          | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#Activate)          | bool   | 0          | 1          | ✔    | ✔    | 
| [Lock](../wiki/Logic-Types#lock)                  | bool   | 0          | 1          | ✔    | ✔    |
| [On](../wiki/Logic-Types#on)                      | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)| float  | -1         | 10         | ✔    | ❌   |
| [ClearMemory](../wiki/Logic-Types#clearmemory)    | bool   | 0          |            | ❌   | ✔    | 
| [ExportCount](../wiki/Logic-Types#ExportCount)    | int    | 0          |            | ✔    | ❌   | 
| [ImportCount](../wiki/Logic-Types#ImportCount)    | int    | 0          |            | ✔    | ❌   | 
| [Plant](../wiki/Logic-Types#plant)                | bool   | 0          | 1          | ❌   | ✔    | Plant from import slot to tray
| [Harvest](../wiki/Logic-Types#harvest)            | bool   | 0          | 1          | ❌   | ✔    | Harvest from tray to export slot
| [PrefabHash](../wiki/Logic-Types#prefabhash)      | int    | 958056199  | 958056199  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)    | int    |            |            | ✔    | ❌   |

|[Mode](../wiki/Logic-Types#mode) |Name| Description|
| ---- | -------- |----------------|
| 0    | Idle     | The tray is empty. Blank icon.
| 1    | Happy    | The plant in the tray is growing. Smiling icon.
| 2    | UnHappy  | The plant in the tray is not growing. Sad icon.
| 3    | Dead     | The plant in the tray is dead. X-eyes icon.

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0   |Import|Plant|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)|| 1   |Export|None|
| 2   |Hand|None|

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- |------------------- |  
| [Occupied](../wiki/Logic-Types#occupied)                         | bool   | 0          | 1          | ✔    | ❌   | 0,1,2
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                 | int    |            |            | ✔    | ❌   | 0,1,2
| [Quantity](../wiki/Logic-Types#Quantity)                         |        | 0          |            | ✔    | ❌   | 0,1,2
| [Damage](../wiki/Logic-Types#damage)                             | float  | 0          | 1          | ✔    | ❌   | 0,1,2
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0| 34  | ✔    | ❌   | 0,1,2
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                   |        | 0          |            | ✔    | ❌   | 0,1,2
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)                   | int    |            |            | ✔    | ❌   | 0,1,2
| [SortingClass](../wiki/Logic-Types#SortingClass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7| ✔    | ❌   |  0,1,2

| Connections             | Port     | Description    |
|-------------------------|----------|----------------|
| Chute Input             | 0
| Chute Output            | 1
| Power And Data          | 2

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Harvie)  

> Use above a [Hydroponics Tray](#Structure-Hydroponics-Tray) or [Hydroponics Device](#Structure-Hydroponics-device) to manage the planting and harvest of your crops. It contains a button that will allow you to activate it's modes, or connect it to a logic system to do this for you. The modes indicate current growth status of the plant below. Import is used for planting, and harvested plants are sent to export.

* [](.)<details><summary>TBA</summary>    

| Harvie |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Hydroponic/StructureHarvieReversed.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | -271480358
| Prefab Name | StructureHarvieReversed
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Harvie)](#kit-harvie) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   | 2W                | 2W 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Horizontal Only|| Height  | 3
|Required Support| Hydroponics Tray|| Width | 1
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 -2.5 vertex 2.5 2.5 -2.5 vertex 2.5 0.0 -2.5 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 -2.5 vertex 0.0 2.5 -2.5 vertex 2.5 2.5 -2.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 5 vertex 2.5 0.0 5 vertex 2.5 2.5 5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 5 vertex 2.5 2.5 5 vertex 0.0 2.5 5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side (From Viewer)
    outer loop vertex 0.0 0.0 -2.5 vertex 0.0 0.0 5 vertex 0.0 2.5 -2.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side (From Viewer)
    outer loop vertex 0.0 0 5 vertex 0.0 2.5 5 vertex 0.0 2.5 -2.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side (From Viewer)
    outer loop vertex 2.5 0.0 -2.5 vertex 2.5 2.5 -2.5 vertex 2.5 0.0 5  endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side (From Viewer)
    outer loop vertex 2.5 0.0 5 vertex 2.5 2.5 -2.5 vertex 2.5 2.5 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Facing Viewer (Front)
    outer loop vertex 0.0 0.0 -2.5 vertex 2.5 0.0 -2.5 vertex 0.0 0.0 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Facing Viewer (Front)
    outer loop vertex 0.0 0.0 5 vertex 2.5 0.0 -2.5 vertex 2.5 0.0 5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Back
    outer loop vertex 0.0 2.5 -2.5 vertex 0.0 2.5 5 vertex 2.5 2.5 -2.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Back
    outer loop vertex 0.0 2.5 5 vertex 2.5 2.5 5 vertex 2.5 2.5 -2.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex 1.25 1.25 5 vertex 2.5 1.25 7.5 vertex 0 1.25 7.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute In Indicator
    outer loop vertex 3.75 2.5 3.75 vertex 2.5 1.25 3.75 vertex 3.75 0 3.75 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute Out Indicator
    outer loop vertex 0 2.5 3.75 vertex -1.25 1.25 3.75 vertex 0 0 3.75 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ----------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                    | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                      | int    | 0          | 3          | ✔    | ❌   | Plant state
| [Error](../wiki/Logic-Types#error)                    | bool   | 0          | 1          | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#Activate)              | bool   | 0          | 1          | ✔    | ✔    | 
| [Lock](../wiki/Logic-Types#lock)                      | bool   | 0          | 1          | ✔    | ✔    |
| [On](../wiki/Logic-Types#on)                          | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)    | float  | -1         | 10         | ✔    | ❌   |
| [ClearMemory](../wiki/Logic-Types#clearmemory)        | bool   | 0          |            | ❌   | ✔    | 
| [ExportCount](../wiki/Logic-Types#ExportCount)        | int    | 0          |            | ✔    | ❌   | 
| [ImportCount](../wiki/Logic-Types#ImportCount)        | int    | 0          |            | ✔    | ❌   | 
| [Plant](../wiki/Logic-Types#plant)                    | bool   | 0          | 1          | ❌   | ✔    | Plant from import slot to tray
| [Harvest](../wiki/Logic-Types#harvest)                | bool   | 0          | 1          | ❌   | ✔    | Harvest from tray to export slot
| [PrefabHash](../wiki/Logic-Types#prefabhash)          | int    | 958056199  | 958056199  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)        | int    |            |            | ✔    | ❌   |

|[Mode](../wiki/Logic-Types#mode) |Name| Description|
| ---- | -------- |----------------|
| 0    | Idle     | The tray is empty. Blank icon.
| 1    | Happy    | The plant in the tray is growing. Smiling icon.
| 2    | UnHappy  | The plant in the tray is not growing. Sad icon.
| 3    | Dead     | The plant in the tray is dead. X-eyes icon.

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0  |Import|Plant|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)|| 1  |Export|None|
| 2  |Hand|None|

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- |------------------- |  
| [Occupied](../wiki/Logic-Types#occupied)                                | bool   | 0          | 1          | ✔    | ❌   | 0,1,2
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                        | int    |            |            | ✔    | ❌   | 0,1,2
| [Quantity](../wiki/Logic-Types#Quantity)                                |        | 0          |            | ✔    | ❌   | 0,1,2
| [Damage](../wiki/Logic-Types#damage)| float                             | 0          | 1          | ✔    | ❌   | 0,1,2
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34  | ✔    | ❌   | 0,1,2
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |        | 0          |            | ✔    | ❌   | 0,1,2
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)                          | int    |            |            | ✔    | ❌   | 0,1,2
| [SortingClass](../wiki/Logic-Types#SortingClass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7| ✔    | ❌   |  0,1,2

| Connections             | Port     | Description    |
|-------------------------|----------|----------------|
| Chute Input             | 0
| Chute Output            | 1
| Power And Data          | 2

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Grow Light)

> This kit produces an [Agrizero](../wiki/Factions#agrizero) [Grow Light](#Structure-Grow-Light).

| Kit (Grow Light) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Hydroponic/ItemKitGrowLight.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 341030083
| Prefab Name | ItemKitGrowLight
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes)                        | None         | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default[*]() | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T1.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T2.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |     | 
| Energy                                     | 500 | 
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g  | 5g  |
| [Steel](../wiki/Reagents#steel)            | 5g  | 5g  |
| [Electrum](../wiki/Reagents#electrum)      | 10g | 10g |

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Grow Light)

> [Agrizero's](../wiki/Factions#agrizero) leading hydroponic lighting system, the GrowUp UV light supplements sunshine in low light or sun-distant conditions. The unit adds growability over the space of a grid, so requires proximate placement to work.

* [](.)<details><summary>The range of the grow light's UV area is a rectangle.</summary>    
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Grow%20Light%20Range%20Projection.PNG)

| Grow Light |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Hydroponic/StructureGrowLight.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | -1758710260
| Prefab Name | StructureGrowLight
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Grow Light)](#kit-grow-light) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 70W               | 70W
| Heat Generation                   | 14W               | 14W 

| Placement        |            | | Dimensions |     |
|------------------|------------|-|------------|-----|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 2
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 5 2.5 0.0 vertex 5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 2.5 0.0 vertex 5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 2.5 vertex 5 0.0 2.5 vertex 5 2.5 2.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 2.5 vertex 5 2.5 2.5 vertex 0.0 2.5 2.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 2.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 2.5 vertex 0.0 2.5 2.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 5 0.0 0.0 vertex 5 2.5 0.0 vertex 5 0.0 2.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 5 0.0 2.5 vertex 5 2.5 0.0 vertex 5 2.5 2.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 0.0 vertex 5 0.0 0.0 vertex 0.0 0.0 2.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 2.5 vertex 5 0.0 0.0 vertex 5 0.0 2.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 2.5 vertex 5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 2.5 2.5 vertex 5 2.5 2.5 vertex 5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 5 -2.5 1.25 vertex  3.75 0 1.25 vertex 2.5 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex  1.25 -1.5 1.25 vertex 2.5 0 1.25 vertex 0 0 1.25 endloop
  endfacet
endsolid
solid cubelightrange
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 12.5 -5 -12.5 vertex -5 -5 -12.5 vertex 12.5 10 -12.5 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 12.5 10 -12.5 vertex -5 -5 -12.5 vertex -5 10 -12.5 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Top, OK
    outer loop vertex -5 -5 0 vertex 12.5 -5 0 vertex 12.5 10 0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Top, OK
    outer loop vertex -5 -5 0 vertex 12.5 10 0 vertex -5 10 0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Back
    outer loop vertex 12.5 10 0 vertex -5 10 -12.5 vertex -5 10 0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Back
    outer loop vertex 12.5 10 -12.5 vertex -5 10 -12.5 vertex 12.5 10 0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Front
    outer loop vertex -5 -5 -12.5 vertex 12.5 -5 0 vertex -5 -5 0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Front
    outer loop vertex -5 -5 -12.5 vertex 12.5 -5 -12.5 vertex 12.5 -5 0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Left Side
    outer loop vertex -5 10 -12.5 vertex -5 -5 0 vertex -5 10 0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Left Side
    outer loop vertex -5 10 -12.5 vertex -5 -5 -12.5 vertex -5 -5 0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Right Side
    outer loop vertex 12.5 -5 0 vertex 12.5 10 -12.5 vertex 12.5 10 0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Right Side
    outer loop vertex 12.5 -5 -12.5 vertex 12.5 10 -12.5 vertex 12.5 -5 0 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)        | float  | -1         | 70         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | -1758710260| -1758710260| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description    |
|-------------------------|----------|----------------|
| Data                    | 0
| Power                   | 1

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Hydroponics Station)

| Kit (Hydroponics Station) |||
| --- | --- | --- |
| ![]()| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅3.12.2023✅-->
| Nameable    | ❌ <!--✅3.12.2023✅-->
| Prefab Hash | 2057179799
| Prefab Name | ItemKitHydroponicStation
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5   
| [Class](../wiki/Item-Classes)                        | None | 0 <!--✅3.12.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅3.12.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |
| Energy                                     | 500
| [Gold `Au`](../wiki/Reagents#Gold-Au-)     | 5g    | 5g 
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 20g   | 20g 
| [Steel](../wiki/Reagents#steel)            | 10g   | 10g 
| [Nickel `Ni`](../wiki/Reagents#Nickel-ni-) | 5g    | 5g 

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Hydroponics Station)

* Has a integrated [grow light]().
* Harvesting and planting cannot be automated.

| Hydroponics Station |||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅3.12.2023✅-->
| Nameable    | ✔  <!--✅3.12.2023✅-->
| Prefab Hash | 1441767298
| Prefab Name | 
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Hydroponics Station)](#Kit-Hydroponics-Station) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅3.12.2023✅-->
|____________ **Internal** ____________| ____________| ______________
| Volume                                            | 5 l 
| [Max Pressure](../wiki/Physics#pressure-delta)    |   
| [Convection](../wiki/Physics#thermal-convection)  | 1.3
| [Radiation](../wiki/Physics#thermal-radiation)    | 1.3
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 100W
| Heat Generation                   |                   |  

| Placement        |            | | Dimensions |     |
|------------------|------------|-|------------|-----|
| Snapping         | Small Grid | | Length     | 3
| Rotation         | Any        | | Height     | 3
| Required Support | Frame      | | Width      | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ----------- |  
| [Power](../wiki/Logic-Types#power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Pressure](../wiki/Logic-Types#Pressure)                         | float  | 0          |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                   | float  | 0          |            | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                           | int    | 0          | 100        | ✔    | ✔    | 
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                   | float  | 0          | 1          | ✔    | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)     | float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)               | float  | 0          | 1          | ✔    | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)             | float  | 0          | 1          | ✔    | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)             | float  | 0          | 1          | ✔    | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                     | float  | 0          | 1          | ✔    | ❌   |
| [Maximum](../wiki/Logic-Types#Maximum)                           | int    | 100        | 100        | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                               | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)               | float  | -1         | 70         | ✔    | ❌   |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                     | float  | 0          |            | ✔    | ❌   |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)       | float  | 0          | 1          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                     | int    | 1441767298 | 1441767298 | ✔    | ❌   |
| [Combustion](../wiki/Logic-Types#combustion)                     | bool   | 0          | 1          | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

|Slot<br><br>|Name<br>Class|Icon<br><br>| |Slot<br><br>|Name<br>Class|Icon<br><br>|
|:----------:|:------------|------------|-|:----------:|:------------|------------|
| 0 | Plant<br>[Plant](../wiki/plants#plants)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)|| 1 | Plant<br>[Plant](../wiki/plants#plants)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)|
| 2 | Plant<br>[Plant](../wiki/plants#plants)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)|| 3 | Plant<br>[Plant](../wiki/plants#plants)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)|
| 4 | Fertilizer<br>[Plant](../wiki/plants#plants)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)|| 5 | Fertilizer<br>[Plant](../wiki/plants#plants)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)|
| 6 | Fertilizer<br>[Plant](../wiki/plants#plants)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)|| 7 | Fertilizer<br>[Plant](../wiki/plants#plants)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png)|

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)            | Type| Min      | Max    | Read | Write |Slots| Device Specific Behaviours|
|----------------------------------------------------------------------------|-------|----|----|----|-----|---|------------------- |  
| [Occupied](../wiki/Logic-Types#occupied)                                   | bool  | 0  | 1  | ✔  | ❌ | 0-7
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                           | int   |    |    | ✔  | ❌ | 0-7
| [Quantity](../wiki/Logic-Types#Quantity)                                   |       | 0  |    | ✔  | ❌ | 0-7
| [Damage](../wiki/Logic-Types#damage)                                       | float | 0  | 1  | ✔  | ❌ | 0-7
| [Efficiency](../wiki/Logic-Types#efficiency)                               | float | -1 | 1  | ✔  | ❌ | 0-7
| [Health](../wiki/Logic-Types#health)                                       | float | -1 | 1  | ✔  | ❌ | 0-7 
| [Growth](../wiki/Logic-Types#growth)                                       | int   | -1 | 6  | ✔  | ❌ | 0-7 
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes)    | int   | 0  | 34 | ✔  | ❌ | 0-7
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                             |       | 0  |    | ✔  | ❌ | 0-7
| [Mature](../wiki/Logic-Types#mature)                                       | int   | -1 | 1  | ✔  | ❌ | 0-7
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)                             | int   |    |    | ✔  | ❌ | 0-7
| [SortingClass](../wiki/Logic-Types#SortingClass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int|0|7| ✔    | ❌   |  0-7

|Connections              | Port     | Description    |
|-------------------------|----------|----------------|
| Data                    | 0
| Power                   | 1
| PipeLiquid Input        | 2

------------------------------------------------------------------------------------------------------------------------------------
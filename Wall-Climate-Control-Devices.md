* [Home](../wiki)
* [Kit (Atmospherics)](../wiki/Kit-(Atmospherics))
* [Wall Climate Control Devices](../wiki/Wall-Climate-Control-Devices#Wall-Climate-Control-Devices)
  * [Kit (Wall Cooler)](../wiki/Wall-Climate-Control-Devices#kit-wall-cooler)
    * [Structure (Wall Cooler)](../wiki/Wall-Climate-Control-Devices#structure-wall-cooler)
  * [Kit (Liquid Wall Cooler)](../wiki/Wall-Climate-Control-Devices#kit-Liquid-wall-cooler)
    * [Structure (Liquid Wall Cooler)](../wiki/Wall-Climate-Control-Devices#structure-Liquid-wall-cooler)
  * [Kit (Wall Heater)](../wiki/Wall-Climate-Control-Devices#kit-wall-Heater)
    * [Structure (Wall Heater)](../wiki/Wall-Climate-Control-Devices#structure-wall-Heater)

---------------------------------------------------------------------------------------------------------------------------

# Wall Climate Control Devices

---------------------------------------------------------------------------------------------------------------------------

## Kit (Wall Cooler)

> This kit creates a [Wall Cooler](#structure-wall-cooler).

| Kit (Wall Cooler) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemWallCooler.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -1567752627
| Prefab Name | ItemWallCooler
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 1200℃ 
| [Autoignition](../wiki/Autoignition) Temperature | 800℃ 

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

> The [Xigo](../wiki/Factions#xigo) Freezy Boi wall cooler complements the [wall heater](#structure-wall-heater), which can only raise the temperature. The wall cooler functions by drawing heat from the surrounding atmosphere and adding that heat into its pipe network.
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
> For more information about how to control temperatures, consult the [temperature control]() Guides page.

* [](.)<details><summary>Starts losing cooling power when the temperature differential between the room and the pipe is greater than 100℃.</summary>   
  ![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Wall%20Cooler%20Graph%201.PNG "Efficiency Graph")
* The [data disk](../wiki/Tools#data-disk) slot doesn't serve a purpose.
* Only works if the pipe and local atmosphere has at least 6.3kPa of pressure.
  * The `Error` logic value will read a 1.

| Wall Cooler | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructureWallCooler.png)| ||
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -739292323
| Prefab Name | StructureWallCooler
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA |
| [Autoignition](../wiki/Autoignition) Temperature | NA |
|_________ **Construction** _________ | ____________| ____________
| Placement Cost      | [Kit (Wall Cooler)](#kit-wall-cooler) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 1010W
| Heat Generation                   | 0W                | -1000W

| Placement        |            | | Dimensions |     |
|------------------|------------|-|------------|-----|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |Device Specific Behaviours|
|----------------------------------------------------|-------|------------|------------|---|-----|-----------------------------------|
| [Power](../wiki/Logic-Types#Power)                 | bool  | 0          | 1          | ✔ | ❌ |
| [Error](../wiki/Logic-Types#Error)                 | bool  | 0          | 1          | ✔ | ❌ |
| [Lock](../wiki/Logic-Types#Lock)                   | bool  | 0          | 1          | ✔ | ✔  |
| [Setting](../wiki/Logic-Types#Setting)             | int   | 0          | 100        | ✔ | ✔  |
| [Maximum](../wiki/Logic-Types#Maximum)             | int   | 100        | 100        | ✔ | ❌ |
| [Ratio](../wiki/Logic-Types#Ratio)                 | float | 0          | 1          | ✔ | ❌ |
| [On](../wiki/Logic-Types#On)                       | bool  | 0          | 1          | ✔ | ✔  |
| [RequiredPower](../wiki/Logic-Types#RequiredPower) | int   | 0          | 10         | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)       | int   | -739292323 | -739292323 | ✔ | ❌ |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)     | int   |            |            | ✔ | ❌ |

|Slot<br><br>|Name<br>Class|Icon<br><br>|
|:----------:|:------------|------------|
| 0 | DataDiskSlot<br>[Data Disk](../wiki/Tools#data-disk)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)         

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots|Device Specific Behaviours
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- | ------|
| [Occupied](../wiki/Logic-Types#Occupied)                         | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                 | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#Quantity-1)                       |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#Damage)                             | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   |0
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                   |        | 0          |            | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#PrefabHash-1)                   | int    |            |            | ✔    | ❌   |0
| [SortingClass](../wiki/Logic-Types#SortingClass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7| ✔    | ❌   | 0

| Connections             | Port     | Description                 |
|-------------------------|----------|-----------------------------|
| Pipe                    | 0        | Waste heat exhaust.
| Power And Data          | 1        |

---------------------------------------------------------------------------------------------------------------------------

## Kit (Liquid Wall Cooler)

| Kit (Liquid Wall Cooler) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/ItemWaterWallCooler.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -1721846327
| Prefab Name | ItemWaterWallCooler
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 1200℃ 
| [Autoignition](../wiki/Autoignition) Temperature | 800℃ 

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                       |     | 
| Energy                                     | 500 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 3g  | 3g 
| [Gold `Au`](../wiki/Reagents#Gold-au-)     | 1g  | 1g
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 3g  | 3g

---------------------------------------------------------------------------------------------------------------------------

### Structure (Liquid Wall Cooler)

* Works just like the [Wall Cooler](#Structure-Wall-Cooler), but uses liquid for the waste heat instead of gas.
* [](.)<details><summary>Starts losing cooling power when the temperature differential between the room and the pipe is greater than 100℃.</summary>   
  ![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Wall%20Cooler%20Graph%201.PNG "Efficiency Graph")
* The [data disk](../wiki/Tools#data-disk) slot doesn't serve a purpose.
* Only works if the pipe and local atmosphere has at least 6.3kPa of pressure.
  * The cooler consumes 10W of idle power in this state.
  * The `Error` logic value will read a 1.

| Liquid Wall Cooler | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructureWaterWallCooler_BuildState0.png)| ||
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -1369060582
| Prefab Name | StructureWaterWallCooler
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA |
| [Autoignition](../wiki/Autoignition) Temperature | NA |
|_________ **Construction** _________ | ____________| ____________
| Placement Cost      | [Kit (Liquid Wall Cooler)](#kit-Liquid-wall-cooler) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 1010W
| Heat Generation                   | 0W                | -1000W

| Placement        |            | | Dimensions |     |
|------------------|------------|-|------------|-----|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |Device Specific Behaviours|
|----------------------------------------------------|-------|------------|------------|---|-----|-----------------------------------|
| [Power](../wiki/Logic-Types#Power)                 | bool  | 0          | 1          | ✔ | ❌ |
| [Error](../wiki/Logic-Types#Error)                 | bool  | 0          | 1          | ✔ | ❌ |
| [Lock](../wiki/Logic-Types#Lock)                   | bool  | 0          | 1          | ✔ | ✔  |
| [Setting](../wiki/Logic-Types#Setting)             | int   | 0          | 100        | ✔ | ✔  |
| [Maximum](../wiki/Logic-Types#Maximum)             | int   | 100        | 100        | ✔ | ❌ |
| [Ratio](../wiki/Logic-Types#Ratio)                 | float | 0          | 1          | ✔ | ❌ |
| [On](../wiki/Logic-Types#On)                       | bool  | 0          | 1          | ✔ | ✔  |
| [RequiredPower](../wiki/Logic-Types#RequiredPower) | int   | 0          | 10         | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)       | int   | -1369060582| -1369060582| ✔ | ❌ |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)     | int   |            |            | ✔ | ❌ |

|Slot<br><br>|Name<br>Class|Icon<br><br>|
|:----------:|:------------|------------|
| 0 | DataDiskSlot<br>[Data Disk](../wiki/Tools#data-disk)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)         

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots|Device Specific Behaviours
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- | ------|
| [Occupied](../wiki/Logic-Types#Occupied)                         | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                 | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#Quantity-1)                       |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#Damage)                             | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   |0
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                   |        | 0          |            | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#PrefabHash-1)                   | int    |            |            | ✔    | ❌   |0
| [SortingClass](../wiki/Logic-Types#SortingClass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7| ✔    | ❌   | 0

| Connections             | Port     | Description                 |
|-------------------------|----------|-----------------------------|
| Pipe Liquid             | 0        | Waste heat exhaust.
| Power And Data          | 1        |

---------------------------------------------------------------------------------------------------------------------------

## Kit (Wall Heater)

> This kit creates a [Wall Heater](#Structure-Wall-Heater).

| Kit (Wall Heater) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/ItemWallHeater.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 1880134612
| Prefab Name | ItemWallHeater
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 1200℃ 
| [Autoignition](../wiki/Autoignition) Temperature | 800℃ 

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                       |     | 
| Energy                                     | 500 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 3g  | 3g 
| [Gold `Au`](../wiki/Reagents#Gold-au-)     | 1g  | 1g
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 3g  | 3g

---------------------------------------------------------------------------------------------------------------------------

### Structure (Wall Heater)

> The [Xigo](../wiki/Factions#xigo) wall heater is a simple device that can be installed on a wall or frame and connected to power. When switched on, it will start heating the surrounding environment. It consumes 1010W of power and can be controlled by logic chips to run when the temperature hits a certain level.

* The [data disk](../wiki/Tools#data-disk) slot doesn't serve a purpose.
* Has 1000W of heating power.
* Only works if the local atmosphere has at least 6.3kPa of pressure.
  * The heater consumes 10W of idle power in this state.
* Heats the local atmosphere up to a maximum of 2227℃.
  * Uses only 10W when at max temperature.

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHighCrit.png)|
|:-----:|
|**Ignition Source!**|

| Wall Heater | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructureWallHeater.png)| ||
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 24258244
| Prefab Name | StructureWallHeater
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA |
| [Autoignition](../wiki/Autoignition) Temperature | NA |
|_________ **Construction** _________ | ____________| ____________
| Placement Cost      | [Kit (Wall Heater)](#kit-wall-Heater) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 1010W <!--✅3.12.2023✅-->
| Heat Generation                   | 0W                | 1000W <!--✅3.12.2023✅-->

| Placement        |            | | Dimensions |     |
|------------------|------------|-|------------|-----|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |Device Specific Behaviours|
|----------------------------------------------------|-------|------------|------------|---|-----|-----------------------------------|
| [Power](../wiki/Logic-Types#Power)                 | bool  | 0          | 1          | ✔ | ❌ |
| [Error](../wiki/Logic-Types#Error)                 | bool  | 0          | 1          | ✔ | ❌ |
| [Lock](../wiki/Logic-Types#Lock)                   | bool  | 0          | 1          | ✔ | ✔  |
| [On](../wiki/Logic-Types#On)                       | bool  | 0          | 1          | ✔ | ✔  |
| [RequiredPower](../wiki/Logic-Types#RequiredPower) | int   | 0          | 10         | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)       | int   | 24258244   | 24258244   | ✔ | ❌ |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)     | int   |            |            | ✔ | ❌ |

|Slot<br><br>|Name<br>Class|Icon<br><br>|
|:----------:|:------------|------------|
| 0 | DataDiskSlot<br>[Data Disk](../wiki/Tools#data-disk)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)          

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots|Device Specific Behaviours
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- | ------|
| [Occupied](../wiki/Logic-Types#Occupied)                         | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                 | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#Quantity-1)                       |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#Damage)                             | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   |0
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                   |        | 0          |            | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#PrefabHash-1)                   | int    |            |            | ✔    | ❌   |0
| [SortingClass](../wiki/Logic-Types#SortingClass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7| ✔    | ❌   | 0

| Connections             | Port     | Description                 |
|-------------------------|----------|-----------------------------|
| Power And Data          | 0        |

---------------------------------------------------------------------------------------------------------------------------
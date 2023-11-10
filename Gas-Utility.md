* [Home](../wiki)
* [Pipes](../wiki/Pipes)
* [Tanks](../wiki/Tanks)
  * [Gas Tanks](../wiki/Tanks#Gas-Tanks)
* [Kit (Pipe Utility Gas)](../wiki/Gas-Utility#kit-pipe-utility-gas)
  * [Structure (In-Line Tank Small Gas)](../wiki/Gas-Utility#structure-in-line-tank-small-gas)
  * [Structure (In-Line Tank Gas)](../wiki/Gas-Utility#structure-in-line-tank-gas)
  * [Structure (Gas Tank Storage)](../wiki/Gas-Utility#structure-gas-tank-storage)

-----------------------------------------------------------------------------------------------------------------------------------------------

# Kit (Pipe Utility Gas)

| Kit (Pipe Utility Gas) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/GasUtilityKit.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ | || 
| Nameable    | ❌ 
| Prefab Hash | 1934508338
| Prefab Name | ItemKitPipeUtility
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10
| [Class](../wiki/Item-Classes#item-classes) | None |0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default[*](https://github.com/Niilo007/Stationeers-Research/issues/36)| 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | NA |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  |  | 
| Energy|  | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-) | 5g | 5g |

-----------------------------------------------------------------------------------------------------------------------------------------------

## Structure (In-Line Tank Small Gas)

> A small expansion tank that increases the volume of a pipe network.

* Inline tanks increase the volume of the pipe network they are a part of.

| In-Line Tank Small Gas|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/InlineTankSmall.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Nameable    | ❌ 
| Prefab Hash | -1693382705
| Prefab Name | StructureInLineTankGas1x1
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA |
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Pipe Utility Gas)](#kit-pipe-utility-gas) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
|____________ **Internal** ____________| ____________| ______________
| Volume | 100 l |
| Max Pressure | 60,795 kPa |
| Convection | 0.015
| Radiation | 0.001

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| None|| Width | 1

| Connections|          |
|------------|----------|
| Pipe       | 0
| Pipe       | 1

-----------------------------------------------------------------------------------------------------------------------------------------------

## Structure (In-Line Tank Gas)

> A small expansion tank that increases the volume of a pipe network.

* Inline tanks increase the volume of the pipe network they are a part of.

| In-Line Tank Gas|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/InlineTank.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ❌ 
| Prefab Hash | 35149429
| Prefab Name | StructureInLineTankGas1x2
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA |
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Pipe Utility Gas)](#kit-pipe-utility-gas) | 2
|.............................................................| .........................| .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
|____________ **Internal** ____________| ____________| ______________
| Volume | 250 l |
| Max Pressure | 60,795 kPa |
| Convection | 0.025
| Radiation | 0.001

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 2
|Required Support| None|| Width | 1

| Connections|          |
|------------|----------|
| Pipe       | 0
| Pipe       | 1

-----------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Gas Tank Storage)

> When connected to a pipe network, the tank storage unit allows you to refill a [Gas Canister](../wiki/Gas-Canisters#gas-canister), as well as read various atmospheric data from the gas canister slot.

* Used to connect [Gas Canisters](../wiki/Gas-Canisters) to a pipe network.
  * Can be used without a pipe connection as storage for canisters.
* The canister in the slot can be opened by writing to the `Open` slot variable.
* The canister in the slot will convect heat to the surrounding atmosphere.

| Gas Tank Storage|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/GasTankStorage.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 1632165346
| Prefab Name | StructureGasTankStorage
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃|
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Pipe Utility Gas)](#kit-pipe-utility-gas) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 2
|Required Support| None|| Width | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Pressure](../wiki/Logic-Types#Pressure)                         | float  | 0          |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                   | float  | 0          |            | ✔    | ❌   |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                   | float  | 0          | 1          | ✔    | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)     | float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)               | float  | 0          | 1          | ✔    | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)             | float  | 0          | 1          | ✔    | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)             | float  | 0          | 1          | ✔    | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                     | float  | 0          | 1          | ✔    | ❌   |
| [Quantity](../wiki/Logic-Types#Quantity)                         | float  | 0          |            | ✔    | ❌   | Moles
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)       | float  | 0          | 1          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | 1632165346 | 1632165346 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

|Slot| Name |  [Class](../wiki/Item-Classes)| Icon |
| --- | --- | --- | --- |
| 0  |Gas Canister|[Gas Canister](../wiki/Gas-Canisters)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Gas%20Canister%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#Occupied)                                | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                        | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#Quantity)                                |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#Damage)                                    | float  | 0          | 1          | ✔    | ❌   | 0
| [Pressure](../wiki/Logic-Types#Pressure-1)                              | float  | 0          |            | ✔    | ❌   | 0
| [Temperature](../wiki/Logic-Types#Temperature-1)                        | float  | 0          |            | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |        | 0          |            | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#PrefabHash-1)                          | int    |            |            | ✔    | ❌   | 0
| [Volume](../wiki/Logic-Types#Volume-1)                                  | int    | 0          |            | ✔    | ❌   | 0
| [Open](../wiki/Logic-Types#Open-1)                                      | bool   | 0          | 1          | ✔    | ✔    |  0
| [SortingClass](../wiki/Logic-Types#SortingClass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    ||| ✔    | ❌   |  0

|Connections  |          |
|-------------|----------|
| Data        | 0
| Pipe Input  | 1

-----------------------------------------------------------------------------------------------------------------------------------------------
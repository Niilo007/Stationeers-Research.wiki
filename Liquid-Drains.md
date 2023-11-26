* [Home](../wiki)
* [Pipes](../wiki/Pipes)
* [Gas Vents](../wiki/Gas-Vents#Gas-Vents)
* [Liquid Drains](../wiki/Liquid-Drains#Liquid-Drains)
  * [Kit (Liquid Drain)](../wiki/Liquid-Drains#kit-liquid-drain)
    * [Structure (Passive Liquid Inlet)](../wiki/Liquid-Drains#structure-passive-liquid-inlet)
    * [Structure (Active Liquid Outlet)](../wiki/Liquid-Drains#structure-active-liquid-outlet)
    * [Structure (Passive Liquid Drain)](../wiki/Liquid-Drains#structure-passive-liquid-drain)

---------------------------------------------------------------------------------------------------------------------------------------

# Liquid Drains

---------------------------------------------------------------------------------------------------------------------------------------

## Kit (Liquid Drain)

| Kit (Liquid Drain) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/ItemLiquidDrain.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅26.11.2023✅-->
| Nameable    | ❌ <!--✅26.11.2023✅-->
| Prefab Hash | 2036225202
| Prefab Name | ItemLiquidDrain
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0 <!--✅26.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅26.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 1200℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 800℃  |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                       |     
| Energy                                     | 500
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 5g  | 5g 
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 2g  | 2g

---------------------------------------------------------------------------------------------------------------------------------------

### Structure (Passive Liquid Inlet)

> A passive liquid floor inlet that quickly removes liquids in one direction from the world into the connected pipe network. It will equalise gasses with the world atmosphere also.

| Passive Liquid Inlet | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructureFloorDrain_BuildState0.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅26.11.2023✅-->
| Nameable    | ❌ <!--✅26.11.2023✅-->
| Prefab Hash | 1048813293
| Prefab Name | StructureFloorDrain
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Liquid Drain)](#kit-Liquid-Drain) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches) <!--✅26.11.2023✅-->
|____________ **Internal** ____________| ______________| ______________
| Volume                          | 20 l       
| Max Pressure                    | 6,080 kPa 
| Convection                      | 0.011
| Radiation                       | 0.001

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| Connections             | Port     | Description   |
|-------------------------|----------|---------------|
| Pipe Liquid             | 0

---------------------------------------------------------------------------------------------------------------------------------------

### Structure (Active Liquid Outlet)

> When connected to power and activated, it pumps liquid from a liquid network into the world.

| Active Liquid Outlet | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructureLiquidDrain_BuildState0.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅26.11.2023✅-->
| Nameable    | ✔  <!--✅26.11.2023✅-->
| Prefab Hash | 1687692899
| Prefab Name | StructureLiquidDrain
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Liquid Drain)](#kit-Liquid-Drain) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅26.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W <!--✅26.11.2023✅-->
| Heat Generation                   |                   | 

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type| Min| Max        | Read | Write | Device Specific Behaviours           |
|-----------------------------------------------------------|--------|------------|------------|------|-------|--------------------------------------|  
| [Power](../wiki/Logic-Types#power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                    | int    | 0          | 100        | ✔    | ✔    |
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100        | ✔    | ❌   |
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)        | int    | 0          | 50         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | 1687692899 | 1687692899 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description   |
|-------------------------|----------|---------------|
| Pipe Liquid             | 0
| Data Input              | 1
| Power Input             | 2

---------------------------------------------------------------------------------------------------------------------------------------

### Structure (Passive Liquid Drain)

> Moves liquids from a pipe network to the world atmosphere.

| Passive Liquid Drain | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePassiveLiquidDrain_BuildState0.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅26.11.2023✅-->
| Nameable    | ✔  <!--✅26.11.2023✅-->
| Prefab Hash | 1812364811
| Prefab Name | StructurePassiveLiquidDrain
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Liquid Drain)](#kit-Liquid-Drain) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches) <!--✅26.11.2023✅-->

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Gas Pipe   | | Width      | 1

<details><summary>Show Inaccessible Data:</summary>    

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)     | Type   | Min        | Max| Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | ----------------- |  
| [Pressure](../wiki/Logic-Types#Pressure)                                 | float  | 0          | 0          | ❌   | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                           | float  | 0          | 0          | ❌   | ❌   |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                           | float  | 0          | 0          | ❌   | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)             | float  | 0          | 0          | ❌   | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)                       | float  | 0          | 0          | ❌   | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)                     | float  | 0          | 0          | ❌   | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)                     | float  | 0          | 0          | ❌   | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                             | float  | 0          | 0          | ❌   | ❌   |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                             | float  | 0          | 0          | ❌   | ❌   |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)               | float  | 0          | 0          | ❌   | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                             | int    | 1812364811 | 1812364811 | ❌   | ❌   |
| [Combustion](../wiki/Logic-Types#combustion)                             | bool   | 0          | 0          | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                           | int    |            |            | ❌   | ❌   |

</details>

---------------------------------------------------------------------------------------------------------------------------------------
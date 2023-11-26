* [Home](../wiki)
* [Pipes](../wiki/Pipes)
* [Gas Tanks](../wiki/Tanks#Gas-Tanks)
  * [Kit (Tank)](../wiki/Tanks#kit-Tank)
    * [Structure (Small Tank)](../wiki/Tanks#structure-Small-Tank)
    * [Structure (Large Tank)](../wiki/Tanks#structure-Large-Tank)
  * [Kit (Tank Insulated)](../wiki/Tanks#kit-Tank-Insulated)
    * [Structure (Tank Small Insulated)](../wiki/Tanks#structure-Tank-Small-Insulated)
    * [Structure (Tank Big (Insulated))](../wiki/Tanks#structure-Tank-Big-Insulated)
* [Liquid Tanks](../wiki/Tanks#Liquid-Tanks)
  * [Kit (Liquid Tank)](../wiki/Tanks#kit-Liquid-Tank)
    * [Structure (Liquid Tank Small)](../wiki/Tanks#structure-Liquid-Tank-Small)
    * [Structure (Liquid Tank Big)](../wiki/Tanks#structure-Liquid-Tank-Big)
  * [Kit (Insulated Liquid Tank)](../wiki/Tanks#kit-Insulated-Liquid-Tank)
    * [Structure (Insulated Liquid Tank Small)](../wiki/Tanks#structure-Insulated-Liquid-Tank-Small)
    * [Structure (Insulated Liquid Tank Big)](../wiki/Tanks#structure-Insulated-Liquid-Tank-Big)

------------------------------------------------------------------------------------------------------------------------------------------------

# Gas Tanks

------------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Tank)

> This kit produces either a {THING:StructureTankBig} or {THING:StructureTankSmall}.

| Kit (Tank) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemKitTank.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔
| Nameable    | ❌
| Prefab Hash | 771439840
| Prefab Name | ItemKitTank
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                       |     |
| Energy                                     | 500 | 
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 5g  | 5g
| [Steel](../wiki/Reagents#Steel)            | 20g | 20g

------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Small Tank)

| Small Tank | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructureTankSmall_BuildState0.png)| ||
|____________ **General** ____________| ____________ | ____________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 1013514688
| Prefab Name | StructureTankSmall
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature                           | NA 
| [Autoignition](../wiki/Autoignition) Temperature | NA  
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Tank)](#kit-Tank) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Internal** ____________| ____________ |____________
| Volume                   | 6000 l 
| Max Pressure             |  
| Convection               | 0.758
| Radiation                | 0.03

| Placement        |                 | | Dimensions |     |
|------------------|-----------------|-|------------|-----|
| Snapping         | Small Grid      | | Length     | 3
| Rotation         | Any             | | Height     | 4
| Required Support | None            | | Width      | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)     | Type   | Min        | Max| Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | ----------------- |  
| [Open](../wiki/Logic-Types#open)                                         | bool   | 0          | 1          | ✔    | ✔    | Doesn't do anything.
| [Pressure](../wiki/Logic-Types#Pressure)                                 | float  | 0          |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                           | float  | 0          |            | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                                   | int    | 0          | 100        | ✔    | ✔    |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                           | float  | 0          | 1          | ✔    | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)             | float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)                       | float  | 0          | 1          | ✔    | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)                     | float  | 0          | 1          | ✔    | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)                     | float  | 0          | 1          | ✔    | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                             | float  | 0          | 1          | ✔    | ❌   |
| [Maximum](../wiki/Logic-Types#Maximum)                                   | int    | 100        | 100        | ✔    | ❌   |
| [Ratio](../wiki/Logic-Types#Ratio)                                       | float  | 0          | 1          | ✔    | ❌   |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                             | float  | 0          |            | ✔    | ❌   |
| [Volume](../wiki/Logic-Types#Volume)                                     | int    | 6000       | 6000       | ✔    | ❌   |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)               | float  | 0          | 1          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                             | int    | 1013514688 | 1013514688 | ✔    | ❌   |
| [Combustion](../wiki/Logic-Types#combustion)                             | bool   | 0          | 1          | ✔    | ❌   |
| [RatioLiquidNitrogen](../wiki/Logic-Types#RatioLiquidNitrogen)           | float  | 0          | 1          | ✔    | ❌   |
| [VolumeOfLiquid](../wiki/Logic-Types#VolumeOfLiquid)                     | float  | 0          |            | ✔    | ❌   |
| [RatioLiquidOxygen](../wiki/Logic-Types#RatioLiquidOxygen)               | float  | 0          | 1          | ✔    | ❌   |
| [RatioLiquidVolatiles](../wiki/Logic-Types#RatioLiquidVolatiles)         | float  | 0          | 1          | ✔    | ❌   |
| [RatioSteam](../wiki/Logic-Types#RatioSteam)                             | float  | 0          | 1          | ✔    | ❌   |
| [RatioLiquidCarbonDioxide](../wiki/Logic-Types#RatioLiquidCarbonDioxide) | float  | 0          | 1          | ✔    | ❌   |
| [RatioLiquidPollutant](../wiki/Logic-Types#RatioLiquidPollutant)         | float  | 0          | 1          | ✔    | ❌   |
| [RatioLiquidNitrousOxide](../wiki/Logic-Types#RatioLiquidNitrousOxide)   | float  | 0          | 1          | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                           | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description        |
|-------------------------|----------|--------------------|
| Data                    | 0
| Pipe                    | 1

------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Large Tank)

| Large Tank | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructureTankBig.png)| ||
|____________ **General** ____________| ____________ | ____________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -1606848156
| Prefab Name | StructureTankBig
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature                           | 100℃
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Tank)](#kit-Tank) | 5
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Internal** ____________| ____________ |____________
| Volume                   | 50,000 l 
| Max Pressure             |  
| Convection               | 4.24
| Radiation                | 0.17

| Placement        |                 | | Dimensions |     |
|------------------|-----------------|-|------------|-----|
| Snapping         | Small Grid      | | Length     | 7
| Rotation         | Any             | | Height     | 8
| Required Support | None            | | Width      | 7

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)     | Type   | Min        | Max| Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | ----------------- |  
| [Open](../wiki/Logic-Types#open)                                         | bool   | 0          | 1          | ✔    | ✔    | Doesn't do anything.
| [Pressure](../wiki/Logic-Types#Pressure)                                 | float  | 0          |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                           | float  | 0          |            | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                                   | int    | 0          | 100        | ✔    | ✔    |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                           | float  | 0          | 1          | ✔    | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)             | float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)                       | float  | 0          | 1          | ✔    | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)                     | float  | 0          | 1          | ✔    | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)                     | float  | 0          | 1          | ✔    | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                             | float  | 0          | 1          | ✔    | ❌   |
| [Maximum](../wiki/Logic-Types#Maximum)                                   | int    | 100        | 100        | ✔    | ❌   |
| [Ratio](../wiki/Logic-Types#Ratio)                                       | float  | 0          | 1          | ✔    | ❌   |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                             | float  | 0          |            | ✔    | ❌   |
| [Volume](../wiki/Logic-Types#Volume)                                     | int    | 50000      | 50000      | ✔    | ❌   |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)               | float  | 0          | 1          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                             | int    | -1606848156| -1606848156| ✔    | ❌   |
| [Combustion](../wiki/Logic-Types#combustion)                             | bool   | 0          | 1          | ✔    | ❌   |
| [RatioLiquidNitrogen](../wiki/Logic-Types#RatioLiquidNitrogen)           | float  | 0          | 1          | ✔    | ❌   |
| [VolumeOfLiquid](../wiki/Logic-Types#VolumeOfLiquid)                     | float  | 0          |            | ✔    | ❌   |
| [RatioLiquidOxygen](../wiki/Logic-Types#RatioLiquidOxygen)               | float  | 0          | 1          | ✔    | ❌   |
| [RatioLiquidVolatiles](../wiki/Logic-Types#RatioLiquidVolatiles)         | float  | 0          | 1          | ✔    | ❌   |
| [RatioSteam](../wiki/Logic-Types#RatioSteam)                             | float  | 0          | 1          | ✔    | ❌   |
| [RatioLiquidCarbonDioxide](../wiki/Logic-Types#RatioLiquidCarbonDioxide) | float  | 0          | 1          | ✔    | ❌   |
| [RatioLiquidPollutant](../wiki/Logic-Types#RatioLiquidPollutant)         | float  | 0          | 1          | ✔    | ❌   |
| [RatioLiquidNitrousOxide](../wiki/Logic-Types#RatioLiquidNitrousOxide)   | float  | 0          | 1          | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                           | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description        |
|-------------------------|----------|--------------------|
| Data                    | 0
| Pipe Input              | 1

------------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Tank Insulated)

| Kit (Tank Insulated) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemKitTankInsulated.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔
| Nameable    | ❌
| Prefab Hash | 1021053608
| Prefab Name | ItemKitTankInsulated
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                       |     |
| Energy                                     | 500 | 
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 5g  | 5g
| [Steel](../wiki/Reagents#Steel)            | 20g | 20g
| [Silicon `Si`](../wiki/Reagents#Steel)     | 30g | 30g

------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Tank Small Insulated)

| Structure Tank Small Insulated | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructureTankSmallInsulated_BuildState0.png)| ||
|____________ **General** ____________| ____________ | ____________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 272136332
| Prefab Name | StructureTankSmallInsulated
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature                           | 100℃ 
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Tank Insulated)](#kit-Tank-Insulated) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Internal** ____________| ____________ |____________
| Volume                   | 6000 l 
| Max Pressure             |  
| Convection               | 0.758
| Radiation                | 0.03

| Placement        |                 | | Dimensions |     |
|------------------|-----------------|-|------------|-----|
| Snapping         | Small Grid      | | Length     | 3
| Rotation         | Any             | | Height     | 4
| Required Support | None            | | Width      | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)     | Type   | Min        | Max| Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | ----------------- |  
| [Open](../wiki/Logic-Types#open)                                         | bool   | 0          | 1          | ✔    | ✔    | Doesn't do anything.
| [Pressure](../wiki/Logic-Types#Pressure)                                 | float  | 0          |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                           | float  | 0          |            | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                                   | int    | 0          | 100        | ✔    | ✔    |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                           | float  | 0          | 1          | ✔    | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)             | float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)                       | float  | 0          | 1          | ✔    | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)                     | float  | 0          | 1          | ✔    | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)                     | float  | 0          | 1          | ✔    | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                             | float  | 0          | 1          | ✔    | ❌   |
| [Maximum](../wiki/Logic-Types#Maximum)                                   | int    | 100        | 100        | ✔    | ❌   |
| [Ratio](../wiki/Logic-Types#Ratio)                                       | float  | 0          | 1          | ✔    | ❌   |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                             | float  | 0          |            | ✔    | ❌   |
| [Volume](../wiki/Logic-Types#Volume)                                     | int    | 6000       | 6000       | ✔    | ❌   |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)               | float  | 0          | 1          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                             | int    | 272136332  | 272136332  | ✔    | ❌   |
| [Combustion](../wiki/Logic-Types#combustion)                             | bool   | 0          | 1          | ✔    | ❌   |
| [RatioLiquidNitrogen](../wiki/Logic-Types#RatioLiquidNitrogen)           | float  | 0          | 1          | ✔    | ❌   |
| [VolumeOfLiquid](../wiki/Logic-Types#VolumeOfLiquid)                     | float  | 0          |            | ✔    | ❌   |
| [RatioLiquidOxygen](../wiki/Logic-Types#RatioLiquidOxygen)               | float  | 0          | 1          | ✔    | ❌   |
| [RatioLiquidVolatiles](../wiki/Logic-Types#RatioLiquidVolatiles)         | float  | 0          | 1          | ✔    | ❌   |
| [RatioSteam](../wiki/Logic-Types#RatioSteam)                             | float  | 0          | 1          | ✔    | ❌   |
| [RatioLiquidCarbonDioxide](../wiki/Logic-Types#RatioLiquidCarbonDioxide) | float  | 0          | 1          | ✔    | ❌   |
| [RatioLiquidPollutant](../wiki/Logic-Types#RatioLiquidPollutant)         | float  | 0          | 1          | ✔    | ❌   |
| [RatioLiquidNitrousOxide](../wiki/Logic-Types#RatioLiquidNitrousOxide)   | float  | 0          | 1          | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                           | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description        |
|-------------------------|----------|--------------------|
| Data                    | 0
| Pipe Input              | 1

------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Tank Big (Insulated))

| Tank Big (Insulated)| ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructureTankBigInsulated.png)| ||
|____________ **General** ____________| ____________ | ____________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 1280378227
| Prefab Name | StructureTankBigInsulated
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature                           | 100℃
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Tank)](#kit-Tank) | 5
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Internal** ____________| ____________ |____________
| Volume                   | 50,000 l 
| Max Pressure             |  
| Convection               | 4.24
| Radiation                | 0.17

| Placement        |                 | | Dimensions |     |
|------------------|-----------------|-|------------|-----|
| Snapping         | Small Grid      | | Length     | 7
| Rotation         | Any             | | Height     | 8
| Required Support | None            | | Width      | 7

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)     | Type   | Min        | Max| Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | ----------------- |  
| [Open](../wiki/Logic-Types#open)                                         | bool   | 0          | 1          | ✔    | ✔    | Doesn't do anything.
| [Pressure](../wiki/Logic-Types#Pressure)                                 | float  | 0          |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                           | float  | 0          |            | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                                   | int    | 0          | 100        | ✔    | ✔    |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                           | float  | 0          | 1          | ✔    | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)             | float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)                       | float  | 0          | 1          | ✔    | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)                     | float  | 0          | 1          | ✔    | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)                     | float  | 0          | 1          | ✔    | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                             | float  | 0          | 1          | ✔    | ❌   |
| [Maximum](../wiki/Logic-Types#Maximum)                                   | int    | 100        | 100        | ✔    | ❌   |
| [Ratio](../wiki/Logic-Types#Ratio)                                       | float  | 0          | 1          | ✔    | ❌   |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                             | float  | 0          |            | ✔    | ❌   |
| [Volume](../wiki/Logic-Types#Volume)                                     | int    | 50000      | 50000      | ✔    | ❌   |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)               | float  | 0          | 1          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                             | int    | 1280378227 | 1280378227 | ✔    | ❌   |
| [Combustion](../wiki/Logic-Types#combustion)                             | bool   | 0          | 1          | ✔    | ❌   |
| [RatioLiquidNitrogen](../wiki/Logic-Types#RatioLiquidNitrogen)           | float  | 0          | 1          | ✔    | ❌   |
| [VolumeOfLiquid](../wiki/Logic-Types#VolumeOfLiquid)                     | float  | 0          |            | ✔    | ❌   |
| [RatioLiquidOxygen](../wiki/Logic-Types#RatioLiquidOxygen)               | float  | 0          | 1          | ✔    | ❌   |
| [RatioLiquidVolatiles](../wiki/Logic-Types#RatioLiquidVolatiles)         | float  | 0          | 1          | ✔    | ❌   |
| [RatioSteam](../wiki/Logic-Types#RatioSteam)                             | float  | 0          | 1          | ✔    | ❌   |
| [RatioLiquidCarbonDioxide](../wiki/Logic-Types#RatioLiquidCarbonDioxide) | float  | 0          | 1          | ✔    | ❌   |
| [RatioLiquidPollutant](../wiki/Logic-Types#RatioLiquidPollutant)         | float  | 0          | 1          | ✔    | ❌   |
| [RatioLiquidNitrousOxide](../wiki/Logic-Types#RatioLiquidNitrousOxide)   | float  | 0          | 1          | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                           | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description        |
|-------------------------|----------|--------------------|
| Data                    | 0
| Pipe Input              | 1

------------------------------------------------------------------------------------------------------------------------------------------------

# Liquid Tanks

------------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Liquid Tank)

------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Liquid Tank Small)

------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Liquid Tank Big)

------------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Insulated Liquid Tank)

------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Insulated Liquid Tank Small)

------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Insulated Liquid Tank Big)

------------------------------------------------------------------------------------------------------------------------------------------------
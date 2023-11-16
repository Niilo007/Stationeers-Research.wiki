* [Home](../wiki)
* [Heat Exchangers](../wiki/Heat-Exchangers#heat-exchangers)
* [Radiators](../wiki/Radiators#Radiators)
  * [Gas Radiators](../wiki/Radiators#Gas-Radiators)
    * [Kit (Pipe Radiator)](../wiki/Radiators#Kit-Pipe-Radiator)
      * [Structure (Pipe Convection Radiator)](../wiki/Radiators#Structure-Pipe-Convection-Radiator)
      * [Structure (Pipe Radiator)](../wiki/Radiators#Structure-Pipe-Radiator)
  * [Liquid Radiators](../wiki/Radiators#Liquid-Radiators)
    * [Kit (Pipe Radiator Liquid)](../wiki/Radiators#Kit-Pipe-Radiator-Liquid)
      * [Structure (Liquid Pipe Convection Radiator)](../wiki/Radiators#Structure-Liquid-Pipe-Convection-Radiator)
      * [Structure (Pipe Radiator Liquid)](../wiki/Radiators#Structure-Pipe-Radiator-Liquid)

------------------------------------------------------------------------------------------------------------------------------------------------

# Radiators

------------------------------------------------------------------------------------------------------------------------------------------------

## Gas Radiators

------------------------------------------------------------------------------------------------------------------------------------------------

### Kit (Pipe Radiator)

> This kit creates a [Pipe Radiator](#Structure-Pipe-Radiator) and [Pipe Convection Radiator](#Structure-Pipe-Convection-Radiator).

| Kit (Pipe Radiator) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemKitPipeRadiator.gif)| | 
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 920411066
| Prefab Name | ItemKitPipeRadiator
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes#item-classes)           | None    | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300℃  -->

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                   | 
| Energy                                 | 500 | 
| [Gold `Au`](../wiki/Reagents#Gold-Au-) | 3g  | 3g |
| [Steel](../wiki/Reagents#Steel)        | 2g  | 2g |

------------------------------------------------------------------------------------------------------------------------------------------------

#### Structure (Pipe Convection Radiator)

> A simple heat exchanger, pipe radiators can be placed on pipes to shed or gain heat, depending on the temperature of the surrounding atmosphere. If the atmosphere is hotter, heat will be added the gas within the pipe network, and visa versa if colder. In a vacuum, heat will be radiated. 
>
> The speed of heat gain or loss will depend on the gas in question. Adding multiple radiators will speed up heat transfer.

| Pipe Convection Radiator | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePipeRadiator.png)| ||
|____________ **General** ____________| ____________ | ____________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 1696603168
| Prefab Name | StructurePipeRadiator
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature                           | NA 
| [Autoignition](../wiki/Autoignition) Temperature | NA  
|_________ **Construction** _________ | ______________| ______________
| Placement Cost   | [Kit (Pipe Radiator)](#kit-Pipe-Radiator) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches)
|____________ **Internal** ____________| ____________ |____________
| Volume                                           | 0 l
| [Max Pressure](../wiki/Physics#pressure-delta)   | 
| [Convection](../wiki/Physics#thermal-convection) | 1.05
| [Radiation](../wiki/Physics#thermal-radiation)   | 0.79

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Any             | | Height     | 1
| Required Support | Gas Pipe        | | Width      | 1

<details><summary>Show Inaccessible Data:</summary>    

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min        | Max        | Read | Write | Device Specific Behaviours      |
| ---------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------- |  
| [Pressure](../wiki/Logic-Types#Pressure)                         | float  | 0          | 0          | ❌   | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                   | float  | 0          | 0          | ❌   | ❌   |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                   | float  | 0          | 0          | ❌   | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)     | float  | 0          | 0          | ❌   | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)               | float  | 0          | 0          | ❌   | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)             | float  | 0          | 0          | ❌   | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)             | float  | 0          | 0          | ❌   | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                     | float  | 0          | 0          | ❌   | ❌   |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                     | float  | 0          | 0          | ❌   | ❌   | 
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)       | float  | 0          | 0          | ❌   | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                     | int    | 1696603168 | 1696603168 | ❌   | ❌   |
| [Combustion](../wiki/Logic-Types#Combustion)                     | bool   | 0          | 0          | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ❌   | ❌   |

</details>

------------------------------------------------------------------------------------------------------------------------------------------------

#### Structure (Pipe Radiator)

> A pipe mounted radiator optimized for radiating heat in vacuums.

| Pipe Radiator | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePipeRadiatorFlat_BuildState0.png)| ||
|____________ **General** ____________| ____________ | ____________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -399883995
| Prefab Name | StructurePipeRadiatorFlat
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature                           | NA 
| [Autoignition](../wiki/Autoignition) Temperature | NA  
|_________ **Construction** _________ | ______________| ______________
| Placement Cost   | [Kit (Pipe Radiator)](#kit-Pipe-Radiator) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches)
|____________ **Internal** ____________| ____________ |____________
| Volume                                           | 0 l
| [Max Pressure](../wiki/Physics#pressure-delta)   | 
| [Convection](../wiki/Physics#thermal-convection) | 0.231
| [Radiation](../wiki/Physics#thermal-radiation)   | 3.46

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Any             | | Height     | 1
| Required Support | Gas Pipe        | | Width      | 1

<details><summary>Show Inaccessible Data:</summary>    

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min        | Max        | Read | Write | Device Specific Behaviours      |
| ---------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------- |  
| [Pressure](../wiki/Logic-Types#Pressure)                         | float  | 0          | 0          | ❌   | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                   | float  | 0          | 0          | ❌   | ❌   |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                   | float  | 0          | 0          | ❌   | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)     | float  | 0          | 0          | ❌   | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)               | float  | 0          | 0          | ❌   | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)             | float  | 0          | 0          | ❌   | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)             | float  | 0          | 0          | ❌   | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                     | float  | 0          | 0          | ❌   | ❌   |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                     | float  | 0          | 0          | ❌   | ❌   | 
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)       | float  | 0          | 0          | ❌   | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                     | int    | -399883995 | -399883995 | ❌   | ❌   |
| [Combustion](../wiki/Logic-Types#Combustion)                     | bool   | 0          | 0          | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ❌   | ❌   |

</details>

------------------------------------------------------------------------------------------------------------------------------------------------

## Liquid Radiators

------------------------------------------------------------------------------------------------------------------------------------------------

### Kit (Pipe Radiator Liquid)

> This kit creates a [Pipe Radiator Liquid](#Structure-Pipe-Radiator-Liquid) and [Liquid Pipe Convection Radiator](#Structure-Liquid-Pipe-Convection-Radiator).

| Kit (Pipe Radiator Liquid) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/ItemKitPipeRadiatorLiquid.gif)| | 
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅16.11.2023✅-->
| Nameable    | ❌ <!--✅16.11.2023✅-->
| Prefab Hash | -1697302609
| Prefab Name | ItemKitPipeRadiatorLiquid
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes#item-classes)           | None    | 0 <!--✅16.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default | 0 <!--✅16.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300℃  -->

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                   | 
| Energy                                 | 500 | 
| [Gold `Au`](../wiki/Reagents#Gold-Au-) | 3g  | 3g |
| [Steel](../wiki/Reagents#Steel)        | 2g  | 2g |

------------------------------------------------------------------------------------------------------------------------------------------------

#### Structure (Liquid Pipe Convection Radiator)

> A simple heat exchanger, pipe radiators can be placed on pipes to shed or gain heat, depending on the temperature of the surrounding atmosphere. If the atmosphere is hotter, heat will be added to the liquid within the pipe network, and visa versa if colder. In a vacuum, heat will be radiated. 
>
> The speed of heat gain or loss will depend on the liquid in question. Adding multiple radiators will speed up heat transfer.

| Liquid Pipe Convection Radiator | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructureLiquidPipeRadiator_BuildState0.png)| ||
|____________ **General** ____________| ____________ | ____________
| Paintable   | ✔  <!--✅16.11.2023✅-->
| Nameable    | ✔  <!--✅16.11.2023✅-->
| Prefab Hash | 2072805863
| Prefab Name | StructureLiquidPipeRadiator
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature                           | NA 
| [Autoignition](../wiki/Autoignition) Temperature | NA  
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Pipe Radiator Liquid)](#kit-Pipe-Radiator-Liquid) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches) <!--✅16.11.2023✅-->
|____________ **Internal** ____________| ____________ |____________
| Volume                                           | 0 l
| [Max Pressure](../wiki/Physics#pressure-delta)   | 
| [Convection](../wiki/Physics#thermal-convection) | 1.02
| [Radiation](../wiki/Physics#thermal-radiation)   | 0.763

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Any             | | Height     | 1
| Required Support | Liquid Pipe     | | Width      | 1

<details><summary>Show Inaccessible Data:</summary>    

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min        | Max        | Read | Write | Device Specific Behaviours      |
| ---------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------- |  
| [Pressure](../wiki/Logic-Types#Pressure)                         | float  | 0          | 0          | ❌   | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                   | float  | 0          | 0          | ❌   | ❌   |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                   | float  | 0          | 0          | ❌   | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)     | float  | 0          | 0          | ❌   | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)               | float  | 0          | 0          | ❌   | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)             | float  | 0          | 0          | ❌   | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)             | float  | 0          | 0          | ❌   | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                     | float  | 0          | 0          | ❌   | ❌   |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                     | float  | 0          | 0          | ❌   | ❌   | 
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)       | float  | 0          | 0          | ❌   | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                     | int    | 2072805863 | 2072805863 | ❌   | ❌   |
| [Combustion](../wiki/Logic-Types#Combustion)                     | bool   | 0          | 0          | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ❌   | ❌   |

</details>

------------------------------------------------------------------------------------------------------------------------------------------------

#### Structure (Pipe Radiator Liquid)

> A liquid pipe mounted radiator optimized for radiating heat in vacuums.

| Pipe Radiator Liquid | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructurePipeRadiatorFlatLiquid_BuildState0.png)| ||
|____________ **General** ____________| ____________ | ____________
| Paintable   | ✔  <!--✅16.11.2023✅-->
| Nameable    | ✔  <!--✅16.11.2023✅-->
| Prefab Hash | 2024754523
| Prefab Name | StructurePipeRadiatorFlatLiquid
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature                           | NA 
| [Autoignition](../wiki/Autoignition) Temperature | NA  
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Pipe Radiator Liquid)](#kit-Pipe-Radiator-Liquid) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches) <!--✅16.11.2023✅-->
|____________ **Internal** ____________| ____________ |____________
| Volume                                           | 0 l
| [Max Pressure](../wiki/Physics#pressure-delta)   | 
| [Convection](../wiki/Physics#thermal-convection) | 0.231
| [Radiation](../wiki/Physics#thermal-radiation)   | 3.46

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Any             | | Height     | 1
| Required Support | Liquid Pipe     | | Width      | 1

<details><summary>Show Inaccessible Data:</summary>    

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min        | Max        | Read | Write | Device Specific Behaviours      |
| ---------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------- |  
| [Pressure](../wiki/Logic-Types#Pressure)                         | float  | 0          | 0          | ❌   | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                   | float  | 0          | 0          | ❌   | ❌   |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                   | float  | 0          | 0          | ❌   | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)     | float  | 0          | 0          | ❌   | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)               | float  | 0          | 0          | ❌   | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)             | float  | 0          | 0          | ❌   | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)             | float  | 0          | 0          | ❌   | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                     | float  | 0          | 0          | ❌   | ❌   |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                     | float  | 0          | 0          | ❌   | ❌   | 
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)       | float  | 0          | 0          | ❌   | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                     | int    | 2024754523 | 2024754523 | ❌   | ❌   |
| [Combustion](../wiki/Logic-Types#Combustion)                     | bool   | 0          | 0          | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ❌   | ❌   |

</details>

------------------------------------------------------------------------------------------------------------------------------------------------
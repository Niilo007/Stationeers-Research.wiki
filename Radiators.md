* [Home](../wiki)
* [Heat Exchangers](../wiki/Heat-Exchangers#heat-exchangers)
* [Radiators](../wiki/Radiators#Radiators)
  * [Gas Radiators](../wiki/Radiators#Gas-Radiators)
    * [Kit (Pipe Radiator)](../wiki/Radiators#Kit-Pipe-Radiator)
      * [Structure (Pipe Convection Radiator)](../wiki/Radiators#Structure-Pipe-Convection-Radiator)
      * [Structure (Pipe Radiator)](../wiki/Radiators#Structure-Pipe-Radiator)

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

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | 1696603168  | 1696603168  | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |             |             | ❌   | ❌   |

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

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | -399883995  | -399883995  | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |             |             | ❌   | ❌   |

------------------------------------------------------------------------------------------------------------------------------------------------
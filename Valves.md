* [Home](../wiki)
* [Pipes](../wiki/Pipes)
* [Gas Valves](../wiki/Valves#Gas-valves)
  * [Kit (Pipe Valve)](../wiki/Valves#kit-Pipe-Valve)
    * [Structure (Valve)](../wiki/Valves#structure-Valve)
    * [Structure (One Way Valve (Gas))](../wiki/Valves#structure-one-way-Valve-gas)
    * [Structure (Condensation Valve)](../wiki/Valves#structure-Condensation-Valve)
    * [Structure (Expansion Valve)](../wiki/Valves#structure-Expansion-Valve)
  * [Kit (Digital Valve)](../wiki/Valves#kit-Digital-Valve)
    * [Structure (Digital Valve)](../wiki/Valves#structure-Digital-Valve)
* [Liquid Valves](../wiki/Valves#Liquid-valves)
  * [Kit (Liquid Pipe Valve)](../wiki/Valves#kit-Liquid-Pipe-Valve)
    * [Structure (Liquid Valve)](../wiki/Valves#structure-Liquid-Valve)
    * [Structure (One Way Valve (Liquid))](../wiki/Valves#structure-one-way-Valve-Liquid)
  * [Kit (Liquid Digital Valve)](../wiki/Valves#kit-Liquid-Digital-Valve)
    * [Structure (Liquid Digital Valve)](../wiki/Valves#structure-Liquid-Digital-Valve)

------------------------------------------------------------------------------------------------------------------------

# Gas Valves

------------------------------------------------------------------------------------------------------------------------

## Kit (Pipe Valve)

> This kit creates a [Valve](#Structure-Valve).

| Kit (Pipe Valve) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemPipeValve.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ | || 
| Prefab Hash | 799323450
| Prefab Name | ItemPipeValve
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10 
| [Class](../wiki/Item-Classes)                        | None    |0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default |0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  |  | 
| Energy                                     | 500| 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 3g | 3g |
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 2g | 2g

------------------------------------------------------------------------------------------------------------------------

### Structure (Valve)

* Manually operated valve.
* Bi-directional.

| Valve |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemPipeValve.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Prefab Hash | -692036078
| Prefab Name | StructureValve
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA   |
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Pipe Valve)](#kit-pipe-valve) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | None       | | Width      | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 100        | ❌   | ❌   |
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100        | ❌   | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ❌   | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ❌   | ❌   | 
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -692036078 | -692036078 | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ❌   | ❌   |

|Connections              |          |
|-------------------------|----------|
| Pipe                    | 0
| Pipe                    | 1

------------------------------------------------------------------------------------------------------------------------

### Structure (One Way Valve (Gas))

> The one way valve moves gas in one direction only: from input side to output side. It only permits flow if the input pressure is higher than output pressure.

* Cannot be closed, always open.
* The one way valve is very flammable, compared to the non-flammable [valve](#Structure-Valve).

| One Way Valve (Gas)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePipeOneWayValve_BuildState0.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Prefab Hash | 1580412404
| Prefab Name | StructurePipeOneWayValve
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃   | <!-- ℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Pipe Valve)](#kit-pipe-valve) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | None       | | Width      | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 100        | ❌   | ❌   |
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100        | ❌   | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ❌   | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 1580412404 | 1580412404 | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ❌   | ❌   |

|Connections              |          |
|-------------------------|----------|
| Pipe Input              | 0
| Pipe Output             | 1

------------------------------------------------------------------------------------------------------------------------

# Liquid Valves

------------------------------------------------------------------------------------------------------------------------

## Kit (Liquid Pipe Valve)

> This kit creates a [Liquid Valve](#Structure-Liquid-Valve).

| Kit (Liquid Pipe Valve) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/ItemLiquidPipeValve.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ | || 
| Prefab Hash | -2126113312
| Prefab Name | ItemLiquidPipeValve
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10 
| [Class](../wiki/Item-Classes)                        | None    |0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default |0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  |  | 
| Energy                                     | 500| 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 3g | 3g |
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 2g | 2g

------------------------------------------------------------------------------------------------------------------------

### Structure (Liquid Valve)

* Manually operated valve.
* Bi-directional.

| Liquid Valve |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructureLiquidValve_BuildState0.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Prefab Hash | 1849974453
| Prefab Name | StructureLiquidValve
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA   |
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Liquid Pipe Valve)](#kit-Liquid-pipe-valve) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | None       | | Width      | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 100        | ❌   | ❌   |
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100        | ❌   | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ❌   | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ❌   | ❌   | 
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 1849974453 | 1849974453 | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ❌   | ❌   |

|Connections              |          |
|-------------------------|----------|
| Pipe Liquid             | 0
| Pipe Liquid             | 1

------------------------------------------------------------------------------------------------------------------------

### Structure (One Way Valve (Liquid))

> The one way valve moves gas in one direction only: from input side to output side. It only permits flow if the input pressure is higher than output pressure.

* Cannot be closed, always open.
* The one way valve is very flammable, compared to the non-flammable [valve](#Structure-Valve).

| One Way Valve (Liquid)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructureLiquidPipeOneWayValve_BuildState0.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Prefab Hash | -782453061
| Prefab Name | StructureLiquidPipeOneWayValve
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃   | <!-- ℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Liquid Pipe Valve)](#kit-Liquid-pipe-valve) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | None       | | Width      | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 100        | ❌   | ❌   |
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100        | ❌   | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ❌   | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -782453061 | -782453061 | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ❌   | ❌   |

|Connections              |          |
|-------------------------|----------|
| PipeLiquid Input        | 0
| PipeLiquid Output       | 1

------------------------------------------------------------------------------------------------------------------------

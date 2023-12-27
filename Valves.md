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
| Paintable   | ✔ 
| Nameable    | ❌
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

| Valve |V||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemPipeValve.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/V.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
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

<details><summary>Show Inaccessible Data:</summary>    

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 100        | ❌   | ❌   |
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100        | ❌   | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ❌   | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ❌   | ❌   | 
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -692036078 | -692036078 | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ❌   | ❌   |

</details>

| Connections             | Port     | Description      |
|-------------------------|----------|------------------|
| Pipe                    | 0
| Pipe                    | 1

------------------------------------------------------------------------------------------------------------------------

### Structure (One Way Valve (Gas))

> The one way valve moves gas in one direction only: from input side to output side. It only permits flow if the input pressure is higher than output pressure.

* Cannot be closed, always open.
* One way.
* The one way valve is very flammable, compared to the non-flammable [valve](#Structure-Valve).

| One Way Valve (Gas)|OWV||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePipeOneWayValve_BuildState0.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/OWV.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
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

<details><summary>Show Inaccessible Data:</summary>    

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 100        | ❌   | ❌   |
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100        | ❌   | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ❌   | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 1580412404 | 1580412404 | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ❌   | ❌   |

</details>

| Connections             | Port     | Description      |
|-------------------------|----------|------------------|
| Pipe Input              | 0
| Pipe Output             | 1

------------------------------------------------------------------------------------------------------------------------

### Structure (Condensation Valve)

> Allows for the removal of any liquids from a gas pipe into a liquid pipe. Only allows liquids to pass in one direction.

* Manually operated valve.
* One way.

| Condensation Valve|CoV||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructureCondensationValve_BuildState0.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/CoV.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | -965741795
| Prefab Name | StructureCondensationValve
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA   | <!-- ℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | NA|
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Pipe Valve)](#kit-pipe-valve) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | None       | | Width      | 1

<details><summary>Show Inaccessible Data:</summary>    

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 100        | ❌   | ❌   |
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100        | ❌   | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ❌   | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ❌   | ❌   | 
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -965741795 | -965741795 | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ❌   | ❌   |

</details>

| Connections             | Port     | Description      |
|-------------------------|----------|------------------|
| PipeLiquid Output       | 0
| Pipe Input              | 1

------------------------------------------------------------------------------------------------------------------------

### Structure (Expansion Valve)

> Allows for moving liquids from a liquid pipe into a gas pipe. Only allows liquids to pass in one direction. Typically this is done to allow the liquid to evaporate into a gas as part of an airconditioning loop.

* Manually operated valve.
* One way.

| Expansion Valve|ExV||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructureExpansionValve_BuildState0.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/ExV.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 195298587
| Prefab Name | StructureExpansionValve
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA   | <!-- ℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | NA|
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Pipe Valve)](#kit-pipe-valve) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | None       | | Width      | 1

<details><summary>Show Inaccessible Data:</summary>    

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 100        | ❌   | ❌   |
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100        | ❌   | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ❌   | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ❌   | ❌   | 
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 195298587  | 195298587  | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ❌   | ❌   |

</details>

| Connections             | Port     | Description      |
|-------------------------|----------|------------------|
| Pipe Output             | 0
| PipeLiquid Input        | 1

------------------------------------------------------------------------------------------------------------------------

## Kit (Digital Valve)

> This kit creates a [Digital Valve](#Structure-Digital-Valve).

| Kit (Digital Valve) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemPipeDigitalValve.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -1532448832
| Prefab Name | ItemPipeDigitalValve
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5
| [Class](../wiki/Item-Classes)                        | None    | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits    | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA  |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  |  | 
| Energy                                     | 500| 
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 2g | 2g
| [Steel](../wiki/Reagents#Steel)            | 5g | 5g
| [Invar](../wiki/Reagents#Invar)            | 3g | 3g

------------------------------------------------------------------------------------------------------------------------

### Structure (Digital Valve)

> The digital valve allows [Stationeers](../wiki/Factions#stationeers) to create [logic-controlled]() valves and pipe networks.

* Bi-directional.
* Can be operated manually.
* NC

| Digital Valve | DV ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructureDigitalValve.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/DV.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | -1280984102
| Prefab Name | StructureDigitalValve
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA   | <!-- ℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Digital Valve)](#kit-digital-valve) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 5W                | 5W <!--✅27.12.2023✅-->
| Heat Generation                   | 1W                | 1W <!--✅27.12.2023✅-->

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | None       | | Width      | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                        | bool   | 0          | 1            | ✔    | ❌   |
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1            | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#lock)                          | bool   | 0          | 1            | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 100          | ✔    | ✔    |
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100          | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1            | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1            | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)        | float  | -1         | 5            | ✔    | ❌   |<!--✅27.12.2023✅-->
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -1280984102| -1280984102  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |              | ✔    | ❌   |

| Connections             | Port     | Description      |
|-------------------------|----------|------------------|
| Pipe Output             | 0
| Pipe Input              | 1
| Power And Data          | 2

------------------------------------------------------------------------------------------------------------------------

# Liquid Valves

------------------------------------------------------------------------------------------------------------------------

## Kit (Liquid Pipe Valve)

> This kit creates a [Liquid Valve](#Structure-Liquid-Valve).

| Kit (Liquid Pipe Valve) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/ItemLiquidPipeValve.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔
| Nameable    | ❌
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

| Liquid Valve |LV||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructureLiquidValve_BuildState0.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/LV.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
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

<details><summary>Show Inaccessible Data:</summary>    

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 100        | ❌   | ❌   |
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100        | ❌   | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ❌   | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ❌   | ❌   | 
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 1849974453 | 1849974453 | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ❌   | ❌   |

</details>

| Connections             | Port     | Description      |
|-------------------------|----------|------------------|
| Pipe Liquid             | 0
| Pipe Liquid             | 1

------------------------------------------------------------------------------------------------------------------------

### Structure (One Way Valve (Liquid))

> The one way valve moves gas in one direction only: from input side to output side. It only permits flow if the input pressure is higher than output pressure.

* Cannot be closed, always open.
* One way.
* The one way valve is very flammable, compared to the non-flammable [valve](#Structure-Valve).

| One Way Valve (Liquid)|LOWV||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructureLiquidPipeOneWayValve_BuildState0.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/LOWV.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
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

<details><summary>Show Inaccessible Data:</summary>    

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 100        | ❌   | ❌   |
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100        | ❌   | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ❌   | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -782453061 | -782453061 | ❌   | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ❌   | ❌   |

</details>

| Connections             | Port     | Description      |
|-------------------------|----------|------------------|
| PipeLiquid Input        | 0
| PipeLiquid Output       | 1

------------------------------------------------------------------------------------------------------------------------

## Kit (Liquid Digital Valve)

| Kit (Liquid Digital Valve) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/ItemWaterPipeDigitalValve.gif)||
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 309693520
| Prefab Name | ItemWaterPipeDigitalValve
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5
| [Class](../wiki/Item-Classes)                        | None    | 0 <!--✅Confirmed 27.10.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits    | 1 <!--✅Confirmed 27.10.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA  |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  |  | 
| Energy                                     | 500| 
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 2g | 2g
| [Steel](../wiki/Reagents#Steel)            | 5g | 5g
| [Invar](../wiki/Reagents#Invar)            | 3g | 3g

------------------------------------------------------------------------------------------------------------------------

### Structure (Liquid Digital Valve)

* Bi-directional.
* Can be operated manually.
* NC

| Liquid Digital Valve | LDV ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructureWaterDigitalValve_BuildState0.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/LDV.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | -517628750
| Prefab Name | StructureWaterDigitalValve
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA   | <!-- ℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Liquid Digital Valve)](#kit-Liquid-digital-valve) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 5W                | 5W <!--✅27.12.2023✅-->
| Heat Generation                   | 1W                | 1W <!--✅27.12.2023✅-->

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | None       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                        | bool   | 0          | 1            | ✔    | ❌   |
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1            | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#lock)                          | bool   | 0          | 1            | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 100          | ✔    | ✔    |
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100          | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1            | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1            | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)        | float  | -1         | 5            | ✔    | ❌   |<!--✅27.12.2023✅-->
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -517628750 | -517628750   | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |              | ✔    | ❌   |

| Connections             | Port     | Description      |
|-------------------------|----------|------------------|
| PipeLiquid Output       | 0
| PipeLiquid Input        | 1
| Power And Data          | 2

------------------------------------------------------------------------------------------------------------------------

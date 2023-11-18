* [Home](../wiki)
* [Pipes](../wiki/Pipes)
* [Pressure Regulators](../wiki/Regulators#Pressure-Regulators)
  * [Kit (Pressure Regulator)](../wiki/Regulators#kit-Pressure-Regulator)
    * [Structure (Pressure Regulator)](../wiki/Regulators#structure-Pressure-Regulator)
    * [Structure (Back Pressure Regulator)](../wiki/Regulators#structure-Back-Pressure-Regulator)
    * [Structure (Pressurant Valve)](../wiki/Regulators#structure-Pressurant-Valve)
    * [Structure (Purge Valve)](../wiki/Regulators#structure-Purge-Valve)
* [Liquid Regulators](../wiki/Regulators#Liquid-Regulators)
  * [Kit (Liquid Regulator)](../wiki/Regulators#kit-Liquid-Regulator)
    * [Structure (Liquid Volume Regulator)](../wiki/Regulators#structure-Liquid-volume-Regulator)
    * [Structure (Liquid Back Volume Regulator)](../wiki/Regulators#structure-Liquid-Back-volume-Regulator)

------------------------------------------------------------------------------------------------------------------------

# Pressure Regulators

------------------------------------------------------------------------------------------------------------------------

## Kit (Pressure Regulator)

> This kit produces a single [Pressure Regulator]().

| Kit (Pressure Regulator) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemKitRegulator.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ |
| Prefab Hash | 1181371795
| Prefab Name | ItemKitRegulator
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 
| [Class](../wiki/Item-Classes)                        | None |0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits |1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 700℃  | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                       |     | 
| Energy                                     | 500 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 5g  | 5g
| [Gold `Au`](../wiki/Reagents#Gold-au-)     | 1g  | 1g
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 2g  | 2g

------------------------------------------------------------------------------------------------------------------------

### Structure (Pressure Regulator)

> Controlling the flow of gas between two pipe networks, pressure regulators shift gas until a set pressure on the outlet side is achieved, or the gas supply is exhausted. The back pressure regulator, by contrast, will only operate when pressure on the intake side exceeds the set value. With a max pressure of over 20,000kPa, it requires power to operate.

* []()<details><summary>Gas movement rate is linear with pressure differential of input and output.</summary>    
![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Regulator%20Speed%20v2.PNG)

| Pressure Regulator | PR||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePressureRegulator.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/PR.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Prefab Hash | 209854039
| Prefab Name | StructurePressureRegulator
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA   |
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Pressure Regulator)](#kit-Pressure-Regulator) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 100W              | 100W
| Heat Generation                   | 20W               | 20W

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | None       | | Width      | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 60,795     | ✔    | ✔    | Sets minimum output pressure, in kPa.
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 60,795     | 60,795     | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | -1         | 100        | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 209854039  | 209854039  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Connections              |          |
|-------------------------|----------|
| Pipe Input              | 0
| Pipe Output             | 1
| Power And Data          | 2

------------------------------------------------------------------------------------------------------------------------

### Structure (Back Pressure Regulator)

> Unlike the [Pressure Regulator](#structure-Pressure-Regulator), which closes when the input exceeds a given pressure, the back pressure regulator opens when input pressure reaches a given value.

| Back Pressure Regulator |BPR||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructureBackPressureRegulator.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/BPR.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Prefab Hash | -1149857558
| Prefab Name | StructureBackPressureRegulator
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA   |
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Pressure Regulator)](#kit-Pressure-Regulator) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 100W              | 100W
| Heat Generation                   | 20W               | 20W

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | None       | | Width      | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 60,795     | ✔    | ✔    | Sets maximum input pressure, in kPa.
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 60,795     | 60,795     | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | -1         | 100        | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -1149857558| -1149857558| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Connections              |          |
|-------------------------|----------|
| Pipe Input              | 0
| Pipe Output             | 1
| Power And Data          | 2

------------------------------------------------------------------------------------------------------------------------

### Structure (Pressurant Valve)

> Pumps gas into a liquid pipe in order to raise the pressure

| Pressurant Valve| PrV ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePressurantValve_BuildState0.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/PrV.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Prefab Hash | 23052817
| Prefab Name | StructurePressurantValve
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA   |
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Pressure Regulator)](#kit-Pressure-Regulator) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 100W              | 100W
| Heat Generation                   | 20W               | 20W

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | None       | | Width      | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 60,795     | ✔    | ✔    | Sets minimum output pressure, in kPa.
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 60,795     | 60,795     | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | -1         | 100        | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 23052817   | 23052817   | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Connections              |          |
|-------------------------|----------|
| Pipe Input              | 0
| PipeLiquid Output       | 1 
| Power And Data          | 2

------------------------------------------------------------------------------------------------------------------------

### Structure (Purge Valve)

> Allows for removal of pressurant gas and evaporated liquids from a liquid pipe. Similar in function to a [Back Pressure Regulator](#Structure-Back-Pressure-Regulator) the [Purge Valve](#Structure-Purge-Valve) moves gas from the input liquid pipe to the output gas pipe aiming to keep the pressure of the input at the target setting.

| Purge Valve |PuV||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePurgeValve_BuildState0.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/PuV.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Prefab Hash | -737232128
| Prefab Name | StructurePurgeValve
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA   |
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Pressure Regulator)](#kit-Pressure-Regulator) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 100W              | 100W
| Heat Generation                   | 20W               | 20W

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | None       | | Width      | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 60,795     | ✔    | ✔    | Sets maximum input pressure, in kPa.
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 60,795     | 60,795     | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | -1         | 100        | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -737232128 | -737232128 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Connections              |          |
|-------------------------|----------|
| PipeLiquid Input        | 0
| Pipe Output             | 1
| Power And Data          | 2

------------------------------------------------------------------------------------------------------------------------

# Liquid Regulators

------------------------------------------------------------------------------------------------------------------------

## Kit (Liquid Regulator)

| Kit (Liquid Regulator) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructureLiquidPressureRegulator_BuildState0.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ |
| Prefab Hash | 482248766
| Prefab Name | ItemKitLiquidRegulator
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 
| [Class](../wiki/Item-Classes)                        | None |0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits |1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 700℃  | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                       |     | 
| Energy                                     | 500 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 5g  | 5g
| [Gold `Au`](../wiki/Reagents#Gold-au-)     | 1g  | 1g
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 2g  | 2g

------------------------------------------------------------------------------------------------------------------------

### Structure (Liquid Volume Regulator)

> Regulates the volume ratio of liquid in the output Liquid pipe. This is expressed as percentage where 100 is totally full and 0 is empty.

* Acts like a [one way valve](../wiki/Valves#structure-one-way-Valve-gas) for gasses, when on.

| Liquid Volume Regulator |LVR||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructureLiquidPressureRegulator_BuildState0.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/LVR.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Prefab Hash | 482248766
| Prefab Name | StructureLiquidPressureRegulator
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA   |
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Liquid Regulator)](#kit-Liquid-Regulator) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 100W              | 100W
| Heat Generation                   | 20W               | 20W

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | None       | | Width      | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 100        | ✔    | ✔    | Sets minimum liquid volume of output, in %.
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100        | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | -1         | 100        | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 482248766  | 482248766  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Connections              |          |
|-------------------------|----------|
| PipeLiquid Input        | 0
| PipeLiquid Output       | 1
| Power And Data          | 2

------------------------------------------------------------------------------------------------------------------------

### Structure (Liquid Back Volume Regulator)

> Regulates the volume ratio of liquid in the input Liquid pipe. This is expressed as percentage where 100 is totally full and 0 is empty.

* Acts like a [one way valve](../wiki/Valves#structure-one-way-Valve-gas) for gasses, when on.

| Liquid Back Volume Regulator |LBVR||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructureBackLiquidPressureRegulator_BuildState0.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/LBVR.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Prefab Hash | 2099900163
| Prefab Name | StructureBackLiquidPressureRegulator
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA   |
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Liquid Regulator)](#kit-Liquid-Regulator) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 100W              | 100W
| Heat Generation                   | 20W               | 20W

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | None       | | Width      | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 100        | ✔    | ✔    | Sets maximum liquid volume of input, in %.
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100        | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | -1         | 100        | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 2099900163 | 2099900163 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Connections              |          |
|-------------------------|----------|
| PipeLiquid Input        | 0
| PipeLiquid Output       | 1
| Power And Data          | 2

------------------------------------------------------------------------------------------------------------------------
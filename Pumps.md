* [Home](../wiki)
* [Pipes](../wiki/Pipes)
* [Valves](../wiki/Valves)
* [Regulators](../wiki/Regulators)
* [Gas Vents](../wiki/Gas-Vents#Gas-Vents)
* [Gas Pumps](../wiki/Pumps#Gas-Pumps)
  * [Kit (Volume Pump)](../wiki/Pumps#kit-volume-pump)
    * [Structure (Volume Pump)](../wiki/Pumps#structure-volume-pump)
  * [Kit (Turbo Volume Pump - Gas)](../wiki/Pumps#kit-turbo-volume-pump---gas)
    * [Structure (Turbo Volume Pump - (Gas))](../wiki/Pumps#structure-turbo-volume-pump---gas)
* [Liquid Pumps](../wiki/Pumps#Liquid-Pumps)
  * [Kit (Liquid Volume Pump)](../wiki/Pumps#kit-liquid-volume-pump)
    * [Structure (Liquid Volume Pump)](../wiki/Pumps#structure-liquid-volume-pump)
  * [Kit (Turbo Volume Pump - Liquid)](../wiki/Pumps#kit-turbo-volume-pump---liquid)
    * [Structure (Turbo Volume Pump - (Liquid))](../wiki/Pumps#structure-turbo-volume-pump---liquid)

------------------------------------------------------------------------------------------------------------------------

# Gas Pumps

------------------------------------------------------------------------------------------------------------------------

## Kit (Volume Pump)

> This kit creates a [Volume Pump](#Structure-Volume-Pump).

| Kit (Volume Pump) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemPipeVolumePump.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -1766301997
| Prefab Name | ItemPipeVolumePump
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 
| [Class](../wiki/Item-Classes)                        | None |0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits |1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  |  | 
| Energy          | 500| 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 5g | 5g |
| [Gold `Au`](../wiki/Reagents#Gold-au-)     | 2g | 2g
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 3g | 3g

------------------------------------------------------------------------------------------------------------------------

### Structure (Volume Pump)

> The volume pump pumps pumpable gases. It also separates out pipe networks into separate networks.

* []()<details><summary>Moles / Tick = Min(Volume Pump Setting / Input Network Volume * Input Moles, Input Moles)</summary>   
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Pump%20Moles%20Tick.PNG)
* Gas volume pumps treat liquids the same way as gasses.

| Volume Pump | VP||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructureVolumePump.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/VP.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -321403609
| Prefab Name | StructureVolumePump
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA   |
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Volume Pump)](#kit-volume-pump) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 0W                | 200W
| Heat Generation                   | 0W                | 40W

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
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 10         | ✔    | ✔    | Sets pump speed in liters
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 10         | 10         | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | -1         | 200        | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -321403609 | -321403609 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Connections              |          |
|-------------------------|----------|
| Pipe Output             | 0
| Pipe Input              | 1
| Power And Data          | 2

------------------------------------------------------------------------------------------------------------------------

## Kit (Turbo Volume Pump - Gas)

> Creates a [Turbo Volume Pump - (Gas)](#structure-turbo-volume-pump---gas).

| Kit (Turbo Volume Pump - Gas) | | |
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemKitTurboVolumePump.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -1248429712
| Prefab Name | ItemKitTurboVolumePump
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 | ||
| [Class](../wiki/Item-Classes)                        | None |0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default[*](https://github.com/Niilo007/Stationeers-Research/issues/37)|0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃| <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|

| Made In | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                       |    | 
| Energy                                     | 500| 
| [Gold `Au`](../wiki/Reagents#Gold-au-)     | 4g |
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 4g | 
| [Steel](../wiki/Reagents#Steel)            | 5g | 
| [Electrum](../wiki/Reagents#Electrum)      | 5g | 
 
------------------------------------------------------------------------------------------------------------------------

### Structure (Turbo Volume Pump - (Gas))

> Shifts 10 times more gas than a basic [Volume Pump](#Structure-Volume-Pump), with a mode that can be set to flow in either direction.

* []()<details><summary>Moles / Tick = Min(Volume Pump Setting / Input Network Volume * Input Moles, Input Moles)</summary>   
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Pump%20Moles%20Tick.PNG)
* Gas volume pumps treat liquids the same way as gasses.

| Turbo Volume Pump - (Gas) |TVP||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructureTurboVolumePump.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/TVP.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 1310794736
| Prefab Name | StructureTurboVolumePump
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA   |
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Turbo Volume Pump - Gas)](#kit-turbo-volume-pump---gas) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 200W              | 800W
| Heat Generation                   | 40W               | 160W

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | None       | | Width      | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#Mode)                          | bool   | 0          | 1          | ✔    | ✔    | Sets pumping direction. 1 is reverse
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 100        | ✔    | ✔    | Sets pump speed in liters
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100        | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | -1         | 800        | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 1310794736 | 1310794736 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Mode | Name     | Description |
| ---- | -------- |-------------|
| 0    | Right    | 
| 1    | Left     | 

|Connections              |          |
|-------------------------|----------|
| Data                    | 0
| Power                   | 1
| Pipe Output             | 2
| Pipe Input              | 3

------------------------------------------------------------------------------------------------------------------------

# Liquid Pumps

------------------------------------------------------------------------------------------------------------------------

## Kit (Liquid Volume Pump)
| Kit (Liquid Volume Pump) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/ItemLiquidPipeVolumePump.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔
| Nameable    | ❌
| Prefab Hash | -2106280569
| Prefab Name | ItemLiquidPipeVolumePump
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 | ||
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  |  | 
| Energy          | 500| 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 5g | 5g |
| [Gold `Au`](../wiki/Reagents#Gold-au-)     | 2g | 2g
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 3g | 3g

------------------------------------------------------------------------------------------------------------------------

### Structure (Liquid Volume Pump)

* []()<details><summary>Liters / Tick = Min(Volume Pump Setting, Input Liters)</summary>   
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Liquid%20Pump%20Speed.PNG)
* Gasses treat liquid volume pumps like a [one way valve](../wiki/Valves#structure-one-way-Valve-gas).

| Liquid Volume Pump |LVP||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructureLiquidVolumePump_BuildState0.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/LVP.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -454028979
| Prefab Name | StructureLiquidVolumePump
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA   |
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Liquid Volume Pump)](#kit-liquid-volume-pump) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 0W                | 200W
| Heat Generation                   | 0W                | 40W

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
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 10         | ✔    | ✔    | Sets pump speed in liters
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 10         | 10         | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | -1         | 200        | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -454028979 | -454028979 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Connections              |          |
|-------------------------|----------|
| Pipe Liquid Output      | 0
| Pipe Liquid Input       | 1
| Power And Data          | 2

------------------------------------------------------------------------------------------------------------------------

## Kit (Turbo Volume Pump - Liquid)

> Creates a [Turbo Volume Pump - (Liquid)](#structure-turbo-volume-pump---liquid).

| Kit (Turbo Volume Pump - Liquid) | | |
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/ItemKitLiquidTurboVolumePump.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔
| Nameable    | ❌
| Prefab Hash | -1805020897
| Prefab Name | ItemKitLiquidTurboVolumePump
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10 | ||
| [Class](../wiki/Item-Classes)                        | None |0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default[*](https://github.com/Niilo007/Stationeers-Research/issues/37)|0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃| <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|

| Made In | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                       |    | 
| Energy                                     | 500| 
| [Gold `Au`](../wiki/Reagents#Gold-au-)     | 4g |
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 4g | 
| [Steel](../wiki/Reagents#Steel)            | 5g | 
| [Electrum](../wiki/Reagents#Electrum)      | 5g | 

------------------------------------------------------------------------------------------------------------------------

### Structure (Turbo Volume Pump - (Liquid))

> Shifts 10 times more liquid than a basic [Liquid Volume Pump](#Structure-Liquid-Volume-Pump), with a mode that can be set to flow in either direction.

* [](.)<details><summary>Liters / Tick = Min(Volume Pump Setting, Input Liters)</summary>   
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Liquid%20Pump%20Speed.PNG)
* Gasses treat liquid volume pumps like a [one way valve](../wiki/Valves#structure-one-way-Valve-gas).

| Turbo Volume Pump - (Liquid) |LTVP||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructureLiquidTurboVolumePump.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/LTVP.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -1051805505
| Prefab Name | StructureLiquidTurboVolumePump
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA   |
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Turbo Volume Pump - Liquid)](#kit-turbo-volume-pump---liquid) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 200W              | 800W
| Heat Generation                   | 40W               | 160W

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 2[*](https://github.com/Niilo007/Stationeers-Research/issues/48)
| Required Support | None       | | Width      | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#Mode)                          | bool   | 0          | 1          | ✔    | ✔    | Sets pumping direction. 1 is reverse
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 100        | ✔    | ✔    | Sets pump speed in liters
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100        | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | -1         | 800        | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -1051805505| -1051805505| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Mode | Name     | Description |
| ---- | -------- |-------------|
| 0    | Right    | 
| 1    | Left     | 

|Connections              |          |
|-------------------------|----------|
| Data                    | 0
| Power                   | 1
| Pipe Liquid Input       | 2
| Pipe Liquid Output      | 3

------------------------------------------------------------------------------------------------------------------------
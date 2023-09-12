* [Home](../wiki)
* [Pipes](../wiki/Pipes)
* Pumps
  * Gas
    * [Kit (Volume Pump)](../wiki/Pumps#kit-volume-pump)
      * [Structure (Volume Pump)](../wiki/Pumps#structure-volume-pump)
    * [Kit (Turbo Volume Pump - Gas)](../wiki/Pumps#kit-turbo-volume-pump---gas)
      * [Structure (Turbo Volume Pump - (Gas))](../wiki/Pumps#structure-turbo-volume-pump---gas)
  * Liquid
    * [Kit (Liquid Volume Pump)](../wiki/Pumps#kit-liquid-volume-pump)
      * [Structure (Liquid Volume Pump)](../wiki/Pumps#structure-liquid-volume-pump)
    * [Kit (Turbo Volume Pump - Liquid)](../wiki/Pumps#kit-turbo-volume-pump---liquid)
      * [Structure (Turbo Volume Pump - (Liquid))](../wiki/Pumps#structure-turbo-volume-pump---liquid)

------------------------------------------------------------------------------------------------------------------------

# Kit (Volume Pump)
| Kit (Volume Pump) | ||
| --- | --- |--- |
| ![](https://stationeers-wiki.com/images/6/6b/ItemPipeVolumePump.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | || 
|Prefab Hash| -1766301997
|Prefab Name| ItemPipeVolumePump
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 
[Class](../wiki/Item-Classes) | None |0
[SortingClass](../wiki/Item-Classes#sorting-classes) | Kits|1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | NA | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T1%20128.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T2%20128.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  |  | 
| Energy|  | 
| Iron | 5g | 5g |
| Gold | 2g | 2g
| Copper | 3g | 3g

------------------------------------------------------------------------------------------------------------------------

## Structure (Volume Pump)

* <details><summary>Moles / Tick = Min(Volume Pump Setting / Input Network Volume * Input Moles, Input Moles)</summary>   
 
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Pump%20Moles%20Tick.PNG)

|Volume Pump |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Volume%20Pump%20Structure.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -321403609
|Prefab Name| StructureVolumePump
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA   |
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Volume Pump)](#kit-volume-pump) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 0W                | 200W
| Heat Generation                   | 0W                | 40W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| None || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| Lock                   | bool   | 0          | 1          | ✔    | ✔    |
| Setting                | float  | 0          | 10         | ✔    | ✔    | Sets pump speed in liters
| Maximum                | int    | 10         | 10         | ✔    | ❌   | 
| Ratio                  | float  | 0          | 1          | ✔    | ❌   |
| On                     | bool   | 0          | 1          | ✔    | ✔    | 
| RequiredPower          | int    | -1         | 200        | ✔    | ❌   |
| PrefabHash             | int    | -321403609 | -321403609 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Connections              |          |
|-------------------------|----------|
| Pipe Output             | 0
| Pipe Input              | 1
| Power And Data          | 2

------------------------------------------------------------------------------------------------------------------------

# Kit (Turbo Volume Pump - Gas)
| Kit (Turbo Volume Pump - Gas) | | |
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Turbo%20Gas%20Pump%20Kit.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | || 
|Prefab Hash| -1248429712
|Prefab Name| ItemKitTurboVolumePump
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10 | ||
[Class](../wiki/Item-Classes) | None |0
[SortingClass](../wiki/Item-Classes#sorting-classes) | Default[*](https://github.com/Niilo007/Stationeers-Research/issues/37)|0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃| <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|

| Made In | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T2%20128.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  |  | 
| Energy|  | 
| Gold | 4g | 4g
| Copper | 4g | 4g
| Steel | 5g | 5g
| Electrum| 5g | 5g

------------------------------------------------------------------------------------------------------------------------

## Structure (Turbo Volume Pump - (Gas))

* <details><summary>Moles / Tick = Min(Volume Pump Setting / Input Network Volume * Input Moles, Input Moles)</summary>   
 
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Pump%20Moles%20Tick.PNG)

|Turbo Volume Pump - (Gas) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Turbo%20Gas%20Pump%20Structure.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| 1310794736
|Prefab Name| StructureTurboVolumePump
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA   |
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Turbo Volume Pump - Gas)](#kit-turbo-volume-pump---gas) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 200W              | 800W
| Heat Generation                   | 40W               | 160W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| None || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Mode                   | bool   | 0          | 1          | ✔    | ✔    | Sets pumping direction. 1 is reverse
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| Lock                   | bool   | 0          | 1          | ✔    | ✔    |
| Setting                | float  | 0          | 100        | ✔    | ✔    | Sets pump speed in liters
| Maximum                | int    | 100        | 100        | ✔    | ❌   | 
| Ratio                  | float  | 0          | 1          | ✔    | ❌   |
| On                     | bool   | 0          | 1          | ✔    | ✔    | 
| RequiredPower          | int    | -1         | 800        | ✔    | ❌   |
| PrefabHash             | int    | 1310794736 | 1310794736 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Mode |          | 
| ---- | -------- |
| 0    | Right    | 
| 1    | Left     | 

|Connections              |          |
|-------------------------|----------|
| Data          | 0
| Power         | 1
| Pipe Output             | 2
| Pipe Input              | 3

------------------------------------------------------------------------------------------------------------------------

# Kit (Liquid Volume Pump)
| Kit (Liquid Volume Pump) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Kit%20liquid%20volume%20pump.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | || 
|Prefab Hash| -2106280569
|Prefab Name| ItemLiquidPipeVolumePump
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 | ||
[Class](../wiki/Item-Classes) | None |0
[SortingClass](../wiki/Item-Classes#sorting-classes) | Kits|1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | NA | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T1%20128.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T2%20128.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  |  | 
| Energy|  | 
| Iron | 5g | 5g |
| Gold | 2g | 2g
| Copper | 3g | 3g

------------------------------------------------------------------------------------------------------------------------

## Structure (Liquid Volume Pump)

* <details><summary>Liters / Tick = Min(Volume Pump Setting, Input Liters)</summary>   

  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Liquid%20Pump%20Speed.PNG)

|Liquid  Volume Pump |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Liquid%20volume%20pump.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -454028979
|Prefab Name| StructureLiquidVolumePump
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA   |
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Liquid Volume Pump)](#kit-liquid-volume-pump) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 0W                | 200W
| Heat Generation                   | 0W                | 40W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| None || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| Lock                   | bool   | 0          | 1          | ✔    | ✔    |
| Setting                | float  | 0          | 10         | ✔    | ✔    | Sets pump speed in liters
| Maximum                | int    | 10         | 10         | ✔    | ❌   | 
| Ratio                  | float  | 0          | 1          | ✔    | ❌   |
| On                     | bool   | 0          | 1          | ✔    | ✔    | 
| RequiredPower          | int    | -1         | 200        | ✔    | ❌   |
| PrefabHash             | int    | -454028979 | -454028979 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Connections              |          |
|-------------------------|----------|
| Pipe Liquid Output             | 0
| Pipe Liquid Input              | 1
| Power And Data          | 2

------------------------------------------------------------------------------------------------------------------------

# Kit (Turbo Volume Pump - Liquid)
| Kit (Turbo Volume Pump - Liquid) | | |
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Kit%20Turbo%20Liquid%20Pump.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | || 
|Prefab Hash| -1805020897
|Prefab Name| ItemKitLiquidTurboVolumePump
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10 | ||
[Class](../wiki/Item-Classes) | None |0
[SortingClass](../wiki/Item-Classes#sorting-classes) | Default[*](https://github.com/Niilo007/Stationeers-Research/issues/37)|0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃| <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|

| Made In | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T2%20128.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  |  | 
| Energy|  | 
| Gold | 4g | 4g
| Copper | 4g | 4g
| Steel | 5g | 5g
| Electrum| 5g | 5g

------------------------------------------------------------------------------------------------------------------------

## Structure (Turbo Volume Pump - (Liquid))

* <details><summary>Liters / Tick = Min(Volume Pump Setting, Input Liters)</summary>   

  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Liquid%20Pump%20Speed.PNG)

|Turbo Volume Pump - (Liquid) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Liquid%20Turbo%20Pump.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -1051805505
|Prefab Name| StructureLiquidTurboVolumePump
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA   |
| [Autoignition](../wiki/Autoignition) Temperature | NA   |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Turbo Volume Pump - Liquid)](#kit-turbo-volume-pump---liquid) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 200W              | 800W
| Heat Generation                   | 40W               | 160W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 2[*](https://github.com/Niilo007/Stationeers-Research/issues/48)
|Required Support| None || Width | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Mode                   | bool   | 0          | 1          | ✔    | ✔    | Sets pumping direction. 1 is reverse
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| Lock                   | bool   | 0          | 1          | ✔    | ✔    |
| Setting                | float  | 0          | 100        | ✔    | ✔    | Sets pump speed in liters
| Maximum                | int    | 100        | 100        | ✔    | ❌   | 
| Ratio                  | float  | 0          | 1          | ✔    | ❌   |
| On                     | bool   | 0          | 1          | ✔    | ✔    | 
| RequiredPower          | int    | -1         | 800        | ✔    | ❌   |
| PrefabHash             | int    | -1051805505| -1051805505| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Mode |          | 
| ---- | -------- |
| 0    | Right    | 
| 1    | Left     | 

|Connections              |          |
|-------------------------|----------|
| Data          | 0
| Power         | 1
| Pipe Liquid Input              | 2
| Pipe Liquid Output             | 3

------------------------------------------------------------------------------------------------------------------------
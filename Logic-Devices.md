* [Home](../wiki)
* [Logic Types](../wiki/Logic-Types)
* [Item Classes](../wiki/Item-Classes)
* [Programmable Chips](../wiki/Programmable-Chips)
* [Sensors](../wiki/Sensors)
* Logic Devices
  * [Kit (Logic I/O)](../wiki/Logic-Devices#kit-logic-io)
    * [Structure (Logic Reader)](../wiki/Logic-Devices#structure-logic-reader)
    * [Structure (Logic Writer)](../wiki/Logic-Devices#structure-logic-writer)
    * [Structure (Batch Writer)](../wiki/Logic-Devices#structure-batch-writer)
    * [Structure (Logic Mirror)](../wiki/Logic-Devices#structure-logic-mirror)
    * [Structure (Slot Reader)](../wiki/Logic-Devices#structure-slot-reader)
    * [Structure (Batch Reader)](../wiki/Logic-Devices#structure-batch-reader)
    * [Structure (Reagent Reader)](../wiki/Logic-Devices#structure-reagent-reader)
    * [Structure (Batch Slot Reader)](../wiki/Logic-Devices#structure-batch-slot-reader)
    * [Structure (Logic Writer Switch)](../wiki/Logic-Devices#structure-logic-writer-switch)
  * [Kit (Logic Memory)](../wiki/Logic-Devices#kit-logic-memory)
    * [Structure (Logic Memory)](../wiki/Logic-Devices#structure-logic-memory)
    * [Structure (Logic Hash Generator)](../wiki/Logic-Devices#structure-logic-hash-generator)
  * [Kit (Logic Processor)](../wiki/Logic-Devices#kit-logic-processor)
    * [Structure (Logic Math)](../wiki/Logic-Devices#structure-logic-math)
    * [Structure (Logic Compare)](../wiki/Logic-Devices#structure-logic-compare)
    * [Structure (Logic Select)](../wiki/Logic-Devices#structure-logic-select)
    * [Structure (Logic Min/Max)](../wiki/Logic-Devices#structure-logic-minmax)
    * [Structure (Math Unary)](../wiki/Logic-Devices#structure-math-unary)
    * [Structure (Logic Gate)](../wiki/Logic-Devices#structure-logic-gate)

--------------------------------------------------------------------------------------------------------------------------------------------

# Kit (Logic I/O)

| Kit (Logic I/O) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/ItemKitLogicInputOutput.gif)| | 
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 1997293610
| Prefab Name | ItemKitLogicInputOutput
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300 ℃ -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | |
| Energy| 1000 | 
| [Gold `Au`](../wiki/Reagents#gold-au-) | 1g | 1g |
| [Copper `Cu`](../wiki/Reagents#Copper-Cu-) | 1g | 1g |

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Logic Reader)

| Logic Reader|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicReader.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | -345383640
| Prefab Name | StructureLogicReader
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic I/O)](#kit-logic-io) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   | 2W                | 2W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                           | float  |            |            | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)               | float  | -1         | 10         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | -345383640 | -345383640 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data Input              | 0
| Data Output             | 1
| Power                   | 2

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Logic Writer)

| Logic Writer|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicWriter.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | -1326019434
| Prefab Name | StructureLogicWriter
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic I/O)](#kit-logic-io) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   | 2W                | 2W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)               | float  | -1         | 10         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | -1326019434| -1326019434| ✔    | ❌   |
| [ForceWrite](../wiki/Logic-Types#ForceWrite)                     |        |            |            | ❌   | ✔    | 
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data Input              | 0
| Data Output             | 1
| Power                   | 2

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Batch Writer)

| Batch Writer|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicBatchWriter.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 1415443359
| Prefab Name | StructureLogicBatchWriter
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic I/O)](#kit-logic-io) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   | 2W                | 2W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)               | float  | -1         | 10         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | 1415443359 | 1415443359 | ✔    | ❌   |
| [ForceWrite](../wiki/Logic-Types#ForceWrite)                     |        |            |            | ❌   | ✔    | 
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data Input              | 0
| Data Output             | 1
| Power                   | 2

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Logic Mirror)

| Logic Mirror|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicMirror.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 2096189278
| Prefab Name | StructureLogicMirror
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic I/O)](#kit-logic-io) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   | 2W                | 2W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data Input              | 0
| Data Output             | 1
| Power                   | 2

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Slot Reader)

| Slot Reader|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicSlotReader.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | -767867194
| Prefab Name | StructureLogicSlotReader
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic I/O)](#kit-logic-io) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   | 2W                | 2W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                           | float  |            |            | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)               | float  | -1         | 10         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | -767867194 | -767867194 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data Input              | 0
| Data Output             | 1
| Power                   | 2

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Batch Reader)

| Batch Reader|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicBatchReader.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔
| Nameable    | ✔ 
| Prefab Hash | 264413729
| Prefab Name | StructureLogicBatchReader
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic I/O)](#kit-logic-io) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   | 2W                | 2W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                           | float  |            |            | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)               | float  | -1         | 10         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | 264413729  | 264413729  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data Input              | 0
| Data Output             | 1
| Power                   | 2

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Reagent Reader)

| Reagent Reader|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicReagentReader.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | -124308857
| Prefab Name | StructureLogicReagentReader
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic I/O)](#kit-logic-io) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   | 2W                | 2W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                           | float  |            |            | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)               | float  | -1         | 10         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | -124308857 | -124308857 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data Input              | 0
| Data Output             | 1
| Power                   | 2

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Batch Slot Reader)

| Batch Slot Reader|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicBatchSlotReader.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 436888930
| Prefab Name | StructureLogicBatchSlotReader
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic I/O)](#kit-logic-io) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   | 2W                | 2W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                           | float  |            |            | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)               | float  | -1         | 10         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | 436888930  | 436888930  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data Input              | 0
| Data Output             | 1
| Power                   | 2

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Logic Writer Switch)

| Logic Writer Switch|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicWriterSwitch.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | -1321250424
| Prefab Name | StructureLogicWriterSwitch
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic I/O)](#kit-logic-io) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   | 2W                | 2W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#Activate)                         | bool   | 0          | 1          | ✔    | ✔    |
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)               | float  | -1         | 10         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | -1321250424| -1321250424| ✔    | ❌   |
| [ForceWrite](../wiki/Logic-Types#ForceWrite)                     |        |            |            | ❌   | ✔    | 
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data Input              | 0
| Data Output             | 1
| Power                   | 2

--------------------------------------------------------------------------------------------------------------------------------------------

# Kit (Logic Memory)

| Kit (Logic Memory) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/ItemKitLogicMemory.gif)| | 
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -2098214189
| Prefab Name | ItemKitLogicMemory
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300 ℃ -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | |
| Energy| 1000 | 
| [Gold `Au`](../wiki/Reagents#gold-au-) | 1g | 1g |
| [Copper `Cu`](../wiki/Reagents#Copper-Cu-) | 1g | 1g |

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Logic Memory)

* The side with the "+" symbol is the "Data, 0" connection and the side with the "-" symbol is the "Data, 1" connection.

| Logic Memory|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicMemory.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | -851746783
| Prefab Name | StructureLogicMemory
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic Memory)](#kit-logic-memory) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Setting](../wiki/Logic-Types#Setting)                           | float  |            |            | ✔    | ✔    | Stored value.
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | -851746783 | -851746783 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data                    | 0
| Data                    | 1

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Logic Hash Generator)

| Logic Hash Generator|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicHashGen.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 2077593121
| Prefab Name | StructureLogicHashGen
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic Memory)](#kit-logic-memory) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Setting](../wiki/Logic-Types#Setting)                           | int    |            |            | ✔    | ❌   | Selected hash.
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | 2077593121 | 2077593121 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data                    | 0
| Data                    | 1

--------------------------------------------------------------------------------------------------------------------------------------------

# Kit (Logic Processor)

| Kit (Logic Processor) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/ItemKitLogicProcessor.gif)| | 
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅12.11.2023✅-->
| Nameable    | ❌ <!--✅12.11.2023✅-->
| Prefab Hash | 220644373
| Prefab Name | ItemKitLogicProcessor
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0 <!--✅12.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅12.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300 ℃ -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |      |
| Energy                                     | 1000 | 
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 2g   | 2g |
| [Copper `Cu`](../wiki/Reagents#Copper-Cu-) | 2g   | 2g |

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Logic Math)

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Logic Compare)

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Logic Select)

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Logic Min/Max)

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Math Unary)

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Logic Gate)

--------------------------------------------------------------------------------------------------------------------------------------------
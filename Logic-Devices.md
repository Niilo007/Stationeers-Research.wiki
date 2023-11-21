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
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicReader.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Logic/Reader.png "Symbols")](../tree/main/Research/Symbols)||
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
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicWriter.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Logic/Writer.png "Symbols")](../tree/main/Research/Symbols)||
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
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicBatchWriter.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Logic/Writer.png "Symbols")](../tree/main/Research/Symbols)||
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
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicMirror.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Logic/Mirror.png "Symbols")](../tree/main/Research/Symbols)||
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
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicSlotReader.png)|||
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
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicBatchReader.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Logic/BatchReader.png "Symbols")](../tree/main/Research/Symbols)||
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
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicReagentReader.png)|||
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
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicMemory.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Logic/Memory.png "Symbols")](../tree/main/Research/Symbols)||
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

* Allows user to select an item, and the device will output the hash of that item.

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

* The operation can be changed on the fly by other logic, by writing to `Mode`.

| Logic Math|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicMath.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Logic/Processor.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 1657691323
| Prefab Name | StructureLogicMath
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic Processor)](#kit-logic-Processor) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   | 2W                | 2W

| Placement        |            | | Dimensions |      |
|------------------|------------|-|------------|------|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min        | Max        | Read | Write | Device Specific Behaviours    |
|------------------------------------------------------------------|--------|------------|------------|------|-------|-------------------------------|  
| [Power](../wiki/Logic-Types#Power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                                 | int    | 0          | 7          | ✔    | ✔    | Operation selection.
| [Error](../wiki/Logic-Types#Error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                           | float  |            |            | ✔    | ❌   | Result.
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)               | float  | -1         | 10         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | 1657691323 | 1657691323 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- | --------------------------------------------------- |
| 0    | Add      | DI1 + DI2 = DO
| 1    | Subtract | DI1 - DI2 = DO
| 2    | Multiply | DI1 * DI2 = DO
| 3    | Divide   | DI1 / DI2 = DO
| 4    | Mod      | 
| 5    | Atan2    | 
| 6    | Pow      | DI1<sup>DI2</sup> = DO
| 7    | Log      | 

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data Input              | 0        | Labelled "1" on device.
| Data Input              | 1        | Labelled "2" on device.
| Data Output             | 2        | Labelled "Out" on device.      
| Power                   | 3

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Logic Compare)

| Logic Compare |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicCompare.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Logic/Processor.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | -1489728908
| Prefab Name | StructureLogicCompare
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic Processor)](#kit-logic-Processor) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   | 2W                | 2W

| Placement        |            | | Dimensions |      |
|------------------|------------|-|------------|------|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min        | Max        | Read | Write | Device Specific Behaviours    |
|------------------------------------------------------------------|--------|------------|------------|------|-------|-------------------------------|  
| [Power](../wiki/Logic-Types#Power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                                 | int    | 0          | 3          | ✔    | ✔    | Operation selection.
| [Error](../wiki/Logic-Types#Error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                           | bool   | 0          | 1          | ✔    | ❌   | Result, boolean.
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)               | float  | -1         | 10         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | -1489728908| -1489728908| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
|------|-----------|----------------------------------------------------|
| 0    | Equals    | True If(Input1 = Input2)
| 1    | Greater   | True If(Input1 > Input2)
| 2    | Less      | True If(Input1 < Input2)
| 3    | NotEquals | True If(Input1 != Input2)

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data Input              | 0        | Labelled "1" on device.
| Data Input              | 1        | Labelled "2" on device.
| Data Output             | 2        | Labelled "Out" on device.
| Power                   | 3        |

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Logic Select)

* [](.)<details><summary>Truth table:</summary>  
   * The state of select decides which input to output.
     | Input 0 | Select  | Input 1 | Output |
     |---------|---------|---------|--------|
     | 0       | 0       | 0       | 0      |
     | 100     | 0       | 0       | 100    |
     | 0       | 1       | 0       | 0      |
     | 0       | 0       | 300     | 0      |
     | 100     | 1       | 0       | 0      |
     | 100     | 0       | 300     | 100    |
     | 0       | 1       | 300     | 300    |
     | 100     | 1       | 300     | 300    |
  </details>

| Logic Select|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicSelect.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Logic/Select.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 1822736084
| Prefab Name | StructureLogicSelect
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic Processor)](#kit-logic-Processor) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   | 2W                | 2W

| Placement        |            | | Dimensions |      |
|------------------|------------|-|------------|------|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min        | Max        | Read | Write | Device Specific Behaviours    |
|------------------------------------------------------------------|--------|------------|------------|------|-------|-------------------------------|  
| [Power](../wiki/Logic-Types#Power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                                 | int    | 0          |            | ✔    | ✔    | ???
| [Error](../wiki/Logic-Types#Error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                           | float  |            |            | ✔    | ❌   | Result.
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)               | float  | -1         | 10         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | 1822736084 | 1822736084 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- | --------------------------------------------------- |
|      |          | 

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data Input              | 0        | Labelled "0" on device.
| Data Input              | 1        | 
| Data Output             | 2        |       
| Power                   | 3        | Labelled "Select", Doubles as a data input for that pin.

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Logic Min/Max)

* [](.)<details><summary>Truth tables:</summary>  
   * Outputs the smaller or larger of the two, based on `Mode`.
   * [](.)<details><summary>Greater:</summary>  
     | Input 1 | Input 2 | Output |
     |---------|---------|--------|
     | 0       | 0       | 0      |
     | 100     | 200     | 200    |
     | -400    | 200     | 200    |
     | 600     | 400     | 600    |
   * [](.)<details><summary>Less:</summary>  
     | Input 1 | Input 2 | Output |
     |---------|---------|--------|
     | 0       | 0       | 0      |
     | 100     | 200     | 100    |
     | -400    | 200     | -400   |
     | 600     | 400     | 400    |
  </details>

| Logic Min/Max |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicMinMax.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Logic/Processor.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 929022276
| Prefab Name | StructureLogicMinMax
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic Processor)](#kit-logic-Processor) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   | 2W                | 2W

| Placement        |            | | Dimensions |      |
|------------------|------------|-|------------|------|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min        | Max        | Read | Write | Device Specific Behaviours    |
|------------------------------------------------------------------|--------|------------|------------|------|-------|-------------------------------|  
| [Power](../wiki/Logic-Types#Power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                                 | int    | 0          | 2          | ✔    | ✔    | Selection of Min / Max.
| [Error](../wiki/Logic-Types#Error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                           | float  |            |            | ✔    | ❌   | Result.
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)               | float  | -1         | 10         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | 929022276  | 929022276  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- | --------------------------------------------------- |
| 0    | Greater  | The device starts in this mode.
| 1    | Greater  | Output the larger value.
| 2    | Less     | Output the smaller value.

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data Input              | 0        | Labelled "1" on device.
| Data Input              | 1        | Labelled "2" on device.
| Data Output             | 2        |
| Power                   | 3        |

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Math Unary)

* The operation can be changed on the fly by other logic, by writing to `Mode`.
* [](.)<details><summary>Modes:</summary>  
  * [](.)<details><summary>Rand</summary>  
    * [](.)Gives a new random value every tick.
      | Input | Output  | Details |
      |-------|---------|---------|
      | 0     | 0       |
      | 1     | 0 - 1   | Random value between 0 and 1.
      | -1    | -1 - 0  | Random value between -1 and 0.
      | 100   | 0 - 100 | Random value between 0 and 100.
  * [](.)<details><summary>Not</summary>  
    * [](.)Logical Not operator.
      | Input | Output  | Details              |
      |-------|---------|----------------------|
      | 0     | 1       |
      | 1     | 0       | 
      | 100   | 0       | Anything above 0 is treated as 1.
      | -1    | 1       | Negative numbers are treated as 0.
      | -0.1  | 1       | Negative numbers are treated as 0.
      | 0.1   | 0       | Anything above 0 is treated as 1.
  * [](.)<details><summary>Log</summary>  
    * [](.)Natural Logarithm.
      | Input | Output   | Details              |
      |-------|----------|----------------------|
      | 0     | -∞       |
      | 1     | 0        |
      | 2     | ~0.69315 |
      | 20    | ~2.99573 |
  * [](.)<details><summary>Floor</summary>  
    * [](.)Round down.
      | Input | Output   | Details              |
      |-------|----------|----------------------|
      | 0     | 0        |
      | 1     | 1        |
      | 2     | 2        |
      | -1    | -1       |
      | -2    | -2       |
      | 0.1   | 0        |
      | 0.8   | 0        |
      | 1.1   | 1        |    
      | -0.9  | -1       |    
      | -2.3  | -3       |    
  * [](.)<details><summary>Ceil</summary>  
    * [](.)Round up.
      | Input | Output   | Details              |
      |-------|----------|----------------------|
      | 0     | 0        |
      | 1     | 1        |
      | 2     | 2        |
      | -1    | -1       |
      | -2    | -2       |
      | 0.1   | 1        |
      | 0.8   | 1        |
      | 1.1   | 2        |    
      | -0.9  | 0        |    
      | -2.3  | -2       |    
  * [](.)<details><summary>Round</summary>  
    * [](.)Midpoint rounding.
      | Input | Output   | Details              |
      |-------|----------|----------------------|
      | 0     | 0        |
      | 1     | 1        |
      | 2     | 2        |
      | -1    | -1       |
      | -2    | -2       |
      | 0.1   | 0        |
      | 0.8   | 1        |
      | 1.1   | 1        |    
      | -0.9  | -1       |    
      | -2.3  | -2       |    
  * [](.)<details><summary>Exp</summary>  
    * [](.)Exponential.
      | Input | Output    | Details              |
      |-------|-----------|----------------------|
      | 0     | 1         | e<sup>0
      | 1     | ~2.718282 | e<sup>1
      | 2     | ~7.389056 | e<sup>2
      | 3     | ~20.08554 | e<sup>3
  * [](.)<details><summary>Sin</summary>  
    * [](.)Sine.
      | Input | Output     | Details              |
      |-------|------------|----------------------|
      | 0     | 0          | sin(0), Input is in [degrees]().
      | 1     | ~0.0174524 | sin(1), Input is in [degrees]().
      | 2     | ~0.0348995 | sin(2), Input is in [degrees]().
      | 90    | 1          | sin(90), Input is in [degrees]().
      | 180   | ~0         | sin(180), Input is in [degrees]().
      | 360   | ~0         | sin(360), Input is in [degrees]().
  * [](.)<details><summary>Cos</summary>  
    * [](.)Cosine.
      | Input | Output    | Details              |
      |-------|-----------|----------------------|
      | 0     | 1         | cos(0), Input is in [degrees]().
      | 1     | ~0.999848 | cos(1), Input is in [degrees]().
      | 2     | ~0.999391 | cos(2), Input is in [degrees]().
      | 90    | ~0        | cos(90), Input is in [degrees]().
      | 180   | -1        | cos(180), Input is in [degrees]().
      | 360   | 1         | cos(360), Input is in [degrees]().
  * [](.)<details><summary>Tan</summary>  
    * [](.)Tangent.
      | Input | Output    | Details              |
      |-------|-----------|----------------------|
      | 0     | 0         | tan(0), Input is in [degrees]().
      | 1     | ~0.017455 | tan(1), Input is in [degrees]().
      | 2     | ~0.034921 | tan(2), Input is in [degrees]().
      | 89.9  | ~572.9572 | tan(89.9), Input is in [degrees]().
      | 90    | 163312... | Gives incorrect value, tan(90) is undefined.
      | 180   | ~0        | tan(180), Input is in [degrees]().
      | 360   | ~0        | tan(360), Input is in [degrees]().
  * [](.)<details><summary>Atan</summary>  
    * [](.)Inverse Tangent.
      | Input | Output    | Details              |
      |-------|-----------|----------------------|
      | 0     | 0         | atan(0), Output is in [degrees]().
      | 1     | 45        | atan(1), Output is in [degrees]().
      | 2     | ~63.4349  | atan(2), Output is in [degrees]().
      | -1    | -45       | atan(-1), Output is in [degrees]().
  * [](.)<details><summary>Asin</summary>  
    * [](.)Inverse Sine.
      | Input | Output    | Details              |
      |-------|-----------|----------------------|
      | 0     | 0         | asin(0), Output is in [degrees]().
      | 1     | 90        | asin(1), Output is in [degrees]().
      | 2     | [NaN]()   | asin(2)
      | -1    | -90       | asin(-1), Output is in [degrees]().
  * [](.)<details><summary>Acos</summary>  
    * [](.)Inverse Cosine.
      | Input | Output    | Details              |
      |-------|-----------|----------------------|
      | 0     | 90        | acos(0), Output is in [degrees]().
      | 1     | 0         | acos(1), Output is in [degrees]().
      | 2     | [NaN]()   | acos(2)
      | -1    | 180       | acos(-1), Output is in [degrees]().
  * [](.)<details><summary>Abs</summary>  
    * [](.)Absolute value.
      | Input  | Output    | Details              |
      |--------|-----------|----------------------|
      | 0      | 0         | \| 0      \|
      | 1      | 1         | \| 1      \|
      | 2      | 2         | \| 2      \|
      | -1     | 1         | \| -1     \|
      | -100.1 | 100.1     | \| -100.1 \|
  * [](.)<details><summary>Sqrt</summary>  
    * [](.)Square root.
      | Input  | Output    | Details              |
      |--------|-----------|----------------------|
      | 0      | 0         | √0
      | 1      | 1         | √1
      | 2      | ~1.414214 | √2
      | -1     | [NaN]()   | √-1
      | -2     | [NaN]()   | √-2
  </details>

| Math Unary|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicMathUnary.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Logic/Reader.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | -1160020195
| Prefab Name | StructureLogicMathUnary
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic Processor)](#kit-logic-Processor) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   | 2W                | 2W

| Placement        |            | | Dimensions |      |
|------------------|------------|-|------------|------|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min        | Max        | Read | Write | Device Specific Behaviours    |
|------------------------------------------------------------------|--------|------------|------------|------|-------|-------------------------------|  
| [Power](../wiki/Logic-Types#Power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                                 | int    | 0          | 14         | ✔    | ✔    | Operation selection.
| [Error](../wiki/Logic-Types#Error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                           | float  |            |            | ✔    | ❌   | Result.
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)               | float  | -1         | 10         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | -1160020195| -1160020195| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- | --------------------------------------------------- |
| 0    | Ceil     | Round up.
| 1    | Floor    | Round down.
| 2    | Abs      | Absolute value.
| 3    | Log      | Natural logarithm.
| 4    | Exp      | Exponent, (e).
| 5    | Round    | Midpoint rounding.
| 6    | Rand     | Random number between x and 0.
| 7    | Sqrt     | Square root.
| 8    | Sin      | Sine, Degrees.
| 9    | Cos      | Cosine, Degrees.
| 10   | Tan      | Tangent, Degrees.
| 11   | Asin     | Inverse sine, Degrees.
| 12   | Acos     | Inverse cosine, Degrees.
| 13   | Atan     | Inverse tangent, Degrees.
| 14   | Not      | Logical not.

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data Input              | 0        | Labelled "In" on device.
| Data Output             | 1        | Labelled "Out" on device.      
| Power                   | 2

--------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Logic Gate)

> A [logic]() device that performs a logical operation on one or more binary inputs that produces a single binary output. An input greater than zero is considered true for operations.

* Values greater than 0 are treated as 1.
* Values less or equal to 0 are treated as 0.
* Does not do bitwise operations.

| Logic Gate |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureLogicGate.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Logic/Processor.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 1942143074
| Prefab Name | StructureLogicGate
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Logic Processor)](#kit-logic-Processor) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   | 2W                | 2W

| Placement        |            | | Dimensions |      |
|------------------|------------|-|------------|------|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min        | Max        | Read | Write | Device Specific Behaviours    |
|------------------------------------------------------------------|--------|------------|------------|------|-------|-------------------------------|  
| [Power](../wiki/Logic-Types#Power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                                 | int    | 0          | 5          | ✔    | ✔    | Operation selection.
| [Error](../wiki/Logic-Types#Error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                           | bool   | 0          | 1          | ✔    | ❌   | Result, boolean.
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)               | float  | -1         | 10         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | 1942143074 | 1942143074 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
|------|-----------|----------------------------------------------------|
| 0    | AND       | 
| 1    | OR        | 
| 2    | XOR       | 
| 3    | NAND      | 
| 4    | NOR       | 
| 5    | XNOR      | 

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data Input              | 0        | Labelled "1" on device.
| Data Input              | 1        | Labelled "2" on device.
| Data Output             | 2        | 
| Power                   | 3        |

--------------------------------------------------------------------------------------------------------------------------------------------
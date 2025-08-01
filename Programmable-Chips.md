* [Home](../wiki)
* [Logic Devices](../wiki/Logic-Devices)
* [Logic Types](../wiki/Logic-Types)
* [Item Classes](../wiki/Item-Classes)
* [Stationeers MIPS](../wiki/Stationeers-MIPS)
* [Programmable Chips](../wiki/Programmable-Chips#Programmable-Chips)
  * [Integrated Circuit (IC10)](../wiki/Programmable-Chips#integrated-circuit-ic10)
* [Housings](../wiki/Programmable-Chips#Housings)
  * [Kit (IC Housing)](../wiki/Programmable-Chips#kit-ic-housing)
    * [Structure (IC Housing)](../wiki/Programmable-Chips#structure-ic-housing)
    * [Structure (IC Housing (Compact))](../wiki/Programmable-Chips#structure-ic-housing-compact)

---------------------------------------------------------------------------------------------------------------------------------------

# Programmable Chips

---------------------------------------------------------------------------------------------------------------------------------------

## Integrated Circuit (IC10)

* Has to be programmed with a [laptop](../wiki/Computers#laptop) or [computer](../wiki/Computers#structure-computer) using a [IC Editor Motherboard](../wiki/Computers#ic-editor-motherboard)

| Integrated Circuit (IC10) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/ItemIntegratedCircuit10.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Programmable%20Chip%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ |
| Prefab Hash| -744098481
| Prefab Name| ItemIntegratedCircuit10
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  [Programmable Chip](../wiki/Programmable-Chips) | 26
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default| 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300  -->
|________ **Integrated Circuit** ________| ____________| ____________
| Language | [Stationeers MIPS](../wiki/Stationeers-MIPS)
| Max Lines| 128
<!-- | Internal Memory | 4096 KB | Read/Write --> <!-- Need to see where this should be on the info card -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | |
| Energy| 2000 | 
| [Gold `Au`](../wiki/Reagents#gold-au-) | 10g | 10g |
| [Steel](../wiki/Reagents#steel) | 4g | 4g |
| [Electrum](../wiki/Reagents#electrum)| 5g | 5g |
| [Solder](../wiki/Reagents#solder) | 2g | 2g |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write | Device Specific Behaviours|
| --- | --- | --- | --- | --- | --- | ---|
| [LineNumber](../wiki/Logic-Types#LineNumber)                         | int  | 0    | 127 | ✔   |      |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)                       | int  |      |     | ✔   | ❌   | 

--------------------------------------------------------------------------------------------------------------------------------------------

# Housings

--------------------------------------------------------------------------------------------------------------------------------------------

## Kit (IC Housing)

| Kit (IC Housing) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/ItemKitLogicCircuit.gif)| | 
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ |
| Prefab Hash| 1512322581
| Prefab Name| ItemKitLogicCircuit
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 |
| [Class](../wiki/Item-Classes#item-classes) |  None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300 ℃ -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | |
| Energy| 2000 | 
| [Copper `Cu`](../wiki/Reagents#Copper-Cu-) | 10g | 10g |
| [Steel](../wiki/Reagents#Steel) | 4g | 4g |
| [Solder](../wiki/Reagents#Solder) | 2g | 2g |

--------------------------------------------------------------------------------------------------------------------------------------------

### Structure (IC Housing)

| IC Housing|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureCircuitHousing.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
| Prefab Hash| -128473777
| Prefab Name| StructureCircuitHousing
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (IC Housing)](#kit-IC-Housing) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   |                   |

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#Mode)                                 | int    | 0          | 1          | ✔    | ✔    | 0 = Number, 1 = String
| [Error](../wiki/Logic-Types#Error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                           | float  |            |            | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)               | float  | -1         | 10         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | -128473777 | -128473777 | ✔    | ❌   |
| [LineNumber](../wiki/Logic-Types#LineNumber)                     | int    | 0          | 127        | ✔    | ✔    |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |
| [NameHash](../wiki/Logic-Types#NameHash)                         | int    |            |            | ✔    | ❌   |

|Slot|Name | [Class](../wiki/Item-Classes)| Icon |
| --- | --- | --- | --- |
| 0  |Programmable Chip|[Programmable Chip](../wiki/Programmable-Chips#programmable-chips)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Programmable%20Chip%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min| Max| Read | Write |Slots| Device Specific Behaviours|
| -------------------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | --- | ---|
| [Occupied](../wiki/Logic-Types#occupied)                                   | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#occupanthash)                           | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#quantity)                                   |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#damage)                                       | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)    | int    | 0          | 34         | ✔    | ❌   | 0
| [MaxQuantity](../wiki/Logic-Types#maxquantity)                             |        | 0          |            | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)                             | int    |            |            | ✔    | ❌   | 0
| [LineNumber](../wiki/Logic-Types#LineNumber-1)                             | int    | 0          | 127        | ✔    |       | 0
| [SortingClass](../wiki/Logic-Types#SortingClass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int|0|7| ✔    | ❌   | 0
| [ReferenceId](../wiki/Logic-Types#ReferenceId)                             | int    |            |            | ✔    | ❌   | 0

| Connections             | Port   | Type                               | Description                      |
|-------------------------|--------|------------------------------------|----------------------------------|
| Data Input              | 0      | ⚡ [Cable](../wiki/Cables#cables)
| Power                   | 1      | ⚡ [Cable](../wiki/Cables#cables)

--------------------------------------------------------------------------------------------------------------------------------------------

### Structure (IC Housing (Compact))

| IC Housing (Compact)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureCircuitHousing.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
| Prefab Hash| 2037291645 <!--✅1.8.2025-->
| Prefab Name| StructureCircuitHousingCompact <!--✅1.8.2025-->
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature | 100℃  | <!--✅1.8.2025-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!--✅1.8.2025-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (IC Housing)](#kit-IC-Housing) | 1 <!--✅1.8.2025-->
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   |                   |

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#Mode)                                 | int    | 0          | 1          | ✔    | ✔    | 0 = Number, 1 = String
| [Error](../wiki/Logic-Types#Error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                           | float  |            |            | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)               | float  | -1         | 10         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | 2037291645 | 2037291645 | ✔    | ❌   |
| [LineNumber](../wiki/Logic-Types#LineNumber)                     | int    | 0          | 127        | ✔    | ✔    |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |
| [NameHash](../wiki/Logic-Types#NameHash)                         | int    |            |            | ✔    | ❌   |

|Slot|Name | [Class](../wiki/Item-Classes)| Icon |
| --- | --- | --- | --- |
| 0  |Programmable Chip|[Programmable Chip](../wiki/Programmable-Chips#programmable-chips)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Programmable%20Chip%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min| Max| Read | Write |Slots| Device Specific Behaviours|
| -------------------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | --- | ---|
| [Occupied](../wiki/Logic-Types#occupied)                                   | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#occupanthash)                           | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#quantity)                                   |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#damage)                                       | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)    | int    | 0          | 34         | ✔    | ❌   | 0
| [MaxQuantity](../wiki/Logic-Types#maxquantity)                             |        | 0          |            | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)                             | int    |            |            | ✔    | ❌   | 0
| [LineNumber](../wiki/Logic-Types#LineNumber-1)                             | int    | 0          | 127        | ✔    |       | 0
| [SortingClass](../wiki/Logic-Types#SortingClass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int|0|7| ✔    | ❌   | 0
| [ReferenceId](../wiki/Logic-Types#ReferenceId)                             | int    |            |            | ✔    | ❌   | 0

| Connections             | Port   | Type                               | Description                      |
|-------------------------|--------|------------------------------------|----------------------------------|
| Power And Data          | 0      | ⚡ [Cable](../wiki/Cables#cables)

--------------------------------------------------------------------------------------------------------------------------------------------
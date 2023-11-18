* [Home](../wiki)
* [Kit (Power Controller)](../wiki/APC#kit-power-controller)
* [Station Batteries](../wiki/Station-Batteries#Station-batteries)
* [Transformers](../wiki/Transformers#Transformers)
  * [Kit (Transformer)](../wiki/Transformers#kit-transformer)
    * [Structure (Transformer (Small))](../wiki/Transformers#structure-transformer-small)
    * [Structure (Transformer Reversed (Small))](../wiki/Transformers#structure-transformer-reversed-small)
    * [Structure (Transformer (Medium))](../wiki/Transformers#structure-transformer-medium)
    * [Structure (Transformer Reversed (Medium))](../wiki/Transformers#structure-transformer-reversed-medium)
  * [Kit (Transformer (Large))](../wiki/Transformers#kit-transformer-large)
    * [Structure (Transformer (Large))](../wiki/Transformers#structure-transformer-large)

---------------------------------------------------------------------------------------------------------------------------------------------

# Transformers

Transformers are used to limit power to protect [cables](../wiki/Cables#cables).

---------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Transformer)

| Kit (Transformer) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/ItemKitTransformerSmall.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅16.11.2023✅-->
| Nameable    | ❌ <!--✅16.11.2023✅-->
| Prefab Hash | 665194284
| Prefab Name | ItemKitTransformerSmall
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes)                        | None | 0 <!--✅16.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅16.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |     | 
| Energy                                     | 500 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 10g | 10g 
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 1g  | 1g  
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 3g  | 3g 

---------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Transformer (Small))

> Transformers control the maximum power that will flow down a cable subnetwork, to prevent overloading [electrical]() systems. Output on small transformers can be set from 0 to 5000W.
>
> Note that transformers operate as data isolators, preventing data flowing into any network beyond it.

| Transformer (Small) |TrS||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructureTransformerSmall.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Electrical/TrS.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅16.11.2023✅-->
| Nameable    | ✔  <!--✅16.11.2023✅-->
| Prefab Hash | -890946730
| Prefab Name | StructureTransformerSmall
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Transformer)](#kit-Transformer) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅16.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 
| Heat Generation                   |                   | 

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Any             | | Height     | 1
| Required Support | Wall            | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min | Max        | Read | Write | Device Specific Behaviours           |
| --------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 5000       | ✔    | ✔    | Output wattage.
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 5000       | 5000       | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | 0          |            | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | -890946730 | -890946730 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description    |
|-------------------------|----------|----------------|
| PowerAndData Input      | 0        | Right side.
| Power Output            | 1        | Left side.

---------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Transformer Reversed (Small))

> Transformers control the maximum power that will flow down a cable subnetwork, to prevent overloading [electrical]() systems. Output on small transformers can be set from 0 to 5000W.
>
> Note that transformers operate as data isolators, preventing data flowing into any network beyond it.

| Transformer Reversed (Small) |TrS||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructureTransformerSmallReversed.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Electrical/TrS.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅16.11.2023✅-->
| Nameable    | ✔  <!--✅16.11.2023✅-->
| Prefab Hash | 1054059374
| Prefab Name | StructureTransformerSmallReversed
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Transformer)](#kit-Transformer) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅16.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 
| Heat Generation                   |                   | 

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Any             | | Height     | 1
| Required Support | Wall            | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min | Max        | Read | Write | Device Specific Behaviours           |
| --------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 5000       | ✔    | ✔    | Output wattage.
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 5000       | 5000       | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | 0          |            | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | 1054059374 | 1054059374 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description    |
|-------------------------|----------|----------------|
| Power Output            | 0        | Right side.
| PowerAndData Input      | 1        | Left side.

---------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Transformer (Medium))

> Transformers control the maximum power that will flow down a sub-network of cables, to prevent overloading [electrical]() systems. 
>
> Medium transformers are used in larger setups where more than 5000W is required, with output that can be set to a maximum of 25000W.
>
> Note that transformers also operate as data isolators, preventing data flowing into any network beyond it.

| Transformer (Medium) |TrM||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructureTransformerMedium.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Electrical/TrM.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅16.11.2023✅-->
| Nameable    | ✔  <!--✅16.11.2023✅-->
| Prefab Hash | -1065725831
| Prefab Name | StructureTransformerMedium
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Transformer)](#kit-Transformer) | 3
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅16.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 
| Heat Generation                   |                   | 

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Any             | | Height     | 2
| Required Support | Wall            | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min | Max        | Read | Write | Device Specific Behaviours           |
| --------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 25,000     | ✔    | ✔    | Output wattage.
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 25,000     | 25,000     | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | 0          |            | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | -1065725831| -1065725831| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description    |
|-------------------------|----------|----------------| 
| Power Input             | 0        | Left side.
| PowerAndData Output     | 1        | Right side.

---------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Transformer Reversed (Medium))

> Transformers control the maximum power that will flow down a sub-network of cables, to prevent overloading [electrical]() systems. 
>
> Medium transformers are used in larger setups where more than 5000W is required, with output that can be set to a maximum of 25000W.
>
> Note that transformers also operate as data isolators, preventing data flowing into any network beyond it.

| Transformer Reversed (Medium) |TrM||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructureTransformerMediumReversed.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Electrical/TrM.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅16.11.2023✅-->
| Nameable    | ✔  <!--✅16.11.2023✅-->
| Prefab Hash | 833912764
| Prefab Name | StructureTransformerMediumReversed
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Transformer)](#kit-Transformer) | 3
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅16.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 
| Heat Generation                   |                   | 

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Any             | | Height     | 2
| Required Support | Wall            | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min | Max        | Read | Write | Device Specific Behaviours           |
| --------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 25,000     | ✔    | ✔    | Output wattage.
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 25,000     | 25,000     | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | 0          |            | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | 833912764  | 833912764  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description    |
|-------------------------|----------|----------------| 
| Power Output            | 0        | Left side.
| PowerAndData Input      | 1        | Right side.

---------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Transformer (Large))

<!--No desc 6.11.2023-->

| Kit Transformer (Large) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/ItemKitTransformer.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ❌
| Prefab Hash | -453039435
| Prefab Name | ItemKitTransformer
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                  |     | 
| Energy                                | 500 | 
| [Steel](../wiki/Reagents#steel)       | 10g | 10g |
| [Electrum](../wiki/Reagents#electrum) | 5g  | 5g  |

---------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Transformer (Large))

> The large [Norsec](../wiki/Factions#norsec) transformer is a critical component of extended [electrical]() networks, controlling the maximum power that will flow down a cable. To prevent overloading, output can be set from 0 to 50,000W. 
> 
> Note that transformers operate as data isolators, preventing data flowing into any network beyond it.

| Transformer (Large) |Tr||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructureTransformer.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Electrical/Tr.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -1423212473
| Prefab Name | StructureTransformer
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Transformer (Large))](#kit-Transformer-Large) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 0W                | 0W
| Heat Generation                   | 0W                | 2500W

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Small Grid      | | Length     | 2
| Rotation         | Horizontal Only | | Height     | 3
| Required Support | None            | | Width      | 2

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min | Max        | Read | Write | Device Specific Behaviours|
| --------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                    | float  | 0          | 50,000     | ✔    | ✔    | Output wattage.
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 50,000     | 50,000     | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | 0          |            | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | -1423212473| -1423212473| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description    |
|-------------------------|----------|----------------|
| Data                    | 0
| Power Input             | 1
| Power Output            | 2

---------------------------------------------------------------------------------------------------------------------------------------------

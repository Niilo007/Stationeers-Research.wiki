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

---------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Transformer)

---------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Transformer (Small))

> Transformers control the maximum power that will flow down a cable subnetwork, to prevent overloading [electrical]() systems. Output on small transformers can be set from 0 to 5000W.
>
> Note that transformers operate as data isolators, preventing data flowing into any network beyond it.

---------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Transformer Reversed (Small))

> Transformers control the maximum power that will flow down a cable subnetwork, to prevent overloading [electrical]() systems. Output on small transformers can be set from 0 to 5000W.
>
> Note that transformers operate as data isolators, preventing data flowing into any network beyond it.

---------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Transformer (Medium))

> Transformers control the maximum power that will flow down a sub-network of cables, to prevent overloading [electrical]() systems. 
>
> Medium transformers are used in larger setups where more than 5000W is required, with output that can be set to a maximum of 25000W.
>
> Note that transformers also operate as data isolators, preventing data flowing into any network beyond it.

---------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Transformer Reversed (Medium))

> Transformers control the maximum power that will flow down a sub-network of cables, to prevent overloading [electrical]() systems. 
>
> Medium transformers are used in larger setups where more than 5000W is required, with output that can be set to a maximum of 25000W.
>
> Note that transformers also operate as data isolators, preventing data flowing into any network beyond it.

---------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Transformer (Large))

<!--No desc 6.11.2023-->

| Kit (Transformer (Large)) |||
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
| Time |  | 
| Energy| 500 | 
| [Steel](../wiki/Reagents#steel)      | 10g | 10g |
| [Electrum](../wiki/Reagents#electrum) | 5g | 5g |

---------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Transformer (Large))

> The large [Norsec](../wiki/Factions#norsec) transformer is a critical component of extended [electrical]() networks, controlling the maximum power that will flow down a cable. To prevent overloading, output can be set from 0 to 50,000W. 
> 
> Note that transformers operate as data isolators, preventing data flowing into any network beyond it.

| Transformer (Large) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructureTransformer.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -1423212473
| Prefab Name | StructureTransformer
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Transformer (Large))](#kit-Transformer-Large) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 0W                | 0W
| Heat Generation                   | 0W                | 2500W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 2
|Rotation| Horizontal Only|| Height  | 3
|Required Support| None|| Width | 2

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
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

|Connections              |          |
|-------------------------|----------|
| Data                    | 0
| Power Input             | 1
| Power Output            | 2

---------------------------------------------------------------------------------------------------------------------------------------------

* [Home](../wiki)
* Generators
  * [Kit (Stirling Engine)](#kit-stirling-engine)
    * [Structure (Stirling Engine)](#structure-stirling-engine)
  * [Kit (Solid Generator)](#kit-solid-generator)
    * [Structure (Generator (Solid Fuel))](#structure-generator-solid-fuel)
------------------------------------------------------------------------------------------------------------------------------------

# Kit (Stirling Engine)
| Kit (Stirling Engine) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Generators/KitStirling.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | ||
|Prefab Hash| -1821571150
|Prefab Name| ItemKitStirlingEngine
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10 | ||
[Class](../wiki/Item-Classes) | None | 0
[SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T1.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T2.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time |
| Energy| 4000 | 
| Gold | 5g | 5g |
| Copper | 20g | 20g |
| Steel | 30g | 30g |

------------------------------------------------------------------------------------------------------------------------------------

## Structure (Stirling Engine)
* <details><summary>TBA</summary>    

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressHighCrit.png)|
|---|
|**Fails Explosively!**|

|Stirling Engine |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Generators/Stirling.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -260316435
|Prefab Name| StructureStirlingEngine
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | 727℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 927℃  |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Stirling Engine)](#kit-stirling-engine) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|Upgrade Tool | [Welding Torch]()
|Upgrade Cost | [Steel Sheets](../wiki/Materials#steel-sheets) | 2
|.............................................................|......................... | .........................
|Deconstruction Tool| [Wrench]()
|Upgrade Cost | [Electronic Parts](../wiki/Materials#electronic-parts) | 2
|.............................................................|......................... | .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Internal** ____________| ____________| ______________
| Volume | 54 l |
| Max Pressure | 11,000 kPa |
| Convection | 1.27
| Radiation | 1.27

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 2
|Rotation| Horizontal Only|| Height  | 3
|Required Support| Frame || Width | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| Pressure               | float  | 0          |            | ✔    | ❌   |
| Temperature            | float  | 0          |            | ✔    | ❌   |
| Setting                | int    | 0          | 100        | ✔    | ✔    | 
| RatioOxygen            | float  | 0          | 1          | ✔    | ❌   |
| RatioCarbonDioxide     | float  | 0          | 1          | ✔    | ❌   |
| RatioNitrogen          | float  | 0          | 1          | ✔    | ❌   |
| RatioPollutant         | float  | 0          | 1          | ✔    | ❌   |
| RatioVolatiles         | float  | 0          | 1          | ✔    | ❌   |
| RatioWater             | float  | 0          | 1          | ✔    | ❌   |
| Maximum                | int    | 100        | 100        | ✔    | ❌   | 
| Ratio                  | float  | 0          | 1          | ✔    | ❌   |
| Quantity               |        |            |            | ✔    | ❌   | 
| [On](../wiki/Logic-Types#on)                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)|     | -1|         | ✔    | ❌   |
| PowerGeneration        |        |            |            | ✔    | ❌   |
| TotalMoles             | float  | 0          |            | ✔    | ❌   |
| Volume                 | int    |            |            | ✔    | ❌   |
| RatioNitrousOxide      | float  | 0          | 1          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)             | int    | -260316435| -260316435| ✔    | ❌   |
| Combustion             | bool   | 0          | 1          | ✔    | ❌   |
| EnviromentEfficiency   | float  | 0          | 1          | ✔    | ❌   |
| WorkingGasEfficiency   | float  | 0          | 1          | ✔    | ❌   |
| ReferenceId            | int    |            |            | ✔    | ❌   |

|Slot| Name |  [Class](../wiki/Item-Classes)| Icon |
| --- | --- | --- | --- |
| 0  |Gas Canister|[Gas Canister](../wiki/Gas-Canisters)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Gas%20Canister%2070x70.png)

| Logic Slots                   | Type   | Min        | Max        | Read | Write |Slots                        
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- | 

|Connections              |          |
|-------------------------|----------|
| Data                    | 0
| Pipe Input              | 1
| Pipe Output             | 2
| Power                   | 3

------------------------------------------------------------------------------------------------------------------------------------

# Kit (Solid Generator)
| Kit (Solid Generator) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Generators/ItemKitSolidGenerator.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ | ||
|Prefab Hash| 1293995736
|Prefab Name| ItemKitSolidGenerator
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 | ||
[Class](../wiki/Item-Classes) | None | 0
[SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T1.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T2.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time |
| Energy| 1000 | 
| Iron | 50g | 50g |
| Copper | 10g | 10g |

------------------------------------------------------------------------------------------------------------------------------------

## Structure (Generator (Solid Fuel))
* <details><summary>TBA</summary>    

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/Toxins.png)|
|---|
|**Exhausts Toxins!**|

|(Generator (Solid Fuel)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Generators/SolidGenerator.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| 813146305
|Prefab Name| StructureSolidFuelGenerator
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Solid Generator)](#kit-Solid-Generator) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 2
|Rotation| Horizontal Only|| Height  | 3
|Required Support| Frame || Width | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Lock](../wiki/Logic-Types#lock)                   | bool   | 0          | 1          | ✔    | ✔    |
| [On](../wiki/Logic-Types#on)                     | bool   | 0          | 1          | ✔    | ✔    | 
| [ClearMemory](../wiki/Logic-Types#clearmemory)            | bool   | 0          |            | ❌   | ✔    | 
| [ImportCount](../wiki/Logic-Types#importcount)            | int    | 0          |            | ✔    | ❌   | 
| PowerGeneration        |        |            |            | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)             | int    | 813146305| 813146305| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Mode  |       | 
|------|-------|
|0     |Not Generating| 
|1     |Generating| 

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Input|[Ore](../wiki/Elements)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)

| Logic Slots                   | Type   | Min        | Max        | Read | Write |Slots                        
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- | 
| Occupied                      | bool   | 0          | 1          | ✔    | ❌   | 0
| OccupantHash                  | int    |            |            | ✔    | ❌   | 0
| Quantity                      |        | 0          |            | ✔    | ❌   | 0
| Damage                        | float  | 0          | 1          | ✔    | ❌   | 0
| Class [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   |0
| MaxQuantity                   |        | 0          |            | ✔    | ❌   | 0
| PrefabHash                    | int    |            |            | ✔    | ❌   |0
| SortingClass [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7| ✔    | ❌   | 0

|Connections              |          |
|-------------------------|----------|
| Chute Input             | 0
| Data                    | 1
| Power Output            | 2
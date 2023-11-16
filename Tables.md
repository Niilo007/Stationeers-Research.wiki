* [Home](../wiki)
* [Lockers](../wiki/Lockers#Lockers)
* [Appliances](../wiki/Appliances#Appliances)
* [Tables](../wiki/Tables#Tables)
  * [Kit (Tables)](../wiki/Tables#kit-Tables)
    * [Structure (Powered Bench)](../wiki/Tables#structure-Powered-Bench)

------------------------------------------------------------------------------------------------------------------------------------

# Tables

Tables can be used to power [appliances](../wiki/Appliances#Appliances) or just for decoration.

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Tables)
| Kit (Tables) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Furniture/ItemKitTables.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌ 
| Prefab Hash | -1361598922
| Prefab Name | ItemKitTables
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In |  [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe)
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)|
| Time                                       |     | 
| Energy                                     | 500 | 
| [Iron `Fe`](../wiki/Reagents#Iron-fe-)     | 20g | 20g
| [Copper `Cu`](../wiki/Reagents#Copper-Cu-) | 5g  | 5g

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Powered Bench)

> When it's time to sit, nothing supports you like a bench. This bench is powered, so you can use appliances like the [Microwave](../wiki/Appliances#microwave).

| Powered Bench |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Furniture/StructureBench.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | -2042448192
| Prefab Name | StructureBench
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA  |<!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Tables)](#kit-Tables) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   | 2W                | 2W

| Placement       |                 | | Dimensions |   |
|-----------------|-----------------|-|------------|---|
| Snapping        | Small Grid      | | Length     | 1
| Rotation        | Horizontal Only | | Height     | 3
| Required Support| None            | | Width      | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)        |        | -1         | 10         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | -2042448192| -2042448192| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

|Slot| Name | [Class](../wiki/Item-Classes)| Icon |_______|Slot| Name | [Class](../wiki/Item-Classes)| Icon |
|----|------|------------------------------|------|-------|----|------|------------------------------|------|
| 0  |Appliance 1|[Appliance](../wiki/Appliances#appliances)||| 1  |Appliance 2|[Appliance](../wiki/Appliances#appliances)|

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ✔    | ❌   | 0,1
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ✔    | ❌   | 0,1
| [Quantity](../wiki/Logic-Types#quantity)               | int    | 0          | 1          | ✔    | ❌   | 0,1
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ✔    | ❌   | 0,1
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)| int    | 0          | 34         | ✔    | ❌   | 0,1
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         | int    | 0          | 1          | ✔    | ❌   | 0,1
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ✔    | ❌   | 0,1
| [On](../wiki/Logic-Types#On-1)                         | bool   | 0          | 1          | ✔    | ✔     | 0,1
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7            | ✔    | ❌   | 0,1

| Connections             | Port     | Description |
|-------------------------|----------|-------------|
| Data                    | 0
| Power                   | 1

------------------------------------------------------------------------------------------------------------------------------------
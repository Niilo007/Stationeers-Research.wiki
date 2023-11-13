* [Home](../wiki)
* [Tables](../wiki/Tables#Tables)
* [Bulk Storage](../wiki/Bulk-Storage)
* [Lockers](../wiki/Lockers#Lockers)
  * [Kit (Locker)](../wiki/Lockers#kit-Locker)
    * [Structure (Locker)](../wiki/Lockers#structure-Locker)

------------------------------------------------------------------------------------------------------------------------------------

# Lockers

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Locker)

| Kit (Locker) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Furniture/ItemKitLocker.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 882301399
| Prefab Name | ItemKitLocker
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In |  [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe)
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)|
| Time                                       |  
| Energy                                     | 500 | 
| [Iron `Fe`](../wiki/Reagents#Iron-fe-)     | 5g  | 5g

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Locker)

| Locker |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Furniture/StructureStorageLocker.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -793623899
| Prefab Name | StructureStorageLocker
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃ | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Locker)](#kit-Locker) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

| Placement        |                 | | Dimensions |   |
|------------------|-----------------|-|------------|---|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Horizontal Only | | Height     | 4
| Required Support | None            | | Width      | 3

<details><summary>Show Inaccessible Data:</summary>    

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Open](../wiki/Logic-Types#Open)                          | bool   | 0          | 1          | ❌    | ❌   | 
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ❌    | ❌   | 
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | -793623899 | -793623899 | ❌    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ❌    | ❌   |

</details>

| Slot | Name        | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name        | [Class](../wiki/Item-Classes) | Icon |
| ---- | ----------- | ----------------------------- | ---- | ------- | ---- | ----------- | ----------------------------- | ---- |
| 0    | NoneSlot    | None                          |      |         | 1    | NoneSlot    | None
| 2    | NoneSlot    | None                          |      |         | 3    | NoneSlot    | None
| 4    | NoneSlot    | None                          |      |         | 5    | NoneSlot    | None
| 6    | NoneSlot    | None                          |      |         | 7    | NoneSlot    | None
| 8    | NoneSlot    | None                          |      |         | 9    | NoneSlot    | None
| 10   | NoneSlot    | None                          |      |         | 11   | NoneSlot    | None
| 12   | NoneSlot    | None                          |      |         | 13   | NoneSlot    | None
| 14   | NoneSlot    | None                          |      |         | 15   | NoneSlot    | None
| 16   | NoneSlot    | None                          |      |         | 17   | NoneSlot    | None
| 18   | NoneSlot    | None                          |      |         | 19   | NoneSlot    | None
| 20   | NoneSlot    | None                          |      |         | 21   | NoneSlot    | None
| 22   | NoneSlot    | None                          |      |         | 21   | NoneSlot    | None
| 24   | NoneSlot    | None                          |      |         | 23   | NoneSlot    | None
| 26   | NoneSlot    | None                          |      |         | 27   | NoneSlot    | None
| 28   | NoneSlot    | None                          |      |         | 29   | NoneSlot    | None

<details><summary>Show Inaccessible Data:</summary>    

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ❌    | ❌   | 0-29
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ❌    | ❌   | 0-29
| [Quantity](../wiki/Logic-Types#quantity)               | int    | 0          | 1          | ❌    | ❌   | 0-29
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ❌    | ❌   | 0-29
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)| int    | 0          | 34         | ❌   | ❌   | 0-29
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         | int    | 0          | 1          | ❌    | ❌   | 0-29
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ❌    | ❌   | 0-29
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int|0|7| ❌   | ❌   | 0-29

</details>

------------------------------------------------------------------------------------------------------------------------------------
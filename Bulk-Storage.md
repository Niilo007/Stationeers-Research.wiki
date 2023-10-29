* [Home](../wiki)
* [Chutes](../wiki/Chutes#chutes)
* [Bulk Storage](../wiki/Bulk-Storage#Bulk-Storage)
  * [Kit (Hydroponics Tray)](../wiki/Hydroponics#kit-hydroponics-tray)
    * [Structure (Hydroponics Tray)](../wiki/Hydroponics#structure-hydroponics-tray)
    * [Structure (Hydroponics Device)](../wiki/Hydroponics#structure-hydroponics-device)
  * [Kit (Harvie)](../wiki/Hydroponics#kit-harvie)
    * [Structure (Harvie)](../wiki/Hydroponics#structure-harvie)
    * [Structure (Harvie)](../wiki/Hydroponics#structure-harvie-1)
  * [Kit (Grow Light)](../wiki/Hydroponics#kit-Grow-Light)
    * [Structure (Grow Light)](../wiki/Hydroponics#structure-Grow-Light)
  * [Kit (Hydroponics Station)](../wiki/Hydroponics#kit-hydroponics-Station)
    * [Structure (Hydroponics Station)](../wiki/Hydroponics#structure-hydroponics-Station)

------------------------------------------------------------------------------------------------------------------------------------

# Bulk Storage

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Vending Machine)
| Kit (Vending Machine) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Chute/ItemKitVendingMachine.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ | ||
| Prefab Hash | -2038384332
| Prefab Name | ItemKitVendingMachine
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
| Time                                   |
| Energy                                 | 15000 | 
| [Gold `Au`](../wiki/Reagents#gold-au-) | 50g   | 50g |
| [Steel](../wiki/Reagents#steel)        | 20g   | 20g |
| [Electrum](../wiki/Reagents#Electrum)  | 50g   | 50g |
| [Solder](../wiki/Reagents#Solder)      | 10g   | 10g |

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Vending Machine)  

> The [Xigo-designed](../wiki/Factions#xigo) 'Slot Mate' vending machine allows storage of almost any item, while also operating as a distribution point for working with [Traders](). You cannot trade without a vending machine, or its more advanced equivalent, the {THING:StructureRefrigeratedVendingMachine}. Each vending machine can hold up to 100 stacks.

| Vending Machine|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Chute/StructureVendingMachine.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Prefab Hash | -443130773
| Prefab Name | StructureVendingMachine
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Vending Machine)](#kit-Vending-Machine) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Internal** ____________| ____________| ______________
| Volume | 100 l |
| Max Pressure | 6,080 kPa |
| Convection | 0.014
| Radiation | 0.001

| Placement        |                 | | Dimensions |     |
|------------------|-----------------|-|------------|-----|
| Snapping         | Small Grid      | | Length     | 3
| Rotation         | Horizontal Only | | Height     | 4
| Required Support | None            | | Width      | 3

| Slot | Name        | [Class](../wiki/Item-Classes) | Icon | ------- | Slot | Name        | [Class](../wiki/Item-Classes) | Icon |
| ---- | ----------- | ----------------------------- | ---- | ------- | ---- | ----------- | ----------------------------- | ---- |
| 0    | Import      | None                          |      |         | 1    | Export      | None
| 2    | Storage     | None                          |      |         | 3    | Storage     | None
| 4    | Storage     | None                          |      |         | 5    | Storage     | None
| 6    | Storage     | None                          |      |         | 7    | Storage     | None
| 8    | Storage     | None                          |      |         | 9    | Storage     | None
| 10   | Storage     | None                          |      |         | 11   | Storage     | None
| 10   | Storage     | None                          |      |         | 11   | Storage     | None
| 10   | Storage     | None                          |      |         | 11   | Storage     | None

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#Occupied)                                | bool   | 0          | 1          | ✔    | ❌   | 0-11
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                        | int    |            |            | ✔    | ❌   | 0-11
| [Quantity](../wiki/Logic-Types#Quantity)                                |        | 0          |            | ✔    | ❌   | 0-11
| [Damage](../wiki/Logic-Types#Damage)                                    | float  | 0          | 1          | ✔    | ❌   | 0-11
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0-11
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |        | 0          |            | ✔    | ❌   | 0-11

|Connections              |          |
|-------------------------|----------|
| Chute Input             | 0
| Chute Output            | 1
| Data                    | 2
| Power                   | 3

------------------------------------------------------------------------------------------------------------------------------------
* [Home](../wiki)
* [Chutes](../wiki/Chutes#chutes)
* [Lockers](../wiki/Lockers#Lockers)
* [Bulk Storage](../wiki/Bulk-Storage#Bulk-Storage)
  * [Kit (Vending Machine)](../wiki/Bulk-Storage#kit-vending-machine)
    * [Structure (Vending Machine)](../wiki/Bulk-Storage#structure-vending-machine)
  * [Kit (Vending Machine Refrigerated)](../wiki/Bulk-Storage#kit-vending-machine-refrigerated)
    * [Structure (Refrigerated Vending Machine)](../wiki/Bulk-Storage#structure-refrigerated-vending-machine)
  * [Kit (SDB Silo)](../wiki/Bulk-Storage#kit-SDB-Silo)
    * [Structure (SDB Silo)](../wiki/Bulk-Storage#structure-SDB-Silo)

------------------------------------------------------------------------------------------------------------------------------------

# Bulk Storage

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Vending Machine)

<!--No desc. 6.11.2023-->

| Kit (Vending Machine) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Chute/ItemKitVendingMachine.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ❌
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

> The [Xigo-designed](../wiki/Factions#xigo) 'Slot Mate' vending machine allows storage of almost any item, while also operating as a distribution point for working with [Traders](../wiki/Trading#trading). You cannot trade without a vending machine, or its more advanced equivalent, the [Refrigerated Vending Machine](#structure-refrigerated-vending-machine). Each vending machine can hold up to 100 stacks.

| Vending Machine|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Chute/StructureVendingMachine.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -443130773
| Prefab Name | StructureVendingMachine
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Vending Machine)](#kit-Vending-Machine) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 5W                | 5W
| Heat Generation                   | 1W                | 1W

| Placement        |                 | | Dimensions |     |
|------------------|-----------------|-|------------|-----|
| Snapping         | Small Grid      | | Length     | 3
| Rotation         | Horizontal Only | | Height     | 4
| Required Support | None            | | Width      | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min | Max | Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------- | ------ | --- | --- | ---- | ----- | ------------------- |  
| [Power](../wiki/Logic-Types#power)                                  | bool   | 0   | 1   | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#error)                                  | bool   | 0   | 1   | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                            |        | 0   |     | ✔    | ✔    | ???
| [Lock](../wiki/Logic-Types#lock)                                    | bool   | 0   | 1   | ✔    | ✔    |
| [Ratio](../wiki/Logic-Types#Ratio)                                  | float  | 0   | 1   | ✔    | ❌   | Fullness (1 = 100% Full).
| [Quantity](../wiki/Logic-Types#Quantity)                            | int    | 0   | 100 | ✔    | ❌   | Amount of stacks stored.
| [On](../wiki/Logic-Types#on)                                        | bool   | 0   | 1   | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)                  | float  | -1  | 5   | ✔    | ❌   |
| [RequestHash](../wiki/Logic-Types#RequestHash)                      | int    |     |     | ✔    | ✔    |
| [ClearMemory](../wiki/Logic-Types#clearmemory)                      | bool   | 0   |     | ❌   | ✔    |
| [ExportCount](../wiki/Logic-Types#exportcount)                      | int    | 0   |     | ✔    | ❌   |
| [ImportCount](../wiki/Logic-Types#importcount)                      | int    | 0   |     | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                        | int    | -443130773| -443130773| ✔ | ❌ |
| [ReferenceId](../wiki/Logic-Types#referenceid)                      | int    |     |     | ✔    | ❌    |

| Slot | Name        | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name        | [Class](../wiki/Item-Classes) | Icon |
| ---- | ----------- | ----------------------------- | ---- | ------- | ---- | ----------- | ----------------------------- | ---- |
| 0    | Import      | None                          |      |         | 1    | Export      | None
| 2    | Storage     | None                          |      |         | 3    | Storage     | None
| 4    | Storage     | None                          |      |         | 5    | Storage     | None
| 6    | Storage     | None                          |      |         | 7    | Storage     | None
| 8    | Storage     | None                          |      |         | 9    | Storage     | None
| 10   | Storage     | None                          |      |         | 11   | Storage     | None
| 12   | Storage     | None                          |      |         | 13   | Storage     | None
| 14   | Storage     | None                          |      |         | 15   | Storage     | None
| 16   | Storage     | None                          |      |         | 17   | Storage     | None
| 18   | Storage     | None                          |      |         | 19   | Storage     | None
| 20   | Storage     | None                          |      |         | 21   | Storage     | None
| 22   | Storage     | None                          |      |         | 21   | Storage     | None
| 24   | Storage     | None                          |      |         | 23   | Storage     | None
| 26   | Storage     | None                          |      |         | 27   | Storage     | None
| 28   | Storage     | None                          |      |         | 29   | Storage     | None
| 30   | Storage     | None                          |      |         | 31   | Storage     | None
| 32   | Storage     | None                          |      |         | 33   | Storage     | None
| 34   | Storage     | None                          |      |         | 35   | Storage     | None
| 36   | Storage     | None                          |      |         | 37   | Storage     | None
| 38   | Storage     | None                          |      |         | 39   | Storage     | None
| 40   | Storage     | None                          |      |         | 41   | Storage     | None
| 42   | Storage     | None                          |      |         | 43   | Storage     | None
| 44   | Storage     | None                          |      |         | 45   | Storage     | None
| 46   | Storage     | None                          |      |         | 47   | Storage     | None
| 48   | Storage     | None                          |      |         | 49   | Storage     | None
| 50   | Storage     | None                          |      |         | 51   | Storage     | None
| 52   | Storage     | None                          |      |         | 53   | Storage     | None
| 54   | Storage     | None                          |      |         | 55   | Storage     | None
| 56   | Storage     | None                          |      |         | 57   | Storage     | None
| 58   | Storage     | None                          |      |         | 59   | Storage     | None
| 60   | Storage     | None                          |      |         | 61   | Storage     | None
| 62   | Storage     | None                          |      |         | 63   | Storage     | None
| 64   | Storage     | None                          |      |         | 65   | Storage     | None
| 66   | Storage     | None                          |      |         | 67   | Storage     | None
| 68   | Storage     | None                          |      |         | 69   | Storage     | None
| 70   | Storage     | None                          |      |         | 71   | Storage     | None
| 72   | Storage     | None                          |      |         | 73   | Storage     | None
| 74   | Storage     | None                          |      |         | 75   | Storage     | None
| 76   | Storage     | None                          |      |         | 77   | Storage     | None
| 78   | Storage     | None                          |      |         | 79   | Storage     | None
| 80   | Storage     | None                          |      |         | 81   | Storage     | None
| 82   | Storage     | None                          |      |         | 83   | Storage     | None
| 84   | Storage     | None                          |      |         | 85   | Storage     | None
| 86   | Storage     | None                          |      |         | 87   | Storage     | None
| 88   | Storage     | None                          |      |         | 89   | Storage     | None
| 90   | Storage     | None                          |      |         | 91   | Storage     | None
| 92   | Storage     | None                          |      |         | 93   | Storage     | None
| 94   | Storage     | None                          |      |         | 95   | Storage     | None
| 96   | Storage     | None                          |      |         | 97   | Storage     | None
| 98   | Storage     | None                          |      |         | 99   | Storage     | None
| 100  | Storage     | None                          |      |         | 101  | Storage     | None

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#Occupied)                                | bool   | 0          | 1          | ✔    | ❌   | 0-101
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                        | int    |            |            | ✔    | ❌   | 0-101
| [Quantity](../wiki/Logic-Types#Quantity-1)                              |        | 0          |            | ✔    | ❌   | 0-101
| [Damage](../wiki/Logic-Types#Damage)                                    | float  | 0          | 1          | ✔    | ❌   | 0-101
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0-101
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |        | 0          |            | ✔    | ❌   | 0-101
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)                          | int    |            |            | ✔    | ❌   | 0-101
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7            | ✔    | ❌   | 0-101

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Chute Input             | 0
| Chute Output            | 1
| Data                    | 2
| Power                   | 3

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Vending Machine Refrigerated)

<!--No desc. 6.11.2023-->

| Kit (Vending Machine Refrigerated) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Chute/ItemKitVendingMachineRefrigerated.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ❌
| Prefab Hash | -1867508561
| Prefab Name | ItemKitVendingMachineRefrigerated
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                   |
| Energy                                 | 25000 | 
| [Gold `Au`](../wiki/Reagents#gold-au-) | 60g   | 
| [Steel](../wiki/Reagents#steel)        | 40g   | 
| [Electrum](../wiki/Reagents#Electrum)  | 80g   | 
| [Solder](../wiki/Reagents#Solder)      | 30g   | 

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Refrigerated Vending Machine)  

> The refrigerated OmniKool vending machine is an advanced version of the standard [Vending Machine](#structure-vending-machine), which maintains an optimum pressure and constant temperature of -130 degrees C, to prevent food spoilage. It can hold up to 100 stacks.
>
> The OmniKool also has an in-built [Stacker](), allowing players to set the stack sizes of any items ADDED to the device. The unit's default stack size is 50.
>
> NOTE: altering stack sizes DOES NOT update existing stacks within the machine, only those subsequently added. 

| Refrigerated Vending Machine|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Chute/StructureVendingMachine.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -1577831321
| Prefab Name | StructureRefrigeratedVendingMachine
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Refrigerated Vending Machine)](#kit-Refrigerated-Vending-Machine) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Internal** ____________| ____________| ______________
| Volume       | 10 l 
| Max Pressure |     
| Convection   | 0
| Radiation    | 0
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 5W                | 1005W
| Heat Generation                   | 0W                | 

| Placement        |                 | | Dimensions |     |
|------------------|-----------------|-|------------|-----|
| Snapping         | Small Grid      | | Length     | 3
| Rotation         | Horizontal Only | | Height     | 4
| Required Support | None            | | Width      | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min | Max | Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------- | ------ | --- | --- | ---- | ----- | ------------------- |  
| [Power](../wiki/Logic-Types#power)                                  | bool   | 0   | 1   | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#error)                                  | bool   | 0   | 1   | ✔    | ❌   |
| [Pressure](../wiki/Logic-Types#pressure)                            | float  | 0   |     | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                      | float  | 0   |     | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                            |        | 0   |     | ✔    | ✔    | ???
| [Lock](../wiki/Logic-Types#lock)                                    | bool   | 0   | 1   | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                              | float  | 0   |     | ✔    | ❌   | Same value as [Temperature](../wiki/Logic-Types#Temperature)
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                      | float  | 0   | 1   | ✔    | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)        | float  | 0   | 1   | ✔    | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)                  | float  | 0   | 1   | ✔    | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)                | float  | 0   | 1   | ✔    | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)                | float  | 0   | 1   | ✔    | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                        | float  | 0   | 1   | ✔    | ❌   |
| [Ratio](../wiki/Logic-Types#Ratio)                                  | float  | 0   | 1   | ✔    | ❌   | Fullness (1 = 100% Full).
| [Quantity](../wiki/Logic-Types#Quantity)                            | int    | 0   | 100 | ✔    | ❌   | Amount of stacks stored.
| [On](../wiki/Logic-Types#on)                                        | bool   | 0   | 1   | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)                  | float  | 0   | 5   | ✔    | ❌   |
| [RequestHash](../wiki/Logic-Types#RequestHash)                      | int    |     |     | ✔    | ✔    |
| [ClearMemory](../wiki/Logic-Types#clearmemory)                      | bool   | 0   |     | ❌   | ✔    |
| [ExportCount](../wiki/Logic-Types#exportcount)                      | int    | 0   |     | ✔    | ❌   |
| [ImportCount](../wiki/Logic-Types#importcount)                      | int    | 0   |     | ✔    | ❌   |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                        | float  | 0   |     | ✔    | ❌   |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)          | float  | 0   | 1   | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                        | int    | -1577831321| -1577831321| ✔ | ❌ |
| [Combustion](../wiki/Logic-Types#Combustion)                        | bool   | 0   | 1   | ✔    | ❌    |
| [ReferenceId](../wiki/Logic-Types#referenceid)                      | int    |     |     | ✔    | ❌    |

| Slot | Name        | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name        | [Class](../wiki/Item-Classes) | Icon |
| ---- | ----------- | ----------------------------- | ---- | ------- | ---- | ----------- | ----------------------------- | ---- |
| 0    | Import      | None                          |      |         | 1    | Export      | None
| 2    | Storage     | None                          |      |         | 3    | Storage     | None
| 4    | Storage     | None                          |      |         | 5    | Storage     | None
| 6    | Storage     | None                          |      |         | 7    | Storage     | None
| 8    | Storage     | None                          |      |         | 9    | Storage     | None
| 10   | Storage     | None                          |      |         | 11   | Storage     | None
| 12   | Storage     | None                          |      |         | 13   | Storage     | None
| 14   | Storage     | None                          |      |         | 15   | Storage     | None
| 16   | Storage     | None                          |      |         | 17   | Storage     | None
| 18   | Storage     | None                          |      |         | 19   | Storage     | None
| 20   | Storage     | None                          |      |         | 21   | Storage     | None
| 22   | Storage     | None                          |      |         | 21   | Storage     | None
| 24   | Storage     | None                          |      |         | 23   | Storage     | None
| 26   | Storage     | None                          |      |         | 27   | Storage     | None
| 28   | Storage     | None                          |      |         | 29   | Storage     | None
| 30   | Storage     | None                          |      |         | 31   | Storage     | None
| 32   | Storage     | None                          |      |         | 33   | Storage     | None
| 34   | Storage     | None                          |      |         | 35   | Storage     | None
| 36   | Storage     | None                          |      |         | 37   | Storage     | None
| 38   | Storage     | None                          |      |         | 39   | Storage     | None
| 40   | Storage     | None                          |      |         | 41   | Storage     | None
| 42   | Storage     | None                          |      |         | 43   | Storage     | None
| 44   | Storage     | None                          |      |         | 45   | Storage     | None
| 46   | Storage     | None                          |      |         | 47   | Storage     | None
| 48   | Storage     | None                          |      |         | 49   | Storage     | None
| 50   | Storage     | None                          |      |         | 51   | Storage     | None
| 52   | Storage     | None                          |      |         | 53   | Storage     | None
| 54   | Storage     | None                          |      |         | 55   | Storage     | None
| 56   | Storage     | None                          |      |         | 57   | Storage     | None
| 58   | Storage     | None                          |      |         | 59   | Storage     | None
| 60   | Storage     | None                          |      |         | 61   | Storage     | None
| 62   | Storage     | None                          |      |         | 63   | Storage     | None
| 64   | Storage     | None                          |      |         | 65   | Storage     | None
| 66   | Storage     | None                          |      |         | 67   | Storage     | None
| 68   | Storage     | None                          |      |         | 69   | Storage     | None
| 70   | Storage     | None                          |      |         | 71   | Storage     | None
| 72   | Storage     | None                          |      |         | 73   | Storage     | None
| 74   | Storage     | None                          |      |         | 75   | Storage     | None
| 76   | Storage     | None                          |      |         | 77   | Storage     | None
| 78   | Storage     | None                          |      |         | 79   | Storage     | None
| 80   | Storage     | None                          |      |         | 81   | Storage     | None
| 82   | Storage     | None                          |      |         | 83   | Storage     | None
| 84   | Storage     | None                          |      |         | 85   | Storage     | None
| 86   | Storage     | None                          |      |         | 87   | Storage     | None
| 88   | Storage     | None                          |      |         | 89   | Storage     | None
| 90   | Storage     | None                          |      |         | 91   | Storage     | None
| 92   | Storage     | None                          |      |         | 93   | Storage     | None
| 94   | Storage     | None                          |      |         | 95   | Storage     | None
| 96   | Storage     | None                          |      |         | 97   | Storage     | None
| 98   | Storage     | None                          |      |         | 99   | Storage     | None
| 100  | Storage     | None                          |      |         | 101  | Storage     | None

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#Occupied)                                | bool   | 0          | 1          | ✔    | ❌   | 0-101
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                        | int    |            |            | ✔    | ❌   | 0-101
| [Quantity](../wiki/Logic-Types#Quantity-1)                              |        | 0          |            | ✔    | ❌   | 0-101
| [Damage](../wiki/Logic-Types#Damage)                                    | float  | 0          | 1          | ✔    | ❌   | 0-101
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0-101
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |        | 0          |            | ✔    | ❌   | 0-101
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)                          | int    |            |            | ✔    | ❌   | 0-101
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7            | ✔    | ❌   | 0-101

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Chute Input             | 0
| Chute Output            | 1
| Data                    | 2
| Power                   | 3

------------------------------------------------------------------------------------------------------------------------------------

## Kit (SDB Silo)

> This kit creates a [SDB Silo](#Structure-SDB-Silo).

| Kit (SDB Silo) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Chute/KitSDBSilo.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔
| Nameable    | ❌
| Prefab Hash | 1932952652
| Prefab Name | KitSDBSilo
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10
| [Class](../wiki/Item-Classes)                        | None    | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Autolathe](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)
| Time                                       |      | 
| Energy                                     | 6000 | 
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 20g  | 20g
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 10g  | 10g
| [Steel](../wiki/Reagents#Steel)            | 15g  | 15g

------------------------------------------------------------------------------------------------------------------------------------

### Structure (SDB Silo)  

> The majestic silo holds large quantities of almost anything. While it is doing that, it cannot be deconstructed. Note also, that any food you put into a silo is likely to [decay]() extremely rapidly. The silo can hold up to 600 stacks.

| SDB Silo|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Chute/StructureSDBSilo_BuildState3.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 1155865682
| Prefab Name | StructureSDBSilo
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (SDB Silo)](#kit-SDB-Silo) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Steel Sheets](../wiki/Materials#steel-sheets) | 10
|.............................................................|......................... | .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 10
|.............................................................|......................... | .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)
| Upgrade Cost | [Cable Coil](../wiki/Cables#cable-coil) | 5
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 1W                | 1W
| Heat Generation                   |                   | 

| Placement        |                 | | Dimensions |     |
|------------------|-----------------|-|------------|-----|
| Snapping         | Small Grid      | | Length     | 3
| Rotation         | Any             | | Height     | 8
| Required Support | None            | | Width      | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min | Max | Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------- | ------ | --- | --- | ---- | ----- | ------------------- |  
| [Power](../wiki/Logic-Types#power)                                  | bool   | 0   | 1   | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#open)                                    | bool   | 0   | 1   | ✔    | ✔    | Export port.
| [Mode](../wiki/Logic-Types#Mode)                                    | int    | 0   | 1   | ✔    | ✔    | ???
| [Error](../wiki/Logic-Types#error)                                  | bool   | 0   | 1   | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                            |        | 0   |     | ✔    | ✔    | ???
| [Lock](../wiki/Logic-Types#lock)                                    | bool   | 0   | 1   | ✔    | ✔    |
| [Quantity](../wiki/Logic-Types#Quantity)                            | int    | 0   | 600 | ✔    | ❌   | Amount of stacks stored.
| [On](../wiki/Logic-Types#on)                                        | bool   | 0   | 1   | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)                  | float  | -1  | 1   | ✔    | ❌   |
| [ClearMemory](../wiki/Logic-Types#clearmemory)                      | bool   | 0   |     | ❌   | ✔    |
| [ExportCount](../wiki/Logic-Types#exportcount)                      | int    | 0   |     | ✔    | ❌   |
| [ImportCount](../wiki/Logic-Types#importcount)                      | int    | 0   |     | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                        | int    | 1155865682| 1155865682| ✔ | ❌ |
| [ReferenceId](../wiki/Logic-Types#referenceid)                      | int    |     |     | ✔    | ❌    |

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- |----------------|
| 0    | Mode0    | 
| 1    | Mode1    | 

| Slot | Name        | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name        | [Class](../wiki/Item-Classes) | Icon |
| ---- | ----------- | ----------------------------- | ---- | ------- | ---- | ----------- | ----------------------------- | ---- |
| 0    | Import      | None                          |      |         | 1    | Export      | None

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#Occupied)                                | bool   | 0          | 1          | ✔    | ❌   | 0,1
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                        | int    |            |            | ✔    | ❌   | 0,1
| [Quantity](../wiki/Logic-Types#Quantity-1)                              |        | 0          |            | ✔    | ❌   | 0,1
| [Damage](../wiki/Logic-Types#Damage)                                    | float  | 0          | 1          | ✔    | ❌   | 0,1
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0,1
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |        | 0          |            | ✔    | ❌   | 0,1
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)                          | int    |            |            | ✔    | ❌   | 0,1
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int|0|7| ✔ | ❌   | 0,1

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Chute Input             | 0
| Chute Output            | 1
| Data                    | 2
| Power                   | 3

------------------------------------------------------------------------------------------------------------------------------------
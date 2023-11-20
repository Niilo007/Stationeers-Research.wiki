* [Home](../wiki)
* [Transformers](../wiki/Transformers#transformers)
* [Station Batteries](../wiki/Station-Batteries#Station-batteries)
* [Kit (Power Controller)](../wiki/APC#kit-power-controller)
  * [Structure (Area Power Control)](../wiki/APC#structure-area-power-control)
  * [Structure (Area Power Control)](../wiki/APC#structure-area-power-control-1)

---------------------------------------------------------------------------------------------------------------------------------------------

# Kit (Power Controller)

> This kit places a [Area Power Control](#structure-area-power-control) (APC) on any support structure. The APC kit has two options, selecting which direction you would like the APC power to flow.

| Kit (Power Controller) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/ItemAreaPowerControl.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 1757673317
| Prefab Name | ItemAreaPowerControl
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |     | 
| Energy                                     | 100 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 5g  | 5g |
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 2g  | 2g |
| [Solder](../wiki/Reagents#Solder)          | 3g  | 3g |

---------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Area Power Control)

> An Area Power Control (APC) has three main functions: 
> Its primary purpose is to regulate power flow, ensuring uninterrupted performance from devices and machinery, especially those with a fluctuating draw. 
>
> APCs also create sub-networks, as no devices on the far side of an APC are visible on the main network.
>
> Lastly, an APC charges batteries, which can provide backup power to the sub-network in the case of an outage. Note that an APC requires a battery to stabilize power draw. It also has two variants, each allowing power to flow in one direction only.

* To access the [battery](../wiki/Batteries#batteries) slot and power switch, the cover plate must be opened with a [crowbar](../wiki/Tools#crowbars).
* The [battery](../wiki/Batteries#batteries) in the slot of the APC has a max charging rate of 1000W.
  * For this reason, its a good idea to use [Station Batteries](../wiki/Station-Batteries#station-batteries) to capture the output of [Generators](../wiki/Generators) instead.
* Unlike a [Transformer](../wiki/Transformers#transformers) The APC does not limit power flow.

| Area Power Control |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructureAreaPowerControl_BuildState0.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 1999523701
| Prefab Name | StructureAreaPowerControl
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Power Controller)](#kit-power-controller) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 1010W
| Heat Generation                   |                   | 

| Placement        |            | | Dimensions |      |
|------------------|------------|-|------------|------|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#Open)                          | bool   | 0          | 1          | ✔    | ✔    | Cover plate state.
| [Mode](../wiki/Logic-Types#Mode)                          | int    | 0          | 1          | ✔    | ❌   | Charging state.
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Charge](../wiki/Logic-Types#Charge)                      |        | 0          |            | ✔    | ❌   | 
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 0          |            | ✔    | ❌   | Gives maximum value of charge.
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   | Gives charge ratio.
| [PowerPotential](../wiki/Logic-Types#PowerPotential)      | float  | 0          |            | ✔    | ❌   |
| [PowerActual](../wiki/Logic-Types#PowerActual)            | float  | 0          |            | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | 0          |            | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 1999523701 | 1999523701 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | ----------- | --------------------------------------------------- |
| 0    | Idle        | Off or On with no load. \| Red steady.
| 1    | Discharged  | On without a battery or battery empty. \| Red steady.
| 2    | Discharging | On and Output > Input. \| Blue/red blinking.
| 3    | Charging    | On or Off and Input > Output \| Blue/green blinking.
| 4    | Charged     | On or Off with full battery. \| Green steady.

|Slot| Name | [Class](../wiki/Item-Classes)| Icon |_______|Slot| Name | [Class](../wiki/Item-Classes)| Icon |
|----|------|------------------------------|------|-------|----|------|------------------------------|------|
| 0  |Battery|[Battery](https://github.com/Niilo007/Stationeers-Research/wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)|| 1  |Data Disk|[Data Disk](../wiki/Tools#data-disk)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots|Device Specific Behaviours|
| ----------------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------ | ---|
| [Occupied](../wiki/Logic-Types#Occupied)                                | bool   | 0          | 1          | ✔    | ❌   | 0,1
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                        | int    |            |            | ✔    | ❌   | 0,1
| [Quantity](../wiki/Logic-Types#Quantity-1)                              |        | 0          |            | ✔    | ❌   | 0,1
| [Damage](../wiki/Logic-Types#Damage)                                    | float  | 0          | 1          | ✔    | ❌   | 0,1
| [Charge](../wiki/Logic-Types#Charge-1)                                  |        | 0          |            | ✔    | ❌   | 0
| [ChargeRatio](../wiki/Logic-Types#ChargeRatio)                          | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0,1
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |        | 0          |            | ✔    | ❌   | 0,1
| [PrefabHash](../wiki/Logic-Types#PrefabHash-1)                          | int    |            |            | ✔    | ❌   | 0,1
| [SortingClass](../wiki/Logic-Types#SortingClass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int|0|7| ✔ | ❌   | 0,1

| Connections             | Port     | Description        |
|-------------------------|----------|--------------------|
| PowerAndData Input      | 0
| Power Output            | 1

---------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Area Power Control)

> An Area Power Control (APC) has three main functions: 
> Its primary purpose is to regulate power flow, ensuring uninterrupted performance from devices and machinery, especially those with a fluctuating draw. 
>
> APCs also create sub-networks, as no devices on the far side of an APC are visible on the main network.
>
> Lastly, an APC charges batteries, which can provide backup power to the sub-network in the case of an outage. Note that an APC requires a battery to stabilize power draw. It also has two variants, each allowing power to flow in one direction only.

* To access the [battery](../wiki/Batteries#batteries) slot and power switch, the cover plate must be opened with a [crowbar](../wiki/Tools#crowbars).
* The [battery](../wiki/Batteries#batteries) in the slot of the APC has a max charging rate of 1000W.
  * For this reason, its a good idea to use [Station Batteries](../wiki/Station-Batteries#station-batteries) to capture the output of [Generators](../wiki/Generators) instead.
* Unlike a [Transformer](../wiki/Transformers#transformers) The APC does not limit power flow.

| Area Power Control |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructureAreaPowerControlReversed_BuildState0.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -1032513487
| Prefab Name | StructureAreaPowerControlReversed
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Power Controller)](#kit-power-controller) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 1010W
| Heat Generation                   |                   | 

| Placement        |            | | Dimensions |      |
|------------------|------------|-|------------|------|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#Open)                          | bool   | 0          | 1          | ✔    | ✔    | Cover plate state.
| [Mode](../wiki/Logic-Types#Mode)                          | int    | 0          | 1          | ✔    | ❌   | Charging state.
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Charge](../wiki/Logic-Types#Charge)                      |        | 0          |            | ✔    | ❌   | 
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 0          |            | ✔    | ❌   | Gives maximum value of charge.
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   | Gives charge ratio.
| [PowerPotential](../wiki/Logic-Types#PowerPotential)      | float  | 0          |            | ✔    | ❌   |
| [PowerActual](../wiki/Logic-Types#PowerActual)            | float  | 0          |            | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | 0          |            | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -1032513487| -1032513487| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode) |Name| Description                      |
| ---- | ----------- | --------------------------------------------------- |
| 0    | Idle        | Off or On with no load. \| Red steady.
| 1    | Discharged  | On without a battery or battery empty. \| Red steady.
| 2    | Discharging | On and Output > Input. \| Blue/red blinking.
| 3    | Charging    | On or Off and Input > Output \| Blue/green blinking.
| 4    | Charged     | On or Off with full battery. \| Green steady.

|Slot| Name | [Class](../wiki/Item-Classes)| Icon |_______|Slot| Name | [Class](../wiki/Item-Classes)| Icon |
|----|------|------------------------------|------|-------|----|------|------------------------------|------|
| 0  |Battery|[Battery](https://github.com/Niilo007/Stationeers-Research/wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)|| 1  |Data Disk|[Data Disk](../wiki/Tools#data-disk)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)   | Type    | Min    | Max        | Read | Write |Slots|Device Specific Behaviours|
| ----------------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------ | ---|
| [Occupied](../wiki/Logic-Types#Occupied)                                | bool   | 0          | 1          | ✔    | ❌   | 0,1
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                        | int    |            |            | ✔    | ❌   | 0,1
| [Quantity](../wiki/Logic-Types#Quantity-1)                              |        | 0          |            | ✔    | ❌   | 0,1
| [Damage](../wiki/Logic-Types#Damage)                                    | float  | 0          | 1          | ✔    | ❌   | 0,1
| [Charge](../wiki/Logic-Types#Charge-1)                                  |        | 0          |            | ✔    | ❌   | 0
| [ChargeRatio](../wiki/Logic-Types#ChargeRatio)                          | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0,1
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |        | 0          |            | ✔    | ❌   | 0,1
| [PrefabHash](../wiki/Logic-Types#PrefabHash-1)                          | int    |            |            | ✔    | ❌   | 0,1
| [SortingClass](../wiki/Logic-Types#SortingClass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int|0|7| ✔ | ❌   | 0,1

| Connections             | Port     | Description        |
|-------------------------|----------|--------------------|
| PowerAndData Input      | 0
| Power Output            | 1

---------------------------------------------------------------------------------------------------------------------------------------------
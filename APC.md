# Kit (Power Controller)
| Kit (Power Controller) ||
| --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Kit%20APC.png)| |
|____________ **General** ____________| _________________
| Stack Size | 5 | ||
| Paintable | ✔ | ||
[Class](https://github.com/Niilo007/Stationeers-Research/wiki/Item-Classes) | None | None | |
|Prefab Hash| 1757673317
|Prefab Name| ItemAreaPowerControl
|____________ **Durability** ____________| _________________
| Shatter Temperature |  | ||
| Flashpoint Temperature | 100℃ |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature | 300℃ |

| Made In | Electronics Printer| Electronics Printer T2|
| --- | --- | --- |
||![](https://stationeers-wiki.com/images/5/5a/StructureElectronicsPrinter_BuildState4.png)|![](https://stationeers-wiki.com/images/4/47/StructureElectronicsPrinter_BuildState5.png)
| Time |  | 
| Energy| | 
| Iron | 5g | 5g |
| Copper | 2g | 2g |
| Solder | 3g | 3g |

---

## Structure (Area Power Control)
|Area Power Control |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/APC1.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| 1999523701
|Prefab Name| StructureAreaPowerControl
|____________ **Durability** ____________| ______________| ______________
| Shatter Temperature                    |               |         
| Flashpoint Temperature | 100℃  |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Power Controller)](#kit-power-controller) | 1
|Deconstruction Tool| [Drill]()
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 1010W
| Heat Generation                   |                   | 

| Device Logic Variables | Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Open                   | bool   | 0          | 1          | ✔    | ✔    | Cover Plate State
| Mode                   | int    | 0          | 1          | ✔    | ❌   | Charging State
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| Lock                   | bool   | 0          | 1          | ✔    | ✔    |
| Charge                 | float  | 0          |            | ✔    | ❌   | 
| Maximum                | int    | 0          |            | ✔    | ❌   | Gives Maximum Value Of Charge
| Ratio                  | float  | 0          | 1          | ✔    | ❌   | Gives Charge Ratio
| PowerPotential         | int    | 0          |            | ✔    | ❌   |
| PowerActual            | int    | 0          |            | ✔    | ❌   |
| On                     | bool   | 0          | 1          | ✔    | ✔    | 
| RequiredPower          | int    | 0          |            | ✔    | ❌   |
| PrefabHash             | int    | 1999523701 | 1999523701 | ✔    | ❌   |

| Mode |             | 
| ---- | ----------- |
| 0    | Idle        | 
| 1    | Discharged  | 
| 2    | Discharging | 
| 3    | Charging    | 
| 4    | Charged     | 

|Slot|Name|   [Class](https://github.com/Niilo007/Stationeers-Research/wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Battery|[Battery](https://github.com/Niilo007/Stationeers-Research/wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Type%20Battery%2070x70.png)
| 1  |Data Disk|Data Disk| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Type%20Data%20Disk%2070x70.png)

---

## Structure (Area Power Control)
|Area Power Control |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/APC2.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -1032513487
|Prefab Name| StructureAreaPowerControlReversed
|____________ **Durability** ____________| ______________| ______________
| Shatter Temperature                    |               |         
| Flashpoint Temperature | 100℃  |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Power Controller)](#kit-power-controller) | 1
|Deconstruction Tool| [Drill]()
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 1010W
| Heat Generation                   |                   | 

| Device Logic Variables | Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Open                   | bool   | 0          | 1          | ✔    | ✔    | Cover Plate State
| Mode                   | int    | 0          | 1          | ✔    | ❌   | Charging State
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| Lock                   | bool   | 0          | 1          | ✔    | ✔    |
| Charge                 | float  | 0          |            | ✔    | ❌   | 
| Maximum                | int    | 0          |            | ✔    | ❌   | Gives Maximum Value Of Charge
| Ratio                  | float  | 0          | 1          | ✔    | ❌   | Gives Charge Ratio
| PowerPotential         | int    | 0          |            | ✔    | ❌   |
| PowerActual            | int    | 0          |            | ✔    | ❌   |
| On                     | bool   | 0          | 1          | ✔    | ✔    | 
| RequiredPower          | int    | 0          |            | ✔    | ❌   |
| PrefabHash             | int    | -1032513487| -1032513487| ✔    | ❌   |

| Mode |             | 
| ---- | ----------- |
| 0    | Idle        | 
| 1    | Discharged  | 
| 2    | Discharging | 
| 3    | Charging    | 
| 4    | Charged     | 

|Slot|Name|   [Class](https://github.com/Niilo007/Stationeers-Research/wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Battery|[Battery](https://github.com/Niilo007/Stationeers-Research/wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Type%20Battery%2070x70.png)
| 1  |Data Disk|Data Disk| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Type%20Data%20Disk%2070x70.png)

---
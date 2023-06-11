# Kit
| ________ Kit (Active Vent) ________ | ______________|
| --- | --- |
| ![](https://stationeers-wiki.com/images/d/d6/ItemActiveVent.png)| |
|____________ **General** ____________| ______________
| Stack Size | 5 | ||
| Paintable | ✔ | || Iron | 5 |
[Class](https://github.com/Niilo007/Stationeers-Research/wiki/Item-Classes) | None | None | | Time | 5
|Prefab Hash| -842048328
|Prefab Name| ItemActiveVent
|____________ **Durability** ____________| ______________
| Shatter Temperature |  | || Copper | 5 |
| Flashpoint Temperature | 1200℃ |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature | 8000℃ |

| Made In | Hydraulic Pipe Bender | Hydraulic Pipe Bender T2| 
| --- | --- | --- |
||![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Pipe%20Bender%20T1%20128.png)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Pipe%20Bender%20T2%20128.png)
| Time  |  | 
| Energy|  | 
| Iron | 5g | 5g |
| Gold | 1g | 1g
| Copper | 5g | 5g

---

# Structure
|________ Active Vent ________  |______________|______________|
| --- | --- | --- |
| ![](https://stationeers-wiki.com/images/8/80/StructureActiveVent.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -1129453144
|Prefab Name| StructureActiveVent
|____________ **Durability** ____________| ______________| ______________
| Shatter Temperature                    |               |         
| Flashpoint Temperature | 100℃  |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature | 300℃  |
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 100W              | 100W
| Heat Generation                   | 20W               | 20W

| Device Logic Variables | Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Open                   | bool   | 0          | 1          | ✔    | ❌   | Unknown
| Mode                   | bool   | 0          | 1          | ✔    | ✔    | Outward / Inward
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| PressureExternal       | float  | 0          |            | ✔    | ✔    | Max/min pressure in the room
| PressureInternal       | float  | 0          |            | ✔    | ✔    | Max/min pressure in the pipe
| Lock                   | bool   | 0          | 1          | ✔    | ✔    |
| Setting                | int    | 0          | 100        | ✔    | ✔    | 
| Maximum                | int    | 100        | 100        | ✔    | ❌   | 
| Ratio                  | float  | 0          | 1          | ✔    | ❌   |
| On                     | bool   | 0          | 1          | ✔    | ✔    | 
| RequiredPower          | int    | -1         | 100        | ✔    | ❌   |
| PrefabHash             | int    | -1129453144| -1129453144| ✔    | ❌   |

| Mode |          | 
| ---- | -------- |
| 0    | Outward  | 
| 1    | Inward   | 

|Slot|Name|   [Class](https://github.com/Niilo007/Stationeers-Research/wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |DataDiskSlot|Data Disk| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Type%20Data%20Disk%2070x70.png)
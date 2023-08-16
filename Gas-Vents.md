* Gas Vents
  * [Active Vent](#structure-active-vent)
  * [Passive Vent](#structure-passive-vent)
  * [Wall Vent](#structure-wall-vent)
  * [Pipe Cowl](#structure-pipe-cowl)

---

# Kit (Active Vent)
| Kit (Active Vent) | |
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

## Structure (Active Vent)
|Active Vent |||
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
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Active Vent)](#kit-active-vent) | 1
|Deconstruction Tool| [Drill]()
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
| 0  |DataDiskSlot|Data Disk| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)

---

# Kit (Passive Vent)
| Kit (Passive Vent) | |
| --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Passive%20Vent%20(Kit).png)| |
|____________ **General** ____________| ______________
| Stack Size | 5 | ||
| Paintable | ✔ | ||
[Class](https://github.com/Niilo007/Stationeers-Research/wiki/Item-Classes) | None | None | | 
|Prefab Hash| 238631271
|Prefab Name| ItemPassiveVent
|____________ **Durability** ____________| ______________
| Shatter Temperature |  | || 
| Flashpoint Temperature | 700℃ |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature | 1200℃ |

| Made In | Hydraulic Pipe Bender | Hydraulic Pipe Bender T2| 
| --- | --- | --- |
||![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Pipe%20Bender%20T1%20128.png)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Pipe%20Bender%20T2%20128.png)
| Time  |  | 
| Energy|  | 
| Iron | 3g | 3g |

---

## Structure (Passive Vent)
| Passive Vent |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Passive%20Vent.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| 335498166
|Prefab Name| StructurePassiveVent
|____________ **Durability** ____________| ______________| ______________
| Shatter Temperature |  | || 
| Flashpoint Temperature | NA  |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Passive Vent)](#kit-passive-vent) | 1
|Deconstruction Tool| [Wrench]()
|____________ **Internal** ____________| ____________
| Volume | 100 l |
| Max Pressure | 60,800 kPa |
| Convection | 0.011
| Radiation | 0.001

---

## Structure (Wall Vent)
|Wall Vent |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Wall%20Vent.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -1177469307
|Prefab Name| StructureWallVent
|____________ **Durability** ____________| ______________| ______________
| Shatter Temperature |  | || 
| Flashpoint Temperature | 100℃  |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature | 300℃ |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Passive Vent)](#kit-passive-vent) | 1
|Deconstruction Tool| [Wrench]()

---

# Kit (Pipe Cowl)
| Kit (Pipe Cowl) | |
| --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Kit%20Pipe%20Cowl.png)| |
|____________ **General** ____________| ______________
| Stack Size | 20 | ||
| Paintable | ✔ | ||
[Class](https://github.com/Niilo007/Stationeers-Research/wiki/Item-Classes) | None | None | | 
|Prefab Hash| -38898376
|Prefab Name| ItemPipeCowl
|____________ **Durability** ____________| ______________
| Shatter Temperature |  | || 
| Flashpoint Temperature | 700℃ |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature | 1200℃ |

| Made In | Hydraulic Pipe Bender | Hydraulic Pipe Bender T2| 
| --- | --- | --- |
||![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Pipe%20Bender%20T1%20128.png)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Pipe%20Bender%20T2%20128.png)
| Time  |  | 
| Energy|  | 
| Iron | 3g | 3g |

---

## Structure (Pipe Cowl)
| Pipe Cowl |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Pipe%20Cowl.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| 465816159
|Prefab Name| StructurePipeCowl
|____________ **Durability** ____________| ______________| ______________
| Shatter Temperature |  | || 
| Flashpoint Temperature | NA  |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Pipe Cowl)](#kit-pipe-cowl) | 1
|Deconstruction Tool| [Wrench]()
|____________ **Internal** ____________| ____________
| Volume | 10 l |
| Max Pressure | 60,800 kPa |
| Convection | 0.003

---
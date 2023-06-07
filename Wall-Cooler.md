# Kit

| ![](https://stationeers-wiki.com/images/c/cf/ItemWallCooler.png)| |
| --- | --- |
|____________ **General** ____________| ____________
| Stack Size | 5 | ||
| Paintable | ✔ | || Iron | 5 |
[Class](https://github.com/Niilo007/Stationeers-Research/wiki/Item-Classes) | None | None | | Time | 5
|Prefab Hash| -1567752627
|Prefab Name| ItemWallCooler
|____________ **Durability** ____________| ____________
| Shatter Temperature |  | || Copper | 5 |
| Flashpoint Temperature | 1200℃ |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature | 800℃ |
| Burn Time |  |
| Energy Released When Burned |  |
| Weather Damage Scale |  |

| Made In | Hydraulic Pipe Bender | Hydraulic Pipe Bender T2| 
| --- | --- | --- |
||![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Pipe%20Bender%20T1%20128.png)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Pipe%20Bender%20T2%20128.png)
| Time  | 5s | 3.3s
| Energy|  | 
| Iron | 3g | 3g |
| Gold | 1g | 1g
| Copper | 3g | 3g

---

# Structure

| ![](https://stationeers-wiki.com/images/c/cf/ItemWallCooler.png)| ||
| --- | --- | --- |
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|Prefab Hash| -739292323
|Prefab Name| StructureWallCooler
|____________ **Durability** ____________| ____________ | ____________
| Shatter Temperature |  | || Copper | 5 |
| Flashpoint Temperature |  |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature |  |
| Burn Time |  |
| Energy Released When Burned |  |
| Weather Damage Scale |  |
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use | 10W | 1010W
| Heat Generation | 0W | -1000W

![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Wall%20Cooler%20Graph%201.PNG "Efficiency Graph")

| Device Logic Variables | Type | Min | Max | Read | Write |
| --- | --- | --- | --- | --- | --- | 
| On | bool | 0 | 1 | ✔ | ✔ |
| Setting | int | 0 | 100 | ✔ | ✔ |
| Lock | bool | 0 | 1 | ✔ | ✔ |
| Error | bool | 0 | 1 | ✔ | ❌ |
| Power | bool | 0 | 1 | ✔ | ❌ |
| Ratio | float | 0 | 1 | ✔ | ❌ |
| Maximum | int | 100 | 100 | ✔ | ❌ |
| PrefabHash | int| -739292323 | -739292323 | ✔ | ❌ |
| RequiredPower | int | 0 | 10 | ✔ | ❌ |

|Slot|Name|   [Class](https://github.com/Niilo007/Stationeers-Research/wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |DataDiskSlot|Data Disk| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Type%20Data%20Disk%2070x70.png)
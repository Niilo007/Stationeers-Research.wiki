# Kit

| ![](https://stationeers-wiki.com/images/c/cf/ItemWallCooler.png)| |
| --- | --- |
|____________ **General** ____________| ____________
| Stack Size |  | ||
[Class](https://github.com/Niilo007/Stationeers-Research/wiki/Item-Classes) | None | None | | Time | 5
| Paintable | ✔ | || Iron | 5 |
|____________ **Durability** ____________| ____________
| Shatter Temperature |  | || Copper | 5 |
| Flashpoint Temperature |  |
| Autoignition Temperature |  |
| Burn Time |  |
| Energy Released When Burned |  |
| Weather Damage Scale |  |

| Made In | Autolathe | 
| --- | --- |
||![](https://stationeers-wiki.com/images/8/85/StructureAutolathe_BuildState4.png)|
| Time  |  |
| Energy|  | 
| Iron |  |
| Copper |  |

---

# Structure

| ![](https://stationeers-wiki.com/images/c/cf/ItemWallCooler.png)| ||
| --- | --- | --- |
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|____________ **Durability** ____________| ____________ | ____________
| Shatter Temperature |  | || Copper | 5 |
| Flashpoint Temperature |  |
| Autoignition Temperature |  |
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

|Slot|   [Class](https://github.com/Niilo007/Stationeers-Research/wiki/Item-Classes)  |
| --- | --- |
| 0  |Data Disk|
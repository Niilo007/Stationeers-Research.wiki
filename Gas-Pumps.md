# Kit (Volume Pump)
| ________ Kit (Volume Pump) ________ | ______________|
| --- | --- |
| ![](https://stationeers-wiki.com/images/6/6b/ItemPipeVolumePump.png)| |
|____________ **General** ____________| ______________
| Stack Size | 5 | ||
| Paintable | ✔ | || 
[Class](https://github.com/Niilo007/Stationeers-Research/wiki/Item-Classes) | None | None | | Time | 5
|Prefab Hash| -1766301997
|Prefab Name| ItemPipeVolumePump
|____________ **Durability** ____________| ______________
| Shatter Temperature |  | || 
| Flashpoint Temperature | NA | <!--℃-->
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature | NA |

| Made In | Hydraulic Pipe Bender | Hydraulic Pipe Bender T2| 
| --- | --- | --- |
||![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Pipe%20Bender%20T1%20128.png)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Pipe%20Bender%20T2%20128.png)
| Time  |  | 
| Energy|  | 
| Iron | 5g | 5g |
| Gold | 2g | 2g
| Copper | 3g | 3g

---

## Structure (Volume Pump)
|________ Volume Pump ________  |______________|______________|
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Volume%20Pump%20Structure.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -321403609
|Prefab Name| StructureVolumePump
|____________ **Durability** ____________| ______________| ______________
| Shatter Temperature                    |               |         
| Flashpoint Temperature | NA   |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature | NA   |
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 0W                | 200W
| Heat Generation                   | 0W                | 40W

| Device Logic Variables | Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| Lock                   | bool   | 0          | 1          | ✔    | ✔    |
| Setting                | int    | 0          | 100        | ✔    | ✔    | Sets pump speed in liters
| Maximum                | int    | 100        | 100        | ✔    | ❌   | 
| Ratio                  | float  | 0          | 1          | ✔    | ❌   |
| On                     | bool   | 0          | 1          | ✔    | ✔    | 
| RequiredPower          | int    | -1         | 200        | ✔    | ❌   |
| PrefabHash             | int    | -321403609 | -321403609 | ✔    | ❌   |
* [Home](../wiki)

------------------------------------------------------------------------------------------------------------------------------------

# Kit (Power Transmitter Omni)
| Kit (Power Transmitter Omni) ||
| --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Omni%20Transmitter%20Kit.png)| |
|____________ **General** ____________| _________________
| Paintable | ✔ | ||
|Prefab Hash| -831211676
|Prefab Name| ItemKitPowerTransmitterOmni
|______________ **Item** ______________| ____________
| Stack Size | 10 | ||
[Class](../wiki/Item-Classes) | None | 
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 
|____________ **Durability** ____________| _________________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | Electronics Printer| Electronics Printer T2|
| --- | --- | --- |
||![](https://stationeers-wiki.com/images/5/5a/StructureElectronicsPrinter_BuildState4.png)|![](https://stationeers-wiki.com/images/4/47/StructureElectronicsPrinter_BuildState5.png)
| Time |  | 
| Energy| | 
| Gold | 4g | 4g |
| Copper | 8g | 8g |
| Steel| 4g | 4g |

------------------------------------------------------------------------------------------------------------------------------------

## Structure (Power Transmitter Omni)
|Power Transmitter Omni |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Structure%20Omni%20Transmitter.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -327468845
|Prefab Name| StructurePowerTransmitterOmni
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Power Transmitter Omni)](#kit-power-transmitter-omni) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Drill]()
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 2000W
| Heat Generation                   |                   | 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| On                     | bool   | 0          | 1          | ✔    | ✔    | 
| RequiredPower          | int    | -1         | 2000       | ✔    | ❌   |
| PrefabHash             | int    | -327468845 | -327468845 | ✔    | ❌   |

------------------------------------------------------------------------------------------------------------------------------------

* [Home](../wiki)
* [Kit (Power Transmitter Omni)](#kit-power-transmitter-omni)
  * [Structure (Power Transmitter Omni)](#structure-power-transmitter-omni)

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
[SortingClass](../wiki/Item-Classes#sorting-classes) | Default[*](https://github.com/Niilo007/Stationeers-Research/issues/42)|
|____________ **Durability** ____________| _________________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T1.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T2.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time |  | 
| Energy| | 
| Gold | 4g | 4g |
| Copper | 8g | 8g |
| Steel| 4g | 4g |

------------------------------------------------------------------------------------------------------------------------------------

## Structure (Power Transmitter Omni)  
* <details><summary>Has a max range of 15m (7.5 frames).</summary>    

  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/OmniChargerRange800x800.png)</details>  
* <details><summary>Has high energy loss rate, And loses efficiency with distance.</summary>

  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/OmniChargerGraph.PNG)   
  $Total Power = Device Power Use + Power Loss $   
  $Power Loss = {(Device Power Use \times Distance Multiplier)} +10$  
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/OmniChargerDistance.PNG)</details>  
* Uses a constant 300W per [wireless battery](../wiki/Batteries#wireless) when charging a at full speed, +10W idle.
   * The battery charge rate drops when close to 100% charge.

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
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 2000W
| Heat Generation                   | 2W                | 400W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Horizontal Only|| Height  | 2
|Required Support| None || Width | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| On                     | bool   | 0          | 1          | ✔    | ✔    | 
| RequiredPower          | float  | -1         | 2000       | ✔    | ❌   |
| PrefabHash             | int    | -327468845 | -327468845 | ✔    | ❌   |

|Connections              |          |
|-------------------------|----------|
| Data                    | 0
| Power Input             | 1

------------------------------------------------------------------------------------------------------------------------------------

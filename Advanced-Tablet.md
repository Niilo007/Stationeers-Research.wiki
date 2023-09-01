<!--
public void Execute()
    {
      if (!GameManager.RunSimulation || this.IsCursor || !(bool) (Object) this.Battery || this.Battery.IsEmpty || GameManager.GameState != GameState.Running || WorldManager.IsGamePaused || (Object) this.ProgrammableChip == (Object) null || (Object) this.Battery == (Object) null || this.ProgrammableChip.CompilationError)
        return;
      this.Battery.PowerStored -= 2.5f;
      this.ProgrammableChip.Execute(128);
    }
-->

---
# Advanced Tablet
* Connects to [Logic Transmitter]().

|Advanced Tablet|||
| --- | --- |--- |
| ![](https://stationeers-wiki.com/images/9/9c/ItemAdvancedTablet.png)| | 
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ |
|Prefab Hash| 1722785341
|Prefab Name| ItemAdvancedTablet
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  [Tool](../wiki/Tools) | 17
| [SortingClass](../wiki/Item-Classes#sorting-classes) |  [Tools](../wiki/Tools) | 2
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 599.8℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 699.8℃| <!-- 300  -->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use | 20W | 20W
| Heat Generation |  | 


| Made In | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)| 
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T2.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)|
| Time | |
| Energy|  | 
| Iron | 3g |
| Gold  | 12g
| Copper | 5.5g |
| Steel | 2g
| Electrum | 1g
| Solder | 5g

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | 
| --- | --- | --- | --- | --- | --- | 
| Power | bool | 0 | 1 | ✔ | ❌ |
| Mode| int | 0 | 1 | ✔ | ✔ |
| Error | bool | 0 | 1 | ✔ | ❌ |
| On | bool | 0 | 1 | ✔ | ✔ |
| Volume | | 0 | 100 | ✔ | ✔ |
| SoundAlert | int | 0 | 45 | ✔ | ✔ |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Mode  |       | 
|------|-------|
|0     |       | 
|1     |       | 

|Pins|   |
|---|---|
| db|Tablet|
| d0|Head|
| d1|Suit|
| d2|Back|
| d3|    |
| d4|   |
| d5|   |

|Slot|Name | [Class](../wiki/Item-Classes)| Icon |
| --- | --- | --- | --- |
| 0  |Battery|[Battery](../wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)
| 1  |Cartridge|[Cartridge](../wiki/Cartridges)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Cartridge%2070x70.png)
| 2  |Cartridge1|[Cartridge](../wiki/Cartridges)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Cartridge%2070x70.png)
| 3  |Programmable Chip|[Programmable Chip](../wiki/Programmable-Chips)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Programmable%20Chip%2070x70.png)

| Logic Slots                   | Type   | Min        | Max        | Read | Write |Slots                        
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- | 
| Occupied                      | bool   | 0          | 1          | ✔    | ❌   | 0-3
| OccupantHash                  | int    |            |            | ✔    | ❌   | 0-3
| Quantity                      |        | 0          |            | ✔    | ❌   | 0-3
| Damage                        | float  | 0          | 1          | ✔    | ❌   | 0-3
| Charge                        | int    | 0          |            | ✔    | ❌   | 0
| ChargeRatio                   | float  | 0          | 1          | ✔    | ❌   | 0
| Class [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0-3
| MaxQuantity                   |        | 0          |            | ✔    | ❌   | 0-3

---
<!--
public void Execute()
    {
      if (!GameManager.RunSimulation || this.IsCursor || !(bool) (Object) this.Battery || this.Battery.IsEmpty || GameManager.GameState != GameState.Running || WorldManager.IsGamePaused || (Object) this.ProgrammableChip == (Object) null || (Object) this.Battery == (Object) null || this.ProgrammableChip.CompilationError)
        return;
      this.Battery.PowerStored -= 2.5f;
      this.ProgrammableChip.Execute(128);
    }
-->


|Advanced Tablet||
| --- | --- |
| ![](https://stationeers-wiki.com/images/9/9c/ItemAdvancedTablet.png)| | 
|____________ **General** ____________| ____________
| Stack Size | 1 |
| Paintable | ✔ |
| [Class](https://github.com/Niilo007/Stationeers-Research/wiki/Item-Classes) |  [Tool](https://github.com/Niilo007/Stationeers-Research/wiki/Tools) | 
|Prefab Hash| 1722785341
|Prefab Name| ItemAdvancedTablet
|____________ **Durability** ____________| ____________
| Shatter Temperature |  |
| Flashpoint Temperature | 599.8℃ |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature | 699.8℃| <!-- 300  -->

| Made In | Electronics Printer T2| 
| --- | --- |
||![](https://stationeers-wiki.com/images/4/47/StructureElectronicsPrinter_BuildState5.png)|
| Time | |
| Energy|  | 
| Iron | 3g |
| Gold  | 12g
| Copper | 5.5g |
| Steel | 2g
| Electrum | 1g
| Solder | 5g

|Pins|   |
|---|---|
| db|Tablet|
| d0|Head|
| d1|Suit|
| d2|Back|
| d3|Belt|
| d4|   |
| d5|   |

| Device Logic Variables | Type | Min | Max | Read | Write |
| --- | --- | --- | --- | --- | --- | 
| Power | bool | 0 | 1 | ✔ | ❌ |
| Mode| int | 0 | 1 | ✔ | ✔ |
| Error | bool | 0 | 1 | ✔ | ❌ |
| On | bool | 0 | 1 | ✔ | ✔ |
| Volume | | 0 | 100 | ✔ | ✔ |
| SoundAlert | int | 0 | 45 | ✔ | ✔ |

|Mode  |       | 
|------|-------|
|0     |       | 
|1     |       | 

|Slot|Name | [Class](https://github.com/Niilo007/Stationeers-Research/wiki/Item-Classes)| Icon |
| --- | --- | --- | --- |
| 0  |Battery|[Battery](https://github.com/Niilo007/Stationeers-Research/wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Type%20Battery%2070x70.png)
| 1  |Cartridge|[Cartridge](https://github.com/Niilo007/Stationeers-Research/wiki/Cartridges)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Type%20Cartridge%2070x70.png)
| 2  |Cartridge1|[Cartridge](https://github.com/Niilo007/Stationeers-Research/wiki/Cartridges)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Type%20Cartridge%2070x70.png)
| 3  |Programmable Chip|[Programmable Chip](https://github.com/Niilo007/Stationeers-Research/wiki/Programmable-Chips)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Type%20Programmable%20Chip%2070x70.png)
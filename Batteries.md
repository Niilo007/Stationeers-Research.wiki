* [Home](../wiki)
* [Batteries](#batteries)
  * [Battery Cell (Small)](#battery-cell-small)
  * [Battery Cell (Large)](#battery-cell-large)
  * [Battery Cell (Nuclear)](#battery-cell-nuclear)
  * [Wireless](#wireless)
    * [Battery Wireless Cell](#battery-wireless-cell)
    * [Battery Wireless Cell (Big)](#battery-wireless-cell-big)
    * [Wireless Battery Cell Extra Large](#battery-wireless-cell-extra-large)
* [Kit (Battery Charger Small)]()
  * [Battery Charger Small]()
* [Kit (Battery Charger)]()
  * [Battery Cell Charger]()
---------------------------------------------------------------------------------------------------------------------------------------------

* Batteries can be charged with a [Battery Cell Charger](), [Battery Charger Small]() or by placing them inside an [APC](../wiki/APC#structure-area-power-control).
* Batteries lose charge in cold enviroments.   
![Power Loss](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Battery%20Power%20Loss%20A.PNG)

<!--
<details><summary>Battery
</summary>

|Charge|     |     |
| --- | --- | --- |
|     |     |     |

</details> -->

---------------------------------------------------------------------------------------------------------------------------------------------

# Batteries

## Battery Cell (Small)
|Battery Cell (Small)||
| --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/BatterySmall.png)| | 
|____________ **General** ____________| ____________
| Paintable | ❌ | <!-- ✔-->
|Prefab Hash| 700133157
|Prefab Name| ItemBatteryCell
|______________ **Item** ______________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  [Battery](../wiki/Batteries) | 
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default| 
|____________ **Durability** ____________| ____________
| Flashpoint Temperature | 700℃| <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature |1200℃ | <!-- 300  -->
|____________ **Battery** ____________ | ____________
|Charge| 36,000J

| Made In | Electronics Printer| Electronics Printer T2|
| --- | --- | --- |
||![](https://stationeers-wiki.com/images/5/5a/StructureElectronicsPrinter_BuildState4.png)|![](https://stationeers-wiki.com/images/4/47/StructureElectronicsPrinter_BuildState5.png)
| Time | 9.15s | 6.04s
| Energy| | 
| Iron | 2g | 2g |
| Gold | 2g | 2g |
| Copper | 5g | 5g |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write |
| --- | --- | --- | --- | --- | --- | 
| Mode| int | 0 | 6 | ✔ | ❌ | <!--✔ -->

|Mode|  | 
|---|---|
|0 | Empty| 
|1 | Critical| 
|2 | VeryLow| 
|3 | Low| 
|4 | Medium| 
|5 | High| 
|6 | Full| 

---------------------------------------------------------------------------------------------------------------------------------------------

## Battery Cell (Large)
|Battery Cell (Large)||
| --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/BatteryLarge.png)| | 
|____________ **General** ____________| ____________
| Paintable | ❌ | <!-- ✔-->
|Prefab Hash| -459827268
|Prefab Name| ItemBatteryCellLarge
|______________ **Item** ______________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  [Battery](../wiki/Batteries) | 
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default| 
|____________ **Durability** ____________| ____________
| Flashpoint Temperature | 700℃| <!--℃ -->
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature |1200℃ | <!-- 300  -->
|____________ **Battery** ____________ | ____________
|Charge| 288,000J

| Made In | Electronics Printer| Electronics Printer T2|
| --- | --- | --- |
||![](https://stationeers-wiki.com/images/5/5a/StructureElectronicsPrinter_BuildState4.png)|![](https://stationeers-wiki.com/images/4/47/StructureElectronicsPrinter_BuildState5.png)
| Time | 20.5s | 13.5s
| Energy| | 
| Gold | 5g | 5g |
| Copper | 10g | 10g |
| Steel | 5g | 5g |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write |
| --- | --- | --- | --- | --- | --- | 
| Mode| int | 0 | 6 | ✔ | ❌ | <!--✔ -->

|Mode|  | 
|---|---|
|0 | Empty| 
|1 | Critical| 
|2 | VeryLow| 
|3 | Low| 
|4 | Medium| 
|5 | High| 
|6 | Full| 

---------------------------------------------------------------------------------------------------------------------------------------------

## Battery Cell (Nuclear)
|Battery Cell (Nuclear)||
| --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/BatteryNuclear.png)| | 
|____________ **General** ____________| ____________
| Paintable | ❌ | <!-- ✔-->
|Prefab Hash| 544617306
|Prefab Name| ItemBatteryCellNuclear
|______________ **Item** ______________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  [Battery](../wiki/Batteries) | 
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default| 
|____________ **Durability** ____________| ____________
| Flashpoint Temperature | 50℃| <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature |100℃ | <!-- 300  -->
|____________ **Battery** ____________ | ____________
|Charge| 2,304,000J

| Made In | Electronics Printer T2|
| --- | --- |
||![](https://stationeers-wiki.com/images/4/47/StructureElectronicsPrinter_BuildState5.png)|![](https://stationeers-wiki.com/images/4/47/StructureElectronicsPrinter_BuildState5.png)
| Time | |
| Energy| | 
| Steel | 5g | 5g |
| Inconel | 5g | 5g |
| Astroloy| 10g | 10g |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write 
| --- | --- | --- | --- | --- | --- | 
| Mode| int | 0 | 6 | ✔ | ❌ | <!--✔ -->

|Mode|  | 
|---|---|
|0 | Empty| 
|1 | Critical| 
|2 | VeryLow| 
|3 | Low| 
|4 | Medium| 
|5 | High| 
|6 | Full| 

---------------------------------------------------------------------------------------------------------------------------------------------

## Wireless
* Wireless batteries work like regular batteries, Except they can be wirelessly charged with the [Power Transmitter Omni](../wiki/Wireless-Power#structure-power-transmitter-omni).
  * Wireless charging is disabled when the battery is in a slot of a static structure, Like an [APC](../wiki/APC#structure-area-power-control) or a [locker]().

### Battery Wireless Cell
|Battery Wireless Cell||
| --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Wireless%20cell.png)| | 
|____________ **General** ____________| ____________
| Paintable | ❌ | <!-- ✔-->
|Prefab Hash| -462415758
|Prefab Name| Battery_Wireless_cell
|______________ **Item** ______________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  [Battery](../wiki/Batteries) | 
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default| 
|____________ **Durability** ____________| ____________
| Flashpoint Temperature | 100℃| <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature |300℃ | <!-- 300  -->
|____________ **Battery** ____________ | ____________
|Charge| 12,000J

| Made In | Electronics Printer| Electronics Printer T2|
| --- | --- | --- |
||![](https://stationeers-wiki.com/images/5/5a/StructureElectronicsPrinter_BuildState4.png)|![](https://stationeers-wiki.com/images/4/47/StructureElectronicsPrinter_BuildState5.png)
| Time | | 
| Energy|  | 
| Iron | 2g | 2g |
| Gold | 2g | 2g |
| Copper | 10g | 10g |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | 
| --- | --- | --- | --- | --- | --- | 
| Mode| int | 0 | 6 | ✔ | ❌ | <!--✔ -->

|Mode|  | 
|---|---|
|0 | Empty| 
|1 | Critical| 
|2 | VeryLow| 
|3 | Low| 
|4 | Medium| 
|5 | High| 
|6 | Full| 

---------------------------------------------------------------------------------------------------------------------------------------------

### Battery Wireless Cell (Big)
|Battery Wireless Cell (Big)||
| --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Wireless%20cell%20big.png)| | 
|____________ **General** ____________| ____________
| Paintable | ❌ | <!-- ✔-->
|Prefab Hash| -41519077
|Prefab Name| Battery_Wireless_cell_Big
|______________ **Item** ______________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  [Battery](../wiki/Batteries) | 
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default| 
|____________ **Durability** ____________| ____________
| Flashpoint Temperature | 100℃| <!--℃ -->
| [Autoignition](../Autoignition) Temperature |300℃ | <!-- 300  -->
|____________ **Battery** ____________ | ____________
|Charge| 72,000J

| Made In | Electronics Printer| Electronics Printer T2|
| --- | --- | --- |
||![](https://stationeers-wiki.com/images/5/5a/StructureElectronicsPrinter_BuildState4.png)|![](https://stationeers-wiki.com/images/4/47/StructureElectronicsPrinter_BuildState5.png)
| Time   | | 
| Energy |  | 
| Gold   | 5g  | 5g |
| Copper | 15g | 15g |
| Steel  | 5g  | 5g |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write |
| --- | --- | --- | --- | --- | --- | 
| Mode| int | 0 | 6 | ✔ | ❌ | <!--✔ -->

|Mode|  | 
|---|---|
|0 | Empty| 
|1 | Critical| 
|2 | VeryLow| 
|3 | Low| 
|4 | Medium| 
|5 | High| 
|6 | Full| 

---------------------------------------------------------------------------------------------------------------------------------------------

### Battery Wireless Cell Extra Large
|Battery Wireless Cell Extra Large||
| --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Wireless%20cell%20Extra%20large.png)| | 
|____________ **General** ____________| ____________
| Paintable | ❌ | <!-- ✔-->
|Prefab Hash| -504717121
|Prefab Name| ItemWirelessBatteryCellExtraLarge
|______________ **Item** ______________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  [Battery](../wiki/Batteries) | 
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default| 
|____________ **Durability** ____________| ____________
| Flashpoint Temperature | 100℃| <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature |300℃ | <!-- 300  -->
|____________ **Battery** ____________ | ____________
|Charge| 144,000J

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write |
| --- | --- | --- | --- | --- | --- | 
| Mode| int | 0 | 6 | ✔ | ❌ | <!--✔ -->

|Mode|  | 
|---|---|
|0 | Empty| 
|1 | Critical| 
|2 | VeryLow| 
|3 | Low| 
|4 | Medium| 
|5 | High| 
|6 | Full| 

---------------------------------------------------------------------------------------------------------------------------------------------
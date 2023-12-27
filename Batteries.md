* [Home](../wiki)
* [Station Batteries](../wiki/Station-Batteries)
* [Batteries](../wiki/Batteries#batteries)
  * [Battery Cell (Small)](../wiki/Batteries#battery-cell-small)
  * [Battery Cell (Large)](../wiki/Batteries#battery-cell-large)
  * [Battery Cell (Nuclear)](../wiki/Batteries#battery-cell-nuclear)
  * [Wireless](../wiki/Batteries#wireless)
    * [Battery Wireless Cell](../wiki/Batteries#battery-wireless-cell)
    * [Battery Wireless Cell (Big)](../wiki/Batteries#battery-wireless-cell-big)
    * [Wireless Battery Cell Extra Large](../wiki/Batteries#battery-wireless-cell-extra-large)
* [Kit (Battery Charger Small)](../wiki/Batteries#kit-battery-charger-small)
  * [Battery Charger Small](../wiki/Batteries#structure-battery-charger-small)
* [Kit (Battery Charger)](../wiki/Batteries#kit-battery-charger)
  * [Battery Cell Charger](../wiki/Batteries#structure-battery-cell-charger)

---------------------------------------------------------------------------------------------------------------------------------------------

# Batteries

* Batteries can be charged with a [Battery Cell Charger](#structure-battery-cell-charger), [Battery Charger Small](#structure-battery-charger-small) or by placing them inside an [APC](../wiki/APC#structure-area-power-control).

* <details><summary>Batteries lose charge in cold environments.  </summary>    

  ![Power Loss](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Battery%20Power%20Loss%20A.PNG)

---------------------------------------------------------------------------------------------------------------------------------------------

## Battery Cell (Small)

> Harnessing a design pioneered in the early 21st century, the small battery cell is the [Stationeer's](../wiki/Factions#stationeers) basic unit of portable electrical power. While it lacks the charge of a [Battery Cell (Large)](#battery-cell-large) or [Battery Cell (Nuclear)](#battery-cell-nuclear), it has the humble advantage of being fabricated from basic resources.
>
> POWER OUTPUT:
The small cell stores up to 36000 watts of power.

| Battery Cell (Small)|||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Tool/ItemBatteryCell.png)||![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)  
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ✔ <!--✅Confirmed 13.11.2023✅-->
| Prefab Hash | 700133157
| Prefab Name | ItemBatteryCell
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | [Battery](../wiki/Batteries) | 14
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default                      | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 700℃  | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ | <!-- 300  -->
|____________ **Battery** ____________ | ____________| ____________
| Charge | 36,000J

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       | 9.15s | 6.04s
| Energy                                     | 100   | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 2g    | 2g |
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 2g    | 2g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g    | 5g |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours
| ------------------------------------------------------------------- | --- | --- | --- | --- | --- | ----------------------|
| [Mode](../wiki/Logic-Types#mode)| int | 0 | 6 | ✔ | ❌ | <!--✔ -->

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- | --------------------------------------------------- |
| 0    | Empty    | 0%
| 1    | Critical | 0% - 10%
| 2    | VeryLow  | 10% - 25%
| 3    | Low      | 25% - 50%
| 4    | Medium   | 50% - 75%
| 5    | High     | 75% - 100%
| 6    | Full     | 100%

---------------------------------------------------------------------------------------------------------------------------------------------

## Battery Cell (Large)

> First mass-produced by [Xigo](../wiki/Factions#xigo) in [2155](../wiki/Factions#history) on the basis of a unattributed prototype, the classic silicon anode solid-state design extends its optimum temperature range.
>
> POWER OUTPUT:
The large power cell can discharge 288kW of power. 

| Battery Cell (Large)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Tool/ItemBatteryCellLarge.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ✔
| Prefab Hash | -459827268
| Prefab Name | ItemBatteryCellLarge
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | [Battery](../wiki/Batteries) | 14
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default                      | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 700℃  | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ | <!-- 300  -->
|____________ **Battery** ____________ | ____________| ____________
| Charge | 288,000J

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       | 20.5s | 13.5s
| Energy                                     | 500   | 
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 5g    | 5g  
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 10g   | 10g 
| [Steel](../wiki/Reagents#Steel)            | 5g    | 5g  

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours
| ------------------------------------------------------------------- | --- | --- | --- | --- | --- | ----------------------|
| [Mode](../wiki/Logic-Types#mode)| int | 0 | 6 | ✔ | ❌ | <!--✔ -->

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- | --------------------------------------------------- |
| 0    | Empty    | 0%
| 1    | Critical | 0% - 10%
| 2    | VeryLow  | 10% - 25%
| 3    | Low      | 25% - 50%
| 4    | Medium   | 50% - 75%
| 5    | High     | 75% - 100%
| 6    | Full     | 100%

---------------------------------------------------------------------------------------------------------------------------------------------

## Battery Cell (Nuclear)

> Illegal on [Earth](../wiki/earth) since the [Chengdu Event](../wiki/Factions#chengdu-event), [Norsec](../wiki/Factions#norsec) nuclear power cells found a new and drastically less safety-conscious market offworld.
>
> POWER OUTPUT:
Pushing the power-weight balance to its limits, the 'nuke' has a 2.3 megawatt charge (2304000W), reflecting its reliance on exotic [superalloys](../wiki/Reagents#super-alloys).

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHigh.png)|
|:---:|
|**Flammable!**|

| Battery Cell (Nuclear)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Tool/ItemBatteryCellNuclear.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌
| Nameable    | ✔
| Prefab Hash | 544617306
| Prefab Name | ItemBatteryCellNuclear
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | [Battery](../wiki/Batteries) | 14
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default                      | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 50℃  | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 100℃ | <!-- 300  -->
|____________ **Battery** ____________ | ____________| ____________
| Charge | 2,304,000J

| Made In | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)| 
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)|
| Time                                  |      |
| Energy                                | 1500 | 
| [Steel](../wiki/Reagents#Steel)       | 5g   | 
| [Inconel](../wiki/Reagents#inconel)   | 5g   | 
| [Astroloy](../wiki/Reagents#astroloy) | 10g  | 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours
| ------------------------------------------------------------------- | --- | --- | --- | --- | --- | ----------------------|
| [Mode](../wiki/Logic-Types#mode)| int | 0 | 6 | ✔ | ❌ | <!--✔ -->

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- | --------------------------------------------------- |
| 0    | Empty    | 0%
| 1    | Critical | 0% - 10%
| 2    | VeryLow  | 10% - 25%
| 3    | Low      | 25% - 50%
| 4    | Medium   | 50% - 75%
| 5    | High     | 75% - 100%
| 6    | Full     | 100%

---------------------------------------------------------------------------------------------------------------------------------------------

## Wireless
* Wireless batteries work like regular batteries, Except they can be wirelessly charged with the [Power Transmitter Omni](../wiki/Wireless-Power#structure-power-transmitter-omni).
  * Wireless charging is disabled when the battery is in a slot of a static structure, Like an [APC](../wiki/APC#structure-area-power-control) or a [locker](../wiki/Lockers#structure-locker).

---------------------------------------------------------------------------------------------------------------------------------------------

### Battery Wireless Cell
| Battery Wireless Cell|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Tool/Battery_Wireless_cell.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ✔
| Prefab Hash | -462415758
| Prefab Name | Battery_Wireless_cell
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes)           | [Battery](../wiki/Batteries) | 14
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default| 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300  -->
|____________ **Battery** ____________ | ____________| ____________
| Charge | 12,000J

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |     | 
| Energy                                     | 100 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 2g  | 2g 
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 2g  | 2g 
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 10g | 10g 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours
| ------------------------------------------------------------------- | --- | --- | --- | --- | --- | ----------------------|
| [Mode](../wiki/Logic-Types#mode)| int | 0 | 6 | ✔ | ❌ | <!--✔ -->

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- | --------------------------------------------------- |
| 0    | Empty    | 0%
| 1    | Critical | 0% - 10%
| 2    | VeryLow  | 10% - 25%
| 3    | Low      | 25% - 50%
| 4    | Medium   | 50% - 75%
| 5    | High     | 75% - 100%
| 6    | Full     | 100%

---------------------------------------------------------------------------------------------------------------------------------------------

### Battery Wireless Cell (Big)
| Battery Wireless Cell (Big)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Tool/Battery_Wireless_cell_Big.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ✔
| Prefab Hash | -41519077
| Prefab Name | Battery_Wireless_cell_Big
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  [Battery](../wiki/Batteries) | 14
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default| 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                      | 100℃ | <!--℃ -->
| [Autoignition](../Autoignition) Temperature | 300℃ | <!-- 300  -->
|____________ **Battery** ____________ | ____________| ____________
| Charge | 72,000J

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |     | 
| Energy                                     | 500 | 
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 5g  | 5g  |
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 15g | 15g |
| [Steel](../wiki/Reagents#Steel)            | 5g  | 5g  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours
| ------------------------------------------------------------------- | --- | --- | --- | --- | --- | ----------------------|
| [Mode](../wiki/Logic-Types#mode)| int | 0 | 6 | ✔ | ❌ | <!--✔ -->

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- | --------------------------------------------------- |
| 0    | Empty    | 0%
| 1    | Critical | 0% - 10%
| 2    | VeryLow  | 10% - 25%
| 3    | Low      | 25% - 50%
| 4    | Medium   | 50% - 75%
| 5    | High     | 75% - 100%
| 6    | Full     | 100%

---------------------------------------------------------------------------------------------------------------------------------------------

### Battery Wireless Cell Extra Large
| Battery Wireless Cell Extra Large|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Wireless%20cell%20Extra%20large.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ✔
| Prefab Hash | -504717121
| Prefab Name | ItemWirelessBatteryCellExtraLarge
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | [Battery](../wiki/Batteries) | 14
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default                      | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃| <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature |300℃ | <!-- 300  -->
|____________ **Battery** ____________ | ____________| ____________
| Charge| 144,000J
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                          | NA
| Sell Price                         | NA

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours
| ------------------------------------------------------------------- | --- | --- | --- | --- | --- | ----------------------|
| [Mode](../wiki/Logic-Types#mode)| int | 0 | 6 | ✔ | ❌ | <!--✔ -->

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- | --------------------------------------------------- |
| 0    | Empty    | 0%
| 1    | Critical | 0% - 10%
| 2    | VeryLow  | 10% - 25%
| 3    | Low      | 25% - 50%
| 4    | Medium   | 50% - 75%
| 5    | High     | 75% - 100%
| 6    | Full     | 100%

---------------------------------------------------------------------------------------------------------------------------------------------

# Kit (Battery Charger Small)
| Battery Charger Small |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/BatteryChargerKit.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 1008295833
| Prefab Name | ItemBatteryChargerSmall
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10
| [Class](../wiki/Item-Classes)                        | None | 0 <!--✅27.12.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default[*](https://github.com/Niilo007/Stationeers-Research/issues/107)| 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |     | 
| Energy                                     | 250 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 5g  | 5g |
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 2g  | 2g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 2g  | 2g |

---------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Battery Charger Small)

* Has a charging rate of 400W per battery.
  * The [Battery Cell Charger](#Structure-Battery-Cell-Charger) has a charging rate of 500W.
* Doesn't have a data port.

| Battery Charger Small |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructureBatteryChargerSmall.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -761772413
| Prefab Name | StructureBatteryChargerSmall
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Battery Charger Small](#kit-battery-charger-small) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 5W                | 805W
| Heat Generation                   | 1W                | 161W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

<details><summary>Show Inaccessible Data:</summary>   

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                 | bool   | 0          | 1          | ❌    | ❌   | 
| [Error](../wiki/Logic-Types#error)                 | bool   | 0          | 1          | ❌    | ❌   |
| [Activate](../wiki/Logic-Types#activate)           | bool   | 0          | 1          | ❌    | ❌   | 
| [On](../wiki/Logic-Types#on)                       | bool   | 0          | 1          | ❌    | ❌   | 
| [RequiredPower](../wiki/Logic-Types#requiredpower) |        | 0          |            | ❌    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)       | int    | -761772413 | -761772413 | ❌    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)     | int    |            |            | ❌    | ❌   |

</details>

|Slot| Name | [Class](../wiki/Item-Classes)| Icon |_______|Slot| Name | [Class](../wiki/Item-Classes)| Icon |
|----|------|------------------------------|------|-------|----|------|------------------------------|------|
| 0  |Battery|[Battery](../wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)|| 1  |Battery|[Battery](../wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)

<details><summary>Show Inaccessible Data:</summary>    

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ❌    | ❌   | 0,1
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ❌    | ❌   | 0,1
| [Quantity](../wiki/Logic-Types#quantity-1)             |        | 0          |            | ❌    | ❌   | 0,1
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ❌    | ❌   | 0,1
| [Charge](../wiki/Logic-Types#charge-1)                 | float  | 0          |            | ❌    | ❌   | 0,1
| [ChargeRatio](../wiki/Logic-Types#chargeratio)         | float  | 0          | 1          | ❌    | ❌   | 0,1
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0| 34  | ❌    | ❌   | 0,1
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         |        | 0          |            | ❌    | ❌   | 0,1
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ❌    | ❌   | 0,1
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7| ❌    | ❌   |  0,1

</details>

| Connections | Port     | Description       |
|-------------|----------|-------------------|
| Power       | 0        |

---------------------------------------------------------------------------------------------------------------------------------------------

# Kit (Battery Charger)

> This kit produces a 5-slot [Battery Cell Charger](#structure-battery-cell-charger).

| Kit (Battery Charger)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/LargeChargerKit.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -1866880307
| Prefab Name | ItemBatteryCharger
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |     |  
| Energy                                     | 500 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 10g | 10g |
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 5g  | 5g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g  | 5g |

---------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Battery Cell Charger)

> The 5-slot [Xigo](../wiki/Factions#xigo) battery charger fits the [Battery Cell (Small)](#battery-cell-small), [Battery Cell (Large)](#battery-cell-Large) and [Battery Cell (Nuclear)](#battery-cell-Nuclear), providing up to 500W to any connected cell. Note: the older design means this device has minor power draw (10W) even when not charging.

* Has a charging rate of 500W per battery.
  * The [Battery Charger Small](#Structure-Battery-Charger-small) has a charging rate of 400W.

| Battery Cell Charger |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructureBatteryCharger.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 1945930022
| Prefab Name | StructureBatteryCharger
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Battery Charger)](#kit-battery-charger) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 2510W
| Heat Generation                   | 2W                | 502W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 2

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------- | ------ | ---- | ------- | ---- | ----- | --------------- |  
| [Power](../wiki/Logic-Types#power)                                  | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#error)                                  | bool   | 0          | 1          | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                            | bool   | 0          | 1          | ✔    | ✔    | 
| [On](../wiki/Logic-Types#on)                                        | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)                  |        | 0          |            | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                        | int    | 1945930022 | 1945930022 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                      | int    |            |            | ✔    | ❌   |

|Slot| Name | [Class](../wiki/Item-Classes)| Icon |_______|Slot| Name | [Class](../wiki/Item-Classes)| Icon |
|----|------|------------------------------|------|-------|----|------|------------------------------|------|
| 0  |Battery|[Battery](../wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)|| 1  |Battery|[Battery](../wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)
| 2  |Battery|[Battery](../wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)|| 3  |Battery|[Battery](../wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)
| 4  |Battery|[Battery](../wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ✔    | ❌   | 0,1,2,3,4
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ✔    | ❌   | 0,1,2,3,4
| [Quantity](../wiki/Logic-Types#quantity-1)             |        | 0          |            | ✔    | ❌   | 0,1,2,3,4
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ✔    | ❌   | 0,1,2,3,4
| [Charge](../wiki/Logic-Types#charge-1)                 | float  | 0          |            | ✔    | ❌   | 0,1,2,3,4
| [ChargeRatio](../wiki/Logic-Types#chargeratio)         | float  | 0          | 1          | ✔    | ❌   | 0,1,2,3,4
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0,1,2,3,4
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         |        | 0          |            | ✔    | ❌   | 0,1,2,3,4
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ✔    | ❌   | 0,1,2,3,4
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7| ✔    | ❌   |  0,1,2,3,4

| Connections | Port     | Description       |
|-------------|----------|-------------------|
| Data        | 0
| Power       | 1

---------------------------------------------------------------------------------------------------------------------------------------------
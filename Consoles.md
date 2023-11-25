* [Home](../wiki)
* [Computers](../wiki/Computers#computers)
* [Circuit Boards](../wiki/Circuit-Boards)
* [Kit (Consoles)](../wiki/Consoles#kit-consoles)
  * [Structure (Console)](../wiki/Consoles#Structure-Console)
  * [Structure (Console Dual)](../wiki/Consoles#Structure-Console-dual)
  * [Structure (Console Monitor)](../wiki/Consoles#Structure-Console-monitor)
  * [Structure (LED Display (Small))](../wiki/Consoles#Structure-led-display-small)
  * [Structure (LED Display (Medium))](../wiki/Consoles#Structure-led-display-medium)
  * [Structure (LED Display (Large))](../wiki/Consoles#Structure-led-display-large)

------------------------------------------------------------------------------------------------------------------------------------------------------

# Kit (Consoles)

> This kit produces a range of [Console](#Structure-Console)s and displays such as the [LED Display (Medium)](#Structure-led-display-medium).

| Kit (Consoles) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Console/ItemKitConsole.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -1241851179
| Prefab Name | ItemKitConsole
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes)                        | None | 0 <!--✅Confirmed 1.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅Confirmed 1.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 700℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |
| Energy                                     | 100 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 2g  | 2g |
| [Gold `Au`](../wiki/Reagents#Gold-au-)     | 3g  | 3g |
| [Copper `Cu`](../wiki/Reagents#copper-Cu-) | 5g  | 5g |

------------------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Console)

> This [Norsec-designed](../wiki/Factions#norsec) control box manages devices such as the [Active Vent](../wiki/Gas-Vents#structure-active-vent), [Passive Vent](../wiki/Gas-Vents#structure-passive-vent), [Gas Sensor](../wiki/Sensors#structure-gas-sensor) and [Composite Door](../wiki/Doors#Structure-Composite-Door), depending on which [circuitboard](../wiki/Circuit-Boards) is inserted into the unit. It has a shared data/power port.
>
> A completed console displays all devices connected to the current power network. Any devices not related to the installed circuitboard will be greyed-out and inoperable. Consoles are locked once a [Data Disk](../wiki/Tools#data-disk) is removed.

* The image on the screen will automatically rotate to be right side up, When the console is placed sideways or upside down.
* The selected [Circuit Board](../wiki/Circuit-Boards) is added under the glass panel.
  * The panel must therefore be removed with a [crowbar](../wiki/Tools#crowbars), to gain access.
* To change the settings, a [data disk](../wiki/Tools#data-disk) must be inserted into the slot.

| Console |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Console/StructureConsole.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 235638270
| Prefab Name | StructureConsole
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA  |  <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Consoles)](#kit-consoles) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Cost | [Glass Sheets](../wiki/Materials#glass-sheets) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Crowbar](../wiki/Tools#crowbars)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   | 10W               | 10W

| Placement       |            | | Dimensions |    |
|-----------------|------------|-|------------|----|
| Snapping        | Small Grid | | Length     | 1
| Rotation        | Any        | | Height     | 1
| Required Support| Wall       | | Width      | 1
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 2.5 2.5 0.0 vertex 2.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 2.5 0.0 vertex 2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 2.5 vertex 2.5 0.0 2.5 vertex 2.5 2.5 2.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 2.5 vertex 2.5 2.5 2.5 vertex 0.0 2.5 2.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side (From Viewer)
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 2.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side (From Viewer)
    outer loop vertex 0.0 0.0 2.5 vertex 0.0 2.5 2.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side (From Viewer)
    outer loop vertex 2.5 0.0 0.0 vertex 2.5 2.5 0.0 vertex 2.5 0.0 2.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side (From Viewer)
    outer loop vertex 2.5 0.0 2.5 vertex 2.5 2.5 0.0 vertex 2.5 2.5 2.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Facing Viewer (Front)
    outer loop vertex 0.0 0.0 0.0 vertex 2.5 0.0 0.0 vertex 0.0 0.0 2.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Facing Viewer (Front)
    outer loop vertex 0.0 0.0 2.5 vertex 2.5 0.0 0.0 vertex 2.5 0.0 2.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Back
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 2.5 vertex 2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Back
    outer loop vertex 0.0 2.5 2.5 vertex 2.5 2.5 2.5 vertex 2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power In Indicator
    outer loop vertex 2.5 1.25 -2.5 vertex 1.25 1.25 0 vertex 0 1.25 -2.5 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#Open)                          | bool   | 0          | 1          | ✔    | ✔    | 
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                    | int    |            |            | ✔    | ❌   | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | -1         | 50         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 235638270  | 235638270  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

|Slot| Name |  [Class](../wiki/Item-Classes)| Icon |_______|Slot| Name |  [Class](../wiki/Item-Classes)| Icon |
| --- | --- | --- | --- |---| --- | --- | --- | ---|
| 0  |Circuit Board|[Circuit Board](../wiki/Circuit-Boards)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Circuit%20Board%2070x70.png)|| 1  |Data Disk|[Data Disk](../wiki/Tools#data-disk)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ✔    | ❌   | 0,1
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ✔    | ❌   | 0,1
| [Quantity](../wiki/Logic-Types#quantity)               | int    | 0          | 1          | ✔    | ❌   | 0,1
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ✔    | ❌   | 0,1
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)| int    | 0          | 34         | ✔    | ❌   | 0,1
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         | int    | 0          | 1          | ✔    | ❌   | 0,1
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ✔    | ❌   | 0,1
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7| ✔    | ❌   | 0,1

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Console Dual)

> This [Norsec-designed](../wiki/Factions#norsec) control box manages devices such as the [Active Vent](../wiki/Gas-Vents#structure-active-vent), [Gas Sensor](../wiki/Sensors#structure-gas-sensor), [Composite Door](../wiki/Doors#Structure-Composite-Door) and others, depending on which [circuitboard](../wiki/Circuit-Boards) is inserted into the unit. It has separate data and power ports.
>
> A completed console displays all devices connected to the current power network. Any devices not related to the installed circuitboard will be greyed-out and inoperable. Consoles are locked once a [Data Disk](../wiki/Tools#data-disk) is removed.

* The image on the screen will automatically rotate to be right side up, When the console is placed sideways or upside down.
* The selected [Circuit Board](../wiki/Circuit-Boards) is added under the glass panel.
  * The panel must therefore be removed with a [crowbar](../wiki/Tools#crowbars), to gain access.
* To change the settings, a [data disk](../wiki/Tools#data-disk) must be inserted into the slot.

| Console Dual|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Console/StructureConsoleDual.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -722284333
| Prefab Name | StructureConsoleDual
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA  | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Consoles)](#kit-consoles) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Cost | [Glass Sheets](../wiki/Materials#glass-sheets) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Crowbar](../wiki/Tools#crowbars)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   | 10W               | 10W

| Placement       |            | | Dimensions |    |
|-----------------|------------|-|------------|----|
| Snapping        | Small Grid | | Length     | 1
| Rotation        | Any        | | Height     | 1
| Required Support| Wall       | | Width      | 1
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 2.5 2.5 0.0 vertex 2.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 2.5 0.0 vertex 2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 2.5 vertex 2.5 0.0 2.5 vertex 2.5 2.5 2.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 2.5 vertex 2.5 2.5 2.5 vertex 0.0 2.5 2.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side (From Viewer)
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 2.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side (From Viewer)
    outer loop vertex 0.0 0.0 2.5 vertex 0.0 2.5 2.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side (From Viewer)
    outer loop vertex 2.5 0.0 0.0 vertex 2.5 2.5 0.0 vertex 2.5 0.0 2.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side (From Viewer)
    outer loop vertex 2.5 0.0 2.5 vertex 2.5 2.5 0.0 vertex 2.5 2.5 2.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Facing Viewer (Front)
    outer loop vertex 0.0 0.0 0.0 vertex 2.5 0.0 0.0 vertex 0.0 0.0 2.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Facing Viewer (Front)
    outer loop vertex 0.0 0.0 2.5 vertex 2.5 0.0 0.0 vertex 2.5 0.0 2.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Back
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 2.5 vertex 2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Back
    outer loop vertex 0.0 2.5 2.5 vertex 2.5 2.5 2.5 vertex 2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power In Indicator
    outer loop vertex 2.5 1.25 -2.5 vertex 1.25 1.25 0 vertex 0 1.25 -2.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex 1.25 1.25 2.5 vertex 2.5 1.25 3.75 vertex 0 1.25 3.75 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#Open)                          | bool   | 0          | 1          | ✔    | ✔    | 
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                    | int    |            |            | ✔    | ❌   | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | -1         | 50         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -722284333 | -722284333 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

|Slot| Name |  [Class](../wiki/Item-Classes)| Icon |_______|Slot| Name |  [Class](../wiki/Item-Classes)| Icon |
| --- | --- | --- | --- |---| --- | --- | --- | --- |
| 0  |Circuit Board|[Circuit Board](../wiki/Circuit-Boards)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Circuit%20Board%2070x70.png)|| 1  |Data Disk|[Data Disk](../wiki/Tools#data-disk)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ✔    | ❌   | 0,1
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ✔    | ❌   | 0,1
| [Quantity](../wiki/Logic-Types#quantity)               | int    | 0          | 1          | ✔    | ❌   | 0,1
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ✔    | ❌   | 0,1
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)| int    | 0          | 34         | ✔    | ❌   | 0,1
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         | int    | 0          | 1          | ✔    | ❌   | 0,1
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ✔    | ❌   | 0,1
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7| ✔    | ❌   | 0,1

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data                    | 0
| Power                   | 1

------------------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Console Monitor)

> This [Norsec-designed](../wiki/Factions#norsec) control box manages devices such as the [Active Vent](../wiki/Gas-Vents#structure-active-vent), [Passive Vent](../wiki/Gas-Vents#structure-passive-vent), [Gas Sensor](../wiki/Sensors#structure-gas-sensor), [~~Security Camera~~]() and [Composite Door](../wiki/Doors#Structure-Composite-Door), depending on which [circuitboard](../wiki/Circuit-Boards) is inserted into the unit. It has a shared data/power port, and a charming sloped interface.
>
> A completed console displays all devices connected to the current power network. Any devices not related to the installed circuitboard will be greyed-out and inoperable. Consoles are locked once a [Data Disk](../wiki/Tools#data-disk) is removed.

* The image on the screen will automatically rotate to be right side up, When the console is placed sideways or upside down.
* The selected [Circuit Board](../wiki/Circuit-Boards) is added under the glass panel.
  * The panel must therefore be removed with a [crowbar](../wiki/Tools#crowbars), to gain access.
* To change the settings, a [data disk](../wiki/Tools#data-disk) must be inserted into the slot.

| Console Monitor|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Console/StructureConsoleMonitor.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 801677497
| Prefab Name | StructureConsoleMonitor
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA  |  <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Consoles)](#kit-consoles) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Cost | [Glass Sheets](../wiki/Materials#glass-sheets) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Crowbar](../wiki/Tools#crowbars)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   | 10W               | 10W

| Placement       |            | | Dimensions |    |
|-----------------|------------|-|------------|----|
| Snapping        | Small Grid | | Length     | 1
| Rotation        | Any        | | Height     | 1
| Required Support| Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#Open)                          | bool   | 0          | 1          | ✔    | ✔    | 
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                    | int    |            |            | ✔    | ❌   | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | -1         | 50         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 801677497  | 801677497  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

|Slot| Name |  [Class](../wiki/Item-Classes)| Icon |_______|Slot| Name |  [Class](../wiki/Item-Classes)| Icon |
| --- | --- | --- | --- |---| --- | --- | --- | --- |
| 0  |Circuit Board|[Circuit Board](../wiki/Circuit-Boards)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Circuit%20Board%2070x70.png)|| 1  |Data Disk|[Data Disk](../wiki/Tools#data-disk)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ✔    | ❌   | 0,1
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ✔    | ❌   | 0,1
| [Quantity](../wiki/Logic-Types#quantity)               | int    | 0          | 1          | ✔    | ❌   | 0,1
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ✔    | ❌   | 0,1
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)| int    | 0          | 34         | ✔    | ❌   | 0,1
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         | int    | 0          | 1          | ✔    | ❌   | 0,1
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ✔    | ❌   | 0,1
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7| ✔    | ❌   | 0,1

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------------------------

## Structure (LED Display (Small))

| LED Display (Small) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Console/StructureConsoleLED5.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -815193061
| Prefab Name | StructureConsoleLED5
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃ | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Consoles)](#kit-consoles) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   | 10W               | 10W

| Placement       |            | | Dimensions |    |
|-----------------|------------|-|------------|----|
| Snapping        | Small Grid | | Length     | 1
| Rotation        | Any        | | Height     | 1
| Required Support| Wall       | | Width      | 1
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 2.5 2.5 0.0 vertex 2.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 2.5 0.0 vertex 2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 2.5 vertex 2.5 0.0 2.5 vertex 2.5 2.5 2.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 2.5 vertex 2.5 2.5 2.5 vertex 0.0 2.5 2.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side (From Viewer)
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 2.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side (From Viewer)
    outer loop vertex 0.0 0.0 2.5 vertex 0.0 2.5 2.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side (From Viewer)
    outer loop vertex 2.5 0.0 0.0 vertex 2.5 2.5 0.0 vertex 2.5 0.0 2.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side (From Viewer)
    outer loop vertex 2.5 0.0 2.5 vertex 2.5 2.5 0.0 vertex 2.5 2.5 2.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Facing Viewer (Front)
    outer loop vertex 0.0 0.0 0.0 vertex 2.5 0.0 0.0 vertex 0.0 0.0 2.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Facing Viewer (Front)
    outer loop vertex 0.0 0.0 2.5 vertex 2.5 0.0 0.0 vertex 2.5 0.0 2.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Back
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 2.5 vertex 2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Back
    outer loop vertex 0.0 2.5 2.5 vertex 2.5 2.5 2.5 vertex 2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power In Indicator
    outer loop vertex 2.5 1.25 -2.5 vertex 1.25 1.25 0 vertex 0 1.25 -2.5 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                          | int    | 0          | 2          | ✔    | ✔    | Unit selection.
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                    | float  |            |            | ✔    | ✔    | Display value.
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | -1         | 50         | ✔    | ❌   |
| [Color](../wiki/Logic-Types#Color)                        | int    | 0          | 11         | ✔    | ✔    | Text color.
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -815193061 | -815193061 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- |----------------|
| 0    | Default  | Displays the raw value of [Setting](../wiki/Logic-Types#Setting).
| 1    | Percent  | A value of "1" is displayed as "100%", "0" as "0%" and "2" as "200%".
| 2    | Power    | Displays the value as [Watts](), "100" is displayed as "100W" and "1000" as "1kW".

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------------------------

## Structure (LED Display (Medium))

| LED Display (Medium) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Console/StructureConsoleLED1x2.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -53151617
| Prefab Name | StructureConsoleLED1x2
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃ | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Consoles)](#kit-consoles) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   | 10W               | 10W

| Placement       |            | | Dimensions |    |
|-----------------|------------|-|------------|----|
| Snapping        | Small Grid | | Length     | 1
| Rotation        | Any        | | Height     | 1
| Required Support| Wall       | | Width      | 2

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                          | int    | 0          | 2          | ✔    | ✔    | Unit selection.
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                    | float  |            |            | ✔    | ✔    | Display value.
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | -1         | 50         | ✔    | ❌   |
| [Color](../wiki/Logic-Types#Color)                        | int    | 0          | 11         | ✔    | ✔    | Text color.
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -53151617  | -53151617  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- |----------------|
| 0    | Default  | Displays the raw value of [Setting](../wiki/Logic-Types#Setting).
| 1    | Percent  | A value of "1" is displayed as "100%", "0" as "0%" and "2" as "200%".
| 2    | Power    | Displays the value as [Watts](), "100" is displayed as "100W" and "1000" as "1kW".

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------------------------

## Structure (LED Display (Large))

| LED Display (Large) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Console/StructureConsoleLED1x3.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -1949054743
| Prefab Name | StructureConsoleLED1x3
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃ | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Consoles)](#kit-consoles) | 3
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   | 10W               | 10W

| Placement       |            | | Dimensions |    |
|-----------------|------------|-|------------|----|
| Snapping        | Small Grid | | Length     | 1
| Rotation        | Any        | | Height     | 1
| Required Support| Wall       | | Width      | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                          | int    | 0          | 2          | ✔    | ✔    | Unit selection.
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                    | float  |            |            | ✔    | ✔    | Display value.
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | float  | -1         | 50         | ✔    | ❌   |
| [Color](../wiki/Logic-Types#Color)                        | int    | 0          | 11         | ✔    | ✔    | Text color.
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -1949054743| -1949054743| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)            | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- |----------------|
| 0    | Default  | Displays the raw value of [Setting](../wiki/Logic-Types#Setting).
| 1    | Percent  | A value of "1" is displayed as "100%", "0" as "0%" and "2" as "200%".
| 2    | Power    | Displays the value as [Watts](), "100" is displayed as "100W" and "1000" as "1kW".

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------------------------
* [Home](../wiki)
* [Computers](../wiki/Computers#computers)
  * [Kit (Computer)](../wiki/Computers#kit-computer)
    * [Structure (Computer)](../wiki/Computers#structure-computer)
  * [Laptop](../wiki/Computers#laptop)
* [Motherboards](../wiki/Computers#motherboards)
  * [Communications Motherboard](../wiki/Computers#communications-motherboard)
  * [Sorter Motherboard](../wiki/Computers#sorter-motherboard)
  * [IC Editor Motherboard](../wiki/Computers#ic-editor-motherboard)
  * [Logic Motherboard](../wiki/Computers#logic-motherboard)

---------------------------------------------------------------------------------------------------------------------------

# Computers

---------------------------------------------------------------------------------------------------------------------------

## Kit (Computer)
| Kit (Computer) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/ItemKitComputer.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ | 
|Prefab Hash| 1990225489
|Prefab Name| ItemKitComputer
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 |
[Class](../wiki/Item-Classes#item-classes) | None | 0
[SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T1.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T2.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time  |
| Energy| 100 | 
| Iron  | 5g | 5g |
| Gold  | 5g | 5g |
| Copper| 10g | 10g |

---------------------------------------------------------------------------------------------------------------------------

### Structure (Computer)

|Computer|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Computer.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -626563514
|Prefab Name| StructureComputer
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Computer)](#kit-computer) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|Upgrade Tool | [Screwdriver]()
|.............................................................| .........................| .........................
|Deconstruction Tool| [Screwdriver]()
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 200W              | 200W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Horizontal Only|| Height  | 3
|Required Support| None|| Width | 2
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop
      vertex 0.0 0.0 0.0
      vertex 5 2.5 0.0
      vertex 5 0.0 0.0
    endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop
      vertex 0.0 0.0 0.0
      vertex 0.0 2.5 0.0
      vertex 5 2.5 0.0
    endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop
      vertex 0.0 0.0 7.5
      vertex 5 0.0 7.5
      vertex 5 2.5 7.5
    endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop
      vertex 0.0 0.0 7.5
      vertex 5 2.5 7.5
      vertex 0.0 2.5 7.5
    endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop
      vertex 0.0 0.0 0.0
      vertex 0.0 0.0 7.5
      vertex 0.0 2.5 0.0
    endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop
      vertex 0.0 0.0 7.5
      vertex 0.0 2.5 7.5
      vertex 0.0 2.5 0.0
    endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop
      vertex 5 0.0 0.0
      vertex 5 2.5 0.0
      vertex 5 0.0 7.5
    endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop
      vertex 5 0.0 7.5
      vertex 5 2.5 0.0
      vertex 5 2.5 7.5 
    endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop
      vertex 0.0 0.0 0.0
      vertex 5 0.0 0.0
      vertex 0.0 0.0 7.5 
    endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop
      vertex 0.0 0.0 7.5 
      vertex 5 0.0 0.0
      vertex 5 0.0 7.5 
    endloop
  endfacet
facet normal 0.0 1.0 0.0 // Side 4, OK
  outer loop
    vertex 0.0 2.5 0.0
    vertex 0.0 2.5 7.5
    vertex 5 2.5 0.0
  endloop
endfacet
facet normal 0.0 1.0 0.0 // Side 4, OK
  outer loop
    vertex 0.0 2.5 7.5
    vertex 5 2.5 7.5
    vertex 5 2.5 0.0
  endloop
endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop
      vertex 5 -2.5 1.25 vertex  3.75 0 1.25 vertex 2.5 -2.5 1.25
    endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop
      vertex  1.25 -1.5 1.25 vertex 2.5 0 1.25 vertex 0 0 1.25
    endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Open                   | bool   | 0          | 1          | ✔    | ✔    | Motherboard tray state
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| Lock                   | bool   | 0          | 1          | ✔    | ✔    |
| On                     | bool   | 0          | 1          | ✔    | ✔    | 
| RequiredPower          | int    | -1         | 200        | ✔    | ❌   |
| PrefabHash             | int    | -626563514 | -626563514 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Data Disk|Data Disk| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)
| 1  |Data Disk|Data Disk| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)
| 2  |Motherboard|[Motherboard](../wiki/Computers#motherboards)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Motherboard%2070x70.png)

|Connections|          |
|-----------|----------|
| Data      | 0
| Power     | 1

---------------------------------------------------------------------------------------------------------------------------

## Laptop
| Laptop | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Tools/Laptop.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | 
|Prefab Hash| 141535121
|Prefab Name| ItemLaptop
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
[Class](../wiki/Item-Classes#item-classes) | [Tool](../wiki/Tools) |17
[SortingClass](../wiki/Item-Classes#sorting-classes) | [Tools](../wiki/Tools) |2
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In  | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T2.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time  |
| Energy| 1500 | 
| Gold  | 12g | 
| Copper| 5.5g| 
| Steel| 2g| 
| Electrum| 5g| 
| Solder| 5g| 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| PressureExternal       | float  | 0          |            | ✔    | ❌   |
| On                     | bool   | 0          | 1          | ✔    | ✔    |
| TemperatureExternal    | float  | 0          |            | ✔    | ❌   |
| PositionX              | float  |            |            | ✔    | ❌   |
| PositionY              | float  |            |            | ✔    | ❌   |
| PositionZ              | float  |            |            | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Programmable Chip|[Programmable Chip](../wiki/Programmable-Chips)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Programmable%20Chip%2070x70.png)
| 1  |Battery|[Battery](../wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)
| 2  |Motherboard|[Motherboard](../wiki/Computers#motherboards)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Motherboard%2070x70.png)

| Logic Slots                   | Type   | Min        | Max        | Read | Write |Slots                        
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- | 
| Occupied                      | bool   | 0          | 1          | ✔    | ❌   | 0,1,2
| OccupantHash                  | int    |            |            | ✔    | ❌   | 0,1,2
| Quantity                      |        | 0          |            | ✔    | ❌   | 0,1,2
| Damage                        | float  | 0          | 1          | ✔    | ❌   | 0,1,2
| Charge                        | int    | 0          |            | ✔    | ❌   | 1
| ChargeRatio                   | float  | 0          | 1          | ✔    | ❌   | 1
| Class [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0,1,2
| MaxQuantity                   |        | 0          |            | ✔    | ❌   | 0,1,2

---------------------------------------------------------------------------------------------------------------------------

# Motherboards

---------------------------------------------------------------------------------------------------------------------------------

## Communications Motherboard

* <details><summary>Expand to show UI.</summary>   

  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/Comms.png)

|Communications Motherboard|||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Motherboard.png)| | 
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
|Prefab Hash| -337075633
|Prefab Name| MotherboardComms
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  [Motherboard](../wiki/Computers/#motherboards) | 6
| [SortingClass](../wiki/Item-Classes#sorting-classes) |  Default|0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300  -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T1.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T2.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | 
| Energy| 10 | 
| Gold | 5g | 5g |
| Copper | 5g | 5g |
| Silver | 5g | 5g |
| Electrum| 2g | 2g |

---------------------------------------------------------------------------------------------------------------------------------

## Sorter Motherboard

* <details><summary>Expand to show UI.</summary>   

  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/Sorter.png)

|Sorter Motherboard|||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Motherboard.png)| | 
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
|Prefab Hash| -1908268220
|Prefab Name| MotherboardSorter
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  [Motherboard](../wiki/Computers/#motherboards) | 6
| [SortingClass](../wiki/Item-Classes#sorting-classes) |  Default|0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300  -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T1.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T2.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | 
| Energy| 10 | 
| Gold | 5g | 5g |
| Silver | 5g | 5g |

---------------------------------------------------------------------------------------------------------------------------------

## IC Editor Motherboard
> When placed in a [Computer](#structure-computer), the IC Editor allows players to write and edit IC code, which can then be uploaded to a [Integrated Circuit (IC10)](../wiki/Programmable-Chips#integrated-circuit-ic10) if housed in an [IC Housing]().

|IC Editor Motherboard|||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Motherboard.png)| | 
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
|Prefab Hash| -161107071
|Prefab Name| MotherboardProgrammableChip
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  [Motherboard](../wiki/Computers/#motherboards) |6 
| [SortingClass](../wiki/Item-Classes#sorting-classes) |  Default |0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃| <!-- 300  -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T1.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T2.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | 
| Energy| 10 | 
| Gold | 5g | 5g |
| Copper| 5g | 5g |

---------------------------------------------------------------------------------------------------------------------------------

## Logic Motherboard
|Logic Motherboard|||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Motherboard.png)| | 
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
|Prefab Hash| 502555944
|Prefab Name| MotherboardLogic
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  [Motherboard](../wiki/Computers/#motherboards) | 6
| [SortingClass](../wiki/Item-Classes#sorting-classes) |  Default |0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | NA |
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!-- 300  -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T1.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T2.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | 
| Energy| 10 | 
| Gold | 5g | 5g |
| Copper| 5g | 5g |

---------------------------------------------------------------------------------------------------------------------------------
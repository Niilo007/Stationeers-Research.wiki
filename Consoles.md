* [Home](../wiki)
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

| Kit (Consoles) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Consoles/ItemKitConsole.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Prefab Hash | -1241851179
| Prefab Name | ItemKitConsole
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 | ||
| [Class](../wiki/Item-Classes) | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 700℃ |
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

* <details><summary>TBA</summary>    

|Console |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Consoles/Console.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| 235638270
|Prefab Name| StructureConsole
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA  |  <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Consoles)](#kit-consoles) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|Upgrade Cost | [Glass Sheets](../wiki/Materials#glass-sheets) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Crowbar](../wiki/Tools#crowbars)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop
      vertex 0.0 0.0 0.0 vertex 2.5 2.5 0.0 vertex 2.5 0.0 0.0
    endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop
      vertex 0.0 0.0 0.0 vertex 0.0 2.5 0.0 vertex 2.5 2.5 0.0
    endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop
      vertex 0.0 0.0 2.5 vertex 2.5 0.0 2.5 vertex 2.5 2.5 2.5
    endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop
      vertex 0.0 0.0 2.5 vertex 2.5 2.5 2.5 vertex 0.0 2.5 2.5
    endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side (From Viewer)
    outer loop
      vertex 0.0 0.0 0.0 vertex 0.0 0.0 2.5 vertex 0.0 2.5 0.0
    endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side (From Viewer)
    outer loop
      vertex 0.0 0.0 2.5 vertex 0.0 2.5 2.5 vertex 0.0 2.5 0.0
    endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side (From Viewer)
    outer loop
      vertex 2.5 0.0 0.0 vertex 2.5 2.5 0.0 vertex 2.5 0.0 2.5 
    endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side (From Viewer)
    outer loop
      vertex 2.5 0.0 2.5 vertex 2.5 2.5 0.0 vertex 2.5 2.5 2.5
    endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Facing Viewer (Front)
    outer loop
      vertex 0.0 0.0 0.0 vertex 2.5 0.0 0.0 vertex 0.0 0.0 2.5
    endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Facing Viewer (Front)
    outer loop
      vertex 0.0 0.0 2.5 vertex 2.5 0.0 0.0 vertex 2.5 0.0 2.5
    endloop
  endfacet
facet normal 0.0 1.0 0.0 // Back
  outer loop
    vertex 0.0 2.5 0.0 vertex 0.0 2.5 2.5 vertex 2.5 2.5 0.0
  endloop
endfacet
facet normal 0.0 1.0 0.0 // Back
  outer loop
    vertex 0.0 2.5 2.5 vertex 2.5 2.5 2.5 vertex 2.5 2.5 0.0
  endloop
endfacet
  facet normal 0.0 0.0 -1.0 //Power In Indicator
    outer loop
      vertex 2.5 1.25 -2.5 vertex 1.25 1.25 0 vertex 0 1.25 -2.5
    endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Open                   | bool   | 0          | 1          | ✔    | ✔    | 
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| Setting                | int    |            |            | ✔    | ❌   | 
| [On](../wiki/Logic-Types#on)                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)|     | -1|         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)             | int    | 235638270| 235638270| ✔    | ❌   |
| ReferenceId            | int    |            |            | ✔    | ❌   |

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Circuit Board|[Circuit Board](../wiki/Circuit-Boards)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Circuit%20Board%2070x70.png)
| 1  |Data Disk|Data Disk| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)

| Logic Slots                   | Type   | Min        | Max        | Read | Write |Slots                        
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- | 

|Connections              |          |
|-------------------------|----------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Console Dual)

* <details><summary>TBA</summary>    

|Console Dual|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Consoles/ConsoleDual.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -722284333
|Prefab Name| StructureConsoleDual
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA  |  <!-- ℃-->
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Consoles)](#kit-consoles) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|Upgrade Cost | [Glass Sheets](../wiki/Materials#glass-sheets) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Crowbar](../wiki/Tools#crowbars)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1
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
    outer loop vertex 2.5 0.0 0.0 vertex 2.5 2.5 0.0 vertex 2.5 0.0 2.5  endloop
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
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Open                   | bool   | 0          | 1          | ✔    | ✔    | 
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| Setting                | int    |            |            | ✔    | ❌    | 
| [On](../wiki/Logic-Types#on)                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)|     | -1|         | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)             | int    | -722284333| -722284333| ✔    | ❌   |
| ReferenceId            | int    |            |            | ✔    | ❌   |

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Circuit Board|[Circuit Board](../wiki/Circuit-Boards)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Circuit%20Board%2070x70.png)
| 1  |Data Disk|Data Disk| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)

| Logic Slots                   | Type   | Min        | Max        | Read | Write |Slots                        
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- | 

|Connections              |          |
|-------------------------|----------|
| Data                    | 0
| Power                   | 1

------------------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Console Monitor)

------------------------------------------------------------------------------------------------------------------------------------------------------

## Structure (LED Display (Small))

------------------------------------------------------------------------------------------------------------------------------------------------------

## Structure (LED Display (Medium))

------------------------------------------------------------------------------------------------------------------------------------------------------

## Structure (LED Display (Large))

------------------------------------------------------------------------------------------------------------------------------------------------------
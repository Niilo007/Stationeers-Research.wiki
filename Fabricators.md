* [Home](../wiki)
* [Appliances](../wiki/Appliances)
* [Furnaces](../wiki/Furnaces#Furnaces)
* [Fabricators](../wiki/Fabricators#fabricators)
  * [Kit (Autolathe)](../wiki/Fabricators#kit-autolathe)
    * [Structure (Autolathe)](../wiki/Fabricators#structure-autolathe)
  * [Kit (Hydraulic Pipe Bender)](../wiki/Fabricators#kit-hydraulic-pipe-bender)
    * [Structure (Hydraulic Pipe Bender)](../wiki/Fabricators#structure-hydraulic-pipe-bender)
  * [Kit (Electronics Printer)](../wiki/Fabricators#kit-electronics-printer)
    * [Structure (Electronics Printer)](../wiki/Fabricators#structure-electronics-printer)
  * [Kit (Tool Manufactory)](../wiki/Fabricators#kit-tool-manufactory)
    * [Structure (Tool Manufactory)](../wiki/Fabricators#structure-tool-manufactory)
  * [Kit (Security Printer)](../wiki/Fabricators#kit-security-printer)
    * [Structure (Security Printer)](../wiki/Fabricators#structure-security-printer)
  * [Kit (Automated Oven)](../wiki/Fabricators#kit-Automated-Oven)
    * [Structure (Automated Oven)](../wiki/Fabricators#structure-Automated-Oven)
  * [Kit (Advanced Packaging Machine)](../wiki/Fabricators#kit-Advanced-Packaging-Machine)
    * [Structure (Advanced Packaging Machine)](../wiki/Fabricators#structure-Advanced-Packaging-Machine)

---------------------------------------------------------------------------------------------------------------------------

# Fabricators

---------------------------------------------------------------------------------------------------------------------------

## Kit (Autolathe)
| Kit (Autolathe) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/ItemKitAutolathe.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ | 
| Prefab Hash| -1753893214
| Prefab Name| ItemKitAutolathe
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Autolathe](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)
| Time                                       |      | 
| Energy                                     | 5000 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 20g  | 20g
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 2g   | 2g
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 10g  | 10g

---------------------------------------------------------------------------------------------------------------------------

### Structure (Autolathe)

> The foundation of most [Stationeer](../wiki/Factions#stationeers) fabrication systems, the [ExMin](../wiki/Factions#exmin) autolathe is a multi-axis molecular compositional system. Its complexity demands considerable time to assemble, but it remains an indispensable creation tool. Upgrade the device using a [Autolathe Printer Mod]() for additional recipes and faster processing speeds.

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHigh.png)|
|:---:|
|**Ignition Source!**|

| Autolathe|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Prefab Hash | 336213101
| Prefab Name | StructureAutolathe
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature ´                         | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Autolathe)](#kit-autolathe) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Iron Sheets](../wiki/Materials#iron-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)
| Upgrade Cost | [Cable Coil](../wiki/Cables#cable-coil) | 4
|.............................................................| .........................| .........................
| Deconstruction Tool| [Wire Cutters](../wiki/Tools#Wire-Cutters)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 2
|.............................................................| .........................| .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)
| Upgrade Tool | [Screwdriver](../wiki/Tools#Screw-Drivers)
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool | [Screwdriver](../wiki/Tools#Screw-Drivers)
| Upgrade Cost | [Autolathe Printer Mod]() | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 2
|Rotation| Horizontal Only|| Height  | 2
|Required Support| Frame || Width | 3
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 5 0.0 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 5 vertex 7.5 0.0 5 vertex 7.5 5 5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 5 vertex 7.5 5 5 vertex 0.0 5 5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 5 vertex 0.0 5 5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 7.5 0.0 5 vertex 7.5 5 0.0 vertex 7.5 5 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 5 0.0 vertex 0.0 5 5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 5 5 vertex 7.5 5 5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 7.5 -2.5 1.25 vertex 6.25 0 1.25 vertex 5 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex  1.25 -1.5 1.25 vertex 2.5 0 1.25 vertex 0 0 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute Out Indicator
    outer loop vertex 9 1.25 3.75 vertex 7.5 2.5 3.75 vertex 7.5 0 3.75 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute In Indicator
    outer loop vertex 0 3.75 3.75 vertex -1.5 5 3.75 vertex -1.5 2.5 3.75 endloop
  endfacet
endsolid
```
</details>

| Versions | [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)
| Creation | 1 |  1
| Energy Cost | 1| 5
| Material Cost|1|1
| Build Time|1|0.66

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type     | Min       | Max         | Read | Write | Device Specific Behaviours|
| ---------------------------------------------------------------------- | ------ | ----------- | ----------- | ---- | ----- | ------------------ |
| [Power](../wiki/Logic-Types#power)                                    | bool   | 0           | 1           | ✔    | ❌   |
| [Open](../wiki/Logic-Types#open)                                      | bool   | 0           | 1           | ✔    | ✔    | Ingot eject lever|
| [Error](../wiki/Logic-Types#error)                                    | bool   | 0           | 1           | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                              | bool   | 0           | 1           | ✔    | ✔    | Printing state|
| [Lock](../wiki/Logic-Types#lock)                                      | bool   | 0           | 1           | ✔    | ✔    |
| [Reagents](../wiki/Logic-Types#reagents)                              |        |             |             | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                                          | bool   | 0           | 1           | ✔    | ✔    |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                    | int    | -1          |             | ✔    | ❌   |
| [RecipeHash](../wiki/Logic-Types#recipehash)                          | int    |             |             | ✔    | ✔    |
| [CompletionRatio](../wiki/Logic-Types#completionratio)                | float  | 0           | 1           | ✔    | ❌   |
| [ClearMemory](../wiki/Logic-Types#clearmemory)                        | bool   | 0           |             | ❌   | ✔    |
| [ExportCount](../wiki/Logic-Types#exportcount)                        | int    | 0           |             | ✔    | ❌   |
| [ImportCount](../wiki/Logic-Types#importcount)                        | int    | 0           |             | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | 336213101   | 336213101   | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ✔    | ❌   |

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0  |Import|Ingot||| 1  |Export|None|

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Chute Input             | 0
| Chute Output            | 1
| Data                    | 2
| Power                   | 3

---------------------------------------------------------------------------------------------------------------------------

## Kit (Hydraulic Pipe Bender)
| Kit (Hydraulic Pipe Bender) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/ItemKitHydraulicPipeBender.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Prefab Hash | -2098556089
| Prefab Name | ItemKitHydraulicPipeBender
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Autolathe](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)
| Time  |  | 
| Energy| 5000 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)|20g|20g
| [Gold `Au`](../wiki/Reagents#gold-au-)|2g|2g
| [Copper `Cu`](../wiki/Reagents#copper-cu-) |10g|10g

---------------------------------------------------------------------------------------------------------------------------

### Structure (Hydraulic Pipe Bender)

> A go-to tool for all your atmospheric and plumbing needs, the [ExMin](../wiki/Factions#exmin) Atmoprinter will create everything from [pipes](../wiki/Pipes), [pumps](../wiki/Pumps) and [tanks](), to [vents](../wiki/Gas-Vents) and [filters](), ensuring your survival in any environment. Upgrade the Atmoprinter using a [Pipe Bender Mod]() for additional recipes and faster processing speeds.

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHigh.png)|
|:---:|
|**Ignition Source!**|

| Hydraulic Pipe Bender|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
| Prefab Hash| -1888248335
| Prefab Name| StructureHydraulicPipeBender
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Hydraulic Pipe Bender)](#kit-hydraulic-pipe-bender) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Iron Sheets](../wiki/Materials#iron-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)
| Upgrade Cost | [Cable Coil](../wiki/Cables#cable-coil) | 4
|.............................................................| .........................| .........................
| Deconstruction Tool| [Wire Cutters](../wiki/Tools#Wire-Cutters)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 2
|.............................................................| .........................| .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)
| Upgrade Tool | [Screwdriver](../wiki/Tools#Screw-Drivers)
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool | [Screwdriver](../wiki/Tools#Screw-Drivers)
| Upgrade Cost | [Pipe Bender Mod]() | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 2
|Rotation| Horizontal Only|| Height  | 2
|Required Support| Frame || Width | 3
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 5 0.0 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 5 vertex 7.5 0.0 5 vertex 7.5 5 5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 5 vertex 7.5 5 5 vertex 0.0 5 5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 5 vertex 0.0 5 5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 7.5 0.0 5 vertex 7.5 5 0.0 vertex 7.5 5 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 5 0.0 vertex 0.0 5 5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 5 5 vertex 7.5 5 5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 7.5 -2.5 1.25 vertex 6.25 0 1.25 vertex 5 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex  1.25 -1.5 1.25 vertex 2.5 0 1.25 vertex 0 0 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute Out Indicator
    outer loop vertex 9 1.25 3.75 vertex 7.5 2.5 3.75 vertex 7.5 0 3.75 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute In Indicator
    outer loop vertex 0 3.75 3.75 vertex -1.5 5 3.75 vertex -1.5 2.5 3.75 endloop
  endfacet
endsolid
```
</details>

| Versions | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Creation | 1 |  1
| Energy Cost | 1| 5
| Material Cost|1|1
| Build Time|1|0.66

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                              | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#open)                           | bool   | 0          | 1          | ✔    | ✔    | Ingot eject lever
| [Error](../wiki/Logic-Types#error)                         | bool   | 0          | 1          | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                       | bool   | 0          | 1          | ✔    | ✔    | Printing state
| [Lock](../wiki/Logic-Types#lock)                           | bool   | 0          | 1          | ✔    | ✔    |
| [Reagents](../wiki/Logic-Types#reagents)                     |        |            |            | ✔    | ❌   | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)          | int    | -1         |            | ✔    | ❌   |
| [RecipeHash](../wiki/Logic-Types#recipehash)             | int    |            |            | ✔    | ✔    |
| [CompletionRatio](../wiki/Logic-Types#completionratio)        | float  | 0          | 1          | ✔    | ❌   | 
| [ClearMemory](../wiki/Logic-Types#clearmemory)            | bool   | 0          |            | ❌   | ✔    | 
| [ExportCount](../wiki/Logic-Types#exportcount)            | int    | 0          |            | ✔    | ❌   | 
| [ImportCount](../wiki/Logic-Types#importcount)            | int    | 0          |            | ✔    | ❌   | 
| [PrefabHash](../wiki/Logic-Types#prefabhash)             | int    | -1888248335| -1888248335| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0  |Import|Ingot||| 1  |Export|None|

| Connections             | Port     | Description           |
|-------------------------|----------|-----------------------|
| Chute Input             | 0
| Chute Output            | 1
| Data                    | 2
| Power                   | 3

---------------------------------------------------------------------------------------------------------------------------

## Kit (Electronics Printer)
| Kit (Electronics Printer) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/ItemKitElectronicsPrinter.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ | 
| Prefab Hash| -1181922382
| Prefab Name| ItemKitElectronicsPrinter
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Autolathe](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)
| Time  |  | 
| Energy| 5000 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)|20g|20g
| [Gold `Au`](../wiki/Reagents#gold-au-)|2g|2g
| [Copper `Cu`](../wiki/Reagents#copper-cu-) |10g|10g

---------------------------------------------------------------------------------------------------------------------------

### Structure (Electronics Printer)

> The electronic printer will create any [electronic]() part you need. From [circuit boards](../wiki/Circuit-Boards) and electronic devices to [solar panels](../wiki/Generators#kit-Solar-Panel-Basic). The choice is yours. Upgrade the device using a [Electronic Printer Mod]() for additional recipes and faster processing speeds.

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHigh.png)|
|:---:|
|**Ignition Source!**|

| Electronics Printer|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
| Prefab Hash| 1307165496
| Prefab Name| StructureElectronicsPrinter
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Electronics Printer)](#kit-electronics-printer) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Iron Sheets](../wiki/Materials#iron-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)
| Upgrade Cost | [Cable Coil](../wiki/Cables#cable-coil) | 4
|.............................................................| .........................| .........................
| Deconstruction Tool| [Wire Cutters](../wiki/Tools#Wire-Cutters)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 2
|.............................................................| .........................| .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)
| Upgrade Tool | [Screwdriver](../wiki/Tools#Screw-Drivers)
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool | [Screwdriver](../wiki/Tools#Screw-Drivers)
| Upgrade Cost | [Electronic Printer Mod]() | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 2
|Rotation| Horizontal Only|| Height  | 2
|Required Support| Frame || Width | 3
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 5 0.0 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 5 vertex 7.5 0.0 5 vertex 7.5 5 5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 5 vertex 7.5 5 5 vertex 0.0 5 5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 5 vertex 0.0 5 5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 7.5 0.0 5 vertex 7.5 5 0.0 vertex 7.5 5 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 5 0.0 vertex 0.0 5 5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 5 5 vertex 7.5 5 5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 7.5 -2.5 1.25 vertex 6.25 0 1.25 vertex 5 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex  1.25 -1.5 1.25 vertex 2.5 0 1.25 vertex 0 0 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute Out Indicator
    outer loop vertex 9 1.25 3.75 vertex 7.5 2.5 3.75 vertex 7.5 0 3.75 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute In Indicator
    outer loop vertex 0 3.75 3.75 vertex -1.5 5 3.75 vertex -1.5 2.5 3.75 endloop
  endfacet
endsolid
```
</details>

| Versions | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer) |
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Creation | 1 |  1
| Energy Cost | 1| 5
| Material Cost|1|1
| Build Time|1|0.66

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                             | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#open)                             | bool   | 0          | 1          | ✔    | ✔    | Ingot eject lever
| [Error](../wiki/Logic-Types#error)                           | bool   | 0          | 1          | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                      | bool   | 0          | 1          | ✔    | ✔    | Printing state
| [Lock](../wiki/Logic-Types#lock)                            | bool   | 0          | 1          | ✔    | ✔    |
| [Reagents](../wiki/Logic-Types#reagents)                      |        |            |            | ✔    | ❌   | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)          | int    | -1         |            | ✔    | ❌   |
| [RecipeHash](../wiki/Logic-Types#recipehash)             | int    |            |            | ✔    | ✔    |
| [CompletionRatio](../wiki/Logic-Types#completionratio)        | float  | 0          | 1          | ✔    | ❌   | 
| [ClearMemory](../wiki/Logic-Types#clearmemory)            | bool   | 0          |            | ❌   | ✔    | 
| [ExportCount](../wiki/Logic-Types#exportcount)            | int    | 0          |            | ✔    | ❌   | 
| [ImportCount](../wiki/Logic-Types#importcount)            | int    | 0          |            | ✔    | ❌   | 
| [PrefabHash](../wiki/Logic-Types#prefabhash)             | int    | 1307165496 | 1307165496| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0  |Import|Ingot||| 1  |Export|None|

| Connections             | Port     | Description           |
|-------------------------|----------|-----------------------|
| Chute Input             | 0
| Chute Output            | 1
| Data                    | 2
| Power                   | 3

---------------------------------------------------------------------------------------------------------------------------

## Kit (Tool Manufactory)
| Kit (Tool Manufactory) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/ItemKitToolManufactory.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ | 
| Prefab Hash| 529137748
| Prefab Name| ItemKitToolManufactory
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Autolathe](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)
| Time  |  | 
| Energy| 1000| 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)|20g|20g
| [Copper `Cu`](../wiki/Reagents#copper-cu-) |10g|10g

---------------------------------------------------------------------------------------------------------------------------

### Structure (Tool Manufactory)

> No mission can be completed without the proper tools. The [Norsec](../wiki/Factions#norsec) ThuulDek manufactory can fabricate almost any [tool](../wiki/Tools) or hand-held device a [Stationeer](../wiki/Factions#stationeers) may need to complete their mission, as well as a variety of delightful paints.
>
> Upgrade the device using a [Tool Printer Mod]() for additional recipes and faster processing speeds

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHigh.png)|
|:-----:|
|**Ignition Source!**|

| Tool Manufactory|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState4.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
| Prefab Hash| -465741100
| Prefab Name| StructureToolManufactory
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Tool Manufactory)](#kit-tool-manufactory) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Iron Sheets](../wiki/Materials#iron-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)
| Upgrade Cost | [Cable Coil](../wiki/Cables#cable-coil) | 4
|.............................................................| .........................| .........................
| Deconstruction Tool| [Wire Cutters](../wiki/Tools#Wire-Cutters)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 2
|.............................................................| .........................| .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)
| Upgrade Tool | [Screwdriver](../wiki/Tools#Screw-Drivers)
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool | [Screwdriver](../wiki/Tools#Screw-Drivers)
| Upgrade Cost | [Tool Printer Mod]() | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 2
|Rotation| Horizontal Only|| Height  | 2
|Required Support| Frame || Width | 3
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 5 0.0 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 5 vertex 7.5 0.0 5 vertex 7.5 5 5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 5 vertex 7.5 5 5 vertex 0.0 5 5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 5 vertex 0.0 5 5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 7.5 0.0 5 vertex 7.5 5 0.0 vertex 7.5 5 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 5 0.0 vertex 0.0 5 5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 5 5 vertex 7.5 5 5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 7.5 -2.5 1.25 vertex 6.25 0 1.25 vertex 5 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex  1.25 -1.5 1.25 vertex 2.5 0 1.25 vertex 0 0 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute Out Indicator
    outer loop vertex 9 1.25 3.75 vertex 7.5 2.5 3.75 vertex 7.5 0 3.75 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute In Indicator
    outer loop vertex 0 3.75 3.75 vertex -1.5 5 3.75 vertex -1.5 2.5 3.75 endloop
  endfacet
endsolid
```
</details>

| Versions | [Tool Manufactory T1](../wiki/Fabricators#structure-tool-manufactory) | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory) |
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState4.png "Tool Manufactory T1")](../wiki/Fabricators#structure-tool-manufactory)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Creation | 1 |  1
| Energy Cost | 1| 6
| Material Cost|1|1
| Build Time|1|0.66

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#open)                                 | bool   | 0          | 1          | ✔    | ✔    | Ingot eject lever
| [Error](../wiki/Logic-Types#error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                         | bool   | 0          | 1          | ✔    | ✔    | Printing state
| [Lock](../wiki/Logic-Types#lock)                                 | bool   | 0          | 1          | ✔    | ✔    |
| [Reagents](../wiki/Logic-Types#reagents)                         |        |            |            | ✔    | ❌   | 
| [On](../wiki/Logic-Types#on)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)               | int    | -1         |            | ✔    | ❌   |
| [RecipeHash](../wiki/Logic-Types#recipehash)                     | int    |            |            | ✔    | ✔    |
| [CompletionRatio](../wiki/Logic-Types#completionratio)           | float  | 0          | 1          | ✔    | ❌   | 
| [ClearMemory](../wiki/Logic-Types#clearmemory)                   | bool   | 0          |            | ❌   | ✔    | 
| [ExportCount](../wiki/Logic-Types#exportcount)                   | int    | 0          |            | ✔    | ❌   | 
| [ImportCount](../wiki/Logic-Types#importcount)                   | int    | 0          |            | ✔    | ❌   | 
| [PrefabHash](../wiki/Logic-Types#prefabhash)                     | int    | -465741100 | -465741100 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0  |Import|Ingot||| 1  |Export|None|

| Connections             | Port     | Description           |
|-------------------------|----------|-----------------------|
| Chute Input             | 0
| Chute Output            | 1
| Data                    | 2
| Power                   | 3

---------------------------------------------------------------------------------------------------------------------------

## Kit (Security Printer)
| Kit (Security Printer) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/ItemKitSecurityPrinter.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ | 
| Prefab Hash| 578078533
| Prefab Name| ItemKitSecurityPrinter
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | 
| Energy| 100 | 
|[Gold `Au`](../wiki/Reagents#gold-au-)| 20g | 20g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 20g | 20g |
|[Steel](../wiki/Reagents#Steel)| 20g | 20g |

---------------------------------------------------------------------------------------------------------------------------

### Structure (Security Printer)

> Any [Stationeer](../wiki/Factions#stationeers) concerned about security needs the [Harkwell-designed]() Vigilant-E security printer. Use the Vigilant-E to create a [Catridge (Access Controller)](../wiki/Cartridges#catridge-access-controller), in order to restrict access to different parts of your base via keycards like the [Access Card (Blue)](). The printer also makes a variety of weapons and ammunitions to defend your base against any hostile, aggressive or just slightly rude [entites](../wiki/Entities) you encounter as you explore [the Solar System](../wiki/Universe#the-solar-system).

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHigh.png)|
|:---:|
|**Ignition Source!**|

| Security Printer|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureSecurityPrinter_BuildState4.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -641491515
|Prefab Name| StructureSecurityPrinter
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Security Printer)](#kit-security-printer) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Steel Sheets](../wiki/Materials#steel-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)
| Upgrade Cost | [Cable Coil](../wiki/Cables#cable-coil) | 4
|.............................................................| .........................| .........................
| Deconstruction Tool| [Wire Cutters](../wiki/Tools#Wire-Cutters)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 2
|.............................................................| .........................| .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)
| Upgrade Tool | [Screwdriver](../wiki/Tools#Screw-Drivers)
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 2
|Rotation| Horizontal Only|| Height  | 2
|Required Support| Frame || Width | 3
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 5 0.0 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 5 vertex 7.5 0.0 5 vertex 7.5 5 5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 5 vertex 7.5 5 5 vertex 0.0 5 5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 5 vertex 0.0 5 5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 7.5 0.0 5 vertex 7.5 5 0.0 vertex 7.5 5 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 5 0.0 vertex 0.0 5 5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 5 5 vertex 7.5 5 5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 7.5 -2.5 1.25 vertex 6.25 0 1.25 vertex 5 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex  1.25 -1.5 1.25 vertex 2.5 0 1.25 vertex 0 0 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute Out Indicator
    outer loop vertex 9 1.25 3.75 vertex 7.5 2.5 3.75 vertex 7.5 0 3.75 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute In Indicator
    outer loop vertex 0 3.75 3.75 vertex -1.5 5 3.75 vertex -1.5 2.5 3.75 endloop
  endfacet
endsolid
```
</details>

| Versions | [Security Printer T1](../wiki/Fabricators#structure-security-printer) |
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureSecurityPrinter_BuildState4.png "Security Printer T1")](../wiki/Fabricators#structure-security-printer)
| Creation | 1 |  
| Energy Cost | 1| 
| Material Cost|1|
| Build Time|1|

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#open)                                 | bool   | 0          | 1          | ✔    | ✔    | Ingot eject lever
| [Error](../wiki/Logic-Types#error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                         | bool   | 0          | 1          | ✔    | ✔    | Printing state
| [Lock](../wiki/Logic-Types#lock)                                 | bool   | 0| 1          | ✔    | ✔    |
| [Reagents](../wiki/Logic-Types#reagents)                         |        |            |            | ✔    | ❌   | 
| [On](../wiki/Logic-Types#on)                                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)               | int| -1|| ✔    | ❌   |
| [RecipeHash](../wiki/Logic-Types#recipehash)                     | int    |            |            | ✔    | ✔    |
| [CompletionRatio](../wiki/Logic-Types#completionratio)           | float  | 0          | 1          | ✔    | ❌   | 
| [ClearMemory](../wiki/Logic-Types#clearmemory)                   | bool   | 0          |            | ❌   | ✔    | 
| [ExportCount](../wiki/Logic-Types#exportcount)                   | int    | 0          |            | ✔    | ❌   | 
| [ImportCount](../wiki/Logic-Types#importcount)                   | int    | 0          |            | ✔    | ❌   | 
| [PrefabHash](../wiki/Logic-Types#prefabhash)                     | int    | -641491515 | -641491515 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0  |Import|Ingot||| 1  |Export|None|

| Connections             | Port     | Description           |
|-------------------------|----------|-----------------------|
| Chute Input             | 0
| Chute Output            | 1
| Data                    | 2
| Power                   | 3

---------------------------------------------------------------------------------------------------------------------------

## Kit (Automated Oven)
| Kit (Automated Oven)| ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/ItemKitAutomatedOven.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Prefab Hash | -1931958659
| Prefab Name | ItemKitAutomatedOven
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0 <!--✅27.12.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅27.12.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)| 
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)|
| Time | |
| Energy|15000 | 
|[Gold `Au`](../wiki/Reagents#gold-au-)| 10g
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 15g
|[Steel](../wiki/Reagents#Steel)| 25g 
|[Constantan](../wiki/Reagents#Constantan)| 5g 
|[Solder](../wiki/Reagents#Solder)| 10g

---------------------------------------------------------------------------------------------------------------------------

### Structure (Automated Oven)

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHigh.png)|
|:---:|
|**Ignition Source!**|

| Automated Oven|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutomatedOven_BuildState2.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Prefab Hash | -1672404896
| Prefab Name | StructureAutomatedOven
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃ 
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ 
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Automated Oven)](#kit-Automated-Oven) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool        | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost        | [Iron Sheets](../wiki/Materials#iron-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#angle-grinders)
| Upgrade Tool        | [Screwdriver](../wiki/Tools#Screw-Drivers)
|.............................................................| .........................| .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 100W              | 
| Heat Generation                   |                   | 

| Placement        |            | | Dimensions |    |
|------------------|------------|-|------------|----|
| Snapping         | Small Grid | | Length     | 2
| Rotation         | Any[*]()   | | Height     | 2
| Required Support | Frame      | | Width      | 3
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 5 0.0 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 5 vertex 7.5 0.0 5 vertex 7.5 5 5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 5 vertex 7.5 5 5 vertex 0.0 5 5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 5 vertex 0.0 5 5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 7.5 0.0 5 vertex 7.5 5 0.0 vertex 7.5 5 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 5 0.0 vertex 0.0 5 5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 5 5 vertex 7.5 5 5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 7.5 -2.5 1.25 vertex 6.25 0 1.25 vertex 5 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex  1.25 -1.5 1.25 vertex 2.5 0 1.25 vertex 0 0 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute Out Indicator
    outer loop vertex 9 3.75 3.75 vertex 7.5 5 3.75 vertex 7.5 2.5 3.75 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute In Indicator
    outer loop vertex 0 3.75 3.75 vertex -1.5 5 3.75 vertex -1.5 2.5 3.75 endloop
  endfacet
endsolid
```
</details>

| Versions | [Automated Oven T1](../wiki/Fabricators#structure-Automated-Oven) |
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutomatedOven_BuildState2.png "Automated Oven T1")](../wiki/Fabricators#structure-Automated-Oven)
| Creation | 1 |  
| Energy Cost | 1| 
| Material Cost|1|
| Build Time|1|

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#open)                          | bool   | 0          | 1          | ✔    | ✔    | Reagent eject lever
| [Error](../wiki/Logic-Types#error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                  | bool   | 0          | 1          | ✔    | ✔    | Printing state
| [Lock](../wiki/Logic-Types#lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Reagents](../wiki/Logic-Types#reagents)                  |        |            |            | ✔    | ❌   | 
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)        | float  | -1         |            | ✔    | ❌   |
| [RecipeHash](../wiki/Logic-Types#recipehash)              | int    |            |            | ✔    | ✔    |
| [CompletionRatio](../wiki/Logic-Types#completionratio)    | float  | 0          | 1          | ✔    | ❌   | 
| [ClearMemory](../wiki/Logic-Types#clearmemory)            | bool   | 0          |            | ❌   | ✔    | 
| [ExportCount](../wiki/Logic-Types#exportcount)            | int    | 0          |            | ✔    | ❌   | 
| [ImportCount](../wiki/Logic-Types#importcount)            | int    | 0          |            | ✔    | ❌   | 
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | -1672404896| -1672404896| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0  |Import|None||| 1  |Export|None|

| Connections             | Port     | Description           |
|-------------------------|----------|-----------------------|
| Chute Input             | 0
| Chute Output            | 1
| Data                    | 2
| Power                   | 3

---------------------------------------------------------------------------------------------------------------------------

## Kit (Advanced Packaging Machine)
| Kit (Advanced Packaging Machine)| ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/ItemKitAdvancedPackagingMachine.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ | 
| Prefab Hash | -598545233
| Prefab Name | ItemKitAdvancedPackagingMachine 
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0 <!--✅27.12.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅27.12.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)| 
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)|
| Time | |
| Energy|18000 | 
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 10g
| [Steel](../wiki/Reagents#Steel)| 20g 
| [Electrum](../wiki/Reagents#Electrum)| 15g 
| [Constantan](../wiki/Reagents#Constantan)| 10g

---------------------------------------------------------------------------------------------------------------------------

### Structure (Advanced Packaging Machine)

> The [Xigo](../wiki/Factions#xigo) Advanced Cannifier Multi-Plus Pro is an automateable packaging machine that uses [Empty Can]()s and cooked [food](../wiki/Foods#foods) to create canned sustenance that does not decay. Note that the ACMPP only accepts cooked food and tin cans.

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHigh.png)|
|:---:|
|**Ignition Source!**|

| Advanced Packaging Machine|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAdvancedPackagingMachine_BuildState2.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ |
| Prefab Hash | -463037670
| Prefab Name | StructureAdvancedPackagingMachine 
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃ 
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ 
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Advanced Packaging Machine)](#kit-Advanced-Packaging-Machine) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool        | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost        | [Iron Sheets](../wiki/Materials#iron-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#angle-grinders)
| Upgrade Tool        | [Screwdriver](../wiki/Tools#Screw-Drivers)
|.............................................................| .........................| .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 
| Heat Generation                   |                   | 

| Placement        |            | | Dimensions |    |
|------------------|------------|-|------------|----|
| Snapping         | Small Grid | | Length     | 2
| Rotation         | Any[*]()   | | Height     | 2
| Required Support | Frame      | | Width      | 3
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 5 0.0 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 5 vertex 7.5 0.0 5 vertex 7.5 5 5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 5 vertex 7.5 5 5 vertex 0.0 5 5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 5 vertex 0.0 5 5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 7.5 0.0 5 vertex 7.5 5 0.0 vertex 7.5 5 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 5 0.0 vertex 0.0 5 5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 5 5 vertex 7.5 5 5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 7.5 -2.5 1.25 vertex 6.25 0 1.25 vertex 5 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex  1.25 -1.5 1.25 vertex 2.5 0 1.25 vertex 0 0 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute Out Indicator
    outer loop vertex 9 3.75 3.75 vertex 7.5 5 3.75 vertex 7.5 2.5 3.75 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute In Indicator
    outer loop vertex 0 3.75 3.75 vertex -1.5 5 3.75 vertex -1.5 2.5 3.75 endloop
  endfacet
endsolid
```
</details>

| Versions | [Advanced Packaging Machine T1](../wiki/Fabricators#structure-Advanced-Packaging-Machine) |
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAdvancedPackagingMachine_BuildState2.png "Advanced Packaging Machine T1")](../wiki/Fabricators#structure-Advanced-Packaging-Machine)
| Creation | 1 |  
| Energy Cost | 1| 
| Material Cost|1|
| Build Time|1|

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | -------------------------- |  
| [Power](../wiki/Logic-Types#power)                                  | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#open)                                    | bool   | 0          | 1          | ✔    | ✔   | Reagent eject lever
| [Error](../wiki/Logic-Types#error)                                  | bool   | 0          | 1          | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                            | bool   | 0          | 1          | ✔    | ✔   | Printing state
| [Lock](../wiki/Logic-Types#lock)                                    | bool   | 0          | 1          | ✔    | ✔   |
| [Reagents](../wiki/Logic-Types#reagents)                            |        |            |            | ✔    | ❌   | 
| [On](../wiki/Logic-Types#on)                                        | bool   | 0          | 1          | ✔    | ✔   | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)                  | float  | -1         |            | ✔    | ❌   |
| [RecipeHash](../wiki/Logic-Types#recipehash)                        | int    |            |            | ✔    | ✔   |
| [CompletionRatio](../wiki/Logic-Types#completionratio)              | float  | 0          | 1          | ✔    | ❌   | 
| [ClearMemory](../wiki/Logic-Types#clearmemory)                      | bool   | 0          |            | ❌    | ✔   | 
| [ExportCount](../wiki/Logic-Types#exportcount)                      | int    | 0          |            | ✔    | ❌   | 
| [ImportCount](../wiki/Logic-Types#importcount)                      | int    | 0          |            | ✔    | ❌   | 
| [PrefabHash](../wiki/Logic-Types#prefabhash)                        | int    | -463037670 | -463037670 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                      | int    |            |            | ✔    | ❌   |

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0  |Import|None||| 1  |Export|None|

| Connections             | Port     | Description           |
|-------------------------|----------|-----------------------|
| Chute Input             | 0
| Chute Output            | 1
| Data                    | 2
| Power                   | 3

---------------------------------------------------------------------------------------------------------------------------
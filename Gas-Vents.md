* [Home](../wiki)
* [Pipes](../wiki/Pipes)
* [Liquid Drains](../wiki/Liquid-Drains#Liquid-Drains)
* [Gas Vents](../wiki/Gas-Vents#Gas-Vents)
  * [Kit (Active Vent)](../wiki/Gas-Vents#kit-active-vent)
    * [Structure (Active Vent)](../wiki/Gas-Vents#structure-active-vent)
  * [Kit (Passive Vent)](../wiki/Gas-Vents#kit-passive-vent)
    * [Structure (Passive Vent)](../wiki/Gas-Vents#structure-passive-vent)
    * [Structure (Wall Vent)](../wiki/Gas-Vents#structure-wall-vent)
    * [Structure (Passive Vent (Valve))](../wiki/Gas-Vents#structure-passive-vent-valve)
  * [Kit (Insulated Passive Vent)](../wiki/Gas-Vents#kit-insulated-passive-vent)
    * [Structure (Insulated Passive Vent)](../wiki/Gas-Vents#structure-insulated-passive-vent)
  * [Kit (Pipe Cowl)](../wiki/Gas-Vents#kit-pipe-cowl)
    * [Structure (Pipe Cowl)](../wiki/Gas-Vents#structure-pipe-cowl)
  * [Kit (Powered Vent)](../wiki/Gas-Vents#kit-powered-vent)
    * [Structure (Powered Vent)](../wiki/Gas-Vents#structure-powered-vent)
    * [Structure (Powered Vent Large)](../wiki/Gas-Vents#structure-powered-vent-large)

---------------------------------------------------------------------------------------------------------------------------------------

# Gas Vents

---------------------------------------------------------------------------------------------------------------------------------------

## Kit (Active Vent)

> When constructed, this kit places an [Active Vent](#Structure-Active-Vent) on any support structure.

| Kit (Active Vent) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemActiveVent.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Prefab Hash | -842048328
| Prefab Name | ItemActiveVent
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 1200℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 8000℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                       |  
| Energy                                     | 500 |
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 5g  | 5g 
| [Gold `Au`](../wiki/Reagents#Gold-au-)     | 1g  | 1g
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 5g  | 5g

---------------------------------------------------------------------------------------------------------------------------------------

### Structure (Active Vent)

> The active vent is a powered device for maintaining [gas](../wiki/Gasses) pressure by pumping gas into (or out of) a pipe network. The vent has two modes: 'Outward' sets it to pump gas into a space until pressure is reached; 'Inward' sets it to pump gas out until pressure is reached. The pressure parameter can be set on a connected [Console](../wiki/Consoles#structure-console). Default pressure is 101kPa for Outward; 0kPa for Inward ...

| Active Vent |AV||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructureActiveVent.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/AV.png "Symbols")](../tree/main/Research/Symbols) ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Prefab Hash | -1129453144
| Prefab Name | StructureActiveVent
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Active Vent)](#kit-active-vent) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 100W              | 100W
| Heat Generation                   | 20W               | 20W

| Placement        |||Dimensions ||
|------------------|-|-|-|-|
| Snapping         | Small Grid|| Length | 1
| Rotation         | Any|| Height  | 1
| Required Support | Wall || Width | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type| Min| Max| Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#open)                          | bool   | 0          | 1          | ✔    | ❌   | Unknown
| [Mode](../wiki/Logic-Types#mode)                          | bool   | 0          | 1          | ✔    | ✔    | Outward / Inward
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [PressureExternal](../wiki/Logic-Types#PressureExternal)  | float  | 0          |            | ✔    | ✔    | Max/min pressure in the room
| [PressureInternal](../wiki/Logic-Types#PressureInternal)  | float  | 0          |            | ✔    | ✔    | Max/min pressure in the pipe
| [Lock](../wiki/Logic-Types#lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                    | int    | 0          | 100        | ✔    | ✔    | 
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 100        | 100        | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)        | int    | -1         | 100        | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | -1129453144| -1129453144| ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- |----------------|
| 0    | Outward  | Push gas from the pipe into the world atmosphere if pipe pressure is above [PressureInternal](../wiki/Logic-Types#PressureInternal). until external pressure reaches [PressureExternal](../wiki/Logic-Types#PressureExternal).
| 1    | Inward   | Pull gas from the world atmosphere into the pipe, until external pressure reaches [PressureExternal](../wiki/Logic-Types#PressureExternal) or pipe pressure reaches [PressureInternal](../wiki/Logic-Types#PressureInternal).

| Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |DataDiskSlot|[Data Disk](../wiki/Tools#data-disk)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots  |Device Specific Behaviours                      
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- | ---------- | 
| [Occupied](../wiki/Logic-Types#occupied)                                        | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                                | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#Quantity)                                        |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#Damage)                                            | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes)         | int    | 0          | 34         | ✔    | ❌   |0
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                                  |        | 0          |            | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#prefabhash)                                    | int    |            |            | ✔    | ❌   |0
| [SortingClass](../wiki/Logic-Types#SortingClass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7| ✔    | ❌   | 0

| Connections             | Port   | Type                               | Description                      |
|-------------------------|--------|------------------------------------|----------------------------------|
| Power And Data          | 0      | ⚡ [Cable](../wiki/Cables#cables)
| Pipe                    | 1      | 💨 [Gas Pipe](../wiki/Pipes#gas-pipes)

---------------------------------------------------------------------------------------------------------------------------------------

## Kit (Passive Vent)

> This kit creates a [Passive Vent](#Structure-Passive-Vent) among other variants.

| Passive Vent | ||
| --- | --- |---|
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemKitPassiveVent.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Prefab Hash | 238631271
| Prefab Name | ItemPassiveVent
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 700℃ 
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ 

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                   |     | 
| Energy                                 | 500 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-) | 3g  | 3g |

---------------------------------------------------------------------------------------------------------------------------------------

### Structure (Passive Vent)

> Passive vents allow gases to move into and out of pipe networks, which are closed systems unless connected to a device or structure. Passive vents are not powered, merely an aperture, essentially turning an enclosed space into part of the pipe network.

| Passive Vent | PV ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePassiveVent.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/PV.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Prefab Hash | 335498166
| Prefab Name | StructurePassiveVent
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA    
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Passive Vent)](#kit-passive-vent) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches)
|____________ **Internal** ____________| ____________| ______________
| Volume            | 100 l 
| Max Pressure      | 60,800 kPa 
| Convection        | 0.011
| Radiation         | 0.001

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

| Connections             | Port   | Type                               | Description                      |
|-------------------------|--------|------------------------------------|----------------------------------|
| Pipe                    | 0      | 💨 [Gas Pipe](../wiki/Pipes#gas-pipes)

---------------------------------------------------------------------------------------------------------------------------------------

<!--❌1.8.2025 Name has changed-->
### Structure (Wall Vent)

> Used to mix atmospheres passively between two walls.

| Wall Vent |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructureWallVent_BuildState0.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Prefab Hash | -1177469307
| Prefab Name | StructureWallVent
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ 
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Passive Vent)](#kit-passive-vent) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

---------------------------------------------------------------------------------------------------------------------------------------

### Structure (Passive Vent (Valve))

> tba

| Passive Vent (Valve) | PVV ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePassiveVentValve_BuildState0.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Prefab Hash | -75599100 <!--✅1.8.2025-->
| Prefab Name | StructurePassiveVentValve <!--✅1.8.2025-->
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA    
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Passive Vent)](#kit-passive-vent) | 1 <!--✅1.8.2025-->
|.............................................................| .........................| .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches)
|____________ **Internal** ____________| ____________| ______________
| Volume            | 100 l <!--✅1.8.2025-->
| Max Pressure      | 60,795 kPa 
| Convection        | 0.013
| Radiation         | 0.001

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

| Connections             | Port   | Type                               | Description                      |
|-------------------------|--------|------------------------------------|----------------------------------|
| Pipe                    | 0      | 💨 [Gas Pipe](../wiki/Pipes#gas-pipes)

---------------------------------------------------------------------------------------------------------------------------------------

## Kit (Insulated Passive Vent)

| Insulated Passive Vent | ||
| --- | --- |---|
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemPassiveVentInsulated.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Prefab Hash | -1397583760
| Prefab Name | ItemPassiveVentInsulated
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes)                        | 
| [SortingClass](../wiki/Item-Classes#sorting-classes) | 
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 700℃ 
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ 

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                         |     | 
| Energy                                       | 500 | 
| [Steel](../wiki/Reagents#Steel)              | 1g  |
| [Silicon `Si`](../wiki/Reagents#Silicon-Si-) | 5g  |  

---------------------------------------------------------------------------------------------------------------------------------------

### Structure (Insulated Passive Vent)

| Insulated Passive Vent |  ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePassiveVentInsulated_BuildState0.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Prefab Hash | 1363077139
| Prefab Name | StructurePassiveVentInsulated
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA    
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Insulated Passive Vent)](#kit-insulated-passive-vent) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches)
|____________ **Internal** ____________| ____________| ______________
| Volume            | 100 l 
| Max Pressure      | 60,785 kPa 
| Convection        | 0
| Radiation         | 0

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

| Connections             | Port   | Type                               | Description                      |
|-------------------------|--------|------------------------------------|----------------------------------|
| Pipe                    | 0      | 💨 [Gas Pipe](../wiki/Pipes#gas-pipes)

---------------------------------------------------------------------------------------------------------------------------------------

## Kit (Pipe Cowl)

> This creates a [Pipe Cowl](#Structure-Pipe-Cowl) that can be placed on the end of pipes to expose them to the world atmospheres.

| Kit (Pipe Cowl) | ||
| --- | --- |---|
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemPipeCowl.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Prefab Hash | -38898376
| Prefab Name | ItemPipeCowl
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 20 
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 700℃ 
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ 

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                   |  
| Energy                                 |  
| [Iron `Fe`](../wiki/Reagents#iron-fe-) | 3g | 3g |

---------------------------------------------------------------------------------------------------------------------------------------

### Structure (Pipe Cowl)
| Pipe Cowl |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePipeCowl.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Prefab Hash | 465816159
| Prefab Name | StructurePipeCowl
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA    
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Pipe Cowl)](#kit-pipe-cowl) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches)
|____________ **Internal** ____________| ____________| ______________
| Volume            | 10 l |
| Max Pressure      | 60,795 kPa | <!--60,800 -->
| Convection        | 0.003

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| None || Width | 1

| Connections             | Port   | Type                               | Description                      |
|-------------------------|--------|------------------------------------|----------------------------------|
| Pipe                    | 0      | 💨 [Gas Pipe](../wiki/Pipes#gas-pipes)

---------------------------------------------------------------------------------------------------------------------------------------

## Kit (Powered Vent)
| Kit (Powered Vent) | ||
| --- | --- |---|
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemKitPoweredVent.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Prefab Hash | 2015439334
| Prefab Name | ItemKitPoweredVent
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes)                        | None | 0 <!--✅28.12.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅28.12.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA |
| [Autoignition](../wiki/Autoignition) Temperature | NA |

| Made In | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                   |  
| Energy                                 | 1000 | 
| [Steel](../wiki/Reagents#Steel)        | 5g   |
| [Electrum](../wiki/Reagents#Electrum)  | 5g
| [Invar](../wiki/Reagents#Invar)        | 2g

---------------------------------------------------------------------------------------------------------------------------------------

### Structure (Powered Vent)

> Great for moving large quantities of air into a pipe network. Its primary purpose is for the creation of multi-grid airlocks. It can effeciently pull a vacuum on a small to medium sized room.

* Suction power is 2x of the [active vent](#Structure-active-vent).

| Powered Vent | AVM ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePoweredVent_BuildState2.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/AVM.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Prefab Hash | 938836756
| Prefab Name | StructurePoweredVent
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Powered Vent)](#kit-powered-vent) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool        | [Screwdriver](../wiki/Tools#Screw-Drivers)
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool        | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost        | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 2
|.............................................................| .........................| .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#angle-grinders)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 250W              | 250W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 2
|Required Support| Wall || Width | 2

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max   | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                          | bool   | 0          | 1          | ✔    | ✔    | Outward / Inward
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [PressureExternal](../wiki/Logic-Types#PressureExternal)  | float  | 0          |            | ✔    | ✔    | Max/min pressure in the room
| [Lock](../wiki/Logic-Types#lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)        | int    | -1         | 250        | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | 938836756  | 938836756  | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- |----------------|
| 0    | Outward  | Push gas from the pipe into the world atmosphere, until external pressure reaches [PressureExternal](../wiki/Logic-Types#PressureExternal).
| 1    | Inward   | Pull gas from the world atmosphere into the pipe, until external pressure reaches [PressureExternal](../wiki/Logic-Types#PressureExternal).

| Connections             | Port   | Type                               | Description                      |
|-------------------------|--------|------------------------------------|----------------------------------|
| Data                    | 0      | ⚡ [Cable](../wiki/Cables#cables)
| Pipe Output             | 1      | 💨 [Gas Pipe](../wiki/Pipes#gas-pipes)
| Power                   | 2      | ⚡ [Cable](../wiki/Cables#cables)

---------------------------------------------------------------------------------------------------------------------------------------

### Structure (Powered Vent Large)

> For building large scale airlock systems and pressurised hangers, a bigger and bolder version of the [Powered Vent](#Structure-Powered-Vent) that can effeciently pull a vacuum in large room.

* Suction power is 4x of the [active vent](#Structure-active-vent).

| Powered Vent Large | AVL ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePoweredVentLarge_BuildState2.png)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Symbols/Fluid/AVL.png "Symbols")](../tree/main/Research/Symbols)||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Prefab Hash | -785498334
| Prefab Name | StructurePoweredVentLarge
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Powered Vent)](#kit-powered-vent) | 2
|.............................................................| .........................| .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool        | [Screwdriver](../wiki/Tools#Screw-Drivers)
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool        | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost        | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 2
|.............................................................| .........................| .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#angle-grinders)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 500W              | 500W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 3
|Required Support| Wall || Width | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                          | bool   | 0          | 1          | ✔    | ✔    | Outward / Inward
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [PressureExternal](../wiki/Logic-Types#PressureExternal)  | float  | 0          |            | ✔    | ✔    | Max/min pressure in the room
| [Lock](../wiki/Logic-Types#lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)        | int    | -1         | 500        | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | -785498334 | -785498334 | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- |----------------|
| 0    | Outward  | Push gas from the pipe into the world atmosphere, until external pressure reaches [PressureExternal](../wiki/Logic-Types#PressureExternal).
| 1    | Inward   | Pull gas from the world atmosphere into the pipe, until external pressure reaches [PressureExternal](../wiki/Logic-Types#PressureExternal).

| Connections             | Port   | Type                               | Description                      |
|-------------------------|--------|------------------------------------|----------------------------------|
| Data                    | 0      | ⚡ [Cable](../wiki/Cables#cables)
| Pipe Output             | 1      | 💨 [Gas Pipe](../wiki/Pipes#gas-pipes)
| Power                   | 2      | ⚡ [Cable](../wiki/Cables#cables)

---------------------------------------------------------------------------------------------------------------------------------------
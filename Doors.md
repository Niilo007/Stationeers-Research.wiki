* [Home](../wiki)
* [Frames](../wiki/Frames)
* [Walls](../wiki/Walls)
* Doors
  * [Kit (Door)](../wiki/Doors#kit-door)
    * [Structure (Composite Door)](../wiki/Doors#Structure-Composite-Door)
    * [Structure (Glass Door)](../wiki/Doors#Structure-glass-Door)
    * [Structure (Composite Roll Cover)](../wiki/Doors#Structure-Composite-Roll-Cover)
    * [Structure (Manual Hatch)](../wiki/Doors#Structure-Manual-Hatch)
  * [Kit (Blast Door)](../wiki/Doors#kit-Blast-door)
    * [Structure (Blast Door)](../wiki/Doors#Structure-Blast-Door)
  * [Kit (Hangar Door)](../wiki/Doors#kit-Hangar-door)
    * [Structure (Small Hangar Door)](../wiki/Doors#Structure-Small-Hangar-Door)
    * [Structure (Medium Hangar Door)](../wiki/Doors#Structure-medium-Hangar-Door)
    * [Structure (Large Hangar Door)](../wiki/Doors#Structure-large-Hangar-Door)

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Door)
| Kit (Door) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/ItemKitDoor.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | 
| Prefab Hash| 168615924
| Prefab Name| ItemKitDoor
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 |
| [Class](../wiki/Item-Classes#item-classes) | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Autolathe](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)
| Time  |  | 
| Energy| 500 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-) |7g|7g
| [Copper `Cu`](../wiki/Reagents#copper-cu-)|3g|3g

---------------------------------------------------------------------------------------------------------------------------

### Structure (Composite Door)

* Airtight when fully built and closed (`Open` = 0).
  * Not airtight when open (`Open` = 1), Or not completely built or destroyed.
* Can be force opened or closed with a [crowbar](../wiki/Tools#crowbars) if `Power` and `Lock` are 0.
* The [Catridge (Access Controller)](../wiki/Cartridges#catridge-access-controller) can be used to restrict access.
  * People without the correct [access card]() can still force the door open, if `Power` and `Lock` are 0.

| Composite Door|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/StructureCompositeDoor_BuildState2.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
| Prefab Hash| -793837322
| Prefab Name| StructureCompositeDoor
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | 300℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 600℃|
| [Max Pressure]()| 300kPa
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Door)](#kit-door) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool| [Crowbar](../wiki/Tools#crowbars)
| Upgrade Cost | [Glass Sheets](../wiki/Materials#glass-sheets) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#Angle-Grinders)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Large Grid|| Length | 1
|Rotation| Horizontal Only|| Height  | 4
|Required Support| None|| Width | 3
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 2.5 0.0 vertex 7.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 2.5 0.0 vertex 7.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 10 vertex 7.5 0.0 10 vertex 7.5 2.5 10 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 10 vertex 7.5 2.5 10 vertex 0.0 2.5 10 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Back
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 10 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Back
    outer loop vertex 0.0 0.0 10 vertex 0.0 2.5 10 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Front
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 2.5 0 vertex 7.5 0.0 10 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Front
    outer loop vertex 7.5 0.0 10 vertex 7.5 2.5 0.0 vertex 7.5 2.5 10 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 10 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 10 vertex 7.5 0.0 0.0 vertex 7.5 0.0 10 endloop
  endfacet
facet normal 0.0 1.0 0.0 //Right Side
  outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 10 vertex 7.5 2.5 0.0 endloop
endfacet
facet normal 0.0 1.0 0.0 //Right Side
  outer loop vertex 0.0 2.5 10 vertex 7.5 2.5 10 vertex 7.5 2.5 0.0 endloop
endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 2.5 -2.5 1.25 vertex  1.25 0 1.25 vertex 0 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex 6.25 -1.5 1.25 vertex 7.5 0 1.25 vertex 5 0 1.25 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type     | Min       | Max         | Read | Write | Device Specific Behaviours|
| ---------------------------------------------------------------------- | ------ | ----------- | ----------- | ---- | ----- | ------------------ |
| [Power](../wiki/Logic-Types#power)                                    | bool   | 0           | 1           | ✔    | ❌   |
| [Open](../wiki/Logic-Types#open)                                      | bool   | 0           | 1           | ✔    | ✔    | The state of the door.
| [Mode](../wiki/Logic-Types#mode)                                      | bool   | 0           | 1           | ✔    | ✔    | Normal / Logic
| [Lock](../wiki/Logic-Types#lock)                                      | bool   | 0           | 1           | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                                | bool|0|1| ✔    | ✔    |In mode 1, interacting will write opposite of `Open` to `Setting`. <br>If mode 1, Automatically updates to be equal to `Open` when state changes.
| [On](../wiki/Logic-Types#on)                                          | bool   | 0           | 1           | ✔    | ✔    |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                    | int    | -1          | 10| ✔    | ❌   |<!--✅Confirmed 27.9.2023✅-->
| [Idle](../wiki/Logic-Types#idle)                                      | bool   | 0           | 1           | ✔    | ❌   | 1, If not moving. 0, If opening or closing. <!--✅Confirmed 27.9.2023✅-->
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | -793837322| -793837322| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode)|| Description |
| ---- | -------- |-------------|
| 0    | Operate| Interacting will cause `Open` to invert its state.
| 1    | Logic  | Interacting will write the inverted value of `Open` to `Setting`. <br> `Setting` will update to equal `Open` when state changes.

|Connections              |          |
|-------------------------|----------|
| Data                    | 0
| Power                   | 1

---------------------------------------------------------------------------------------------------------------------------

### Structure (Glass Door)

* Airtight when fully built and closed (`Open` = 0).
  * Not airtight when open (`Open` = 1), Or not completely built or destroyed.
* Can be force opened or closed with a [crowbar](../wiki/Tools#crowbars) if `Power` and `Lock` are 0.
* The [Catridge (Access Controller)](../wiki/Cartridges#catridge-access-controller) can be used to restrict access.
  * People without the correct [access card]() can still force the door open, if `Power` and `Lock` are 0.

| Glass Door|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/StructureGlassDoor_BuildState2.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
| Prefab Hash| -324331872
| Prefab Name| StructureGlassDoor
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA| <!--℃-->
| [Max Pressure]()| 200kPa
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Door)](#kit-door) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool| [Crowbar](../wiki/Tools#crowbars)
| Upgrade Cost | [Glass Sheets](../wiki/Materials#glass-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#Angle-Grinders)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Large Grid|| Length | 1
|Rotation| Horizontal Only|| Height  | 4
|Required Support| None|| Width | 5
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 12.5 2.5 0.0 vertex 12.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 2.5 0.0 vertex 12.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 10 vertex 12.5 0.0 10 vertex 12.5 2.5 10 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 10 vertex 12.5 2.5 10 vertex 0.0 2.5 10 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Back
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 10 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Back
    outer loop vertex 0.0 0.0 10 vertex 0.0 2.5 10 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Front
    outer loop vertex 12.5 0.0 0.0 vertex 12.5 2.5 0 vertex 12.5 0.0 10 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Front
    outer loop vertex 12.5 0.0 10 vertex 12.5 2.5 0.0 vertex 12.5 2.5 10 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 0.0 vertex 12.5 0.0 0.0 vertex 0.0 0.0 10 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 10 vertex 12.5 0.0 0.0 vertex 12.5 0.0 10 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Right Side
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 10 vertex 12.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Right Side
    outer loop vertex 0.0 2.5 10 vertex 12.5 2.5 10 vertex 12.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 5 -2.5 1.25 vertex  3.75 0 1.25 vertex 2.5 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex 8.75 -1.5 1.25 vertex 10 0 1.25 vertex 7.5 0 1.25 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type     | Min       | Max         | Read | Write | Device Specific Behaviours|
| ---------------------------------------------------------------------- | ------ | ----------- | ----------- | ---- | ----- | ------------------ |
| [Power](../wiki/Logic-Types#power)                                    | bool   | 0           | 1           | ✔    | ❌   |
| [Open](../wiki/Logic-Types#open)                                      | bool   | 0           | 1           | ✔    | ✔    | 
| [Mode](../wiki/Logic-Types#mode)                                      | bool   | 0           | 1           | ✔    | ✔    | Normal / Logic
| [Lock](../wiki/Logic-Types#lock)                                      | bool   | 0           | 1           | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                                | bool|0|1| ✔    | ✔    |In mode 1, interacting will write opposite of `Open` to `Setting`. <br>If mode 1, Automatically updates to be equal to `Open` when state changes.
| [On](../wiki/Logic-Types#on)                                          | bool   | 0           | 1           | ✔    | ✔    |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                    | int    | -1          | 10           | ✔    | ❌   |
| [Idle](../wiki/Logic-Types#idle)                                      | bool   | 0           | 1           | ✔    | ❌   | 1, If not moving. 0, If opening or closing. <!--✅Confirmed 27.9.2023✅-->
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | -324331872  | -324331872  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode)|| Description |
| ---- | -------- |-------------|
| 0    | Operate| Interacting will cause `Open` to invert its state.
| 1    | Logic  | Interacting will write the inverted value of `Open` to `Setting`. <br> `Setting` will update to equal `Open` when state changes.

|Connections              |          |
|-------------------------|----------|
| Data                    | 0
| Power                   | 1

---------------------------------------------------------------------------------------------------------------------------

### Structure (Composite Roll Cover)

* Airtight.
* The [Catridge (Access Controller)](../wiki/Cartridges#catridge-access-controller) can be used to restrict access.

| Composite Roll Cover |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/CompositeRollCover_BuildState0.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
| Prefab Hash| 1228794916
| Prefab Name| CompositeRollCover
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | 100℃  | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!--℃-->
| [Max Pressure]()| 200kPa
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Door)](#kit-door) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Large Grid|| Length | 
|Rotation| Any|| Height  | 
|Required Support| None|| Width | 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type     | Min       | Max         | Read | Write | Device Specific Behaviours|
| --------------------------------------------------------------------- | ------ | ----------- | ----------- | ---- | ----- | ------------------ |
| [Open](../wiki/Logic-Types#open)                                      | bool   | 0           | 1           | ❌    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                                      | bool   | 0           | 1           | ❌    | ❌   | 
| [Lock](../wiki/Logic-Types#lock)                                      | bool   | 0           | 1           | ❌    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                                | bool   | 0           | 1           | ❌    | ❌   |
| [On](../wiki/Logic-Types#on)                                          | bool   | 0           | 1           | ❌    | ❌   |
| [Idle](../wiki/Logic-Types#idle)                                      | bool   | 0           | 1           | ❌    | ❌   | 
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | 1228794916  | 1228794916  | ❌    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ❌    | ❌   |

| [Mode](../wiki/Logic-Types#mode)|| Description |
| ---- | -------- |-------------|
| 0    | Operate| 
| 1    | Logic  | 

---------------------------------------------------------------------------------------------------------------------------

### Structure (Manual Hatch)

* Airtight when fully built and closed.
* The [Catridge (Access Controller)](../wiki/Cartridges#catridge-access-controller) can be used to restrict access.[*](https://github.com/Niilo007/Stationeers-Research/issues/97)
* Using a [welder](../wiki/Tools#Welding-Torches) on the completed hatch, will lock it in place.
  * Using the [welder](../wiki/Tools#Welding-Torches) on the welded door, will un-weld it.

| Manual Hatch |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/StructureManualHatch_BuildState1.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
| Prefab Hash| -1808154199
| Prefab Name| StructureManualHatch
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA   | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!--℃-->
| [Max Pressure]()| 500kPa
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Door)](#kit-door) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Iron Sheets](../wiki/Materials#Iron-sheets) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#Angle-Grinders)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Large Grid|| Length | 1
|Rotation| Horizontal Only|| Height  | 3
|Required Support| None|| Width | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type     | Min       | Max         | Read | Write | Device Specific Behaviours|
| --------------------------------------------------------------------- | ------ | ----------- | ----------- | ---- | ----- | ------------------ |
| [Power](../wiki/Logic-Types#power)                                    | bool   | 0           | 1           | ❌    | ❌   |
| [Open](../wiki/Logic-Types#open)                                      | bool   | 0           | 1           | ❌    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                                      | bool   | 0           | 1           | ❌    | ❌   | 
| [Lock](../wiki/Logic-Types#lock)                                      | bool   | 0           | 1           | ❌    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                                | bool   | 0           | 1           | ❌    | ❌   |
| [On](../wiki/Logic-Types#on)                                          | bool   | 0           | 1           | ❌    | ❌   |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                    | int    |             |             | ❌    | ❌   |
| [Idle](../wiki/Logic-Types#idle)                                      | bool   | 0           | 1           | ❌    | ❌   | 
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | -1808154199 | -1808154199 | ❌    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ❌    | ❌   |

| [Mode](../wiki/Logic-Types#mode)|| Description |
| ---- | -------- |-------------|
| 0    | Operate| 
| 1    | Logic  | 

---------------------------------------------------------------------------------------------------------------------------

## Kit (Blast Door)

---------------------------------------------------------------------------------------------------------------------------

### Structure (Blast Door)

---------------------------------------------------------------------------------------------------------------------------

## Kit (Hangar Door)

---------------------------------------------------------------------------------------------------------------------------

### Structure (Small Hangar Door)

---------------------------------------------------------------------------------------------------------------------------

### Structure (Medium Hangar Door)

---------------------------------------------------------------------------------------------------------------------------

### Structure (Large Hangar Door)

---------------------------------------------------------------------------------------------------------------------------

<!--

# Composite door
||\|||||\||| 
|---|---|---|---|---|---|---|
|L4|🟩|🟩|🟩|🟩|🟩|__| 
|L3|🟩|🟥|🟥|🟥|🟩||
|L2|🟩|🟪|🟥|🟥|🟩||
|L1|🟩|🟥|🟥|🟥|🟩||
|L0|🟩|🟨|🟥|🟦|🟩|__|
||\|||||\||| 

# Glass door
||\|||||\||| 
|---|---|---|---|---|---|---|
|L4|🟩|🟩|🟩|🟩|🟩|__| 
|L3|🟥|🟥|🟥|🟥|🟥||
|L2|🟪|🟥|🟥|🟥|🟥||
|L1|🟥|🟥|🟥|🟥|🟥||
|L0|🟥|🟨|🟥|🟦|🟥|__|
||\|||||\||| 

# Airlock door
|||\|||||\||||
|---|---|---|---|---|---|---|---|---|
|L4|🟩|🟩|🟩|🟩|🟩|🟩|🟩|__|
|L3|🟥|🟥|🟥|🟥|🟥|🟥|🟥||
|L2|🟥|🟪|🟥|🟥|🟥|🟥|🟥||
|L1|🟥|🟥|🟥|🟥|🟥|🟥|🟥||
|L0|🟥|🟥|🟨|🟥|🟦|🟥|🟥|__|
|||\|||||\||||

-->
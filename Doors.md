* [Home](../wiki)
* [Frames](../wiki/Frames)
* [Walls](../wiki/Walls)
* Doors
  * [Kit (Door)](../wiki/Doors#kit-door)
    * [Structure (Composite Door)](../wiki/Doors#Structure-Composite-Door)
    * [Structure (Glass Door)](../wiki/Doors#Structure-glass-Door)
    * [Structure (Composite Roll Cover)](../wiki/Doors#Structure-Composite-Roll-Cover)
    * [Structure (Manual Hatch)](../wiki/Doors#Structure-Manual-Hatch)
    * [Structure (Manual Floor Hatch)](../wiki/Doors#Structure-Manual-Floor-Hatch)
  * [Kit (Blast Door)](../wiki/Doors#kit-Blast-door)
    * [Structure (Blast Door)](../wiki/Doors#Structure-Blast-Door)
  * [Kit (Airlock)](../wiki/Doors#kit-Airlock)
    * [Structure (Airlock)](../wiki/Doors#Structure-Airlock)
  * [Kit (Interior Doors)](../wiki/Doors#kit-Interior-Doors)
    * [Structure (Interior Door Glass)](../wiki/Doors#Structure-Interior-Door-Glass)
    * [Structure (Interior Door Padded)](../wiki/Doors#Structure-Interior-Door-Padded)
    * [Structure (Interior Door Padded Thin)](../wiki/Doors#Structure-Interior-Door-Padded-Thin)
    * [Structure (Interior Door Triangle)](../wiki/Doors#Structure-Interior-Door-Triangle)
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
| Paintable   | ✔  <!--✅11.11.2023✅-->
| Nameable    | ❌ <!--✅11.11.2023✅-->
| Prefab Hash | 168615924
| Prefab Name | ItemKitDoor
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ 
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ 

| Made In | [Autolathe](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)
| Time                                       |     | 
| Energy                                     | 500 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 7g  | 7g
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 3g  | 3g

---------------------------------------------------------------------------------------------------------------------------

### Structure (Composite Door)

> [Recurso's](../wiki/Factions#recurso-espaciais) composite doors are rated to 300kPa, which is more than sufficient for most purposes they were designed for. However, steep pressure differentials are not your friend.

* Airtight when fully built and closed (`Open` = 0).
  * Not airtight when open (`Open` = 1), Or not completely built or destroyed.
* Can be force opened or closed with a [crowbar](../wiki/Tools#crowbars) if `Power` and `Lock` are 0.
* The [Cartridge (Access Controller)](../wiki/Cartridges#cartridge-access-controller) can be used to restrict access.
  * People without the correct [access card](../wiki/Access-Cards#access-cards) can still force the door open, if `Power` and `Lock` are 0.
* The text on the door shows the name of the door.
  * This can be used by naming the door "Workshop" or "Electrical" etc.

| Composite Door |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/StructureCompositeDoor_BuildState2.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅11.11.2023✅-->
| Nameable    | ✔  <!--✅11.11.2023✅-->
| Prefab Hash | -793837322
| Prefab Name | StructureCompositeDoor
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 300℃  
| [Autoignition](../wiki/Autoignition) Temperature | 600℃
| [Max Pressure](../wiki/Physics#pressure-delta)   | 300kPa
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Door)](#kit-door) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool        | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost        | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool        | [Crowbar](../wiki/Tools#crowbars)
| Upgrade Cost        | [Glass Sheets](../wiki/Materials#glass-sheets) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#Angle-Grinders)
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

| Interactables | Type         | Tool                              | Key              | Function                             |
|---------------|--------------|-----------------------------------|------------------|--------------------------------------|
| Keypad 1      | Button       | Any                               | `Primary Action` | Toggles `Open` or changes `Setting`.
| Keypad 2      | Button       | Any                               | `Primary Action` | Toggles `Open` or changes `Setting`.
| Door          | Action       | [Crowbar](../wiki/Tools#crowbars) | `Primary Action` | Force open / closed.
| Data Port     | Tooltip      | Any                               | NA               | "Data"
| Power Port    | Tooltip      | Any                               | NA               | "Power"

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

| [Mode](../wiki/Logic-Types#mode)|Name| Description |
| ---- | -------- |-------------|
| 0    | Operate| Interacting will cause `Open` to invert its state.
| 1    | Logic  | Interacting will write the inverted value of `Open` to `Setting`. <br> `Setting` will update to equal `Open` when state changes.

| Connections             | Port     | Description      |
|-------------------------|----------|------------------|
| Data                    | 0
| Power                   | 1

---------------------------------------------------------------------------------------------------------------------------

### Structure (Glass Door)

* Airtight when fully built and closed (`Open` = 0).
  * Not airtight when open (`Open` = 1), Or not completely built or destroyed.
* Can be force opened or closed with a [crowbar](../wiki/Tools#crowbars) if `Power` and `Lock` are 0.
* The [Cartridge (Access Controller)](../wiki/Cartridges#cartridge-access-controller) can be used to restrict access.
  * People without the correct [access card](../wiki/Access-Cards#access-cards) can still force the door open, if `Power` and `Lock` are 0.

| Glass Door |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/StructureGlassDoor_BuildState2.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅11.11.2023✅-->
| Nameable    | ✔  <!--✅11.11.2023✅-->
| Prefab Hash | -324331872
| Prefab Name | StructureGlassDoor
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA   | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA   | <!--℃-->
| [Max Pressure](../wiki/Physics#pressure-delta)   | 200kPa
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Door)](#kit-door) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool        | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost        | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool        | [Crowbar](../wiki/Tools#crowbars)
| Upgrade Cost        | [Glass Sheets](../wiki/Materials#glass-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#Angle-Grinders)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W 
| Heat Generation                   |                   | 

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Large Grid      | | Length     | 1
| Rotation         | Horizontal Only | | Height     | 4
| Required Support | None            | | Width      | 5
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

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min         | Max         | Read | Write | Device Specific Behaviours |
|----------------------------------------------------------------------|--------|-------------|-------------|------|-------|----------------------------|
| [Power](../wiki/Logic-Types#power)                                   | bool   | 0           | 1           | ✔    | ❌   |
| [Open](../wiki/Logic-Types#open)                                     | bool   | 0           | 1           | ✔    | ✔    | 
| [Mode](../wiki/Logic-Types#mode)                                     | bool   | 0           | 1           | ✔    | ✔    | Normal / Logic
| [Lock](../wiki/Logic-Types#lock)                                     | bool   | 0           | 1           | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                               | bool   |0            |1            | ✔    | ✔    | In mode 1, interacting will write opposite of `Open` to `Setting`. <br>If mode 1, Automatically updates to be equal to `Open` when state changes.
| [On](../wiki/Logic-Types#on)                                         | bool   | 0           | 1           | ✔    | ✔    |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int    | -1          | 10          | ✔    | ❌   |
| [Idle](../wiki/Logic-Types#idle)                                     | bool   | 0           | 1           | ✔    | ❌   | 1, If not moving. 0, If opening or closing. <!--✅Confirmed 27.9.2023✅-->
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int    | -324331872  | -324331872  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                       | int    |             |             | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode)|Name| Description |
|------|----------|----------------------------------|
| 0    | Operate  | Interacting will cause `Open` to invert its state.
| 1    | Logic    | Interacting will write the inverted value of `Open` to `Setting`. <br> `Setting` will update to equal `Open` when state changes.

| Connections             | Port     | Description   |
|-------------------------|----------|---------------|
| Data                    | 0
| Power                   | 1

---------------------------------------------------------------------------------------------------------------------------

### Structure (Composite Roll Cover)

* Airtight.
* The [Cartridge (Access Controller)](../wiki/Cartridges#cartridge-access-controller) can be used to restrict access.

| Composite Roll Cover |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/CompositeRollCover_BuildState0.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅11.11.2023✅-->
| Nameable    | ✔  <!--✅11.11.2023✅-->
| Prefab Hash | 1228794916
| Prefab Name | CompositeRollCover
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  | <!--℃-->
| [Max Pressure](../wiki/Physics#pressure-delta)   | 200kPa
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Door)](#kit-door) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)

| Placement        |            | | Dimensions |        |
|------------------|------------|-|------------|--------|
| Snapping         | Large Grid | | Length     | 
| Rotation         | Any        | | Height     | 
| Required Support | None       | | Width      | 

<details><summary>Show Inaccessible Data:</summary>    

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

| [Mode](../wiki/Logic-Types#mode)|Name| Description |
| ---- | -------- |-------------|
| 0    | Operate| 
| 1    | Logic  | 

</details>

---------------------------------------------------------------------------------------------------------------------------

### Structure (Manual Hatch)

> Can be welded using a [Welding Torch](../wiki/Tools#welding-torch) or [Arc Welder](../wiki/Tools#arc-welder) to lock it in the current state. Use the welder again to unlock.

* Airtight when fully built and closed.
* The [Cartridge (Access Controller)](../wiki/Cartridges#cartridge-access-controller) can be used to restrict access.[*](https://github.com/Niilo007/Stationeers-Research/issues/97)
* Using a [welder](../wiki/Tools#Welding-Torches) on the completed hatch, will lock it in place.
  * Using the [welder](../wiki/Tools#Welding-Torches) on the welded door, will un-weld it.

| Manual Hatch |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/StructureManualHatch_BuildState1.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅11.11.2023✅-->
| Nameable    | ✔  <!--✅11.11.2023✅-->
| Prefab Hash | -1808154199
| Prefab Name | StructureManualHatch
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA    | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA    | <!--℃-->
| [Max Pressure](../wiki/Physics#pressure-delta)   | 500kPa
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
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 7.5 vertex 7.5 2.5 7.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 2.5 7.5 vertex 0.0 2.5 7.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 7.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left
    outer loop vertex 0.0 0.0 7.5 vertex 0.0 2.5 7.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 2.5 0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right
    outer loop vertex 7.5 0.0 7.5 vertex 7.5 2.5 0.0 vertex 7.5 2.5 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 7.5 vertex 7.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 2.5 7.5 vertex 7.5 2.5 7.5 vertex 7.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom Aligner 1
    outer loop vertex 0.0 0.0 -1.25 vertex 7.5 2.5 -1.25 vertex 7.5 0.0 -1.25 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom Aligner 2
    outer loop vertex 0.0 0.0 -1.25 vertex 0.0 2.5 -1.25 vertex 7.5 2.5 -1.25 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Aligner 1 
    outer loop vertex 10 0.0 0.0 vertex 10 2.5 0 vertex 10 0.0 7.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Aligner 2
    outer loop vertex 10 0.0 7.5 vertex 10 2.5 0.0 vertex 10 2.5 7.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Aligner 1
    outer loop vertex -2.5 0.0 0.0 vertex -2.5 0.0 7.5 vertex -2.5 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Aligner 2
    outer loop vertex -2.5 0.0 7.5 vertex -2.5 2.5 7.5 vertex -2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top Aligner 1
    outer loop vertex 0.0 0.0 10 vertex 7.5 0.0 10 vertex 7.5 2.5 10 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top Aligner 2
    outer loop vertex 0.0 0.0 10 vertex 7.5 2.5 10 vertex 0.0 2.5 10 endloop
  endfacet
endsolid
```
</details>

<details><summary>Show Inaccessible Data:</summary>    

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type     | Min       | Max         | Read | Write | Device Specific Behaviours|
| --------------------------------------------------------------------- | ------ | ----------- | ----------- | ---- | ----- | ------------------ |
| [Power](../wiki/Logic-Types#power)                                    | bool   | 0           | 1           | ❌    | ❌   |
| [Open](../wiki/Logic-Types#open)                                      | bool   | 0           | 1           | ❌    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                                      | bool   | 0           | 1           | ❌    | ❌   | 
| [Lock](../wiki/Logic-Types#lock)                                      | bool   | 0           | 1           | ❌    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                                | bool   | 0           | 1           | ❌    | ❌   |
| [On](../wiki/Logic-Types#on)                                          | bool   | 0           | 1           | ❌    | ❌   |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                    | int    | -1          | -1          | ❌    | ❌   |
| [Idle](../wiki/Logic-Types#idle)                                      | bool   | 0           | 1           | ❌    | ❌   | 
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | -1808154199 | -1808154199 | ❌    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ❌    | ❌   |

| [Mode](../wiki/Logic-Types#mode)|Name| Description |
| ---- | -------- |-------------|
| 0    | Operate| 
| 1    | Logic  | 

</details>

---------------------------------------------------------------------------------------------------------------------------

### Structure (Manual Floor Hatch)

| Manual Floor Hatch |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/StructureManualFloorHatch_BuildState1.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | 
| Nameable    | 
| Prefab Hash | 1435578852
| Prefab Name | StructureManualFloorHatch
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | | <!--℃-->
| [Max Pressure](../wiki/Physics#pressure-delta)   | 500kPa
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
|Snapping| Large Grid|| Length | 3
|Rotation| Horizontal Only|| Height  | 1
|Required Support| None|| Width | 3
<details><summary>Show Dimensions:</summary>    

```stl

```
</details>

<details><summary>Show Inaccessible Data:</summary>    


</details>

---------------------------------------------------------------------------------------------------------------------------

## Kit (Blast Door)

| Kit (Blast Door) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/ItemKitBlastDoor.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅11.11.2023✅-->
| Nameable    | ❌ <!--✅11.11.2023✅-->
| Prefab Hash | -1755116240
| Prefab Name | ItemKitBlastDoor
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |
| --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)
| Time  |  | 
| Energy| 500 | 
| [Copper `Cu`](../wiki/Reagents#copper-cu-)|3g
| [Steel](../wiki/Reagents#Steel)|15g

---------------------------------------------------------------------------------------------------------------------------

### Structure (Blast Door)

> Airtight and almost undamageable, the original 'Millmar' series of blast door was designed by off-world mining giant [Recurso](../wiki/Factions#recurso-espaciais) to protect asteroid-mining facilities from nuclear-incident-level explosive decompression.
>
> Short of a pocket-sized singularity blinking into the local space-time frame, there is effectively no limit to the pressure these blast doors can contain - ideal for constructing airlocks in pressure-sensitive environments.

* Airtight when fully built and closed (`Open` = 0).
  * Not airtight when open (`Open` = 1), Or not completely built or destroyed.
* Can be force opened or closed with a [crowbar](../wiki/Tools#crowbars) if `Power` and `Lock` are 0.

| Blast Door|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/StructureBlastDoor_BuildState2.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅11.11.2023✅-->
| Nameable    | ✔  <!--✅11.11.2023✅-->
| Prefab Hash | 337416191
| Prefab Name | StructureBlastDoor
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!--℃-->
| [Max Pressure](../wiki/Physics#pressure-delta)   | NA
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Blast Door)](#kit-blast-door) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Steel Sheets](../wiki/Materials#Steel-sheets) | 3
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool| [Crowbar](../wiki/Tools#crowbars)
| Upgrade Cost | [Steel Sheets](../wiki/Materials#glass-sheets) | 3
|.............................................................|......................... | .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#Angle-Grinders)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 25W               | 25W 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Large Grid|| Length | 1
|Rotation| Any|| Height  | 4
|Required Support| None|| Width | 7
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 17.5 2.5 0.0 vertex 17.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 2.5 0.0 vertex 17.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 10 vertex 17.5 0.0 10 vertex 17.5 2.5 10 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 10 vertex 17.5 2.5 10 vertex 0.0 2.5 10 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Back
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 10 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Back
    outer loop vertex 0.0 0.0 10 vertex 0.0 2.5 10 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Front
    outer loop vertex 17.5 0.0 0.0 vertex 17.5 2.5 0 vertex 17.5 0.0 10 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Front
    outer loop vertex 17.5 0.0 10 vertex 17.5 2.5 0.0 vertex 17.5 2.5 10 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 0.0 vertex 17.5 0.0 0.0 vertex 0.0 0.0 10 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 10 vertex 17.5 0.0 0.0 vertex 17.5 0.0 10 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Right Side
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 10 vertex 17.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Right Side
    outer loop vertex 0.0 2.5 10 vertex 17.5 2.5 10 vertex 17.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 7.5 -2.5 1.25 vertex  6.25 0 1.25 vertex 5 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex 11.25 -1.5 1.25 vertex 12.5 0 1.25 vertex 10 0 1.25 endloop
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
| [RequiredPower](../wiki/Logic-Types#requiredpower)                    | int    | -1          | 25          | ✔    | ❌   |
| [Idle](../wiki/Logic-Types#idle)                                      | bool   | 0           | 1           | ✔    | ❌   | 1, If not moving. 0, If opening or closing.
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | 337416191   | 337416191   | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode)|Name| Description |
| ---- | -------- |-------------|
| 0    | Operate| Interacting will cause `Open` to invert its state.
| 1    | Logic  | Interacting will write the inverted value of `Open` to `Setting`. <br> `Setting` will update to equal `Open` when state changes.

| Connections             | Port     | Description |
|-------------------------|----------|-------------|
| Data                    | 0
| Power                   | 1

---------------------------------------------------------------------------------------------------------------------------

## Kit (Airlock)

> This kit produces a single [Airlock](#Structure-Airlock) portal.

| Kit (Airlock) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/ItemKitAirlock.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌  <!--✅11.11.2023✅-->
| Nameable    | ❌  <!--✅11.11.2023✅-->
| Prefab Hash | 964043875
| Prefab Name | ItemKitAirlock
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 |
| [Class](../wiki/Item-Classes#item-classes) | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  | 
| Energy| 500 | 
| [Gold `Au`](../wiki/Reagents#Gold-Au-) | 5g | 5g |
| [Copper `Cu`](../wiki/Reagents#Copper-Cu-) | 5g | 5g |
| [Steel](../wiki/Reagents#Steel) | 15g | 15g |

---------------------------------------------------------------------------------------------------------------------------

### Structure (Airlock)

> The standard airlock is a powered portal that forms the main component of an airlock chamber. As long as the airlock is not locked, it can be manually opened using a [crowbar](../wiki/Tools#crowbars).

* Airtight when fully built and closed (`Open` = 0).
  * Not airtight when open (`Open` = 1), Or not completely built or destroyed.
* Can be force opened or closed with a [crowbar](../wiki/Tools#crowbars) if `Power` and `Lock` are 0.

| Airlock|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/StructureAirlock_BuildState2.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅11.11.2023✅-->
| Nameable    | ✔  <!--✅11.11.2023✅-->
| Prefab Hash | -2105052344
| Prefab Name | StructureAirlock
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA    | <!--℃-->
| [Autoignition](../wiki/Autoignition) Temperature | NA    | <!--℃-->
| [Max Pressure](../wiki/Physics#pressure-delta)   | 1000kPa
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Airlock)](#kit-Airlock) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Steel Sheets](../wiki/Materials#Steel-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool| [Crowbar](../wiki/Tools#crowbars)
| Upgrade Cost | [Plastic Sheets](../wiki/Materials#Plastic-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#Angle-Grinders)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 25W               | 25W 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Large Grid|| Length | 1
|Rotation| Horizontal Only|| Height  | 4
|Required Support| None|| Width | 7
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 17.5 2.5 0.0 vertex 17.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 2.5 0.0 vertex 17.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 10 vertex 17.5 0.0 10 vertex 17.5 2.5 10 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 10 vertex 17.5 2.5 10 vertex 0.0 2.5 10 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Back
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 10 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Back
    outer loop vertex 0.0 0.0 10 vertex 0.0 2.5 10 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Front
    outer loop vertex 17.5 0.0 0.0 vertex 17.5 2.5 0 vertex 17.5 0.0 10 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Front
    outer loop vertex 17.5 0.0 10 vertex 17.5 2.5 0.0 vertex 17.5 2.5 10 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 0.0 vertex 17.5 0.0 0.0 vertex 0.0 0.0 10 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 10 vertex 17.5 0.0 0.0 vertex 17.5 0.0 10 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Right Side
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 10 vertex 17.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Right Side
    outer loop vertex 0.0 2.5 10 vertex 17.5 2.5 10 vertex 17.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 7.5 -2.5 1.25 vertex  6.25 0 1.25 vertex 5 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex 11.25 -1.5 1.25 vertex 12.5 0 1.25 vertex 10 0 1.25 endloop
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
| [RequiredPower](../wiki/Logic-Types#requiredpower)                    | int    | -1          | 25          | ✔    | ❌   |
| [Idle](../wiki/Logic-Types#idle)                                      | bool   | 0           | 1           | ✔    | ❌   | 1, If not moving. 0, If opening or closing.
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | -2105052344 | -2105052344 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode)|Name| Description |
| ---- | -------- |-------------|
| 0    | Operate| Interacting will cause `Open` to invert its state.
| 1    | Logic  | Interacting will write the inverted value of `Open` to `Setting`. <br> `Setting` will update to equal `Open` when state changes.

| Connections             | Port     | Description |
|-------------------------|----------|-------------|
| Data                    | 0
| Power                   | 1

---------------------------------------------------------------------------------------------------------------------------

## Kit (Interior Doors)

| Kit (Interior Doors) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/ItemKitInteriorDoors.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅11.11.2023✅-->
| Nameable    | ❌ <!--✅11.11.2023✅-->
| Prefab Hash | 1935945891
| Prefab Name | ItemKitInteriorDoors
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5        <!--✅11.11.2023✅-->
| [Class](../wiki/Item-Classes#item-classes)           | None | 0 <!--✅11.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅11.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ 
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ 

| Made In | [Autolathe](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)
| Time                                       | 
| Energy                                     | 500 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 5g  | 5g
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 3g  | 3g

---------------------------------------------------------------------------------------------------------------------------

### Structure (Interior Door Glass)

* Not airtight, even when closed.

| Interior Door Glass|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/StructureInteriorDoorGlass_BuildState1.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅11.11.2023✅-->
| Nameable    | ✔  <!--✅11.11.2023✅-->
| Prefab Hash | -2096421875
| Prefab Name | StructureInteriorDoorGlass
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
| [Max Pressure](../wiki/Physics#pressure-delta)   | NA
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Interior Doors)](#kit-Interior-doors) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
| Upgrade Cost | [Glass Sheets](../wiki/Materials#glass-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

| Placement        |                 | |Dimensions |      |
|------------------|-----------------|-|-----------|------|
| Snapping         | Large Grid      | | Length    | 1
| Rotation         | Horizontal Only | | Height    | 3
| Required Support | None            | | Width     | 3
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
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 7.5 vertex 7.5 2.5 7.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 2.5 7.5 vertex 0.0 2.5 7.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 7.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left
    outer loop vertex 0.0 0.0 7.5 vertex 0.0 2.5 7.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 2.5 0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right
    outer loop vertex 7.5 0.0 7.5 vertex 7.5 2.5 0.0 vertex 7.5 2.5 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 7.5 vertex 7.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 2.5 7.5 vertex 7.5 2.5 7.5 vertex 7.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom Aligner 1
    outer loop vertex 0.0 0.0 -1.25 vertex 7.5 2.5 -1.25 vertex 7.5 0.0 -1.25 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom Aligner 2
    outer loop vertex 0.0 0.0 -1.25 vertex 0.0 2.5 -1.25 vertex 7.5 2.5 -1.25 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Aligner 1 
    outer loop vertex 10 0.0 0.0 vertex 10 2.5 0 vertex 10 0.0 7.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Aligner 2
    outer loop vertex 10 0.0 7.5 vertex 10 2.5 0.0 vertex 10 2.5 7.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Aligner 1
    outer loop vertex -2.5 0.0 0.0 vertex -2.5 0.0 7.5 vertex -2.5 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Aligner 2
    outer loop vertex -2.5 0.0 7.5 vertex -2.5 2.5 7.5 vertex -2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top Aligner 1
    outer loop vertex 0.0 0.0 10 vertex 7.5 0.0 10 vertex 7.5 2.5 10 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top Aligner 2
    outer loop vertex 0.0 0.0 10 vertex 7.5 2.5 10 vertex 0.0 2.5 10 endloop
  endfacet
endsolid
```
</details>

<details><summary>Show Inaccessible Data:</summary>    

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type     | Min       | Max         | Read | Write | Device Specific Behaviours|
| ---------------------------------------------------------------------- | ------ | ----------- | ----------- | ---- | ----- | ------------------ |
| [Power](../wiki/Logic-Types#power)                                    | bool   | 0           | 1           | ❌    | ❌   |
| [Open](../wiki/Logic-Types#open)                                      | bool   | 0           | 1           | ❌    | ❌   | The state of the door.
| [Mode](../wiki/Logic-Types#mode)                                      | bool   | 0           | 1           | ❌    | ❌   | Normal / Logic
| [Lock](../wiki/Logic-Types#lock)                                      | bool   | 0           | 1           | ❌    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                                | bool   | 0           | 1           | ❌    | ❌   |
| [On](../wiki/Logic-Types#on)                                          | bool   | 0           | 1           | ❌    | ❌   |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                    | int    | -1          | -1          | ❌    | ❌   |
| [Idle](../wiki/Logic-Types#idle)                                      | bool   | 0           | 1           | ❌    | ❌   | 1, If not moving. 0, If opening or closing. 
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | -2096421875 | -2096421875 | ❌    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ❌    | ❌   |

| [Mode](../wiki/Logic-Types#mode)|Name| Description |
| ---- | -------- |-------------|
| 0    | Operate  | 
| 1    | Logic    | 

</details>

---------------------------------------------------------------------------------------------------------------------------

### Structure (Interior Door Padded)

* Not airtight, even when closed.
* Matches the thickness and pattern of [Wall (Padding)]().

| Interior Door Padded|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/StructureInteriorDoorPadded_BuildState1.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅11.11.2023✅-->
| Nameable    | ✔  <!--✅11.11.2023✅-->
| Prefab Hash | 847461335
| Prefab Name | StructureInteriorDoorPadded
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
| [Max Pressure](../wiki/Physics#pressure-delta)   | NA
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Interior Doors)](#kit-Interior-doors) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
| Upgrade Cost | [Plastic Sheets](../wiki/Materials#Plastic-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

| Placement        |                 | |Dimensions |      |
|------------------|-----------------|-|-----------|------|
| Snapping         | Large Grid      | | Length    | 1
| Rotation         | Horizontal Only | | Height    | 3
| Required Support | None            | | Width     | 3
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
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 7.5 vertex 7.5 2.5 7.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 2.5 7.5 vertex 0.0 2.5 7.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 7.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left
    outer loop vertex 0.0 0.0 7.5 vertex 0.0 2.5 7.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 2.5 0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right
    outer loop vertex 7.5 0.0 7.5 vertex 7.5 2.5 0.0 vertex 7.5 2.5 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 7.5 vertex 7.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 2.5 7.5 vertex 7.5 2.5 7.5 vertex 7.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom Aligner 1
    outer loop vertex 0.0 0.0 -1.25 vertex 7.5 2.5 -1.25 vertex 7.5 0.0 -1.25 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom Aligner 2
    outer loop vertex 0.0 0.0 -1.25 vertex 0.0 2.5 -1.25 vertex 7.5 2.5 -1.25 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Aligner 1 
    outer loop vertex 10 0.0 0.0 vertex 10 2.5 0 vertex 10 0.0 7.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Aligner 2
    outer loop vertex 10 0.0 7.5 vertex 10 2.5 0.0 vertex 10 2.5 7.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Aligner 1
    outer loop vertex -2.5 0.0 0.0 vertex -2.5 0.0 7.5 vertex -2.5 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Aligner 2
    outer loop vertex -2.5 0.0 7.5 vertex -2.5 2.5 7.5 vertex -2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top Aligner 1
    outer loop vertex 0.0 0.0 10 vertex 7.5 0.0 10 vertex 7.5 2.5 10 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top Aligner 2
    outer loop vertex 0.0 0.0 10 vertex 7.5 2.5 10 vertex 0.0 2.5 10 endloop
  endfacet
endsolid
```
</details>

<details><summary>Show Inaccessible Data:</summary>    

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type     | Min       | Max         | Read | Write | Device Specific Behaviours|
| ---------------------------------------------------------------------- | ------ | ----------- | ----------- | ---- | ----- | ------------------ |
| [Power](../wiki/Logic-Types#power)                                    | bool   | 0           | 1           | ❌    | ❌   |
| [Open](../wiki/Logic-Types#open)                                      | bool   | 0           | 1           | ❌    | ❌   | The state of the door.
| [Mode](../wiki/Logic-Types#mode)                                      | bool   | 0           | 1           | ❌    | ❌   | Normal / Logic
| [Lock](../wiki/Logic-Types#lock)                                      | bool   | 0           | 1           | ❌    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                                | bool   | 0           | 1           | ❌    | ❌   |
| [On](../wiki/Logic-Types#on)                                          | bool   | 0           | 1           | ❌    | ❌   |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                    | int    | -1          | -1          | ❌    | ❌   |
| [Idle](../wiki/Logic-Types#idle)                                      | bool   | 0           | 1           | ❌    | ❌   | 1, If not moving. 0, If opening or closing. 
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | 847461335   | 847461335   | ❌    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ❌    | ❌   |

| [Mode](../wiki/Logic-Types#mode)|Name| Description |
| ---- | -------- |-------------|
| 0    | Operate  | 
| 1    | Logic    | 

</details>

---------------------------------------------------------------------------------------------------------------------------

### Structure (Interior Door Padded Thin)

* Not airtight, even when closed.
* Matches the thickness and pattern of [Wall (Padding Thin)]().

| Interior Door Padded Thin|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/StructureInteriorDoorPaddedThin_BuildState1.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅11.11.2023✅-->
| Nameable    | ✔  <!--✅11.11.2023✅-->
| Prefab Hash | 1981698201
| Prefab Name | StructureInteriorDoorPaddedThin
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
| [Max Pressure](../wiki/Physics#pressure-delta)   | NA
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Interior Doors)](#kit-Interior-doors) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
| Upgrade Cost | [Plastic Sheets](../wiki/Materials#Plastic-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

| Placement        |                 | |Dimensions |      |
|------------------|-----------------|-|-----------|------|
| Snapping         | Large Grid      | | Length    | 1
| Rotation         | Horizontal Only | | Height    | 3
| Required Support | None            | | Width     | 3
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
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 7.5 vertex 7.5 2.5 7.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 2.5 7.5 vertex 0.0 2.5 7.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 7.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left
    outer loop vertex 0.0 0.0 7.5 vertex 0.0 2.5 7.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 2.5 0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right
    outer loop vertex 7.5 0.0 7.5 vertex 7.5 2.5 0.0 vertex 7.5 2.5 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 7.5 vertex 7.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 2.5 7.5 vertex 7.5 2.5 7.5 vertex 7.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom Aligner 1
    outer loop vertex 0.0 0.0 -1.25 vertex 7.5 2.5 -1.25 vertex 7.5 0.0 -1.25 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom Aligner 2
    outer loop vertex 0.0 0.0 -1.25 vertex 0.0 2.5 -1.25 vertex 7.5 2.5 -1.25 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Aligner 1 
    outer loop vertex 10 0.0 0.0 vertex 10 2.5 0 vertex 10 0.0 7.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Aligner 2
    outer loop vertex 10 0.0 7.5 vertex 10 2.5 0.0 vertex 10 2.5 7.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Aligner 1
    outer loop vertex -2.5 0.0 0.0 vertex -2.5 0.0 7.5 vertex -2.5 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Aligner 2
    outer loop vertex -2.5 0.0 7.5 vertex -2.5 2.5 7.5 vertex -2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top Aligner 1
    outer loop vertex 0.0 0.0 10 vertex 7.5 0.0 10 vertex 7.5 2.5 10 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top Aligner 2
    outer loop vertex 0.0 0.0 10 vertex 7.5 2.5 10 vertex 0.0 2.5 10 endloop
  endfacet
endsolid
```
</details>

<details><summary>Show Inaccessible Data:</summary>    

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type     | Min       | Max         | Read | Write | Device Specific Behaviours|
| ---------------------------------------------------------------------- | ------ | ----------- | ----------- | ---- | ----- | ------------------ |
| [Power](../wiki/Logic-Types#power)                                    | bool   | 0           | 1           | ❌    | ❌   |
| [Open](../wiki/Logic-Types#open)                                      | bool   | 0           | 1           | ❌    | ❌   | The state of the door.
| [Mode](../wiki/Logic-Types#mode)                                      | bool   | 0           | 1           | ❌    | ❌   | Normal / Logic
| [Lock](../wiki/Logic-Types#lock)                                      | bool   | 0           | 1           | ❌    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                                | bool   | 0           | 1           | ❌    | ❌   |
| [On](../wiki/Logic-Types#on)                                          | bool   | 0           | 1           | ❌    | ❌   |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                    | int    | -1          | -1          | ❌    | ❌   |
| [Idle](../wiki/Logic-Types#idle)                                      | bool   | 0           | 1           | ❌    | ❌   | 1, If not moving. 0, If opening or closing. 
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | 1981698201  | 1981698201  | ❌    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ❌    | ❌   |

| [Mode](../wiki/Logic-Types#mode)|Name| Description |
| ---- | -------- |-------------|
| 0    | Operate  | 
| 1    | Logic    | 

</details>

---------------------------------------------------------------------------------------------------------------------------

### Structure (Interior Door Triangle)

* Not airtight, even when closed.

| Interior Door Triangle |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/StructureInteriorDoorTriangle_BuildState1.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅11.11.2023✅-->
| Nameable    | ✔  <!--✅11.11.2023✅-->
| Prefab Hash | -1182923101
| Prefab Name | StructureInteriorDoorTriangle
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
| [Max Pressure](../wiki/Physics#pressure-delta)   | NA
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Interior Doors)](#kit-Interior-doors) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
| Upgrade Cost | [Plastic Sheets](../wiki/Materials#Plastic-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

| Placement        |                 | |Dimensions |      |
|------------------|-----------------|-|-----------|------|
| Snapping         | Large Grid      | | Length    | 1
| Rotation         | Horizontal Only | | Height    | 3
| Required Support | None            | | Width     | 3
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
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 7.5 vertex 7.5 2.5 7.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 2.5 7.5 vertex 0.0 2.5 7.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 7.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left
    outer loop vertex 0.0 0.0 7.5 vertex 0.0 2.5 7.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 2.5 0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right
    outer loop vertex 7.5 0.0 7.5 vertex 7.5 2.5 0.0 vertex 7.5 2.5 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 7.5 vertex 7.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 2.5 7.5 vertex 7.5 2.5 7.5 vertex 7.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom Aligner 1
    outer loop vertex 0.0 0.0 -1.25 vertex 7.5 2.5 -1.25 vertex 7.5 0.0 -1.25 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom Aligner 2
    outer loop vertex 0.0 0.0 -1.25 vertex 0.0 2.5 -1.25 vertex 7.5 2.5 -1.25 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Aligner 1 
    outer loop vertex 10 0.0 0.0 vertex 10 2.5 0 vertex 10 0.0 7.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Aligner 2
    outer loop vertex 10 0.0 7.5 vertex 10 2.5 0.0 vertex 10 2.5 7.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Aligner 1
    outer loop vertex -2.5 0.0 0.0 vertex -2.5 0.0 7.5 vertex -2.5 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Aligner 2
    outer loop vertex -2.5 0.0 7.5 vertex -2.5 2.5 7.5 vertex -2.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top Aligner 1
    outer loop vertex 0.0 0.0 10 vertex 7.5 0.0 10 vertex 7.5 2.5 10 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top Aligner 2
    outer loop vertex 0.0 0.0 10 vertex 7.5 2.5 10 vertex 0.0 2.5 10 endloop
  endfacet
endsolid
```
</details>

<details><summary>Show Inaccessible Data:</summary>    

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type     | Min       | Max         | Read | Write | Device Specific Behaviours|
| ---------------------------------------------------------------------- | ------ | ----------- | ----------- | ---- | ----- | ------------------ |
| [Power](../wiki/Logic-Types#power)                                    | bool   | 0           | 1           | ❌    | ❌   |
| [Open](../wiki/Logic-Types#open)                                      | bool   | 0           | 1           | ❌    | ❌   | The state of the door.
| [Mode](../wiki/Logic-Types#mode)                                      | bool   | 0           | 1           | ❌    | ❌   | Normal / Logic
| [Lock](../wiki/Logic-Types#lock)                                      | bool   | 0           | 1           | ❌    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                                | bool   | 0           | 1           | ❌    | ❌   |
| [On](../wiki/Logic-Types#on)                                          | bool   | 0           | 1           | ❌    | ❌   |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                    | int    | -1          | -1          | ❌    | ❌   |
| [Idle](../wiki/Logic-Types#idle)                                      | bool   | 0           | 1           | ❌    | ❌   | 1, If not moving. 0, If opening or closing. 
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | -1182923101 | -1182923101 | ❌    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ❌    | ❌   |

| [Mode](../wiki/Logic-Types#mode)|Name| Description |
| ---- | -------- |-------------|
| 0    | Operate  | 
| 1    | Logic    | 

</details>

---------------------------------------------------------------------------------------------------------------------------

## Kit (Hangar Door)

> Modular door pieces for creating large hangar doors.

| Kit (Hangar Door) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/ItemKitAirlockGate.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔   <!--✅11.11.2023✅-->
| Nameable    | ❌  <!--✅11.11.2023✅-->
| Prefab Hash | 682546947
| Prefab Name | ItemKitAirlockGate
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 |
| [Class](../wiki/Item-Classes#item-classes) | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  | 
| Energy| 500 | 
| [Gold `Au`](../wiki/Reagents#Gold-Au-) | 5g | 5g |
| [Copper `Cu`](../wiki/Reagents#Copper-Cu-) | 5g | 5g |
| [Steel](../wiki/Reagents#Steel) | 25g | 25g |

---------------------------------------------------------------------------------------------------------------------------

### Structure (Small Hangar Door)

> 1 x 1 modular door piece for building hangar doors.

* Airtight when fully built and closed (`Open` = 0).
  * Not airtight when open (`Open` = 1), Or not completely built or destroyed.
* Can be force opened or closed with a [crowbar](../wiki/Tools#crowbars) if `Power` and `Lock` are 0.

| Small Hangar Door|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/StructureAirlockGate.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅11.11.2023✅-->
| Nameable    | ✔  <!--✅11.11.2023✅-->
| Prefab Hash | 1736080881
| Prefab Name | StructureAirlockGate
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
| [Max Pressure](../wiki/Physics#pressure-delta)   | 
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Hangar Door)](#kit-hangar-door) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 25W               | 25W 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Large Grid|| Length | 1
|Rotation| Horizontal Only|| Height  | 6
|Required Support| None|| Width | 4
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 10 2.5 0.0 vertex 10 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 2.5 0.0 vertex 10 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 15 vertex 10 0.0 15 vertex 10 2.5 15 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 15 vertex 10 2.5 15 vertex 0.0 2.5 15 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 15 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 15 vertex 0.0 2.5 15 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 10 0.0 0.0 vertex 10 2.5 0 vertex 10 0.0 15 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 10 0.0 15 vertex 10 2.5 0.0 vertex 10 2.5 15 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 0.0 vertex 10 0.0 0.0 vertex 0.0 0.0 15 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 15 vertex 10 0.0 0.0 vertex 10 0.0 15 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back Side
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 15 vertex 10 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back Side
    outer loop vertex 0.0 2.5 15 vertex 10 2.5 15 vertex 10 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex 5 1.25 15 vertex 3.75 1.25 16.25 vertex 2.5 1.25 15 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 8.75 1.25 15 vertex 10 1.25 17.5 vertex 7.5 1.25 17.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side Aligner 1
    outer loop vertex 12.5 0.0 0.0 vertex 12.5 2.5 0 vertex 12.5 0.0 15 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side Aligner 2
    outer loop vertex 12.5 0.0 15 vertex 12.5 2.5 0.0 vertex 12.5 2.5 15 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom Aligner 1
    outer loop vertex 0.0 0.0 -1.25 vertex 10 2.5 -1.25 vertex 10 0.0 -1.25 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom Aligner 2
    outer loop vertex 0.0 0.0 -1.25 vertex 0.0 2.5 -1.25 vertex 10 2.5 -1.25 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front Aligner 1
    outer loop vertex 0.0 -10 0.0 vertex 0 -10 0.0 vertex 0.0 -10 0 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front Aligner 2
    outer loop vertex 0.0 -10 0 vertex 0 -10 0.0 vertex 0 -10 0 endloop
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
| [RequiredPower](../wiki/Logic-Types#requiredpower)                    | int    | -1          | 25          | ✔    | ❌   |
| [Idle](../wiki/Logic-Types#idle)                                      | bool   | 0           | 1           | ✔    | ❌   | 1, If not moving. 0, If opening or closing.
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | 1736080881  | 1736080881  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode)|Name| Description |
| ---- | -------- |-------------|
| 0    | Operate| Interacting will cause `Open` to invert its state.
| 1    | Logic  | Interacting will write the inverted value of `Open` to `Setting`. <br> `Setting` will update to equal `Open` when state changes.

| Connections             | Port     | Description |
|-------------------------|----------|-------------|
| Data                    | 0
| Power                   | 1

---------------------------------------------------------------------------------------------------------------------------

### Structure (Medium Hangar Door)

> 1 x 2 modular door piece for building hangar doors

* Airtight when fully built and closed (`Open` = 0).
  * Not airtight when open (`Open` = 1), Or not completely built or destroyed.
* Can be force opened or closed with a [crowbar](../wiki/Tools#crowbars) if `Power` and `Lock` are 0.

| Medium Hangar Door|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/StructureMediumHangerDoor_BuildState1.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅11.11.2023✅-->
| Nameable    | ✔  <!--✅11.11.2023✅-->
| Prefab Hash | -566348148
| Prefab Name | StructureMediumHangerDoor
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA
| [Max Pressure](../wiki/Physics#pressure-delta)   | 
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Hangar Door)](#kit-hangar-door) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Steel Sheets](../wiki/Materials#Steel-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 25W               | 25W 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Large Grid|| Length | 1
|Rotation| Horizontal Only|| Height  | 10
|Required Support| None|| Width | 4
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 10 2.5 0.0 vertex 10 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 2.5 0.0 vertex 10 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 25 vertex 10 0.0 25 vertex 10 2.5 25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 25 vertex 10 2.5 25 vertex 0.0 2.5 25 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 25 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 25 vertex 0.0 2.5 25 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 10 0.0 0.0 vertex 10 2.5 0 vertex 10 0.0 25 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 10 0.0 25 vertex 10 2.5 0.0 vertex 10 2.5 25 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 0.0 vertex 10 0.0 0.0 vertex 0.0 0.0 25 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 25 vertex 10 0.0 0.0 vertex 10 0.0 25 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back Side
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 25 vertex 10 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back Side
    outer loop vertex 0.0 2.5 25 vertex 10 2.5 25 vertex 10 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex 5 1.25 25 vertex 3.75 1.25 26.25 vertex 2.5 1.25 25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 8.75 1.25 25 vertex 10 1.25 27.5 vertex 7.5 1.25 27.5 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom Aligner 1
    outer loop vertex 0.0 0.0 -1.25 vertex 10 2.5 -1.25 vertex 10 0.0 -1.25 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom Aligner 2
    outer loop vertex 0.0 0.0 -1.25 vertex 0.0 2.5 -1.25 vertex 10 2.5 -1.25 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side Aligner 1
    outer loop vertex -7.5 2.5 0.0 vertex -7.5 2.5 25 vertex -7.5 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side Aligner 2
    outer loop vertex -7.5 2.5 25 vertex -7.5 2.5 25 vertex -7.5 2.5 0.0 endloop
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
| [RequiredPower](../wiki/Logic-Types#requiredpower)                    | int    | -1          | 25          | ✔    | ❌   |
| [Idle](../wiki/Logic-Types#idle)                                      | bool   | 0           | 1           | ✔    | ❌   | 1, If not moving. 0, If opening or closing.
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | -566348148  | -566348148  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode)|Name| Description |
| ---- | -------- |-------------|
| 0    | Operate| Interacting will cause `Open` to invert its state.
| 1    | Logic  | Interacting will write the inverted value of `Open` to `Setting`. <br> `Setting` will update to equal `Open` when state changes.

| Connections             | Port     | Description |
|-------------------------|----------|-------------|
| Data                    | 0
| Power                   | 1

---------------------------------------------------------------------------------------------------------------------------

### Structure (Large Hangar Door)

> 1 x 3 modular door piece for building hangar doors.

* Airtight when fully built and closed (`Open` = 0).
  * Not airtight when open (`Open` = 1), Or not completely built or destroyed.
* Can be force opened or closed with a [crowbar](../wiki/Tools#crowbars) if `Power` and `Lock` are 0.

| Large Hangar Door|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Door/StructureLargeHangerDoor_BuildState1.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅11.11.2023✅-->
| Nameable    | ✔  <!--✅11.11.2023✅-->
| Prefab Hash | -1351081801
| Prefab Name | StructureLargeHangerDoor
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA
| [Max Pressure](../wiki/Physics#pressure-delta)   | 
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Hangar Door)](#kit-hangar-door) | 3
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Steel Sheets](../wiki/Materials#Steel-sheets) | 3
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 25W               | 25W 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Large Grid|| Length | 1
|Rotation| Horizontal Only|| Height  | 14
|Required Support| None|| Width | 4
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 10 2.5 0.0 vertex 10 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 2.5 0.0 vertex 10 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 35 vertex 10 0.0 35 vertex 10 2.5 35 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 35 vertex 10 2.5 35 vertex 0.0 2.5 35 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 35 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 35 vertex 0.0 2.5 35 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 10 0.0 0.0 vertex 10 2.5 0 vertex 10 0.0 35 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 10 0.0 35 vertex 10 2.5 0.0 vertex 10 2.5 35 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 0.0 vertex 10 0.0 0.0 vertex 0.0 0.0 35 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 35 vertex 10 0.0 0.0 vertex 10 0.0 35 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back Side
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 35 vertex 10 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back Side
    outer loop vertex 0.0 2.5 35 vertex 10 2.5 35 vertex 10 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex 5 1.25 35 vertex 3.75 1.25 36.25 vertex 2.5 1.25 35 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 8.75 1.25 35 vertex 10 1.25 37.5 vertex 7.5 1.25 37.5 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom Aligner 1
    outer loop vertex 0.0 0.0 -1.25 vertex 10 2.5 -1.25 vertex 10 0.0 -1.25 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom Aligner 2
    outer loop vertex 0.0 0.0 -1.25 vertex 0.0 2.5 -1.25 vertex 10 2.5 -1.25 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side Aligner 1
    outer loop vertex 12.5 0.0 0.0 vertex 12.5 2.5 0 vertex 12.5 0.0 35 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side Aligner 2
    outer loop vertex 12.5 0.0 35 vertex 12.5 2.5 0.0 vertex 12.5 2.5 35 endloop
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
| [RequiredPower](../wiki/Logic-Types#requiredpower)                    | int    | -1          | 25          | ✔    | ❌   |
| [Idle](../wiki/Logic-Types#idle)                                      | bool   | 0           | 1           | ✔    | ❌   | 1, If not moving. 0, If opening or closing.
| [PrefabHash](../wiki/Logic-Types#prefabhash)                          | int    | -1351081801 | -1351081801 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                        | int    |             |             | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode)|Name| Description |
| ---- | -------- |-------------|
| 0    | Operate| Interacting will cause `Open` to invert its state.
| 1    | Logic  | Interacting will write the inverted value of `Open` to `Setting`. <br> `Setting` will update to equal `Open` when state changes.

| Connections             | Port     | Description |
|-------------------------|----------|-------------|
| Data                    | 0
| Power                   | 1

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
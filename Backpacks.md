* [Home](../wiki)
* [Belts](../wiki/Belts#Belts)
* [Backpacks](../wiki/Backpacks#backpacks)
  * [Hardsuit Backpack](../wiki/Backpacks#hardsuit-backpack)
  * [Mining Backpack](../wiki/Backpacks#mining-backpack)
  * [Hard Mining Backpack](../wiki/Backpacks#Hard-mining-backpack)
  * [Jetpacks](../wiki/Backpacks#Jetpacks)
    * [Jetpack Basic](../wiki/Backpacks#jetpack-basic)
    * [Hardsuit Jetpack](../wiki/Backpacks#hardsuit-jetpack)
    * [Spacepack](../wiki/Backpacks#Spacepack)

------------------------------------------------------------------------------------------------------------------

# Backpacks

Backpacks and jetpacks are worn on the back slot for extra storage slots.

------------------------------------------------------------------------------------------------------------------

## Hardsuit Backpack

> This backpack can be useful when you are working inside and don't need to fly around.

| Hardsuit Backpack |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemHardBackpack.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Back%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 374891127
| Prefab Name | ItemHardBackpack
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Back      | 3
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Clothing  | 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300℃  -->

| Made In | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory)|
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time | || | 
| Energy| 1500|
| [Steel](../wiki/Reagents#steel) | 15g| 
| [Stellite](../wiki/Reagents#Stellite)| 5g| 
| [Astroloy](../wiki/Reagents#Astroloy)| 5g| 

| Slot | Name        | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name        | [Class](../wiki/Item-Classes) | Icon |
| ---- | ----------- | ----------------------------- | ---- | ------- | ---- | ----------- | ----------------------------- | ---- |
| 0    | NoneSlot    | None                          |      |         | 1    | NoneSlot    | None
| 2    | NoneSlot    | None                          |      |         | 3    | NoneSlot    | None
| 4    | NoneSlot    | None                          |      |         | 5    | NoneSlot    | None
| 6    | NoneSlot    | None                          |      |         | 7    | NoneSlot    | None
| 8    | NoneSlot    | None                          |      |         | 9    | NoneSlot    | None
| 10   | NoneSlot    | None                          |      |         | 11   | NoneSlot    | None

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#Occupied)                                | bool   | 0          | 1          | ✔    | ❌   | 0-11
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                        | int    |            |            | ✔    | ❌   | 0-11
| [Quantity](../wiki/Logic-Types#Quantity)                                |        | 0          |            | ✔    | ❌   | 0-11
| [Damage](../wiki/Logic-Types#Damage)                                    | float  | 0          | 1          | ✔    | ❌   | 0-11
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0-11
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |        | 0          |            | ✔    | ❌   | 0-11

------------------------------------------------------------------------------------------------------------------

## Mining Backpack

| Mining Backpack |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemMiningBackPack.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Back%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -1650383245
| Prefab Name | ItemMiningBackPack
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes)           | Back     | 3
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Clothing | 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!-- 300℃  -->

| Made In |[Tool Manufactory T1](../wiki/Fabricators#structure-tool-manufactory) | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory)|
| --- | --- |--- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState4.png "Tool Manufactory T1")](../wiki/Fabricators#structure-tool-manufactory)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time | || | 
| Energy| 800 | | | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)  | 6g|6g|

| Slot | Name        | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name        | [Class](../wiki/Item-Classes) | Icon |
| ---- | ----------- | ----------------------------- | ---- | ------- | ---- | ----------- | ----------------------------- | ---- |
| 0    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 1    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 2    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 3    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 4    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 5    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 6    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 7    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 8    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 9    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 10   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 11   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 12   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 13   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 14   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 15   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 16   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 17   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 18   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 19   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 20   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 21   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 22   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 23   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|

------------------------------------------------------------------------------------------------------------------

## Hard Mining Backpack

| Hard Mining Backpack |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemHardMiningBackPack.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Back%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 900366130
| Prefab Name | ItemHardMiningBackPack
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Back     | 3
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Clothing | 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!-- 300℃  -->
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                          | NA
| Sell Price                         | €100.00

| Made In |[Tool Manufactory T1](../wiki/Fabricators#structure-tool-manufactory) | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory)|
| --- | --- |--- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState4.png "Tool Manufactory T1")](../wiki/Fabricators#structure-tool-manufactory)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time                                    | 
| Energy                                  | 1000        <!--✅28.12.2023✅-->
| [Steel](../wiki/Reagents#steel)         | 6g   | 6g | <!--✅28.12.2023✅-->
| [Invar](../wiki/Reagents#Invar)         | 1g   | 1g | <!--✅28.12.2023✅-->

| Slot | Name        | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name        | [Class](../wiki/Item-Classes) | Icon |
| ---- | ----------- | ----------------------------- | ---- | ------- | ---- | ----------- | ----------------------------- | ---- |
| 0    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 1    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 2    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 3    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 4    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 5    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 6    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 7    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 8    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 9    | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 10   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 11   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 12   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 13   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 14   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 15   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 16   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 17   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 18   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 19   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 20   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 21   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 22   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 23   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 24   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 25   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|
| 26   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 27   | Ore         | [Ore](../wiki/ores#ores)      | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|

------------------------------------------------------------------------------------------------------------------

## Jetpacks

------------------------------------------------------------------------------------------------------------------

### Jetpack Basic

> The basic [CHAC](../wiki/Factions#chac) jetpack isn't 'technically' a jetpack, it's a gas thruster. It can be powered by any gas, so long as the internal pressure of the [canister](../wiki/Gas-Canisters) is higher than the ambient external pressure. If the external pressure is greater, the spacepack will not function.
>
> Indispensable for building, mining and general movement, it has ten storage slots and lets [Stationeers](../wiki/Factions#stationeers) fly at 3m/s, compared to the more powerful [Hardsuit Jetpack](#Hardsuit-Jetpack). Adjusting the thrust value alters your rate of acceleration, while activating the stabilizer causes the spacepack to hover when a given height is reached.
>
> USE: 'J' to activate; 'space' to fly up; 'left ctrl' to descend; and 'WASD' to move.

| Jetpack Basic |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemJetpackBasic.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Back%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 1969189000
| Prefab Name | ItemJetpackBasic
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes)           | Back      | 3
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Clothing  | 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!-- 300℃  -->

| Made In |[Tool Manufactory T1](../wiki/Fabricators#structure-tool-manufactory) | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory)|
| --- | --- |--- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState4.png "Tool Manufactory T1")](../wiki/Fabricators#structure-tool-manufactory)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time | || | 
| Energy| 1500 | | | 
| [Gold `Au`](../wiki/Reagents#Gold-au-)  | 2g |2g |
| [Steel](../wiki/Reagents#Steel)         | 10g|10g|
| [Lead `Pb`](../wiki/Reagents#Lead-pb-)  | 5g |5g |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Activate](../wiki/Logic-Types#Activate)                  |        | 0          | 0          | ✔    | ❌   | Unknown
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | Stabilizer

| Slot | Name        | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name        | [Class](../wiki/Item-Classes) | Icon |
| ---- | ----------- | ----------------------------- | ---- | ------- | ---- | ----------- | ----------------------------- | ---- |
| 0    | Propellant  | [Gas Canister](../wiki/Gas-Canisters)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Gas%20Canister%2070x70.png)|| 1    | NoneSlot    | None
| 2    | NoneSlot    | None                          |      |         | 3    | NoneSlot    | None
| 4    | NoneSlot    | None                          |      |         | 5    | NoneSlot    | None
| 6    | NoneSlot    | None                          |      |         | 7    | NoneSlot    | None
| 8    | NoneSlot    | None                          |      |         | 9    | NoneSlot    | None

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#Occupied)                                | bool   | 0          | 1          | ✔    | ❌   | 0-9
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                        | int    |            |            | ✔    | ❌   | 0-9
| [Quantity](../wiki/Logic-Types#Quantity)                                |        | 0          |            | ✔    | ❌   | 0-9
| [Damage](../wiki/Logic-Types#Damage)                                    | float  | 0          | 1          | ✔    | ❌   | 0-9
| [Pressure](../wiki/Logic-Types#Pressure-1)                              | float  | 0          |            | ✔    | ❌   | 0
| [Temperature](../wiki/Logic-Types#Temperature-1)                        | float  | 0          |            | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0-9
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |        | 0          |            | ✔    | ❌   | 0-9

------------------------------------------------------------------------------------------------------------------

### Hardsuit Jetpack

> The [Norsec](../wiki/Factions#norsec) jetpack isn't 'technically' a jetpack at all, it's a gas thruster. It can be powered by any gas, so long as the internal pressure of the [canister](../wiki/Gas-Canisters) is higher than the ambient external pressure. If the external pressure is greater, the spacepack will not function. Adjusting the thrust value alters your rate of acceleration, while activating the stablizer causes the spacepack to hover when a given height is reached.
>
> The hardsuit jetpack is capable of much higher speeds than the [Jetpack Basic](#Jetpack-Basic) - up to 15m/s. Indispensable for building, mining and general movement, it has fourteen storage slots.
>
> USE: 'J' to activate; 'space' to fly up; 'left ctrl' to descend; and 'WASD' to move.

| Hardsuit Jetpack |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemHardJetpack.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Back%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -412551656
| Prefab Name | ItemHardJetpack
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Back      | 3
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Clothing  | 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!-- 300℃  -->

| Made In | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory)|
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time | || | 
| Energy| 1750|
| [Steel](../wiki/Reagents#steel)      | 20g| 
| [Waspaloy](../wiki/Reagents#Waspaloy)| 8g| 
| [Stellite](../wiki/Reagents#Stellite)| 8g| 
| [Astroloy](../wiki/Reagents#Astroloy)| 8g| 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Activate](../wiki/Logic-Types#Activate)                  |        | 0          | 0          | ✔    | ❌   | Unknown
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | Stabilizer

| Slot | Name        | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name        | [Class](../wiki/Item-Classes) | Icon |
| ---- | ----------- | ----------------------------- | ---- | ------- | ---- | ----------- | ----------------------------- | ---- |
| 0    | Propellant  | [Gas Canister](../wiki/Gas-Canisters)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Gas%20Canister%2070x70.png)|| 1    | NoneSlot    | None
| 2    | NoneSlot    | None                          |      |         | 3    | NoneSlot    | None
| 4    | NoneSlot    | None                          |      |         | 5    | NoneSlot    | None
| 6    | NoneSlot    | None                          |      |         | 7    | NoneSlot    | None
| 8    | NoneSlot    | None                          |      |         | 9    | NoneSlot    | None
| 10   | NoneSlot    | None                          |      |         | 11   | NoneSlot    | None
| 12   | NoneSlot    | None                          |      |         | 13   | NoneSlot    | None
| 14   | NoneSlot    | None

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#Occupied)                                | bool   | 0          | 1          | ✔    | ❌   | 0-14
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                        | int    |            |            | ✔    | ❌   | 0-14
| [Quantity](../wiki/Logic-Types#Quantity)                                |        | 0          |            | ✔    | ❌   | 0-14
| [Damage](../wiki/Logic-Types#Damage)                                    | float  | 0          | 1          | ✔    | ❌   | 0-14
| [Pressure](../wiki/Logic-Types#Pressure-1)                              | float  | 0          |            | ✔    | ❌   | 0
| [Temperature](../wiki/Logic-Types#Temperature-1)                        | float  | 0          |            | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0-14
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |        | 0          |            | ✔    | ❌   | 0-14

------------------------------------------------------------------------------------------------------------------

### Spacepack

> The basic [CHAC](../wiki/Factions#chac) spacepack isn't 'technically' a jetpack, it's a gas thruster. It can be powered by any gas, so long as the internal pressure of the [canister](../wiki/Gas-Canisters) is higher than the ambient external pressure. If the external pressure is greater, the spacepack will not function.
>
> Indispensable for building, mining and general movement, it has ten storage slots and lets [Stationeers](../wiki/Factions#stationeers) fly at 3m/s, compared to the more powerful [Jetpack Basic](#Jetpack-Basic) or [Hardsuit Jetpack](#Hardsuit-Jetpack). Adjusting the thrust value alters your rate of acceleration, while activating the stablizer causes the spacepack to hover when a given height is reached.
>
> USE: 'J' to activate; 'space' to fly up; 'left ctrl' to descend; and 'WASD' to move.

| Spacepack |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemSpacepack.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Back%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -1260618380
| Prefab Name | ItemSpacepack
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Back      | 3
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Clothing  | 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!-- 300℃  -->

| Made In |[Tool Manufactory T1](../wiki/Fabricators#structure-tool-manufactory) | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory)|
| --- | --- |--- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState4.png "Tool Manufactory T1")](../wiki/Fabricators#structure-tool-manufactory)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time | || | 
| Energy| 500 | | | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)      | 5g|5g|
| [Copper `Cu`](../wiki/Reagents#Copper-cu-)  | 2g|2g|

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Activate](../wiki/Logic-Types#Activate)                  |        | 0          | 0          | ✔    | ❌   | Unknown
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | Stabilizer

| Slot | Name        | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name        | [Class](../wiki/Item-Classes) | Icon |
| ---- | ----------- | ----------------------------- | ---- | ------- | ---- | ----------- | ----------------------------- | ---- |
| 0    | Propellant  | [Gas Canister](../wiki/Gas-Canisters)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Gas%20Canister%2070x70.png)|| 1    | NoneSlot    | None
| 2    | NoneSlot    | None                          |      |         | 3    | NoneSlot    | None
| 4    | NoneSlot    | None                          |      |         | 5    | NoneSlot    | None
| 6    | NoneSlot    | None                          |      |         | 7    | NoneSlot    | None
| 8    | NoneSlot    | None                          |      |         | 9    | NoneSlot    | None

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#Occupied)                                | bool   | 0          | 1          | ✔    | ❌   | 0-9
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                        | int    |            |            | ✔    | ❌   | 0-9
| [Quantity](../wiki/Logic-Types#Quantity)                                |        | 0          |            | ✔    | ❌   | 0-9
| [Damage](../wiki/Logic-Types#Damage)                                    | float  | 0          | 1          | ✔    | ❌   | 0-9
| [Pressure](../wiki/Logic-Types#Pressure-1)                              | float  | 0          |            | ✔    | ❌   | 0
| [Temperature](../wiki/Logic-Types#Temperature-1)                        | float  | 0          |            | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0-9
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |        | 0          |            | ✔    | ❌   | 0-9

------------------------------------------------------------------------------------------------------------------
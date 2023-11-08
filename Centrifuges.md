* [Home](../wiki)
* [Reagents](../wiki/Reagents)
* [Centrifuges](../wiki#Centrifuges)
  * [Kit (Centrifuge)](../wiki/Centrifuges#kit-centrifuge)
    * [Structure (Centrifuge)](../wiki/Centrifuges#structure-centrifuge)
  * [Kit (Combustion Centrifuge)](../wiki/Centrifuges#kit-Combustion-centrifuge)
    * [Structure (Combustion Centrifuge)](../wiki/Centrifuges#structure-Combustion-centrifuge)

--------------------------------------------------------------------------------------------------------------------------------------------

# Centrifuges

------------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Centrifuge)

> This kit produces a single [Centrifuge](#Structure-Centrifuge).

| Kit (Centrifuge) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/ItemKitCentrifuge.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ | <!--✔❌ -->
| Prefab Hash | 578182956
| Prefab Name | ItemKitCentrifuge
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes)           | None |0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |<!-- ℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- ℃ -->

| Made In | [Autolathe](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Autolathe%20T1.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Autolathe%20T2.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)
| Time  |  | 
| Energy| 500 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)|20g|20g
| [Copper `Cu`](../wiki/Reagents#copper-cu-) |5g|5g

------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Centrifuge)

> If a [Recycler]() or unbalanced [Furnace](../wiki/Furnaces#structure-furnace) outputs [reagent](../wiki/Reagents) mixture rather than the desired [ingots](../wiki/ingots), a centrifuge allows you to reclaim the raw [ore](../wiki/ores). It also refines [Dirty Ore](../wiki/ores#dirty-ore) produced from the [Deep Miner](../wiki/Autominers#structure-deep-miner). Its bigger brother [Combustion Centrifuge](#Structure-combustion-Centrifuge) can be used to process items significantly faster.
>
> Items processed by the centrifuge will be de-gassed.

* Degassing the [ores](../wiki/Ores) releases the [gasses](../wiki/Gasses) into the room.
  * [Dirty Ore](../wiki/Ores#dirty-ore) produced by the [Deep Miner](../wiki/Autominers#structure-deep-miner) does not contain any gas.

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/Toxins.png)|
|:-----:|
|**Exhausts Toxins!**|

| Centrifuge|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureCentrifuge_BuildState2.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
| Prefab Hash| 690945935
| Prefab Name| StructureCentrifuge
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Centrifuge)](#kit-Centrifuge) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Crowbar](../wiki/Tools#crowbars)
| Upgrade Tool | [Wrench](../wiki/Tools#Wrenches)
| Upgrade Cost | [Steel Sheets](../wiki/Materials#steel-sheets) | 2
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Steel Sheets](../wiki/Materials#steel-sheets) | 2
|.............................................................| .........................| .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 100W              | 100W
| Heat Generation                   | 20W               | 20W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 2
|Rotation| Horizontal Only|| Height  | 3
|Required Support| None|| Width | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------- |  
| [Power](../wiki/Logic-Types#power)                                  | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#open)                                    | bool   | 0          | 1          | ✔    | ✔    | Export Lever
| [Error](../wiki/Logic-Types#error)                                  | bool   | 0          | 1          | ✔    | ❌   |
| [Reagents](../wiki/Logic-Types#reagents)                              |        |             |             | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                                        | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)                  | int    | 0          |            | ✔    | ❌   |
| [ClearMemory](../wiki/Logic-Types#clearmemory)                        | bool   | 0           |             | ❌   | ✔    |
| [ExportCount](../wiki/Logic-Types#exportcount)                        | int    | 0           |             | ✔    | ❌   |
| [ImportCount](../wiki/Logic-Types#importcount)                        | int    | 0           |             | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                        | int    | 690945935| 690945935| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                      | int    |            |            | ✔    | ❌   |

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Import|None
| 1  |Export|None|

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#quantity)               |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)| int    | 0          | 34         | ✔    | ❌   | 0
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         |        | 0          |            | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ✔    | ❌   | 0
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7            | ✔    | ❌   | 0

|Connections              |          |
|-------------------------|----------|
| Chute Input             | 0
| Chute Output            | 1 
| Data                    | 2
| Power                   | 3

------------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Combustion Centrifuge)

------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Combustion Centrifuge)

> The Combustion Centrifuge is a gas powered version of the [Centrifuge](#structure-centrifuge). A combustible fuel mix should be supplied to the gas input, and waste gasses should be vented from the output. The machine's RPMs must be controlled via the throttle and combustion limiter levers. If the Combustion Centrifuge gains, or looses, RPMs too fast it will experience stress, and eventually grind to a halt.  Higher RPMs directly result in faster processing speeds.
>
> The throttle lever controls the amount of fuel being pulled into the machine, increasing the temperature inside the engine, and leading to an increase in RPM. The limiter lever influences the speed of the combustion, and how much uncombusted gas is in the exhaust.	  
>
> Ejecting ore from the Combustion Centrifuge while it is at high RPMs will result in additional stress build up.  If turned off while not stressed, the machine will automatically start to brake, and reduce RPMs in a controlled manner.
	  

------------------------------------------------------------------------------------------------------------------------------------------------

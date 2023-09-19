* [Home](../wiki)
* [Entities](../wiki/Entities)
  * [Humans](../wiki/Entities#humans)
* Sleepers
  * [Kit (Sleeper)](../wiki/Sleepers#kit-sleeper)
    * [Structure (Sleeper Left)](../wiki/Sleepers#structure-sleeper-left)
    * [Structure (Sleeper Right)](../wiki/Sleepers#structure-sleeper-right)
    * [Structure (Sleeper Vertical)](../wiki/Sleepers#structure-sleeper-vertical)
    * [Structure (Droid Sleeper Vertical)](../wiki/Sleepers#structure-droid-sleeper-vertical)
  * [Kit (Cryo Tube)](../wiki/Sleepers#kit-cryo-tube)
    * [Structure (Cryo Tube Horizontal)](../wiki/Sleepers#structure-cryo-tube-horizontal)
    * [Structure (Cryo Tube Vertical)](../wiki/Sleepers#structure-cryo-tube-vertical)

------------------------------------------------------------------------------------------------------------------------------------------------

# Kit (Sleeper)

> This kit produces a range of sleepers which will keep players hydrated and fed while logged out - as long as a breathable atmosphere is provided.

| Kit (Sleeper) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Sleepers/ItemKitSleeper.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | 
|Prefab Hash| 326752036
|Prefab Name| ItemKitSleeper
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 |
|[Class](../wiki/Item-Classes#item-classes) | None |0
|[SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T1%20128.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T2%20128.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  | 
| Energy| 500 | 
| [Gold `Au`](../wiki/Reagents#gold-au-)| 10g | 10g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-)| 10g | 10g |
| [Steel](../wiki/Reagents#Steel)| 25g| 25g|

------------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Sleeper Left)

> A horizontal variant of the sleeper. Will keep players hydrated and fed while they are logged out - as long as a breathable atmosphere is provided.

* Sleepers can sustain any living [entity](../wiki/Entities) inside them, as long as they are powered and provided with a breathable atmosphere.
  * [Entities](../wiki/Entities) inside the sleeper don't require food or water.
  * [H.E.M Droids](../wiki/Entities) are not living entities and must use a [Droid Sleeper Vertical](../wiki/Sleepers#structure-droid-sleeper-vertical) instead.
* [Suits](../wiki/Suits) and [helmets](../wiki/Helmets) are too bulky to fit, and must be removed in order to enter the sleeper.

|Sleeper Left|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Sleepers/SleeperLeft.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| 1213495833
|Prefab Name| StructureSleeperLeft
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Sleeper)](#kit-Sleeper) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Wrench]()
|Upgrade Tool | [Welding Torch]()
|Upgrade Cost | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 2
|.............................................................| .........................| .........................
|Deconstruction Tool| [Angle Grinder]()
|Upgrade Tool | [Screwdriver]()
|Upgrade Cost | [Glass Sheets](../wiki/Materials#glass-sheets) | 1
|.............................................................| .........................| .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Internal** ____________| ____________| ______________
| Volume | 800 l |
| Max Pressure | 
| Convection | 3.28
| Radiation | 3.28
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 260W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 3
|Rotation| Horizontal Only|| Height  | 2
|Required Support| Frame || Width | 4

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------- |  
| [Power](../wiki/Logic-Types#power)                                  | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#open)                                    | bool   | 0          | 1          | ✔    | ✔    | Airtight glass canopy state
| [Mode](../wiki/Logic-Types#mode)                                    | bool   | 0          | 2          | ✔    | ⭕   |
| [Error](../wiki/Logic-Types#error)                                  | bool   | 0          | 1          | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                            | bool   | 0          | 1          | ✔    | ✔    | ??? Needs to be tested
| [Lock](../wiki/Logic-Types#lock)                                    | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                              | int    | 0          | 100        | ✔    | ✔    | 
| [Maximum](../wiki/Logic-Types#Maximum)                              | int    | 100        | 100        | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                                  | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                                        | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)                  | int    | 0          |            | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                        | int    | 1213495833 | 1213495833 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                      | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode)  |          | 
| ---- | -------- |
| 0    | Safe     | 
| 1    | Unsafe   | 
| 2    | Unpowered| 

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Player|[Entity](../wiki/Entities) |![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Entity%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#quantity)               |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)| int    | 0          | 34         | ✔    | ❌   | 0
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         |        | 0          | 1          | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ✔    | ❌   | 0
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7            | ✔    | ❌   | 0

|Connections              |          |
|-------------------------|----------|
| Data                    | 0
| Pipe Input              | 1
| Power                   | 2

------------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Sleeper Right)

> A horizontal variant of the sleeper. Will keep players hydrated and fed while they are logged out - as long as a breathable atmosphere is provided.

* Sleepers can sustain any living [entity](../wiki/Entities) inside them, as long as they are powered and provided with a breathable atmosphere.
  * [Entities](../wiki/Entities) inside the sleeper don't require food or water.
  * [H.E.M Droids](../wiki/Entities) are not living entities and must use a [Droid Sleeper Vertical](../wiki/Sleepers#structure-droid-sleeper-vertical) instead.
* [Suits](../wiki/Suits) and [helmets](../wiki/Helmets) are too bulky to fit, and must be removed in order to enter the sleeper.

|Sleeper Right|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Sleepers/SleeperRight.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -1812330717
|Prefab Name| StructureSleeperRight
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Sleeper)](#kit-Sleeper) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Wrench]()
|Upgrade Tool | [Welding Torch]()
|Upgrade Cost | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 2
|.............................................................| .........................| .........................
|Deconstruction Tool| [Angle Grinder]()
|Upgrade Tool | [Screwdriver]()
|Upgrade Cost | [Glass Sheets](../wiki/Materials#glass-sheets) | 1
|.............................................................| .........................| .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Internal** ____________| ____________| ______________
| Volume | 800 l |
| Max Pressure | 
| Convection | 1.13
| Radiation | 1.13
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 260W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 3
|Rotation| Horizontal Only|| Height  | 2
|Required Support| Frame || Width | 4

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------ |  
| [Power](../wiki/Logic-Types#power)                                  | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#open)                                    | bool   | 0          | 1          | ✔    | ✔   | Airtight glass canopy state
| [Mode](../wiki/Logic-Types#mode)                                    | bool   | 0          | 2          | ✔    |  ⭕   |
| [Error](../wiki/Logic-Types#error)                                  | bool   | 0          | 1          | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                            | bool   | 0          | 1          | ✔    | ✔   | ??? Needs to be tested
| [Lock](../wiki/Logic-Types#lock)                                    | bool   | 0          | 1          | ✔    | ✔   |
| [Setting](../wiki/Logic-Types#Setting)                              | int    | 0          | 100        | ✔    | ✔   | 
| [Maximum](../wiki/Logic-Types#Maximum)                              | int    | 100        | 100        | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                                  | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                                        | bool   | 0          | 1          | ✔    | ✔   | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)                  | int    | 0          |            | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                        | int    | -1812330717| -1812330717| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                      | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode)  |          | 
| ---- | -------- |
| 0    | Safe     | 
| 1    | Unsafe   | 
| 2    | Unpowered| 

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Player|[Entity](../wiki/Entities)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Entity%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#quantity)               |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)| int    | 0          | 34         | ✔    | ❌   | 0
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         |        | 0          | 1          | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ✔    | ❌   | 0
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7            | ✔    | ❌   | 0

|Connections              |          |
|-------------------------|----------|
| Data                    | 0
| Pipe Input              | 1
| Power                   | 2

------------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Sleeper Vertical)

> The vertical variant of the sleeper. Will keep players hydrated and fed while they are logged out - as long as a breathable atmosphere is provided.

* Sleepers can sustain any living [entity](../wiki/Entities) inside them, as long as they are powered and provided with a breathable atmosphere.
  * [Entities](../wiki/Entities) inside the sleeper don't require food or water.
  * [H.E.M Droids](../wiki/Entities) are not living entities and must use a [Droid Sleeper Vertical](../wiki/Sleepers#structure-droid-sleeper-vertical) instead.
* [Suits](../wiki/Suits) and [helmets](../wiki/Helmets) are too bulky to fit, and must be removed in order to enter the sleeper.

|Sleeper Vertical|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Sleepers/SleeperVertical.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -1300059018
|Prefab Name| StructureSleeperVertical
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Sleeper)](#kit-Sleeper) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Wrench]()
|Upgrade Tool | [Welding Torch]()
|Upgrade Cost | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 2
|.............................................................| .........................| .........................
|Deconstruction Tool| [Angle Grinder]()
|Upgrade Tool | [Screwdriver]()
|Upgrade Cost | [Glass Sheets](../wiki/Materials#glass-sheets) | 1
|.............................................................| .........................| .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Internal** ____________| ____________| ______________
| Volume | 800 l |
| Max Pressure | 
| Convection | 3.16
| Radiation | 3.16
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 260W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 2
|Rotation| Horizontal Only|| Height  | 4
|Required Support| Frame || Width | 2

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------- |  
| [Power](../wiki/Logic-Types#power)                                  | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#open)                                    | bool   | 0          | 1          | ✔    | ✔   | Airtight glass canopy state
| [Mode](../wiki/Logic-Types#mode)                                    | bool   | 0          | 2          | ✔    |  ⭕   |
| [Error](../wiki/Logic-Types#error)                                  | bool   | 0          | 1          | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                            | bool   | 0          | 0          | ✔    | ✔   | ???
| [Lock](../wiki/Logic-Types#lock)                                    | bool   | 0          | 1          | ✔    | ✔   |
| [Setting](../wiki/Logic-Types#Setting)                              | int    | 0          | 100        | ✔    | ✔   | 
| [Maximum](../wiki/Logic-Types#Maximum)                              | int    | 100        | 100        | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                                  | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                                        | bool   | 0          | 1          | ✔    | ✔   | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)                  | int    | 0          |            | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                        | int    | -1300059018| -1300059018| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                      | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode)  |          | 
| ---- | -------- |
| 0    | Safe     | 
| 1    | Unsafe   | 
| 2    | Unpowered| 

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Player|[Entity](../wiki/Entities)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Entity%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#quantity)               |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)| int    | 0          | 34         | ✔    | ❌   | 0
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         |        | 0          | 1          | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ✔    | ❌   | 0
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7            | ✔    | ❌   | 0

|Connections              |          |
|-------------------------|----------|
| Data                    | 0
| Pipe Input              | 1
| Power                   | 2

------------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Droid Sleeper Vertical)

> The Droid Sleeper will recharge robot batteries and equiped suit batteries if present. This sleeper variant is only safe for robots. Entering as a non robot character will cause you to take damage.

* The droid sleeper will keep a [H.E.M Droid](../wiki/Entities) charged.
* Living [entities](../wiki/Entities) should not attempt to enter, as they will get shocked and burned by the charging prongs.

|Droid Sleeper Vertical|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Sleepers/DroidSleeperVertical.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| 1382098999
|Prefab Name| StructureSleeperVerticalDroid
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Sleeper)](#kit-Sleeper) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|Upgrade Tool | [Welding Torch]()
|Upgrade Cost | [Steel Sheets](../wiki/Materials#steel-sheets) | 1
|.............................................................| .........................| .........................
|Deconstruction Tool| [Angle Grinder]()
|Upgrade Tool | [Screwdriver]()
|Upgrade Cost | Cable Coil | 1
|.............................................................| .........................| .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |  10W              | 410W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 2
|Rotation| Horizontal Only|| Height  | 5
|Required Support| None || Width | 2

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------- |  
| [Power](../wiki/Logic-Types#power)                                  | bool   | 0          | 1          | ✔   | ❌    | 
| [Open](../wiki/Logic-Types#open)                                    | bool   | 0          | 1          | ✔   | ✔    | Gate state
| [Error](../wiki/Logic-Types#error)                                  | bool   | 0          | 1          | ✔   | ❌    |
| [Activate](../wiki/Logic-Types#activate)                            | bool   | 0          | 0          | ✔   | ✔    | ???
| [Lock](../wiki/Logic-Types#lock)                                    | bool   | 0          | 1          | ✔   | ✔    |
| [On](../wiki/Logic-Types#on)                                        | bool   | 0          | 1          | ✔   | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)                  | int    | -1         |            | ✔   | ❌    |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                        | int    | 1382098999 | 1382098999 | ✔   | ❌    |
| [ReferenceId](../wiki/Logic-Types#referenceid)                      | int    |            |            | ✔   | ❌    |

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Player|[Entity](../wiki/Entities)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Entity%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#quantity)               |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)| int    | 0          | 34         | ✔    | ❌   | 0
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         |        | 0          | 1          | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ✔    | ❌   | 0
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7            | ✔    | ❌   | 0

|Connections              |          |
|-------------------------|----------|
| Data                    | 0
| Power                   | 1

------------------------------------------------------------------------------------------------------------------------------------------------

# Kit (Cryo Tube)

> This kit produces a range of cryo tubes which can be used to heal players and player organs as well as revive dead players.

| Kit (Cryo Tube) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Sleepers/ItemKitCryoTube.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | 
|Prefab Hash| -545234195
|Prefab Name| ItemKitCryoTube
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
[Class](../wiki/Item-Classes#item-classes) | None |0
[SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T2%20128.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  | 
| Energy| 500| 
| [Gold `Au`](../wiki/Reagents#gold-au-) | 10g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-)| 10g |
| [Steel](../wiki/Reagents#Steel) | 35g |
| [Silver `Ag`](../wiki/Reagents#silver-ag-)| 5g |

------------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Cryo Tube Horizontal)

> The horizontal variant of the cryo tube. Will heal players and organs as well as revive dead players when provided with an atmosphere of Nitrogen below -150C.

* Cryo Tubes are used to heal biological [entities](../wiki/Entities).
  * They must be supplied with a breathable and livable atmosphere for this to work.
* Cryo Tubes can also resurrect dead [entities](../wiki/Entities).
  * TBA
* [Suits](../wiki/Suits) and [helmets](../wiki/Helmets) are too bulky to fit, and must be removed in order to enter the Cryo Tube.

|Cryo Tube Horizontal|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Sleepers/CryoTubeHorizontal.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| 1443059329
|Prefab Name| StructureCryoTubeHorizontal
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Cryo Tube)](#kit-Cryo-Tube) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Wrench]()
|Upgrade Tool | [Welding Torch]()
|Upgrade Cost | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 2
|.............................................................| .........................| .........................
|Deconstruction Tool| [Angle Grinder]()
|Upgrade Tool | [Screwdriver]()
|Upgrade Cost | [Glass Sheets](../wiki/Materials#glass-sheets) | 1
|.............................................................| .........................| .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Internal** ____________| ____________| ______________
| Volume | 800 l |
| Max Pressure | 
| Convection | 0.067
| Radiation | 0.067
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 260W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 3
|Rotation| Horizontal Only|| Height  | 3
|Required Support| None|| Width | 4

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | -------------------- |  
| [Power](../wiki/Logic-Types#power)                                  | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#open)                                    | bool   | 0          | 1          | ✔    | ✔    | Airtight glass canopy state
| [Error](../wiki/Logic-Types#error)                                  | bool   | 0          | 1          | ✔    | ❌   |
| [Pressure](../wiki/Logic-Types#pressure)                            | float  | 0          |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                      | float  | 0          |            | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                            | bool   | 0          | 1          | ✔    | ✔    | ???
| [Lock](../wiki/Logic-Types#lock)                                    | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                              | int    | 0          | 100        | ✔    | ✔    | 
| [Maximum](../wiki/Logic-Types#Maximum)                              | int    | 100        | 100        | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                                  | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                                        | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)                  | int    | -1         |            | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                        | int    | 1443059329| 1443059329| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                      | int    |            |            | ✔    | ❌   |

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Player|[Entity](../wiki/Entities)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Entity%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#quantity)               |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)| int    | 0          | 34         | ✔    | ❌   | 0
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         |        | 0          | 1          | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ✔    | ❌   | 0
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7            | ✔    | ❌   | 0

|Connections              |          |
|-------------------------|----------|
| Data                    | 0
| Pipe Input              | 1
| Power                   | 2

------------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Cryo Tube Vertical)

> The vertical variant of the cryo tube. Will heal players and organs as well as revive dead players when provided with an atmosphere of Nitrogen below -150C.

* Cryo Tubes are used to heal biological [entities](../wiki/Entities).
  * They must be supplied with a breathable and livable atmosphere for this to work.
* Cryo Tubes can also resurrect dead [entities](../wiki/Entities).
  * TBA
* [Suits](../wiki/Suits) and [helmets](../wiki/Helmets) are too bulky to fit, and must be removed in order to enter the Cryo Tube.

|Cryo Tube Vertical|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Sleepers/CryoTubeVertical.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -1381321828
|Prefab Name| StructureCryoTubeVertical
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Cryo Tube)](#kit-Cryo-Tube) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Wrench]()
|Upgrade Tool | [Welding Torch]()
|Upgrade Cost | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 2
|.............................................................| .........................| .........................
|Deconstruction Tool| [Angle Grinder]()
|Upgrade Tool | [Screwdriver]()
|Upgrade Cost | [Glass Sheets](../wiki/Materials#glass-sheets) | 1
|.............................................................| .........................| .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Internal** ____________| ____________| ______________
| Volume | 800 l |
| Max Pressure | 
| Convection | 0.06
| Radiation | 0.06
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 260W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 3
|Rotation| Horizontal Only|| Height  | 4
|Required Support| None|| Width | 2

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                                  | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#open)                                    | bool   | 0          | 1          | ✔    | ✔    | Airtight glass canopy state
| [Error](../wiki/Logic-Types#error)                                  | bool   | 0          | 1          | ✔    | ❌   |
| [Pressure](../wiki/Logic-Types#pressure)                            | float  | 0          |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                      | float  | 0          |            | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                            | bool   | 0          | 1          | ✔    | ✔    | ???
| [Lock](../wiki/Logic-Types#lock)                                    | bool   | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                              | int    | 0          | 100        | ✔    | ✔    | 
| [Maximum](../wiki/Logic-Types#Maximum)                              | int    | 100        | 100        | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                                  | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                                        | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)                  | int    | -1         |            | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                        | int    | -1381321828| -1381321828| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                      | int    |            |            | ✔    | ❌   |

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Player|[Entity](../wiki/Entities)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Entity%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#quantity)               |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)| int    | 0          | 34         | ✔    | ❌   | 0
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         |        | 0          | 1          | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ✔    | ❌   | 0
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7            | ✔    | ❌   | 0

|Connections              |          |
|-------------------------|----------|
| Data                    | 0
| Pipe Input              | 1
| Power                   | 2

------------------------------------------------------------------------------------------------------------------------------------------------
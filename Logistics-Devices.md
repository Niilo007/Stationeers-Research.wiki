* [Home](../wiki)
* [Chutes](../wiki/Chutes#Chutes)
* [Logistics Devices](../wiki/Logistics-Devices#Logistics-Devices)
  * [Kit (Stacker)](../wiki/Logistics-Devices#kit-stacker)
    * [Structure (Stacker)](../wiki/Logistics-Devices#Structure-Stacker)
    * [Structure (Stacker)](../wiki/Logistics-Devices#Structure-Stacker-1)
    * [Structure (Unloader)](../wiki/Logistics-Devices#structure-unloader)
  * [Kit (Sorter)](../wiki/Logistics-Devices#kit-Sorter)
    * [Structure (Sorter)](../wiki/Logistics-Devices#Structure-Sorter)

-------------------------------------------------------------------------------------------------------------------------------------------

# Logistics Devices

-------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Stacker)

| Kit (Stacker) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Chute/ItemKitStacker.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌  <!--✅22.11.2023✅-->
| Nameable    | ❌  <!--✅22.11.2023✅-->
| Prefab Hash | 1013244511
| Prefab Name | ItemKitStacker
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0 <!--✅22.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅22.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ 
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ 

| Made In |  [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) 
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)
| Time                                       |     | 
| Energy                                     | 500 |     | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 10g | 10g | 
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 2g  | 2g  | 

-------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Stacker)

> A stacker is an important part of any automated chute network. The [Xigo](../wiki/Factions#xigo) ProKompile can be set manually or via logic, to make sure items passing through the stacker are maximized for your storage needs.
>
> The ProKompile can stack a wide variety of things such as [ingots](../wiki/ingots#ingots), as well as splitting stacks into appropriate sizes as needed.

| Stacker |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Chute/StructureStacker.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -2020231820
| Prefab Name | StructureStacker
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA
| [Autoignition](../wiki/Autoignition) Temperature | NA
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Stacker)](#kit-Stacker) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅22.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   |                   | 

| Placement        |                 | | Dimensions |     |
|------------------|-----------------|-|------------|-----|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Horizontal Only | | Height     | 2
| Required Support | None            | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min | Max | Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------- | ------ | --- | --- | ---- | ----- | ------------------- |  
| [Power](../wiki/Logic-Types#power)                                  | bool   | 0   | 1   | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                                    | int    | 0   | 1   | ✔    | ✔    | Mode.
| [Error](../wiki/Logic-Types#error)                                  | bool   | 0   | 1   | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                            | bool   | 0   | 1   | ✔    | ✔    | State of the clear lever.
| [Lock](../wiki/Logic-Types#lock)                                    | bool   | 0   | 1   | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                              | int    | 1   | 500 | ✔    | ❌   | Stack size.
| [On](../wiki/Logic-Types#on)                                        | bool   | 0   | 1   | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)                  | float  | -1  | 50  | ✔    | ❌   |
| [ClearMemory](../wiki/Logic-Types#clearmemory)                      | bool   | 0   |     | ❌   | ✔    |
| [ExportCount](../wiki/Logic-Types#exportcount)                      | int    | 0   |     | ✔    | ❌   |
| [ImportCount](../wiki/Logic-Types#importcount)                      | int    | 0   |     | ✔    | ❌   |
| [Output](../wiki/Logic-Types#Output)                                | int    | -1  | 1   | ✔    | ✔    | Writing 0 or 1 in logic mode outputs 1 stack.
| [PrefabHash](../wiki/Logic-Types#prefabhash)                        | int    | -2020231820| -2020231820| ✔ | ❌ |
| [ReferenceId](../wiki/Logic-Types#referenceid)                      | int    |     |     | ✔    | ❌    |

| [Mode](../wiki/Logic-Types#mode)|Name| Description |
| ---- | --------- |-------------|
| 0    | Automatic | Outputs a stack automatically when stack reaches desired size.
| 1    | Logic     | Outputs 1 stack per activation of `Output`.

| Slot | Name        | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name        | [Class](../wiki/Item-Classes) | Icon |
| ---- | ----------- | ----------------------------- | ---- | ------- | ---- | ----------- | ----------------------------- | ---- |
| 0    | Import      | None                          |      |         | 1    | Export      | None
| 2    | Processing  | None                          |      |         | 

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#Occupied)                                | bool   | 0          | 1          | ✔    | ❌   | 0-2
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                        | int    |            |            | ✔    | ❌   | 0-2
| [Quantity](../wiki/Logic-Types#Quantity-1)                              |        | 0          |            | ✔    | ❌   | 0-2
| [Damage](../wiki/Logic-Types#Damage)                                    | float  | 0          | 1          | ✔    | ❌   | 0-2
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0-2
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |        | 0          |            | ✔    | ❌   | 0-2
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)                          | int    |            |            | ✔    | ❌   | 0-2
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int|0|7 | ✔| ❌   | 0-2

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0
| Chute Output            | 1
| Chute Input             | 2

-------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Stacker)

> A stacker is an important part of any automated chute network. The [Xigo](../wiki/Factions#xigo) ProKompile can be set manually or via logic, to make sure items passing through the stacker are maximized for your storage needs.
>
> The ProKompile can stack a wide variety of things such as [ingots](../wiki/ingots#ingots), as well as splitting stacks into appropriate sizes as needed.

| Stacker |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Chute/StructureStackerReverse.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 1585641623
| Prefab Name | StructureStackerReverse
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA
| [Autoignition](../wiki/Autoignition) Temperature | NA
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Stacker)](#kit-Stacker) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅22.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   |                   | 

| Placement        |                 | | Dimensions |     |
|------------------|-----------------|-|------------|-----|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Horizontal Only | | Height     | 2
| Required Support | None            | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min | Max | Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------- | ------ | --- | --- | ---- | ----- | ------------------- |  
| [Power](../wiki/Logic-Types#power)                                  | bool   | 0   | 1   | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                                    | int    | 0   | 1   | ✔    | ✔    | Mode.
| [Error](../wiki/Logic-Types#error)                                  | bool   | 0   | 1   | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                            | bool   | 0   | 1   | ✔    | ✔    | State of the clear lever.
| [Lock](../wiki/Logic-Types#lock)                                    | bool   | 0   | 1   | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                              | int    | 1   | 500 | ✔    | ❌   | Stack size.
| [On](../wiki/Logic-Types#on)                                        | bool   | 0   | 1   | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)                  | float  | -1  | 50  | ✔    | ❌   |
| [ClearMemory](../wiki/Logic-Types#clearmemory)                      | bool   | 0   |     | ❌   | ✔    |
| [ExportCount](../wiki/Logic-Types#exportcount)                      | int    | 0   |     | ✔    | ❌   |
| [ImportCount](../wiki/Logic-Types#importcount)                      | int    | 0   |     | ✔    | ❌   |
| [Output](../wiki/Logic-Types#Output)                                | int    | -1  | 1   | ✔    | ✔    | Writing 0 or 1 in logic mode outputs 1 stack.
| [PrefabHash](../wiki/Logic-Types#prefabhash)                        | int    | 1585641623| 1585641623| ✔ | ❌ |
| [ReferenceId](../wiki/Logic-Types#referenceid)                      | int    |     |     | ✔    | ❌    |

| [Mode](../wiki/Logic-Types#mode)|Name| Description |
| ---- | --------- |-------------|
| 0    | Automatic | Outputs a stack automatically when stack reaches desired size.
| 1    | Logic     | Outputs 1 stack per activation of `Output`.

| Slot | Name        | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name        | [Class](../wiki/Item-Classes) | Icon |
| ---- | ----------- | ----------------------------- | ---- | ------- | ---- | ----------- | ----------------------------- | ---- |
| 0    | Import      | None                          |      |         | 1    | Export      | None
| 2    | Processing  | None                          |      |         | 

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#Occupied)                                | bool   | 0          | 1          | ✔    | ❌   | 0-2
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                        | int    |            |            | ✔    | ❌   | 0-2
| [Quantity](../wiki/Logic-Types#Quantity-1)                              |        | 0          |            | ✔    | ❌   | 0-2
| [Damage](../wiki/Logic-Types#Damage)                                    | float  | 0          | 1          | ✔    | ❌   | 0-2
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0-2
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |        | 0          |            | ✔    | ❌   | 0-2
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)                          | int    |            |            | ✔    | ❌   | 0-2
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int|0|7 | ✔| ❌   | 0-2

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0
| Chute Output            | 1
| Chute Input             | 2

-------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Unloader)

> The [Xigo](../wiki/Factions#xigo) Re:Gurge is a handy unit for unloading any items inserted into it, and feeding them into a chute network. For instance, if you add a full [Mining Belt](../wiki/Belts#mining-belt), the Re:Gurge will empty a mining belt of its contents, insert them into the chute network, then insert the mining belt itself. A [Sorter](#structure-Sorter) is recommended to reclaim the mining belt.
> 
> Output = 0 exporting the main item    
> Output = 1 exporting items inside and eventually the main item.

| Unloader |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Chute/StructureUnloader.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 750118160
| Prefab Name | StructureUnloader
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Stacker)](#kit-Stacker) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅22.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   |                   | 

| Placement        |                 | | Dimensions |     |
|------------------|-----------------|-|------------|-----|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Any             | | Height     | 2
| Required Support | None            | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min | Max | Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------- | ------ | --- | --- | ---- | ----- | ------------------- |  
| [Power](../wiki/Logic-Types#power)                                  | bool   | 0   | 1   | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                                    | int    | 0   | 1   | ✔    | ✔    | Mode.
| [Error](../wiki/Logic-Types#error)                                  | bool   | 0   | 1   | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#lock)                                    | bool   | 0   | 1   | ✔    | ✔    |
| [On](../wiki/Logic-Types#on)                                        | bool   | 0   | 1   | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)                  | float  | -1  | 50  | ✔    | ❌   |
| [ClearMemory](../wiki/Logic-Types#clearmemory)                      | bool   | 0   |     | ❌   | ✔    |
| [ExportCount](../wiki/Logic-Types#exportcount)                      | int    | 0   |     | ✔    | ❌   |
| [ImportCount](../wiki/Logic-Types#importcount)                      | int    | 0   |     | ✔    | ❌   |
| [Output](../wiki/Logic-Types#Output)                                | int    | -1  | 1   | ✔    | ✔    | 0 = Export main item, 1 = Export contents, then main item.
| [PrefabHash](../wiki/Logic-Types#prefabhash)                        | int    | 750118160| 750118160| ✔ | ❌ |
| [ReferenceId](../wiki/Logic-Types#referenceid)                      | int    |     |     | ✔    | ❌    |

| [Mode](../wiki/Logic-Types#mode)|Name| Description |
| ---- | --------- |-------------|
| 0    | Automatic | Exports contents, and then the main item.
| 1    | Logic     | Exports 1 item for every activation of `Output`, Writing 0 export the main item right away.

| Slot | Name        | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name        | [Class](../wiki/Item-Classes) | Icon |
| ---- | ----------- | ----------------------------- | ---- | ------- | ---- | ----------- | ----------------------------- | ---- |
| 0    | Import      | None                          |      |         | 1    | Export      | None

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#Occupied)                                | bool   | 0          | 1          | ✔    | ❌   | 0,1
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                        | int    |            |            | ✔    | ❌   | 0,1
| [Quantity](../wiki/Logic-Types#Quantity-1)                              |        | 0          |            | ✔    | ❌   | 0,1
| [Damage](../wiki/Logic-Types#Damage)                                    | float  | 0          | 1          | ✔    | ❌   | 0,1
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0,1
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |        | 0          |            | ✔    | ❌   | 0,1
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)                          | int    |            |            | ✔    | ❌   | 0,1
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int|0|7 | ✔| ❌   | 0,1

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0
| Chute Output            | 1
| Chute Input             | 2

-------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Sorter)

| Kit (Sorter) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Chute/ItemKitSorter.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌  <!--✅22.11.2023✅-->
| Nameable    | ❌  <!--✅22.11.2023✅-->
| Prefab Hash | 969522478
| Prefab Name | ItemKitSorter
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0 <!--✅22.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅22.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ 
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ 

| Made In |  [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) 
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)
| Time                                       |     | 
| Energy                                     | 500 |     | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 10g | 10g | 
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 1g  | 1g  | 
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g  | 5g  | 

-------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Sorter)

> No amount of automation is complete without some way of moving different items to different parts of a system. The [Xigo](../wiki/Factions#xigo) A2B sorter can be programmed via a computer with a [Sorter Motherboard](../wiki/Computers#sorter-motherboard) to direct various items into different chute networks. Filtered items are always passed out the righthand side of the sorter, while non filtered items continue straight through.

| Sorter |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Chute/StructureSorter.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ <!--✅22.11.2023✅-->
| Prefab Hash | -1009150565
| Prefab Name | StructureSorter
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA
| [Autoignition](../wiki/Autoignition) Temperature | NA
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Sorter)](#kit-Sorter) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅22.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 5W                | 5W
| Heat Generation                   | 1W                | 1W

| Placement        |                 | | Dimensions |     |
|------------------|-----------------|-|------------|-----|
| Snapping         | Small Grid      | | Length     | 1
| Rotation         | Horizontal Only | | Height     | 2
| Required Support | None            | | Width      | 2

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min | Max | Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------- | ------ | --- | --- | ---- | ----- | ------------------- |  
| [Power](../wiki/Logic-Types#power)                                  | bool   | 0   | 1   | ✔    | ❌   | 
| [Mode](../wiki/Logic-Types#mode)                                    | int    | 0   | 2   | ✔    | ✔    | Mode.
| [Error](../wiki/Logic-Types#error)                                  | bool   | 0   | 1   | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#lock)                                    | bool   | 0   | 1   | ✔    | ✔    |
| [On](../wiki/Logic-Types#on)                                        | bool   | 0   | 1   | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)                  | float  | -1  | 5   | ✔    | ❌   |
| [ClearMemory](../wiki/Logic-Types#clearmemory)                      | bool   | 0   |     | ❌   | ✔    |
| [ExportCount](../wiki/Logic-Types#exportcount)                      | int    | 0   |     | ✔    | ❌   |
| [ImportCount](../wiki/Logic-Types#importcount)                      | int    | 0   |     | ✔    | ❌   |
| [Output](../wiki/Logic-Types#Output)                                | int    | -1  | 1   | ✔    | ✔    |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                        | int    | -1009150565| -1009150565| ✔ | ❌ |
| [ReferenceId](../wiki/Logic-Types#referenceid)                      | int    |     |     | ✔    | ❌    |

| [Mode](../wiki/Logic-Types#mode)|Name| Description |
| ---- | -------- |-------------|
| 0    | Split  | 
| 1    | Filter | 
| 2    | Logic  | 

| Slot | Name        | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name        | [Class](../wiki/Item-Classes) | Icon |
| ---- | ----------- | ----------------------------- | ---- | ------- | ---- | ----------- | ----------------------------- | ---- |
| 0    | Import      | None                          |      |         | 1    | Export      | None
| 2    | Export2     | None                          |      |         | 3    | Data Disk   | [Data Disk](../wiki/Tools#data-disk)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#Occupied)                                | bool   | 0          | 1          | ✔    | ❌   | 0-3
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                        | int    |            |            | ✔    | ❌   | 0-3
| [Quantity](../wiki/Logic-Types#Quantity-1)                              |        | 0          |            | ✔    | ❌   | 0-3
| [Damage](../wiki/Logic-Types#Damage)                                    | float  | 0          | 1          | ✔    | ❌   | 0-3
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0-3
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |        | 0          |            | ✔    | ❌   | 0-3
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)                          | int    |            |            | ✔    | ❌   | 0-3
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int|0|7 | ✔| ❌   | 0-3

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Chute Output2           | 0
| Chute Input             | 1
| Chute Output            | 2
| Power And Data          | 3

-------------------------------------------------------------------------------------------------------------------------------------------
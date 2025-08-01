* [Home](../wiki)
* [Consoles](../wiki/Consoles)
* [Computers](../wiki/Computers#computers)
  * [Kit (Computer)](../wiki/Computers#kit-computer)
    * [Structure (Computer (Modern))](../wiki/Computers#structure-computer-modern)
    * [Structure (Computer (Retro))](../wiki/Computers#structure-computer-retro)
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

> This kit produces a single [Computer](#structure-computer).

| Kit (Computer)<!--✅1.8.2025--> | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Console/ItemKitComputer.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ❌
| Prefab Hash | 1990225489 <!--✅1.8.2025-->
| Prefab Name | ItemKitComputer <!--✅1.8.2025-->
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 <!--✅1.8.2025-->
| [Class](../wiki/Item-Classes#item-classes)           | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!--✅1.8.2025-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!--✅1.8.2025-->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)<!--✅1.8.2025-->|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time  |
| Energy | 6000  <!--✅1.8.2025--> |
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 5g | 5g <!--✅1.8.2025--> | 
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 5g | 5g <!--✅1.8.2025--> | 
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 10g | 10g  <!--✅1.8.2025--> |

---------------------------------------------------------------------------------------------------------------------------

### Structure (Computer (Modern))

<!--❌1.8.2025 in game description has been updated -->
> In some ways a relic, the 'Chonk R1' was designed by severely conflicted [Norsec](../wiki/Factions#norsec) technicians, who needed a unit that could operate with a wide range of [motherboards](#Motherboards), while also enduring the worst a new Cadet could throw at it.
>
> The result is a machine described by some as 'the only PC likely to survive our collision with a black hole', while other, less appreciative users regard it as sharing most of its technological DNA with a cheese grater.
>
> Compatible motherboards:
> - [Logic Motherboard](#Logic-Motherboard)
> - [~~Manufacturing Motherboard~~]()
> - [Sorter Motherboard](#Sorter-Motherboard)
> - [Communications Motherboard](#Communications-Motherboard)
> - [IC Editor Motherboard](#IC-Editor-Motherboard)

| Computer (Modern)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Console/StructureComputer_BuildState1.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ <!--✅1.8.2025-->
| Nameable    | ✔ 
| Prefab Hash | -626563514 <!--✅1.8.2025-->
| Prefab Name | StructureComputer  <!--✅1.8.2025-->
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA    
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Computer)](#kit-computer) | 1 <!--✅1.8.2025-->
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool        | [Screwdriver](../wiki/Tools#Screw-Drivers)
|.............................................................| .........................| .........................
| Deconstruction Tool | [Screwdriver](../wiki/Tools#Screw-Drivers)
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
    outer loop vertex 0.0 0.0 0.0 vertex 5 2.5 0.0 vertex 5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 2.5 0.0 vertex 5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 7.5 vertex 5 0.0 7.5 vertex 5 2.5 7.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 7.5 vertex 5 2.5 7.5 vertex 0.0 2.5 7.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 7.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 7.5 vertex 0.0 2.5 7.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 5 0.0 0.0 vertex 5 2.5 0.0 vertex 5 0.0 7.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 5 0.0 7.5 vertex 5 2.5 0.0 vertex 5 2.5 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 0.0 vertex 5 0.0 0.0 vertex 0.0 0.0 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 7.5 vertex 5 0.0 0.0 vertex 5 0.0 7.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 7.5 vertex 5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 2.5 7.5 vertex 5 2.5 7.5 vertex 5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 5 -2.5 1.25 vertex  3.75 0 1.25 vertex 2.5 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex  1.25 -1.5 1.25 vertex 2.5 0 1.25 vertex 0 0 1.25 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#Open)                          | bool   | 0          | 1          | ✔    | ✔    | Motherboard tray state
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | int    | -1         | 200        | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -626563514 | -626563514 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |
| [NameHash](../wiki/Logic-Types#NameHash)                  | int    |            |            | ✔    | ❌   |

|Slot<br><br>|Name<br>Class|Icon<br><br>| |Slot<br><br>|Name<br>Class|Icon<br><br>| |Slot<br><br>|Name<br>Class|Icon<br><br>|
|:----------:|:------------|------------|-|:----------:|:------------|------------|-|:----------:|:------------|------------|
| 0  |Data Disk<br>[Data Disk](../wiki/Tools#data-disk)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)|| 1  |Data Disk<br>[Data Disk](../wiki/Tools#data-disk)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)|| 2  |Motherboard<br>[Motherboard](../wiki/Computers#motherboards)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Motherboard%2070x70.png)

| Connections | Port     | Description |
|-------------|----------|-------------|
| Data        | 0
| Power       | 1

---------------------------------------------------------------------------------------------------------------------------

### Structure (Computer (Retro))


| Computer (Retro)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Console/StructureComputerUpright_BuildState1.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ <!--✅1.8.2025-->
| Nameable    | ✔ 
| Prefab Hash | -405593895 <!--✅1.8.2025-->
| Prefab Name | StructureComputerUpright <!--✅1.8.2025-->
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA    
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Computer)](#kit-computer) | 1 <!--✅1.8.2025-->
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool        | [Screwdriver](../wiki/Tools#Screw-Drivers)
|.............................................................| .........................| .........................
| Deconstruction Tool | [Screwdriver](../wiki/Tools#Screw-Drivers)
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
    outer loop vertex 0.0 0.0 0.0 vertex 5 2.5 0.0 vertex 5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 2.5 0.0 vertex 5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 7.5 vertex 5 0.0 7.5 vertex 5 2.5 7.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 7.5 vertex 5 2.5 7.5 vertex 0.0 2.5 7.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 7.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 7.5 vertex 0.0 2.5 7.5 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 5 0.0 0.0 vertex 5 2.5 0.0 vertex 5 0.0 7.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 5 0.0 7.5 vertex 5 2.5 0.0 vertex 5 2.5 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 0.0 vertex 5 0.0 0.0 vertex 0.0 0.0 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 7.5 vertex 5 0.0 0.0 vertex 5 0.0 7.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 7.5 vertex 5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 2.5 7.5 vertex 5 2.5 7.5 vertex 5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 5 -2.5 1.25 vertex  3.75 0 1.25 vertex 2.5 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex  1.25 -1.5 1.25 vertex 2.5 0 1.25 vertex 0 0 1.25 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                        | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#Open)                          | bool   | 0          | 1          | ✔    | ✔    | Motherboard tray state
| [Error](../wiki/Logic-Types#Error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#Lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)        | int    | -1         | 200        | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -405593895 | -405593895 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |
| [NameHash](../wiki/Logic-Types#NameHash)                  | int    |            |            | ✔    | ❌   |

|Slot<br><br>|Name<br>Class|Icon<br><br>| |Slot<br><br>|Name<br>Class|Icon<br><br>| |Slot<br><br>|Name<br>Class|Icon<br><br>|
|:----------:|:------------|------------|-|:----------:|:------------|------------|-|:----------:|:------------|------------|
| 0  |Data Disk<br>[Data Disk](../wiki/Tools#data-disk)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)|| 1  |Data Disk<br>[Data Disk](../wiki/Tools#data-disk)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Data%20Disk%2070x70.png)|| 2  |Motherboard<br>[Motherboard](../wiki/Computers#motherboards)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Motherboard%2070x70.png)

| Connections | Port     | Description |
|-------------|----------|-------------|
| Data        | 0
| Power       | 1

---------------------------------------------------------------------------------------------------------------------------

## Laptop

> The Laptop functions as a portable IC editor. To operate the Laptop it must be powered with a battery, have a [IC Editor Motherboard](#IC-Editor-Motherboard) in the motherboard slot, and an [Integrated Circuit (IC10)](../wiki/Programmable-Chips#integrated-circuit-ic10) in the [Programmable Chip](../wiki/Programmable-Chips#programmable-chips) Slot.
>
> You must place the laptop down to interact with the onsreen UI.

| Laptop | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Tool/ItemLaptop.gif)| |![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Tool%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 141535121
| Prefab Name | ItemLaptop
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | [Tool](../wiki/Tools)  | 17
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Tools](../wiki/Tools) | 2
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 0W                | 0W
| Heat Generation                   |                   | 

| Made In  | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |
| Energy                                     | 1500 
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 12g 
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5.5g
| [Steel](../wiki/Reagents#Steel)            | 2g 
| [Electrum](../wiki/Reagents#Electrum)      | 5g 
| [Solder](../wiki/Reagents#Solder)          | 5g

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                                | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                                | bool   | 0          | 1          | ✔    | ❌   |
| [PressureExternal](../wiki/Logic-Types#PressureExternal)          | float  | 0          |            | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                                      | bool   | 0          | 1          | ✔    | ✔    |
| [TemperatureExternal](../wiki/Logic-Types#TemperatureExternal)    | float  | 0          |            | ✔    | ❌   |
| [PositionX](../wiki/Logic-Types#PositionX)                        | float  |            |            | ✔    | ❌   |
| [PositionY](../wiki/Logic-Types#PositionY)                        | float  |            |            | ✔    | ❌   |
| [PositionZ](../wiki/Logic-Types#PositionZ)                        | float  |            |            | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                    | int    |            |            | ✔    | ❌   |

|Slot<br><br>|Name<br>Class|Icon<br><br>| |Slot<br><br>|Name<br>Class|Icon<br><br>| |Slot<br><br>|Name<br>Class|Icon<br><br>|
|:----------:|:------------|------------|-|:----------:|:------------|------------|-|:----------:|:------------|------------|
| 0  |Programmable Chip<br>[Programmable Chip](../wiki/Programmable-Chips)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Programmable%20Chip%2070x70.png)|| 1  |Battery<br>[Battery](../wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)|| 2  |Motherboard<br>[Motherboard](../wiki/Computers#motherboards)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Motherboard%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)                   | Type   | Min | Max | Read | Write | Slots | Device Specific Behaviours |
| ------------------------------------------------------------------------- | ------ | --- | --- | ---- | ----- | ----- | ---------------------------|
| [Occupied](../wiki/Logic-Types#Occupied)                                  | bool   | 0   | 1   | ✔    | ❌   | 0,1,2
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                          | int    |     |     | ✔    | ❌   | 0,1,2
| [Quantity](../wiki/Logic-Types#Quantity)                                  |        | 0   |     | ✔    | ❌   | 0,1,2
| [Damage](../wiki/Logic-Types#Damage)                                      | float  | 0   | 1   | ✔    | ❌   | 0,1,2
| [Charge](../wiki/Logic-Types#Charge-1)                                    | int    | 0   |     | ✔    | ❌   | 1
| [ChargeRatio](../wiki/Logic-Types#ChargeRatio)                            | float  | 0   | 1   | ✔    | ❌   | 1
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes)   | int    | 0   | 34  | ✔    | ❌   | 0,1,2
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                            |        | 0   |     | ✔    | ❌   | 0,1,2

---------------------------------------------------------------------------------------------------------------------------

# Motherboards

---------------------------------------------------------------------------------------------------------------------------------

## Communications Motherboard

> When placed in a [Computer](#structure-computer) and connected to a [Landingpad Data And Power](), a [Medium Satellite Dish](../wiki/Satellite-Dishes#structure-Medium-Satellite-Dish), and a [Vending Machine](../wiki/Bulk-Storage#structure-vending-machine) allows [Stationeers](../wiki/Factions#stationeers) to [trade](../wiki/Trading#trading) with suppliers. Adjust the horizontal and vertical attributes of the [Medium Satellite Dish](../wiki/Satellite-Dishes#structure-Medium-Satellite-Dish) either directly or through logic. You need a communications signal of 95% or above to establish reliable communications with a trader. A minimum of a 3x3 clear pad area with a [Landingpad Center]() at the center is required for a trader to land.

* <details><summary>Expand to show UI.</summary>   

  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/Comms.png)

| Communications Motherboard|||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Motherboard.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Motherboard%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ❌
| Prefab Hash | -337075633
| Prefab Name | MotherboardComms
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | [Motherboard](../wiki/Computers/#motherboards) | 6
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300  -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | 
| Energy| 10 | 
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 5g | 5g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g | 5g |
| [Silver `Ag`](../wiki/Reagents#silver-ag-) | 5g | 5g |
| [Electrum](../wiki/Reagents#electrum)      | 2g | 2g |

---------------------------------------------------------------------------------------------------------------------------------

## Sorter Motherboard

> Motherboards are connected to [Computer](#structure-computer)s to perform various technical functions.
>
> The [Norsec-designed](../wiki/Factions#norsec) K-cops 10-10 sorter motherboard permits [Stationeers](../wiki/Factions#stationeers) to control which items a [Sorter](../wiki/Logistics-Devices#Structure-Sorter) does, and does not, permit to pass.

* <details><summary>Expand to show UI.</summary>   

  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/Sorter.png)

| Sorter Motherboard|||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Motherboard.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Motherboard%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ❌
| Prefab Hash | -1908268220
| Prefab Name | MotherboardSorter
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | [Motherboard](../wiki/Computers/#motherboards) | 6
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300  -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | 
| Energy| 10 | 
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 5g | 5g |
| [Silver `Ag`](../wiki/Reagents#silver-ag-) | 5g | 5g |

---------------------------------------------------------------------------------------------------------------------------------

## IC Editor Motherboard

> When placed in a [Computer](#structure-computer), the IC Editor allows players to write and edit IC code, which can then be uploaded to a [Integrated Circuit (IC10)](../wiki/Programmable-Chips#integrated-circuit-ic10) if housed in an [IC Housing](../wiki/Programmable-Chips#Housings).

|IC Editor Motherboard|||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Motherboard.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Motherboard%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ❌
| Prefab Hash | -161107071
| Prefab Name | MotherboardProgrammableChip
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | [Motherboard](../wiki/Computers/#motherboards) | 6 
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300  -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time   | 
| Energy | 10 | 
| [Gold `Au`](../wiki/Reagents#gold-au-) | 5g | 5g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-)| 5g | 5g |

---------------------------------------------------------------------------------------------------------------------------------

## Logic Motherboard

> Motherboards are connected to [Computer](#structure-computer)s to perform various technical functions.
>
> The [Norsec-designed](../wiki/Factions#norsec) K-cops logic motherboard allows [Stationeers](../wiki/Factions#stationeers) to set variables and actions on specific [logic]()-controlled items.

| Logic Motherboard|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Motherboard.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Motherboard%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ❌
| Prefab Hash | 502555944
| Prefab Name | MotherboardLogic
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | [Motherboard](../wiki/Computers/#motherboards) | 6
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA |
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!-- 300  -->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | 
| Energy| 10 | 
| [Gold `Au`](../wiki/Reagents#gold-au-)    | 5g | 5g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-)| 5g | 5g |

---------------------------------------------------------------------------------------------------------------------------------
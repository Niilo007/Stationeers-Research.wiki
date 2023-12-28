* [Home](../wiki)
* [Batteries](../wiki/Batteries)
* [Kit (Power Controller)](../wiki/APC#kit-power-controller)
* [Generators](../wiki/Generators)
* [Transformers](../wiki/Transformers#transformers)
* [Station Batteries](../wiki/Station-Batteries#Station-batteries)
  * [Kit (Battery)](../wiki/Station-Batteries#kit-battery)
    * [Structure (Station Battery)](../wiki/Station-Batteries#structure-station-battery)
  * [Kit (Battery Large)](../wiki/Station-Batteries#kit-battery-large)
    * [Structure (Station Battery (Large))](../wiki/Station-Batteries#structure-station-battery-large)

---------------------------------------------------------------------------------------------------------------------------

# Station Batteries

---------------------------------------------------------------------------------------------------------------------------

## Kit (Battery)

> This kit produces a single [Station Battery](#structure-station-battery).

| Kit (Battery) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/ItemKitBattery.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ❌ 
| Prefab Hash | 1406656973
| Prefab Name | ItemKitBattery
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | 
| Energy| 100| 
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 20g | 20g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 20g | 20g |
| [Steel](../wiki/Reagents#steel)            | 20g | 20g |

---------------------------------------------------------------------------------------------------------------------------

### Structure (Station Battery)

> Providing large-scale, reliable power storage, the [Sinotai](../wiki/Factions#sinotai) 'Dianzi' station battery is the heart of most [Stationeer](../wiki/Factions#stationeers) bases. 
>
> There are a variety of cautions to the design of electrical systems using batteries, and every experienced [Stationeer](../wiki/Factions#stationeers) has a story to tell, hence the Stationeer adage: 'Dianzi cooks, but it also frys.' 
>
> **POWER OUTPUT**
>
> Able to store up to 3600000W of power, there are no practical limits to its throughput, hence it is wise to use [Cable Coil (Heavy)](../wiki/Cables#cable-coil-heavy). Seasoned electrical engineers will also laugh in the face of those who fail to separate out their power generation networks using an [Area Power Control](../wiki/APC#structure-area-power-control) and [Transformer (Large)](../wiki/Transformers#structure-transformer-large).

* <details><summary>Batteries lose charge in cold environments.</summary>   
 
  ![Power Loss](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Battery%20Power%20Loss%20B.PNG)

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHighCrit.png)|
|:-----:|
|**Ignition Source!**|

| Station Battery|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructureBattery_BuildState2.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | -400115994
| Prefab Name | StructureBattery
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA 
| [Autoignition](../wiki/Autoignition) Temperature | NA 
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Battery)](#kit-battery) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool        | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost        | [Iron Sheets](../wiki/Materials#Iron-sheets) | 4
|.............................................................|......................... | .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#Angle-Grinders)
| Upgrade Tool        | [Screwdriver](../wiki/Tools#Screw-Drivers)
|.............................................................| .........................| .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 
| Heat Generation                   |                   | 
|____________ **Battery** ____________ | ______________| ______________
| Charge                           | 3,600,000J

| Placement        |||Dimensions ||
|------------------|-|-|-|-|
| Snapping         | Small Grid|| Length | 2
| Rotation         | Horizontal Only|| Height  | 2
| Required Support | None || Width | 2
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 5 5 0.0 vertex 5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 5 0.0 vertex 5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 5 vertex 5 0.0 5 vertex 5 5 5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 5 vertex 5 5 5 vertex 0.0 5 5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 5 vertex 0.0 5 5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 5 0.0 0.0 vertex 5 5 0.0 vertex 5 0.0 5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 5 0.0 5 vertex 5 5 0.0 vertex 5 5 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 0.0 vertex 5 0.0 0.0 vertex 0.0 0.0 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 5 vertex 5 0.0 0.0 vertex 5 0.0 5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 5 0.0 vertex 0.0 5 5 vertex 5 5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 5 5 vertex 5 5 5 vertex 5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power In Indicator
    outer loop vertex 7.5 2.5 1.25 vertex 5 1.25 1.25 vertex 7.5 0 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Out Indicator
    outer loop vertex 0.0 2.5 1.25 vertex -2.5 1.25 1.25 vertex 0 0 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex 0.0 5 1.25 vertex -1.5 3.75 1.25 vertex 0 2.5 1.25 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Mode](../wiki/Logic-Types#mode)                          | int    | 0          | 6          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Charge](../wiki/Logic-Types#Charge)                      | float  | 0          | 3600000    | ✔    | ❌   | 
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 3600000    | 3600000    | ✔    | ❌   | Maximum charge
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   | Ratio of charge
| [PowerPotential](../wiki/Logic-Types#PowerPotential)      | float  | 0          |            | ✔    | ❌   |
| [PowerActual](../wiki/Logic-Types#PowerActual)            | float  | 0          |            | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | -400115994 | -400115994 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- | --------------------------------------------------- |
| 0    | Empty    | 0%
| 1    | Critical | 0% - 10%
| 2    | VeryLow  | 10% - 25%
| 3    | Low      | 25% - 50%
| 4    | Medium   | 50% - 75%
| 5    | High     | 75% - 100%
| 6    | Full     | 100%

| Connections             | Port     | Description        |  
|-------------------------|----------|--------------------|
| Data                    | 0
| Power Input             | 1
| Power Output            | 2

---------------------------------------------------------------------------------------------------------------------------

## Kit (Battery Large)
| Kit (Battery Large) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/ItemKitBatteryLarge.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -21225041
| Prefab Name | ItemKitBatteryLarge
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)| 
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)|
| Time                                         | 
| Energy                                       | 100 
| [Gold `Au`](../wiki/Reagents#gold-au-)       | 35g
| [Copper `Cu`](../wiki/Reagents#copper-cu-)   | 35g
| [Steel](../wiki/Reagents#Steel)              | 35g 
| [Electrum](../wiki/Reagents#Electrum)        | 10g 
| [Silicon `Si`](../wiki/Reagents#silicon-si-) | 5g 
| [Stellite](../wiki/Reagents#Stellite)        | 2g 

---------------------------------------------------------------------------------------------------------------------------

### Structure (Station Battery (Large))

> Providing even better large-scale, reliable power storage than the [Station Battery](#structure-station-battery), the [Sinotai](../wiki/Factions#sinotai) 'Da Dianchi' large station battery is the heart of most [Stationeer](../wiki/Factions#stationeers) bases. 
>
> There are a variety of cautions to the design of electrical systems using batteries, and every experienced [Stationeer](../wiki/Factions#stationeers) has a story to tell, hence the Stationeer adage: 'Dianzi cooks, but it also frys.' 
>
> **POWER OUTPUT**
>
> Able to store up to 9000001 watts of power, there are no practical limits to its throughput, hence it is wise to use [Cable Coil (Heavy)](../wiki/Cables#cable-coil-heavy). Seasoned electrical engineers will also laugh in the face of those who fail to separate out their power generation networks using an [Area Power Control](../wiki/APC#structure-area-power-control) and [Transformer (Large)](../wiki/Transformers#structure-transformer-large).

* [](.)<details><summary>Batteries lose charge in cold environments.</summary>   
  ![Power Loss](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Battery%20Power%20Loss%20B.PNG)

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHighCrit.png)|
|:-----:|
|**Ignition Source!**|

| Station Battery (Large)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructureBatteryLarge_BuildState2.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | -1388288459
| Prefab Name | StructureBatteryLarge
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Battery Large)](#kit-battery-large) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool        | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost        | [Steel Sheets](../wiki/Materials#Steel-sheets) | 4
|.............................................................|......................... | .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#Angle-Grinders)
| Upgrade Tool        | [Screwdriver](../wiki/Tools#Screw-Drivers)
| Upgrade Cost        | [Electronic Parts](../wiki/Materials#electronic-parts) | 2
|.............................................................| .........................| .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 
| Heat Generation                   |                   | 
|____________ **Battery** ____________ | ______________| ______________
|Charge| 9,000,001J

| Placement        |||Dimensions ||
|------------------|-|-|-|-|
| Snapping         | Small Grid|| Length | 2
| Rotation         | Horizontal Only|| Height  | 4
| Required Support | None || Width | 2
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 5 5 0.0 vertex 5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 5 0.0 vertex 5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 10 vertex 5 0.0 10 vertex 5 5 10 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 10 vertex 5 5 10 vertex 0.0 5 10 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 10 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 10 vertex 0.0 5 10 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 5 0.0 0.0 vertex 5 5 0.0 vertex 5 0.0 10 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 5 0.0 10 vertex 5 5 0.0 vertex 5 5 10 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 0.0 vertex 5 0.0 0.0 vertex 0.0 0.0 10 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 10 vertex 5 0.0 0.0 vertex 5 0.0 10 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 5 0.0 vertex 0.0 5 10 vertex 5 5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 5 10 vertex 5 5 10 vertex 5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power In Indicator
    outer loop vertex 7.5 2.5 1.25 vertex 5 1.25 1.25 vertex 7.5 0 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Out Indicator
    outer loop vertex 0.0 2.5 1.25 vertex -2.5 1.25 1.25 vertex 0 0 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex 0.0 5 1.25 vertex -1.5 3.75 1.25 vertex 0 2.5 1.25 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Mode](../wiki/Logic-Types#mode)                          | int    | 0          | 6          | ✔    | ❌    | 
| [Error](../wiki/Logic-Types#error)                        | bool   | 0          | 1          | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [Charge](../wiki/Logic-Types#Charge)                      | float  | 0          | 9000001    | ✔    | ❌   | 
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 9000001    | 9000001    | ✔    | ❌   | Maximum charge
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   | Ratio of charge
| [PowerPotential](../wiki/Logic-Types#PowerPotential)      | float  | 0          |            | ✔    | ❌   |
| [PowerActual](../wiki/Logic-Types#PowerActual)            | float  | 0          |            | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | -1388288459| -1388288459| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode) |Name| Description    |
| ---- | -------- | --------------------------------------------------- |
| 0    | Empty    | 0%
| 1    | Critical | 0% - 10%
| 2    | VeryLow  | 10% - 25%
| 3    | Low      | 25% - 50%
| 4    | Medium   | 50% - 75%
| 5    | High     | 75% - 100%
| 6    | Full     | 100%

| Connections             | Port     | Description        |  
|-------------------------|----------|--------------------|
| Data                    | 0
| Power Input             | 1
| Power Output            | 2

---------------------------------------------------------------------------------------------------------------------------
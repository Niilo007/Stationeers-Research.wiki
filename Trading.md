* [Home](../wiki)
* [Satellite Dishes](../wiki/Satellite-Dishes#Satellite-Dishes)
* [Kit (Landing Pad Basic)](../wiki/Trading#Kit-Landing-Pad-Basic)
  * [Structure (Landingpad Center)](../wiki/Trading#structure-landingpad-Center)
  * [Structure (Landingpad Data And Power)](../wiki/Trading#structure-landingpad-data-and-power)
  * [Structure (Landingpad Straight)](../wiki/Trading#structure-landingpad-Straight)
  * [Structure (Landingpad Cross)](../wiki/Trading#structure-landingpad-Cross)
  * [Structure (Landingpad Diagonal)](../wiki/Trading#structure-landingpad-Diagonal)
* [Kit (Landing Pad Runway)](../wiki/Trading#Kit-Landing-Pad-Runway)
  * [Structure (Landingpad Threshhold)](../wiki/Trading#Structure-Landingpad-Threshhold)
  * [Structure (Landingpad Taxi Straight)](../wiki/Trading#Structure-Landingpad-Taxi-Straight)
  * [Structure (Landingpad Taxi Hold)](../wiki/Trading#Structure-Landingpad-Taxi-Hold)
  * [Structure (Trader Waypoint)](../wiki/Trading#Structure-Trader-Waypoint)
  * [Structure (Landingpad Taxi Corner)](../wiki/Trading#Structure-Landingpad-Taxi-Corner)
* [Trading](../wiki/Trading#Trading)
  * [Requirements](../wiki/Trading#requirements)
  * [Trader Tiers](../wiki/Trading#trader-tiers)
  * [Trader Ships](../wiki/Trading#trader-ships)
  * [Trader Types](../wiki/Trading#trader-types)
    * [All Alloys](../wiki/Trading#All-Alloys)
    * [Build INC](../wiki/Trading#Build-INC)
    * [More Ore Less](../wiki/Trading#More-Ore-Less)
    * [Green Futures](../wiki/Trading#Green-Futures)
    * [GasForLess](../wiki/Trading#GasForLess)
  * [Trader Only Items](../wiki/Trading#trader-only-items)

---------------------------------------------------------------------------------------------------------------------------

# Kit (Landing Pad Basic)

> The basic pieces required to build a functional landing pad.

| Kit (Landing Pad Basic) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Trade/ItemKitLandingPadBasic.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ | 
| Prefab Hash| 293581318
| Prefab Name| ItemKitLandingPadBasic
|______________ **Item** ______________| ____________| ____________
| Stack Size | 10 |
| [Class](../wiki/Item-Classes#item-classes) |
| [SortingClass](../wiki/Item-Classes#sorting-classes) | 
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | NA |
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!--℃-->

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | 
| Energy| 500 | 
| [Copper `Cu`](../wiki/Reagents#copper-cu-)| 1g | 1g |
| [Steel](../wiki/Reagents#steel)| 5g | 5g |

---------------------------------------------------------------------------------------------------------------------------

## Structure (Landingpad Data And Power)

> Provides power to the landing pad. The data port must be connected to the data port of a [computer](../wiki/Computers#structure-computer) with a [communications motherboard](../wiki/Computers#communications-motherboard) for a trader to be called in to land.

| Landingpad Data And Power|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Trade/Landingpad_DataConnectionPiece_BuildState1.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
| Prefab Hash| -2066405918
| Prefab Name| Landingpad_DataConnectionPiece
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Landing Pad Basic)](#kit-Landing-Pad-Basic) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#Angle-Grinders)
| Upgrade Cost | [Cable Coil](../wiki/Cables#cable-coil) | 10
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                  | 
| Heat Generation                   |              | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Large Grid|| Length | 
|Rotation| Horizontal Only|| Height  | 
|Required Support| None || Width | 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min | Max | Read | Write | Device Specific Behaviours |
| -------------------------------------------------------------------- | ------ | --- | --- | ---- | ----- | --------------------------- |
| [Power](../wiki/Logic-Types#power)                                   | bool   | 0   | 1   | ✔    | ❌     |
| [Mode](../wiki/Logic-Types#mode)                                     | int    | 0   | 4   | ✔    | ❌     | State
| [Error](../wiki/Logic-Types#error)                                   | bool   | 0   | 1   | ✔    | ❌     |
| [Pressure](../wiki/Logic-Types#pressure)                             | float  | 0   |     | ✔    | ❌     |
| [Temperature](../wiki/Logic-Types#Temperature)                       | float  | 0   |     | ✔    | ❌     |
| [Activate](../wiki/Logic-Types#activate)                             | bool   | 0   | 1   | ✔    | ✔      | Button 
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                       | float  | 0   | 1   | ✔    | ❌     |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)         | float  | 0   | 1   | ✔    | ❌     |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)                   | float  | 0   | 1   | ✔    | ❌     |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)                 | float  | 0   | 1   | ✔    | ❌     |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)                 | float  | 0   | 1   | ✔    | ❌     |
| [RatioWater](../wiki/Logic-Types#RatioWater)                         | float  | 0   | 1   | ✔    | ❌     |
| [Vertical](../wiki/Logic-Types#Vertical)                             | float  | 0   | 50  | ✔    | ✔      | Waypoint height
| [On](../wiki/Logic-Types#on)                                         | bool   | 0   | 1   | ✔    | ✔      |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int    | -1  | 10  | ✔    | ❌     |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                         | float  | 0   |     | ✔    | ❌     |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)           | float  | 0   | 1   | ✔    | ❌     |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int    | -2066405918| -2066405918| ✔ | ❌ |
| [Combustion](../wiki/Logic-Types#Combustion)                         | bool   | 0   | 1   | ✔    | ❌     |
| [ContactTypeId](../wiki/Logic-Types#ContactTypeId)                   | int    |     |     | ✔    | ❌     |
| [ReferenceId](../wiki/Logic-Types#referenceid)                       | int    |     |     | ✔    | ❌     |


| [Mode](../wiki/Logic-Types#mode)|| Description |
| ---- | -------- |-------------|
| 0 | None| 
| 1 | NoContact| 
| 2 | Moving| Trader is taxiing, taking off or landing.
| 3 | Holding| Trader is waiting at a [Landingpad Taxi Hold]()
| 4 | Landed| Trader is landed on the pad.

|Connections              |          |
|-------------------------|----------|
| Data                    | 0
| Power                   | 1
| LandingPad Input        | 2
| LandingPad Input        | 3
| LandingPad Input        | 4

--------------------------------------------------------------------------------------------------------------------------- 

# Trading

[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/TradePageIcons/Dish3.png "Dish")](../wiki/Satellite-Dishes#satellite-dishes)[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/TradePageIcons/Vender.png "Vender")](../wiki/Bulk-Storage#structure-vending-machine)
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/TradePageIcons/PC2.png "Computer")](../wiki/Computers#structure-computer)
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/TradePageIcons/Data1.png "")](#)<br>
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/TradePageIcons/EdgeTop2.png "")](#)<br>
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/TradePageIcons/WP3.png "")](#)
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/TradePageIcons/End1.png "")](#)
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/TradePageIcons/Section1.png "")](#)
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/TradePageIcons/Hold1.png "")](#)
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/TradePageIcons/Section1.png "")](#)
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/TradePageIcons/Side1.png "")](#)
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/TradePageIcons/Center1.png "")](#)
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/TradePageIcons/Side1.png "")](#)
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/TradePageIcons/EdgeBottom2.png "")](#)<br>

--------------------------------------------------------------------------------------------------------------------------- 

## Requirements

* Traders will not land or depart during [storms]().

### Pad Size

![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/3x3Pad.png)
![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/5x5Pad.png)
![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/6x6Pad.png)
![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/7x7Pad.png)
![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/9x9Pad.png)

* Traders will not attempt to land if the selected pad is smaller than the required size.
  * The required landing pad size is indicated on the [comms terminal]() with the above icons.

### Runway

![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/Rw15.png)
![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/Rw20.png)

* []()<details><summary>Some trader [ship types](#Trader-Ships) require a runway to land on.</summary>    
  * TBA

### Breathable Atmosphere

![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/O2.png)

* Traders with this icon on the [comms terminal]() will not exit their ship, unless the atmosphere around the ship is safe for [humans](../wiki/Entities#humans).
  * The trader can be told to depart by pressing the button on the [Landingpad Data And Power](#structure-landingpad-data-and-power) structure.

---------------------------------------------------------------------------------------------------------------------------------------

## Trader Tiers

### Tier 1

![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/icon_satellite_i.png)

* Tier 1 traders can always be resolved and interrogated with just a [Small Satellite Dish](../wiki/Satellite-Dishes#structure-small-satellite-dish).
  * The [Medium Satellite Dish](../wiki/Satellite-Dishes#structure-medium-satellite-dish) and [Large Satellite Dish](../wiki/Satellite-Dishes#structure-large-satellite-dish) can be used, but are very slow to turn. compared to the [Small Satellite Dish](../wiki/Satellite-Dishes#structure-small-satellite-dish).
* Tier 1 traders are always 3x3 in pad size, and never require a [runway](#Runway) or [atmosphere](#Breathable-Atmosphere).

### Tier 2

![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/icon_satellite_ii.png)

* Tier 2 traders can usually be resolved and interrogated with a [Small Satellite Dish](../wiki/Satellite-Dishes#structure-small-satellite-dish).
  * Some tier 2 traders are too far away for the [Small Satellite Dish](../wiki/Satellite-Dishes#structure-small-satellite-dish) and must be interrogated with the [Medium Satellite Dish](../wiki/Satellite-Dishes#structure-medium-satellite-dish) or [Large Satellite Dish](../wiki/Satellite-Dishes#structure-large-satellite-dish) instead.
* Tier 2 traders sell everything that [Tier 1](#Tier-1) traders do, and some more advanced items.
  * See [Trader Types](#Trader-Types) for a list off all tradeable items.

### Tier 3

![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/icon_satellite_iii.png)

* The [Medium Satellite Dish](../wiki/Satellite-Dishes#structure-medium-satellite-dish) is powerful enough to interrogate most tier 3 traders.
  * Some tier 3 traders are too far away for the [Medium Satellite Dish](../wiki/Satellite-Dishes#structure-medium-satellite-dish) and must be interrogated with the [Large Satellite Dish](../wiki/Satellite-Dishes#structure-large-satellite-dish) instead.
* Tier 3 traders sell everything that [Tier 1](#Tier-1) and [Tier 2](#Tier-2) traders do, and some more advanced items.
  * See [Trader Types](#Trader-Types) for a list off all tradeable items.

---------------------------------------------------------------------------------------------------------------------------------------

## Trader Ships

||Details: ||
|--|--:|:--|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/icon_satellite_i.png) ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/3x3Pad.png) ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Ships/3x3T1New.png)|Height: <br> Width: <br> Length:| 2 Frames <br> 2.9 Frames <br> 2.9 Frames

||Details: ||
|--|--:|:--|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/icon_satellite_i.png) ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/3x3Pad.png) ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Ships/3x3T1GasNew.png)|Height: <br> Width: <br> Length:| 2.5 Frames <br> 2.9 Frames <br> 2.9 Frames

||Details: ||
|--|--:|:--|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/icon_satellite_ii.png) ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/5x5Pad.png) ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Ships/5x5T2New.png)|Height: <br> Width: <br> Length:| 2.5 Frames <br> 2.9 Frames <br> 4.9 Frames

||Details: ||
|--|--:|:--|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/icon_satellite_ii.png) ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/5x5Pad.png) ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Ships/5x5T2GasNew.png)|Height: <br> Width: <br> Length:| 2.6 Frames <br> 2.9 Frames <br> 4.9 Frames

||Details: ||
|--|--:|:--|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/icon_satellite_iii.png) ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/6x6Pad.png) ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Ships/6x6T3New.png)|Height: <br> Width: <br> Length:| 4.9 Frames <br> 6.5 Frames <br> 6.5 Frames

||Details: ||
|--|--:|:--|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/icon_satellite_iii.png) ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/6x6Pad.png) ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Ships/6x6T3GasNew.png)|Height: <br> Width: <br> Length:| 4 Frames <br> 6.5 Frames <br> 6.5 Frames

||Details: ||
|--|--:|:--|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Ships/7x7x15T2New.png)<br>![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/icon_satellite_iii.png) ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/7x7Pad.png) ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/Rw15.png)|Height: <br> Width: <br> Length:| 2.5 Frames <br> 4.9 Frames <br> 6.5 Frames

||Details: ||
|--|--:|:--|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Ships/9x9x20T3New.png)<br>![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/icon_satellite_iii.png) ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/9x9Pad.png) ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Computer%20UI/Rw20.png)|Height: <br> Width: <br> Length:| 2.6 Frames <br> 6.1 Frames <br> 8.5 Frames

---------------------------------------------------------------------------------------------------------------------------------------

## Trader Types
| Name             | Type               | [ContactTypeId](../wiki/Logic-Types#contacttypeid)    |
|------------------|--------------------|------------------|
|[All Alloys](#All-Alloys)        | AlloyTrader        |54412100          |
|[Build INC](#Build-INC)         | Construction Trader|175935584         |
|[More Ore Less](#More-Ore-Less)     | OreTrader          |-1374574351       |
|[Green Futures](#Green-Futures)     | HydroponicsTrader  |-1077922067       |
|[GasForLess](#GasForLess)        | GasTrader          |-470575659        |

--------------------------------------------------------------------------------------------------------------------------- 

### All Alloys

| Sells                  | Price     | Amount    | Tier     | Chance    | Details
|------------------------|-----------|-----------|----------|-----------|---------------------------------------|
| [Ingot (Steel)](../wiki/Ingots#steel)          | €1.50     | 200 - 200 |          |
| [Ingot (Solder)](../wiki/Ingots#solder)         | €2.50     | 100 - 100 |          |
| [Ingot (Constantan)](../wiki/Ingots#constantan)     | €3.00     | 100 - 100 |          |
| [Ingot (Electrum)](../wiki/Ingots#electrum)       | €4.00     | 100 - 100 |          |
| [Ingot (Invar)](../wiki/Ingots#invar)          | €5.00     | 100 - 100 |          |
| [Ingot (Astroloy)](../wiki/Ingots#astroloy)       | €11.00    | 100 - 100 | 2        |
| [Ingot (Waspaloy)](../wiki/Ingots#waspaloy)       | €15.00    | 100 - 100 | 2        |
| [Ingot (Hastelloy)](../wiki/Ingots#hastelloy)      | €15.00    | 100 - 100 | 2        |
| [Ingot (Inconel)](../wiki/Ingots#inconel)        | €12.00    | 100 - 100 | 2        |
| [Ingot (Stellite)](../wiki/Ingots#stellite)       | €12.00    | 100 - 100 | 2        |

| Buys                   | Price     | Amount    | Tier     | Chance    | Details
|------------------------|-----------|-----------|----------|-----------|---------------------------------------|
| [Ore (Iron)](../wiki/ores#iron)               | €1.00     | 600 - 600 |          |
| [Ore (Copper)](../wiki/ores#copper)           | €1.20     | 600 - 600 |          |
| [Ore (Silicon)](../wiki/ores#silicon)         | €1.40     | 400 - 400 |          |
| [Ore (Gold)](../wiki/ores#gold)               | €1.80     | 400 - 400 |          |
| [Ore (Coal)](../wiki/ores#coal)               | €1.20     | 400 - 400 |          |
| [Ore (Lead)](../wiki/ores#lead)               | €2.50     | 200 - 200 | 2        |
| [Ore (Nickel)](../wiki/ores#nickel)           | €3.00     | 200 - 200 | 2        |
| [Ore (Silver)](../wiki/ores#silver)           | €3.00     | 200 - 200 | 2        |
| [Ore (Cobalt)](../wiki/ores#cobalt)           | €3.00     | 200 - 200 | 2        |
| Regular Fuel x100 mole | €10.00    | 5 - 10    | 2        |           |Vol >65%, O₂ >32%
| NoS Fuel x100 mole     | €25.00    | 5 - 10    | 3        |           |Vol >49%, N₂O >49%

--------------------------------------------------------------------------------------------------------------------------- 

### Build INC

| Sells                  | Price     | Amount    | Tier     | Chance    | Details
|------------------------|-----------|-----------|----------|-----------|---------------------------------------|
| [Steel Frames](../wiki/Frames#Steel-Frames)               | €3.00     | 150 - 150 |          |
| [Kit (Wall)](../wiki/Walls#kit-wall)                      | €1.50     | 100 - 100 |          |
| [Steel Sheets](../wiki/Materials#steel-sheets)            | €0.75     | 200 - 200 |          |
| [Plastic Sheets](../wiki/Materials#plastic-sheets)        | €0.75     | 100 - 100 |          |
| [Glass Sheets](../wiki/Materials#glass-sheets)            | €3.00     | 50 - 50   |          |
| [Cable Coil](../wiki/Cables#cable-coil)                   | €0.75     | 200 - 200 |          |
| [Kit (Pipe)](../wiki/Pipes#kit-pipe)                      | €0.50     | 200 - 200 |          |
| [Cable Coil (Heavy)](../wiki/Cables#Cable-Coil-heavy)     | €1.50     | 200 - 200 | 2        |

| Buys                   | Price     | Amount    | Tier     | Chance    | Details
|------------------------|-----------|-----------|----------|-----------|---------------------------------------|
| [Ingot (Steel)](../wiki/Ingots#steel)          | €1.25     | 300 - 300 |          |
| [Ingot (Solder)](../wiki/Ingots#solder)          | €2.00     | 300 - 300 |          |
| [Ingot (Constantan)](../wiki/Ingots#constantan)    | €2.50     | 300 - 300 |          |
| [Ingot (Electrum)](../wiki/Ingots#electrum)       | €3.00     | 300 - 300 |          |
| [Ingot (Invar)](../wiki/Ingots#invar)          | €3.00     | 300 - 300 |          |
| [Ingot (Astroloy)](../wiki/Ingots#astroloy)       | €11.00    | 300 - 300 | 2        |
| [Ingot (Waspaloy)](../wiki/Ingots#waspaloy)      | €14.00    | 300 - 300 | 2        |
| [Ingot (Hastelloy)](../wiki/Ingots#hastelloy)     | €15.00    | 300 - 300 | 2        |
| [Ingot (Inconel)](../wiki/Ingots#inconel)        | €12.00    | 300 - 300 | 2        |
| [Ingot (Stellite)](../wiki/Ingots#stellite)       | €12.00    | 300 - 300 | 2        |
| [Autolathe Printer Mod]()  | €200.00   | 1 - 1     |          | 25%
| Oxygen Top Up x100 mole| €7.50     | 5 - 20    |          | 20% | 0℃-40℃, 99% Pure
| Drinking Water x100 mole| €15.00   | 3 - 8     |          | 20% | 0℃-40℃, 99% Pure
| Ship Refuel x100 mole  | €20.00    | 5 - 10    |          | 50% | >32% O₂, >65% Vol

--------------------------------------------------------------------------------------------------------------------------- 

### More Ore Less

| Sells                  | Price     | Amount    | Tier     | Chance    | Details
|------------------------|-----------|-----------|----------|-----------|---------------------------------------|
| [Ore (Iron)](../wiki/ores#Iron)| €1.00     | 800 - 800 |          |
| [Ore (Copper)](../wiki/ores#Copper) | €1.20     | 400 - 400 |          |
| [Ore (Silicon)](../wiki/ores#silicon)       | €1.40     | 400 - 400 |          |
| [Ore (Gold)](../wiki/ores#Gold) | €1.80     | 200 - 200 |          |
| [Ore (Coal)](../wiki/ores#Coal)| €1.20     | 400 - 400 |          |
| [Ice (Oxite)](../wiki/ores#Oxite)            | €0.50     | 300 - 300 |          |
| [Ice (Volatiles)](../wiki/Ores#volatiles)        | €0.75     | 150 - 150 |          |
| Unprocessed Ore        | €0.20     | 800 - 800 |          |   
| [Ore (Lead)](../wiki/ores#Lead)   | €2.50     | 200 - 200 | 2        |
| [Ore (Nickel)](../wiki/ores#Nickel) | €4.00     | 200 - 200 | 2        |
| [Ore (Silver)](../wiki/ores#Silver)  | €3.00     | 200 - 200 | 2        |
| [Ore (Cobalt)](../wiki/ores#Cobalt) | €4.00     | 200 - 200 | 3        |
| Junk Ore               | €0.00     | 800 - 800 |          | 30%  | 0.1g Iron or 0.1g Copper or 0.1g Silicon

| Buys                   | Price     | Amount    | Tier     | Chance    | Details
|------------------------|-----------|-----------|----------|-----------|---------------------------------------|
| [Canned Edamame](../wiki/Foods#Canned-Edamame)         | €20.00    | 5 - 5     |          |           | >=100%
| [Canned Rice Pudding](../wiki/Foods#Canned-Rice-Pudding)    | €35.00    | 5 - 35    |          |           | >=100%
| [Tomato Soup](../wiki/Foods#Tomato-Soup)            | €35.00    | 5 - 5     |          |           | >=100% 
| [Pumpkin Soup](../wiki/Foods#pumpkin-soup)           | €80.00    | 5 - 5     |          |           | >=100% 
| [Corn Soup](../wiki/Foods#corn-soup)              | €80.00    | 5 - 5     |          |           | >=100% 
| [Mining Drill (Heavy)](../wiki/Tools#mining-drill-heavy)   | €200.00   | 1 - 3     |          | ?
| [Hard Mining Backpack](../wiki/Backpacks#hard-mining-backpack)   | €100.00   | 1 - 1     |          | ?
| [Mining Belt Mk II](../wiki/Belts#mining-belt-mk-ii)      | €100.00   | 1 - 1     |          | ?
| Fitted-Out [HardSuit](../wiki/Suits#hardsuit)    | €500.00   | 1 - 1     |          | ?
| Oxygen Top Up x100 mole| €7.50     | 5 - 20    |          | 20% | 0℃-40℃, 99% Pure
| Drinking Water x100 mole| €15.00   | 3 - 8     |          | 20% | 0℃-40℃, 99% Pure
| Ship Refuel x100 mole  | €20.00    | 5 - 10    |          | 50% | >32% O₂, >65% Vol

--------------------------------------------------------------------------------------------------------------------------- 

### Green Futures

| Sells                        | Price     | Amount    | Tier     | Chance    | Details
|------------------------------|-----------|-----------|----------|-----------|---------------------------------------|
| [Fern 3x Seed](../wiki/Plants#Fern-seeds) Kit             | €100.00   | 1 - 1     |          |
| [Mushroom 3x Seed](../wiki/Plants#Mushroom-seeds) Kit         | €300.00   | 1 - 1     |          |
| [Corn 3x Seed](../wiki/Plants#Corn-seeds) Kit             | €300.00   | 1 - 1     |          |
| [Potato 3x Seed](../wiki/Plants#Potato-seeds) Kit           | €50.00    | 1 - 1     |          |
| [Pumpkin 3x Seed](../wiki/Plants#Pumpkin-seeds) Kit          | €400.00   | 1 - 1     |          |
| [Rice 3x Seed](../wiki/Plants#Rice-seeds) Kit             | €200.00   | 1 - 1     |          |
| [Soybean 3x Seed](../wiki/Plants#Soybean-seeds) Kit          | €200.00   | 1 - 1     |          |
| [Switchgrass 3x Seed](../wiki/Plants#Switchgrass-seeds) Kit      | €200.00   | 1 - 1     |          |
| [Tomato 3x Seed](../wiki/Plants#Tomato-seeds) Kit           | €50.00    | 1 - 1     |          |
| [Wheat 3x Seed](../wiki/Plants#Wheat-seeds) Kit            | €50.00    | 1 - 1     |          |
| Winterspawn (Alpha variant)  | €600.00| 1 - 4    | 3        | 50%
| Winterspawn (Beta variant)   | €800.00| 1 - 1     | 3        | 30%
| Hades Flower (Aplha strain)  | €600.00| 1 - 4    | 3        | 50%
| Hades Flower (Beta strain)   | €800.00| 1 - 1     | 3        | 30%
| [Darga Fern](../wiki/plants#darga-fern)                   | €500.00   | 2 - 2     | 3        | 50%
| Alien Mushroom               | €1000.00  | 1 - 1     | 3        | 50%
| Tropical Lily                | €100.00   | 1 - 5     | 3        |
| Fast Growing [Potato](../wiki/plants#potato)          | €600.00   | 1 - 1     | 3        | 30% | 80% Growth time
| Fertilized Egg               | €1000.00  | 1 - 1     | 3        | 20%

| Buys                       | Price     | Amount    | Tier     | Chance    | Details
|----------------------------|-----------|-----------|----------|-----------|---------------------------------------|
| [Carbon Dioxide](../wiki/Gasses#Carbon-Dioxide) x100 mole   | €10.00    | 20 - 20   |          |
| [Water](../wiki/Gasses#Water) x100 mole            | €15.00    | 30 - 30   |          |
| [Potato](../wiki/plants#potato)                     | €3.00     | 50 - 50   |          |
| [Wheat](../wiki/plants#Wheat)                     | €6.00     | 30 - 30   |          |
| [Rice](../wiki/plants#rice)                       | €6.00     | 30 - 30   |          |
| [Corn](../wiki/plants#corn)                       | €12.00    | 30 - 30   |          |
| [Soybean](../wiki/plants#Soybean)                    | €6.00     | 30 - 30   |          |
| [Mushroom](../wiki/plants#Mushroom)                   | €8.00     | 30 - 30   |          |
| [Tomato](../wiki/plants#Tomato)                     | €6.00     | 30 - 30   |          |
| [Pumpkin](../wiki/plants#Pumpkin)                    | €12.00    | 30 - 30   |          |
| Plant Genetic Splicer      | €500.00   | 1 - 1     | 3        | 20%
| Plant Genetic Stabilizer   | €500.00   | 1 - 1     | 3        | 20%
| Plant Genetic Analyzer     | €40.00    | 1 - 1     |          | 30%
| Oxygen Top Up x100 mole| €7.50     | 5 - 20    |          | 20% | 0℃-40℃, 99% Pure
| Drinking Water x100 mole| €15.00   | 3 - 8     |          | 20% | 0℃-40℃, 99% Pure
| Ship Refuel x100 mole  | €20.00    | 5 - 10    |          | 50% | >32% O₂, >65% Vol

--------------------------------------------------------------------------------------------------------------------------- 

### GasForLess

| Sells                        | Price     | Amount    | Tier     | Chance    | Details
|------------------------------|-----------|-----------|----------|-----------|---------------------------------------|
| [Oxygen](../wiki/Gasses#oxygen) x100 mole             | €5.00     | 40 - 40   |          |           | 20℃
| [Nitrogen](../wiki/Gasses#Nitrogen) x100 mole           | €3.00     | 40 - 40   |          |           | 20℃
| [Carbon Dioxide](../wiki/Gasses#Carbon-Dioxide) x100 mole     | €7.5      | 20 - 20   |          |           | 20℃ 
| [Volatiles](../wiki/Gasses#Volatiles) x100 mole          | €7.5      | 20 - 20   |          |           | 20℃ 
| [Pollutant](../wiki/Gasses#Pollutant) x100 mole          | €-1.00    | 30 - 40   |          |           | 20℃
| [Water](../wiki/Gasses#Water) x100 mole              | €20.00    | 10 - 40   |          |           | 20℃
| [Nitrous Oxide]() x100 mole      | €50.00    | 10 - 40   |          |           | 20℃
| Dirty Volatiles x100 mole    | €2.00     | 50 - 100  |          |           | 500℃, 65% Vol, 30% CO₂, 5% Pol
| [Steam](../wiki/Gasses#Steam) x100 mole              | €10.00    | 50 - 100  |          |           | 800℃
| Oxygen Canister              | €10.00    | 5 - 5     |          |           | 20℃, 150 Moles, [Canister](../wiki/Gas-Canisters#gas-canister)
| Fuel Canister                | €20.00    | 5 - 5     |          |           | 20℃, Vol 100 Moles, O₂ 50 Moles, [Canister](../wiki/Gas-Canisters#gas-canister)
| Water Canister               | €40.00    | 5 - 5     |          |           | 20℃, 150 Moles
| Nitrogen Canister            | €10.00    | 5 - 5     |          |           | 20℃, 150 Moles, [Canister](../wiki/Gas-Canisters#gas-canister)
| Emergency Water              | €50.00    | 5 - 5     |          |           | 1.5 l, [Water Bottle](../Liquid-Bottles#water-bottle)

| Buys                       | Price     | Amount    | Tier     | Chance    | Details
|----------------------------|-----------|-----------|----------|-----------|---------------------------------------|
| [Ice (Oxite)](../wiki/ores#oxite)                | €0.50     | 300 - 600 |          |           | Traders wont buy from [Venus](../wiki/Venus) or [Vulcan](../wiki/Vulcan)
| [Ice (Nitrice)](../wiki/ores#nitrice)              | €1.00     | 300 - 600 |          |           | Traders wont buy from [Venus](../wiki/Venus) or [Vulcan](../wiki/Vulcan)
| [Ice (Water)](../wiki/Ores#ice)                | €1.50     | 300 - 600 |          |           | Traders wont buy from [Venus](../wiki/Venus) or [Vulcan](../wiki/Vulcan)
| [Ice (Volatiles)](../wiki/Ores#volatiles)   | €0.80     | 300 - 600 |          |           | Traders wont buy from [Venus](../wiki/Venus) or [Vulcan](../wiki/Vulcan)
| Volatiles From Vulcan x100 mole| €5.00 | 100 - 200 |          |           | 10℃-30℃, 99% Pure, Traders will only buy from [Vulcan](../wiki/Vulcan)
| Oxygen From Europa x100 mole| €1.00    | 100 - 200 |          |           | 10℃-30℃, 99% Pure, Traders will only buy from [Europa](../wiki/Jupiter#Europa)
| Carbon Dioxide From Venus x100 mole| €7.00| 50 - 100 |        |           | 10℃-30℃, 99% Pure, Traders will only buy from [Venus](../wiki/Venus)
| [Empty Gas Bottles](../wiki/Gas-Canisters#gas-canister)           | €7.50     | 10 - 20|         | 25%          | <1 Mole, [Canister](../wiki/Gas-Canisters#gas-canister)
| Heavy Filter (Nitrogen)     | €30.00     | 1 - 3 | 2        | 8.33%        | >99% Condition
| Heavy Filter (Oxygen)       | €30.00     | 1 - 3 | 2        | 8.33%        | >99% Condition
| Heavy Filter (Pollutants)       | €30.00     | 1 - 3 | 2        | 8.33%        | >99% Condition
| Heavy Filter (Volatiles)       | €30.00     | 1 - 3 | 2        | 8.33%        | >99% Condition
| Heavy Filter (Nitrous Oxide)       | €30.00     | 1 - 3 | 2        | 8.33%        | >99% Condition
| Heavy Filter (Carbon Dioxide)       | €30.00     | 1 - 3 | 2        | 8.33%        | >99% Condition
| [Pumpkin Pie](../wiki/Foods#pumpkin-pie)       | €200.00     | 1 - 3 |        | 30%        | 

---------------------------------------------------------------------------------------------------------------------------------------

## Trader Only Items
* Trader only items are items that cannot be [fabricated](../wiki/Fabricators), [grown](../wiki/plants), mined out of the ground, etc.
* [High Volume Gas Canister](https://github.com/Niilo007/Stationeers-Research/wiki/Gas-Canisters#high-volume-gas-canister)
* [Battery Wireless Cell Extra Large](https://github.com/Niilo007/Stationeers-Research/wiki/Batteries#battery-wireless-cell-extra-large)

---------------------------------------------------------------------------------------------------------------------------------------
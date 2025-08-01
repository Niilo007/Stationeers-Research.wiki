* [Home](../wiki)

-----------------------------------------------------------------------------------------------------------------------------------------------

# InfoCards

```mermaid
---
title: InfoCards
---
classDiagram
    Primary Card <|-- General 
    General <|-- Durability 
    General <|-- Battery
    General <|-- Internal 
    Internal <|--Rocket Engine
    Made In ..> Item 
    Logic Slots ..>Slot
    Slot ..> General
    Ignition Source..> General
    Fails Explosively..> General
    Exhausts Toxins ..> General
    Connections ..> Structure
    Pins ..> Device Logic Variables
    Device Logic Variables ..> General 
    Mode ..> General
    `Placement / Dimensions` ..> Structure
    Item <|-- `Ore / Ice`
    Item <|--Integrated Circuit
    Structure<|-- Construction 
    General <|-- Power 
    General <|-- Item
    General <|-- Structure
    Growth Stages ..> PS
    General : Paintable
    General : Prefab Hash
    General : Prefab Name
    Versions ..> Construction 
    class Durability {
        Flashpoint Temperature
        Autoignition Temperature
    }
    class Battery{
        Charge
    }
    class Internal {
        Volume
        Max Pressure
        Convection
        Radiation
    }
    class Construction {
        Placement Cost
        Deconstruction Tool
        Upgrade Tool
        Upgrade Cost
    }
    class Power {
        Power Use
        Heat Generation
    }
    class `Ore / Ice`{
        C 
        X 
        CO₂
    }
    class Integrated Circuit{
        Language
        Max Lines
    }
    class Rocket Engine{
        Thrust
        Specific Impulse
    }
    class Item{
        Stack Size
        Class
        SortingClass
    }
    PS --|> Item
    class PS["Plant / Seed"]{
        Growth Time
        Can Be Planted
        Perennial
    }
    Food --|> Item
    class Food{
        Nutrition
    }
    class `Placement / Dimensions`{
Snapping
Rotation
Required Support
Length
Height
Width
    }

```

## Example Info Card

> ingame description

* Connects to [Logic Transmitter]().
* Writing 1 to `Error` causes an audible error noise. 
* The light strip on the front of the suit turns yellow when `Error` is 1.
* The waste tank can only be filled up to ~4053 kPa, Regardless of the canisters max pressure.
* []()<details><summary>Power usage depends on the suit systems.</summary>
  * Filtration uses 10W when on.<br>
  * Air release doesn't use any power.  <br>
  * The [helmet](../wiki/Helmets) light uses 50W when on.
  * The [Integrated Circuit](../wiki/Programmable-Chips) uses 2.5W.
  * AC power use is dynamic with a minimum power consumption of 0W and a maximum of ~24W (Possibly more).  <br>
    * It uses about 1W - 2W when outside on venus.

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHigh.png)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressHighCrit.png)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/Toxins.png)|
|:---:|:---:|:---:|
|**Ignition Source!**|**Fails Explosively!**|**Exhausts Toxins!**|

| Carbon  ||
|-|-|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Reagent.png)||
|____________ **Reagent** ____________| ____________| ____________
| Type Hash| 1582746610
| Type Name| Carbon
| Unit | g

| Ingame name|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plant/ItemPotato.png)|| 
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ❌ 
| Prefab Hash | 1929046963
| Prefab Name | ItemPotato
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 20 
| [Class](../wiki/Item-Classes#item-classes)           | [Plant](#plants) | 11 <!--✅Confirmed 7.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | [Resources]()    | 3  <!--✅Confirmed 7.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃  
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃
| [Max Pressure]()                                 | 300kPa
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Autolathe)](#kit-autolathe) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Iron Sheets](../wiki/Materials#iron-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)
| Upgrade Cost | [Cable Coil](../wiki/Cables#cable-coil) | 4
|.............................................................| .........................| .........................
| Deconstruction Tool| [Wire Cutters](../wiki/Tools#Wire-Cutters)
| Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost | [Plastic Sheets](../wiki/Materials#plastic-sheets) | 2
|.............................................................| .........................| .........................
| Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)
| Upgrade Tool | [Screwdriver](../wiki/Tools#Screw-Drivers)
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool | [Screwdriver](../wiki/Tools#Screw-Drivers)
| Upgrade Cost | [Autolathe Printer Mod]() | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Internal** ____________| ______________| ______________
| Volume       | 10 l |
| Max Pressure | 60,795 kPa |
| Convection   | 0.005
|______________ **Food** ______________| ____________| ____________
| Nutrition                                   | 40
| [Quality](../wiki/Food-Quality#food-quality)| [Ok](../wiki/Food-Quality#ok)
| Mood Bonus                                  | None
|_____________ **Decay** _____________| ____________| ____________
| Decay Rate | 0.00018
|__________ **Plant / Seed** __________| ____________| ____________
| Growth Time                           | 40min 1s  |
| Can Be Planted                        | ✔
| Perennial                             | ❌
|____________ **Reagents** ____________ |____________| ____________
| [Potato](../wiki/Reagents#potato) | 1 |
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                          | NA
| Sell Price                         | €3.00
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 5W                | 5W
| Heat Generation                   | 1W                | ~50W
|____________ **Battery** ____________ | ______________| ______________
| Charge| 3,600,000J

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time | 
| Energy|1500 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)| 1g | 1g |
| [Gold `Au`](../wiki/Reagents#gold-au-)| 1g | 1g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-)| 2g | 2g |

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 2
|Rotation| Horizontal Only|| Height  | 2
|Required Support| Frame || Width | 3
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 5 0.0 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 5 vertex 7.5 0.0 5 vertex 7.5 5 5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 5 vertex 7.5 5 5 vertex 0.0 5 5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 5 vertex 0.0 5 5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Right Side
    outer loop vertex 7.5 0.0 5 vertex 7.5 5 0.0 vertex 7.5 5 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Front
    outer loop vertex 0.0 0.0 5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 5 0.0 vertex 0.0 5 5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Back
    outer loop vertex 0.0 5 5 vertex 7.5 5 5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 7.5 -2.5 1.25 vertex 6.25 0 1.25 vertex 5 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex  1.25 -1.5 1.25 vertex 2.5 0 1.25 vertex 0 0 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute Out Indicator
    outer loop vertex 9 1.25 3.75 vertex 7.5 2.5 3.75 vertex 7.5 0 3.75 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute In Indicator
    outer loop vertex 0 3.75 3.75 vertex -1.5 5 3.75 vertex -1.5 2.5 3.75 endloop
  endfacet
endsolid
```
</details>

| Versions | [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)
| Creation | 1 |  1
| Energy Cost | 1| 5
| Material Cost|1|1
| Build Time|1|0.66

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | -1136173965| -1136173965| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |
| [NameHash](../wiki/Logic-Types#NameHash)                  | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#mode)|Name| Description |
| ---- | -------- |-------------|
| 0    | Operate| Interacting will cause `Open` to invert its state.
| 1    | Logic  | Interacting will write the inverted value of `Open` to `Setting`. <br> `Setting` will update to equal `Open` when state changes.

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0    | NoneSlot    | None||| 1    | NoneSlot    | None
| 2    | Access Card | [Access Card]()|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20AccessCard%2070x70.png)|| 3    | Access Card | [Access Card]()|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20AccessCard%2070x70.png)
| 4    | Credit Card | [Credit Card](../wiki/Tools#credit-card)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20CreditCard%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- | ------------|
| [Occupied](../wiki/Logic-Types#Occupied)                           | bool   | 0          | 1          | ✔    | ❌   | 0-7
| [OccupantHash](../wiki/Logic-Types#OccupantHash)                   | int    |            |            | ✔    | ❌   | 0-7
| [Quantity](../wiki/Logic-Types#Quantity-1)                         |        | 0          |            | ✔    | ❌   | 0-7
| [Damage](../wiki/Logic-Types#Damage)                               | float  | 0          | 1          | ✔    | ❌   | 0-7
| [Pressure](../wiki/Logic-Types#Pressure-1)                         | float  | 0          |            | ✔    | ❌   | 0,1
| [Temperature](../wiki/Logic-Types#Temperature-1)                   | float  | 0          |            | ✔    | ❌   | 0,1
| [Charge](../wiki/Logic-Types#Charge-1)                             | int    | 0          |            | ✔    | ❌   | 2
| [ChargeRatio](../wiki/Logic-Types#ChargeRatio)                     | float  | 0          | 1          | ✔    | ❌   | 2
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0-7
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                     |        | 0          |            | ✔    | ❌   | 0-7
| [FilterType](../wiki/Logic-Types#FilterType)                       | int    |            |            | ✔    | ❌   | 4-7
| [SortingClass](../wiki/Logic-Types#SortingClass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int|0|7| ✔    | ❌   | 0
| [ReferenceId](../wiki/Logic-Types#ReferenceId)                             | int    |            |            | ✔    | ❌   | 0

| Connections             | Port   | Type                               | Description                      |
|-------------------------|--------|------------------------------------|----------------------------------|
| Chute Input             | 0      | 📦 [Chute](../wiki/Chutes#chutes)
| Chute Output            | 1      | 📦 [Chute](../wiki/Chutes#chutes)
| Data                    | 2      | ⚡ [Cable](../wiki/Cables#cables)
| Power                   | 3      | ⚡ [Cable](../wiki/Cables#cables)

|Pins|   |
|---|---|
| db|Suit|
| d0|Head|
| d1|Back|
| d2|Belt|
| d3|   |
| d4|   |
| d5|   |

| Ore Boulder (Volatiles)||
|---|---|
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Minerals/Volatiles.png)
| Mining Time:| 2
| Yield: | 5 - 10

|Growth Stages|[Growth](../wiki/Logic-Types#Growth)|[Mature](../wiki/Logic-Types#Mature)|[Seeding](../wiki/Logic-Types#Seeding)|Yield|
|-|-----|------|-------|-----|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Potato0.png)|0| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Potato1.png)|1| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Potato2.png)|2| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Potato3.png)|3| 0 | -1
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Potato4.png)|4| 1 | -1 | 2x [Potato](#Potato)
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Plants/Potato5.png)|5| 1 | 1 |1x [Potato Seeds](#Potato-seeds)

-----------------------------------------------------------------------------------------------------------------------------------------------

# Page Relations
```mermaid
---
title: Page Relations
---
flowchart LR

Home((Home))
CircuitBoards
Computers & Consoles
Materials 
RocketParts & Entities & Autominers
Signs & Sleepers
Trading & SatelliteDishes
Tables & Portables & Lockers
Misc & Lights
Automation

subgraph Topic: Structures
  Frames & Doors & Walls
end
subgraph Topic: Logistics
  Chutes & BulkStorage & LogisticsDevices
end
subgraph Topic: Worlds & The Universe
  Factions & Universe & Mars & Earth & Venus & Vulcan & Saturn & Jupiter
end 
subgraph Topic: Logic
  LogicDevices & LogicTypes & StationeersMIPS & Sensors & ProgrammableChips & ItemClasses & Switches
end
subgraph Topic: Power
  APC & Batteries & Power & Generators & WirelessPower & StationBatteries & Transformers & Power & Cables
end
subgraph Topic: Manufacturing
  Furnaces & Centrifuges & Fabricators & Appliances
end
subgraph Topic: Atmospherics
  Pumps & KitAtmospherics & GasCanisters & GasVents & GasUtility & Pipes & WallCCs & HeatExchangers & Radiators & Valves & Regulators & Tanks 
  LiquidDrains
end
subgraph Topic: Physics & Chemistry
  Reagents & Chemistry & ExplosionRadius & Autoignition & Gasses & Ingots & Ores & Physics & Sound
end
subgraph Topic: Hydroponics & Plants
  Composters & Plants & Hydroponics & Foods 
end
subgraph Topic: Personal
  Cartridges & Tools & Suits & Glasses & Helmets & AdvancedTablet & LiquidBottles & Belts & Backpacks & Uniforms & AccessCards & SprayPaints
end
subgraph Topic: Standards & Guides & Things
  TechnicalStandards & Progression & Regulations & ColonyManagement & QuickHelp & Navigation & SolarTracking & StationeersMIPSChallenges
end
subgraph Topic: Wiki Meta
  WikiInfoCard & Device.Blank
end

Materials --> Ingots
Generators === Portables === KitAtmospherics
SprayPaints --> Tools
AccessCards --> Tools === Belts
AccessCards --> Uniforms
BulkStorage === Lockers === Tables === Appliances 
BulkStorage --> Chutes === LogisticsDevices
SatelliteDishes === Trading
HeatExchangers === Radiators
StationeersMIPS === StationeersMIPSChallenges --> ProgrammableChips 
StationeersMIPSChallenges --> LogicTypes 
StationeersMIPSChallenges --> ItemClasses
Belts === Backpacks
Frames === Doors === Walls === Frames
Pumps --> GasVents --> Pipes === KitAtmospherics === WallCCs 
Regulators --> Pipes === Tanks 
Furnaces === Fabricators --> Appliances === Foods
WirelessPower === Cables === Generators === StationBatteries === Batteries
APC === StationBatteries === Transformers === APC
ProgrammableChips --> LogicTypes
ProgrammableChips --> ItemClasses
Switches --> LogicDevices 
ProgrammableChips === StationeersMIPS --> LogicDevices === ProgrammableChips 
StationeersMIPS --> LogicTypes --> ItemClasses
StationeersMIPS --> ItemClasses
Sensors --> LogicTypes --> LogicDevices === Sensors 
GasCanisters --> GasUtility
Portables === Hydroponics === Foods --> Composters
Hydroponics === Plants --> Trading
Hydroponics --> Composters
LiquidBottles === Foods === Plants --> Composters
Sleepers --> Entities
Helmets === Suits === Uniforms
Helmets === Glasses 
Venus --> Factions
Venus --> Universe
Jupiter --> Universe
Jupiter --> Factions
Vulcan --> Universe
Vulcan --> Factions === Mars --> Universe
Saturn --> Factions === Earth --> Universe
Saturn --> Universe === Factions 
Signs --> TechnicalStandards
CircuitBoards === Consoles === Computers
Cartridges --> Tools
Valves --> Pipes === GasUtility --> Tanks
AdvancedTablet --> Tools
Furnaces --> Pipes === Pumps --> Regulators
Pumps --> Valves
GasVents === LiquidDrains --> Pipes
Centrifuges --> Reagents === Chemistry === Physics === Autoignition === Chemistry 
Reagents === Ores === Ingots === Reagents === Gasses --> Chemistry 
Gasses === Physics 
```
-----------------------------------------------------------------------------------------------------------------------------------------------
```mermaid
---
title: Page Relations (Mentions)
---
flowchart LR

LogisticsDevices -.-> Factions
LogisticsDevices -.-> Ingots
LogisticsDevices -.-> Belts
LogisticsDevices -.-> Computers
Lights -.-> Batteries -.-> Lockers
AccessCards -.- Uniforms
AccessCards -.- Cartridges 
Cables -.-> Factions -.- Appliances -.-> Tools -.- Factions -.- Cartridges -.-> Gasses
Cables -.-> Tools
GasUtility -.- GasCanisters -.-> Factions
Trading -.- Computers -.- ProgrammableChips 
Trading -.-> Entities
Trading -.-> SatelliteDishes
Computers -.-> Factions
Computers -.-> SatelliteDishes
Computers -.-> BulkStorage
Centrifuges -.-> Furnaces -.- Factions -.-> RocketParts 
Centrifuges -.-> Autominers
Chutes -.-> BulkStorage
Autominers -.-> Tools -.- SprayPaints -.-> Gasses
Belts -.-> Furnaces -.-> Fabricators
Glasses -.-> Factions 
Furnaces -.-> Gasses
Furnaces -.-> Reagents
Furnaces -.-> KitAtmospherics 
Furnaces -.-> Universe
Sleepers -.-> Suits -.- Helmets 
Helmets -.-> ProgrammableChips 
Helmets -.-> Batteries -.- Factions -.-> Saturn
Helmets -.-> Tools
Helmets -.-> Appliances -.- Foods -.-> Factions -.-> Trading -.-> Pipes
Appliances -.-> SprayPaints
Foods -.-> Fabricators 
Foods -.-> Plants -.-> Appliances -.- Tables
Appliances -.-> Gasses
Sleepers -.-> Helmets -.-> Factions -.- Chutes -.-> Fabricators
Helmets -.-> Venus
Helmets -.-> Vulcan
Belts -.-> Factions -.- Autominers -.-> Ores -.-> SprayPaints -.-> Factions 
Appliances -.-> Fabricators
BulkStorage -.- Factions -.-> Mars
Transformers -.- Factions -.- Generators -.-> Tools
StationBatteries -.- Factions -.-> Entities -.-> Plants -.-> Gasses
Batteries -.-> Reagents
WirelessPower -.- Batteries -.-> Earth
WirelessPower -.-> Factions -.-> Earth
TechnicalStandards -.-> Signs 
QuickHelp -.-> Sleepers
QuickHelp -.-> Fabricators 
QuickHelp -.-> Cartridges -.-> Tools -.-> ProgrammableChips 
QuickHelp -.-> Suits -.-> ProgrammableChips 
QuickHelp -.-> Tables
Batteries -.- APC -.-> Tools
APC -.-> Generators
APC -.- StationBatteries -.-> Transformers
APC -.-> Transformers -.-> Cables
Trading -.-> Reagents
Trading -.-> Materials -.-> Walls
Materials -.-> Doors
Materials -.- Frames -.-> Tools
Materials -.-> Reagents
Materials -.-> Generators -.-> Factions
Materials -.-> Fabricators
Trading -.-> Suits -.-> Factions
Trading -.-> Plants -.-> Factions -.- Hydroponics -.-> LiquidBottles
Hydroponics -.-> Tools
Hydroponics -.-> Plants
Hydroponics -.-> Gasses
Trading -.-> GasCanisters -.-> Gasses
Trading -.-> Venus
BulkStorage -.-> Trading -.-> Vulcan
Doors -.-> Tools -.-> Suits
Belts -.-> Tools
Belts -.-> Ores
```
-----------------------------------------------------------------------------------------------------------------------------------------------
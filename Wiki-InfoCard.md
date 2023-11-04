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

subgraph Topic: Structures
  Frames & Doors & Walls
end
subgraph Topic: Logistics
  Chutes & BulkStorage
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
  Pumps & KitAtmospherics & GasCanisters & GasVents & GasUtility & Pipes & KitWallCooler & HeatExchangers & Radiators & Valves & Regulators
end
subgraph Topic: Physics & Chemistry
  Reagents & Chemistry & ExplosionRadius & Autoignition & Gasses & Ingots & Ores & Physics & Sound
end
subgraph Topic: Hydroponics & Plants
  Composters & Plants & Hydroponics & Foods 
end
subgraph Topic: Personal
  Cartridges & Tools & Suits & Glasses & Helmets & AdvancedTablet & LiquidBottles & Belts & Backpacks & Uniforms
end
subgraph Topic: Standards & Guides & Things
  TechnicalStandards & Progression & Regulations & ColonyManagement & QuickHelp & Navigation & SolarTracking & StationeersMIPSChallenges
end
subgraph Topic: Wiki Meta
  WikiInfoCard & Device.Blank
end

Lockers === BulkStorage --> Chutes
SatelliteDishes === Trading
HeatExchangers === Radiators
StationeersMIPS === StationeersMIPSChallenges --> ProgrammableChips 
StationeersMIPSChallenges --> LogicTypes 
StationeersMIPSChallenges --> ItemClasses
Belts === Backpacks
Frames === Doors === Walls === Frames
GasVents --> Pipes === KitAtmospherics === KitWallCooler
Regulators --> Pipes 
Fabricators --> Appliances === Foods
Tables === Appliances 
Generators === StationBatteries === Batteries
Cables === WirelessPower 
APC === StationBatteries === Transformers === APC
ProgrammableChips --> LogicTypes
ProgrammableChips --> ItemClasses
Switches --> LogicDevices 
ProgrammableChips === StationeersMIPS --> LogicDevices === ProgrammableChips 
StationeersMIPS --> LogicTypes --> ItemClasses
StationeersMIPS --> ItemClasses
Sensors --> LogicTypes --> LogicDevices === Sensors 
GasCanisters --> GasUtility
Hydroponics === Foods --> Composters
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
CircuitBoards === Consoles
Cartridges --> Tools
Valves --> Pipes --> GasUtility
AdvancedTablet --> Tools
Furnaces --> Pipes === Pumps
Centrifuges --> Reagents === Chemistry === Physics === Autoignition --> Chemistry 
Reagents === Ores === Ingots === Reagents === Gasses
```
-----------------------------------------------------------------------------------------------------------------------------------------------
```mermaid
---
title: Page Relations (Mentions)
---
flowchart LR

Cables -.-> Factions
Cables -.-> Tools
GasUtility -.- GasCanisters -.-> Factions
Trading -.-> Computers -.-> ProgrammableChips 
Foods -.-> Fabricators 
Foods -.-> Factions
Centrifuges -.-> Furnaces -.- Factions -.-> RocketParts 
Centrifuges -.-> Autominers
Chutes -.-> BulkStorage
Autominers -.-> Tools
Belts -.-> Furnaces -.-> Fabricators
Furnaces -.-> Gasses
Furnaces -.-> Reagents
Furnaces -.-> KitAtmospherics 
Furnaces -.-> Universe
Sleepers -.-> Suits
Helmets -.-> Suits
Helmets -.-> Batteries
Helmets -.-> Tools
Helmets -.-> Appliances
Sleepers -.-> Helmets -.-> Factions
Helmets -.-> Venus
Helmets -.-> Vulcan
Belts -.-> Factions -.- Autominers -.-> Ores
Factions -.- Chutes -.-> Fabricators
Factions -.- Appliances -.-> Tools -.- Factions -.- Cartridges -.-> Gasses
Factions -.- Hydroponics -.-> LiquidBottles
Factions -.-> Trading -.-> Pipes
Factions -.-> Earth
BulkStorage -.- Factions -.-> Mars
Batteries -.- Factions -.-> Saturn
Transformers -.- Factions -.- Generators -.-> Tools
StationBatteries -.- Factions -.-> Entities
Batteries -.-> Reagents
WirelessPower -.- Batteries -.-> Earth
WirelessPower -.-> Factions
TechnicalStandards -.-> Signs 
QuickHelp -.-> Sleepers
QuickHelp -.-> Fabricators 
QuickHelp -.-> Cartridges -.-> Tools -.-> ProgrammableChips 
QuickHelp -.-> Suits -.-> ProgrammableChips 
QuickHelp -.-> Tables
Batteries -.- APC -.-> Tools
APC -.-> Generators
APC -.- StationBatteries -.-> Transformers
APC -.-> Transformers
Trading -.-> Reagents
Trading -.-> Materials -.-> Walls
Materials -.-> Doors
Materials -.- Frames -.-> Tools
Materials -.-> Reagents
Materials -.-> Generators -.-> Factions
Materials -.-> Fabricators
Trading -.-> Suits
Trading -.-> Plants -.-> Factions
Plants -.-> Appliances -.- Tables
Plants -.-> Gasses
Trading -.-> GasCanisters -.-> Gasses
Trading -.-> Venus
BulkStorage -.-> Trading -.-> Vulcan
Doors -.-> Tools -.-> Suits
Belts -.-> Tools
Belts -.-> Ores
```
-----------------------------------------------------------------------------------------------------------------------------------------------
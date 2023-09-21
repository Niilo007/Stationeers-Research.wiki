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
title: PageRelations
---
flowchart LR
Home((Home))
KitWallCooler & LiquidBottles & Materials 
Appliances
Navigation
Cartridges & Chutes & CircuitBoards & ColonyManagement
Computers & Consoles
Progression & Device.Blank & Doors
Furnaces & Centrifuges
Tools & Suits & Glasses & Helmets & AdvancedTablet
QuickHelp
RocketParts & Regulations & Entities
Fabricators
Signs & Sleepers & SolarTracking
Sound & Trading
TechnicalStandards
WikiInfoCard

subgraph Topic: Physics & Chemistry
  Reagents & Chemistry & ExplosionRadius & Autoignition
end

subgraph Topic: Worlds & The Universe
  Factions & Universe & Mars & Earth & Venus & Vulcan & Saturn & Jupiter
end 

subgraph Topic: Atmospherics
  Pumps & KitAtmospherics & GasCanisters & GasVents & Gasses & GasUtility & Pipes
end

subgraph Topic: Logic
  LogicDevices & LogicTypes & StationeersMIPS & Sensors & ProgrammableChips & ItemClasses 
end

subgraph Topic: Power
  APC & Batteries & Power & Generators & WirelessPower & StationBatteries & Transformers & Power
end

subgraph Topic: Hydroponics & Plants
  Composters & Plants & Hydroponics & Foods 
end

GasVents --> Pipes
KitAtmospherics === Pipes
KitWallCooler === KitAtmospherics
Fabricators --> Appliances
Generators === StationBatteries
StationBatteries === Batteries
ProgrammableChips === LogicDevices
ProgrammableChips --> LogicTypes
ProgrammableChips === StationeersMIPS
ProgrammableChips --> ItemClasses
LogicTypes --> ItemClasses
LogicTypes --> LogicDevices
StationeersMIPS --> LogicDevices
StationeersMIPS --> LogicTypes 
StationeersMIPS --> ItemClasses
Sensors --> LogicTypes 
Sensors === LogicDevices 
Universe === Factions 
GasCanisters --> GasUtility
Hydroponics === Foods
Hydroponics === Plants
Hydroponics --> Composters
Chemistry === Reagents
Plants --> Composters
Foods --> Composters
Foods === Plants
Plants --> Trading
Sleepers --> Entities
Helmets === Suits
Helmets === Glasses 
Venus --> Factions
Venus --> Universe
Factions === Earth 
Earth --> Universe
Jupiter --> Universe
Jupiter --> Factions
Vulcan --> Universe
Vulcan --> Factions 
Saturn--> Factions
Saturn--> Universe
Factions === Mars
Mars --> Universe
Factions --> Universe
Reagents === Gasses
Signs --> TechnicalStandards
CircuitBoards === Consoles
Cartridges --> Tools
Pipes --> GasUtility
AdvancedTablet --> Tools
Furnaces --> Pipes
Pipes === Pumps
Centrifuges --> Reagents

Centrifuges -.-> Furnaces
Sleepers -.-> Suits
Sleepers -.-> Helmets
Factions -.-> RocketParts 
Factions -.-> Chutes
Factions -.-> Appliances
Factions -.-> Cartridges
Factions -.-> Tools
Factions -.-> Hydroponics 
Factions -.-> Trading
Factions -.-> Earth
Factions -.-> Mars
Factions -.-> Saturn
Factions -.- Batteries
Batteries -.-> Reagents
Batteries -.-> Earth
Factions -.-> Generators
Factions -.-> StationBatteries
Factions -.-> Entities
TechnicalStandards -.-> Signs 
QuickHelp -.-> Sleepers
QuickHelp -.-> Fabricators 
QuickHelp -.-> Cartridges 
QuickHelp -.-> Suits
Hydroponics -.-> LiquidBottles
Batteries -.- APC
APC -.-> Tools
APC -.-> Generators
APC -.-> StationBatteries
APC -.-> Transformers
Generators -.-> Tools
Suits -.-> ProgrammableChips 
WirelessPower -.- Batteries
Trading -.-> Reagents
Trading -.-> Materials
Trading -.-> Pipes
Trading -.-> Suits
Trading -.-> Plants
Trading -.-> GasCanisters 
Trading -.-> Venus
Trading -.-> Vulcan
```

-----------------------------------------------------------------------------------------------------------------------------------------------
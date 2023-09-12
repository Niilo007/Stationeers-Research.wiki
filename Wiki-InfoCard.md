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
APC & Moon & Materials
Mars & KitWallCooler & LiquidBottles
LogicDevices & LogicTypes
Appliances & Autoignition & Plants
Navigation & Pipes & Batteries & Power
Cartridges & Chutes & CircuitBoards & ColonyManagement
ProgrammableChips & Composters & Computers & Consoles
Progression & Device.Blank & AdvancedTablet & Doors
Earth & Generators & Furnaces & Factions
Foods & GasVents & Gasses & GasUtility
GasCanisters & Reagents & Pumps & KitAtmospherics
Helmets & Hydroponics & ItemClasses & QuickHelp
RocketParts & Regulations & Entities & ExplosionRadius
Fabricators & Sensors & WirelessPower
Signs & Sleepers & SolarTracking & Venus
Sound & StationBatteries & StationeersMIPS & Trading
Tools & TechnicalStandards
Universe & Suits & WikiInfoCard

KitAtmospherics --> Pipes --> KitAtmospherics 
KitWallCooler --> KitAtmospherics --> KitWallCooler 
Fabricators --> Appliances
Generators --> StationBatteries --> Generators 
StationBatteries --> Batteries --> StationBatteries
ProgrammableChips --> LogicDevices --> ProgrammableChips 
ProgrammableChips --> LogicTypes --> LogicDevices
ProgrammableChips --> StationeersMIPS --> ProgrammableChips 
ProgrammableChips --> ItemClasses
LogicTypes --> ItemClasses
StationeersMIPS --> LogicDevices
StationeersMIPS --> LogicTypes 
StationeersMIPS --> ItemClasses
Sensors --> LogicTypes 
Sensors --> LogicDevices --> Sensors 
Universe --> Factions --> Universe 
GasCanisters --> GasUtility
Hydroponics --> Foods --> Hydroponics 
Hydroponics --> Plants --> Hydroponics 
Foods --> Plants --> Foods 
Plants --> Trading
Sleepers --> Entities
Helmets --> Suits --> Helmets 
Venus --> Factions
Venus --> Universe
Factions --> Earth --> Factions 
Earth --> Universe
Earth --> Moon --> Earth 
Moon --> Factions 
Moon --> Universe
Factions --> Mars --> Factions 
Mars --> Universe
Factions --> Universe
Reagents --> Gasses --> Reagents 
Signs --> TechnicalStandards
CircuitBoards --> Consoles --> CircuitBoards 
Cartridges --> Tools
Pipes --> GasUtility
AdvancedTablet --> Tools
Furnaces --> Pipes
Pipes --> Pumps --> Pipes

TechnicalStandards -.-> Signs 
QuickHelp -.-> Sleepers
QuickHelp -.-> Fabricators 
QuickHelp -.-> Cartridges 
QuickHelp -.-> Suits
Hydroponics -.-> LiquidBottles
Batteries -.-> APC
Suits -.-> ProgrammableChips 
WirelessPower -.-> Batteries -.-> WirelessPower 
Trading -.-> Reagents
Trading -.-> Materials
Trading -.-> Pipes
Trading -.-> Suits
Trading -.-> Plants
Trading -.-> GasCanisters 
Trading -.-> Venus
```

-----------------------------------------------------------------------------------------------------------------------------------------------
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
    Connections ..> Structure
    Pins ..> Device Logic Variables
    Device Logic Variables ..> General 
    Mode ..> General
    `Placement\nDimensions  ` ..> Structure
    Item <|-- `Ore / Ice`
    Item <|--Integrated Circuit
    Structure<|-- Construction 
    General <|-- Power 
    General <|-- Item
    General <|-- Structure
    General : Paintable
    General : Prefab Hash
    General : Prefab Name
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
        Deconstruction Tool
        Upgrade Tool
        Placement Cost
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

`Placement\nDimensions  `: Snapping
`Placement\nDimensions  `: Snapping
`Placement\nDimensions  `: Snapping
`Placement\nDimensions  `: Snapping
        Rotation
        Required Support
        Length
        Height
        Width

```
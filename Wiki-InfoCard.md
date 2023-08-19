```mermaid
---
title: InfoCard
---
classDiagram
    General <|-- Durability 
    General <|-- Battery
    General <|-- Internal 
    Item <|-- `Ore / Ice`
    Structure<|-- Construction 
    General <|-- Power 
    General <|-- Item
    General <|-- Structure
    Item: Stack Size
    General : Paintable
    Item: Class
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
        Placement Cost
        Deconstruction Tool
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
```
````mermaid
---
title: Solar Tracking
---
classDiagram
    class Solar Panels{
      I Horizontal
      I Vertical
    }
    Solar Panels<|-- Batch Writer H :Horizontal
    class Batch Writer H{
      Q Horizontal
      I Setting
    }
    Batch Writer H<|-- Logic Reader H :Setting
    class Logic Reader H{
      Q Setting
      I Horizontal
    }
   Logic Reader H<|-- Daylight Sensor :Horizontal
    class Daylight Sensor{
      Q Horizontal
      Q Vertical
    }
    Solar Panels<|-- Batch Writer V :Vertical
    class Batch Writer V{
      Q Vertical
      I Setting
    }
    Logic Reader V<|-- Daylight Sensor :Vertical
    Batch Writer V<|-- Logic Reader V :Setting
    class Logic Reader V{
      Q Setting
      I Vertical
    }
````mermaid
* [Home](../wiki)
* [Logic Devices](../wiki/Logic-Devices)
* [Programmable Chips](../wiki/Programmable-Chips)
* [Generators](../wiki/Generators)
* [Sensors](../wiki/Sensors)
  * [Daylight Sensor](../wiki/Sensors#structure-daylight-sensor)
* Solar Tracking

------------------------------------------------------------------------------------------------------------------------------------------------

|Sun Path|**Sensor**|
|:---:|:---:|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/NAVOrbs/MarsSunPath.png)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/NAVOrbs/SolarSensorFacingUpDataSouth.png)
|**Solar Panel**|**Solar Panel Dual**
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/NAVOrbs/SolarDataWest.png)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/NAVOrbs/DualSolarDataEast.png)

------------------------------------------------------------------------------------------------------------------------------------------------

```mermaid
---
title: Solar Tracking
---
classDiagram
    class Solar Panels{
      I Horizontal
      I Vertical
    }
    Solar Panels<|-- Batch Writer H :Q Horizontal --> I Horizontal
    class Batch Writer H{
      Q Horizontal
      I Setting
    }
    Batch Writer H<|-- Logic Reader H :Q Setting --> I Setting
    class Logic Reader H{
      Q Setting
      I Horizontal
    }
   Logic Reader H<|-- Daylight Sensor :Q Horizontal --> I Horizontal 
    class Daylight Sensor{
      Q Horizontal
      Q Vertical
    }
    Solar Panels<|-- Batch Writer V :Q Vertical --> I Vertical
    class Batch Writer V{
      Q Vertical
      I Setting
    }
    Logic Reader V<|-- Daylight Sensor :Q Vertical --> I Vertical
    Logic Math V<|-- Logic Reader V :Q Setting --> I1 Setting
    class Logic Reader V{
      Q Setting
      I Vertical
    }
    Batch Writer V <|-- Logic Math V :Q Setting --> I Setting 
    class Logic Math V{
      Q Setting
      I1 Setting
      I2 Setting
      Add()
    }
    Logic Math V <|-- Logic Memory V:Q Setting --> I2 Setting 
    class Logic Memory V{
      Q Setting 90
    }
```

------------------------------------------------------------------------------------------------------------------------------------------------
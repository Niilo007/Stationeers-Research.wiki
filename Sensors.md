# Kit (Sensors)
| Kit (Sensors) ||
| --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/KitSensors.png)| |
|____________ **General** ____________| _________________
| Stack Size | 5 | ||
| Paintable | ✔ | ||
[Class](https://github.com/Niilo007/Stationeers-Research/wiki/Item-Classes) | None | None | |
|Prefab Hash| -1776897113
|Prefab Name| ItemKitSensor
|____________ **Durability** ____________| _________________
| Flashpoint Temperature | 700℃ |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature | 1200℃ |

| Made In | Electronics Printer| Electronics Printer T2| Hydraulic Pipe Bender | Hydraulic Pipe Bender T2| 
| --- | --- | --- | --- | --- |
||![](https://stationeers-wiki.com/images/5/5a/StructureElectronicsPrinter_BuildState4.png)|![](https://stationeers-wiki.com/images/4/47/StructureElectronicsPrinter_BuildState5.png)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Pipe%20Bender%20T1%20128.png)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Pipe%20Bender%20T2%20128.png)
| Time |  | 
| Energy| 10 |  | 500 |
| Iron | 3g| 3g | 1g| 1g |
| Gold | 1g | 1g| 1g | 1g|
| Copper | 1g | 1g | 1g | 1g |

---

## Structure (Daylight Sensor)
|Daylight Sensor |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Daylight%20Sensor.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| 1076425094
|Prefab Name| StructureDaylightSensor
|____________ **Durability** ____________| ______________| ______________                 |               |         
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Sensors)](#kit-sensors) | 1
|Deconstruction Tool| [Drill]()

| Device Logic Variables | Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |
| Mode                   | bool   | 0          | 1          | ✔    | ✔    | Outward / Inward  
| Activate               | bool   | 0          | 1          | ✔    | ✔    | Grid Sunlight
| Horizontal             | float  | -180       | 180        | ✔    | ❌   |
| Vertical               | float  |            |            | ✔    | ❌   |
| SolarAngle             | float  |            |            | ✔    | ❌   |
| On                     | bool   | 0          | 1          | ✔    | ✔    | ???
| PrefabHash             | int    | 1076425094 | 1076425094 | ✔    | ❌   |
| SolarIrradiance        | float  | 0          |            | ✔    | ❌   |

| Mode |            | 
| ---- | ---------- |
| 0    | Default    | 
| 1    | Horizontal | 
| 2    | Vertical   | 

---

## Structure (Gas Sensor)
|Gas Sensor |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Gas%20Sensor.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ❌ |
|Prefab Hash| -1252983604
|Prefab Name| StructureGasSensor
|____________ **Durability** ____________| ______________| ______________                 |               |         
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Sensors)](#kit-sensors) | 1
|Deconstruction Tool| [Drill]()

| Device Logic Variables | Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Pressure               | float  | 0          |            | ✔    | ❌   |
| Temperature            | float  | 0          |            | ✔    | ❌   |
| RatioOxygen            | float  | 0          | 1          | ✔    | ❌   |
| RatioCarbonDioxide     | float  | 0          | 1          | ✔    | ❌   |
| RatioNitrogen          | float  | 0          | 1          | ✔    | ❌   |
| RatioPollutant         | float  | 0          | 1          | ✔    | ❌   |
| RatioVolatiles         | float  | 0          | 1          | ✔    | ❌   |
| RatioWater             | float  | 0          | 1          | ✔    | ❌   |
| RatioNitrousOxide      | float  | 0          | 1          | ✔    | ❌   |
| PrefabHash             | int    | -1252983604| -1252983604| ✔    | ❌   |
| Combustion             | bool   | 0          | 1          | ✔    | ❌   |

---

# Kit (Atmospherics)
| Kit (Atmospherics) ||
| --- | --- |
| ![](https://stationeers-wiki.com/images/5/57/ItemKitAtmospherics.png)| |
|____________ **General** ____________| _________________
| Stack Size | 1 | ||
| Paintable | ❌ | ||
[Class](https://github.com/Niilo007/Stationeers-Research/wiki/Item-Classes) | None | None | |
|Prefab Hash| 1222286371
|Prefab Name| ItemKitAtmospherics
|____________ **Durability** ____________| _________________
| Shatter Temperature |  | ||
| Flashpoint Temperature | 100℃ |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature | 300℃ |

| Made In | Hydraulic Pipe Bender | Hydraulic Pipe Bender T2| 
| --- | --- | --- |
||![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Pipe%20Bender%20T1%20128.png)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Pipe%20Bender%20T2%20128.png)
| Time  |  |
| Energy|  | 
| Iron | 10g | 10g |
| Gold | 5g | 5g
| Copper | 20g | 20g

---

# Structure (Air Conditioner)
|Air Conditioner | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/AC.png)| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|Prefab Hash| -2087593337
|Prefab Name| StructureAirConditioner
|____________ **Durability** ____________| ____________ | ____________
| Shatter Temperature |  | || 
| Flashpoint Temperature |  |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature |  |
|____________ **Internal** ____________| ____________ |____________
| Volume | 100 l |
| Max Pressure |  |
| Convection | 0.52
| Radiation | 0.52
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use | 10W | 355W
| Heat Generation | 0W | -8000W

![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/AC%20Operational.PNG)
![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/AC%20Temp%20Diff.PNG)
![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/AC%20Pressure.PNG)

| Device Logic Variables | Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Open                   | bool   | 0          | 1          | ✔    | ✔    | State of IC slot cover
| Mode                   | bool   | 0          | 1          | ✔    | ✔    | Idle / Active
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| Lock                   | bool   | 0          | 1          | ✔    | ✔    |
| Setting                | float  | 3.15       | 1272.15    | ✔    | ✔    | Target temperature
| Maximum                | int    | 1272.15    | 1272.15    | ✔    | ❌   |
| Ratio                  | float  | 0          | 1          | ✔    | ❌   |
| On                     | bool   | 0          | 1          | ✔    | ✔    | 
| RequiredPower          | int    | 0          | 10         | ✔    | ❌   |
| PrefabHash             | int    | -2087593337| -2087593337| ✔    | ❌   |
| Pressure___            | float  | 0          |            | ✔    | ❌   |
| Temperature___         | float  | 0          |            | ✔    | ❌   |
| RatioOxygen___         | float  | 0          | 1          | ✔    | ❌   |
| RatioCarbonDioxide___  | float  | 0          | 1          | ✔    | ❌   |
| RatioNitrogen___       | float  | 0          | 1          | ✔    | ❌   |
| RatioPollutant___      | float  | 0          | 1          | ✔    | ❌   |
| RatioVolatiles___      | float  | 0          | 1          | ✔    | ❌   |
| RatioWater___          | float  | 0          | 1          | ✔    | ❌   |
| RatioNitrousOxide___   | float  | 0          | 1          | ✔    | ❌   |
| TotalMoles___          | float  | 0          |            | ✔    | ❌   |
| Combustion___          | bool   | 0          | 1          | ✔    | ❌   |
| OperationalTemperatureEfficiency| float| 0   | 1          | ✔    | ❌   | <!--Add details-->
| TemperatureDifferentialEfficiency| float | 0 | 1          | ✔    | ❌   | <!--Add details-->
| PressureEfficiency     | float  | 0          | 1          | ✔    | ❌   | <!--Add details-->

|Mode  |       | 
|------|-------|
|0     | Idle  | 
|1     | Active| 

|Slot|Name | [Class](https://github.com/Niilo007/Stationeers-Research/wiki/Item-Classes)| Icon |
| --- | --- | --- | --- |
| 0 |Programmable Chip|[Programmable Chip](https://github.com/Niilo007/Stationeers-Research/wiki/Programmable-Chips)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Type%20Programmable%20Chip%2070x70.png)

---

# Structure (Filtration)
|Filtration | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Filtration.png)| ||
|____________ **General** ____________| _________________ | ____________
| Paintable | ✔ |
|Prefab Hash| -348054045
|Prefab Name| StructureFiltration
|____________ **Durability** ____________| _________________ | ____________
| Shatter Temperature |  | || 
| Flashpoint Temperature |  |
| [Autoignition](https://github.com/Niilo007/Stationeers-Research/wiki/Autoignition) Temperature |  |
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use | 10W | 110W
| Heat Generation | 0W | 0W

Filtration Speed   
Moles / Tick = ((max(Input_Pressure - max(Output_Pressure, Output_2_Pressure), 0) * (20265 - 101.325) / 60795 + 100) * 10 / (Input_Temperature * Ideal_Gas_Constant)
![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/New%20Filtration%20Speed%20-200C.png)
![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/New%20Filtration%20Speed%200C.png)
![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/New%20Filtration%20Speed%20200C.png)

<!--
![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Filtration%20Speed%20Volume.PNG)
![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Filtration%20Speed%20Temperature.PNG)
![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Filtration%20Speed%20Pressure.PNG)
-->

| Device Logic Variables | Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Open                   | bool   | 0          | 1          | ✔    | ✔    | State of IC slot cover
| Mode                   | bool   | 0          | 1          | ✔    | ✔    | Idle / Active
| Error                  | bool   | 0          | 1          | ✔    | ❌   |
| Lock                   | bool   | 0          | 1          | ✔    | ✔    |
| Setting                | int    | 0          | 100        | ✔    | ✔    | 
| Maximum                | int    | 100        | 100        | ✔    | ❌   | 
| Ratio                  | float  | 0          | 1          | ✔    | ❌   |
| On                     | bool   | 0          | 1          | ✔    | ✔    | 
| RequiredPower          | int    | 0          | 10         | ✔    | ❌   |
| PrefabHash             | int    | -348054045 | -348054045 | ✔    | ❌   |
| Pressure___            | float  | 0          |            | ✔    | ❌   |
| Temperature___         | float  | 0          |            | ✔    | ❌   |
| RatioOxygen___         | float  | 0          | 1          | ✔    | ❌   |
| RatioCarbonDioxide___  | float  | 0          | 1          | ✔    | ❌   |
| RatioNitrogen___       | float  | 0          | 1          | ✔    | ❌   |
| RatioPollutant___      | float  | 0          | 1          | ✔    | ❌   |
| RatioVolatiles___      | float  | 0          | 1          | ✔    | ❌   |
| RatioWater___          | float  | 0          | 1          | ✔    | ❌   |
| RatioNitrousOxide___   | float  | 0          | 1          | ✔    | ❌   |
| TotalMoles___          | float  | 0          |            | ✔    | ❌   |
| Combustion___          | bool   | 0          | 1          | ✔    | ❌   |

|Mode|  | 
|---|---|
|0 | Idle| 
|1 | Active| 

|Slot|Name | [Class](https://github.com/Niilo007/Stationeers-Research/wiki/Item-Classes)| Icon |
| --- | --- | --- | --- |
| 0  |Gas Filter|Filter| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Type%20Filter%2070x70.png)
| 1  |Gas Filter|Filter| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Type%20Filter%2070x70.png)
| 2 |Programmable Chip|[Programmable Chip](https://github.com/Niilo007/Stationeers-Research/wiki/Programmable-Chips)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Type%20Programmable%20Chip%2070x70.png)
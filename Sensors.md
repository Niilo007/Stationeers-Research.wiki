* [Home](../wiki)
* [Logic Types](../wiki/Logic-Types)
* [Logic Devices](../wiki/Logic-Devices)
* [Kit (Sensors)](../wiki/Sensors#kit-sensors)
  * [Structure (Daylight Sensor)](../wiki/Sensors#structure-daylight-sensor)
  * [Structure (Motion Sensor)](../wiki/Sensors#structure-motion-sensor)
  * [Structure (Gas Sensor)](../wiki/Sensors#structure-gas-sensor)
  * [Structure (Occupancy Sensor)](../wiki/Sensors#structure-occupancy-sensor)
  * [Structure (Proximity Sensor)](../wiki/Sensors#structure-proximity-sensor)

------------------------------------------------------------------------------------------------------------------------------------

# Kit (Sensors)
| Kit (Sensors) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/KitSensors.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | ||
|Prefab Hash| -1776897113
|Prefab Name| ItemKitSensor
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 | ||
[Class](../wiki/Item-Classes#item-classes) | None |0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 700℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer) |[Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T1.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T2.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T1%20128.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Pipe%20Bender%20T2%20128.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time |  | 
| Energy| 10 |  | 500 |
| Iron | 3g| 3g | 1g| 1g |
| Gold | 1g | 1g| 1g | 1g|
| Copper | 1g | 1g | 1g | 1g |

------------------------------------------------------------------------------------------------------------------------------------

## Structure (Daylight Sensor)
* Can only monitor one grid. Placing it on the border of two grids causes it to select one of them to monitor.

* <details><summary>Placements:</summary>   
 
  * <details><summary>Facing East, Data North:</summary>    

    ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/NAVOrbs/SolarSensorFacingEastDataNorth.png)

  * <details><summary>Facing East, Data South:</summary>    

    ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/NAVOrbs/SolarSensorFacingEastDataSouth.png)

  * <details><summary>Facing Up, Data North:</summary>    

    ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/NAVOrbs/SolarSensorFacingUpDataNorth.png)

  * <details><summary>Facing Up, Data South:</summary>   

    ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/NAVOrbs/SolarSensorFacingUpDataSouth.png)

  * <details><summary>Facing West, Data North:</summary>   

    ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/NAVOrbs/SolarSensorFacingWestDataNorth.png)

  * <details><summary>Facing West, Data South:</summary>   

    ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/NAVOrbs/SolarSensorFacingWestDataSouth.png)
  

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
|.............................................................| .........................| .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |
| Mode                   | bool   | 0          | 1          | ✔    | ✔    | Solar Angle Mode
| Activate               | bool   | 0          | 1          | ✔    | ✔    | Grid Sunlight
| Horizontal             | float  | -180       | 180        | ✔    | ❌   |
| Vertical               | float  |            |            | ✔    | ❌   |
| SolarAngle             | float  |            |            | ✔    | ❌   |
| On                     | bool   | 0          | 1          | ✔    | ✔    | ???
| PrefabHash             | int    | 1076425094 | 1076425094 | ✔    | ❌   |
| SolarIrradiance        | float  | 0          |            | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Mode |            | 
| ---- | ---------- |
| 0    | Default    | 
| 1    | Horizontal | 
| 2    | Vertical   | 

|Connections              |          |
|-------------------------|----------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------

## Structure (Motion Sensor)
* Detects any entity or item in the same grid as the sensor.
* Can only monitor one grid. Placing it on the border of two grids causes it to select one of them to monitor.

|Motion Sensor |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Motion%20Sensor.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -1713470563
|Prefab Name| StructureMotionSensor
|____________ **Durability** ____________| ______________| ______________              
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Sensors)](#kit-sensors) | 1
|.............................................................| .........................| .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |
| Activate               | bool   | 0          | 1          | ✔    | ✔    | Item Detected
| Quantity               | int    | 0          |            | ✔    | ❌   | Amount Of Items
| On                     | bool   | 0          | 1          | ✔    | ✔    | ???
| PrefabHash             | int    | -1713470563| -1713470563| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Connections              |          |
|-------------------------|----------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------

## Structure (Gas Sensor)
* Can only monitor one grid. Placing it on the border of two grids causes it to select one of them to monitor.

|Gas Sensor |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Gas%20Sensor.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ❌ |
|Prefab Hash| -1252983604
|Prefab Name| StructureGasSensor
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Sensors)](#kit-sensors) | 1
|.............................................................| .........................| .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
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
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Connections              |          |
|-------------------------|----------|
| Data                    | 0

------------------------------------------------------------------------------------------------------------------------------------

## Structure (Occupancy Sensor)
* Detects people in the same room as the sensor.
* Only works when placed in a room.
* If configured with the [Cartridge (Access Controller)](../wiki/Cartridges#catridge-access-controller) it only detects people with the correct [Access Card]().

|Occupancy Sensor |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Occupancy%20Sensor.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| 322782515
|Prefab Name| StructureOccupancySensor
|____________ **Durability** ____________| ______________| ______________                   
| Flashpoint Temperature | 100℃|
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Sensors)](#kit-sensors) | 1
|.............................................................| .........................| .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Activate               | bool   | 0          | 1          | ✔    | ❌   | Person Detected
| Quantity               | int    | 0          |            | ✔    | ❌   | Amount Of People
| PrefabHash             | int    | 322782515  | 322782515  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Connections              |          |
|-------------------------|----------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------

## Structure (Proximity Sensor)
* Detects players within the set range of the sensor.
* The detection range can be configured by hand using the integrated dial, Or with logic.
* If configured with the [Cartridge (Access Controller)](../wiki/Cartridges#catridge-access-controller) it only detects people with the correct [Access Card]().

|Proximity Sensor |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Proximity%20Sensor.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| 568800213
|Prefab Name| StructureProximitySensor
|____________ **Durability** ____________| ______________| ______________                
| Flashpoint Temperature | 100℃|
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Sensors)](#kit-sensors) | 1
|.............................................................| .........................| .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Activate               | bool   | 0          | 1          | ✔    | ❌   | Person Detected
| Setting                | int    | 0          | 250        | ✔    | ✔    | Detection Range
| Quantity               | int    | 0          |            | ✔    | ❌   | Amount Of People
| PrefabHash             | int    | 568800213  | 568800213  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

|Connections              |          |
|-------------------------|----------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------

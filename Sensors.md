* [Home](../wiki)
* [Logic Types](../wiki/Logic-Types)
* [Logic Devices](../wiki/Logic-Devices)
* [Sensors](../wiki/Sensors#Sensors)
  * [Kit (Sensors)](../wiki/Sensors#kit-sensors)
    * [Structure (Daylight Sensor)](../wiki/Sensors#structure-daylight-sensor)
    * [Structure (Motion Sensor)](../wiki/Sensors#structure-motion-sensor)
    * [Structure (Gas Sensor)](../wiki/Sensors#structure-gas-sensor)
    * [Structure (Occupancy Sensor)](../wiki/Sensors#structure-occupancy-sensor)
    * [Structure (Proximity Sensor)](../wiki/Sensors#structure-proximity-sensor)
  * [Kit (Trigger Plate)](../wiki/Sensors#kit-Trigger-Plate)
    * [Structure (Trigger Plate (Small))](../wiki/Sensors#structure-Trigger-Plate-Small)
    * [Structure (Trigger Plate (Medium))](../wiki/Sensors#structure-Trigger-Plate-Medium)
    * [Structure (Trigger Plate (Large))](../wiki/Sensors#structure-Trigger-Plate-large)
* [Analyzers](../wiki/Sensors#Analyzers)
  * [Kit (Pipe Analyzer)](../wiki/Sensors#kit-pipe-analyzer)
    * [Structure (Pipe Analyzer)](../wiki/Sensors#structure-pipe-analyzer)
  * [Kit (Liquid Pipe Analyzer)](../wiki/Sensors#kit-Liquid-pipe-analyzer)
    * [Structure (Liquid Pipe Analyzer)](../wiki/Sensors#structure-Liquid-pipe-analyzer)
  * [Kit (Cable Analyzer)](../wiki/Sensors#kit-cable-analyzer)
    * [Structure (Cable Analyzer)](../wiki/Sensors#structure-cable-analyzer)

------------------------------------------------------------------------------------------------------------------------------------

# Sensors

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Sensors)

> This kit produces a range of sensors, including [Gas Sensor](#structure-gas-sensor), [Daylight Sensor](#structure-daylight-sensor), [Motion Sensor](#structure-motion-sensor), [Proximity Sensor](#structure-Proximity-Sensor) and [Occupancy Sensor](#structure-Occupancy-Sensor).

| Kit (Sensors) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/ItemKitSensor.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -1776897113
| Prefab Name | ItemKitSensor
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 | ||
| [Class](../wiki/Item-Classes#item-classes) | None |0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 700℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer) |[Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                       |  
| Energy                                     | $\text{\textcolor{green}{10}}$ |                              | $\text{\textcolor{red}{500}}$|
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | $\text{\textcolor{red}{3g}}$   | $\text{\textcolor{red}{3g}}$ | $\text{\textcolor{green}{1g}}$| $\text{\textcolor{green}{1g}}$ 
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 1g                             | 1g                           | 1g              | 1g
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 1g                             | 1g                           | 1g              | 1g 

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Daylight Sensor)

> Daylight sensors provide data on whether the current region of your base is in sunlight, and report the exact solar angle. Note that the orientation of the sensor alters the reported solar angle, while [Logic](../wiki/Logic-Devices) systems can be used to offset it.

* Can only monitor one grid. Placing it on the border of two grids causes it to select one of them to monitor.

* <details><summary>Placements:</summary>   

  * [](.)<details><summary>Facing East, Data North:</summary>    
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/NAVOrbs/SolarSensorFacingEastDataNorth.png)
  * [](.)<details><summary>Facing East, Data South:</summary>    
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/NAVOrbs/SolarSensorFacingEastDataSouth.png)
  * [](.)<details><summary>Facing Up, Data North:</summary>    
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/NAVOrbs/SolarSensorFacingUpDataNorth.png)
  * [](.)<details><summary>Facing Up, Data South:</summary>   
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/NAVOrbs/SolarSensorFacingUpDataSouth.png)
  * [](.)<details><summary>Facing West, Data North:</summary>   
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/NAVOrbs/SolarSensorFacingWestDataNorth.png)
  * [](.)<details><summary>Facing West, Data South:</summary>   
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/NAVOrbs/SolarSensorFacingWestDataSouth.png)


| Daylight Sensor |DS||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureDaylightSensor_BuildState0.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 1076425094
| Prefab Name | StructureDaylightSensor
|____________ **Durability** ____________| ______________| ______________                 |               |         
| Flashpoint Temperature                           | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Sensors)](#kit-sensors) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |
| [Mode](../wiki/Logic-Types#Mode)                                | bool   | 0          | 1          | ✔    | ✔    | Solar Angle Mode
| [Activate](../wiki/Logic-Types#Activate)                         | bool   | 0          | 1          | ✔    | ✔    | Grid Sunlight
| [Horizontal](../wiki/Logic-Types#Horizontal)                     | float  | -180       | 180        | ✔    | ❌   |
| [Vertical](../wiki/Logic-Types#Vertical)                         | float  | 0          | 180        | ✔    | ❌   |
| [SolarAngle](../wiki/Logic-Types#SolarAngle)                     | float  | -180       | 180        | ✔    | ❌   | Mirrors either `Horizontal` or `Vertical` based on `Mode`.
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | ???
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | 1076425094 | 1076425094 | ✔    | ❌   |
| [SolarIrradiance](../wiki/Logic-Types#SolarIrradiance)           | float  | 0          |            | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#Mode) ||Description |
| ---- | ---------- |---------------------------------- |
| 0    | Default    | `SolarAngle` mirrors `Vertical`.
| 1    | Horizontal | `SolarAngle` mirrors `Horizontal`.
| 2    | Vertical   | `SolarAngle` mirrors `Vertical`.

| Connections             | Port     | Description         |
|-------------------------|----------|---------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Motion Sensor)

> Originally developed to monitor dance marathons, the motion sensor can also be connected to [Logic](../wiki/Logic-Devices) systems for security purposes, automatic lighting, doors and various other applications.
>
> The sensor activates whenever a player enters the grid it is placed on.

* Detects any [entity](../wiki/Entities) or item in the same grid as the sensor.
  * Including [chickens](../wiki/Entities#chicken).
* Can only monitor one grid. Placing it on the border of two grids causes it to select one of them to monitor.

| Motion Sensor |MS||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureMotionSensor.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔
| Nameable    | ✔ 
| Prefab Hash | -1713470563
| Prefab Name | StructureMotionSensor
|____________ **Durability** ____________| ______________| ______________              
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Sensors)](#kit-sensors) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |
| [Activate](../wiki/Logic-Types#activate)                  | bool   | 0          | 1          | ✔    | ✔    | Item Detected
| [Quantity](../wiki/Logic-Types#Quantity)                  | int    | 0          |            | ✔    | ❌   | Amount Of Items
| [On](../wiki/Logic-Types#On)                              | bool   | 0          | 1          | ✔    | ✔    | ???
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -1713470563| -1713470563| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description         |
|-------------------------|----------|---------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Gas Sensor)

> Gas sensors are designed to monitor and report basic atmospheric information, including temperature, pressure, and gas ratios. They also make wonderful wedding presents.

* Can only monitor one grid. Placing it on the border of two grids causes it to select one of them to monitor.

| Gas Sensor |GS||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureGasSensor.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ❌ 
| Nameable    | ✔
| Prefab Hash | -1252983604
| Prefab Name | StructureGasSensor
|____________ **Durability** ____________| ______________| ______________                     
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Sensors)](#kit-sensors) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Pressure](../wiki/Logic-Types#Pressure)                         | float  | 0          |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                   | float  | 0          |            | ✔    | ❌   |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                   | float  | 0          | 1          | ✔    | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)     | float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)               | float  | 0          | 1          | ✔    | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)             | float  | 0          | 1          | ✔    | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)             | float  | 0          | 1          | ✔    | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                     | float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)       | float  | 0          | 1          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | -1252983604| -1252983604| ✔    | ❌   |
| [Combustion](../wiki/Logic-Types#Combustion)                     | bool   | 0          | 1          | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description         |
|-------------------------|----------|---------------------|
| Data                    | 0

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Occupancy Sensor)

> Will be triggered if there is a player in the same room as the sensor. The quantity variable will show the number of players. You can use configure it to only detect players who hold the correct Access Card using a [Cartridge (Access Controller)](../wiki/Cartridges#catridge-access-controller) in a [Handheld Tablet](../wiki/Tools#handheld-tablet). This sensor only works when placed in a room.

* Detects people in the same room as the sensor.
  * Does not detect [chickens](../wiki/Entities#chicken).
* Only works when placed in a room.
* If configured with the [Cartridge (Access Controller)](../wiki/Cartridges#catridge-access-controller) it only detects people with the correct [Access Card](../wiki/Access-Cards#access-cards).

| Occupancy Sensor |OS||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureOccupancySensor_BuildState0.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 322782515
| Prefab Name | StructureOccupancySensor
|____________ **Durability** ____________| ______________| ______________                   
| Flashpoint Temperature | 100℃|
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Sensors)](#kit-sensors) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Activate](../wiki/Logic-Types#activate)                  | bool   | 0          | 1          | ✔    | ❌   | Person Detected
| [Quantity](../wiki/Logic-Types#Quantity)                  | int    | 0          |            | ✔    | ❌   | Amount Of People
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 322782515  | 322782515  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description         |
|-------------------------|----------|---------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Proximity Sensor)

> Will be triggered if there is a player in the range of the sensor (as defined by the setting dial). The quantity variable will show the number of players. You can configure the sensor to only detect players who hold the correct Access Card using a [Cartridge (Access Controller)](../wiki/Cartridges#catridge-access-controller) in a [Handheld Tablet](../wiki/Tools#handheld-tablet).

* Detects people within the set range of the sensor.
  * Does not detect [chickens](../wiki/Entities#chicken).
* The detection range can be configured by hand using the integrated dial, Or with logic.
* If configured with the [Cartridge (Access Controller)](../wiki/Cartridges#catridge-access-controller) it only detects people with the correct [Access Card](../wiki/Access-Cards#access-cards).

| Proximity Sensor |PS||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructureProximitySensor_BuildState0.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 568800213
| Prefab Name | StructureProximitySensor
|____________ **Durability** ____________| ______________| ______________                
| Flashpoint Temperature | 100℃|
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Sensors)](#kit-sensors) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Activate](../wiki/Logic-Types#activate)                  | bool   | 0          | 1          | ✔    | ❌   | Person Detected
| [Setting](../wiki/Logic-Types#Setting)                    | int    | 0          | 250        | ✔    | ✔    | Detection Range
| [Quantity](../wiki/Logic-Types#Quantity)                  | int    | 0          |            | ✔    | ❌   | Amount Of People
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 568800213  | 568800213  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description         |
|-------------------------|----------|---------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Trigger Plate)

| Kit (Trigger Plate) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/ItemKitPressurePlate.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 123504691
| Prefab Name | ItemKitPressurePlate
|______________ **Item** ______________| ____________| ____________
| Stack Size | 5 | ||
| [Class](../wiki/Item-Classes#item-classes) | None |0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer) 
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time |  | 
| Energy| 1000 |  | |
| [Gold `Au`](../wiki/Reagents#gold-au-) | 2g | 2g| 
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 2g | 2g |

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Trigger Plate (Small))

* Detects how many items and [entities](../wiki/Entities) are on top of it.
* The port with the data icon on the left is Data-1 and the port with it on the right is data-0.
* Cables can be placed under the plate.
* A [floor grate]() or a [wall piece]() on top of the plate will not stop it from detecting entities.

| Trigger Plate (Small) |TP||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructurePressurePlateSmall.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -1536471028
| Prefab Name | StructurePressurePlateSmall
|____________ **Durability** ____________| ______________| ______________                
| Flashpoint Temperature | 100℃|
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Trigger Plate)](#kit-Trigger-plate) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Setting](../wiki/Logic-Types#Setting)                    | int    | 0          |            | ✔    | ❌   | Amount of entities.
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | -1536471028| -1536471028| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description         |
|-------------------------|----------|---------------------|
| Data                    | 0
| Data                    | 1

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Trigger Plate (Medium))

* Detects how many items and [entities](../wiki/Entities) are on top of it.
* The port with the data icon on the left is Data-1 and the port with it on the right is data-0.
* Cables can be placed under the plate.
* A [floor grate]() or a [wall piece]() on top of the plate will not stop it from detecting entities.

| Trigger Plate (Medium) |TP||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructurePressurePlateMedium.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 1269458680
| Prefab Name | StructurePressurePlateMedium
|____________ **Durability** ____________| ______________| ______________                
| Flashpoint Temperature | 100℃|
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Trigger Plate)](#kit-Trigger-plate) | 2
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 2

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Setting](../wiki/Logic-Types#Setting)                    | int    | 0          |            | ✔    | ❌   | Amount of entities.
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    | 1269458680 | 1269458680 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description         |
|-------------------------|----------|---------------------|
| Data                    | 0
| Data                    | 1

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Trigger Plate (Large))

* Detects how many items and [entities](../wiki/Entities) are on top of it.
* The port with the data icon on the left is Data-1 and the port with it on the right is data-0.
* Cables can be placed under the plate.
* A [floor grate]() or a [wall piece]() on top of the plate will not stop it from detecting entities.

| Trigger Plate (Large) |TP||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Logic/StructurePressurePlateLarge.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -2008706143
| Prefab Name | StructurePressurePlateLarge
|____________ **Durability** ____________| ______________| ______________                
| Flashpoint Temperature | 100℃|
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Trigger Plate)](#kit-Trigger-plate) | 3
|.............................................................| .........................| .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall || Width | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Setting](../wiki/Logic-Types#Setting)                    | int    | 0          |            | ✔    | ❌   | Amount of entities.
| [PrefabHash](../wiki/Logic-Types#PrefabHash)              | int    |-2008706143 | -2008706143| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description         |
|-------------------------|----------|---------------------|
| Data                    | 0
| Data                    | 1

------------------------------------------------------------------------------------------------------------------------------------

# Analyzers

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Pipe Analyzer)

| Kit (Pipe Analyzer) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemPipeAnalyizer.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅16.11.2023✅-->
| Nameable    | ❌ <!--✅16.11.2023✅-->
| Prefab Hash | -767597887
| Prefab Name | ItemPipeAnalyizer
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0 <!--✅16.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅16.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA
| [Autoignition](../wiki/Autoignition) Temperature | NA

| Made In |[Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                       |  
| Energy                                     | 500
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 2g   | 2g
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 2g   | 2g                  
| [Electrum](../wiki/Reagents#Electrum)      | 2g   | 2g            

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Pipe Analyzer)

> Allegedly the outcome of a weekend father-daughter electronics project by an overzealous [ExMin]() engineer, the pipe analyzer is essentially a more advanced version of the [Pipe Meter]().
>
> Displaying the internal pressure of pipe networks, it  also reads out temperature and gas contents, and can be connected to a [Console]() or [Computer]() via a [Logic]() system.

* Most values will read as "-1" if the analyzer is unpowered or off.

| Pipe Analyzer |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePipeAnalysizer.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅16.11.2023✅-->
| Nameable    | ✔  <!--✅16.11.2023✅-->
| Prefab Hash | 435685051
| Prefab Name | StructurePipeAnalysizer
|____________ **Durability** ____________| ______________| ______________                       
| Flashpoint Temperature                           | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Pipe Analyzer)](#kit-Pipe-analyzer) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅16.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W <!--✅16.11.2023✅-->
| Heat Generation                   | 10W               | 10W <!--✅16.11.2023✅-->

| Placement        |            | | Dimensions |    |
|------------------|------------|-|------------|----|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Gas Pipe   | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min        | Max        | Read | Write | Device Specific Behaviours  |
| ---------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- |
| [Power](../wiki/Logic-Types#power)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Error](../wiki/Logic-Types#error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Pressure](../wiki/Logic-Types#Pressure)                         | float  | -1         |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                   | float  | -1         |            | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#lock)                                 | bool   | 0          | 1          | ✔    | ✔    |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                   | float  | -1         | 1          | ✔    | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)     | float  | -1         | 1          | ✔    | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)               | float  | -1         | 1          | ✔    | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)             | float  | -1         | 1          | ✔    | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)             | float  | -1         | 1          | ✔    | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                     | float  | -1         | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                                             | bool   | 0          | 1          | ✔    | ✔    |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                       | int    | -1         | 50         | ✔    | ❌   |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                             | float  | -1         |            | ✔    | ❌   |
| [Volume](../wiki/Logic-Types#Volume)                                     | int    | -1         |            | ✔    | ❌   | Volume of the pipe network.
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)               | float  | -1         | 1          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                             | int    | 435685051  | 435685051  | ✔    | ❌   |
| [Combustion](../wiki/Logic-Types#Combustion)                             | bool   | 0          | 1          | ✔    | ❌   |
| [RatioLiquidNitrogen](../wiki/Logic-Types#RatioLiquidNitrogen)           | float  | -1         | 1          | ✔    | ❌   |
| [VolumeOfLiquid](../wiki/Logic-Types#VolumeOfLiquid)                     | float  | -1         |            | ✔    | ❌   |
| [RatioLiquidOxygen](../wiki/Logic-Types#RatioLiquidOxygen)               | float  | -1         | 1          | ✔    | ❌   |
| [RatioLiquidVolatiles](../wiki/Logic-Types#RatioLiquidVolatiles)         | float  | -1         | 1          | ✔    | ❌   |
| [RatioSteam](../wiki/Logic-Types#RatioSteam)                             | float  | -1         | 1          | ✔    | ❌   |
| [RatioLiquidCarbonDioxide](../wiki/Logic-Types#RatioLiquidCarbonDioxide) | float  | -1         | 1          | ✔    | ❌   |
| [RatioLiquidPollutant](../wiki/Logic-Types#RatioLiquidPollutant)         | float  | -1         | 1          | ✔    | ❌   |
| [RatioLiquidNitrousOxide](../wiki/Logic-Types#RatioLiquidNitrousOxide)   | float  | -1         | 1          | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                           | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description         |
|-------------------------|----------|---------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Liquid Pipe Analyzer)

| Kit (Liquid Pipe Analyzer) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/ItemLiquidPipeAnalyzer.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅16.11.2023✅-->
| Nameable    | ❌ <!--✅16.11.2023✅-->
| Prefab Hash | 226055671
| Prefab Name | ItemLiquidPipeAnalyzer
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0 <!--✅16.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅16.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃
| [Autoignition](../wiki/Autoignition) Temperature | 300℃

| Made In |[Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                       |  
| Energy                                     | 500
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 2g   | 2g
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 2g   | 2g                  
| [Electrum](../wiki/Reagents#Electrum)      | 2g   | 2g            

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Liquid Pipe Analyzer)

* Most values will read as "-1" if the analyzer is unpowered or off.

| Liquid Pipe Analyzer |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructureLiquidPipeAnalyzer_BuildState0.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅16.11.2023✅-->
| Nameable    | ✔  <!--✅16.11.2023✅-->
| Prefab Hash | -2113838091
| Prefab Name | StructureLiquidPipeAnalyzer
|____________ **Durability** ____________| ______________| ______________                       
| Flashpoint Temperature                           | 100℃ 
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ 
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Liquid Pipe Analyzer)](#kit-Liquid-Pipe-analyzer) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅16.11.2023✅-->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   | 10W               | 10W

| Placement        |             | | Dimensions |    |
|------------------|-------------|-|------------|----|
| Snapping         | Small Grid  | | Length     | 1
| Rotation         | Any         | | Height     | 1
| Required Support | Liquid Pipe | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min        | Max        | Read | Write | Device Specific Behaviours  |
| ---------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- |
| [Power](../wiki/Logic-Types#power)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Error](../wiki/Logic-Types#error)                               | bool   | 0          | 1          | ✔    | ❌   |
| [Pressure](../wiki/Logic-Types#Pressure)                         | float  | -1         |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                   | float  | -1         |            | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#lock)                                 | bool   | 0          | 1          | ✔    | ✔    |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                   | float  | -1         | 1          | ✔    | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)     | float  | -1         | 1          | ✔    | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)               | float  | -1         | 1          | ✔    | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)             | float  | -1         | 1          | ✔    | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)             | float  | -1         | 1          | ✔    | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                     | float  | -1         | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                                             | bool   | 0          | 1          | ✔    | ✔    |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                       | int    | -1         | 50         | ✔    | ❌   |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                             | float  | -1         |            | ✔    | ❌   |
| [Volume](../wiki/Logic-Types#Volume)                                     | int    | -1         |            | ✔    | ❌   | Volume of the pipe network.
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)               | float  | -1         | 1          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                             | int    | -2113838091| -2113838091| ✔    | ❌   |
| [Combustion](../wiki/Logic-Types#Combustion)                             | bool   | 0          | 1          | ✔    | ❌   |
| [RatioLiquidNitrogen](../wiki/Logic-Types#RatioLiquidNitrogen)           | float  | -1         | 1          | ✔    | ❌   |
| [VolumeOfLiquid](../wiki/Logic-Types#VolumeOfLiquid)                     | float  | -1         |            | ✔    | ❌   |
| [RatioLiquidOxygen](../wiki/Logic-Types#RatioLiquidOxygen)               | float  | -1         | 1          | ✔    | ❌   |
| [RatioLiquidVolatiles](../wiki/Logic-Types#RatioLiquidVolatiles)         | float  | -1         | 1          | ✔    | ❌   |
| [RatioSteam](../wiki/Logic-Types#RatioSteam)                             | float  | -1         | 1          | ✔    | ❌   |
| [RatioLiquidCarbonDioxide](../wiki/Logic-Types#RatioLiquidCarbonDioxide) | float  | -1         | 1          | ✔    | ❌   |
| [RatioLiquidPollutant](../wiki/Logic-Types#RatioLiquidPollutant)         | float  | -1         | 1          | ✔    | ❌   |
| [RatioLiquidNitrousOxide](../wiki/Logic-Types#RatioLiquidNitrousOxide)   | float  | -1         | 1          | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                           | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description         |
|-------------------------|----------|---------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Cable Analyzer)

| Kit (Cable Analyzer) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/ItemCableAnalyser.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  <!--✅16.11.2023✅-->
| Nameable    | ❌ <!--✅16.11.2023✅-->
| Prefab Hash | -1792787349
| Prefab Name | ItemCableAnalyser
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0 <!--✅16.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅16.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃
| [Autoignition](../wiki/Autoignition) Temperature | 300℃      

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                         |  
| Energy                                       | 100
| [Iron `Fe`](../wiki/Reagents#iron-fe-)       | 1g   | 1g  
| [Copper `Cu`](../wiki/Reagents#copper-cu-)   | 2g   | 2g    
| [Silicon `Si`](../wiki/Reagents#Silicon-si-) | 2g   | 2g    

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Cable Analyzer)

| Cable Analyzer |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Electrical/StructureCableAnalysizer.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔  <!--✅16.11.2023✅-->
| Nameable    | ✔  <!--✅16.11.2023✅-->
| Prefab Hash | 1036015121
| Prefab Name | StructureCableAnalysizer
|____________ **Durability** ____________| ______________| ______________                       
| Flashpoint Temperature                           | 100℃ 
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ 
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Cable Analyzer)](#kit-Cable-analyzer) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills) <!--✅16.11.2023✅-->

| Placement        |             | | Dimensions |    |
|------------------|-------------|-|------------|----|
| Snapping         | Small Grid  | | Length     | 1
| Rotation         | Any         | | Height     | 1
| Required Support | Cable       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min        | Max        | Read | Write | Device Specific Behaviours  |
| ---------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- |
| [PowerPotential](../wiki/Logic-Types#PowerPotential)             | float  | 0          |            | ✔    | ❌   |
| [PowerActual](../wiki/Logic-Types#PowerActual)                   | float  | 0          |            | ✔    | ❌   |
| [PowerRequired](../wiki/Logic-Types#PowerRequired)               | float  | 0          |            | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                     | int    | 1036015121 | 1036015121 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                   | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description         |
|-------------------------|----------|---------------------|
| Data                    | 0

------------------------------------------------------------------------------------------------------------------------------------
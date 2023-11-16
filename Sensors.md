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
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | $\text{\textcolor{red}{3g}}$   | $\text{\textcolor{red}{3g}}$ | 1g              | 1g 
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
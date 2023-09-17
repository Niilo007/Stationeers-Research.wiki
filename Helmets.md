* [Home](../wiki)
* [Glasses](../wiki/Glasses)
* [Suits](../wiki/Suits)
* Helmets
  * [Space Helmet](../wiki/Helmets#space-helmet)
  * [Hardsuit Helmet](../wiki/Helmets#hardsuit-helmet)
  * [Emergency Space Helmet](../wiki/Helmets#emergency-space-helmet)
  * [Marine Helmet](../wiki/Helmets#marine-helmet)
  * [Headlamp](../wiki/Helmets#headlamp)
  * [Hat](../wiki/Helmets#hat)

------------------------------------------------------------------------------------------------------------------

# Space Helmet
|Space Helmet |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Space%20Helmet.png)| | 
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ |
|Prefab Hash| 714830451
|Prefab Name| ItemSpaceHelmet
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  Helmet| 1
| [SortingClass](../wiki/Item-Classes#sorting-classes) |  Clothing| 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |210℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 350℃ | <!-- 300℃  -->
|____________ **Internal** ____________| ____________| ____________
| Volume | 3 l |
| Max Pressure |  |
| Convection | 0.379
| Radiation | 0.379

| Made In |  [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |[Tool Manufactory T1](../wiki/Fabricators#structure-tool-manufactory) | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory) |
| --- | --- | --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Autolathe%20T1.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Autolathe%20T2.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Tool%20Maker%20T1.png "Tool Manufactory T1")](../wiki/Fabricators#structure-tool-manufactory)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Tool%20Maker%20T2.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time | || | 
| Energy|500 | |500 | 
| Gold  | 2g| 2g|2g| 2g|
| Copper| 2g| 2g| 2g| 2g|

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Open                   | bool   | 0          | 1          | ✔    | ✔    |
| Pressure               | float  | 0          |            | ✔    | ❌   |
| Temperature            | float  | 0          |            | ✔    | ❌   |
| Lock                   | bool   | 0          | 1          | ✔    | ✔    |
| RatioOxygen            | float  | 0          | 1          | ✔    | ❌   |
| RatioCarbonDioxide     | float  | 0          | 1          | ✔    | ❌   |
| RatioNitrogen          | float  | 0          | 1          | ✔    | ❌   |
| RatioPollutant         | float  | 0          | 1          | ✔    | ❌   |
| RatioVolatiles         | float  | 0          | 1          | ✔    | ❌   |
| RatioWater             | float  | 0          | 1          | ✔    | ❌   |
| On                     | bool   | 0          | 1          | ✔    | ✔    | Light on / off.
| Volume                 | int    | 1          | 100        | ✔    | ✔    | Volume of the integrated speaker.
| RatioNitrousOxide      | float  | 0          | 1          | ✔    | ❌   |
| Combustion             | bool   | 0          | 1          | ✔    | ❌   |
| Flush                  | bool   | 0          | 1          | ❌   | ✔    |
| SoundAlert             | int    | 0          | 45         | ✔    | ✔    |

------------------------------------------------------------------------------------------------------------------

# Hardsuit Helmet
|Hardsuit Helmet |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/HardSuit%20Helmet.png)| | 
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ |
|Prefab Hash| -84573099
|Prefab Name| ItemHardsuitHelmet
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  Helmet| 1
| [SortingClass](../wiki/Item-Classes#sorting-classes) |  Clothing| 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |NA | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | NA  | <!-- 300℃  -->
|____________ **Internal** ____________| ____________| ____________
| Volume | 3 l |
| Max Pressure |  |
| Convection | 0.009
| Radiation | 0.009

| Made In | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory)|
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Tool%20Maker%20T2.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time | || | 
| Energy| |
| Steel | 10g| 
| Stellite| 2g| 
| Astroloy| 2g| 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Open                   | bool   | 0          | 1          | ✔    | ✔    |
| Pressure               | float  | 0          |            | ✔    | ❌   |
| Temperature            | float  | 0          |            | ✔    | ❌   |
| Lock                   | bool   | 0          | 1          | ✔    | ✔    |
| RatioOxygen            | float  | 0          | 1          | ✔    | ❌   |
| RatioCarbonDioxide     | float  | 0          | 1          | ✔    | ❌   |
| RatioNitrogen          | float  | 0          | 1          | ✔    | ❌   |
| RatioPollutant         | float  | 0          | 1          | ✔    | ❌   |
| RatioVolatiles         | float  | 0          | 1          | ✔    | ❌   |
| RatioWater             | float  | 0          | 1          | ✔    | ❌   |
| On                     | bool   | 0          | 1          | ✔    | ✔    | Light on / off.
| Volume                 | int    | 0          | 100        | ✔    | ✔    | Volume of the integrated speaker.
| RatioNitrousOxide      | float  | 0          | 1          | ✔    | ❌   |
| Combustion             | bool   | 0          | 1          | ✔    | ❌   |
| Flush                  | bool   | 0          | 1          | ❌   | ✔    |
| SoundAlert             | int    | 0          | 45         | ✔    | ✔    |

------------------------------------------------------------------------------------------------------------------

# Emergency Space Helmet
* Emergency items degrade when dropped on the ground.

|Emergency Space Helmet |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/EmergencySuit%20Helmet.png)| | 
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ |
|Prefab Hash| 205916793
|Prefab Name| ItemEmergencySpaceHelmet
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  Helmet| 1
| [SortingClass](../wiki/Item-Classes#sorting-classes) |  Clothing| 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |210℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 350℃ | <!-- 300℃  -->
|____________ **Internal** ____________| ____________| ____________
| Volume | 3 l |
| Max Pressure |  |
| Convection | 0.301
| Radiation | 0.301

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| Open                   | bool   | 0          | 1          | ✔    | ✔    |
| Pressure               | float  | 0          |            | ✔    | ❌   |
| Temperature            | float  | 0          |            | ✔    | ❌   |
| Lock                   | bool   | 0          | 1          | ✔    | ✔    |
| RatioOxygen            | float  | 0          | 1          | ✔    | ❌   |
| RatioCarbonDioxide     | float  | 0          | 1          | ✔    | ❌   |
| RatioNitrogen          | float  | 0          | 1          | ✔    | ❌   |
| RatioPollutant         | float  | 0          | 1          | ✔    | ❌   |
| RatioVolatiles         | float  | 0          | 1          | ✔    | ❌   |
| RatioWater             | float  | 0          | 1          | ✔    | ❌   |
| On                     | bool   | 0          | 1          | ✔    | ✔    | Light on / off.
| Volume                 | int    | 0          | 100        | ✔    | ✔    | Volume of the integrated speaker.
| RatioNitrousOxide      | float  | 0          | 1          | ✔    | ❌   |
| Combustion             | bool   | 0          | 1          | ✔    | ❌   |
| Flush                  | bool   | 0          | 1          | ❌   | ✔    |
| SoundAlert             | int    | 0          | 45         | ✔    | ✔    |

------------------------------------------------------------------------------------------------------------------

# Marine Helmet
|Marine Helmet |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Marine%20Helmet.png)| | 
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ |
|Prefab Hash| 1073631646
|Prefab Name| ItemMarineHelmet
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  Helmet| 1
| [SortingClass](../wiki/Item-Classes#sorting-classes) |  Clothing| 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300℃  -->

| Made In |[Tool Manufactory T1](../wiki/Fabricators#structure-tool-manufactory) | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory)|
| --- | --- |--- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Tool%20Maker%20T1.png "Tool Manufactory T1")](../wiki/Fabricators#structure-tool-manufactory)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Tool%20Maker%20T2.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time | || | 
| Energy| | | | 
| Gold  | 4g|4g|
| Steel| 8g| 8g|
| Silicon| 4g|4g|

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Battery|[Battery](../wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)

------------------------------------------------------------------------------------------------------------------

# Headlamp
* The logic variables are not accessible to the [Hardsuit](../wiki/Suits#hardsuit) [IC10](../wiki/Programmable-Chips#integrated-circuit-ic10).

|Headlamp |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Headlamp.png)| | 
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ |
|Prefab Hash| -598730959
|Prefab Name| ItemWearLamp
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  Helmet| 1
| [SortingClass](../wiki/Item-Classes#sorting-classes) |  Clothing| 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300℃  -->

| Made In |[Tool Manufactory T1](../wiki/Fabricators#structure-tool-manufactory) | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory)|
| --- | --- |--- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Tool%20Maker%20T1.png "Tool Manufactory T1")](../wiki/Fabricators#structure-tool-manufactory)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Tool%20Maker%20T2.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time | || | 
| Energy| | | | 
| Gold  | 2g|2g|
| Copper| 2g|2g|

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours           |
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| Power                  | bool   | 0          | 1          | ✔    | ❌   | 
| On                     | bool   | 0          | 1          | ✔    | ✔    | Light on / off.

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Battery|[Battery](../wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)

| Logic Slots                   | Type   | Min        | Max        | Read | Write |Slots                        
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- | 
| Occupied                      | bool   | 0          | 1          | ✔    | ❌   | 0
| OccupantHash                  | int    |            |            | ✔    | ❌   | 0
| Quantity                      |        | 0          |            | ✔    | ❌   | 0
| Damage                        | float  | 0          | 1          | ✔    | ❌   | 0
| Charge                        | int    | 0          |            | ✔    | ❌   | 2
| ChargeRatio                   | float  | 0          | 1          | ✔    | ❌   | 2
| Class [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0
| MaxQuantity                   |        | 0          |            | ✔    | ❌   | 0

------------------------------------------------------------------------------------------------------------------

# Hat
|Hat |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Hat.png)| | 
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ |
|Prefab Hash| 299189339
|Prefab Name| ItemHat
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  Helmet| 1
| [SortingClass](../wiki/Item-Classes#sorting-classes) |  Clothing| 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300℃  -->

------------------------------------------------------------------------------------------------------------------
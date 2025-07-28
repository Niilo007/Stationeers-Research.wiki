* [Home](../wiki)
* [Glasses](../wiki/Glasses)
* [Suits](../wiki/Suits)
* Helmets
  * [Space Helmet](../wiki/Helmets#space-helmet)
  * [Hardsuit Helmet](../wiki/Helmets#hardsuit-helmet)
  * [Emergency Space Helmet](../wiki/Helmets#emergency-space-helmet)
  * [Gas Mask](../wiki/Helmets#gas-mask)
  * [Marine Helmet](../wiki/Helmets#marine-helmet)
  * [Headlamp](../wiki/Helmets#headlamp)
  * [Hat](../wiki/Helmets#hat)

------------------------------------------------------------------------------------------------------------------

# Space Helmet

> The basic space helmet insulates [Stationeers](../wiki/Factions#stationeers) against everything from hard vacuum to weird cooking smells. Providing a pressure-controlled, breathable atmosphere, it comes with a built-in light powered by your [Eva Suit](../wiki/Suits#eva-suit) [Battery](../wiki/Batteries#batteries).
>
> It also incorporates a lock/unlock feature to avoid accidental opening, as well as a flush function to expel and replace the internal atmosphere. If damaged, use [Duct Tape](../wiki/Tools#duct-tape) to fix it, or paint it any color you like using the [Paint Mixer](../wiki/Appliances#Paint-Mixer).

* Has a 50W headlight.
* Has an internal speaker.

| Space Helmet |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemSpaceHelmet.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Helmet%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 714830451
| Prefab Name | ItemSpaceHelmet
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Helmet   | 1
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Clothing | 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 210℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 350℃ | <!-- 300℃  -->
|____________ **Internal** ____________| ____________| ____________
| Volume                                             | 3 l 
| [Max Pressure](../wiki/Physics#pressure-delta)     |  
| [Convection](../wiki/Physics#thermal-convection)   | 0.379
| [Radiation](../wiki/Physics#thermal-radiation)     | 0.379
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   |                   | 

| Made In |  [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |[Tool Manufactory T1](../wiki/Fabricators#structure-tool-manufactory) | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory) |
| --- | --- | --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState4.png "Tool Manufactory T1")](../wiki/Fabricators#structure-tool-manufactory)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time                                       | 
| Energy                                     | 500 |     | 500  | 
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 2g  | 2g  | 2g   | 2g
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 2g  | 2g  | 2g   | 2g

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                          | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#Open)                            | bool   | 0          | 1          | ✔    | ✔    |
| [Pressure](../wiki/Logic-Types#Pressure)                    | float  | 0          |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)              | float  | 0          |            | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#Lock)                            | bool   | 0          | 1          | ✔    | ✔    |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)              | float  | 0          | 1          | ✔    | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)| float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)          | float  | 0          | 1          | ✔    | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)        | float  | 0          | 1          | ✔    | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)        | float  | 0          | 1          | ✔    | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                                | bool   | 0          | 1          | ✔    | ✔    | Light on / off.
| [Volume](../wiki/Logic-Types#Volume)                        | int    | 1          | 100        | ✔    | ✔    | Volume of the integrated speaker.
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)  | float  | 0          | 1          | ✔    | ❌   |
| [Combustion](../wiki/Logic-Types#Combustion)                | bool   | 0          | 1          | ✔    | ❌   |
| [Flush](../wiki/Logic-Types#Flush)                          | bool   | 0          | 1          | ❌   | ✔    |
| [SoundAlert](../wiki/Logic-Types#SoundAlert)                | int    | 0          | 45         | ✔    | ✔    |

------------------------------------------------------------------------------------------------------------------

# Hardsuit Helmet

> The Hardsuit Helmet is similar to the [Space Helmet](#Space-Helmet), but can withstand higher temperatures and pressures. It's perfect for enduring harsh environments like [Venus](..wiki/Venus) and [Vulcan](../wiki/Vulcan).

* Has a 50W headlight.
* Has an internal speaker.

| Hardsuit Helmet |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemHardsuitHelmet.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Helmet%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -84573099
| Prefab Name | ItemHardsuitHelmet
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes) |  Helmet| 1
| [SortingClass](../wiki/Item-Classes#sorting-classes) |  Clothing| 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |NA | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | NA  | <!-- 300℃  -->
|____________ **Internal** ____________| ____________| ____________
| Volume                                             | 3 l 
| [Max Pressure](../wiki/Physics#pressure-delta)     |  
| [Convection](../wiki/Physics#thermal-convection)   | 0.009
| [Radiation](../wiki/Physics#thermal-radiation)     | 0.009
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   |                   | 

| Made In | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory)|
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time                                  | 
| Energy                                | 1750
| [Steel](../wiki/Reagents#steel)       | 10g
| [Stellite](../wiki/Reagents#Stellite) | 2g
| [Astroloy](../wiki/Reagents#Astroloy) | 2g

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                               | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#Open)                                 | bool   | 0          | 1          | ✔    | ✔    |
| [Pressure](../wiki/Logic-Types#Pressure)                         | float  | 0          |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                   | float  | 0          |            | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#Lock)                                 | bool   | 0          | 1          | ✔    | ✔    |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                   | float  | 0          | 1          | ✔    | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)     | float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)               | float  | 0          | 1          | ✔    | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)             | float  | 0          | 1          | ✔    | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)             | float  | 0          | 1          | ✔    | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                     | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                                     | bool   | 0          | 1          | ✔    | ✔    | Light on / off.
| [Volume](../wiki/Logic-Types#Volume)                             | int    | 0          | 100        | ✔    | ✔    | Volume of the integrated speaker.
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)       | float  | 0          | 1          | ✔    | ❌   |
| [Combustion](../wiki/Logic-Types#Combustion)                     | bool   | 0          | 1          | ✔    | ❌   |
| [Flush](../wiki/Logic-Types#Flush)                               | bool   | 0          | 1          | ❌   | ✔    |
| [SoundAlert](../wiki/Logic-Types#SoundAlert)                     | int    | 0          | 45         | ✔    | ✔    |

------------------------------------------------------------------------------------------------------------------

# Emergency Space Helmet

* Has a 50W headlight.
* Has an internal speaker.
* Emergency items degrade when dropped on the ground.

| Emergency Space Helmet |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemEmergencySpaceHelmet.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Helmet%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ |
| Nameable    | ✔
| Prefab Hash | 205916793
| Prefab Name | ItemEmergencySpaceHelmet
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Helmet   | 1
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Clothing | 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 210℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 350℃ | <!-- 300℃  -->
|____________ **Internal** ____________| ____________| ____________
| Volume                                             | 3 l 
| [Max Pressure](../wiki/Physics#pressure-delta)     |  
| [Convection](../wiki/Physics#thermal-convection)   | 0.301
| [Radiation](../wiki/Physics#thermal-radiation)     | 0.301
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   |                   | 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                              | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#Open)                                | bool   | 0          | 1          | ✔    | ✔    |
| [Pressure](../wiki/Logic-Types#Pressure)                        | float  | 0          |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                  | float  | 0          |            | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#Lock)                                | bool   | 0          | 1          | ✔    | ✔    |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                  | float  | 0          | 1          | ✔    | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)    | float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)              | float  | 0          | 1          | ✔    | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)            | float  | 0          | 1          | ✔    | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)            | float  | 0          | 1          | ✔    | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                    | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                                    | bool   | 0          | 1          | ✔    | ✔    | Light on / off.
| [Volume](../wiki/Logic-Types#Volume)                            | int    | 0          | 100        | ✔    | ✔    | Volume of the integrated speaker.
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)      | float  | 0          | 1          | ✔    | ❌   |
| [Combustion](../wiki/Logic-Types#Combustion)                    | bool   | 0          | 1          | ✔    | ❌   |
| [Flush](../wiki/Logic-Types#Flush)                              | bool   | 0          | 1          | ❌   | ✔    |
| [SoundAlert](../wiki/Logic-Types#SoundAlert)                    | int    | 0          | 45         | ✔    | ✔    |
 
------------------------------------------------------------------------------------------------------------------

# Gas Mask

| Gas Mask |||
| --- | --- |--- |
| ![]()| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Helmet%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | 
| Nameable    | 
| Prefab Hash | 1716878560
| Prefab Name | ItemGasMask
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | 
| [SortingClass](../wiki/Item-Classes#sorting-classes) |
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 210℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 350℃ | <!-- 300℃  -->
|____________ **Internal** ____________| ____________| ____________
| Volume                                             | 3 l 
| [Max Pressure](../wiki/Physics#pressure-delta)     |  
| [Convection](../wiki/Physics#thermal-convection)   | 0.029
| [Radiation](../wiki/Physics#thermal-radiation)     | 0.029

------------------------------------------------------------------------------------------------------------------

# Marine Helmet

| Marine Helmet |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemMarineHelmet.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Helmet%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 1073631646
| Prefab Name | ItemMarineHelmet
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Helmet   | 1
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Clothing | 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300℃  -->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 5W                | 5W
| Heat Generation                   |                   | 

| Made In |[Tool Manufactory T1](../wiki/Fabricators#structure-tool-manufactory) | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory)|
| --- | --- |--- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState4.png "Tool Manufactory T1")](../wiki/Fabricators#structure-tool-manufactory)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time                                         | 
| Energy                                       | 1750
| [Gold `Au`](../wiki/Reagents#Silicon-si-)    | 4g | 4g 
| [Steel](../wiki/Reagents#steel)              | 8g | 8g 
| [Silicon `Si`](../wiki/Reagents#Silicon-si-) | 4g | 4g 

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Battery|[Battery](../wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)

------------------------------------------------------------------------------------------------------------------

# Headlamp
* The logic variables are not accessible to the [Hardsuit](../wiki/Suits#hardsuit) [IC10](../wiki/Programmable-Chips#integrated-circuit-ic10).

| Headlamp |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemWearLamp.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Helmet%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -598730959
| Prefab Name | ItemWearLamp
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes)           | Helmet   | 1
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Clothing | 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300℃  -->
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 10W               | 10W
| Heat Generation                   |                   | 

| Made In |[Tool Manufactory T1](../wiki/Fabricators#structure-tool-manufactory) | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory)|
| --- | --- |--- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState4.png "Tool Manufactory T1")](../wiki/Fabricators#structure-tool-manufactory)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time                                       |
| Energy                                     | 500 | 
| [Gold `Au`](../wiki/Reagents#Gold-au-)     | 2g  | 2g  
| [Copper `Cu`](../wiki/Reagents#Copper-cu-) | 2g  | 2g  

|[Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type   | Min        | Max        | Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                  | bool   | 0          | 1          | ✔    | ❌   | 
| [On](../wiki/Logic-Types#On)                        | bool   | 0          | 1          | ✔    | ✔    | Light on / off.

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Battery|[Battery](../wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)

| Logic Slots                   | Type   | Min        | Max        | Read | Write |Slots|Device Specific Behaviours|
| ----------------------------- | ------ | ---------- | ---------- | ---- | ----- | --------------------------- | ------- | 
| [Occupied](../wiki/Logic-Types#Occupied)                                | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#Occupied)                            | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#Quantity-1)                              |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#Damage)                                    | float  | 0          | 1          | ✔    | ❌   | 0
| [Charge](../wiki/Logic-Types#Charge-1)                                  | int    | 0          |            | ✔    | ❌   | 0
| [ChargeRatio](../wiki/Logic-Types#ChargeRatio)                          | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int    | 0          | 34         | ✔    | ❌   | 0
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)                          |        | 0          |            | ✔    | ❌   | 0

------------------------------------------------------------------------------------------------------------------

# Hat

> As the name suggests, this is a hat.

| Hat |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemHat.png)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Helmet%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ |
| Nameable    | ❌
| Prefab Hash | 299189339
| Prefab Name | ItemHat
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
| [Class](../wiki/Item-Classes#item-classes)           | Helmet   | 1
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Clothing | 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature |100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300℃  -->

------------------------------------------------------------------------------------------------------------------
* [Home](../wiki)
* [Rocket Parts](../wiki/Rocket-Parts#Rocket-Parts)
  * [Avionics](../wiki/Rocket-Parts#Avionics)
  * [Scanner](../wiki/Rocket-Parts#Scanner)
  * [Electrical](../wiki/Rocket-Parts#Electrical)
  * [Miners](../wiki/Rocket-Parts#Miners)
  * [Cargo](../wiki/Rocket-Parts#Cargo)
  * [Tanks](../wiki/Rocket-Parts#Tanks)
  * [Engines](../wiki/Rocket-Parts#Engines)
* [Launch Pad](../wiki/Rocket-Parts#Launch-Pad)

---------------------------------------------------------------------------------------------------------------------------------

# Rocket Parts

[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/RocketPageIcons/Nose.png "Avionics")](#Avionics)<br>
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/RocketPageIcons/Scanner.png "Scanner")](#Scanner)<br>
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/RocketPageIcons/Electrical.png "Electrical")](#Electrical)[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/RocketPageIcons/Power.png "")](../wiki/Rocket-Parts#structure-power-umbilical-male)<br>
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/RocketPageIcons/Miners.png "Miners")](#Miners)[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/RocketPageIcons/Gas1.png "")](../wiki/Rocket-Parts#structure-gas-umbilical-male)<br>
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/RocketPageIcons/Cargo1.png "Cargo")](#Cargo)[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/RocketPageIcons/Chute.png "")](../wiki/Rocket-Parts#structure-chute-umbilical-male)<br>
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/RocketPageIcons/Tanks.png "Tanks")](#Tanks)[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/RocketPageIcons/Liquid1.png "")](../wiki/Rocket-Parts#structure-liquid-umbilical-male)<br>
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/RocketPageIcons/Engines.png "Engines")](#Engines)![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/RocketPageIcons/Bottom.png)<br>
[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/RocketPageIcons/Pad.png "Pad")](#Pad)

---------------------------------------------------------------------------------------------------------------------------------

## Avionics

---------------------------------------------------------------------------------------------------------------------------------

### Structure (Rocket Avionics)
| Rocket Avionics| ||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
| Prefab Hash| 808389066
| Prefab Name| 
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type  | Min | Max | Read | Write |
| -------------------------------------------------------------------- | ----- | --- | --- | --- | --- |  
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int   | 808389066| 808389066| ✔ | ❌ |
| [Progress](../wiki/Logic-Types#Progress)                             |       | | | ✔ | ❌ |
| [DestinationID](../wiki/Logic-Types#DestinationID)                   | int   | | | ✔ | ✔ |
| [Speed](../wiki/Logic-Types#Speed)                                   |       | | | ✔ | ❌ |

---------------------------------------------------------------------------------------------------------------------------------

### Structure (Rocket Downlink).
* Placed inside the fuselage.

| Rocket Downlink| ||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
| Prefab Hash| 876108549
| Prefab Name| 
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type  | Min | Max | Read | Write |
| -------------------------------------------------------------------- | ----- | --- | --- | --- | --- |  
| [Power](../wiki/Logic-Types#power)                                   | bool  | 0 | | ✔ | ❌ |
| [Error](../wiki/Logic-Types#Error)                                   | bool  | 0 | 1 | ✔ | ❌ |
| [On](../wiki/Logic-Types#on)                                         | bool  | 0 | 1 | ✔ | ✔ |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int   | -1 | 50| ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int   | 876108549| 876108549| ✔ | ❌ |

---------------------------------------------------------------------------------------------------------------------------------

### Structure (Rocket Uplink)
* Connects to a [Rocket Downlink]().
* Allows logic devices on the same network to access the devices on the network connected to the [Rocket Downlink]().

| Rocket Uplink| ||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
| Prefab Hash| 546002924
| Prefab Name| 
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type  | Min | Max | Read | Write |
| -------------------------------------------------------------------- | ----- | --- | --- | --- | --- |  
| [Power](../wiki/Logic-Types#power)                                   | bool  | 0 | | ✔ | ❌ |
| [Error](../wiki/Logic-Types#Error)                                   | bool  | 0 | 1 | ✔ | ❌ |
| [On](../wiki/Logic-Types#on)                                         | bool  | 0 | 1 | ✔ | ✔ |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int   | -1 | 50| ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int   | 546002924| 546002924| ✔ | ❌ |

---------------------------------------------------------------------------------------------------------------------------------

## Electrical

---------------------------------------------------------------------------------------------------------------------------------

### Structure (Battery)
| Structure Battery Small| ||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
| Prefab Hash| -2123455080
| Prefab Name| 
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |
|____________ **Battery** ____________ | ____________ | ____________
| Charge | 900,000J

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type  | Min | Max | Read | Write |
| -------------------------------------------------------------------- | ----- | --- | --- | --- | --- |  
| [Charge](../wiki/Logic-Types#Charge)                                 | float | 0 | 900,000 | ✔ | ❌ |
| [Maximum](../wiki/Logic-Types#Maximum)                               | int   | 900,000| 900,000| ✔ | ❌ |
| [Ratio](../wiki/Logic-Types#Ratio)                                   | float | 0 | 1 | ✔ | ❌ |
| [PowerPotential](../wiki/Logic-Types#PowerPotential)                 | float | 0 | | ✔ | ❌ |
| [PowerActual](../wiki/Logic-Types#PowerActual)                       | float | 0 | | ✔ | ❌ |
| [On](../wiki/Logic-Types#on)                                         | bool  | 0 | 1 | ✔ | ✔ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int   | -2123455080| -2123455080| ✔ | ❌ |

---------------------------------------------------------------------------------------------------------------------------------

## Tanks

---------------------------------------------------------------------------------------------------------------------------------

### Structure (Tank1)
| Structure Spherical Tank| ||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
| Prefab Hash| -947062903
| Prefab Name| 
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |
|____________ **Internal** ____________| ____________ |____________
| Volume | 125 l |
| Max Pressure |  |
| Convection | 
| Radiation | 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type  | Min | Max | Read | Write |
| -------------------------------------------------------------------- | ----- | --- | --- | --- | --- | 
| [Pressure](../wiki/Logic-Types#Pressure)                             | float | 0 |  | ✔ | ❌ |
| [Temperature](../wiki/Logic-Types#Temperature)                       | float | 0 |  | ✔ | ❌ |
| [Setting](../wiki/Logic-Types#Setting)                               | int   | 0 | 100 | ✔ | ✔ |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                       | float | 0 | 1 | ✔ | ❌ |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)         | float | 0 | 1 | ✔ | ❌ |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)                   | float | 0 | 1 | ✔ | ❌ |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)                 | float | 0 | 1 | ✔ | ❌ |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)                 | float | 0 | 1 | ✔ | ❌ |
| [RatioWater](../wiki/Logic-Types#RatioWater)                         | float | 0 | 1 | ✔ | ❌ |
| [Maximum](../wiki/Logic-Types#Maximum)                               | int   | 100| 100| ✔ | ❌ |
| [Ratio](../wiki/Logic-Types#Ratio)                                   | float | 0 | 1 | ✔ | ❌ |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                         | float | 0 |  | ✔ | ❌ |
| [Volume](../wiki/Logic-Types#Volume)                                 | int   | 125| 125| ✔ | ❌ |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)           | float | 0 | 1 | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int   | -947062903| -947062903| ✔ | ❌ |
| [Combustion](../wiki/Logic-Types#Combustion)                         | bool  | 0 | 1 | ✔ | ❌ |
| [RatioLiquidNitrogen](../wiki/Logic-Types#RatioLiquidNitrogen)       | float | 0 | 1 | ✔ | ❌ |
| [VolumeOfLiquid](../wiki/Logic-Types#VolumeOfLiquid)                 | float | 0 |  | ✔ | ❌ |
| [RatioLiquidOxygen](../wiki/Logic-Types#RatioLiquidOxygen)               | float | 0 | 1 | ✔ | ❌ |
| [RatioLiquidVolatiles](../wiki/Logic-Types#RatioLiquidVolatiles)         | float | 0 | 1 | ✔ | ❌ |
| [RatioSteam](../wiki/Logic-Types#RatioSteam)                             | float | 0 | 1 | ✔ | ❌ |
| [RatioLiquidCarbonDioxide](../wiki/Logic-Types#RatioLiquidCarbonDioxide) | float | 0 | 1 | ✔ | ❌ |
| [RatioLiquidPollutant](../wiki/Logic-Types#RatioLiquidPollutant)         | float | 0 | 1 | ✔ | ❌ |
| [RatioLiquidNitrousOxide](../wiki/Logic-Types#RatioLiquidNitrousOxide)   | float | 0 | 1 | ✔ | ❌ |

---------------------------------------------------------------------------------------------------------------------------------

### Structure (Tank2)
|Structure Capsule Tank| ||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|Prefab Hash| 1063087964
|Prefab Name| 
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |
|____________ **Internal** ____________| ____________ |____________
| Volume | 250 l |
| Max Pressure |  |
| Convection | 
| Radiation | 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type  | Min | Max | Read | Write |
| -------------------------------------------------------------------- | ----- | --- | --- | --- | --- |  
| [Pressure](../wiki/Logic-Types#Pressure)                             | float | 0 |  | ✔ | ❌ |
| [Temperature](../wiki/Logic-Types#Temperature)                       | float | 0 |  | ✔ | ❌ |
| [Setting](../wiki/Logic-Types#Setting)                               | int   | 0 | 100 | ✔ | ✔ |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                       | float | 0 | 1 | ✔ | ❌ |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)         | float | 0 | 1 | ✔ | ❌ |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)                   | float | 0 | 1 | ✔ | ❌ |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)                 | float | 0 | 1 | ✔ | ❌ |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)                 | float | 0 | 1 | ✔ | ❌ |
| [RatioWater](../wiki/Logic-Types#RatioWater)                         | float | 0 | 1 | ✔ | ❌ |
| [Maximum](../wiki/Logic-Types#Maximum)                               | int   | 100| 100| ✔ | ❌ |
| [Ratio](../wiki/Logic-Types#Ratio)                                   | float | 0 | 1 | ✔ | ❌ |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                         | float | 0 |  | ✔ | ❌ |
| [Volume](../wiki/Logic-Types#Volume)                                 | int   | 250| 250| ✔ | ❌ |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)           | float | 0 | 1 | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int   | 1063087964| 1063087964| ✔ | ❌ |
| [Combustion](../wiki/Logic-Types#Combustion)                         | bool  | 0 | 1 | ✔ | ❌ |
| [RatioLiquidNitrogen](../wiki/Logic-Types#RatioLiquidNitrogen)       | float | 0 | 1 | ✔ | ❌ |
| [VolumeOfLiquid](../wiki/Logic-Types#VolumeOfLiquid)                 | float | 0 |  | ✔ | ❌ |
| [RatioLiquidOxygen](../wiki/Logic-Types#RatioLiquidOxygen)               | float | 0 | 1 | ✔ | ❌ |
| [RatioLiquidVolatiles](../wiki/Logic-Types#RatioLiquidVolatiles)         | float | 0 | 1 | ✔ | ❌ |
| [RatioSteam](../wiki/Logic-Types#RatioSteam)                             | float | 0 | 1 | ✔ | ❌ |
| [RatioLiquidCarbonDioxide](../wiki/Logic-Types#RatioLiquidCarbonDioxide) | float | 0 | 1 | ✔ | ❌ |
| [RatioLiquidPollutant](../wiki/Logic-Types#RatioLiquidPollutant)         | float | 0 | 1 | ✔ | ❌ |
| [RatioLiquidNitrousOxide](../wiki/Logic-Types#RatioLiquidNitrousOxide)   | float | 0 | 1 | ✔ | ❌ |

---------------------------------------------------------------------------------------------------------------------------------

## Engines

---------------------------------------------------------------------------------------------------------------------------------

### Structure (Liquid Rocket Engine Basic)
| Liquid Rocket Engine Basic | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/LiquidRocketEngineBasic.png)| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
| Prefab Hash| -1748149715
| Prefab Name| LiquidRocketEngineBasic
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |
|____________ **Internal** ____________| ____________ |____________
| Volume | 20 l |
| Max Pressure |  |
| Convection | 
| Radiation | 
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| [Power](../wiki/Logic-Types#Power) Use | 200W | 200W 
| Heat Generation | | 
|________ **Rocket Engine** ________| ____ **Min** ____ | ____ **Max** ____
| Thrust | ~6kN| ~30kN
| Specific Impulse | | 230s 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type  | Min | Max | Read | Write |
| -------------------------------------------------------------------- | ----- | --- | --- | --- | --- | 
| [Power](../wiki/Logic-Types#Power)                                   | bool  | 0 | | ✔ | ❌ |
| [Error](../wiki/Logic-Types#Error)                                   | bool  | 0 | 1 | ✔ | ❌ |
| [Pressure](../wiki/Logic-Types#Pressure)                             | float | 0 |  | ✔ | ❌ |
| [Temperature](../wiki/Logic-Types#Temperature)                       | float | 0 |  | ✔ | ❌ |
| [Setting](../wiki/Logic-Types#Setting)                               | int   | 0 | 100 | ✔ | ✔ |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                       | float | 0 | 1 | ✔ | ❌ |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)         | float | 0 | 1 | ✔ | ❌ |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)                   | float | 0 | 1 | ✔ | ❌ |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)                 | float | 0 | 1 | ✔ | ❌ |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)                 | float | 0 | 1 | ✔ | ❌ |
| [RatioWater](../wiki/Logic-Types#RatioWater)                         | float | 0 | 1 | ✔ | ❌ |
| [Maximum](../wiki/Logic-Types#Maximum)                               | int   | 100| 100| ✔ | ❌ |
| [Ratio](../wiki/Logic-Types#Ratio)                                   | float | 0 | 1 | ✔ | ❌ |
| [On](../wiki/Logic-Types#on)                                         | bool  | 0 | 1 | ✔ | ✔ |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int   | -1 | 200 | ✔ | ❌ |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                         | float | 0 |  | ✔ | ❌ |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)           | float | 0 | 1 | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int   | -1748149715| -1748149715| ✔ | ❌ | 
| [Combustion](../wiki/Logic-Types#Combustion)                         | bool  | 0 | 1 | ✔ | ❌ |

---------------------------------------------------------------------------------------------------------------------------------

### Structure (Gas Rocket Engine Basic)
| Gas Rocket Engine Basic | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/LiquidRocketEngineBasic.png)| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
| Prefab Hash| 1122161317
| Prefab Name| GasRocketEngineBasic
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |
|____________ **Internal** ____________| ____________ |____________
| Volume |  |
| Max Pressure |  |
| Convection | 
| Radiation | 
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| [Power](../wiki/Logic-Types#Power) Use               
| Heat Generation  
|________ **Rocket Engine** ________| ____ **Min** ____ | ____ **Max** ____
| Thrust | ~6kN| ~30kN
| Specific Impulse | | 230s 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type  | Min | Max | Read | Write |
| -------------------------------------------------------------------- | ----- | --- | --- | --- | --- | 
| [Power](../wiki/Logic-Types#Power)                                   | bool  | 0 | | ✔ | ❌ |
| [Error](../wiki/Logic-Types#Error)                                   | bool  | 0 | 1 | ✔ | ❌ |
| [Pressure](../wiki/Logic-Types#Pressure)                             | float | 0 |  | ✔ | ❌ |
| [Temperature](../wiki/Logic-Types#Temperature)                       | float | 0 |  | ✔ | ❌ |
| [Setting](../wiki/Logic-Types#Setting)                               | int   | 0 | 100 | ✔ | ✔ |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                       | float | 0 | 1 | ✔ | ❌ |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)         | float | 0 | 1 | ✔ | ❌ |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)                   | float | 0 | 1 | ✔ | ❌ |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)                 | float | 0 | 1 | ✔ | ❌ |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)                 | float | 0 | 1 | ✔ | ❌ |
| [RatioWater](../wiki/Logic-Types#RatioWater)                         | float | 0 | 1 | ✔ | ❌ |
| [Maximum](../wiki/Logic-Types#Maximum)                               | int   | 100| 100| ✔ | ❌ |
| [Ratio](../wiki/Logic-Types#Ratio)                                   | float | 0 | 1 | ✔ | ❌ |
| [On](../wiki/Logic-Types#on)                                         | bool  | 0 | 1 | ✔ | ✔ |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int   | -1 | 200 | ✔ | ❌ |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                         | float | 0 |  | ✔ | ❌ |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)           | float | 0 | 1 | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int   | 1122161317| 1122161317| ✔ | ❌ | 
| [Combustion](../wiki/Logic-Types#Combustion)                         | bool  | 0 | 1 | ✔ | ❌ |

---------------------------------------------------------------------------------------------------------------------------------

# Launch Pad

---------------------------------------------------------------------------------------------------------------------------------

## Structure (Gas Umbilical Male)
| Gas Umbilical Male |||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
| Prefab Hash| -1814939203
| Prefab Name| StructureUmbilicalMale
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type  | Min | Max | Read | Write |
| -------------------------------------------------------------------- | ----- | --- | --- | --- | --- | 
| [Power](../wiki/Logic-Types#Power)                                   | bool  | 0 | | ✔ | ❌ |
| [Open](../wiki/Logic-Types#Open)                                     | bool  | 0| 1          | ✔    | ✔    |
| [Error](../wiki/Logic-Types#Error)                                   | bool  | 0 | 1 | ✔ | ❌ |
| [Lock](../wiki/Logic-Types#Lock)                                     | bool  | 0| 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                               | int   | 0 | 10 | ✔ | ✔ |
| [Maximum](../wiki/Logic-Types#Maximum)                               | int   | 10| 10| ✔ | ❌ |
| [Ratio](../wiki/Logic-Types#Ratio)                                   | float | 0 | 1 | ✔ | ❌ |
| [On](../wiki/Logic-Types#on)                                         | bool  | 0 | 1 | ✔ | ✔ |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int   | -1 | 10 | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int   | -1814939203 | -1814939203 | ✔ | ❌ | 

---------------------------------------------------------------------------------------------------------------------------------

## Structure (Gas Umbilical Female)
| Gas Umbilical Female| ||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
| Prefab Hash| -1680477930
| Prefab Name| StructureUmbilicalFemale
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type  | Min | Max | Read | Write |
| -------------------------------------------------------------------- | ----- | --- | --- | --- | --- | 
| [Setting](../wiki/Logic-Types#Setting)                               | int   | 0 | 10 | ✔ | ✔ |
| [Maximum](../wiki/Logic-Types#Maximum)                               | int   | 10| 10| ✔ | ❌ |
| [Ratio](../wiki/Logic-Types#Ratio)                                   | float | 0 | 1 | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int   | -1680477930 | -1680477930 | ✔ | ❌ | 

---------------------------------------------------------------------------------------------------------------------------------

## Structure (Liquid Umbilical Male)
| Liquid Umbilical Male |||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
| Prefab Hash| -1798420047
| Prefab Name| StructureUmbilicalMale
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type  | Min | Max | Read | Write |
| -------------------------------------------------------------------- | ----- | --- | --- | --- | --- | 
| [Power](../wiki/Logic-Types#Power)                                   | bool  | 0 | | ✔ | ❌ |
| [Open](../wiki/Logic-Types#Open)                                     | bool  | 0| 1          | ✔    | ✔    |
| [Error](../wiki/Logic-Types#Error)                                   | bool  | 0 | 1 | ✔ | ❌ |
| [Lock](../wiki/Logic-Types#Lock)                                     | bool  | 0| 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                               | int   | 0 | 10 | ✔ | ✔ |
| [Maximum](../wiki/Logic-Types#Maximum)                               | int   | 10| 10| ✔ | ❌ |
| [Ratio](../wiki/Logic-Types#Ratio)                                   | float | 0 | 1 | ✔ | ❌ |
| [On](../wiki/Logic-Types#on)                                         | bool  | 0 | 1 | ✔ | ✔ |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int   | -1 | 10 | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int   | -1798420047 | -1798420047 | ✔ | ❌ | 

---------------------------------------------------------------------------------------------------------------------------------

## Structure (Liquid Umbilical Female)
| Liquid Umbilical Female| ||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
| Prefab Hash| 1734723642
| Prefab Name| StructureUmbilicalFemale
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type  | Min | Max | Read | Write |
| -------------------------------------------------------------------- | ----- | --- | --- | --- | --- | 
| [Setting](../wiki/Logic-Types#Setting)                               | int   | 0 | 10 | ✔ | ✔ |
| [Maximum](../wiki/Logic-Types#Maximum)                               | int   | 10| 10| ✔ | ❌ |
| [Ratio](../wiki/Logic-Types#Ratio)                                   | float | 0 | 1 | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int   | 1734723642 | 1734723642 | ✔ | ❌ | 

---------------------------------------------------------------------------------------------------------------------------------

## Structure (Power Umbilical Male)
| Power Umbilical Male |||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
| Prefab Hash| 1529453938
| Prefab Name| StructureUmbilicalMale
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |
| -------------------------------------------------------------------- | ---- | --- | --- | --- | --- | 
| [Power](../wiki/Logic-Types#Power)                                   | bool | 0 | | ✔ | ❌ |
| [Open](../wiki/Logic-Types#Open)                                     | bool | 0 | 1          | ✔    | ✔    |
| [Error](../wiki/Logic-Types#Error)                                   | bool | 0 | 1 | ✔ | ❌ |
| [Lock](../wiki/Logic-Types#Lock)                                     | bool | 0 | 1          | ✔    | ✔    |
| [On](../wiki/Logic-Types#on)                                         | bool | 0 | 1 | ✔ | ✔ |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int  | 0 |  | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int  | 1529453938 | 1529453938 | ✔ | ❌ | 

---------------------------------------------------------------------------------------------------------------------------------

## Structure (Power Umbilical Female)
| Power Umbilical Female| ||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
| Prefab Hash| 101488029
| Prefab Name| StructureUmbilicalFemale
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type  | Min | Max | Read | Write |
| -------------------------------------------------------------------- | ----- | --- | --- | --- | --- | 
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int   | 101488029 | 101488029 | ✔ | ❌ | 

---------------------------------------------------------------------------------------------------------------------------------

## Structure (Chute Umbilical Male)
| Chute Umbilical Male |||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
| Prefab Hash| -958884053
| Prefab Name| StructureUmbilicalMale
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type  | Min | Max | Read | Write |
| -------------------------------------------------------------------- | ----- | --- | --- | --- | --- | 
| [Power](../wiki/Logic-Types#Power)                                   | bool  | 0 | | ✔ | ❌ |
| [Open](../wiki/Logic-Types#Open)                                     | bool  | 0| 1          | ✔    | ✔    |
| [Error](../wiki/Logic-Types#Error)                                   | bool  | 0 | 1 | ✔ | ❌ |
| [Lock](../wiki/Logic-Types#Lock)                                     | bool  | 0| 1          | ✔    | ✔    |
| [On](../wiki/Logic-Types#on)                                         | bool  | 0 | 1 | ✔ | ✔ |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int   | -1 |  | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int   | -958884053 | -958884053 | ✔ | ❌ | 

---------------------------------------------------------------------------------------------------------------------------------

## Structure (Chute Umbilical Female)
| Chute Umbilical Female| ||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
| Prefab Hash| -1918892177
| Prefab Name| StructureUmbilicalFemale
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type  | Min | Max | Read | Write |
| -------------------------------------------------------------------- | ----- | --- | --- | --- | --- | 
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int   | -1918892177 | -1918892177 | ✔ | ❌ | 

---------------------------------------------------------------------------------------------------------------------------------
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
|Rocket Avionics| ||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|Prefab Hash| 808389066
|Prefab Name| 
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |
| -------------------------------------------------------------------- | --- | --- | --- | --- | --- |  
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int| 808389066| 808389066| ✔ | ❌ |
| Progress                                                             | | | | ✔ | ❌ |
| DestinationID                                                        | int| | | ✔ | ✔ |
| Speed                                                                | | | | ✔ | ❌ |

---------------------------------------------------------------------------------------------------------------------------------

### Structure (Rocket Downlink).
* Placed inside the fuselage.

|Rocket Downlink| ||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|Prefab Hash| 876108549
|Prefab Name| 
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |
| -------------------------------------------------------------------- | --- | --- | --- | --- | --- |  
| [Power](../wiki/Logic-Types#power)                                   | bool |0 | | ✔ | ❌ |
| Error                                                                | bool | 0 | 1 | ✔ | ❌ |
| [On](../wiki/Logic-Types#on)                                         | bool | 0 | 1 | ✔ | ✔ |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int | -1 | 50| ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int| 876108549| 876108549| ✔ | ❌ |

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

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |
| -------------------------------------------------------------------- | --- | --- | --- | --- | --- |  
| [Power](../wiki/Logic-Types#power)                                   | bool |0 | | ✔ | ❌ |
| Error                                                                | bool | 0 | 1 | ✔ | ❌ |
| [On](../wiki/Logic-Types#on)                                         | bool | 0 | 1 | ✔ | ✔ |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int | -1 | 50| ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int| 546002924| 546002924| ✔ | ❌ |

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
|Charge| 900,000J

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |
| -------------------------------------------------------------------- | --- | --- | --- | --- | --- |  
| Charge                                                               | float | 0 | 900,000 | ✔ | ❌ |
| Maximum                                                              | int | 900,000| 900,000| ✔ | ❌ |
| Ratio                                                                | float | 0 | 1 | ✔ | ❌ |
| PowerPotential                                                       | float | 0 | | ✔ | ❌ |
| PowerActual                                                          | float |0 | | ✔ | ❌ |
| [On](../wiki/Logic-Types#on)                                         | bool | 0 | 1 | ✔ | ✔ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int| -2123455080| -2123455080| ✔ | ❌ |

---------------------------------------------------------------------------------------------------------------------------------

## Tanks

---------------------------------------------------------------------------------------------------------------------------------

### Structure (Tank1)
|Structure Spherical Tank| ||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|Prefab Hash| -947062903
|Prefab Name| 
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |
|____________ **Internal** ____________| ____________ |____________
| Volume | 125 l |
| Max Pressure |  |
| Convection | 
| Radiation | 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |
| -------------------------------------------------------------------- | --- | --- | --- | --- | --- | 
| Pressure                                                             | float | 0 |  | ✔ | ❌ |
| Temperature                                                          | float | 0 |  | ✔ | ❌ |
| Setting                                                              | int | 0 | 100 | ✔ | ✔ |
| RatioOxygen                                                          | float | 0 | 1 | ✔ | ❌ |
| RatioCarbonDioxide                                                   | float | 0 | 1 | ✔ | ❌ |
| RatioNitrogen                                                        | float | 0 | 1 | ✔ | ❌ |
| RatioPollutant                                                       | float | 0 | 1 | ✔ | ❌ |
| RatioVolatiles                                                       | float | 0 | 1 | ✔ | ❌ |
| RatioWater                                                           | float | 0 | 1 | ✔ | ❌ |
| Maximum                                                              | int | 100| 100| ✔ | ❌ |
| Ratio                                                                | float | 0 | 1 | ✔ | ❌ |
| TotalMoles                                                           | float | 0 |  | ✔ | ❌ |
| Volume                                                               | int | 125| 125| ✔ | ❌ |
| RatioNitrousOxide                                                    | float | 0 | 1 | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int| -947062903| -947062903| ✔ | ❌ |
| Combustion                                                           | bool | 0 | 1 | ✔ | ❌ |
| RatioLiquidNitrogen                                                  | float | 0 | 1 | ✔ | ❌ |
| VolumeOfLiquid                                                       | float | 0 |  | ✔ | ❌ |
| RatioLiquidOxygen                                                    | float | 0 | 1 | ✔ | ❌ |
| RatioLiquidVolatiles                                                 | float | 0 | 1 | ✔ | ❌ |
| RatioSteam                                                           | float | 0 | 1 | ✔ | ❌ |
| RatioLiquidCarbonDioxide                                             | float | 0 | 1 | ✔ | ❌ |
| RatioLiquidPollutant                                                 | float | 0 | 1 | ✔ | ❌ |
| RatioLiquidNitrousOxide                                              | float | 0 | 1 | ✔ | ❌ |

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

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |
| -------------------------------------------------------------------- | --- | --- | --- | --- | --- |  
| Pressure                                                             | float | 0 |  | ✔ | ❌ |
| Temperature                                                          | float | 0 |  | ✔ | ❌ |
| Setting                                                              | int | 0 | 100 | ✔ | ✔ |
| RatioOxygen                                                          | float | 0 | 1 | ✔ | ❌ |
| RatioCarbonDioxide                                                   | float | 0 | 1 | ✔ | ❌ |
| RatioNitrogen                                                        | float | 0 | 1 | ✔ | ❌ |
| RatioPollutant                                                       | float | 0 | 1 | ✔ | ❌ |
| RatioVolatiles                                                       | float | 0 | 1 | ✔ | ❌ |
| RatioWater                                                           | float | 0 | 1 | ✔ | ❌ |
| Maximum                                                              | int | 100| 100| ✔ | ❌ |
| Ratio                                                                | float | 0 | 1 | ✔ | ❌ |
| TotalMoles                                                           | float | 0 |  | ✔ | ❌ |
| Volume                                                               | int | 250| 250| ✔ | ❌ |
| RatioNitrousOxide                                                    | float | 0 | 1 | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int| 1063087964| 1063087964| ✔ | ❌ |
| Combustion                                                           | bool | 0 | 1 | ✔ | ❌ |
| RatioLiquidNitrogen                                                  | float | 0 | 1 | ✔ | ❌ |
| VolumeOfLiquid                                                       | float | 0 |  | ✔ | ❌ |
| RatioLiquidOxygen                                                    | float | 0 | 1 | ✔ | ❌ |
| RatioLiquidVolatiles                                                 | float | 0 | 1 | ✔ | ❌ |
| RatioSteam                                                           | float | 0 | 1 | ✔ | ❌ |
| RatioLiquidCarbonDioxide                                             | float | 0 | 1 | ✔ | ❌ |
| RatioLiquidPollutant                                                 | float | 0 | 1 | ✔ | ❌ |
| RatioLiquidNitrousOxide                                              | float | 0 | 1 | ✔ | ❌ |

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
| Power Use | 200W | 200W 
| Heat Generation | | 
|________ **Rocket Engine** ________| ____ **Min** ____ | ____ **Max** ____
| Thrust | ~6kN| ~30kN
| Specific Impulse | | 230s 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |
| -------------------------------------------------------------------- | --- | --- | --- | --- | --- | 
| Power                                                                | bool |0 | | ✔ | ❌ |
| Error                                                                | bool | 0 | 1 | ✔ | ❌ |
| Pressure                                                             | float | 0 |  | ✔ | ❌ |
| Temperature                                                          | float | 0 |  | ✔ | ❌ |
| Setting                                                              | int | 0 | 100 | ✔ | ✔ |
| RatioOxygen                                                          | float | 0 | 1 | ✔ | ❌ |
| RatioCarbonDioxide                                                   | float | 0 | 1 | ✔ | ❌ |
| RatioNitrogen                                                        | float | 0 | 1 | ✔ | ❌ |
| RatioPollutant                                                       | float | 0 | 1 | ✔ | ❌ |
| RatioVolatiles                                                       | float | 0 | 1 | ✔ | ❌ |
| RatioWater                                                           | float | 0 | 1 | ✔ | ❌ |
| Maximum                                                              | int | 100| 100| ✔ | ❌ |
| Ratio                                                                | float | 0 | 1 | ✔ | ❌ |
| [On](../wiki/Logic-Types#on)                                         | bool | 0 | 1 | ✔ | ✔ |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int | -1 | 200 | ✔ | ❌ |
| TotalMoles                                                           | float | 0 |  | ✔ | ❌ |
| RatioNitrousOxide                                                    | float | 0 | 1 | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int| -1748149715| -1748149715| ✔ | ❌ | 
| Combustion                                                           | bool | 0 | 1 | ✔ | ❌ |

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
| Power Use               
| Heat Generation  
|________ **Rocket Engine** ________| ____ **Min** ____ | ____ **Max** ____
| Thrust | ~6kN| ~30kN
| Specific Impulse | | 230s 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |
| -------------------------------------------------------------------- | --- | --- | --- | --- | --- | 
| Power                                                                | bool |0 | | ✔ | ❌ |
| Error                                                                | bool | 0 | 1 | ✔ | ❌ |
| Pressure                                                             | float | 0 |  | ✔ | ❌ |
| Temperature                                                          | float | 0 |  | ✔ | ❌ |
| Setting                                                              | int | 0 | 100 | ✔ | ✔ |
| RatioOxygen                                                          | float | 0 | 1 | ✔ | ❌ |
| RatioCarbonDioxide                                                   | float | 0 | 1 | ✔ | ❌ |
| RatioNitrogen                                                        | float | 0 | 1 | ✔ | ❌ |
| RatioPollutant                                                       | float | 0 | 1 | ✔ | ❌ |
| RatioVolatiles                                                       | float | 0 | 1 | ✔ | ❌ |
| RatioWater                                                           | float | 0 | 1 | ✔ | ❌ |
| Maximum                                                              | int | 100| 100| ✔ | ❌ |
| Ratio                                                                | float | 0 | 1 | ✔ | ❌ |
| [On](../wiki/Logic-Types#on)                                         | bool | 0 | 1 | ✔ | ✔ |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int | -1 | 200 | ✔ | ❌ |
| TotalMoles                                                           | float | 0 |  | ✔ | ❌ |
| RatioNitrousOxide                                                    | float | 0 | 1 | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int| 1122161317| 1122161317| ✔ | ❌ | 
| Combustion                                                           | bool | 0 | 1 | ✔ | ❌ |

---------------------------------------------------------------------------------------------------------------------------------

# Launch Pad

---------------------------------------------------------------------------------------------------------------------------------

## Structure (Gas Umbilical Male)
| Gas Umbilical Male |||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|Prefab Hash| -1814939203
|Prefab Name| StructureUmbilicalMale
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |
| -------------------------------------------------------------------- | --- | --- | --- | --- | --- | 
| Power                                                                | bool |0 | | ✔ | ❌ |
| Open                                                                 | bool   | 0| 1          | ✔    | ✔    |
| Error                                                                | bool | 0 | 1 | ✔ | ❌ |
| Lock                                                                 | bool   | 0| 1          | ✔    | ✔    |
| Setting                                                              | int | 0 | 10 | ✔ | ✔ |
| Maximum                                                              | int | 10| 10| ✔ | ❌ |
| Ratio                                                                | float | 0 | 1 | ✔ | ❌ |
| [On](../wiki/Logic-Types#on)                                         | bool | 0 | 1 | ✔ | ✔ |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int | -1 | 10 | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int| -1814939203 | -1814939203 | ✔ | ❌ | 

---------------------------------------------------------------------------------------------------------------------------------

## Structure (Gas Umbilical Female)
| Gas Umbilical Female| ||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|Prefab Hash| -1680477930
|Prefab Name| StructureUmbilicalFemale
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |
| -------------------------------------------------------------------- | --- | --- | --- | --- | --- | 
| Setting                                                              | int | 0 | 10 | ✔ | ✔ |
| Maximum                                                              | int | 10| 10| ✔ | ❌ |
| Ratio                                                                | float | 0 | 1 | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int| -1680477930 | -1680477930 | ✔ | ❌ | 

---------------------------------------------------------------------------------------------------------------------------------

## Structure (Liquid Umbilical Male)
| Liquid Umbilical Male |||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|Prefab Hash| -1798420047
|Prefab Name| StructureUmbilicalMale
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |
| -------------------------------------------------------------------- | --- | --- | --- | --- | --- | 
| Power                                                                | bool |0 | | ✔ | ❌ |
| Open                                                                 | bool   | 0| 1          | ✔    | ✔    |
| Error                                                                | bool | 0 | 1 | ✔ | ❌ |
| Lock                                                                 | bool   | 0| 1          | ✔    | ✔    |
| Setting                                                              | int | 0 | 10 | ✔ | ✔ |
| Maximum                                                              | int | 10| 10| ✔ | ❌ |
| Ratio                                                                | float | 0 | 1 | ✔ | ❌ |
| [On](../wiki/Logic-Types#on)                                         | bool | 0 | 1 | ✔ | ✔ |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int | -1 | 10 | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int| -1798420047 | -1798420047 | ✔ | ❌ | 

---------------------------------------------------------------------------------------------------------------------------------

## Structure (Liquid Umbilical Female)
| Liquid Umbilical Female| ||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|Prefab Hash| 1734723642
|Prefab Name| StructureUmbilicalFemale
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |
| -------------------------------------------------------------------- | --- | --- | --- | --- | --- | 
| Setting                                                              | int | 0 | 10 | ✔ | ✔ |
| Maximum                                                              | int | 10| 10| ✔ | ❌ |
| Ratio                                                                | float | 0 | 1 | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int| 1734723642 | 1734723642 | ✔ | ❌ | 

---------------------------------------------------------------------------------------------------------------------------------

## Structure (Power Umbilical Male)
| Power Umbilical Male |||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|Prefab Hash| 1529453938
|Prefab Name| StructureUmbilicalMale
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |
| -------------------------------------------------------------------- | --- | --- | --- | --- | --- | 
| Power                                                                | bool |0 | | ✔ | ❌ |
| Open                                                                 | bool   | 0| 1          | ✔    | ✔    |
| Error                                                                | bool | 0 | 1 | ✔ | ❌ |
| Lock                                                                 | bool   | 0| 1          | ✔    | ✔    |
| [On](../wiki/Logic-Types#on)                                         | bool | 0 | 1 | ✔ | ✔ |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int | 0 |  | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int| 1529453938 | 1529453938 | ✔ | ❌ | 

---------------------------------------------------------------------------------------------------------------------------------

## Structure (Power Umbilical Female)
| Power Umbilical Female| ||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|Prefab Hash| 101488029
|Prefab Name| StructureUmbilicalFemale
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |
| -------------------------------------------------------------------- | --- | --- | --- | --- | --- | 
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int| 101488029 | 101488029 | ✔ | ❌ | 

---------------------------------------------------------------------------------------------------------------------------------

## Structure (Chute Umbilical Male)
| Chute Umbilical Male |||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|Prefab Hash| -958884053
|Prefab Name| StructureUmbilicalMale
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |
| -------------------------------------------------------------------- | --- | --- | --- | --- | --- | 
| Power                                                                | bool |0 | | ✔ | ❌ |
| Open                                                                 | bool   | 0| 1          | ✔    | ✔    |
| Error                                                                | bool | 0 | 1 | ✔ | ❌ |
| Lock                                                                 | bool   | 0| 1          | ✔    | ✔    |
| [On](../wiki/Logic-Types#on)                                         | bool | 0 | 1 | ✔ | ✔ |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int | -1 |  | ✔ | ❌ |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int| -958884053 | -958884053 | ✔ | ❌ | 

---------------------------------------------------------------------------------------------------------------------------------

## Structure (Chute Umbilical Female)
| Chute Umbilical Female| ||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ____________ | ____________
| Paintable | ✔ |
|Prefab Hash| -1918892177
|Prefab Name| StructureUmbilicalFemale
|____________ **Durability** ____________| ____________ | ____________
| Flashpoint Temperature |  |
| [Autoignition](../wiki/Autoignition) Temperature |  |

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type | Min | Max | Read | Write |
| -------------------------------------------------------------------- | --- | --- | --- | --- | --- | 
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int| -1918892177 | -1918892177 | ✔ | ❌ | 

---------------------------------------------------------------------------------------------------------------------------------
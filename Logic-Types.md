* [Home](../wiki)
* [Logic Devices](../wiki/Logic-Devices)
* [Item Classes](../wiki/Item-Classes)
* Logic Types
  * []()<details><summary>[Device Logic Variables](#device-logic-variables)</summary>  
    * []()<details><summary>Common Variables</summary>    
      * [Power](#Power)
      * [Open](#Open)
      * [Mode](#Mode) 
      * [Error](#Error)   
      * [Activate](#Activate)   
      * [Lock](#Lock)   
      * [Setting](#Setting)   
      * [Maximum](#Maximum)   
      * [Ratio](#Ratio)   
      * [On](#On)   
      * [PrefabHash](#PrefabHash)   
      * [ReferenceId](#ReferenceId)   
    * []()<details><summary>Atmospherics Related Variables</summary>    
      * [Pressure](#Pressure)
      * [Temperature](#Temperature)
      * [PressureExternal](#PressureExternal) 
      * [RatioOxygen](#RatioOxygen) 
      * [RatioCarbonDioxide](#RatioCarbonDioxide) 
      * [RatioNitrogen](#RatioNitrogen) 
      * [RatioPollutant](#RatioPollutant) 
      * [RatioVolatiles](#RatioVolatiles) 
      * [RatioWater](#RatioWater) 
      * [PressureInternal](#PressureInternal) 
      * [Volume](#Volume) 
      * [TemperatureExternal](#TemperatureExternal) 
      * [TotalMoles](#TotalMoles) 
      * [RatioNitrousOxide](#RatioNitrousOxide) 
      * [Combustion](#Combustion) 
      * [RatioLiquidNitrogen](#RatioLiquidNitrogen) 
      * [VolumeOfLiquid](#VolumeOfLiquid) 
      * [RatioLiquidOxygen](#RatioLiquidOxygen) 
      * [RatioLiquidVolatiles](#RatioLiquidVolatiles) 
      * [RatioSteam](#RatioSteam) 
      * [RatioLiquidCarbonDioxide](#RatioLiquidCarbonDioxide) 
      * [RatioLiquidPollutant](#RatioLiquidPollutant) 
      * [RatioLiquidNitrousOxide](#RatioLiquidNitrousOxide) 
    * []()<details><summary>Suit Related Variables</summary>    
      * [PressureSetting](#PressureSetting)
      * [TemperatureSetting](#TemperatureSetting)
      * [Filtration](#Filtration) 
      * [AirRelease](#AirRelease) 
    * []()<details><summary>Trade Related Variables</summary>    
      * [SignalStrength](#SignalStrength)
      * [SignalID](#SignalID)
      * [InterrogationProgress](#InterrogationProgress) 
      * [TargetPadIndex](#TargetPadIndex)
      * [SizeX](#SizeX)
      * [SizeZ](#SizeZ)
      * [MinimumWattsToContact](#MinimumWattsToContact)
      * [WattsReachingContact](#WattsReachingContact)
      * [ContactTypeId](#ContactTypeId)
    * []()<details><summary>Power Related Variables</summary>    
      * [Power](#Power)
      * [Charge](#Charge)
      * [PowerPotential](#PowerPotential)
      * [PowerActual](#PowerActual)
      * [PowerRequired](#PowerRequired)
      * [RequiredPower](#RequiredPower)
      * [PowerGeneration](#PowerGeneration)
    * []()<details><summary>Logistics Related Variables</summary>    
      * [ClearMemory](#ClearMemory)
      * [ExportCount](#ExportCount)
      * [ImportCount](#ImportCount)
  * []()<details><summary>[Slot Logic Variables](#slot-logic-variables)</summary>  
    * []()<details><summary>Common Slot Variables</summary>    
      * [Occupied](#Occupied)
      * [OccupantHash](#OccupantHash)
      * [Quantity](#Quantity-1)
      * [Damage](#Damage)
      * [Class](#Class)
      * [MaxQuantity](#MaxQuantity)
      * [SortingClass](#SortingClass)
    * []()<details><summary>Plant Related Variables</summary>     
      * [Efficiency](#Efficiency)
      * [Health](#Health)
      * [Growth](#Growth)
      * [Mature](#Mature)
      * [Seeding](#Seeding)

----------------------------------------------------------------------------------------------------------------

# Device Logic Variables

## Power
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔   | ❌    |
* True (1) if device [on](#On) and has power.

## Open
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ✔    |
* 1 = Open
* 0 = Closed

## Mode
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    | ✔    |
* Mode is always device specific.

## Error
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ❌   |
* True if missing a required connection.
* True if integrated [IC](../wiki/Programmable-Chips#programmable-chips) is in an error state.

## Pressure
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ❌   |
* Pressure in [kPa]().

## Temperature
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ❌   |
* Temperature in [Kelvin]().

## PressureExternal
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ❌   |
* Pressure in kPa.

## Activate
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
|        |            |            |      |       |
* Device specific.

## Lock
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ✔    |
* Disables some or all user inputs when true.
* 0 = Unlocked
* 1 = Locked

## Charge
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |
* Electric charge in [Joules]().

## Horizontal
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    |      |
* Horizontal angle in degrees.

## Vertical
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    |      |
* Vertical angle in degrees.

## Setting
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | 0          | 100        | ✔    | ✔    |
* Normally unused by the device itself.
  * Some devices use [Setting](#Setting) for some variable, like pump speed.

## Reagents
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
|        | 0          |            | ✔    | ❌   |

## RatioOxygen
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Molar ratio.

## RatioCarbonDioxide
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Molar ratio.

## RatioNitrogen
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Molar ratio.

## RatioPollutant
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Molar ratio.

## RatioVolatiles
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Molar ratio.

## RatioWater
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Molar ratio.

## PressureInternal
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ❌   |
* Pressure in kPa.

## Maximum
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | 100        | 100        | ✔    | ❌   |
* Maximum value of [Setting](#setting).

## Ratio
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Ratio of [Setting](#setting).

## Quantity
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
|        |            |            | ✔    |      |

## PowerPotential
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |

## PowerActual
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |
* How much power is being consumed per tick [(Watts)]().

## PowerRequired
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ❌   |
* How much power the network needs.
* Not to be confused with [RequiredPower](#RequiredPower)

## On
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ✔    |
* Turns the device on or off.
  * 0 = Off
  * 1 = On

## Volume
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | 1          | 100        | ✔    | ✔    |
* Sound volume of a speaker. (1% - 100%)
  * Sometimes used to show internal volume of devices, in [liters]().

## PressureSetting
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ✔    |
* Pressure in [kPa]().

## TemperatureSetting
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ✔    |
* Temperature in [Kelvin]().

## TemperatureExternal
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ❌   |
* Temperature in [Kelvin]().

## Filtration
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ✔    |
* [Suit filtration](../wiki/Suits#hardsuit) On / Off.
  * 0 = Off
  * 1 = On

## AirRelease
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ✔    |
* [Suit air release](../wiki/Suits#hardsuit) On / Off.
  * 0 = Off
  * 1 = On

## RequiredPower
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | -1         |            | ✔    | ❌   |
* Shows -1 if power connection is missing.
* Shows how much power the device uses.
* Sometimes not accurate for monitoring actual power usage.

## PowerGeneration
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ❌   |
* Shows how much power the device is generating, in [watts]().

## Color
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | 0          | 11         | ✔    | ✔    |
* See [Color](../wiki/Stationeers-MIPS#color) constants.

## Idle
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ❌   |
* True if the device is not doing anything.
* False if the device is moving, or processing.

## ElevatorSpeed
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 1.5        | 20         | ✔    | ✔    |
* The desired speed of the elevator carriage.
* Recommended to change from default value to the fastest possible.
* All elevator pieces share the same value.
  * This means writing to one changes them all.

## ElevatorLevel
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | -1         |            | ✔    | ✔    |
* Shows the floor the carriage is on.
  * Value of -1 means the carriage is missing.
* Writing to the value will move the carriage to that floor.

## PositionX
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |
* World coordinate.

## PositionY
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |
* World coordinate.

## PositionZ
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |
* World coordinate.

## VelocityMagnitude
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
|        |            |            | ✔    | ❌   |

## VelocityRelativeX
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |

## VelocityRelativeY
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |

## VelocityRelativeZ
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |

## RecipeHash
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    | ✔    |
* The RecipeHash is the same as the [PrefabHash](#PrefabHash) of the target item.

## CompletionRatio
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Crafting progress of the machine (0% - 100%).

## RequestHash
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    | ✔    |

## ClearMemory
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ❌   | ✔    |
* Writing to ClearMemory resets [ExportCount](#ExportCount) and [ImportCount](#ImportCount) back to 0.

## ExportCount
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    |      |
* How many stacks the machine has exported.

## ImportCount
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    |      |
* How many stacks the machine has imported.

## Plant
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ❌   | ✔    |
* Used to tell the [harvie](../wiki/Hydroponics#structure-harvie) to plant a seed into a [tray](../wiki/Hydroponics#kit-hydroponics-tray).

## Harvest
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ❌   | ✔    |
* Used to tell the [harvie](../wiki/Hydroponics#structure-harvie) to harvest from a [tray](../wiki/Hydroponics#kit-hydroponics-tray).

## TotalMoles
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ❌   |
* The amount of gas, given in [moles]().

## RatioNitrousOxide
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Molar ratio.

## PrefabHash
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    | ❌   |
* Unique for each device, item and structure type.
  * Not to be confused with [ReferenceId](#referenceid).

## SettingInput
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
|        |            |            | ✔    | ✔    |

## SettingOutput
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
|        |            |            | ✔    | ✔    |

## Combustion
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ❌   |
* True if [combustion]() is happening.

## RatioLiquidNitrogen
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Molar ratio.

## VolumeOfLiquid
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ❌   |
* Volume of liquid in liters.

## RatioLiquidOxygen
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Molar ratio.

## RatioLiquidVolatiles
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Molar ratio.

## RatioSteam
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Molar ratio.

## RatioLiquidCarbonDioxide
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Molar ratio.

## RatioLiquidPollutant
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Molar ratio.

## RatioLiquidNitrousOxide
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Molar ratio.

## SignalStrength
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | -1         |            | ✔    | ❌   |
* Signal strength given in [degrees]() of error.
  * -1 = Contact has not been [resolved]() or no contact.
  * 0 = Perfectly aimed at contact.

## SignalID
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    | ❌   |
* The identifier of a contact.
* Not to be confused with [ContactTypeId](#ContactTypeId).

## InterrogationProgress
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | -1         | 1          | ✔    | ❌   |
* The interrogation progress of a contact.
  * -1 = No contact.
  * 0 = Hasn't been [interrogated]().
  * 1 = [Interrogation]() done.

## TargetPadIndex
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    | ✔    |
* The id of a target [landing pad]().
* 0 = No pad selected.

## SizeX
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | -1         | 9          | ✔    | ❌   |
* Size of a trader ship.
* -1 = No contact.

## SizeZ
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | -1         | 9          | ✔    | ❌   |
* Size of a trader ship.
* -1 = No contact.

## MinimumWattsToContact
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | -1         |            | ✔    | ❌   |
* Minimum power needed to start [interrogating]() a contact.
* -1 = No contact.

## WattsReachingContact
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | -1         |            | ✔    | ❌   |
* How much power is reaching a contact, in [Watts]().
* -1 = No contact.

## ContactTypeId
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    | ❌   |
* See [Trader Types](../wiki/Trading#trader-types) for details.

## SoundAlert
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | 0          | 45         |      | ✔    |
* id of a sound alert.
* See related [constants](../wiki/Stationeers-MIPS#sound).
* []()<details><summary>Show list:</summary>   
  | Constant                     | Value    | Description                             | Length | Looping
  |------------------------------|----------|-----------------------------------------|--------|---------|
  | Sound.None                   | 0        |                                         | NA     | NA
  | Sound.Alarm2                 | 1        |                                         |        | ✔       
  | Sound.Alarm3                 | 2        |                                         |        | ✔
  | Sound.Alarm4                 | 3        |                                         |        | ✔
  | Sound.Alarm5                 | 4        |                                         |        | ✔
  | Sound.Alarm6                 | 5        |                                         |        | ✔
  | Sound.Alarm7                 | 6        |                                         |        | ✔
  | Sound.Music1                 | 7        |                                         |        | ✔
  | Sound.Music2                 | 8        |                                         |        | ✔
  | Sound.Music3                 | 9        |                                         |        | ✔
  | Sound.Alarm8                 | 10       |                                         |        | ✔      
  | Sound.Alarm9                 | 11       |                                         |        | ✔       
  | Sound.Alarm10                | 12       |                                         |        | ✔
  | Sound.Alarm11                | 13       |                                         |        | ✔
  | Sound.Alarm12                | 14       |                                         |        | ✔
  | Sound.Danger                 | 15       |                                         |        |     
  | Sound.Warning                | 16       |                                         |        |     
  | Sound.Alert                  | 17       |                                         |        |     
  | Sound.StormIncoming          | 18       |                                         |        |     
  | Sound.IntruderAlert          | 19       |                                         |        |     
  | Sound.Depressurising         | 20       |                                         |        |     
  | Sound.Pressurising           | 21       |                                         |        |     
  | Sound.AirlockCycling         | 22       |                                         |        |     
  | Sound.PowerLow               | 23       |                                         |        |     
  | Sound.SystemFailure          | 24       |                                         |        |     
  | Sound.Welcome                | 25       |                                         |        |     
  | Sound.MalfunctionDetected    | 26       |                                         |        |     
  | Sound.HaltWhoGoesThere       | 27       |                                         |        |     
  | Sound.FireFireFire           | 28       |                                         |        |     
  | Sound.One                    | 29       |                                         |0.78s   |❌
  | Sound.Two                    | 30       |                                         |0.54s   |❌  
  | Sound.Three                  | 31       |                                         |0.83s   |❌   
  | Sound.Four                   | 32       |                                         |0.82s   |❌        
  | Sound.Five                   | 33       |                                         |0.82s   |❌  
  | Sound.Floor                  | 34       |                                         |0.82s   |❌  
  | Sound.RocketLaunching        | 35       |                                         |1.46s   |❌  
  | Sound.LiftOff                | 36       | "Lift off."                             |0.93s   |❌ 
  | Sound.TraderIncoming         | 37       | "Trader vessel, Incoming."              |2.05s   |❌
  | Sound.TraderLanded           | 38       | "Trader vessel, Landed."                |1.93s   |❌
  | Sound.PressureHigh           | 39       | "Warning, Pressure high."               |1.91s   |❌
  | Sound.PressureLow            | 40       | "Warning, Pressure low."                |2.33s   |❌
  | Sound.TemperatureHigh        | 41       | "Warning, Temperature high."            |2.44s   |❌
  | Sound.TemperatureLow         | 42       | "Warning, Temperature low."             |2.45s   |❌
  | Sound.PollutantsDetected     | 43       | "Warning, Pollutants detected."         |2.43s   |❌
  | Sound.HighCarbonDioxide      | 44       | "Warning, High CO2 levels, detected."   |3.19s   |❌     
  | Sound.Alarm1                 | 45       |                                         |        | ✔

## SolarIrradiance
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
|        | 0          |            |  ✔   | ❌   |
* The amount of heating from sunlight in [Watts]().

## ReferenceId 
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    | ❌   |
* Unique for every structure and item in the world.
  * Not to be confused with [PrefabHash](#PrefabHash).

----------------------------------------------------------------------------------------------------------------

# Slot Logic Variables

## Occupied
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ❌   |
* True if the slot is occupied.
* 0 = Slot empty.
* 1 = Slot occupied.

## OccupantHash
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    | ❌   |
* Gives the [PrefabHash](#PrefabHash) of the item in the slot.
* 0 = Slot is empty.

## Quantity
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | 0          |            | ✔    | ❌   |
* Gives the amount of the item in a slot (stack size).
  * For some items such as [filters]() it gives the durability of the filter from 0 - 100.
* Empty slot will show as 0.

## Damage
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Damage ratio of the item in the slot.
* 0 Is no damage, 1 Is 100% damage.
* Empty slot will show as 0.

## Pressure
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |
* Pressure in [kPa]()

## Temperature
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |
* Temperature in [Kelvin]().

## Charge
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |
* Electric charge in [Joules]().

## ChargeRatio
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Ratio of [Charge](#Charge-1)

## Efficiency
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | -1         | 1          | ✔    | ❌   |
* -1 Slot empty
* Shows plant growth efficiency (0 - 1)

## Health
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | -1         | 1          | ✔    | ❌   |
* -1 Slot empty
* Shows plant health (0 - 1)
  * 1 = 100% health, 0 = 0% health

## Growth
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | -1         | 6          | ✔    | ❌   |
* The growth stage of the plant in the slot
* -1 Slot empty
* 0 Freshly planted, If conditions are okay, will immediately go to stage 1.
* 1 
* 2
* 3 
* 4 Fruiting stage for some plants
* 5 Seeding stage for some plants / fruiting stage for some plants
* 6 Seeding stage for some plants

## Class 
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | 0          | 34         | ✔    | ❌   |
* The [class](../wiki/Item-Classes#item-classes) of the item in the slot.
* Empty slot will show as 0.

## MaxQuantity
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
|        | 0          |            | ✔    | ❌   |
* Shows the maximum stack size of the item in the slot.
* 0 = Empty slot

## Mature
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | -1         | 1          | ✔    | ❌   |
* -1 Slot empty
* 0 Not mature
* 1 in fruiting stage
* 1 In seeding stage

## PrefabHash
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    | ❌   |
* Gives the [PrefabHash](#PrefabHash) of the item in the slot.
* 0 = Slot is empty

## On
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ✔   |
* The on/off state of a device in the slot.
  * 1 = On
  * 0 = Off

## Seeding
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | -1         | 1          | ✔    | ❌   |
* -1 Slot empty or plant not seeding
* 0 In seeding stage with no seeds
* 1 Seeding

## SortingClass 
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | 0          | 7          | ✔    | ❌   |
* The [sorting class](../wiki/Item-Classes#sorting-classes) of the item.
* Empty slot will show as 0.

## FilterType
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | 0          | 8192       | ✔    | ❌   |
* Shows the [GasType](../wiki/Stationeers-MIPS#gastype) of the [filter]().
* Empty slot will show as 0.

----------------------------------------------------------------------------------------------------------------
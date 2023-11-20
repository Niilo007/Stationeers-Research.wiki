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
* Generic variable, check device specific behaviours.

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
* External pressure in [kPa]().

## Activate
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
|        |            |            |      |       |
* Generic variable, check device specific behaviours.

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
* Internal pressure in [kPa]().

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
* Generic variable, check device specific behaviours.

## PowerPotential
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |
* How much potential power the [network]() has.
  * [Generators](../wiki/Generators#generators) and [batteries](../wiki/Station-Batteries#station-batteries) contribute to power potential.

## PowerActual
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |
* How much power is being consumed per tick [(Watts)]().
* Cannot be greater than [PowerPotential](#PowerPotential) or [PowerRequired](#PowerRequired).

## PowerRequired
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ❌   |
* How much power the [network]() needs.
* Can be greater or equal to [PowerActual](#PowerActual).
* Not to be confused with [RequiredPower](#RequiredPower).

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
* Pressure setting in [kPa]().

## TemperatureSetting
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ✔    |
* Temperature setting in [Kelvin]().

## TemperatureExternal
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ❌   |
* External temperature in [Kelvin]().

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
* Usually shows -1 if power connection is missing.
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
| int    | 0          |            | ✔    | ❌   |
* How many stacks the machine has exported.

## ImportCount
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | 0          |            | ✔    | ❌   |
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
* Id of a sound alert to play.
* See related [constants](../wiki/Stationeers-MIPS#sound).
* []()<details><summary>Show detailed list:</summary>   
  | Constant                     | Value    | Description                             | Length | Looping
  |------------------------------|----------|-----------------------------------------|--------|---------|
  | Sound.None                   | 0        |                                         | NA     | NA
  | Sound.Alarm2                 | 1        | Electronic Horn                         |1.38s   | ✔       
  | Sound.Alarm3                 | 2        | Monotone Beeps                          |0.49s   | ✔
  | Sound.Alarm4                 | 3        | Rising Frequencies Beeps                |0.224s  | ✔
  | Sound.Alarm5                 | 4        | Long Echo Beeps                         |7.16s   | ✔
  | Sound.Alarm6                 | 5        | Shriek And Bell                         |1.37s   | ✔
  | Sound.Alarm7                 | 6        | Constant Frequency Beeps                |0.316s  | ✔
  | Sound.Music1                 | 7        | Classical Music                         |4min 41.2s| ✔
  | Sound.Music2                 | 8        | Jazzy Music                             |2min 30s| ✔
  | Sound.Music3                 | 9        | Calm Music                              |1min 55.6s| ✔
  | Sound.Alarm8                 | 10       | Messy Sharp Pulses                      |9.695s  | ✔      
  | Sound.Alarm9                 | 11       | Rising Fast Beeps                       |4.923s  | ✔       
  | Sound.Alarm10                | 12       | Air Raid Klaxon                         |13.331s | ✔
  | Sound.Alarm11                | 13       | Rising Whoops                           |5.265s  | ✔
  | Sound.Alarm12                | 14       | Dial Up Sounds                          |9.452s  | ✔
  | Sound.Danger                 | 15       | "Danger! Danger! Danger!"               |3.103s  |❌   
  | Sound.Warning                | 16       | "Warning! Warning! Warning!"            |2.92s   |❌ 
  | Sound.Alert                  | 17       | "Alert! Alert! Alert!"                  |3.034s  |❌
  | Sound.StormIncoming          | 18       | "Storm, Incoming."                      |2.125s  |❌ 
  | Sound.IntruderAlert          | 19       | "Intruder alert."                       |1.1295s |❌
  | Sound.Depressurising         | 20       | "Depressurising."                       |1.31s   |❌    
  | Sound.Pressurising           | 21       | "Pressurising."                         |1.002s  |❌     
  | Sound.AirlockCycling         | 22       | "Airlock, Cycling."                     |1.892s  |❌    
  | Sound.PowerLow               | 23       | "Power, Low."                           |1.543s  |❌     
  | Sound.SystemFailure          | 24       | "System, Failure."                      |1.858s  |❌
  | Sound.Welcome                | 25       | "Welcome! Enjoy your stay."             |2.86s   |❌    
  | Sound.MalfunctionDetected    | 26       | "Malfunction, Detected."                |2.127s  |❌
  | Sound.HaltWhoGoesThere       | 27       | "Halt, Who goes there."                 |1.4387s |❌   
  | Sound.FireFireFire           | 28       | "Fire! Fire! Fire!"                     |2.396s  |❌   
  | Sound.One                    | 29       | "One."                                  |0.78s   |❌
  | Sound.Two                    | 30       | "Two."                                  |0.54s   |❌  
  | Sound.Three                  | 31       | "Three."                                |0.83s   |❌   
  | Sound.Four                   | 32       | "Four."                                 |0.82s   |❌        
  | Sound.Five                   | 33       | "Five."                                 |0.82s   |❌  
  | Sound.Floor                  | 34       | "Floor."                                |0.82s   |❌  
  | Sound.RocketLaunching        | 35       | "Rocket launching."                     |1.46s   |❌  
  | Sound.LiftOff                | 36       | "Lift off."                             |0.93s   |❌ 
  | Sound.TraderIncoming         | 37       | "Trader vessel, Incoming."              |2.05s   |❌
  | Sound.TraderLanded           | 38       | "Trader vessel, Landed."                |1.93s   |❌
  | Sound.PressureHigh           | 39       | "Warning, Pressure high."               |1.91s   |❌
  | Sound.PressureLow            | 40       | "Warning, Pressure low."                |2.33s   |❌
  | Sound.TemperatureHigh        | 41       | "Warning, Temperature high."            |2.44s   |❌
  | Sound.TemperatureLow         | 42       | "Warning, Temperature low."             |2.45s   |❌
  | Sound.PollutantsDetected     | 43       | "Warning, Pollutants detected."         |2.43s   |❌
  | Sound.HighCarbonDioxide      | 44       | "Warning, High CO2 levels, detected."   |3.19s   |❌     
  | Sound.Alarm1                 | 45       | Resonating Klaxon                       |1.73s   | ✔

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
| Slot Types |
|------------|
|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Gas%20Canister%2070x70.png "Gas Canister")](../wiki/Item-Classes#item-classes)

**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |
* Pressure in [kPa]().

## Temperature
| Slot Types |
|------------|
|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Gas%20Canister%2070x70.png "Gas Canister")](../wiki/Item-Classes#item-classes)

**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |
* Temperature in [Kelvin]().

## Charge
| Slot Types |
|------------|
|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png "Battery")](../wiki/Item-Classes#item-classes)

**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |
* Electric charge in [Joules]().

## ChargeRatio
| Slot Types |
|------------|
|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png "Battery")](../wiki/Item-Classes#item-classes)

**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Ratio of [Charge](#Charge-1).

## Efficiency
| Slot Types |
|------------|
|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png "Plant")](../wiki/Item-Classes#item-classes)

**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | -1         | 1          | ✔    | ❌   |
* -1 Slot empty.
* Shows plant growth efficiency (0 - 1).

## Health
| Slot Types |
|------------|
|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png "Plant")](../wiki/Item-Classes#item-classes)

**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | -1         | 1          | ✔    | ❌   |
* -1 Slot empty.
* Shows plant health (0 - 1).
  * 1 = 100% health, 0 = 0% health.

## Growth
| Slot Types |
|------------|
|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png "Plant")](../wiki/Item-Classes#item-classes)

**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | -1         | 6          | ✔    | ❌   |
* The growth stage of the plant in the slot
* -1 Slot empty.
* 0 Freshly planted, If conditions are okay, will immediately go to stage 1.
* 1 
* 2
* 3 
* 4 Fruiting stage for some plants.
* 5 Seeding stage for some plants / fruiting stage for some plants.
* 6 Seeding stage for some plants.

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
| int    | 0          | 500        | ✔    | ❌   |
* Shows the maximum stack size of the item in the slot.
* 0 = Empty slot.

## Mature
| Slot Types |
|------------|
|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png "Plant")](../wiki/Item-Classes#item-classes)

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
| Slot Types |
|------------|
|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Plant%2070x70.png "Plant")](../wiki/Item-Classes#item-classes)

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
| Slot Types |
|------------|
|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Filter%2070x70.png "Filter")](../wiki/Item-Classes#item-classes)

**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | 0          | 8192       | ✔    | ❌   |
* Shows the [GasType](../wiki/Stationeers-MIPS#gastype) of the [filter]().
* Empty slot will show as 0.

----------------------------------------------------------------------------------------------------------------
* [Home](../wiki)
* [Logic Devices](../wiki/Logic-Devices)
* [Item Classes](../wiki/Item-Classes)
* Logic Types
  * [Device Logic Variables](#device-logic-variables)
  * [Slot Logic Variables](#slot-logic-variables)

----------------------------------------------------------------------------------------------------------------

# Device Logic Variables

## Power
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔   | ❌    |
* True if device [on](#On) and has power

## Open
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ✔    |

## Mode
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    | ✔    |

## Error
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ❌   |
* True if missing a required connection

## Pressure
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ❌   |
* Pressure in kPa

## Temperature
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ❌   |
* Temperature in Kelvin

## PressureExternal
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ❌   |
* Pressure in kPa

## Activate
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
|        |            |            |      |       |

## Lock
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ✔    |
* Disables some or all user inputs when true

## Charge
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |
* Electric charge in Joules

## Horizontal
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    |      |
* Horizontal angle in degrees

## Vertical
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    |      |
* Vertical angle in degrees

## Setting
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | 0          | 100        | ✔    | ✔    |
* Normally unused by the device itself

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

## RatioCarbonDioxide
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |

## RatioNitrogen
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |

## RatioPollutant
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |

## RatioVolatiles
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |

## RatioWater
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |

## PressureInternal
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ❌   |
* Pressure in kPa

## Maximum
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | 100        | 100        | ✔    | ✔    |
* Maximum value of [Setting](##setting)

## Ratio
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Ratio of [Setting](#setting)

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
* How much power is being consumed per tick

## On
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ✔    |
* Turns the device on or off

## Volume
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | 1          | 100        | ✔    | ✔    |
* Sound volume of a speaker
  * Sometimes used for internal volume in liters

## PressureSetting
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ✔    |
* Pressure in kPa

## TemperatureSetting
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ✔    |
* Temperature in Kelvin

## TemperatureExternal
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ❌   |
* Temperature in Kelvin

## Filtration
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ✔    |
* [Suit filtration](../wiki/Suits#hardsuit) On / Off

## AirRelease
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ✔    |
* [Suit air release](../wiki/Suits#hardsuit) On / Off

## RequiredPower
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | -1         |            | ✔    | ❌   |
* Shows -1 if power connection is missing
* Shows how much power the device uses
* Sometimes not accurate for monitoring actual power usage

## PositionX
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |

## PositionY
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |

## PositionZ
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |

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
* The RecipeHash is the [PrefabHash](#PrefabHash) of the target item

## CompletionRatio
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Crafting progress of the machine (0% - 100%)

## ClearMemory
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ❌   | ✔    |
* Writing to ClearMemory resets [ExportCount](#ExportCount) and [ImportCount](#ImportCount) back to 0

## ExportCount
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    |      |
* How many stacks the machine has exported

## ImportCount
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    |      |
* How many stacks the machine has imported

## Plant
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ❌   | ✔    |
* Used to tell the [harvie](../wiki/Hydroponics#structure-harvie) to plant a seed into a [tray](../wiki/Hydroponics#kit-hydroponics-tray)

## Harvest
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ❌   | ✔    |
* Used to tell the [harvie](../wiki/Hydroponics#structure-harvie) to harvest from a [tray](../wiki/Hydroponics#kit-hydroponics-tray)

## TotalMoles
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          |            | ✔    | ❌   |
* The amount of gas given in [moles]()

## RatioNitrousOxide
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |

## PrefabHash
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    | ❌   |
* Unique for each device, item and structure
  * Not to be confused with [ReferenceId](#referenceid)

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
* True if combustion is happening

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
* id of a [sound alert]()
* See related [constants](../wiki/Stationeers-MIPS#sound)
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
* The amount of heating from sunlight in Watts

## ReferenceId 
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    | ❌   |
* Unique for every structure and item in the world
  * Not to be confused with [PrefabHash](#PrefabHash)

----------------------------------------------------------------------------------------------------------------

# Slot Logic Variables

## Occupied
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ❌   |
* True if the slot is occupied

## OccupantHash
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    | ❌   |
* Gives the [PrefabHash](#PrefabHash) of the item in the slot

## Quantity
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    | ❌   |
* Gives the amount of the item in a slot (stack size)
  * For some items such as [filters]() it gives the durability of the filter from 0 - 100

## Damage
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Damage ratio of the item in the slot
* 0 Is no damage, 1 Is 100% damage

## Pressure
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |
* Pressure in kPa

## Temperature
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |
* Temperature in Kelvin

## Charge
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  |            |            | ✔    | ❌   |
* Electric charge in Joules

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
* The [class](../wiki/Item-Classes#item-classes) of the item in the slot

## MaxQuantity
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
|        |            |            | ✔    | ❌   |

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
* Gives the [PrefabHash](#PrefabHash) of the item in the slot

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
* The [sorting class](../wiki/Item-Classes#sorting-classes) of the item

## FilterType
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    | ❌   |

----------------------------------------------------------------------------------------------------------------
* [Home](../wiki)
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

## Lock
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ✔    |
* Disables some or all user inputs when true

## Charge
**Default behaviour**
* Read only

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
* Read only

## PowerActual
**Default behaviour**
* Read only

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

## AirRelease
**Default behaviour**

## RequiredPower
**Default behaviour**
* float
* Read only
* Shows -1 if power connection is missing
* Shows how much power the device uses
* Usually not accurate for monitoring actual power usage

## PositionX
**Default behaviour**
* float
* Read only

## PositionY
**Default behaviour**
* float
* Read only

## PositionZ
**Default behaviour**
* float
* Read only

## VelocityMagnitude
**Default behaviour**
* Read only

## VelocityRelativeX
**Default behaviour**
* Read only

## VelocityRelativeY
**Default behaviour**
* Read only

## VelocityRelativeZ
**Default behaviour**
* Read only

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

## SettingOutput
**Default behaviour**

## Combustion
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ❌   |
* True if combustion is happening

## SoundAlert
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | 0          | 45         |      | ✔    |
* id of a [sound alert]()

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
|        |            |            | ✔    | ❌   |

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
| int    | -1         | 5          | ✔    | ❌   |
* The growth stage of the plant in the slot
* -1 Slot empty
* 1 Stage 1
* 2 Stage 2
* 3 Stage 3 (perennials revert to this stage after harvest)
* 4 Fruiting stage
* 5 Seeding stage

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
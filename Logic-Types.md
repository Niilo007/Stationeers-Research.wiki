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
* True if device on and has power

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

## Vertical
**Default behaviour**

## Setting
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    | 0          | 100        | ✔    | ✔    |
* Normally unused by the device itself

## Reagents
**Default behaviour**
* Read only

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

## PressureExternal
**Default behaviour**

## PressureInternal
**Default behaviour**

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
* Sound volume of a speaker or internal atmosphere volume in liters

## PressureSetting
**Default behaviour**

## TemperatureSetting
**Default behaviour**

## TemperatureExternal
**Default behaviour**
* float
* Read only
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
* int

## CompletionRatio
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |
* Crafting progress (0% - 100%)

## ClearMemory
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ❌   | ✔    |

## ExportCount
**Default behaviour**
* int

## ImportCount
**Default behaviour**
* int

## Plant
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ❌   | ✔    |

## Harvest
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ❌   | ✔    |

## TotalMoles
**Default behaviour**
* float
* Read only

## RatioNitrousOxide
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| float  | 0          | 1          | ✔    | ❌   |

## PrefabHash
**Default behaviour**
* int
* Read only
* Unique for each device and structure

## SettingInput
**Default behaviour**

## SettingOutput
**Default behaviour**

## Combustion
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| bool   | 0          | 1          | ✔    | ❌   |

## SoundAlert
**Default behaviour**
* int
* id of a sound alert

----------------------------------------------------------------------------------------------------------------

# Slot Logic Variables

## Occupied
**Default behaviour**
* bool
* Read only

## OccupantHash
**Default behaviour**
* int
* Read only

## Quantity
**Default behaviour**
* Read only

## Damage
**Default behaviour**
* float
* Read only
* 0 - 1
* 0 Is no damage, 1 Is 100% damage

## Pressure
**Default behaviour**
* float
* Read only
* Pressure in kPa

## Temperature
**Default behaviour**
* float
* Read only
* Temperature in Kelvin

## Charge
**Default behaviour**
* float
* Read only

## ChargeRatio
**Default behaviour**
* float
* Read only
* 0 - 1
* Ratio of [Charge](#Charge-1)

## Efficiency
**Default behaviour**
* float
* Read only
* -1 Slot empty
* Shows plant growth efficiency (0 - 1)

## Health
**Default behaviour**
* float
* Read only
* -1 Slot empty
* Shows plant health (0 - 1)

## Growth
**Default behaviour**
* int
* Read only
* -1 Slot empty
* 1 Stage 1
* 2 Stage 2
* 3 Stage 3 (perennials revert to this stage after harvest)
* 4 Fruiting stage
* 5 Seeding stage

## Class 
**Default behaviour**
* int
* Read only
* 0 - 34
* The [class](../wiki/Item-Classes#item-classes) of the item in the slot

## MaxQuantity
**Default behaviour**
* Read only

## Mature
**Default behaviour**
* int
* Read only
* -1 Slot empty
* 0 Not mature
* 1 in fruiting stage
* 1 In seeding stage

## PrefabHash
**Default behaviour**
| Type   | Min        | Max        | Read | Write | 
| ------ | ---------- | ---------- | ---- | ----- | 
| int    |            |            | ✔    | ❌   |

## Seeding
**Default behaviour**
* int
* Read only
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
* int
* Read only

----------------------------------------------------------------------------------------------------------------
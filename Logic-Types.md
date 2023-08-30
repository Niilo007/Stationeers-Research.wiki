* [Home](../wiki)
* [Device Logic Variables](#device-logic-variables)
* [Slot Logic Variables](#slot-logic-variables)

----------------------------------------------------------------------------------------------------------------

# Device Logic Variables

## Power
**Default behaviour**
* bool
* True if device on and has power

## Open
**Default behaviour**
* bool

## Mode
**Default behaviour**
* int

## Error
**Default behaviour**
* bool
* True if missing a required connection

## Pressure
**Default behaviour**
* float
* Pressure in kPa

## Temperature
**Default behaviour**
* float
* Temperature in Kelvin

## PressureExternal
**Default behaviour**
* float
* Pressure in kPa

## Activate
**Default behaviour**

## Lock
**Default behaviour**
* bool
* Disables some or all user inputs when true

## Charge
**Default behaviour**

## Horizontal
**Default behaviour**

## Vertical
**Default behaviour**

## Setting
**Default behaviour**
* int
* Normally unused by the device itself

## Reagents
**Default behaviour**

## RatioOxygen
**Default behaviour**
* float
* 0 - 1

## RatioCarbonDioxide
**Default behaviour**
* float
* 0 - 1

## RatioNitrogen
**Default behaviour**
* float
* 0 - 1

## RatioPollutant
**Default behaviour**
* float
* 0 - 1

## RatioVolatiles
**Default behaviour**
* float
* 0 - 1

## RatioWater
**Default behaviour**
* float
* 0 - 1

## PressureExternal
**Default behaviour**

## PressureInternal
**Default behaviour**

## Maximum
**Default behaviour**
* int
* Maximum value of [Setting](##setting)

## Ratio
**Default behaviour**
* float
* Ratio of [Setting](#setting)

## PowerPotential
**Default behaviour**

## PowerActual
**Default behaviour**

## On
**Default behaviour**
* bool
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
* Temperature in Kelvin

## Filtration
**Default behaviour**

## AirRelease
**Default behaviour**

## RequiredPower
**Default behaviour**
* float
* Shows -1 if power connection is missing
* Shows how much power the device uses
* Usually not accurate for monitoring actual power usage

## PositionX
**Default behaviour**
* float

## PositionY
**Default behaviour**
* float

## PositionZ
**Default behaviour**
* float

## VelocityMagnitude
**Default behaviour**

## VelocityRelativeX
**Default behaviour**

## VelocityRelativeY
**Default behaviour**

## VelocityRelativeZ
**Default behaviour**

## RecipeHash
**Default behaviour**
* int

## CompletionRatio
**Default behaviour**
* float
* 0 - 1

## ClearMemory
**Default behaviour**
* bool
* Write only

## ExportCount
**Default behaviour**
* int

## ImportCount
**Default behaviour**
* int

## TotalMoles
**Default behaviour**
* float

## RatioNitrousOxide
**Default behaviour**
* float
* 0 - 1

## PrefabHash
**Default behaviour**
* int
* Unique for each device and structure

## SettingInput
**Default behaviour**

## SettingOutput
**Default behaviour**

## Combustion
**Default behaviour**
* bool

## SoundAlert
**Default behaviour**
* int
* id of a sound alert

----------------------------------------------------------------------------------------------------------------

# Slot Logic Variables

## Occupied
**Default behaviour**
* bool

## OccupantHash
**Default behaviour**
* int

## Quantity
**Default behaviour**

## Damage
**Default behaviour**
* float
* 0 Is no damage, 1 Is 100% damage

## Pressure
**Default behaviour**
* float
* Pressure in kPa

## Temperature
**Default behaviour**
* float
* Temperature in Kelvin

## Charge
**Default behaviour**

## ChargeRatio
**Default behaviour**
* Ratio of [Charge](#Charge-1)

## Efficiency
**Default behaviour**
* float
* -1 Slot empty
* Shows plant growth efficiency (0 - 1)

## Health
**Default behaviour**
* float
* -1 Slot empty
* Shows plant health (0 - 1)

## Growth
**Default behaviour**
* int
* -1 Slot empty
* 1 Stage 1
* 2 Stage 2
* 3 Stage 3

## Class 
**Default behaviour**
* int
* 0 - 34
* The [class](../wiki/Item-Classes#item-classes) of the item in the slot

## MaxQuantity
**Default behaviour**

## Mature
**Default behaviour**
* int
* -1 Slot empty
* 0 Not mature

## PrefabHash
**Default behaviour**

## Seeding
**Default behaviour**
* int
* -1 Slot empty or plant not grown

## SortingClass 
**Default behaviour**
* int
* 0 - 7
* The [sorting class](../wiki/Item-Classes#sorting-classes) of the item

## FilterType
**Default behaviour**
* int

----------------------------------------------------------------------------------------------------------------
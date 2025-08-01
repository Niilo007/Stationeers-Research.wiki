* [Home](../wiki)
* Technical Standards
  * [Naming](#naming)
  * [Gas Mixes](#gas-mixes)
  * [Color Coding](#color-coding)
  * [Coding Standards](#coding-standards)
  * [Safety Standards](#safety-standards)
  * [Signs](#signs)

------------------------------------------------------------------------------------------------------------------------------------------

# Naming
| Shortened | Meaning      
| --------- | ----------- 
| GS        | [Gas Sensor](../wiki/Sensors#structure-gas-sensor)
| DS        | [Daylight Sensor](../wiki/Sensors#structure-daylight-sensor)
| OS        | [Occupancy Sensor](../wiki/Sensors#structure-occupancy-sensor)
| MS        | [Motion Sensor](../wiki/Sensors#structure-motion-sensor)
| PS        | [Proximity Sensor](../wiki/Sensors#structure-proximity-sensor)
| TP        | [Trigger Plate](../wiki/Sensors#structure-trigger-plate-small)
| WC        | [Wall Cooler](../wiki/Kit-(Wall-Cooler)#structure-wall-cooler)
| LWC       | Liquid Wall Cooler
| WH        | Wall Heater
| PH        | Pipe Heater
| LPH       | Liquid Pipe Heater
| PA        | Pipe Analyzer
| LPA       | Liquid Pipe Analyzer
| AC        | [Air Conditioner](../wiki/Kit-(Atmospherics)#structure-air-conditioner)
| APC       | [Area Power Control](../wiki/APC#structure-area-power-control)
| AV        | [Active Vent](../wiki/Gas-Vents#structure-active-vent)
| PV        | [Passive Vent](../wiki/Gas-Vents#kit-passive-vent)
| PVV       | [Passive Vent Valve](../wiki/Gas-Vents#kit-passive-vent-valve)
| VP        | [Volume Pump](../wiki/Pumps#structure-volume-pump)    
| TVP       | [Turbo Volume Pump](../wiki/Pumps#structure-turbo-volume-pump---gas)
| LVP       | [Liquid Volume Pump](../wiki/Pumps#structure-liquid-volume-pump)
| LTVP      | [Liquid Turbo Volume Pump](../wiki/Pumps#kit-turbo-volume-pump---liquid)    
| PrV       | [Pressurant Valve](../wiki/Regulators#structure-pressurant-valve) 
| PuV       | [Purge Valve](../wiki/Regulators#structure-purge-valve) 
| PR        | [Pressure Regulator](../wiki/Regulators#structure-pressure-regulator)
| BPR       | [Back Pressure Regulator](../wiki/Regulators#structure-back-pressure-regulator)
| LVR       | [Liquid Volume Regulator](../wiki/Regulators#structure-liquid-volume-regulator)
| LBVR      | [Liquid Back Volume Regulator](../wiki/Regulators#structure-liquid-back-volume-regulator)
| DV        | [Digital Valve](../wiki/Valves#structure-digital-valve)
| LDV       | [Liquid Digital Valve](../wiki/Valves#structure-liquid-digital-valve)
| LR        | [Logic Reader](../wiki/Logic-Devices#structure-logic-reader)
| LW        | [Logic Writer](../wiki/Logic-Devices#structure-logic-writer)
| BW        | [Batch Writer](../wiki/Logic-Devices#structure-batch-writer)
| LMi       | [Logic Mirror](../wiki/Logic-Devices#structure-logic-mirror)
| SR        | [Slot Reader](../wiki/Logic-Devices#structure-slot-reader)
| BR        | [Batch Reader](../wiki/Logic-Devices#structure-batch-reader)
| RR        | [Reagent Reader](../wiki/Logic-Devices#structure-reagent-reader)
| BSR       | [Batch Slot Reader](../wiki/Logic-Devices#structure-batch-slot-reader)
| LWS       | [Logic Writer Switch](../wiki/Logic-Devices#structure-logic-writer-switch)
| LMe       | [Logic Memory](../wiki/Logic-Devices#structure-logic-memory)
| LHG       | [Logic Hash Generator](../wiki/Logic-Devices#structure-logic-hash-generator)

------------------------------------------------------------------------------------------------------------------------------------------

# Gas Mixes
| Mix Name   |  O₂   | N₂    | Vol   | N₂O    |
| ---------- | ----- | ----- | ----- | -------|
| Air        |25%    | 75%   |       |
| Fuel       |33.333%|       |66.666%|
| Nitro Fuel |       |       | 50%   | 50%    |

------------------------------------------------------------------------------------------------------------------------------------------

# Color Coding
|Color|                                                                                          |Wire|Pipe |[Element](https://github.com/Niilo007/Stationeers-Research/wiki/Elements)|Ice|Alloy    |IC10|
| ----|-| ----- | ---| ------| --| -----| ----|
|White|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/White.png)  |    |O₂   |Si     |Oxi|Astroloy |             
|Green|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Green.png)  |    |N₂   |U      |Nit|Hastelloy|    
|Black|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Black.png)  |    |CO₂  |C      |   |Solder   |
|Pink|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Pink.png)    |    |Vol  |       |Vol|
|Yellow|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Yellow.png)|    |     |Au     |   |Electrum |Safety|    
|Blue|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Blue.png)    |    |H₂O  |Co     |Wat|Stellite |
|Grey|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Gray.png)    |    |[Air](#gas-mixes)|Ag||Steel|    
|Red|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Red.png)| |[Fuel](#gas-mixes)|Ni|    
|Brown|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Brown.png)  |    |     |Fe     |        
|Orange|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Orange.png)|    |     |Cu     |   |Inconel  |
|Khaki|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Khaki.png)  |    |X    |
|Purple|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Purple.png)|    |N₂O  |Pb     |   |Waspaloy |

---

# Coding Standards
## Examples
```
alias rVariable r0
define cConstant 273.15
alias dDevice d0
define DDeviceHash -41235624
```
```
alias dDeviceA d0
define DDEVICES -5246257
define cConstant 1.542
alias rDeviceA.Pressure r15
alias rDeviceA.Temperature r14
alias rDEVICES.Pressure r13
alias rDEVICES.Temperature r12
alias rDeviceA.TemperatureC r11

Program.Example.Main:
  brdns dDeviceA 3
    l rDeviceA.Pressure dDeviceA Pressure
    l rDeviceA.Temperature dDeviceA Temperature #__/<-
  lb rDEVICES.Pressure DDEVICES Pressure Average
  lb rDEVICES.Temperature DDEVICES Temperature Average
  yield
j Program.Example.Main 
```

------------------------------------------------------------------------------------------------------------------------------------------

# Safety Standards


## General Safety Standards
### Atmospherics 
* Living spaces must be kept between 0℃-40℃  
* Living spaces should have an atmosphere composed of [air](https://github.com/Niilo007/Stationeers-Research/wiki/Technical-Standards#gas-mixes). 
* Pressure should be 80kPa-120kPa
### Pipe Networks
#### Canister Fillers 
* Canister fillers should have a pressure regulator of some kind.   
* Canister fillers should have a back pressure regulator of some kind to account for thermal expansion of gas.  
##### Incident Report 1:
1. O₂ and N₂ canister fill stations didn't have back pressure regulators or other safety systems.
2. One of the canisters exploded, rupturing the surrounding pipes, and damaging some larger tanks.
3. Volatiles, nitrogen and oxygen pipes ruptured and high pressure gas filled the room.
5. Some time after the first rupture, surrounding walls started to break, releasing the high pressure gas to surrounding rooms.
6. Many seconds after the initial rupture, An outside wall broke, and exposed the high pressure explosive gas mixture to 460℃ Venusian air, instantly igniting the gas mixture.
7. The fire caused a huge pressure and temperature spike in the already high pressure gas, causing more walls to break even faster, and spreading the fire to all rooms connected to the origin point.
### Power Networks
#### Electrical Rooms
* Electrical rooms must have some form of cooling and or ventilation to prevent overheating.   
### Chute Networks


------------------------------------------------------------------------------------------------------------------------------------------

## Rocket Facility Safety
### Fuel Systems
#### Fuel Storage
* Oxidizers and volatiles should be stored in separate tanks.   
* Pre-mixed fuel should not be stored.
  * Small amounts of Pre-mixed fuel may exist in small pipe networks.
#### Rocket Refueling
* The fuel storage of the rocket should be connected to a cryogenic cooler at all times when on the launch pad.
* There must be a way to evacuate the contents of the tanks to a safe location in case of over pressure. 
#### Cryogenic Systems 
* The cryogenic cooler temperature should be monitored and an alarm activated if the temperature rises above 100K (-173.15℃) for any reason.
  * The temperature reading should be taken from the output network.

------------------------------------------------------------------------------------------------------------------------------------------

## Furnace Safety
Furnace Explosion Maximum Affected Area (Might not be the absolute maximum possible)
![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Furnace%20Detonation%20Test.PNG)
### Open Air Furnaces
### Enclosed Furnaces

------------------------------------------------------------------------------------------------------------------------------------------

## Composters
Composter have different safety requirements based on if they are placed outdoors or indoors.
### Open Air Composters
* [Advanced Composters]() should be placed far away from air intakes and exhaust ports.
### Enclosed Composters
* [Advanced Composters]() should be located in a sealed room and accessible via an airlock.
  * The room needs to be pressure regulated to prevent over or under pressure failure.
  <!--* The gas mixture in the room should be 50/50 volatile nitrogen mix-->


------------------------------------------------------------------------------------------------------------------------------------------

# Signs

## Symbols
* These symbols have been or will be assigned a certain meaning when on a [sign]().

|   |Meaning|
|---|---|
Δ
μ
π
Ω
«
»
©
®
™
°
`*`
§
†
‡
•
·
⁞
¡
‼
%
‰
¶
&
µ
±
¤
Đ
đ
**Group L**
ł
Ł
ŀ
Ŀ
ľ
Ľ
|______
$
¢
**Group YT**
Ŷ
ŷ
¥
Ұ<!--ұ-->
Ŧ
ŧ
|______
£
€
ß
@
**Group U**
Ư
ư
Ȗ
ȗ
Ū
ū
Ũ
ũ
Ŭ
ŭ
Ů
ů
Ű
ű
|______
Я
б
**Group O**
õ
Õ
Ô
ô
ō
Ō
ŏ
Ŏ
Ơ
ơ
Ø
ø
Ө
ө
Ф
ф
**Group E**
Æ <!-- Latin -->
æ <!-- Latin -->
Ӕ <!-- Cyrillic -->
ӕ <!-- Cyrillic -->
Œ <!-- Latin -->
œ <!-- Latin -->
**Group X**
Ж
ж
Ӿ
ӿ
Җ
җ
Ӂ
ӂ
Ӝ
ӝ
|______
Є
Þ
÷
Ю
ю
џ
Џ
п
П
**Group H**
Ҥ
ҥ
Ћ
ћ
Њ
њ
ħ
Ħ
|______
Ѵ
ѵ
ҍ
Ҍ
**Group F**
Ѓ
Г
г
ѓ
Ґ
ґ
**Group W**
Ŵ
ŵ
ш
Ш
Щ
щ
|______
Ҏ
**Group K**
Ҝ
ҝ
Ҟ
ҟ
Ҡ
ҡ
|______

------------------------------------------------------------------------------------------------------------------------------------------
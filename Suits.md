* [Home](../wiki)
* [Uniforms](../wiki/Uniforms#Uniforms)
* [Helmets](../wiki/Helmets)
* Suits
  * [Eva Suit](../wiki/Suits#eva-suit)
  * [Hardsuit](../wiki/Suits#hardsuit)
  * [Emergency Eva Suit](../wiki/Suits#emergency-eva-suit)
  * [Marine Armor](../wiki/Suits#marine-armor)

---------------------------------------------------------------------------------------------------------------------

# Eva Suit

> The EVA suit is the basic suit [Stationeers](../wiki/Factions#stationeers) need to survive in the inhospitable environment of space. For more information on EVA suits, consult the [EVA suit]() guide.

* The waste tank can only be filled up to ~4053 kPa, Regardless of the canisters max pressure.
* [](.)<details><summary>Power usage depends on the suit systems.</summary>
  * Filtration uses 10W when on.<br>
  * Air release doesn't use any power.  <br>
  * The [helmet](../wiki/Helmets) light uses 50W when on.
  * AC power use is dynamic with a minimum power consumption of 0W and a maximum of 150W.  <br>

| Eva Suit |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemEvaSuit.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Suit%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 1677018918
| Prefab Name | ItemEvaSuit
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | Suit     | 2
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Clothing | 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 120℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300℃  -->
|____________ **Internal** ____________| ____________| ____________
| Volume                                           | 10 l 
| [Max Pressure](../wiki/Physics#pressure-delta)   |  
| [Convection](../wiki/Physics#thermal-convection) | 0.301
| [Radiation](../wiki/Physics#thermal-radiation)   | 0.301
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 0W                | 160W
| Heat Generation                   |                   | 

| Made In |  [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |[Tool Manufactory T1](../wiki/Fabricators#structure-tool-manufactory) | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory) |
| --- | --- | --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState4.png "Tool Manufactory T1")](../wiki/Fabricators#structure-tool-manufactory)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time                                       | 
| Energy                                     | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 5g | 5g | 5g | 5g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g | 5g | 2g | 2g |

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0  |Air Tank|[Gas Canister](../wiki/Gas-Canisters)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Gas%20Canister%2070x70.png)|| 1  |Waste Tank|[Gas Canister](../wiki/Gas-Canisters)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Gas%20Canister%2070x70.png)
| 2  |Life Support|[Battery](../wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)|| 3  |Filter|Filter| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Filter%2070x70.png)
| 4  |Filter|Filter| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Filter%2070x70.png)|| 5  |Filter|Filter| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Filter%2070x70.png)

---------------------------------------------------------------------------------------------------------------------

# Hardsuit 

* Connects to [Logic Transmitter]().
* Has an external speaker.
* Writing 1 to `Error` causes an audible error noise. 
* The light strip on the front of the suit turns yellow when `Error` is 1.
* The waste tank can only be filled up to ~4053 kPa, Regardless of the canisters max pressure.
* [](.)<details><summary>Power usage depends on the suit systems.</summary>
  * Filtration uses 10W when on.<br>
  * Air release doesn't use any power.  <br>
  * The [helmet](../wiki/Helmets) light uses 50W when on.
  * The [Integrated Circuit](../wiki/Programmable-Chips) uses 2.5W.
  * AC power use is dynamic with a minimum power consumption of 0W and a maximum of 150W.  <br>
    * It uses about 1W - 2W when outside on venus.

| Hardsuit |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemHardSuit.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Suit%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -1758310454
| Prefab Name | ItemHardSuit
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes)                        | Suit     | 2
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Clothing | 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!-- 300℃  -->
|____________ **Internal** ____________| ____________| ____________
| Volume                                           | 10 l 
| [Max Pressure](../wiki/Physics#pressure-delta)   |  
| [Convection](../wiki/Physics#thermal-convection) | 0.071
| [Radiation](../wiki/Physics#thermal-radiation)   | 0.071
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 0W                | 162.5W
| Heat Generation                   |                   | 
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                          | NA
| Sell Price                         | €500.00*

| Made In | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory)|
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time                                  | 
| Energy                                | 
| [Steel](../wiki/Reagents#steel)       | 20g | 5g 
| [Stellite](../wiki/Reagents#stellite) | 2g  | 5g 
| [Astroloy](../wiki/Reagents#astroloy) | 10g | 10g 

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min | Max        | Read | Write | Device Specific Behaviours      |
|----------------------------------------------------------------|-------| ---------- | ---------- | ---- | ----- | ------------------------------- |  
| [Power](../wiki/Logic-Types#Power)                             | bool  | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                             | bool  | 0          | 1          | ✔    | ✔    |
| [Pressure](../wiki/Logic-Types#Pressure)                       | float | 0          |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                 | float | 0          |            | ✔    | ❌   |
| [PressureExternal](../wiki/Logic-Types#PressureExternal)       | float | 0          |            | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#Activate)                       | int   | 0          | 3          | ✔    | ✔    | 2 If oxygen tank missing, 1 If filters or waste tank missing, 0 If both, Else 3.
| [Lock](../wiki/Logic-Types#Lock)                               | bool  | 0          | 1          | ✔    | ✔    |
| [Setting](../wiki/Logic-Types#Setting)                         | int   | 0          | 100        | ✔    | ✔    |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                 | float | 0          | 1          | ✔    | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)   | float | 0          | 1          | ✔    | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)             | float | 0          | 1          | ✔    | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)           | float | 0          | 1          | ✔    | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)           | float | 0          | 1          | ✔    | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                   | float | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                                   | bool  | 0          | 1          | ✔    | ✔    | Suit AC on / off.
| [Volume](../wiki/Logic-Types#Volume)                           | int   | 1          | 100        | ✔    | ✔    | Volume of the integrated speaker. <!--✅Confirmed 2.9.2023✅-->
| [PressureSetting](../wiki/Logic-Types#PressureSetting)         | float | 0          |            | ✔    |  ✔   | 
| [TemperatureSetting](../wiki/Logic-Types#TemperatureSetting)   | float | 0          |            | ✔    |  ✔   | 
| [TemperatureExternal](../wiki/Logic-Types#TemperatureExternal) | float | 0          |            | ✔    | ❌   |
| [Filtration](../wiki/Logic-Types#Filtration)                   | bool  | 0          | 1          | ✔    | ✔    | Suit filtration on / off. 
| [AirRelease](../wiki/Logic-Types#AirRelease)                   | bool  | 0          | 1          | ✔    | ✔    | Suit air on / off. 
| [PositionX](../wiki/Logic-Types#PositionX)                     | float |            |            | ✔    | ❌   |
| [PositionY](../wiki/Logic-Types#PositionY)                     | float |            |            | ✔    | ❌   |
| [PositionZ](../wiki/Logic-Types#PositionZ)                     | float |            |            | ✔    | ❌   |
| [VelocityMagnitude](../wiki/Logic-Types#VelocityMagnitude)     | float | 0          |            | ✔    | ❌   |
| [VelocityRelativeX](../wiki/Logic-Types#VelocityRelativeX)     | float |            |            | ✔    | ❌   |
| [VelocityRelativeY](../wiki/Logic-Types#VelocityRelativeY)     | float |            |            | ✔    | ❌   |
| [VelocityRelativeZ](../wiki/Logic-Types#VelocityRelativeZ)     | float |            |            | ✔    | ❌   |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)     | float | 0          | 1          | ✔    | ❌   |
| [Combustion](../wiki/Logic-Types#Combustion)                   | bool  | 0          | 1          | ✔    | ❌   |
| [SoundAlert](../wiki/Logic-Types#SoundAlert)                   | int   | 0          | 45         | ✔    | ✔    |

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0  |Air Tank|[Gas Canister](../wiki/Gas-Canisters)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Gas%20Canister%2070x70.png)|| 1  |Waste Tank|[Gas Canister](../wiki/Gas-Canisters)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Gas%20Canister%2070x70.png)
| 2  |Life Support|[Battery](../wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)|| 3  |Programmable Chip|[Programmable Chip](../wiki/Programmable-Chips)| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Programmable%20Chip%2070x70.png)
| 4  |Filter|Filter| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Filter%2070x70.png)|| 5  |Filter|Filter| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Filter%2070x70.png)
| 6  |Filter|Filter| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Filter%2070x70.png)|| 7  |Filter|Filter| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Filter%2070x70.png)
 
| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)     | Type   | Min        | Max        | Read | Write | Slots | Device Specific Behaviours |
|-------------------------------------------------------------| ------ | ---------- | ---------- | ---- | ----- |-------|----------------------------|
| [Occupied](../wiki/Logic-Types#Occupied)                    | bool   | 0          | 1          | ✔    | ❌   | 0-7
| [OccupantHash](../wiki/Logic-Types#OccupantHash)            | int    |            |            | ✔    | ❌   | 0-7
| [Quantity](../wiki/Logic-Types#Quantity-1)                  |        | 0          |            | ✔    | ❌   | 0-7
| [Damage](../wiki/Logic-Types#Damage)                        | float  | 0          | 1          | ✔    | ❌   | 0-7
| [Pressure](../wiki/Logic-Types#Pressure-1)                  | float  | 0          |            | ✔    | ❌   | 0,1
| [Temperature](../wiki/Logic-Types#Temperature-1)            | float  | 0          |            | ✔    | ❌   | 0,1
| [Charge](../wiki/Logic-Types#Charge-1)                      | int    | 0          |            | ✔    | ❌   | 2
| [ChargeRatio](../wiki/Logic-Types#ChargeRatio)              | float  | 0          | 1          | ✔    | ❌   | 2
| [Class](../wiki/Logic-Types#Class) [<sup>?</sup>](../wiki/Item-Classes) | int| 0  | 34         | ✔    | ❌   | 0-7
| [MaxQuantity](../wiki/Logic-Types#MaxQuantity)              |        | 0          |            | ✔    | ❌   | 0-7
| [FilterType](../wiki/Logic-Types#FilterType)                | int    |            |            | ✔    | ❌   | 4-7

|Pins|   |
|---|---|
| db|Suit|
| d0|Head|
| d1|Back|
| d2|Belt|
| d3|   |
| d4|   |
| d5|   |

---------------------------------------------------------------------------------------------------------------------

# Emergency Eva Suit
* The emergency suit is only obtainable when respawning on normal difficulty.
* Emergency items degrade when dropped on the ground.

| Emergency Eva Suit |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemEmergencyEvaSuit.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Suit%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 1791306431
| Prefab Name | ItemEmergencyEvaSuit
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes)                        | Suit     | 2
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Clothing | 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 120℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300℃  -->
|____________ **Internal** ____________| ____________| ____________
| Volume                                           | 10 l 
| [Max Pressure](../wiki/Physics#pressure-delta)   |  
| [Convection](../wiki/Physics#thermal-convection) | 0.249
| [Radiation](../wiki/Physics#thermal-radiation)   | 0.249
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 
| Heat Generation                   |                   | 

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0  |Air Tank|[Gas Canister](../wiki/Gas-Canisters)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Gas%20Canister%2070x70.png)|| 1  |Waste Tank|[Gas Canister](../wiki/Gas-Canisters)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Gas%20Canister%2070x70.png)
| 2  |Life Support|[Battery](../wiki/Batteries)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Battery%2070x70.png)|| 3  |Filter|Filter| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Filter%2070x70.png)
| 4  |Filter|Filter| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Filter%2070x70.png)|| 5  |Filter|Filter| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Filter%2070x70.png)

---------------------------------------------------------------------------------------------------------------------

# Marine Armor
| Marine Armor|||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Clothing/ItemMarineBodyArmor.gif)| | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Suit%2070x70.png)
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 1399098998
| Prefab Name | ItemMarineBodyArmor
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes)                        | Suit     | 2
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Clothing | 5
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!--℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- 300℃  -->

| Made In |[Tool Manufactory T1](../wiki/Fabricators#structure-tool-manufactory) | [Tool Manufactory T2](../wiki/Fabricators#structure-tool-manufactory)|
| --- | --- |--- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState4.png "Tool Manufactory T1")](../wiki/Fabricators#structure-tool-manufactory)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureToolManufactory_BuildState5.png "Tool Manufactory T2")](../wiki/Fabricators#structure-tool-manufactory)
| Time                                         | 
| Energy                                       |  
| [Steel](../wiki/Reagents#steel)              | 20g | 20g
| [Nickel `Ni`](../wiki/Reagents#nickel-ni-)   | 10g | 10g
| [Silicon `Si`](../wiki/Reagents#silicon-si-) | 10g | 10g

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0  |NoneSlot|None||| 1  |NoneSlot|None
| 2  |NoneSlot|None||| 3  |NoneSlot|None

---------------------------------------------------------------------------------------------------------------------
* [Home](../wiki)
* [Reagents](../wiki/Reagents)
* [Centrifuges](../wiki/Centrifuges#Centrifuges)
  * [Kit (Centrifuge)](../wiki/Centrifuges#kit-centrifuge)
    * [Structure (Centrifuge)](../wiki/Centrifuges#structure-centrifuge)
  * [Kit (Combustion Centrifuge)](../wiki/Centrifuges#kit-Combustion-centrifuge)
    * [Structure (Combustion Centrifuge)](../wiki/Centrifuges#structure-Combustion-centrifuge)

--------------------------------------------------------------------------------------------------------------------------------------------

# Centrifuges

------------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Centrifuge)

> This kit produces a single [Centrifuge](#Structure-Centrifuge).

| Kit (Centrifuge) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/ItemKitCentrifuge.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌
| Nameable    | ❌
| Prefab Hash | 578182956
| Prefab Name | ItemKitCentrifuge
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ | <!-- ℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!-- ℃ -->

| Made In | [Autolathe](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |
| --- | --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)
| Time                                       |     | 
| Energy                                     | 500 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 20g | 20g
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g  | 5g

------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Centrifuge)

> If a [Recycler]() or unbalanced [Furnace](../wiki/Furnaces#structure-furnace) outputs [reagent](../wiki/Reagents) mixture rather than the desired [ingots](../wiki/ingots), a centrifuge allows you to reclaim the raw [ore](../wiki/ores). It also refines [Dirty Ore](../wiki/ores#dirty-ore) produced from the [Deep Miner](../wiki/Autominers#structure-deep-miner). Its bigger brother [Combustion Centrifuge](#Structure-combustion-Centrifuge) can be used to process items significantly faster.
>
> Items processed by the centrifuge will be de-gassed.

* Degassing the [ores](../wiki/Ores) releases the [gasses](../wiki/Gasses) into the room.
  * [Dirty Ore](../wiki/Ores#dirty-ore) produced by the [Deep Miner](../wiki/Autominers#structure-deep-miner) does not contain any gas.

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/Toxins.png)|
|:-----:|
|**Exhausts Toxins!**|

| Centrifuge|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureCentrifuge_BuildState2.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 690945935
| Prefab Name | StructureCentrifuge
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA    
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Centrifuge)](#kit-Centrifuge) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Crowbar](../wiki/Tools#crowbars)
| Upgrade Tool        | [Wrench](../wiki/Tools#Wrenches)
| Upgrade Cost        | [Steel Sheets](../wiki/Materials#steel-sheets) | 2
|.............................................................| .........................| .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool        | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost        | [Steel Sheets](../wiki/Materials#steel-sheets) | 2
|.............................................................| .........................| .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#angle-grinders)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 100W              | 100W
| Heat Generation                   | 20W               | 20W

| Placement        |                 | | Dimensions |    |
|------------------|-----------------|-|------------|----|
| Snapping         | Small Grid      | | Length     | 2
| Rotation         | Horizontal Only | | Height     | 3
| Required Support | None            | | Width      | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------- |  
| [Power](../wiki/Logic-Types#power)                                  | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#open)                                    | bool   | 0          | 1          | ✔    | ✔    | Export lever.
| [Error](../wiki/Logic-Types#error)                                  | bool   | 0          | 1          | ✔    | ❌   |
| [Reagents](../wiki/Logic-Types#reagents)                              |        |             |             | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                                        | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)                  | int    | 0          |            | ✔    | ❌   |
| [ClearMemory](../wiki/Logic-Types#clearmemory)                        | bool   | 0           |             | ❌   | ✔    |
| [ExportCount](../wiki/Logic-Types#exportcount)                        | int    | 0           |             | ✔    | ❌   |
| [ImportCount](../wiki/Logic-Types#importcount)                        | int    | 0           |             | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                        | int    | 690945935| 690945935| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                      | int    |            |            | ✔    | ❌   |

| Slot | Name        | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name        | [Class](../wiki/Item-Classes) | Icon |
| ---- | ----------- | ----------------------------- | ---- | ------- | ---- | ----------- | ----------------------------- | ---- |
| 0    | Import      | None                          |      |         | 1    | Export      | None                          |      |

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#quantity)               |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)| int    | 0          | 34         | ✔    | ❌   | 0
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         |        | 0          |            | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ✔    | ❌   | 0
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7            | ✔    | ❌   | 0

| Connections             | Port     | Description |
|-------------------------|----------|-------------|
| Chute Input             | 0
| Chute Output            | 1 
| Data                    | 2
| Power                   | 3

------------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Combustion Centrifuge)

| Kit (Combustion Centrifuge) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/KitStructureCombustionCentrifuge.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔
| Nameable    | ❌
| Prefab Hash | 231903234
| Prefab Name | KitStructureCombustionCentrifuge
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | None    | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA | <!-- ℃ -->
| [Autoignition](../wiki/Autoignition) Temperature | NA | <!-- ℃ -->

| Made In | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)
| Time                                       |     
| Energy                                     | 4000
| [Steel](../wiki/Reagents#Steel)            | 20g 
| [Invar](../wiki/Reagents#Invar)            | 10g 
| [Constantan](../wiki/Reagents#Constantan)  | 5g 

------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Combustion Centrifuge)

> The Combustion Centrifuge is a gas powered version of the [Centrifuge](#structure-centrifuge). A combustible fuel mix should be supplied to the gas input, and waste gasses should be vented from the output. The machine's RPMs must be controlled via the throttle and combustion limiter levers. If the Combustion Centrifuge gains, or looses, RPMs too fast it will experience stress, and eventually grind to a halt.  Higher RPMs directly result in faster processing speeds.
>
> The throttle lever controls the amount of fuel being pulled into the machine, increasing the temperature inside the engine, and leading to an increase in RPM. The limiter lever influences the speed of the combustion, and how much uncombusted gas is in the exhaust.	  
>
> Ejecting ore from the Combustion Centrifuge while it is at high RPMs will result in additional stress build up.  If turned off while not stressed, the machine will automatically start to brake, and reduce RPMs in a controlled manner.
	  
* Degassing the [ores](../wiki/Ores) releases the [gasses](../wiki/Gasses) into the room.
  * [Dirty Ore](../wiki/Ores#dirty-ore) produced by the [Deep Miner](../wiki/Autominers#structure-deep-miner) does not contain any gas.
* [](.)<details><summary>Processing rate depends on the RPM of the centrifuge. Ejecting ore causes more stress at higher RPMs.</summary>    
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/CombustionCentriProcessingAndEjectionStress.PNG)
* [](.)<details><summary>Acceleration above ~1 RPM/Tick causes stress to rise.</summary>    
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/CombustionCentriStressGraph.PNG)
* [](.)<details><summary>The throttle directly controls fuel consumption.</summary>    
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/CombustionCentriFuelUse.PNG)
* [](.)<details><summary>Increasing the combustion limiter increases RPMs and fuel efficiency.</summary>    
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/CombustionCentriRPMO2.PNG)
</details>

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/Toxins.png)|
|:-----:|
|**Exhausts Toxins!**|

| Combustion Centrifuge|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureCombustionCentrifuge_BuildState2.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 1238905683
| Prefab Name | StructureCombustionCentrifuge
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA    
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Combustion Centrifuge)](#kit-Combustion-Centrifuge) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool        | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost        | [Steel Sheets](../wiki/Materials#steel-sheets) | 2
|.............................................................| .........................| .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#angle-grinders)
| Upgrade Cost        | [Cable Coil](../wiki/Cables#cable-coil) | 1
|.............................................................| .........................| .........................
| Deconstruction Tool | [Wire Cutters](../wiki/Tools#Wire-Cutters)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 50W               | 50W
| Heat Generation                   |                   |  

| Placement        |                 | | Dimensions |    |
|------------------|-----------------|-|------------|----|
| Snapping         | Small Grid      | | Length     | 2
| Rotation         | Horizontal Only | | Height     | 3
| Required Support | Frame           | | Width      | 4

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ------------------------------------------------------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------- |  
| [Power](../wiki/Logic-Types#power)                                  | bool   | 0          | 1          | ✔    | ❌   | 
| [Open](../wiki/Logic-Types#open)                                    | bool   | 0          | 1          | ✔    | ✔    | Export lever.
| [Error](../wiki/Logic-Types#error)                                  | bool   | 0          | 1          | ✔    | ❌   |
| [Pressure](../wiki/Logic-Types#Pressure)                            | float  | 0          |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)                      | float  | 0          |            | ✔    | ❌   |
| [Lock](../wiki/Logic-Types#lock)                                    | bool   | 0          | 1          | ✔    | ✔    |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                      | float  | 0          | 1          | ✔    | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)        | float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)                  | float  | 0          | 1          | ✔    | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)                | float  | 0          | 1          | ✔    | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)                | float  | 0          | 1          | ✔    | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                        | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                                        | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)                  | int    | -1         | 50         | ✔    | ❌   |
| [ClearMemory](../wiki/Logic-Types#clearmemory)                      | bool   | 0          |            | ❌   | ✔    |
| [ExportCount](../wiki/Logic-Types#exportcount)                      | int    | 0          |            | ✔    | ❌   |
| [ImportCount](../wiki/Logic-Types#importcount)                      | int    | 0          |            | ✔    | ❌   |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                        | float  | 0          |            | ✔    | ❌   |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)          | float  | 0          | 1          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                        | int    | 1238905683 | 1238905683 | ✔    | ❌   |
| [Combustion](../wiki/Logic-Types#Combustion)                        | bool   | 0          | 1          | ✔    | ❌   |
| [PressureInput](../wiki/Logic-Types#PressureInput)                  | float  | 0          |            | ✔    | ❌   |
| [TemperatureInput](../wiki/Logic-Types#TemperatureInput)            | float  | 0          |            | ✔    | ❌   |
| [RatioOxygenInput](../wiki/Logic-Types#RatioOxygenInput)            | float  | 0          | 1          | ✔    | ❌   |
| [RatioCarbonDioxideInput](../wiki/Logic-Types#RatioCarbonDioxideInput)  | float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrogenInput](../wiki/Logic-Types#RatioNitrogenInput)            | float  | 0          | 1          | ✔    | ❌   |
| [RatioPollutantInput](../wiki/Logic-Types#RatioPollutantInput)          | float  | 0          | 1          | ✔    | ❌   |
| [RatioVolatilesInput](../wiki/Logic-Types#RatioVolatilesInput)          | float  | 0          | 1          | ✔    | ❌   |
| [RatioWaterInput](../wiki/Logic-Types#RatioWaterInput)                  | float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrousOxideInput](../wiki/Logic-Types#RatioNitrousOxideInput)    | float  | 0          | 1          | ✔    | ❌   |
| [TotalMolesInput](../wiki/Logic-Types#TotalMolesInput)                  | float  | 0          |            | ✔    | ❌   |
| [TemperatureOutput](../wiki/Logic-Types#TemperatureOutput)              | float  | 0          |            | ✔    | ❌   |
| [RatioOxygenOutput](../wiki/Logic-Types#RatioOxygenOutput)              | float  | 0          | 1          | ✔    | ❌   |
| [RatioCarbonDioxideOutput](../wiki/Logic-Types#RatioCarbonDioxideOutput)  | float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrogenOutput](../wiki/Logic-Types#RatioNitrogenOutput)            | float  | 0          | 1          | ✔    | ❌   |
| [RatioPollutantOutput](../wiki/Logic-Types#RatioPollutantOutput)          | float  | 0          | 1          | ✔    | ❌   |
| [RatioVolatilesOutput](../wiki/Logic-Types#RatioVolatilesOutput)          | float  | 0          | 1          | ✔    | ❌   |
| [RatioWaterOutput](../wiki/Logic-Types#RatioWaterOutput)                  | float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrousOxideOutput](../wiki/Logic-Types#RatioNitrousOxideOutput)    | float  | 0          | 1          | ✔    | ❌   |
| [TotalMolesOutput](../wiki/Logic-Types#TotalMolesOutput)                  | float  | 0          |            | ✔    | ❌   |
| [CombustionInput](../wiki/Logic-Types#CombustionInput)                    | bool   | 0          | 1          | ✔    | ❌   |
| [CombustionOutput](../wiki/Logic-Types#CombustionOutput)                  | bool   | 0          | 1          | ✔    | ❌   |
| [CombustionLimiter](../wiki/Logic-Types#CombustionLimiter)                | int    | 0          | 100        | ✔    | ✔    |
| [Throttle](../wiki/Logic-Types#Throttle)                                  | int    | 0          | 100        | ✔    | ✔    |
| [Rpm](../wiki/Logic-Types#Rpm)                                            | float  | 0          |            | ✔    | ❌   |
| [Stress](../wiki/Logic-Types#Stress)                                      | float  | 0          | 100        | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                            | int    |            |            | ✔    | ❌   |

| Slot | Name        | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name        | [Class](../wiki/Item-Classes) | Icon |
| ---- | ----------- | ----------------------------- | ---- | ------- | ---- | ----------- | ----------------------------- | ---- |
| 0    | Import      | None                          |      |         | 1    | Export      | None                          |      |
| 2    | Programmable Chip| [Programmable Chip](../wiki/Programmable-Chips#programmable-chips)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Programmable%20Chip%2070x70.png)|

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ✔    | ❌   | 0,1,2
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ✔    | ❌   | 0,1,2
| [Quantity](../wiki/Logic-Types#quantity)               |        | 0          |            | ✔    | ❌   | 0,1,2
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ✔    | ❌   | 0,1,2
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)| int    | 0          | 34         | ✔    | ❌   | 0,1,2
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         |        | 0          |            | ✔    | ❌   | 0,1,2
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ✔    | ❌   | 0,1,2
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7            | ✔    | ❌   | 0,1,2

| Connections             | Port     | Description |
|-------------------------|----------|-------------|
| Chute Input             | 0        |
| Chute Output            | 1        | 
| Data                    | 2        |
| Power                   | 3        |
| Pipe Input              | 4        | Fuel input port.
| Pipe Output             | 5        | Exhaust port.

------------------------------------------------------------------------------------------------------------------------------------------------

* [Home](../wiki)
* [Cables](../wiki/Cables#Cables)
* [Station Batteries](../wiki/Station-Batteries)
* [Portables](../wiki/Portables#Portables)
  * [Kit (Portable Generator)](../wiki/Portables#kit-Portable-Generator)
    * [Portable Generator](../wiki/Portables#Portable-Generator)
* [Generators](../wiki/Generators#Generators)
  * [Kit (Stirling Engine)](../wiki/Generators#kit-stirling-engine)
    * [Structure (Stirling Engine)](../wiki/Generators#structure-stirling-engine)
  * [Kit (Solid Generator)](../wiki/Generators#kit-solid-generator)
    * [Structure (Generator (Solid Fuel))](../wiki/Generators#structure-generator-solid-fuel)
  * [Kit (Gas Fuel Generator)](../wiki/Generators#kit-gas-fuel-generator)
    * [Structure (Gas Fuel Generator)](../wiki/Generators#structure-gas-fuel-generator)
  * [Solar Generators](../wiki/Generators#Solar-Generators)
    * [Kit (Solar Panel Basic)](../wiki/Generators#kit-Solar-Panel-Basic)
      * [Structure (Solar Panel (Flat))](../wiki/Generators#structure-solar-panel-flat)
      * [Structure (Solar Panel (Angled))](../wiki/Generators#structure-solar-panel-angled)
    * [Kit (Solar Panel Basic Heavy)](../wiki/Generators#kit-solar-panel-basic-heavy)
      * [Structure (Solar Panel (Heavy Flat))](../wiki/Generators#structure-solar-panel-heavy-flat)
      * [Structure (Solar Panel (Heavy Angled))](../wiki/Generators#structure-solar-panel-heavy-angled)
    * [Kit (Solar Panel)](../wiki/Generators#kit-Solar-Panel)
      * [Structure (Solar Panel (Dual))](../wiki/Generators#structure-solar-panel-dual)
      * [Structure (Solar Panel)](../wiki/Generators#structure-solar-panel)
    * [Kit (Solar Panel Heavy)](../wiki/Generators#kit-Solar-Panel-Heavy)
      * [Structure (Solar Panel (Heavy Dual))](../wiki/Generators#structure-solar-panel-Heavy-dual)
      * [Structure (Solar Panel (Heavy))](../wiki/Generators#structure-solar-panel-Heavy)
  * [Wind Generators](../wiki/Generators#Wind-Generators)
    * [Kit (Upright Wind Turbine)](../wiki/Generators#Kit-Upright-Wind-Turbine)
      * [Structure (Upright Wind Turbine)](../wiki/Generators#Structure-Upright-Wind-Turbine)
    * [Kit (Wind Turbine)](../wiki/Generators#Kit-Wind-Turbine)
      * [Structure (Wind Turbine)](../wiki/Generators#Structure-Wind-Turbine)
  * [Kit (Turbine Generator)](#kit-Turbine-Generator)
    * [Structure (Turbine Generator)](#Structure-Turbine-Generator)
  * [RTGs](../wiki/Generators#RTGs)
    * [Kit (Creative RTG)](../wiki/Generators#kit-creative-rtg)
      * [Structure (Creative RTG)](../wiki/Generators#Structure-creative-rtg)
    * [Kit (RTG)](../wiki/Generators#kit-rtg)
      * [Structure (RTG)](../wiki/Generators#Structure-rtg)

------------------------------------------------------------------------------------------------------------------------------------

# Generators

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Stirling Engine)

> Creates a [Stirling Engine](#structure-stirling-engine).

| Kit (Stirling Engine) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/ItemKitStirlingEngine.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -1821571150
| Prefab Name | ItemKitStirlingEngine
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time |
| Energy| 4000 | 
| [Gold `Au`](../wiki/Reagents#gold-au-) | 5g | 5g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 20g | 20g |
| [Steel](../wiki/Reagents#steel) | 30g | 30g |

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Stirling Engine)

> Harnessing an ancient thermal exploit, the [Recurso](../wiki/Factions#recurso-espaciais) 'Libra' Stirling Engine generates power via the expansion and contraction of a working gas to drive pistons operating an electrical generator.
>       
> When high pressure hot gas is supplied into the input pipe, this gas will heat the hot side of the unit, then pass into the output pipe. The cooler side uses the room's ambient atmosphere, which must be kept at a lower temperature and pressure in order to create a differential. Add a working gas by inserting a [Gas Canister](../wiki/Gas-Canisters). The unit must be deactivated when adding or removing canisters, or the working gas may leak into the surrounding atmosphere.
>  
> Gases with a low molecular mass make the most efficient working gases. Increasing the moles of working gas can result in a greater potential power output. However, overpressuring the unit may have ... sub-optimal results.

* [](.)<details><summary>Some gasses have better working gas efficiency than others.</summary>    
  |Gas                   |Thermal Efficiency|
  |----------------------|-----------|
  |Volatiles             | 15% 
  |Nitrous Oxide         | 12%
  |Oxygen                | 12%
  |Nitrogen              | 12%
  |Carbon Dioxide        | 8%
  |Undefined             | 8%
  |Pollutant             | 5%
  |Steam                 | 5%
  |Liquid Carbon Dioxide | 0%
  |Liquid Pollutant      | 0%
  |Liquid Nitrous Oxide  | 0%
  |Water                 | 0%
  |Liquid Oxygen         | 0%

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressHighCrit.png)|
|:---:|
|**Fails Explosively!**|

| Stirling Engine |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/StructureStirlingEngine_BuildState2.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -260316435
| Prefab Name | StructureStirlingEngine
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 727℃  
| [Autoignition](../wiki/Autoignition) Temperature | 927℃  
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Stirling Engine)](#kit-stirling-engine) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool        | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost        | [Steel Sheets](../wiki/Materials#steel-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches)
| Upgrade Cost        | [Electronic Parts](../wiki/Materials#electronic-parts) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Internal** ____________| ____________| ______________
| Volume                               | 54 l 
| Max Pressure                         | 11,000 kPa 
| Convection                           | 1.27
| Radiation                            | 1.27
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 0W                | -8000W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 2
|Rotation| Horizontal Only|| Height  | 3
|Required Support| Frame || Width | 3
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 5 0.0 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 7.5 vertex 7.5 5 7.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 5 7.5 vertex 0.0 5 7.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 7.5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 7.5 vertex 0.0 5 7.5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 7.5 0.0 7.5 vertex 7.5 5 0.0 vertex 7.5 5 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 5 0.0 vertex 0.0 5 7.5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 5 7.5 vertex 7.5 5 7.5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 6.25 -2.5 1.25 vertex 7.5 0 1.25 vertex 5 0 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex  1.25 -1.5 1.25 vertex 2.5 0 1.25 vertex 0 0 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Hot gas in
    outer loop vertex 6.25 5 3.25 vertex 7.5 7.5 3.25 vertex 5 7.5 3.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //gas out
    outer loop vertex 6.25 -2.5 3.25 vertex 7.5 0 3.25 vertex 5 0 3.25 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                           | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                           | bool   | 0          | 1          | ✔    | ❌   |
| [Pressure](../wiki/Logic-Types#Pressure)                     | float  | 0          |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)               | float  | 0          |            | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                       | int    | 0          | 100        | ✔    | ✔    | 
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)               | float  | 0          | 1          | ✔    | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide) | float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)           | float  | 0          | 1          | ✔    | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)         | float  | 0          | 1          | ✔    | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)         | float  | 0          | 1          | ✔    | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                 | float  | 0          | 1          | ✔    | ❌   |
| [Maximum](../wiki/Logic-Types#Maximum)                       | int    | 100        | 100        | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                           | float  | 0          | 1          | ✔    | ❌   |
| [Quantity](../wiki/Logic-Types#Quantity)                     |        | 0          | 150        | ✔    | ❌   | 
| [On](../wiki/Logic-Types#On)                                 | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)           |        | -1         | 1          | ✔    | ❌   |
| [PowerGeneration](../wiki/Logic-Types#PowerGeneration)       | float  | 0          |            | ✔    | ❌   |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                 | float  | 0          |            | ✔    | ❌   |
| [Volume](../wiki/Logic-Types#Volume)                         | int    | 0          | 0          | ✔    | ❌   |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)   | float  | 0          | 1          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                 | int    | -260316435| -260316435| ✔    | ❌   |
| [Combustion](../wiki/Logic-Types#Combustion)                 | bool   | 0          | 1          | ✔    | ❌   |
| [EnviromentEfficiency](../wiki/Logic-Types#EnviromentEfficiency) | float  | 0          | 1          | ✔    | ❌   |
| [WorkingGasEfficiency](../wiki/Logic-Types#WorkingGasEfficiency) | float  | 0          | 1          | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)               | int    |            |            | ✔    | ❌   |

|Slot| Name |  [Class](../wiki/Item-Classes)| Icon |
| --- | --- | --- | --- |
| 0  |Gas Canister|[Gas Canister](../wiki/Gas-Canisters)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Gas%20Canister%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#quantity)               | int    | 0          | 1          | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ✔    | ❌   | 0
| [Pressure](../wiki/Logic-Types#Pressure-1)             | float  | 0          |            | ✔    | ❌   | 0
| [Temperature](../wiki/Logic-Types#Temperature-1)       | float  | 0          |            | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)| int    | 0| 34   | ✔    | ❌   | 0
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         | int    | 0          | 1          | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ✔    | ❌   | 0
| [Volume](../wiki/Logic-Types#Volume-1)                 | int    | 0          |            | ✔    | ❌   | 0
| [Open](../wiki/Logic-Types#Open-1)                     | bool   | 0          | 1          | ✔    | ✔    | 0
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7            | ✔    | ❌   | 0

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data                    | 0
| Pipe Input              | 1
| Pipe Output             | 2
| Power                   | 3

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Solid Generator)
| Kit (Solid Generator) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/ItemKitSolidGenerator.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ❌
| Prefab Hash | 1293995736
| Prefab Name | ItemKitSolidGenerator
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |
| Energy                                     | 1000 | 
| [Iron `Fe`](../wiki/Reagents#iron-Fe-)     | 50g  | 50g |
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 10g  | 10g |

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Generator (Solid Fuel))

> The mainstay of power generation for [Stationeers](../wiki/Factions#stationeers), this device provides 20kW of power. Multiple solid resources can be loaded. While operating, the device will output its maximum power regardless of whether you have captured it or not. Watch for blown wires! It will output much more power than your regular [Cable Coil](../wiki/Cables#cable-coil) can handle.

* <details><summary>Some fuels produce more energy per item.</summary>    

  | Fuel                              | Total Energy Produced | Burn Time | Power        |
  |-----------------------------------|-----------------------|-----------|--------------|
  | [Solid Fuel (Hydrocarbon)](../wiki/ingots#solid-fuel-hydrocarbon)      | 400,000 J             | 20 Ticks  | 20,000 W     |
  | [Ore (Coal)](../wiki/ores#coal)   | 200,000 J             | 10 Ticks  | 20,000 W     |
  | [Charcoal](../wiki/ores#charcoal) | 120,000 J             | 6 Ticks   | 20,000 W     |

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/Toxins.png)|
|:---:|
|**Exhausts Toxins!**|

| Generator (Solid Fuel)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/StructureSolidFuelGenerator.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 813146305
| Prefab Name | StructureSolidFuelGenerator
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Solid Generator)](#kit-Solid-Generator) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | -20,000W          | -20,000W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 2
|Rotation| Horizontal Only|| Height  | 3
|Required Support| Frame || Width | 3
<details><summary>Show Dimensions:</summary>   
 
```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 5 0.0 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 7.5 vertex 7.5 5 7.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 5 7.5 vertex 0.0 5 7.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 7.5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 7.5 vertex 0.0 5 7.5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 7.5 0.0 7.5 vertex 7.5 5 0.0 vertex 7.5 5 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 5 0.0 vertex 0.0 5 7.5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 5 7.5 vertex 7.5 5 7.5 vertex 7.5 5 0.0 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Lock](../wiki/Logic-Types#lock)                          | bool   | 0          | 1          | ✔    | ✔    |
| [On](../wiki/Logic-Types#on)                              | bool   | 0          | 1          | ✔    | ✔    | 
| [ClearMemory](../wiki/Logic-Types#clearmemory)            | bool   | 0          |            | ❌   | ✔    | 
| [ImportCount](../wiki/Logic-Types#importcount)            | int    | 0          |            | ✔    | ❌   | 
| [PowerGeneration](../wiki/Logic-Types#PowerGeneration)    |        |            |            | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | 813146305| 813146305| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| [Mode](../wiki/Logic-Types#Mode) | Name           | Description     |
|----------------------------------|----------------|-----------------|
| 0                                | Not Generating | 
| 1                                | Generating     | 

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Input|[Ore](../wiki/ores#ores)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ✔    | ❌   | 0
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ✔    | ❌   | 0
| [Quantity](../wiki/Logic-Types#quantity)               |        | 0          |            | ✔    | ❌   | 0
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ✔    | ❌   | 0
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)| int    | 0 | 34  | ✔    | ❌   | 0
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         |        | 0          |            | ✔    | ❌   | 0
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ✔    | ❌   | 0
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7            | ✔    | ❌   | 0

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Chute Input             | 0
| Data                    | 1
| Power Output            | 2

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Gas Fuel Generator)

| Kit (Gas Fuel Generator) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/ItemKitGasGenerator.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌
| Nameable    | ❌
| Prefab Hash | 377745425
| Prefab Name | ItemKitGasGenerator
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |
| Energy                                     | 1000 | 
| [Iron `Fe`](../wiki/Reagents#Iron-Fe-)     | 50g  | 50g 
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 10g  | 10g 

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Gas Fuel Generator)

* Requirements:
  * Atmospheric pressure of at least 20kPa.
  * Temperature between 4.85℃ - 54.85℃.

| Gas Fuel Generator |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/StructureGasGenerator.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 1165997963
| Prefab Name | StructureGasGenerator
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Gas Fuel Generator)](#kit-Gas-Fuel-Generator) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Internal** ____________| ____________| ______________
| Volume                               | 10 l 
| Max Pressure                         |  
| Convection                           | 0.086
| Radiation                            | 0.086
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 
| Heat Generation                   |                   | 

| Placement        |                 | | Dimensions |     |
|------------------|-----------------|-|------------|-----|
| Snapping         | Small Grid      | | Length     | 2
| Rotation         | Horizontal Only | | Height     | 3
| Required Support | None            | | Width      | 3
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 5 0.0 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 7.5 vertex 7.5 5 7.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 5 7.5 vertex 0.0 5 7.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 7.5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 7.5 vertex 0.0 5 7.5 vertex 0.0 5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 5 0.0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 7.5 0.0 7.5 vertex 7.5 5 0.0 vertex 7.5 5 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 5 0.0 vertex 0.0 5 7.5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 5 7.5 vertex 7.5 5 7.5 vertex 7.5 5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 6.25 -2.5 1.25 vertex 7.5 0 1.25 vertex 5 0 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex  1.25 -1.5 1.25 vertex 2.5 0 1.25 vertex 0 0 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Exhaust
    outer loop vertex 7.5 5 1.25 vertex 6.25 7.5 1.25 vertex 5 5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Fuel In
    outer loop vertex  1.25 5 1.25 vertex 2.5 7.5 1.25 vertex 0 7.5 1.25 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#Power)                           | bool   | 0          | 1          | ✔    | ❌   | 
| [Error](../wiki/Logic-Types#Error)                           | bool   | 0          | 1          | ✔    | ❌   |
| [Pressure](../wiki/Logic-Types#Pressure)                     | float  | 0          |            | ✔    | ❌   |
| [Temperature](../wiki/Logic-Types#Temperature)               | float  | 0          |            | ✔    | ❌   |
| [Setting](../wiki/Logic-Types#Setting)                       | int    | 0          | 100        | ✔    | ✔    | 
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)               | float  | 0          | 1          | ✔    | ❌   |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide) | float  | 0          | 1          | ✔    | ❌   |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)           | float  | 0          | 1          | ✔    | ❌   |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)         | float  | 0          | 1          | ✔    | ❌   |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)         | float  | 0          | 1          | ✔    | ❌   |
| [RatioWater](../wiki/Logic-Types#RatioWater)                 | float  | 0          | 1          | ✔    | ❌   |
| [Maximum](../wiki/Logic-Types#Maximum)                       | int    | 100        | 100        | ✔    | ❌   | 
| [Ratio](../wiki/Logic-Types#Ratio)                           | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#On)                                 | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#RequiredPower)           |        | -1         | 1          | ✔    | ❌   |
| [PowerGeneration](../wiki/Logic-Types#PowerGeneration)       | float  | 0          |            | ✔    | ❌   |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                 | float  | 0          |            | ✔    | ❌   |
| [Volume](../wiki/Logic-Types#Volume)                         | int    | 0          | 0          | ✔    | ❌   |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)   | float  | 0          | 1          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                 | int    | 1165997963 | 1165997963 | ✔    | ❌   |
| [Combustion](../wiki/Logic-Types#Combustion)                 | bool   | 0          | 1          | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)               | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Data                    | 0        |
| Pipe Input              | 1        | Fuel input.
| Pipe Output             | 2        | Exhaust.
| Power                   | 3        |

------------------------------------------------------------------------------------------------------------------------------------

## Solar Generators

------------------------------------------------------------------------------------------------------------------------------------

### Kit (Solar Panel Basic)

> This kit creates a standing solar panel.

| Kit (Solar Panel Basic) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/ItemKitSolarPanelBasic.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔
| Nameable    | ❌
| Prefab Hash | 844961456
| Prefab Name | ItemKitSolarPanelBasic
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default[*](https://github.com/Niilo007/Stationeers-Research/issues/52) | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |
| Energy                                     | 500 | 
| [Iron `Fe`](../wiki/Reagents#iron-Fe-)     | 10g | 10g |
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 2g  | 2g  |
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 10g | 10g |
<!--| [Steel](../wiki/Reagents#steel)        | 30g | 30g |-->

------------------------------------------------------------------------------------------------------------------------------------

#### Structure (Solar Panel (Flat))

> [Sinotai](../wiki/Factions#sinotai) basic solar panels generate power from sunlight. They lie flat to the ground, and their efficiency is reduced during storms and when damaged. You can repair these using some trusty [Duct Tape](../wiki/Tools#duct-tape).

* Takes damage from storms.
  * Enclosing the panels in a pressurized glass room can prevent this. [Heavy solar panels]() are immune to storm damage.
  * Damaged panels can be repaired with [Duct Tape](../wiki/Tools#duct-tape). 

| Solar Panel (Flat)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/StructureSolarPanelFlat_BuildState1.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 1968102968
| Prefab Name | StructureSolarPanelFlat
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃ | <!--100℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!--300℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Solar Panel Basic)](#kit-Solar-Panel-Basic) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Cost        | [Glass Sheets](../wiki/Materials#glass-sheets) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Crowbar](../wiki/Tools#crowbars)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 0W                | -500W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 3
|Rotation| Any|| Height  | 1
|Required Support| Wall|| Width | 3
<details><summary>Show Dimensions:</summary>     

  ```stl
   solidflatcube
   facet normal 0.0 0.0 1.0 // Bottom, OK
     outer loop vertex 0.0 0.0 0.0 vertex 7.5 7.5 0.0 vertex 7.5 0.0 0.0 endloop
   endfacet
   facet normal 0.0 0.0 1.0 // Bottom, OK
     outer loop vertex 0.0 0.0 0.0 vertex 0.0 7.5 0.0 vertex 7.5 7.5 0.0 endloop
   endfacet
   facet normal 0.0 0.0 -1.0 // Top, OK
     outer loop vertex 0.0 0.0 2.5 vertex 7.5 0.0 2.5 vertex 7.5 7.5 2.5 endloop
   endfacet
   facet normal 0.0 0.0 -1.0 // Top, OK
     outer loop vertex 0.0 0.0 2.5 vertex 7.5 7.5 2.5 vertex 0.0 7.5 2.5 endloop
   endfacet
   facet normal -1.0 0.0 0.0 // One of the sides 1, OK
     outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 2.5 vertex 0.0 7.5 0.0 endloop
   endfacet
   facet normal -1.0 0.0 0.0 // One of the sides 1, OK
     outer loop vertex 0.0 0.0 2.5 vertex 0.0 7.5 2.5 vertex 0.0 7.5 0.0 endloop
   endfacet
   facet normal 1.0 0.0 0.0 // One of the sides 2, OK
     outer loop vertex 7.5 0.0 0.0 vertex 7.5 7.5 0.0 vertex 7.5 0.0 2.5 endloop
   endfacet
   facet normal 1.0 0.0 0.0 // One of the sides 2, Fixed (visible from outside, invisible from inside)
     outer loop vertex 7.5 7.5 0.0 vertex 7.5 7.5 2.5 vertex 7.5 0.0 2.5 endloop
   endfacet
   facet normal 0.0 -1.0 0.0 // One of the sides 3, OK
     outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 2.5 endloop
   endfacet
   facet normal 0.0 -1.0 0.0 // One of the sides 3, Broken (invisible from outside, visible from inside)
     outer loop vertex 0.0 0.0 2.5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 2.5 endloop
   endfacet
   facet normal 0.0 1.0 0.0 // Side 4, OK
     outer loop vertex 0.0 7.5 0.0 vertex 0.0 7.5 2.5 vertex 7.5 7.5 0.0 endloop
   endfacet
   facet normal 0.0 1.0 0.0 // Side 4, OK
     outer loop vertex 0.0 7.5 2.5 vertex 7.5 7.5 2.5 vertex 7.5 7.5 0.0 endloop
   endfacet
   endsolid
   ```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Charge](../wiki/Logic-Types#Charge)           | float  | 0          | 500        | ✔    | ❌   | Generated power in Watts
| [Horizontal](../wiki/Logic-Types#Horizontal)   | float  |            |            | ✔    | ✔    | 
| [Vertical](../wiki/Logic-Types#Vertical)       | float  |            |            | ✔    | ✔    | 
| [Maximum](../wiki/Logic-Types#Maximum)         | int    | 500        | 500        | ✔    | ❌   | [Maximum](../wiki/Logic-Types#Maximum) power generation
| [Ratio](../wiki/Logic-Types#Ratio)             | float  | 0          | 1          | ✔    | ❌   | [Ratio](../wiki/Logic-Types#Ratio) of charge
| [PrefabHash](../wiki/Logic-Types#prefabhash)   | int    | 1968102968 | 1968102968 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid) | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------

#### Structure (Solar Panel (Angled))

> [Sinotai](../wiki/Factions#sinotai) basic solar panels generate power from sunlight, sitting at 45 degrees to the ground. Their efficiency is reduced during storms and when damaged. You can repair these using some trusty [Duct Tape](../wiki/Tools#duct-tape).

* Takes damage from storms.
  * Enclosing the panels in a pressurized glass room can prevent this. [Heavy solar panels]() are immune to storm damage.
  * Damaged panels can be repaired with [Duct Tape](../wiki/Tools#duct-tape). 

| Solar Panel (Angled)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/StructureSolarPanel45_BuildState1.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -1554349863
| Prefab Name | StructureSolarPanel45
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃ | <!--100℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!--300℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Solar Panel Basic)](#kit-Solar-Panel-Basic) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Cost        | [Glass Sheets](../wiki/Materials#glass-sheets) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Crowbar](../wiki/Tools#crowbars)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 0W                | -500W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 3
|Rotation| Any|| Height  | 3
|Required Support| Wall|| Width | 3
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 7.5 0.0 vertex 7.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 7.5 0.0 vertex 7.5 7.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 7.5 vertex 7.5 7.5 7.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 7.5 7.5 vertex 0.0 7.5 7.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 7.5 vertex 0.0 7.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 7.5 vertex 0.0 7.5 7.5 vertex 0.0 7.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 7.5 0.0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 7.5 0.0 7.5 vertex 7.5 7.5 0.0 vertex 7.5 7.5 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 7.5 0.0 vertex 0.0 7.5 7.5 vertex 7.5 7.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 7.5 7.5 vertex 7.5 7.5 7.5 vertex 7.5 7.5 0.0 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Charge](../wiki/Logic-Types#Charge)           | float  | 0          | 500        | ✔    | ❌   | Generated power in Watts
| [Horizontal](../wiki/Logic-Types#Horizontal)   | float  |            |            | ✔    | ✔    | 
| [Vertical](../wiki/Logic-Types#Vertical)       | float  |            |            | ✔    | ✔    | 
| [Maximum](../wiki/Logic-Types#Maximum)         | int    | 500        | 500        | ✔    | ❌   | [Maximum](../wiki/Logic-Types#Maximum) power generation
| [Ratio](../wiki/Logic-Types#Ratio)             | float  | 0          | 1          | ✔    | ❌   | [Ratio](../wiki/Logic-Types#Ratio) of charge
| [PrefabHash](../wiki/Logic-Types#prefabhash)   | int    | -1554349863| -1554349863| ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid) | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------

### Kit (Solar Panel Basic Heavy)

> This solar panel is resistant to storm damage.

| Kit (Solar Panel Basic Heavy) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/ItemKitSolarPanelBasicReinforced.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -528695432
| Prefab Name | ItemKitSolarPanelBasicReinforced
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default[*](https://github.com/Niilo007/Stationeers-Research/issues/52) | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)| 
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)|
| Time | |
| Energy| 2000 | 
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 10g | 
| [Steel](../wiki/Reagents#steel) | 10g | 
| [Electrum](../wiki/Reagents#Electrum)| 2g |
| [Invar](../wiki/Reagents#Invar)| 10g | 

------------------------------------------------------------------------------------------------------------------------------------

#### Structure (Solar Panel (Heavy Flat))

> This solar panel is resistant to storm damage.

* Heavy solar panels are immune to storm damage. 

| Solar Panel (Heavy Flat)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/StructureSolarPanelFlatReinforced_BuildState1.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 1697196770
| Prefab Name | StructureSolarPanelFlatReinforced
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃ | <!--100℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!--300℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Solar Panel Basic Heavy)](#kit-Solar-Panel-Basic-heavy) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool        | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost        | [Glass Sheets](../wiki/Materials#glass-sheets) | 5
|.............................................................|......................... | .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#angle-grinders)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 0W                | -500W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 3
|Rotation| Any|| Height  | 1
|Required Support| Wall|| Width | 3
<details><summary>Show Dimensions:</summary>     

```stl
 solidflatcube
   facet normal 0.0 0.0 1.0 // Bottom, OK
     outer loop vertex 0.0 0.0 0.0 vertex 7.5 7.5 0.0 vertex 7.5 0.0 0.0 endloop
   endfacet
   facet normal 0.0 0.0 1.0 // Bottom, OK
     outer loop vertex 0.0 0.0 0.0 vertex 0.0 7.5 0.0 vertex 7.5 7.5 0.0 endloop
   endfacet
   facet normal 0.0 0.0 -1.0 // Top, OK
     outer loop vertex 0.0 0.0 2.5 vertex 7.5 0.0 2.5 vertex 7.5 7.5 2.5 endloop
   endfacet
   facet normal 0.0 0.0 -1.0 // Top, OK
     outer loop vertex 0.0 0.0 2.5 vertex 7.5 7.5 2.5 vertex 0.0 7.5 2.5 endloop
   endfacet
   facet normal -1.0 0.0 0.0 // One of the sides 1, OK
     outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 2.5 vertex 0.0 7.5 0.0 endloop
   endfacet
   facet normal -1.0 0.0 0.0 // One of the sides 1, OK
     outer loop vertex 0.0 0.0 2.5 vertex 0.0 7.5 2.5 vertex 0.0 7.5 0.0 endloop
   endfacet
   facet normal 1.0 0.0 0.0 // One of the sides 2, OK
     outer loop vertex 7.5 0.0 0.0 vertex 7.5 7.5 0.0 vertex 7.5 0.0 2.5 endloop
   endfacet
   facet normal 1.0 0.0 0.0 // One of the sides 2, Fixed (visible from outside, invisible from inside)
     outer loop vertex 7.5 7.5 0.0 vertex 7.5 7.5 2.5 vertex 7.5 0.0 2.5 endloop
   endfacet
   facet normal 0.0 -1.0 0.0 // One of the sides 3, OK
     outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 2.5 endloop
   endfacet
   facet normal 0.0 -1.0 0.0 // One of the sides 3, Broken (invisible from outside, visible from inside)
     outer loop vertex 0.0 0.0 2.5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 2.5 endloop
   endfacet
   facet normal 0.0 1.0 0.0 // Side 4, OK
     outer loop vertex 0.0 7.5 0.0 vertex 0.0 7.5 2.5 vertex 7.5 7.5 0.0 endloop
   endfacet
   facet normal 0.0 1.0 0.0 // Side 4, OK
     outer loop vertex 0.0 7.5 2.5 vertex 7.5 7.5 2.5 vertex 7.5 7.5 0.0 endloop
   endfacet
 endsolid
 ```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Charge](../wiki/Logic-Types#Charge)                      | float  | 0          | 500        | ✔    | ❌   | Generated power in Watts
| [Horizontal](../wiki/Logic-Types#Horizontal)              | float  |            |            | ✔    | ✔    | 
| [Vertical](../wiki/Logic-Types#Vertical)                  | float  |            |            | ✔    | ✔    | 
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 500        | 500        | ✔    | ❌   | [Maximum](../wiki/Logic-Types#Maximum) power generation
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   | [Ratio](../wiki/Logic-Types#Ratio) of charge
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | 1697196770 | 1697196770 | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------

#### Structure (Solar Panel (Heavy Angled))

> This solar panel is resistant to storm damage.

* Heavy solar panels are immune to storm damage. 

| Solar Panel (Heavy Angled)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/StructureSolarPanel45Reinforced_BuildState1.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 930865127
| Prefab Name | StructureSolarPanel45Reinforced
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃ | <!--100℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!--300℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Solar Panel Basic Heavy)](#kit-Solar-Panel-Basic-heavy) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Tool        | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost        | [Glass Sheets](../wiki/Materials#glass-sheets) | 5
|.............................................................|......................... | .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#angle-grinders)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 0W                | -500W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 3
|Rotation| Any|| Height  | 3
|Required Support| Wall|| Width | 3
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 7.5 0.0 vertex 7.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 7.5 0.0 vertex 7.5 7.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 7.5 vertex 7.5 7.5 7.5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 7.5 7.5 vertex 0.0 7.5 7.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 7.5 vertex 0.0 7.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 7.5 vertex 0.0 7.5 7.5 vertex 0.0 7.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 7.5 0.0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 7.5 0.0 7.5 vertex 7.5 7.5 0.0 vertex 7.5 7.5 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 7.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 7.5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 7.5 0.0 vertex 0.0 7.5 7.5 vertex 7.5 7.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 7.5 7.5 vertex 7.5 7.5 7.5 vertex 7.5 7.5 0.0 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Charge](../wiki/Logic-Types#Charge)                      | float  | 0          | 500        | ✔    | ❌   | Generated power in Watts
| [Horizontal](../wiki/Logic-Types#Horizontal)              | float  |            |            | ✔    | ✔    | 
| [Vertical](../wiki/Logic-Types#Vertical)                  | float  |            |            | ✔    | ✔    | 
| [Maximum](../wiki/Logic-Types#Maximum)                    | int    | 500        | 500        | ✔    | ❌   | [Maximum](../wiki/Logic-Types#Maximum) power generation
| [Ratio](../wiki/Logic-Types#Ratio)                        | float  | 0          | 1          | ✔    | ❌   | [Ratio](../wiki/Logic-Types#Ratio) of charge
| [PrefabHash](../wiki/Logic-Types#prefabhash)              | int    | 930865127  | 930865127  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power And Data          | 0

------------------------------------------------------------------------------------------------------------------------------------

### Kit (Solar Panel)

> This kit produces a [Solar Panel](#Structure-Solar-Panel) and several variants.

ItemKitSolarPanel

------------------------------------------------------------------------------------------------------------------------------------

#### Structure (Solar Panel (Dual))

> [Sinotai](../wiki/Factions#sinotai) dual solar panels are used for generating power from sunlight, with dedicated data and power ports. They can be connected to [Logic]() systems, in order to track sunlight, but their efficiency is reduced during storms and when damaged. You can repair these using some trusty [Duct Tape](../wiki/Tools#duct-tape).

StructureSolarPanelDual

------------------------------------------------------------------------------------------------------------------------------------

#### Structure (Solar Panel)

> [Sinotai's](../wiki/Factions#sinotai) standard solar panels are used for generating power from sunlight. They can be connected to [Logic]() systems, in order to track sunlight, but their reduced during storms and when damaged. You can repair these using some trusty [Duct Tape](../wiki/Tools#duct-tape).

StructureSolarPanel

------------------------------------------------------------------------------------------------------------------------------------

### Kit (Solar Panel Heavy)

> This kit produces heavy duty solar panels that are resistant to storm damage.

ItemKitSolarPanelReinforced

------------------------------------------------------------------------------------------------------------------------------------

#### Structure (Solar Panel (Heavy Dual))

> This solar panel is resistant to storm damage.

StructureSolarPanelDualReinforced

------------------------------------------------------------------------------------------------------------------------------------

#### Structure (Solar Panel (Heavy))

> This solar panel is resistant to storm damage.

StructureSolarPanelReinforced

------------------------------------------------------------------------------------------------------------------------------------

## Wind Generators

------------------------------------------------------------------------------------------------------------------------------------

### Kit (Upright Wind Turbine)

> This kit produces a [Upright Wind Turbine](#Structure-Upright-Wind-Turbine).

| Kit (Upright Wind Turbine) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/ItemKitUprightWindTurbine.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -1798044015
| Prefab Name | ItemKitUprightWindTurbine
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Default[*](https://github.com/Niilo007/Stationeers-Research/issues/52) | 0
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |
| Energy                                     | 500 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 10g | 10g 
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 5g  | 5g  
| [Copper `Cu`](../wiki/Reagents#Copper-Cu-) | 10g | 10g 

------------------------------------------------------------------------------------------------------------------------------------

#### Structure (Upright Wind Turbine)

> [Norsec's](../wiki/Factions#norsec) basic wind turbine is an easily fabricated, rapidly deployed design that is strong enough to withstand the worst that environments can throw at it. 
>
> While the wind turbine is optimized to produce power even on low atmosphere worlds (up to 200W), it performs best in denser environments. Output varies with wind speed, and during storms, may increase dramatically (up to 800W), so be careful to design your power networks with that in mind.

* The Upright Wind Turbine does not have a data port.

| Upright Wind Turbine|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/StructureUprightWindTurbine.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 1622183451
| Prefab Name | StructureUprightWindTurbine
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!--℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Upright Wind Turbine)](#kit-Upright-Wind-Turbine) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 0W                | -200W, -800W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 3
|Rotation| Horizontal Only|| Height  | 4
|Required Support| Frame || Width | 3

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min | Max | Read | Write | Device Specific Behaviours |
| -------------------------------------------------------------------- | ------ | --- | --- | ---- | ----- | --------------------------- |
| [PowerGeneration](../wiki/Logic-Types#PowerGeneration)               | float  | 0   | 800 | ❌    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int    |1622183451|1622183451| ❌ | ❌ |
| [ReferenceId](../wiki/Logic-Types#referenceid)                       | int    |     |     | ❌    | ❌     |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power                   | 0

------------------------------------------------------------------------------------------------------------------------------------

### Kit (Wind Turbine)

> This kit produces a [Wind Turbine](#structure-Wind-Turbine).

| Kit (Wind Turbine) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/ItemKitWindTurbine.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -868916503
| Prefab Name | ItemKitWindTurbine
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 10 
| [Class](../wiki/Item-Classes)                        | None | 0 <!--✅27.12.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅27.12.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | 
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |
| Energy                                     | 700 | 
| [Copper `Cu`](../wiki/Reagents#Copper-Cu-) | 10g |
| [Steel](../wiki/Reagents#Steel)            | 20g | 
| [Electrum](../wiki/Reagents#Electrum)      | 5g  | 

------------------------------------------------------------------------------------------------------------------------------------

#### Structure (Wind Turbine)

> The [Stationeers](../wiki/Factions#stationeers) wind turbine was first designed by [Norsec](../wiki/Factions#norsec) atmospheric engineers, looking to create a wind-driven power generation system that would operate even on exceedingly low atmosphere worlds. The ultra-light blades respond to exceedingly low atmospheric densities, while being strong enough to function even under huge strain in much more demanding environments.
>
> While the wind turbine is optimized to produce power (up to 500W) even on low atmosphere worlds, it performs best in denser environments. Output varies with wind speed and, during storms, may increase dramatically (up to 10,000W), so be careful to design your power networks with that in mind.

| Wind Turbine|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/StructureWindTurbine_BuildState3.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -2082355173
| Prefab Name | StructureWindTurbine
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ | <!--℃-->
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Wind Turbine)](#kit-Wind-Turbine) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wrench](../wiki/Tools#Wrenches)
| Upgrade Tool        | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost        | [Steel Sheets](../wiki/Materials#steel-sheets) | 5
|.............................................................|......................... | .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#angle-grinders)
| Upgrade Tool        | [Wire Cutters](../wiki/Tools#Wire-Cutters)
| Upgrade Cost        | [Cable Coil](../wiki/Cables#cable-coil) | 5
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wire Cutters](../wiki/Tools#Wire-Cutters)
| Upgrade Tool        | [Screwdriver](../wiki/Tools#screw-drivers)
|.............................................................|......................... | .........................
| Deconstruction Tool | [Screwdriver](../wiki/Tools#screw-drivers)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 0W                | -500W, -10,000W
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Large Grid|| Length | 5
|Rotation| Horizontal Only|| Height  | 11
|Required Support| Frame || Width | 7
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 -1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 17.5 12.5 0.0 vertex 17.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 12.5 0.0 vertex 17.5 12.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Top
    outer loop vertex 0.0 0.0 27.5 vertex 17.5 0.0 27.5 vertex 17.5 12.5 27.5 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Top
    outer loop vertex 0.0 0.0 27.5 vertex 17.5 12.5 27.5 vertex 0.0 12.5 27.5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 27.5 vertex 0.0 12.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 27.5 vertex 0.0 12.5 27.5 vertex 0.0 12.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 17.5 0.0 0.0 vertex 17.5 12.5 0.0 vertex 17.5 0.0 27.5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 17.5 0.0 27.5 vertex 17.5 12.5 0.0 vertex 17.5 12.5 27.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 0.0 vertex 17.5 0.0 0.0 vertex 0.0 0.0 27.5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 27.5 vertex 17.5 0.0 0.0 vertex 17.5 0.0 27.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 12.5 0.0 vertex 0.0 12.5 27.5 vertex 17.5 12.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 12.5 27.5 vertex 17.5 12.5 27.5 vertex 17.5 12.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Out Indicator
    outer loop vertex 8.75 -2.5 1.25 vertex 10 0 1.25 vertex 7.5 0 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Out Indicator
    outer loop vertex 10 12.5 1.25 vertex 8.75 13.75 1.25 vertex 7.5 12.5 1.25 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min | Max | Read | Write | Device Specific Behaviours |
| -------------------------------------------------------------------- | ------ | --- | --- | ---- | ----- | --------------------------- |
| [PowerGeneration](../wiki/Logic-Types#PowerGeneration)               |float   |0    |10000| ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int    |-2082355173|-2082355173| ✔ | ❌ |
| [ReferenceId](../wiki/Logic-Types#referenceid)                       | int    |     |     | ✔    | ❌     |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power                   | 0
| Data                    | 1

------------------------------------------------------------------------------------------------------------------------------------

## Kit (Turbine Generator)

| Kit (Turbine Generator) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/ItemKitTurbineGenerator.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ <!--✅26.11.2023✅-->
| Nameable    | ❌ <!--✅26.11.2023✅-->
| Prefab Hash | -1590715731
| Prefab Name | ItemKitTurbineGenerator
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 5
| [Class](../wiki/Item-Classes)                        | None | 0 <!--✅26.11.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅26.11.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃
| [Autoignition](../wiki/Autoignition) Temperature | 300℃

| Made In | [Electronics Printer T1](../wiki/Fabricators#structure-electronics-printer) | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)|
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState4.png "Electronics Printer T1")](../wiki/Fabricators#structure-electronics-printer)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)
| Time                                       |
| Energy                                     | 2000 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 5g   | 5g 
| [Gold `Au`](../wiki/Reagents#gold-au-)     | 4g   | 4g 
| [Copper `Cu`](../wiki/Reagents#Copper-Cu-) | 2g   | 2g 
| [Solder](../wiki/Reagents#Solder)          | 4g   | 4g 

------------------------------------------------------------------------------------------------------------------------------------

### Structure (Turbine Generator)

| Turbine Generator |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/StructureTurbineGenerator.png)|||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ <!--✅26.11.2023✅-->
| Nameable    | ✔ <!--✅26.11.2023✅-->
| Prefab Hash | 1282191063
| Prefab Name | StructureTurbineGenerator
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | 100℃
| [Autoignition](../wiki/Autoignition) Temperature | 300℃
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Turbine Generator)](#kit-Turbine-Generator) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | -0W               | -90W
| Heat Generation                   |                   | 

| Placement        |                 | | Dimensions |      |
|------------------|-----------------|-|------------|------|
| Snapping         | Large Grid      | | Length     | 1
| Rotation         | Any             | | Height     | 4
| Required Support | None            | | Width      | 3
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 2.5 0.0 vertex 7.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 2.5 0.0 vertex 7.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 10 vertex 7.5 0.0 10 vertex 7.5 2.5 10 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top
    outer loop vertex 0.0 0.0 10 vertex 7.5 2.5 10 vertex 0.0 2.5 10 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Back
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 10 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //Back
    outer loop vertex 0.0 0.0 10 vertex 0.0 2.5 10 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Front
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 2.5 0 vertex 7.5 0.0 10 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //Front
    outer loop vertex 7.5 0.0 10 vertex 7.5 2.5 0.0 vertex 7.5 2.5 10 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 10 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //Left Side
    outer loop vertex 0.0 0.0 10 vertex 7.5 0.0 0.0 vertex 7.5 0.0 10 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Right Side
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 10 vertex 7.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 //Right Side
    outer loop vertex 0.0 2.5 10 vertex 7.5 2.5 10 vertex 7.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 2.5 -2.5 1.25 vertex  1.25 0 1.25 vertex 0 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex 6.25 -1.5 1.25 vertex 7.5 0 1.25 vertex 5 0 1.25 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min         | Max         | Read | Write | Device Specific Behaviours |
|----------------------------------------------------------------------|--------|-------------|-------------|------|-------|----------------------------|
| [PowerGeneration](../wiki/Logic-Types#PowerGeneration)               | float  | 0           | 90          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int    | 1282191063  | 1282191063  | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)                       | int    |             |             | ✔    | ❌   |

| Connections             | Port     | Description   |
|-------------------------|----------|---------------|
| Data                    | 0
| Power                   | 1

------------------------------------------------------------------------------------------------------------------------------------

## RTGs

------------------------------------------------------------------------------------------------------------------------------------

### Kit (Creative RTG)

> This kit creates that miracle of modern science, a [Creative RTG](#Structure-Creative-rtg).

| Kit (Creative RTG) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/ItemRTG.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 495305053
| Prefab Name | ItemRTG
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA 
| [Autoignition](../wiki/Autoignition) Temperature | NA 

------------------------------------------------------------------------------------------------------------------------------------

#### Structure (Creative RTG)

> The [Norsec](../wiki/Factions#norsec)RTG (radioisotope thermoelectric generator) uses the heat output of radioactive decay to generate voltage via a temperature differential across a thermocouple. Normally restricted to low energy devices, the RTG is rumored to exploit [Zrillian]() engineering to achieve its improbably high power output.

| Creative RTG |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/StructureRTG.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | -44928532
| Prefab Name | StructureRTG
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA  
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Creative RTG)](#kit-creative-rtg) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | -4000W            | -4000W
| Heat Generation                   | 0W                | 0W

| Placement        |            | | Dimensions |   |
|------------------|------------|-|------------|---|
| Snapping         | Small Grid | | Length     | 1
| Rotation         | Any        | | Height     | 1
| Required Support | Wall       | | Width      | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                 | int    | -44928532  | -44928532  | ❌    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)               | int    |            |            | ❌    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power                   | 0

------------------------------------------------------------------------------------------------------------------------------------

### Kit (RTG)

> This kit creates a [RTG](#Structure-rtg).

| Kit (RTG) |||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/ItemRTGSurvival.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 1817645803
| Prefab Name | ItemRTGSurvival
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1
| [Class](../wiki/Item-Classes)                        | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | NA 
| [Autoignition](../wiki/Autoignition) Temperature | NA 

------------------------------------------------------------------------------------------------------------------------------------

#### Structure (RTG)

| RTG |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Generator/StructureRTGSurvival.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔
| Prefab Hash | 1905352762
| Prefab Name | StructureRTGSurvival
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA  
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (RTG)](#kit-rtg) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | -600W             | -600W
| Heat Generation                   | 0W                | 0W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| Wall|| Width | 1

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [PrefabHash](../wiki/Logic-Types#PrefabHash)                 | int    | 1905352762 | 1905352762 | ❌    | ❌   |
| [ReferenceId](../wiki/Logic-Types#ReferenceId)               | int    |            |            | ❌    | ❌   |

| Connections             | Port     | Description       |
|-------------------------|----------|-------------------|
| Power                   | 0

------------------------------------------------------------------------------------------------------------------------------------
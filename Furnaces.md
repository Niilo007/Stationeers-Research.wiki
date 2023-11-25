* [Home](../wiki)
* [Pipes](../wiki/Pipes)
* [Fabricators](../wiki/Fabricators#fabricators)
* [Furnaces](../wiki/Furnaces#Furnaces)
  * [Kit (Arc Furnace)](../wiki/Furnaces#kit-Arc-Furnace)
    * [Structure (Arc Furnace)](../wiki/Furnaces#structure-Arc-furnace)
  * [Kit (Furnace)](../wiki/Furnaces#kit-furnace)
    * [Structure (Furnace)](../wiki/Furnaces#structure-furnace)
  * [Kit (Advanced Furnace)](../wiki/Furnaces#kit-advanced-furnace)
    * [Structure (Advanced Furnace)](../wiki/Furnaces#structure-advanced-furnace)

---------------------------------------------------------------------------------------------------------------------------

# Furnaces

Furnaces are used to turn [ores](../wiki/Ores#Ores) into [ingots](../wiki/Ingots#Ingots) and for making [alloys](../wiki/Reagents#alloys).

---------------------------------------------------------------------------------------------------------------------------

## Kit (Arc Furnace)
| Kit (Arc Furnace) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/ItemKitArcFurnace.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ❌
| Prefab Hash | -98995857
| Prefab Name | ItemKitArcFurnace
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0 <!--✅Confirmed 21.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1 <!--✅Confirmed 21.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In |  [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe)
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)|
| Time                                       |   
| Energy                                     | 2000 | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 20g  | 20g
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 5g   | 5g

---------------------------------------------------------------------------------------------------------------------------

### Structure (Arc Furnace)

> The simplest smelting system available to the average [Stationeer](../wiki/Factions#stationeers), [Recurso's](../wiki/Factions#recurso-espaciais) arc furnace was forged itself in the depths of the [Solar System](../wiki/Universe#the-solar-system) to help explorational geologists determine the purity of potential asteroidal mining targets.  
>
> Co-opted by the [ODA](../wiki/Factions#oda), it now provides [Stationeers](../wiki/Factions#stationeers) with a way to produce pure ingots of various resources.  
>
> The smelting process also releases a range of by product [gases](../wiki/Gasses), principally [Nitrogen](../wiki/Gasses#nitrogen), [Carbon Dioxide](../wiki/Gasses#Carbon-Dioxide), [Volatiles](../wiki/Gasses#volatiles) and [Oxygen](../wiki/Gasses#oxygen) in differing ratios. These can be recaptured from the atmosphere by [filtering](../wiki/Kit-%28Atmospherics%29#structure-filtration), but also make the arc furnace a risk in closed environments. 
>  
> Unlike the more advanced [Furnace](../wiki/Furnaces#structure-furnace), the arc furnace cannot create [alloys](../wiki/Reagents#Alloys).  

* Smelted ores are de-gassed.
  * The gasses are released into the local atmosphere.
* [](.)<details><summary>Power use, and time to smelt is ore dependant:</summary>  
     | Smelted                                | Peak Power | Time  | Energy To Smelt   |
     |----------------------------------------|------------|-------|-------------------|
     | [Ore (Silicon)](../wiki/ores#Silicon)  | 100W       | 3s    | 100J              |
     | [Ore (Iron)](../wiki/ores#Iron)        | 200W       | 1s    | 200J              |
     | [Biomass](../wiki/Ores#Biomass)        | 500W       | <1s   | 500J              |
     | [Ore (Copper)](../wiki/ores#Copper)    | 500W       | 3s    | 500J              |
     | [Ore (Lead)](../wiki/ores#Lead)        | 1000W      | 5s    | 1000J             |
     | [Ore (Nickel)](../wiki/ores#Nickel)    | 1000W      | 5s    | 1000J             |
     | [Ore (Silver)](../wiki/ores#Silver)    | 1000W      | 5s    | 1000J             |
     | [Ore (Gold)](../wiki/ores#gold)        | 2000W      | 6s    | 2000J             |
</details>

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/Toxins.png)|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/TempHighCrit.png)|
|:---:|:---:|
|**Exhausts Toxins!**|**Ignition Source!**|

| Arc Furnace|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureArcFurnace.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | -247344692
| Prefab Name | StructureArcFurnace
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA    
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Arc Furnace)](#kit-Arc-furnace) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         | 5W                | 2,005W
| Heat Generation                   | 1W                | 25,000W

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Horizontal Only|| Height  | 4
|Required Support| None || Width | 3
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 2.5 0.0 vertex 7.5 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Bottom, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 2.5 0.0 vertex 7.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 10 vertex 7.5 0.0 10 vertex 7.5 2.5 10 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 10 vertex 7.5 2.5 10 vertex 0.0 2.5 10 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 10 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 10 vertex 0.0 2.5 10 vertex 0.0 2.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 2.5 0.0 vertex 7.5 0.0 10 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 7.5 0.0 10 vertex 7.5 2.5 0.0 vertex 7.5 2.5 10 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 10 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 10 vertex 7.5 0.0 0.0 vertex 7.5 0.0 10 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 2.5 0.0 vertex 0.0 2.5 10 vertex 7.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 2.5 10 vertex 7.5 2.5 10 vertex 7.5 2.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 5 -2.5 1.25 vertex 3.75 0 1.25 vertex 2.5 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex 5 2.5 1.25 vertex 3.75 3.75 1.25 vertex 2.5 2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Input Indicator
    outer loop vertex 5 -1.25 3.75 vertex 3.75 0 3.75 vertex 2.5 -1.25 3.75 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Export Indicator
    outer loop vertex 5 2.5 3.75 vertex 3.75 3.75 3.75 vertex 2.5 2.5 3.75 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min | Max | Read | Write | Device Specific Behaviours |
| -------------------------------------------------------------------- | ------ | --- | --- | ---- | ----- | --------------------------- |
| [Power](../wiki/Logic-Types#power)                                   | bool   | 0   | 1   | ✔    | ❌     |
| [Error](../wiki/Logic-Types#error)                                   | bool   | 0   | 1   | ✔    | ❌     |
| [Activate](../wiki/Logic-Types#activate)                             | bool   | 0   | 1   | ✔    | ✔     | Smelting
| [Lock](../wiki/Logic-Types#lock)                                     | bool   | 0   | 1   | ✔    | ✔     |
| [Reagents](../wiki/Logic-Types#reagents)                             |        |     |     | ✔    | ❌     |
| [On](../wiki/Logic-Types#on)                                         | bool   | 0   | 1   | ✔    | ✔     |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int    | -1  | 5   | ✔    | ❌     |
| [Idle](../wiki/Logic-Types#idle)                                     | bool   | 0   | 1   | ✔    | ❌     |
| [RecipeHash](../wiki/Logic-Types#recipehash)                         | int    |     |     | ✔    | ❌     |
| [ClearMemory](../wiki/Logic-Types#clearmemory)                       | bool   | 0   |     | ❌    | ✔     |
| [ExportCount](../wiki/Logic-Types#exportcount)                       | int    | 0   |     | ✔    | ❌     |
| [ImportCount](../wiki/Logic-Types#importcount)                       | int    | 0   |     | ✔    | ❌     |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int    | -247344692| -247344692| ✔ | ❌ |
| [ReferenceId](../wiki/Logic-Types#referenceid)                       | int    |     |     | ✔    | ❌     |

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0  |Import|[Ore](../wiki/Reagents) | ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/Slots/Type%20Ore%2070x70.png)|| 1  |Export|[Ingot](../wiki/Reagents)|

| [Logic Slots](../wiki/Logic-Types#slot-logic-variables)| Type   | Min        | Max        | Read | Write |Slots| Device Specific Behaviours|
| ------------------------------------------------------ | ------ | ---------- | ---------- | ---- | ----- | --- | --------------------------|
| [Occupied](../wiki/Logic-Types#occupied)               | bool   | 0          | 1          | ✔    | ❌   | 0,1
| [OccupantHash](../wiki/Logic-Types#occupanthash)       | int    |            |            | ✔    | ❌   | 0,1
| [Quantity](../wiki/Logic-Types#quantity)               |        | 0          |            | ✔    | ❌   | 0,1
| [Damage](../wiki/Logic-Types#damage)                   | float  | 0          | 1          | ✔    | ❌   | 0,1
| [Class](../wiki/Logic-Types#class) [<sup>?</sup>](../wiki/Item-Classes)| int| 0| 34       | ✔    | ❌   | 0,1
| [MaxQuantity](../wiki/Logic-Types#maxquantity)         |        | 0          |            | ✔    | ❌   | 0,1
| [PrefabHash](../wiki/Logic-Types#prefabhash-1)         | int    |            |            | ✔    | ❌   | 0,1
| [SortingClass](../wiki/Logic-Types#sortingclass) [<sup>?</sup>](../wiki/Item-Classes#sorting-classes)| int    |0|7            | ✔    | ❌   | 0,1

| Connections             | Port     | Description   |
|-------------------------|----------|---------------|
| Chute Input             | 0
| Chute Output            | 1
| Data                    | 2
| Power                   | 3

--------------------------------------------------------------------------------------------------------------------------- 

## Kit (Furnace)

> This kit produces a single [Furnace](#Structure-Furnace).

| Kit (Furnace) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/ItemKitFurnace.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ❌
| Prefab Hash | -806743925
| Prefab Name | ItemKitFurnace
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In |  [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe)
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)|
| Time                                       |     | 
| Energy                                     |     | 
| [Iron `Fe`](../wiki/Reagents#iron-fe-)     | 30g | 30g
| [Copper `Cu`](../wiki/Reagents#copper-cu-) | 10g | 10g

---------------------------------------------------------------------------------------------------------------------------

### Structure (Furnace)

> The Zhurong furnace employs a high-temperature gas mixture of [Oxygen](../wiki/Gasses#oxygen) and [Volatiles](../wiki/Gasses#Volatiles) to smelt [ingots](../wiki/Reagents) and a range of [alloys](../wiki/Reagents#alloys) as raw materials for [fabricators](../wiki/Fabricators#fabricators).
>
> A basic gas mixture can be achieved by adding [Oxite](../wiki/Ores#Oxite) and [Ice (Volatiles)](../wiki/Ores#volatiles) in a 1:2 ratio directly to the furnace, but more complex [alloys](../wiki/Reagents#alloys) will require careful management of a dedicated gas mixing network. Exact ingredient ratios must be observed. Likewise, smelting ores at insufficient temperatures will produce [reagents](../wiki/Reagents#reagent-mix), which must be [recycled]().
>
> If liquids are present in the furnace, they will gather there until the furnace is connected to a liquid pipe network.

* Used to smelt metals and create basic [alloys](../wiki/Reagents#alloys).
  * Cannot create [super alloys](../wiki/Reagents#super-alloys).
* [](.)<details><summary>If the furnace is pressurized past its limit, it will create a large explosion.</summary>   
  * The explosion size depends on the pressure of the furnace at the time of the failure.<br>
  **Maximum Explosion Size:**<br>
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Furnace%20Detonation%20Max%20Theoretical.PNG)
* [](.)<details><summary>Show alloy Graph:</summary>   
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Alloy%20Helper.png)

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressHighCrit.png)|
|:---:|
|**Fails Explosively!**|

| Furnace|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureFurnace_BuildState2.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 1947944864
| Prefab Name | StructureFurnace
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA    
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Furnace)](#kit-furnace) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Crowbar](../wiki/Tools#crowbars)
| Upgrade Tool        | [Wrench](../wiki/Tools#Wrenches)
| Upgrade Cost        | [Iron Sheets](../wiki/Materials#iron-sheets) | 2
|.............................................................|......................... | .........................
| Deconstruction Tool | [Crowbar](../wiki/Tools#crowbars)
| Upgrade Tool        | [Welding Torch](../wiki/Tools#Welding-Torches)
| Upgrade Cost        | [Iron Sheets](../wiki/Materials#iron-sheets) | 2
|.............................................................| .........................| .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#angle-grinders)
|____________ **Internal** ____________| ____________| ______________
| Volume                              | 1000 l 
| Max Pressure                        | 60,795 kPa 
| Convection                          | 0.8
| Radiation                           | 0.8

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 3
|Rotation| Any|| Height  | 2
|Required Support| None || Width | 3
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
    outer loop vertex 0.0 0.0 5 vertex 7.5 0.0 5 vertex 7.5 7.5 5 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Top, OK
    outer loop vertex 0.0 0.0 5 vertex 7.5 7.5 5 vertex 0.0 7.5 5 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 5 vertex 0.0 7.5 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 5 vertex 0.0 7.5 5 vertex 0.0 7.5 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 7.5 0.0 0.0 vertex 7.5 7.5 0.0 vertex 7.5 0.0 5 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 7.5 0.0 5 vertex 7.5 7.5 0.0 vertex 7.5 7.5 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 0.0 vertex 7.5 0.0 0.0 vertex 0.0 0.0 5 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 5 vertex 7.5 0.0 0.0 vertex 7.5 0.0 5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 7.5 0.0 vertex 0.0 7.5 5 vertex 7.5 7.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 7.5 5 vertex 7.5 7.5 5 vertex 7.5 7.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Data Indicator
    outer loop vertex 5 6.25 5 vertex 3.75 6.25 6.5 vertex 2.5 6.25 5 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Chute In Indicator
    outer loop vertex 3.75 3.75 5 vertex 5 3.75 6.5 vertex 2.5 3.75 6.5 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Chute Out Indicator
    outer loop vertex 3.75 3.75 -1.5 vertex 5 3.75 0 vertex 2.5 3.75 0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Input Gas Indicator
    outer loop vertex  3.75 7.5 1.25 vertex 5 9 1.25 vertex 2.5 9 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Output Gas Indicator
    outer loop vertex 5 7.5 3.75 vertex  3.75 9 3.75 vertex 2.5 7.5 3.75 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Liquid Indicator
    outer loop vertex 7.5 7.5 1.25 vertex  6.25 9 1.25 vertex 5 7.5 1.25 endloop
  endfacet
endsolid
```
</details>

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min | Max | Read | Write | Device Specific Behaviours |
| -------------------------------------------------------------------- | ------ | --- | --- | ---- | ----- | --------------------------- |
| [Open](../wiki/Logic-Types#open)                                     | bool   | 0   | 1   | ✔    | ✔     | Mold open / closed          |
| [Mode](../wiki/Logic-Types#mode)                                     | bool   | 0   | 1   | ✔    | ✔     |
| [Pressure](../wiki/Logic-Types#pressure)                             | float  | 0   |     | ✔    | ❌     |
| [Temperature](../wiki/Logic-Types#Temperature)                       | float  | 0   |     | ✔    | ❌     |
| [Activate](../wiki/Logic-Types#activate)                             | bool   | 0   | 1   | ✔    | ✔     | Igniter                     |
| [Lock](../wiki/Logic-Types#lock)                                     | bool   | 0   | 1   | ✔    | ✔     |
| [Setting](../wiki/Logic-Types#Setting)                               | int    | 0   | 100 | ✔    | ✔     |
| [Reagents](../wiki/Logic-Types#reagents)                             |        |     |     | ✔    | ❌     |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                       | float  | 0   | 1   | ✔    | ❌     |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)         | float  | 0   | 1   | ✔    | ❌     |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)                   | float  | 0   | 1   | ✔    | ❌     |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)                 | float  | 0   | 1   | ✔    | ❌     |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)                 | float  | 0   | 1   | ✔    | ❌     |
| [RatioWater](../wiki/Logic-Types#RatioWater)                         | float  | 0   | 1   | ✔    | ❌     |
| [Maximum](../wiki/Logic-Types#Maximum)                               | int    | 100 | 100 | ✔    | ❌     |
| [Ratio](../wiki/Logic-Types#Ratio)                                   | float  | 0   | 1   | ✔    | ❌     |
| [RecipeHash](../wiki/Logic-Types#recipehash)                         | int    |     |     | ✔    | ❌     |
| [ClearMemory](../wiki/Logic-Types#clearmemory)                       | bool   | 0   |     | ❌    | ✔     |
| [ExportCount](../wiki/Logic-Types#exportcount)                       | int    | 0   |     | ✔    | ❌     |
| [ImportCount](../wiki/Logic-Types#importcount)                       | int    | 0   |     | ✔    | ❌     |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                         | float  | 0   |     | ✔    | ❌     |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)           | float  | 0   | 1   | ✔    | ❌     |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int    | 1947944864 | 1947944864 | ✔ | ❌ |
| [Combustion](../wiki/Logic-Types#Combustion)                         | bool   | 0   | 1   | ✔    | ❌     |
| [ReferenceId](../wiki/Logic-Types#referenceid)                       | int    |     |     | ✔    | ❌     |

|[Mode](../wiki/Logic-Types#mode) |Name| Description 
| ---- | ---------------- |---------------------|
| 0    | 
| 1    | 

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0  |Import|None||| 1  |Export|None|

| Connections             | Port     | Description   |
|-------------------------|----------|---------------|
| Chute Input             | 0
| Chute Output            | 1
| Pipe Input              | 2
| Pipe Output             | 3
| PipeLiquid Output2      | 4
| Data                    | 5

---------------------------------------------------------------------------------------------------------------------------

## Kit (Advanced Furnace)
| Kit (Advanced Furnace) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/ItemKitAdvancedFurnace.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ❌ 
| Nameable    | ❌
| Prefab Hash | -616758353
| Prefab Name | ItemKitAdvancedFurnace
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 1 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)| 
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureElectronicsPrinter_BuildState5.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)|
| Time                                         | 
| Energy                                       | 
| [Gold `Au`](../wiki/Reagents#gold-au-)       | 5g
| [Copper `Cu`](../wiki/Reagents#copper-cu-)   | 25g
| [Steel](../wiki/Reagents#Steel)              | 30g 
| [Electrum](../wiki/Reagents#Electrum)        | 15g 
| [Solder](../wiki/Reagents#Solder)            | 8g
| [Silicon `Si`](../wiki/Reagents#silicon-si-) | 6g 

---------------------------------------------------------------------------------------------------------------------------

### Structure (Advanced Furnace)

> The advanced furnace comes with integrated inlet and outlet pumps for controlling the unit's internal pressure.

* The integrated pumps behave like [volume pumps](../wiki/Pumps#structure-volume-pump).
  * They have the same max speed as the [turbo pump](../wiki/Pumps#structure-turbo-volume-pump---gas).
* [](.)<details><summary>If the furnace is pressurized past its limit, it will create a large explosion.</summary>   
  * The explosion size depends on the pressure of the furnace at the time of the failure.<br>
  **Maximum Explosion Size:**<br>
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Furnace%20Detonation%20Max%20Theoretical.PNG)
* [](.)<details><summary>Show alloy Graph:</summary>   
  ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Graphs/Alloy%20Helper.png)

|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressHighCrit.png)|
|:---:|
|**Fails Explosively!**|

| Advanced Furnace |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAdvancedFurnace_BuildState3.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ✔ 
| Prefab Hash | 545937711
| Prefab Name | StructureAdvancedFurnace
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature                           | NA  
| [Autoignition](../wiki/Autoignition) Temperature | NA    
|_________ **Construction** _________ | ______________| ______________
| Placement Cost      | [Kit (Advanced Furnace)](#kit-advanced-furnace) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
| Upgrade Cost        | [Electronic Parts](../wiki/Materials#electronic-parts) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool | [Wire Cutters](../wiki/Tools#wire-cutters)
| Upgrade Tool        | [Welding Torch](../wiki/Tools#welding-torches)
| Upgrade Cost        | [Steel Sheets](../wiki/Materials#steel-sheets) | 5
|.............................................................| .........................| .........................
| Deconstruction Tool | [Angle Grinder](../wiki/Tools#Angle-Grinders)
| Upgrade Tool        | [Screwdriver](../wiki/Tools#screw-drivers)
|.............................................................| .........................| .........................
| Deconstruction Tool | [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Internal** ____________| ____________| ______________
| Volume                         | 1000 l 
| Max Pressure                   | 60,795 kPa 
| Convection                     | 1.37
| Radiation                      | 1.37
|____________ **Power** ____________| ____ **Min** ____ | ____ **Max** ____
| Power Use                         |                   | 
| Heat Generation                   |                   | 

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 3
|Rotation| Any|| Height  | 3
|Required Support| None || Width | 3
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
    outer loop vertex 0.0 0.0 7.5  vertex 7.5 0.0 0.0 vertex 7.5 0.0 7.5 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 7.5 0.0 vertex 0.0 7.5 7.5 vertex 7.5 7.5 0.0 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 7.5 7.5 vertex 7.5 7.5 7.5 vertex 7.5 7.5 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Power Indicator
    outer loop vertex 7.5 -2.5 1.25 vertex 6.25 0 1.25 vertex 5 -2.5 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Data Indicator
    outer loop vertex  1.25 -1.5 1.25 vertex 2.5 0 1.25 vertex 0 0 1.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute Out Indicator
    outer loop vertex 9 3.75 3.75 vertex 7.5 5 3.75 vertex 7.5 2.5 3.75 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Chute In Indicator
    outer loop vertex 0 3.75 3.75 vertex -1.5 5 3.75 vertex -1.5 2.5 3.75 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Input Gas Indicator
    outer loop vertex  3.75 7.5 3.75 vertex 5 9 3.75 vertex 2.5 9 3.75 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Output Gas Indicator
    outer loop vertex 5 7.5 6.25 vertex  3.75 9 6.25 vertex 2.5 7.5 6.25 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Liquid Indicator
    outer loop vertex 5 7.5 1.25 vertex  3.75 9 1.25 vertex 2.5 7.5 1.25 endloop
  endfacet
endsolid
```
</details>

| Interactables | Key              | Key Tooltip                         | Tooltip                           |         
|---------------|------------------|-------------------------------------|-----------------------------------|
|               | `Primary Action`<br>____________________<br>`Primary Action`| Increase <br>____________________<br>Decrease | **Advanced Furnace**<br> Output ?? L<br> Hold C for smaller increments<br> Use a Labeller to directly enter a value
|               | `Primary Action`<br>____________________<br>`Primary Action`| Increase <br>____________________<br>Decrease | **Advanced Furnace**<br> Input ?? L<br> Hold C for smaller increments<br> Use a Labeller to directly enter a value
|               | `Primary Action`| Activate| **Advanced Furnace**
|               | `Primary Action`<br>____________________<br>`Primary Action`| On<br>____________________<br>Off| **Advanced Furnace**<br> `State`
|               | `Primary Action`<br>____________________<br>`Primary Action`| Open Mold<br>____________________<br>Close Mold| **Advanced Furnace**<br> 
|               |        |  | **Chamber**<br> Pressure ?Pa<br>Temperature ?K
|               |        |  | **Contents**<br> `Reagents`

| Interactables | Type         | Tool                              | Key              | Function                             |
|---------------|--------------|-----------------------------------|------------------|--------------------------------------|
| Switch        | Switch       | Any                               | `Primary Action` | Toggles `On`.
| Button        | Button       | Any                               | `Primary Action` | Pulses `Activate`.
| Gauge         | Tooltip      | NA                                | NA               | "Pressure - kPa, Temperature - K."
| Lever         | Switch       | Any                               | `Primary Action` | Toggles `Open`.
| Data Port     | Tooltip      | Any                               | NA               | "Data"
| Power Port    | Tooltip      | Any                               | NA               | "Power"
| Input Port    | Tooltip      | Any                               | NA               | "Input"
| Output Port   | Tooltip      | Any                               | NA               | "Output"
| Liquid Port   | Tooltip      | Any                               | NA               | "Output 2"

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables) | Type   | Min | Max | Read | Write | Device Specific Behaviours |
| -------------------------------------------------------------------- | ------ | --- | --- | ---- | ----- | --------------------------- |
| [Power](../wiki/Logic-Types#power)                                   | bool   | 0   | 1   | ✔    | ❌     |
| [Open](../wiki/Logic-Types#open)                                     | bool   | 0   | 1   | ✔    | ✔     | Mold open / closed          |
| [Mode](../wiki/Logic-Types#mode)                                     | bool   | 0   | 1   | ✔    | ✔     |
| [Error](../wiki/Logic-Types#error)                                   | bool   | 0   | 1   | ✔    | ❌     |
| [Pressure](../wiki/Logic-Types#pressure)                             | float  | 0   |     | ✔    | ❌     |
| [Temperature](../wiki/Logic-Types#Temperature)                       | float  | 0   |     | ✔    | ❌     |
| [Activate](../wiki/Logic-Types#activate)                             | bool   | 0   | 1   | ✔    | ✔     | Igniter                     |
| [Lock](../wiki/Logic-Types#lock)                                     | bool   | 0   | 1   | ✔    | ✔     |
| [Setting](../wiki/Logic-Types#Setting)                               | int    | 0   | 100 | ✔    | ✔     | Same as SettingOutput        |
| [Reagents](../wiki/Logic-Types#reagents)                             |        |     |     | ✔    | ❌     |
| [RatioOxygen](../wiki/Logic-Types#RatioOxygen)                       | float  | 0   | 1   | ✔    | ❌     |
| [RatioCarbonDioxide](../wiki/Logic-Types#RatioCarbonDioxide)         | float  | 0   | 1   | ✔    | ❌     |
| [RatioNitrogen](../wiki/Logic-Types#RatioNitrogen)                   | float  | 0   | 1   | ✔    | ❌     |
| [RatioPollutant](../wiki/Logic-Types#RatioPollutant)                 | float  | 0   | 1   | ✔    | ❌     |
| [RatioVolatiles](../wiki/Logic-Types#RatioVolatiles)                 | float  | 0   | 1   | ✔    | ❌     |
| [RatioWater](../wiki/Logic-Types#RatioWater)                         | float  | 0   | 1   | ✔    | ❌     |
| [Maximum](../wiki/Logic-Types#Maximum)                               | int    | 100 | 100 | ✔    | ❌     |
| [Ratio](../wiki/Logic-Types#Ratio)                                   | float  | 0   | 1   | ✔    | ❌     |
| [On](../wiki/Logic-Types#on)                                         | bool   | 0   | 1   | ✔    | ✔      |
| [RequiredPower](../wiki/Logic-Types#requiredpower)                   | int    | -1  | 100 | ✔    | ❌     |
| [RecipeHash](../wiki/Logic-Types#recipehash)                         | int    |     |     | ✔    | ❌     |
| [ClearMemory](../wiki/Logic-Types#clearmemory)                       | bool   | 0   |     | ❌    | ✔     |
| [ExportCount](../wiki/Logic-Types#exportcount)                       | int    | 0   |     | ✔    | ❌     |
| [ImportCount](../wiki/Logic-Types#importcount)                       | int    | 0   |     | ✔    | ❌     |
| [TotalMoles](../wiki/Logic-Types#TotalMoles)                         | float  | 0   |     | ✔    | ❌     |
| [RatioNitrousOxide](../wiki/Logic-Types#RatioNitrousOxide)           | float  | 0   | 1   | ✔    | ❌     |
| [PrefabHash](../wiki/Logic-Types#prefabhash)                         | int    | 545937711 | 545937711 | ✔ | ❌ |
| [SettingInput](../wiki/Logic-Types#SettingInput)                     | int    | 0   | 100 | ✔    | ✔     |
| [SettingOutput](../wiki/Logic-Types#SettingOutput)                   | int    | 0   | 100 | ✔    | ✔     |
| [Combustion](../wiki/Logic-Types#Combustion)                         | bool   | 0   | 1   | ✔    | ❌     |
| [ReferenceId](../wiki/Logic-Types#referenceid)                       | int    |     |     | ✔    | ❌     |

|[Mode](../wiki/Logic-Types#mode) |Name| Description 
| ---- | ---------------- |---------------------|
| 0    | | 
| 1    | | 

| Slot | Name | [Class](../wiki/Item-Classes) | Icon | _______ | Slot | Name | [Class](../wiki/Item-Classes) | Icon |
|------|------|-------------------------------|------|---------|------|------|-------------------------------|------|
| 0    | Import | None||| 1  |Export|None|

| Connections             | Port     | Description   |
|-------------------------|----------|---------------|
| Chute Input             | 0
| Chute Output            | 1
| Data                    | 2
| Power                   | 3
| Pipe Input              | 4
| Pipe Output             | 5
| PipeLiquid Output2      | 6

--------------------------------------------------------------------------------------------------------------------------- 
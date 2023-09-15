* [Home](../wiki)
* [Pipes](../wiki/Pipes)
* Furnaces
  * [Kit (Furnace)](../wiki/Furnaces#kit-furnace)
    * [Structure (Furnace)](../wiki/Furnaces#structure-furnace)
  * [Kit (Advanced Furnace)](../wiki/Furnaces#kit-advanced-furnace)
    * [Structure (Advanced Furnace)](../wiki/Furnaces#structure-advanced-furnace)

---------------------------------------------------------------------------------------------------------------------------

# Kit (Furnace)
| Kit (Furnace) | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/KitFurnace.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ | 
|Prefab Hash| -806743925
|Prefab Name| ItemKitFurnace
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
[Class](../wiki/Item-Classes#item-classes) | None | 0
[SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In |  [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe)
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Autolathe%20T1.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Autolathe%20T2.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)|
| Time  |  | 
| Energy|  | 
| Iron |30g|30g
| Copper|10g|10g

---------------------------------------------------------------------------------------------------------------------------

## Structure (Furnace)
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressHighCrit.png)|
|---|
|**Fails Explosively!**|

|Furnace|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Furnace.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| 1947944864
|Prefab Name| StructureFurnace
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Furnace)](#kit-furnace) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Crowbar](../wiki/Tools#crowbars)
|Upgrade Tool | [Wrench]()
|Upgrade Cost | [Iron Sheets](../wiki/Materials#iron-sheets) | 2
|.............................................................|......................... | .........................
|Deconstruction Tool| [Crowbar](../wiki/Tools#crowbars)
|Upgrade Tool | [Welding Torch]()
|Upgrade Cost | [Iron Sheets](../wiki/Materials#iron-sheets) | 2
|.............................................................| .........................| .........................
|Deconstruction Tool| [Angle Grinder]()
|____________ **Internal** ____________| ____________| ______________
| Volume | 1000 l |
| Max Pressure | 60,795 kPa |
| Convection | 0.8
| Radiation | 0.8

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

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Open](../wiki/Logic-Types#open)                   | bool   | 0          | 1          | ✔    | ✔    | Mold open / closed
| Mode                   | bool   | 0          | 1          | ✔    | ✔    | 
| Pressure               | float  | 0          |            | ✔    | ❌   |
| Temperature            | float  | 0          |            | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                              | bool   | 0           | 1           | ✔    | ✔    | Igniter
| [Lock](../wiki/Logic-Types#lock)                   | bool   | 0          | 1          | ✔    | ✔    |
| Setting                | int    | 0          | 100        | ✔    | ✔    | 
| [Reagents](../wiki/Logic-Types#reagents)                              |        |             |             | ✔    | ❌   |
| RatioOxygen            | float  | 0          | 1          | ✔    | ❌   |
| RatioCarbonDioxide     | float  | 0          | 1          | ✔    | ❌   |
| RatioNitrogen          | float  | 0          | 1          | ✔    | ❌   |
| RatioPollutant         | float  | 0          | 1          | ✔    | ❌   |
| RatioVolatiles         | float  | 0          | 1          | ✔    | ❌   |
| RatioWater             | float  | 0          | 1          | ✔    | ❌   |
| Maximum                | int    | 100        | 100        | ✔    | ❌   | 
| Ratio                  | float  | 0          | 1          | ✔    | ❌   |
| [RecipeHash](../wiki/Logic-Types#recipehash)                          | int    |             |             | ✔    | ❌    |
| [ClearMemory](../wiki/Logic-Types#clearmemory)                        | bool   | 0           |             | ❌   | ✔    |
| [ExportCount](../wiki/Logic-Types#exportcount)                        | int    | 0           |             | ✔    | ❌   |
| [ImportCount](../wiki/Logic-Types#importcount)                        | int    | 0           |             | ✔    | ❌   |
| TotalMoles             | float  | 0          |            | ✔    | ❌   |
| RatioNitrousOxide      | float  | 0          | 1          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)             | int    | 1947944864 | 1947944864 | ✔    | ❌   |
| Combustion             | bool   | 0          | 1          | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Mode |          | 
| ---- | -------- |
| 0    | | 
| 1    | | 

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Import|None
| 1  |Export|None|

|Connections              |          |
|-------------------------|----------|
| Chute Input             | 0
| Chute Output            | 1
| Pipe Input              | 2
| Pipe Output             | 3
| PipeLiquid Output2      | 4
| Data                    | 5

---------------------------------------------------------------------------------------------------------------------------

# Kit (Advanced Furnace)
| Kit (Advanced Furnace) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/KitAdvancedFurnace.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ❌ | 
|Prefab Hash| -616758353
|Prefab Name| ItemKitAdvancedFurnace
|______________ **Item** ______________| ____________| ____________
| Stack Size | 1 |
[Class](../wiki/Item-Classes#item-classes) | None |0
[SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In | [Electronics Printer T2](../wiki/Fabricators#structure-electronics-printer)| 
| --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/EPrint%20T2.png "Electronics Printer T2")](../wiki/Fabricators#structure-electronics-printer)|
| Time | |
| Energy| | 
| Gold | 5g
| Copper | 25g
| Steel | 30g 
| Electrum | 15g 
| Solder| 8g
| Silicon| 6g 

---------------------------------------------------------------------------------------------------------------------------

## Structure (Advanced Furnace)
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Icons/HUD/PressHighCrit.png)|
|---|
|**Fails Explosively!**|

|Advanced Furnace|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/AdvancedFurnace.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| 545937711
|Prefab Name| StructureAdvancedFurnace
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Advanced Furnace)](#kit-advanced-furnace) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|Upgrade Cost | [Electronic Parts](../wiki/Materials#electronic-parts) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Wire Cutters]()
|Upgrade Tool | [Welding Torch]()
|Upgrade Cost | [Steel Sheets](../wiki/Materials#steel-sheets) | 5
|.............................................................| .........................| .........................
|Deconstruction Tool| [Angle Grinder]()
|Upgrade Tool | [Screwdriver]()
|.............................................................| .........................| .........................
|Deconstruction Tool| [Hand Drill](../wiki/Tools#hand-drills)
|____________ **Internal** ____________| ____________| ______________
| Volume | 1000 l |
| Max Pressure | 60,795 kPa |
| Convection | 1.37
| Radiation | 1.37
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

| [Device Logic Variables](../wiki/Logic-Types#device-logic-variables)| Type| Min| Max| Read | Write | Device Specific Behaviours|
| ---------------------- | ------ | ---------- | ---------- | ---- | ----- | ------------------------------------ |  
| [Power](../wiki/Logic-Types#power)                                    | bool   | 0           | 1           | ✔    | ❌   |
| [Open](../wiki/Logic-Types#open)                   | bool   | 0          | 1          | ✔    | ✔    | Mold open / closed
| Mode                   | bool   | 0          | 1          | ✔    | ✔    | 
| [Error](../wiki/Logic-Types#error)                                    | bool   | 0           | 1           | ✔    | ❌   |
| Pressure               | float  | 0          |            | ✔    | ❌   |
| Temperature            | float  | 0          |            | ✔    | ❌   |
| [Activate](../wiki/Logic-Types#activate)                              | bool   | 0           | 1           | ✔    | ✔    | Igniter
| [Lock](../wiki/Logic-Types#lock)                   | bool   | 0          | 1          | ✔    | ✔    |
| Setting                | int    | 0          | 100        | ✔    | ✔    | Same as SettingOutput
| [Reagents](../wiki/Logic-Types#reagents)                              |        |             |             | ✔    | ❌   |
| RatioOxygen            | float  | 0          | 1          | ✔    | ❌   |
| RatioCarbonDioxide     | float  | 0          | 1          | ✔    | ❌   |
| RatioNitrogen          | float  | 0          | 1          | ✔    | ❌   |
| RatioPollutant         | float  | 0          | 1          | ✔    | ❌   |
| RatioVolatiles         | float  | 0          | 1          | ✔    | ❌   |
| RatioWater             | float  | 0          | 1          | ✔    | ❌   |
| Maximum                | int    | 100        | 100        | ✔    | ❌   | 
| Ratio                  | float  | 0          | 1          | ✔    | ❌   |
| [On](../wiki/Logic-Types#on)                     | bool   | 0          | 1          | ✔    | ✔    | 
| [RequiredPower](../wiki/Logic-Types#requiredpower)          | int    | -1         | 100        | ✔    | ❌   |
| [RecipeHash](../wiki/Logic-Types#recipehash)                          | int    |             |             | ✔    | ❌    |
| [ClearMemory](../wiki/Logic-Types#clearmemory)                        | bool   | 0           |             | ❌   | ✔    |
| [ExportCount](../wiki/Logic-Types#exportcount)                        | int    | 0           |             | ✔    | ❌   |
| [ImportCount](../wiki/Logic-Types#importcount)                        | int    | 0           |             | ✔    | ❌   |
| TotalMoles             | float  | 0          |            | ✔    | ❌   |
| RatioNitrousOxide      | float  | 0          | 1          | ✔    | ❌   |
| [PrefabHash](../wiki/Logic-Types#prefabhash)             | int    | 545937711  | 545937711  | ✔    | ❌   |
| SettingInput           | int    | 0          | 100        | ✔    |  ✔   | 
| SettingOutput          | int    | 0          | 100        | ✔    |  ✔   | 
| Combustion             | bool   | 0          | 1          | ✔    | ❌   |
| [ReferenceId](../wiki/Logic-Types#referenceid)            | int    |            |            | ✔    | ❌   |

| Mode |          | 
| ---- | -------- |
| 0    | | 
| 1    | | 

|Slot|Name|   [Class](../wiki/Item-Classes)  | Icon
| --- | --- | --- | --- |
| 0  |Import|None
| 1  |Export|None|

|Connections              |          |
|-------------------------|----------|
| Chute Input             | 0
| Chute Output            | 1
| Data                    | 2
| Power                   | 3
| Pipe Input              | 4
| Pipe Output             | 5
| PipeLiquid Output2      | 6

---------------------------------------------------------------------------------------------------------------------------
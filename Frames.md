* [Home](../wiki)
* Frames
  * [Kit (Arc Furnace)](../wiki/Furnaces#kit-Arc-Furnace)
    * [Structure (Arc Furnace)](../wiki/Furnaces#structure-Arc-furnace)
  * [Kit (Furnace)](../wiki/Furnaces#kit-furnace)
    * [Structure (Furnace)](../wiki/Furnaces#structure-furnace)
  * [Kit (Advanced Furnace)](../wiki/Furnaces#kit-advanced-furnace)
    * [Structure (Advanced Furnace)](../wiki/Furnaces#structure-advanced-furnace)

-------------------------------------------------------------------------------------------------------------------------------------------- 

# Steel Frames

> An advanced and stronger version of {THING:ItemIronFrames}, steel frames are placed by right-clicking. To complete construction, use {THING:ItemSteelSheets} and a {THING:ItemWeldingTorch} in your active hand.

| Steel Frames | ||
| --- | --- | --- |
| ![]()| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | 
|Prefab Hash| -1448105779
|Prefab Name| ItemSteelFrames
|______________ **Item** ______________| ____________| ____________
| Stack Size | 30 |
[Class](../wiki/Item-Classes#item-classes) | None | 0          <!--✅Confirmed 23.9.2023✅-->
[SortingClass](../wiki/Item-Classes#sorting-classes) | Resources | 3 <!--✅Confirmed 23.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | NA | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In |  [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe)
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Autolathe%20T1.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Fabricators/Autolathe%20T2.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)|
| Time  |  | 
| Energy|  | 
|[Steel](../wiki/Reagents#steel)|2g|2g

-------------------------------------------------------------------------------------------------------------------------------------------- 

## Structure (Steel Frame)

> 

|Steel Frame|||
| --- | --- | --- |
| ![]()| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| 1432512808
|Prefab Name| StructureFrame
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Steel Frames](#Steel-Frames) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)
|Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
|Upgrade Cost | [Steel Sheets](../wiki/Materials#steel-sheets) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
|Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
|Upgrade Cost | [Steel Sheets](../wiki/Materials#steel-sheets) | 1
|.............................................................| .........................| .........................
|Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Large Grid|| Length | 4
|Rotation| Any|| Height  | 4
|Required Support| None || Width | 4
<details><summary>Show Dimensions:</summary>    

```stl
solid cube
  facet normal 0.0 0.0 -1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 10 10 0.0 vertex 10 0.0 0.0 endloop
  endfacet
  facet normal 0.0 0.0 -1.0 //Bottom
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 10 0.0 vertex 10 10 0.0 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Top
    outer loop vertex 0.0 0.0 10 vertex 10 0 10 vertex 10 10 10 endloop
  endfacet
  facet normal 0.0 0.0 1.0 //Top
    outer loop vertex 0.0 0.0 10 vertex 10 10 10 vertex 0.0 10 10 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 0.0 vertex 0.0 0.0 10 vertex 0.0 10 0.0 endloop
  endfacet
  facet normal -1.0 0.0 0.0 //One of the sides 1, OK
    outer loop vertex 0.0 0.0 10 vertex 0.0 10 10 vertex 0.0 10 0.0 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 10 0.0 0.0 vertex 10 10 0.0 vertex 10 0.0 10 endloop
  endfacet
  facet normal 1.0 0.0 0.0 //One of the sides 2, OK
    outer loop vertex 10 0.0 10 vertex 10 10 0.0 vertex 10 10 10 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 0.0 vertex 10 0.0 0.0 vertex 0.0 0.0 10 endloop
  endfacet
  facet normal 0.0 -1.0 0.0 //One of the sides 3, OK
    outer loop vertex 0.0 0.0 10 vertex 10 0.0 0.0 vertex 10 0.0 10 endloop
  endfacet
  facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 10 0.0 vertex 0.0 10 10 vertex 10 10 0.0 endloop
  endfacet
   facet normal 0.0 1.0 0.0 // Side 4, OK
    outer loop vertex 0.0 10 10 vertex 10 10 10 vertex 10 10 0.0 endloop
  endfacet
endsolid
```
</details>


-------------------------------------------------------------------------------------------------------------------------------------------- 
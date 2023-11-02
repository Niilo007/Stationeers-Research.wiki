* [Home](../wiki)
* [Doors](../wiki/Doors)
* [Walls](../wiki/Walls)
* Frames
  * [Iron Frames](../wiki/Frames#Iron-Frames)
    * [Structure (Iron Frame)](../wiki/Frames#Structure-Iron-Frame)
  * [Steel Frames](../wiki/Frames#Steel-Frames)
    * [Structure (Steel Frame)](../wiki/Frames#Structure-Steel-Frame)
    * [Structure (Steel Frame (Side))](../wiki/Frames#structure-steel-frame-side)
    * [Structure (Steel Frame (Corner))](../wiki/Frames#structure-steel-frame-corner)
    * [Structure (Steel Frame (Corner Cut))](../wiki/Frames#structure-steel-frame-corner-cut)

-------------------------------------------------------------------------------------------------------------------------------------------- 

# Iron Frames

| Iron Frames | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/ItemIronFrames.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | 
|Prefab Hash| 1225836666
|Prefab Name| ItemIronFrames
|______________ **Item** ______________| ____________| ____________
| Stack Size | 30 |
[Class](../wiki/Item-Classes#item-classes) | None | 0                <!--✅Confirmed 23.9.2023✅-->
[SortingClass](../wiki/Item-Classes#sorting-classes) | Resources | 3 <!--✅Confirmed 23.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 100℃ | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |

| Made In |  [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe)
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)|
| Time  |  | 
| Energy| 200 | 
|[Iron `Fe`](../wiki/Reagents#Iron-fe-)|4g|4g

-------------------------------------------------------------------------------------------------------------------------------------------- 

## Structure (Iron Frame)

|Iron Frame|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/StructureFrameIron_BuildState2.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -1240951678
|Prefab Name| StructureFrameIron
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Iron Frames](#Iron-Frames) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)
|Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
|Upgrade Cost | [Iron Sheets](../wiki/Materials#iron-sheets) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
|Upgrade Tool | [Welding Torch](../wiki/Tools#Welding-Torches)
|Upgrade Cost | [Iron Sheets](../wiki/Materials#iron-sheets) | 1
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

# Steel Frames

> An advanced and stronger version of [Iron Frames](../wiki/Frames#iron-frames), steel frames are placed by right-clicking. To complete construction, use [Steel Sheets](../wiki/Materials#steel-sheets) and a [Welding Torch](../wiki/Tools#Welding-Torches) in your active hand.

| Steel Frames | ||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/ItemSteelFrames.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | 
| Prefab Hash| -1448105779
| Prefab Name| ItemSteelFrames
|______________ **Item** ______________| ____________| ____________
| Stack Size | 30 |
| [Class](../wiki/Item-Classes#item-classes) | None | 0          <!--✅Confirmed 23.9.2023✅-->
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Resources | 3 <!--✅Confirmed 23.9.2023✅-->
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | NA | <!-- ℃-->
| [Autoignition](../wiki/Autoignition) Temperature | 300℃ |
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                          | €3.00
| Sell Price                         | NA

| Made In |  [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe)
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)|
| Time  |  | 
| Energy| 800 | 
|[Steel](../wiki/Reagents#steel)|2g|2g

-------------------------------------------------------------------------------------------------------------------------------------------- 

## Structure (Steel Frame)

> More durable than the [Iron Frame](#structure-iron-frame), steel frames also have several variations for more complex constructions, such as the [Steel Frame (Corner)](#structure-steel-frame-corner) and [Steel Frame (Corner Cut)](../wiki/Frames#structure-steel-frame-corner-cut). Like iron frames, they are placed then completed by welding [Steel Sheets](../wiki/Materials#steel-sheets) to the open framework.

|Steel Frame|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/StructureFrame_BuildState2.png)| ||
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

## Structure (Steel Frame (Side))

> More durable than the [Iron Frame](#structure-iron-frame), steel frames also provide variations for more ornate constructions.

|Steel Frame (Side)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/StructureFrameSide.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ❌ |
|Prefab Hash| -302420053
|Prefab Name| StructureFrameSide
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Steel Frames](#Steel-Frames) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)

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

## Structure (Steel Frame (Corner))

> More durable than the [Iron Frame](#structure-iron-frame), steel frames also offer several variations for more complex lattice constructions. 
With a little patience and maneuvering, the corner frame's Gothic-inspired silhouette allows the creation of ogival arches and even more ambitious architecture, although they are not airtight and cannot be built on.

|Steel Frame (Corner)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/StructureFrameCorner.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ❌ |
|Prefab Hash| -2112390778
|Prefab Name| StructureFrameCorner
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Steel Frames](#Steel-Frames) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)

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

## Structure (Steel Frame (Corner Cut))

|Steel Frame (Corner Cut)|||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Structure/StructureFrameCornerCut.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ❌ |
|Prefab Hash| 271315669
|Prefab Name| StructureFrameCornerCut
|____________ **Durability** ____________| ______________| ______________
| Flashpoint Temperature | 100℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 300℃|
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Steel Frames](#Steel-Frames) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Angle Grinder](../wiki/Tools#angle-grinders)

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
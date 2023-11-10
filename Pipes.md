* [Home](../wiki)
* [Pumps](../wiki/Pumps)
* [Kit (Atmospherics)](../wiki/Kit-(Atmospherics))
* [Gas Utility](../wiki/Gas-Utility)
* [Tanks](../wiki/Tanks)
* Pipes
  * [Gas Pipes](../wiki/Pipes#gas-pipes)
    * [Kit (Pipe)](../wiki/Pipes#kit-pipe)
    * [Kit (Insulated Pipe)](../wiki/Pipes#kit-insulated-pipe)
    <!--* [Kit (Low Volume Pipe)](../wiki/Pipes#kit-low-volume-pipe)-->
    <!--* [Duct](../wiki/Pipes#kit-duct)-->
  * [Liquid Pipes](../wiki/Pipes#Liquid-Pipes)
    * [Kit (Liquid Pipe)](../wiki/Pipes#kit-liquid-pipe)
    * [Kit (Insulated Liquid Pipe)](../wiki/Pipes#kit-insulated-liquid-pipe)
    <!--* [Kit (Low Volume Liquid Pipes)](../wiki/Pipes#kit-low-volume-liquid-pipes)-->

-------------------------------------------------------------------------------------------------------------------------------------------

# Gas Pipes
* Gas pipes will start taking damage if the volume of liquid exceeds 2% of the total volume.

-------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Pipe)
| Kit (Pipe) | ||
| --- | --- |--- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemKitPipe.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | -1619793705
| Prefab Name | ItemKitPipe
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 20   | 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 700℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ |
|___________ **Tradeable <sup>[?](../wiki/Trading)</sup>** ___________| ____________| ____________
| Buy Price                          | €0.50
| Sell Price                         | NA

| Made In |  [Autolathe T1](../wiki/Fabricators#structure-autolathe) | [Autolathe T2](../wiki/Fabricators#structure-autolathe) |[Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState4.png "Autolathe T1")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureAutolathe_BuildState5.png "Autolathe T2")](../wiki/Fabricators#structure-autolathe)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time  |  | 
| Energy| 200 | | 500 
| [Iron `Fe`](../wiki/Reagents#iron-fe-) | 0.5g | 0.5g | 0.5g | 0.5g |

-------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Pipe (Straight))

> The first thing a Stationeer learns, is that they are alone. The second is that pipes store gas.
Pipes spread their contents evenly through the entire network, and can be connected to a huge range of devices and structures. Basic pipes can withstand pressures of up to 60MPa. Beyond that, things get 'interesting'.

| Pipe (Straight) |||
| --- | --- | --- |
| ![](https://stationeers-wiki.com/images/thumb/a/ad/ItemPipeStraight.png/120px-ItemPipeStraight.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 73728932
| Prefab Name | StructurePipeStraight
|___________ **Durability** ___________| ______________| ______________
| Flashpoint Temperature                           | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Pipe)](#kit-pipe) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
|____________ **Internal** ____________| ______________| ______________
| Volume                          | 10 l       
| Max Pressure                    | 60,795 kPa 
| Convection                      | 0.005
| Radiation                       |

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| None || Width | 1

| Connections | Port     | Description  |
|-------------|----------|--------------|
| Pipe        | 0
| Pipe        | 1

-------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Pipe (Shapes))

| Image | Shape                   | Prefab Hash | Prefab Name                 | Cost                        | Volume | Convection | Radiation |
|-------|-------------------------|-------------|-----------------------------|-----------------------------|--------|------------|-----------|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePipeStraight.png)| Straight         | 73728932    | StructurePipeStraight       | 1x | 10 l   | 0.005      |           |
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePipeCorner.png)| Corner           | -1785673561 | StructurePipeCorner         | 1x | 10 l   | 0.005      |           |
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePipeTJunction.png)| T Junction       | -913817472  | StructurePipeTJunction      | 2x | 10 l   | 0.007      |           |
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePipeCrossJunction.png)| Cross Junction   | -1405295588 | StructurePipeCrossJunction  | 2x | 10 l   | 0.009      |           |
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePipeCrossJunction5.png)| 5-Way Junction   | -1877193979 | StructurePipeCrossJunction5 | 3x | 10 l   | 0.012      | 0.001     |
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePipeCrossJunction6.png)| 6-Way Junction   | 152378047   | StructurePipeCrossJunction6 | 3x | 10 l   | 0.015      | 0.001     |
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePipeCrossJunction3.png)| 3-Way Junction   | 2038427184  | StructurePipeCrossJunction3 | 2x | 10 l   | 0.007      |           |
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/StructurePipeCrossJunction4.png)| 4-Way Junction   | -417629293  | StructurePipeCrossJunction4 | 3x | 10 l   | 0.009      |           |

-------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Insulated Pipe)

> This kit produces varieties of [Insulated Pipe (Straight)](#Structure-Insulated-Pipe-Straight), which greatly reduce heat loss from gases stored in them.

| Kit (Insulated Pipe) | ||
| --- | --- |---|
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Atmospheric/ItemKitInsulatedPipe.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔
| Nameable    | ❌
| Prefab Hash | 452636699
| Prefab Name | ItemKitInsulatedPipe
|______________ **Item** ______________| ____________| ____________
| Stack Size | 20 | ||
| [Class](../wiki/Item-Classes#item-classes)           | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 700℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                         |     | 
| Energy                                       | 500 | 
| [Steel](../wiki/Reagents#Steel)              | 1g  | 1g |
| [Silicon `Si`](../wiki/Reagents#Silicon-Si-) | 1g  | 1g |

-------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Insulated Pipe Straight)

> Insulated pipes greatly reduce heat loss from gases stored in them.

| Insulated Pipe (Straight) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Insulated%20pipe%20straight.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 2134172356
| Prefab Name | StructureInsulatedPipeStraight
|___________ **Durability** ___________| ______________| ______________
| Flashpoint Temperature                           | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Insulated Pipe)](#kit-insulated-pipe) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
|____________ **Internal** ____________| ______________| ______________
| Volume                             | 10 l       |
| Max Pressure                       | 60,795 kPa |
| Convection                         | 0
| Radiation                          | 0

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| None || Width | 1

| Connections | Port     | Description  |
|-------------|----------|--------------|
| Pipe      | 0
| Pipe      | 1

-------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Insulated Pipe (Shapes))

| Image | Shape     | Prefab Hash | Prefab Name                          |Cost| Volume | Convection | Radiation |
|-|-----------------|-------------|--------------------------------------|----|--------|------------|-----------|
|| Straight         | 2134172356  | StructureInsulatedPipeStraight       | 1x | 10 l   | 0          | 0         |
|| Corner           | -1967711059 | StructureInsulatedPipeCorner         | 1x | 10 l   | 0          | 0         |
|| T Junction       | -2076086215 | StructureInsulatedPipeTJunction      | 2x | 10 l   | 0          | 0         |
|| Cross Junction   | -92778058   | StructureInsulatedPipeCrossJunction  | 2x | 10 l   | 0          | 0         |
|| 5-Way Junction   | -1505147578 | StructureInsulatedPipeCrossJunction5 | 3x | 10 l   | 0          | 0         |
|| 6-Way Junction   | 1061164284  | StructureInsulatedPipeCrossJunction6 | 3x | 10 l   | 0          | 0         |
|| 3-Way Junction   | 1328210035  | StructureInsulatedPipeCrossJunction3 | 2x | 10 l   | 0          | 0         |
|| 4-Way Junction   | -783387184  | StructureInsulatedPipeCrossJunction4 | 3x | 10 l   | 0          | 0         |

-------------------------------------------------------------------------------------------------------------------------------------------

<!--

## Kit (Low Volume Pipe)
| Kit (Low Volume Pipe) | ||
| --- | --- |---|
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Kit%20Low%20volume%20pipe%20straigth%20gas.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | ||
|Prefab Hash| -94545890
|Prefab Name| ItemKitLowVolumePipes
|______________ **Item** ______________| ____________| ____________
| Stack Size | 20 | ||
[Class](../wiki/Item-Classes#item-classes) | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 700℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ |

-------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Low Volume Pipe (Straight))
|Pipe (Low Volume Pipe Straight) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Low%20volume%20pipe%20straigth%20gas.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -1002687599
|Prefab Name| StructureLowVolumePipeStraight
|___________ **Durability** ___________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Low Volume Pipe)](#kit-low-volume-pipe) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
|____________ **Internal** ____________| ______________| ______________
| Volume | 5 l |
| Max Pressure | 60,795 kPa |
| Convection | 0.002

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| None || Width | 1

| Connections | Port     | Description  |
|-------------|----------|--------------|
| Pipe      | 0
| Pipe      | 1

-------------------------------------------------------------------------------------------------------------------------------------------

-->
<!--
# Kit (Duct)
| Kit (Duct) | |
| --- | --- |
| ![]()| |
|____________ **General** ____________| ______________
| Paintable | ✔ | ||
|Prefab Hash| 1584075627
|Prefab Name| ItemKitDuct
|______________ **Item** ______________| ____________
| Stack Size | 20 | ||
[Class](../wiki/Item-Classes) | None | None | | 
|____________ **Durability** ____________| ______________
| Flashpoint Temperature | 700℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ |

-------------------------------------------------------------------------------------------------------------------------------------------

## Structure (Duct (Straight))
|Duct (Straight) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Duct%20Straight.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -659165198
|Prefab Name| StructureDuctStraight
|___________ **Durability** ___________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Duct)](#kit-duct) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
|____________ **Internal** ____________| ______________| ______________
| Volume                              | 100 l |
| Max Pressure                        |  |
| Convection                          | 0.006
| Radiation                           |

-------------------------------------------------------------------------------------------------------------------------------------------
-->

# Liquid Pipes

-------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Liquid Pipe)

> This kit produces a range of liquid pipes.

| Kit (Liquid Pipe) | ||
| --- | --- |---|
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/ItemKitPipeLiquid.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔  
| Nameable    | ❌
| Prefab Hash | -1166461357
| Prefab Name | ItemKitPipeLiquid
|______________ **Item** ______________| ____________| ____________
| Stack Size                                           | 20 
| [Class](../wiki/Item-Classes#item-classes)           | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits | 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature                           | 700℃  |
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                         |       | 
| Energy                                       | 500   | 
| [Iron `Fe`](../wiki/Reagents#Iron-Fe-)       | 0.5g  | 0.5g  |

-------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Liquid Pipe Straight)

> It's all in the title - liquid pipes create pipe networks for the storage and transport of matter's second state: liquid.

| Liquid Pipe (Straight) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructurePipeLiquidStraight_BuildState0.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 667597982
| Prefab Name | StructurePipeLiquidStraight
|___________ **Durability** ___________| ______________| ______________
| Flashpoint Temperature                           | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA  |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Liquid Pipe)](#kit-liquid-pipe) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
|____________ **Internal** ____________| ______________| ______________
| Volume                               | 20 l |
| Max Pressure                         | 6079.5 kPa |
| Convection                           | 0.005
| Radiation                            |

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| None || Width | 1

| Connections | Port     | Description  |
|-------------|----------|--------------|
| Pipe Liquid | 0
| Pipe Liquid | 1

-------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Liquid Pipe (Shapes))

| Image | Shape     | Prefab Hash | Prefab Name                          |Cost| Volume | Convection | Radiation |
|-|-----------------|-------------|--------------------------------------|----|--------|------------|-----------|
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructurePipeLiquidStraight_BuildState0.png)| Straight         | 667597982   | StructurePipeLiquidStraight          | 1x | 20 l   | 0.005      |           |
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructurePipeLiquidCorner_BuildState0.png)| Corner           | -1856720921 | StructurePipeLiquidCorner            | 1x | 20 l   | 0.006      |           |
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructurePipeLiquidTJunction_BuildState0.png)| T Junction       | 262616717   | StructurePipeLiquidTJunction         | 2x | 20 l   | 0.007      |           |
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructurePipeLiquidCrossJunction_BuildState0.png)| Cross Junction   | 1848735691  | StructurePipeLiquidCrossJunction     | 2x | 20 l   | 0.01       |           |
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructurePipeLiquidCrossJunction5_BuildState0.png)| 5-Way Junction   | -2006384159 | StructurePipeLiquidCrossJunction5    | 3x | 20 l   | 0.013      | 0.001     |
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructurePipeLiquidCrossJunction6_BuildState0.png)| 6-Way Junction   | 291524699   | StructurePipeLiquidCrossJunction6    | 3x | 20 l   | 0.017      | 0.001     |
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructurePipeLiquidCrossJunction3_BuildState0.png)| 3-Way Junction   | 1628087508  | StructurePipeLiquidCrossJunction3    | 2x | 20 l   | 0.008      |           |
|![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructurePipeLiquidCrossJunction4_BuildState0.png)| 4-Way Junction   | -9555593    | StructurePipeLiquidCrossJunction4    | 3x | 20 l   | 0.01       | 0.001     |

-------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Insulated Liquid Pipe)
| Kit (Insulated Liquid Pipe) | ||
| --- | --- |---|
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/ItemKitInsulatedLiquidPipe.gif)| |
|____________ **General** ____________| ____________| ____________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 2067655311
| Prefab Name | ItemKitInsulatedLiquidPipe
|______________ **Item** ______________| ____________| ____________
| Stack Size | 20 | ||
| [Class](../wiki/Item-Classes) | None | 0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 700℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ |

| Made In | [Hydraulic Pipe Bender T1](../wiki/Fabricators#structure-hydraulic-pipe-bender) | [Hydraulic Pipe Bender T2](../wiki/Fabricators#structure-hydraulic-pipe-bender) |
| --- | --- | --- |
||[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState4.png "Hydraulic Pipe Bender T1")](../wiki/Fabricators#structure-hydraulic-pipe-bender)|[![alt text](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Manufacturing/StructureHydraulicPipeBender_BuildState5.png "Hydraulic Pipe Bender T2")](../wiki/Fabricators#structure-hydraulic-pipe-bender)
| Time                                         |     | 
| Energy                                       | 500 | 
| [Steel](../wiki/Reagents#Steel)              | 1g  | 1g |
| [Silicon `Si`](../wiki/Reagents#Silicon-Si-) | 1g  | 1g |

-------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Insulated Liquid Pipe (Straight))

> Liquid piping with very low temperature loss or gain.

| Insulated Liquid Pipe (Straight) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Assets/Plumbing/StructurePipeLiquidStraight_BuildState0.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable   | ✔ 
| Nameable    | ❌
| Prefab Hash | 295678685
| Prefab Name | StructureInsulatedPipeLiquidStraight
|___________ **Durability** ___________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
| Placement Cost| [Kit (Insulated Liquid Pipe)](#kit-insulated-liquid-pipe) | 1
|.............................................................|......................... | .........................
| Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
|____________ **Internal** ____________| ______________| ______________
| Volume                               | 20 l 
| Max Pressure                         | 6079.5 kPa 
| Convection                           | 0
| Radiation                            | 0

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| None || Width | 1

| Connections | Port     | Description  |
|-------------|----------|--------------|
| Pipe Liquid | 0
| Pipe Liquid | 1

-------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Insulated Liquid Pipe (Shapes))

| Image | Shape     | Prefab Hash | Prefab Name                                |Cost| Volume | Convection | Radiation |
|-|-----------------|-------------|--------------------------------------------|----|--------|------------|-----------|
|| Straight         | 295678685   | StructureInsulatedPipeLiquidStraight       | 1x | 20 l   | 0          | 0         |
|| Corner           | 1713710802  | StructureInsulatedPipeLiquidCorner         | 1x | 20 l   | 0          | 0         |
|| T Junction       | -532384855  | StructureInsulatedPipeLiquidTJunction      | 2x | 20 l   | 0          | 0         |
|| Cross Junction   | -2068497073 | StructureInsulatedPipeLiquidCrossJunction  | 2x | 20 l   | 0          | 0         |
|| 5-Way Junction   | 1654694384  | StructureInsulatedPipeLiquidCrossJunction5 | 3x | 20 l   | 0          | 0         |
|| 6-Way Junction   | -72748982   | StructureInsulatedPipeLiquidCrossJunction6 | 3x | 20 l   | 0          | 0         |
|| 3-Way Junction   | 1926651727  | StructureInsulatedPipeLiquidCrossJunction3 | 2x | 20 l   | 0          | 0         |
|| 4-Way Junction   | 363303270   | StructureInsulatedPipeLiquidCrossJunction4 | 3x | 20 l   | 0          | 0         |

-------------------------------------------------------------------------------------------------------------------------------------------

<!--

## Kit (Low Volume Liquid Pipes)
| Kit (Low Volume Liquid Pipes) | ||
| --- | --- |---|
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Kit%20Low%20volume%20pipe%20straigth.png)| |
|____________ **General** ____________| ____________| ____________
| Paintable | ✔ | ||
|Prefab Hash| 1709456101
|Prefab Name| ItemKitLowVolumeLiquidPipes
|______________ **Item** ______________| ____________| ____________
| Stack Size | 20 | ||
[Class](../wiki/Item-Classes) | None |0
| [SortingClass](../wiki/Item-Classes#sorting-classes) | Kits| 1
|____________ **Durability** ____________| ____________| ____________
| Flashpoint Temperature | 700℃ |
| [Autoignition](../wiki/Autoignition) Temperature | 1200℃ |

-------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Low Volume Liquid  Pipe (Straight))
|Pipe (Low Volume Liquid Pipe Straight) |||
| --- | --- | --- |
| ![](https://github.com/Niilo007/Stationeers-Research/blob/main/Research/Item%20Icons/Low%20volume%20pipe%20straigth.png)| ||
|____________ **General** ____________| ______________| ______________
| Paintable | ✔ |
|Prefab Hash| -923441517
|Prefab Name| StructureLowVolumeLiquidPipeStraight
|___________ **Durability** ___________| ______________| ______________
| Flashpoint Temperature | NA  |
| [Autoignition](../wiki/Autoignition) Temperature | NA    |
|_________ **Construction** _________ | ______________| ______________
|Placement Cost| [Kit (Low Volume Liquid Pipes)](#kit-low-volume-liquid-pipes) | 1
|.............................................................|......................... | .........................
|Deconstruction Tool| [Wrench](../wiki/Tools#Wrenches)
|____________ **Internal** ____________| ______________| ______________
| Volume | 5 l |
| Max Pressure | 24,318 kPa |
| Convection | 0.003

|Placement|||Dimensions ||
|-|-|-|-|-|
|Snapping| Small Grid|| Length | 1
|Rotation| Any|| Height  | 1
|Required Support| None || Width | 1

| Connections | Port     | Description  |
|-------------|----------|--------------|
| Pipe Liquid | 0
| Pipe Liquid | 1

-------------------------------------------------------------------------------------------------------------------------------------------

-->